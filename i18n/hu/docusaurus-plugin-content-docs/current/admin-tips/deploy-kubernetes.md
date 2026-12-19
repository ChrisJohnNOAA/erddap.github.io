# Hogyan kell telepíteni ERDDAP™ a Kubernetesről

Felszerelés ERDDAP™ a Kubernetes biztosítja a méretezhető, rugalmas környezet az adatszerver. Ez az útmutató a befogadáshoz szükséges alapvető alkotóelemeket tartalmazza. ERDDAP™ a szabványos Kubernetes manifeszteket használva, beleértve a tartós tárolás kezelését, az alkalmazás telepítését, a hálózatépítés konfigurálását, valamint az új adatkészlet XML generálását közvetlenül a klaszterből.

## Előfeltételek
Mielőtt elkezdené, győződjön meg róla, hogy:
- A futó Kubernetes klaszter
-  `kubektl` telepített és konfigurált kommunikálni a klaszter
- Tartós térfogatú tárolóeszköz (PVs) 
- A `szetup.xml` és ` datasets.xml ` használatra kész
--- ---

## 1. Tartós tárolás (PVC) 
 ERDDAP™ Tartós tárolást igényel a gyorsítótár fájljainak, naplóinak és a kapszula újraindításához. A `PersistentVolumeClaim`   (PVC) A `bigParentDirectory`   (ahol ERDDAP™ tárolja a generált adatokat) nem vész el, ha egy kabin lemegy. Ez a mennyiség összekapcsolható az Ön adattároló helyével, ahol a nyers adatfájlok élni fognak.

Létrehoz egy fájl neve `pvc.yaml` így:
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

:::csúcs
 **Megjegyzés:** A raktározónak be kell állítania a Kubernetes klaszter volumenigénylését, és meg kell adnia a `storageClassName` mielőtt kapcsolatba lépnél vele.
:::

-- --

## 2. A ERDDAP™ Alkalmazás
A telepítési lista kezeli a ERDDAP™ Pod magát. Javasoljuk a hivatalos erddap / erddap Docker kép használatát hosszú távú támogatással.

