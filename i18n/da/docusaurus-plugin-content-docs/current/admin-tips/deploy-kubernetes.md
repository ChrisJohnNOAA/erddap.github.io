# Sådan implementeres ERDDAP™ om Kubernetes

Udgravning ERDDAP™ på Kubernetes giver en skalerbar, modstandsdygtig miljø for din dataserver. Denne vejledning omfatter de væsentlige elementer, der er nødvendige for at kunne ERDDAP™ ved hjælp af standard Kubernetes manifester, herunder styring af vedvarende lagring, implementering af programmet, konfigurering af netværk, og generere nye datasæt XMLs direkte fra klyngen.

## Forudsætninger
Før du begynder, skal du sikre dig, at du har:
- En løbende Kubernetes klynge
-  `kubectl` installeret og konfigureret til at kommunikere med din klynge
- En lagerholder, der kan skabe vedvarende mængder (PvS) 
- Din `setup.xml` og ` datasets.xml ` klar til montering
-- --

## 1. Vedvarende opbevaring (PVC) 
 ERDDAP™ kræver vedvarende opbevaring for at opretholde cache filer, logs, og stat på tværs af pod genstarter. Brug af en `PersistentVolumeClaim`   (PVC) sikrer, at `Big ParentDirectory`   (hvor ERDDAP™ gemmer sine genererede data) er ikke tabt, hvis en kapsel går ned. Denne mængde kan også være knyttet til dine data opbevaring placering, hvor de rå datafiler vil leve.

Opret en fil ved navn `pvc.yaml` Sådan her:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: erddap-pvc
spec:
  storageClassName: <your-claim> # Replace with the name of your claim
  accessModes:
    - ReadWriteMany # Allows multiple pods to access the data if scaling/testing
  resources:
    requests:
      storage: 50Gi # Adjust based on your dataset sizes
