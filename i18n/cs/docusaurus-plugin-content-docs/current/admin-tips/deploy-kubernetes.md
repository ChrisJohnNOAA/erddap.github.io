# Jak nasadit ERDDAP™ na Kubernetes

Uvolnění ERDDAP™ na Kubernetes poskytuje škálovatelné, odolné prostředí pro váš datový server. Tato příručka se vztahuje na základní komponenty potřebné k umístění ERDDAP™ pomocí standardních souborů Kubernetes, včetně správy perzistentního úložiště, nasazení aplikace, konfigurování sítí a generování nových XML datových souborů přímo uvnitř clusteru.

## Předpoklady
Než začnete, ujistěte se, že máte:
- Běžící kubernetes cluster
-  `kubectl` nainstalován a nakonfigurován pro komunikaci s clusterem
- Zásobník pro skladování schopný vytvářet perzistentní objemy (Ventily) 
- Vaše `setup.xml` a ` datasets.xml ` připraven k montáži
-----

## 1. Perzistentní skladování (PVC) 
 ERDDAP™ vyžaduje trvalé ukládání pro správu cache souborů, logů, a stav přes modul restartuje. Použití `PersistentVolumeClaim`   (PVC) zajistí, že `bigParentDirectory`   (kde ERDDAP™ ukládá svá generovaná data) není ztracen, pokud modul půjde dolů. Tento objem může být také spojen s umístěním vašeho úložiště dat, kde budou surové datové soubory žít.

Vytvořit soubor s názvem `pvc.yaml` takhle:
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

:::špička
 **Poznámka:** Váš zásobník úložiště bude muset nastavit hlasitost nárok na kubernetes cluster a dát vám `SkladbaClassName` než se k němu připojíš.
:::

-- --

## 2. ERDDAP™ Nasazení
Manifest nasazení řídí ERDDAP™ Sám modul. Doporučujeme použít oficiální erddap / erddap Docker obrázek s dlouhodobou podporou.

:::info
Od listopadu 2026 [v2.31.3](https://github.com/erddap/erddap/pkgs/container/erddap) byla poslední verze. Je moudré občas se znovu nasadit, aby bylo dosaženo bezpečnostních zranitelností.
:::

V této konfiguraci vkládáme klíčové proměnné prostředí, abychom řešili nastavení časového pásma, zajistíme, aby Tomcat měl správná oprávnění ke čtení / zápisu pro objem úložiště, a řekneme ERDDAP™ jak správně směrovat URL, když sedí za Ingress Kubernetes. Také jsme namontovali PVC na `/ erddapData`   (výchozí `bigParentDirectory` ) Od v2.31 běží vstupní bod obrazu `chown -R` n `/ usr / lokální / tomcat / content / erddap` a vystoupí při selhání, takže ConfigMaps pouze pro čtení ( `setup.xml` , ` datasets.xml ` ) nelze tam montovat přímo. Místo toho `copy- config` init kontejner montuje KonfigMaps pod `/ erddap- config` a zkopíruje oba soubory do `obsah / erddap` objem před ERDDAP Kontejner začíná.

Vytvořit soubor s názvem `Rozmístění.` :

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
-  **TZ** : Nastaví časové pásmo pro server Tomcat a ERDDAP™ záznamy.

-  **TOMCAT _ USER _ ID & TOMCAT _ GROUP _ ID** : Ve výchozím nastavení ERDDAP™ Kontejner vede Tomcat jako konkrétní uživatel. Pokud je trvalý objem namontovaný na / erddapData vlastněn jiným uživatelem / skupinou ID v hostitelském úložišti, ERDDAP™ bude havárie kvůli povolení odepřených chyb. Nastavení těchto proměnných Tomcat nutí běžet s odpovídajícími ID.

    :::špička
Najděte si uživatelské UID na serveru, kde je montáž NFS takto: `id- u <your-user_name> ` . To vrátí numerickou hodnotu, kterou potřebujete.
    :::

-  ** ERDDAP _ baseUrl & ERDDAP _ baseHttpsurl** : Kdy ERDDAP™ Tomcat si myslí, že v Kubernetes za Service a Ingress, Tomcat si myslí, že slouží dopravu na místní hostitele: 8080. Tyto proměnné přepsat ERDDAP vnitřní URL generace tak, že odkazy (jako vaše vlastní logo nebo datové odkazy) správně vyřešit název domény, na kterou se obracíte.

:::poznámka
Pokud provozujete samostatné prostředí výroby a QA, buďte opatrní při sdílení jednoho PVC. Upravování nebo mazání cachovaných dat v jednom prostředí bude mít okamžitý vliv na druhé. To zvládáme pomocí překryvů pro QA a Production a přidáním podsložek pro každý překryv. To nám umožňuje testovat na QA pomocí souborů QA. XML než se dotknete nasazení výroby.
:::
---

## 3. Síť: Servis a Ingress
Chcete-li odhalit svůj ERDDAP™ pod na web, potřebujete službu pro trasu vnitřní shlukování provozu, a Ingress vázat na veřejné DNS jméno.

Vytvořit soubor s názvem `service.yaml` :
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

Vytvořit soubor s názvem `ingres.yaml` :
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
## 4. Správa prostředí s Kustomize
Jak vaše nasazení roste, správa jednotlivých souborů YAML pro různá prostředí (např. QA vs. výroba) stane se náchylným k chybě. Kustomize vám umožní definovat konfiguraci "Base" a pak použít "Překryvy" pro dolaďování nastavení pro konkrétní prostředí. V úložišti GitHub uspořádejte soubory takto:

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

Vytvořit `kustomizace.yaml` soubor shromažďovat všechny zdroje a mapovat vlastní nastavení a soubory XML. Tyto budou předány do vašeho ERDDAP™ Docker obrázek při nasazení, takže můžete styl ERDDAP™ page and add datasets from your GitHub repository while let `kustomizeName` zmapujte je do svého nasazení.

#### Základ ( `základna / kustomization.yaml` ) 
Základní kustomizace jednoduše svazuje vaše hlavní zdroje sdílené přes překryvy. Pokračujeme v produkci. ` datasets.xml ` a `setup.xml` na základně a aktualizovat je pouze po testování na QA.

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
druh: Kustomization
jmenný prostor: <your-erddap-namespace> 
zdroje:
- .. /.. / základna
- ingres.yaml
Konfigurátor MapGenerator:
- Název: setup- xml
chování: nahraďte # Tento přepis použije lokální soubor nastavení s odkazem na logo z URL QA.
soubory:
  - setup.xml
- název: datasets- xml
chování: nahradit # Tento přepis použije lokální soubory dat xml pro aktualizaci souborů xml v nasazení QA.
soubory:
  -  datasets.xml 
náplasti:
- cesta: nasazení.
namePrefix: q-
štítky:
- includeSelectors: true
páry:
prostředí: qa
```

And here's the corresponding Production `kustomization`:
```yaml
apiVersion: kustomize.config.k8s.io / v1beta1
druh: Kustomization
jmenný prostor: <your-erddap-namespace> 
zdroje:
- .. /.. / základna
- ingres.yaml
náplasti:
- cesta: nasazení.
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