:::információ
2026 novemberétől, [v2.31.3.](https://github.com/erddap/erddap/pkgs/container/erddap) Ez volt a legújabb verzió. Bölcs dolog alkalmanként újra telepíteni, hogy lépést tartson a biztonsági sebezhetőségekkel.
:::

Ebben a konfigurációban a legfontosabb környezeti változókat adjuk be az időzóna beállításainak kezeléséhez, biztosítjuk, hogy a Tomcat a megfelelő olvasási / írási jogosultsággal rendelkezzen a tárolási mennyiséghez, és ERDDAP™ hogyan kell megfelelően útvonalat URL, ha ül mögött egy Kubernetes Inference. A PVC-t is csatlakoztatjuk `/ erddapData`   (alapértelmezés `bigParentDirectory` ) . Mivel v2.31 a kép entrypoint fut `- R` on `/ usr / local / tomcat / content / erddap` és kilép a hiba, így az olvasó- csak konfigurációs Térképek ( `szetup.xml` , ` datasets.xml ` ) közvetlenül nem szerelhető fel. Ehelyett egy `copy- config` az init konténer a ConfigMaps alatt `/ erddap- config` és lemásolja mindkét fájlt a `tartalom / erddap` térfogat ERDDAP A tartály elindul.

Létrehoz egy fájl neve `település.yaml` :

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
-  **TZ** : Beállítja az időzónát a Tomcat szerver és ERDDAP™ naplók.

-  **TOMCAT _ FELHASZNÁLÓ _ ID & TOMCAT _ GROUP _ ID** : Alapértelmezés szerint ERDDAP™ konténer fut Tomcat, mint egy adott felhasználó. Ha a / erddapData-ra szerelt állandó mennyiség egy másik felhasználó / csoport azonosítója tulajdonában van a gazdatesttároló rendszeren, ERDDAP™ a visszautasított hibák miatt összeomlik. Ezen változók beállítása kényszeríti a Tomcat-ot, hogy futtassa a megfelelő személyiket.

    :::csúcs
Keresse meg a felhasználó UID a szerver, ahol az NFS mount ilyen: `ed <your-user_name> ` Ez vissza fogja adni a szükséges numerikus értéket.
    :::

-  ** ERDDAP _ baseUrl & ERDDAP _ baseHttpsUrl** : Mikor ERDDAP™ fut Kubernetes mögött egy szolgáltatás és egy Ingrid, Tomcat úgy gondolja, hogy szolgálja a forgalmat localhost: 8080. Ezek a változók felülbírálják ERDDAP a belső URL generáció, hogy kapcsolódjon (mint az egyedi logó vagy adatkészlet linkek) Helyesen oldja fel a publikusra néző domain nevét.

:::Megjegyzés
Ha Ön fut külön Termelés és QA környezetben, legyen óvatos a megosztás egyetlen PVC. Az egyik környezetben tárolt adatok módosítása vagy törlése azonnal hatással lesz a másikra. Ezt a QA és a Termelés telepítési kereteinek használatával, valamint alkönyvtárak hozzáadásával oldjuk meg. Ez lehetővé teszi számunkra, hogy teszteljük a QA-t egy QA adattárral. XML, mielőtt megérintené a gyártás telepítését.
:::
---

## 3. Hálózat: Szolgáltatás és intolerancia
Hogy felfedje a ERDDAP™ pod az internetre, szükséged van egy Szolgáltatásra a belső klaszterforgalom irányításához, és egy Ingrid-re, hogy egy nyilvános DNS névhez kösse.

Létrehoz egy fájl neve `service.yaml` :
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

Létrehoz egy fájl neve `ingress.yaml` :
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
## 4. Kezelése környezet Kustomize
Ahogy a telepítés növekszik, kezelése egyéni YAML fájlokat különböző környezetben (Például, QA vs. Termelés) Elfajul. Kustomize lehetővé teszi, hogy meghatározza az "alap" konfiguráció, majd alkalmazza az "Overlays" a tweak beállítások adott környezetben. A GitHub adattárában az alábbiak szerint szervezze meg a fájlokat:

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

A `kustomization.yaml` file az összes forrás összegyűjtéséhez és az egyedi beállítások és adatkészletek XML fájljainak feltérképezéséhez. Ezek átkerülnek a... ERDDAP™ Dokkoló kép telepítés után, így a stílus ERDDAP™ page and add datasets from your GitHub repository while let `kustomize` Térkép őket a bevetéshez.

#### Alap ( `bázis / kustomization.yaml` ) 
Az alap kustomization egyszerűen összekapcsolja az alapvető erőforrások megosztva a overlays. Megtartjuk a termelést. ` datasets.xml ` és `szetup.xml` a bázison, és csak frissíteni ezeket után vizsgálat QA.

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
fajta: Kustomization
névtér: <your-erddap-namespace> 
erőforrások:
- .. /.. / bázis
- ingress.yaml
konfiguráló:
- név: setup- xml
Viselkedés: a # Ez a felülírás a helyi beállítási fájlt fogja használni a QA URL logó linkjével.
fájlok:
  - szetup.xml
- név: datasets- xml
viselkedés: helyettesíti # Ez a felülírás a helyi adatok xml frissítésére az adatok xml a QA telepítés.
fájlok:
  -  datasets.xml 
tapasz:
- útvonal: telepítés.
namePrefix: qa-
címkék:
- A kiválasztók közé tartoznak: igaz
pár:
környezet: qa
```

And here's the corresponding Production `kustomization`:
```yaml
apiVersion: kustomize.config.k8s.io / v1beta1
fajta: Kustomization
névtér: <your-erddap-namespace> 
erőforrások:
- .. /.. / bázis
- ingress.yaml
tapasz:
- útvonal: telepítés.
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