```

:::tip
 **Bemærk:** Din lagerprovider bliver nødt til at oprette volumen krav på Kubernetes klyngen og give dig `storageClassName` før du kan forbinde til det.
:::

-- --

## 2. ERDDAP™ Implementering
Implementeringsmanifestet forvalter ERDDAP™ Kapsel sig selv. Vi anbefaler at bruge den officielle erddap / erddap Docker billede med langsigtet støtte.

:::info
Fra november 2026 [v2.31.3](https://github.com/erddap/erddap/pkgs/container/erddap) var den seneste version. Det er klogt at genindsætte lejlighedsvis for at holde trit med sikkerhedssårbarheder.
:::

I denne konfiguration, vi injicerer centrale miljøvariabler til at håndtere tidszone indstillinger, sikre Tomcat har de korrekte læse / skrive tilladelser til lagervolumen, og fortælle ERDDAP™ hvordan du korrekt rute webadresser, når du sidder bag en Kubernetes Ingress. Vi monterer også PVC til `/ erddapData`   (misligholdelse `Big ParentDirectory` ) Siden v2.31 er billedet entrypoint kører `chow- R` den `/ usr / local / tomcat / content / erddap` og udgange ved svigt, så den read- only ConfigMaps ( `setup.xml` , ` datasets.xml ` ) kan ikke monteres der direkte. I stedet `copy- config` init beholder monterer ConfigMaps under `/ erddap- config` og kopierer begge filer i `indhold / erddap` volumen før ERDDAP Beholderen starter.

Opret en fil ved navn `deployering.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: erddap-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: erddap
  template:
    metadata:
      labels:
        app: erddap
    spec:
      initContainers:
      - name: copy-config
        image: ghcr.io/erddap/erddap:v2.31.3
        command:
          - /bin/sh
          - -c
          - cp /erddap-config/setup/setup.xml /erddap-config/datasets/datasets.xml /usr/local/tomcat/content/erddap/
        volumeMounts:
        - name: erddap-storage
          mountPath: /usr/local/tomcat/content/erddap
          subPath: config
        - name: setup-xml
          mountPath: /erddap-config/setup
          readOnly: true
        - name: datasets-xml
          mountPath: /erddap-config/datasets
          readOnly: true
      containers:
      - name: erddap
        image: ghcr.io/erddap/erddap:v2.31.3
        imagePullPolicy: "Always"
        ports:
        - name: http
          containerPort: 8080
        lifecycle:
            postStart:
              exec:
                command: 
                # This ensures the dataset scripts are executable in the pod
                  - /bin/sh
                  - -c
                  - |
                    chmod +x /usr/local/tomcat/webapps/erddap/WEB-INF/GenerateDatasetsXml.sh
                    chmod +x /usr/local/tomcat/webapps/erddap/WEB-INF/DasDds.sh
        env:
        - name: TZ
          value: "America/New_York" 
          # Adjust to your local timezone
        - name: TOMCAT_USER_ID
          value: "1000" 
          # Must match the user ID that owns the mounted volume directories
        - name: TOMCAT_GROUP_ID
          value: "2000" 
          # Must match the group ID that owns the mounted volume directories
        - name: ERDDAP_baseUrl
          value: "http://erddap.your-institution.edu"
        - name: ERDDAP_baseHttpsUrl
          value: "https://erddap.your-institution.edu"
          # These environment variables prevent TOMCAT from using `localhost` for subroutes. Both are needed for routing the custom logo
        resources:
          limits:
            memory: "8Gi"
            cpu: "2"
          requests:
            memory: "4Gi"
            cpu: "1"
        volumeMounts:
        - name: erddap-storage
          mountPath: /erddapData
          subPath: data 
          # This subpath is where your data live on the volume mount
        - name: erddap-storage
          mountPath: /usr/local/tomcat/content/erddap
          subPath: config
          # This subpath is for your config files on the volume mount
        - name: erddap-storage
          mountPath: /usr/local/tomcat/logs
          subPath: erddap/logs/tomcat
          # This subpath is to pass out the tomcat logs to your volume mount to make them easy to find
        - name: erddap-storage
          mountPath: /erddapData/logs
          subPath: erddap/logs/data_loading
          # This subpath is to pass out the deployment logs to your volume mount to make them easy to find
      volumes:
      - name: erddap-storage
        persistentVolumeClaim:
          claimName: erddap-pvc
      - name: setup-xml
        configMap: 
          name: setup-xml
      - name: datasets-xml
        configMap:
          name: datasets-xml
```
-  **TZ** : Indstiller tidszonen for Tomcats server og ERDDAP™ Log.

-  **TOMCAT _ USER _ ID & TOMCAT _ GROUP _ ID** : Som standard ERDDAP™ container kører Tomcat som en specifik bruger. Hvis den persistente volumen monteret på / erddapData ejes af en anden bruger / gruppe ID på din vært lagersystem, ERDDAP™ vil gå ned på grund af tilladelse nægtet fejl. Indstilling af disse variabler tvinger Tomcat til at køre med de matchende ID 'er.

    :::tip
Find din bruger UID på serveren, hvor NFS-monteringen er sådan her: `id - u <your-user_name> ` Dette vil returnere den numeriske værdi du har brug for.
    :::

-  ** ERDDAP _ baseUrl & ERDDAP _ baseHttpsUrl** : Når ERDDAP™ kører i Kubernetes bag en Service og en Ingress, Tomcat mener, det er servering trafik på localhost: 8080. Disse variabler tilsidesætter ERDDAP 's interne URL generation, så links (ligesom dit brugerdefinerede logo eller datasæt links) Beslut dig korrekt til dit public-front domænenavn.

:::note
Hvis du kører separate produktion og QA miljøer, være forsigtig med at dele en enkelt PVC. Ændring eller sletning cache data i det ene miljø vil straks påvirke det andet. Vi håndterer dette ved hjælp af deployering overskrifter for QA og produktion og tilføje undermapper for hver overlay. Dette giver os mulighed for at teste QA med en QA datasæt. XML før du rører ved produktionen implementering.
:::
---

## 3. Netværk: Service og Ingress
At udsætte din ERDDAP™ pod til nettet, du har brug for en tjeneste til at lede intern klyngetrafik, og en Ingress til at binde det til et offentligt DNS navn.

Opret en fil ved navn `service.yaml` :
```yaml
apiVersion: v1
kind: Service
metadata:
  name: erddap-service
spec:
  selector:
    app: erddap
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

Opret en fil ved navn `ingress.yaml` :
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: erddap-ingress
  labels:
    app: erddap
  annotations:
    spec.ingressClassName: nginx
    nginx.ingress.kubernetes.io/app-root: /erddap
    # This app-root allows us to just use the deployment url without "/erddap" when navigating to the URL.
    cert-manager.io/cluster-issuer: "<your-cluster-issuer>"
    # Use this if your IT has set up a certificate manager on the Kubernetes cluster for TLS handshakes/https. This is the name of the `ClusterIssuer` that finds the encrypted secrets.
spec:
  tls:
    - hosts:
        - erddap.your-institution.edu
  rules:
  - host: erddap.your-institution.edu
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: erddap-service
            port:
              name: http
```
---
## 4. Håndtering af miljø med Kustomize
Som din implementering vokser, styre individuelle YAML filer til forskellige miljøer (F.eks. QA vs. produktion) Det bliver svært. Kustomize giver dig mulighed for at definere en "Base" konfiguration og derefter anvende "Overlays" til tweak indstillinger for specifikke miljøer. I dit GitHub arkiv, organisere filerne som følger:

```text
erddap/
├── base/
│   ├── datasets.xml
│   ├── setup.xml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── pvc.yaml
│   └── kustomization.yaml
└── overlays/
    ├── qa/
    │   ├── datasets.xml
    │   ├── setup.xml
    │   ├── deployment.yaml
    │   ├── ingress.yaml
    │   └── kustomization.yaml
    └── production/
        ├── deployment.yaml
        ├── ingress.yaml
        └── kustomization.yaml
```

Opret `kustomization.yaml` fil til at indsamle alle de ressourcer og kort din brugerdefinerede opsætning og datasæt XML-filer. Disse vil blive overført til din ERDDAP™ Docker billede, når indsat, så du kan style din ERDDAP™ side og tilføje datasæt fra dit GitHub-arkiv, mens du lader `kustomize` Kortlæg dem til din udsendelse.

#### Base ( `base / kustomization.yaml` ) 
Basen kustomisering simpelthen bundter dine kerneressourcer deles på tværs af overlejringer. Vi beholder produktionen ` datasets.xml ` og `setup.xml` i basen og kun opdatere disse efter test på QA.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: <your-erddap-namespace>
configMapGenerator:
- name: setup-xml
  files:
  - setup.xml
- name: datasets-xml
  files:
  - datasets.xml
resources:
- deployment.yaml
- service.yaml
- pvc.yaml
#### Overlays (`overlays/{qa,production}/kustomization.yaml`)
The overlay points to the base and adds environment-specific changes to allow testing in QA before updating the production deployment. 

Here's an example of the QA overlay that patches onto base:
```yaml
apiVersion: kustomize.config.k8s.io / v1beta1
art: Kustomisering
navnerum: <your-erddap-namespace> 
ressourcer:
- .. /.. / base
- ingress.yaml
ConfigMapGenerator:
- navn: setup- xml
adfærd: Erstat # Denne override vil bruge den lokale opsætningsfil med logolinket fra QA URL.
filer:
  - setup.xml
- navn: datasæt- xml
adfærd: erstatte # Denne overriden vil bruge de lokale datasæt xml til at opdatere datasæt xml i QA implementering.
filer:
  -  datasets.xml 
depotplastre:
- sti: deployment.yaml
namePrefix: q-
etiketter:
- includeSelectors: true
par:
miljø: qa
```

And here's the corresponding Production `kustomization`:
```yaml
apiVersion: kustomize.config.k8s.io / v1beta1
art: Kustomisering
navnerum: <your-erddap-namespace> 
ressourcer:
- .. /.. / base
- ingress.yaml
depotplastre:
- sti: deployment.yaml
```

:::info
In the case of the production overlay, the only thing patching onto base is the ingress. The `datasets` and `setup` XML files from base will map to the production deployment.
:::

#### Apply the deployment
Now apply the configuration using `kustomize`:
| Env | Command |
| --- | --- |
| QA | `kubectl apply -k overlays/qa/ --server-side=true` |
| Production | `kubectl apply -k overlays/production/ --server-side=true` |

:::note
Make sure you are in the right namespace and context before applying the config. The namespace and contexts are set up by your IT Kubernetes administrator. QA typically uses the `qa-` prefix.
:::

:::tip
Adding the flag `--server-side=true` is critical once your datasets.xml file grows larger than 256kB. The API has a file size limit so this work needs to be passed off to the cluster rather than the API.
:::

Check the status of your deployment:
`kubectl get pods`

---
## 5. Dataset XML Generation in Kubernetes
 Adding new datasets to ERDDAP™ requires generating an XML block for the `datasets.xml` file. ERDDAP™ ships with two interactive utilities, `GenerateDatasetsXml.sh` and `DasDds.sh`, which you can run directly inside your active pod.

 ### Step 1: Generate the XML
   - Find the pod ID: `kubectl get pods`
   - Exec into the pod and run the generator script: `kubectl exec -it <erddap-pod-id> -- bash -c "cd /usr/local/tomcat/webapps/erddap/WEB-INF && ./GenerateDatasetsXml.sh"`
   - Follow the interactive prompts, making sure to use the path inside the Docker container that maps to your volume mount: `/erddapData/my_new_dataset`
   - Copy the resulting XML output to your `datasets.xml` in your repository and to the `datasets.xml` in your volume mount. After we validate the XML, we can redeploy and the config will map the new `datasets.xml` file to your deployment.

### Step 2: Validate the new Dataset XML
Before restarting the entire deployment, test that ERDDAP™ can successfully read your new XML configuration using the `DasDds.sh` script.
  - Ensure your updated `datasets.xml` is saved to your mounted config directory.
  - Run the validation script: `kubectl exec -it <erddap-pod-id> -- bash -c "cd /usr/local/tomcat/webapps/erddap/WEB-INF && ./DasDds.sh"`
  - Enter the `datasetID` you just created in the last step.
  - If the XML is valid, the script will print the `.das` and `.dds` structure to your terminal. If there are errors, use the output to troubleshoot and correct your `datasets.xml`. Repeat steps 1 and 2 until there are no more errors.

  ### Step 3: Apply the Changes
  Once validated, restart your deployment so ERDDAP™ can ingest the new configurations: 
  `kubectl rollout restart deployment/erddap-deployment`

  ---

### Useful `kubectl` commands for debugging

| Command | Purpose |
| --- | --- |
| `kubectl port-forward <erddap-pod-id> 8080:8080` | Forward the pod's port to your local machine (`http://localhost:8080/erddap`) for testing before modifying Ingress. |
| `kubectl logs <erddap-pod-id>` | View the Tomcat/Catalina startup logs to diagnose immediate crash loops. |
| `kubectl describe pod <erddap-pod-id>` | Check for volume mounting errors or insufficient resource limits. |
| `kubectl get ingress erddap-deployment -n <your_erddap_namespace> -o yaml` | Check ingress connections. |
| `kubectl get endpoints erddap-deployment -n <your_erddap_namespace> -o yaml` | Check your endpoint connections. |
| `kubectl describe svc erddap-deployment -n <your_erddap_namespace>` | Check service IPs and ports. |
---

### Notes
This is only one way of deploying ERDDAP™ using Kubernetes, and is the way we have deployed the [ERDDAP](https://erddap.riddc.brown.edu/erddap/index.html) associated with the [Rhode Island Data Discovery Center](https://riddc.brown.edu/). We use the manifest approach with `kustomize` so it's easier to understand all the connections and we still get the benefits of using overlays and testing on QA. Helm Charts is another viable approach, but would use a completely different configuration approach. 
