# Wie zu implementieren ERDDAP™ über Kubernetes

Einsatz ERDDAP™ on Kubernetes bietet eine skalierbare, belastbare Umgebung für Ihren Datenserver. Dieser Leitfaden behandelt die wesentlichen Komponenten, die zum Hosten erforderlich sind ERDDAP™ Verwendung von Standard-Kubernetes-Manifesten, einschließlich der Verwaltung von persistentem Speicher, der Bereitstellung der Anwendung, der Konfiguration von Netzwerken und der Generierung neuer XML-Datensätze direkt aus dem Cluster.

## Voraussetzungen
Bevor Sie beginnen, stellen Sie sicher, dass Sie:
- Ein laufender Kubernetes Cluster
-  `kubectl` installiert und konfiguriert, um mit Ihrem Cluster zu kommunizieren
- Ein Storage Provisioner, der in der Lage ist, Persistente Volumes zu erstellen (PV) 
- Ihr `setup.xml` und ` datasets.xml ` montierbar
------

## 1. Dauerhafte Lagerung (PVC) 
 ERDDAP™ erfordert persistenten Speicher, um Cache-Dateien, Protokolle und den Status über Pod-Neustarts hinweg zu pflegen. Verwendung von a `PersistentVolumeClaim`   (PVC) stellt sicher, dass Ihre `bigParentDirektorat`   (wo ERDDAP™ speichert seine generierten Daten) ist nicht verloren, wenn ein Pod untergeht. Dieses Volume kann auch mit Ihrem Datenspeicherort verknüpft werden, an dem die Rohdatendateien gespeichert werden.

Erstellen einer Datei namens `pvc.yaml` wie folgt:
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

:::Spitze
 **Anmerkung:** Ihr Speicherprovider muss den Volumenanspruch auf dem Kubernetes-Cluster einrichten und Ihnen die `storageClassName` Bevor Sie sich damit verbinden können.
:::

-----

## 2. Die ERDDAP™ Entsendung
Das Deployment Manifest verwaltet die ERDDAP™ Pod selbst. Wir empfehlen die Verwendung des offiziellen erddap/erddap Docker-Images mit Langzeitunterstützung.

:::Infos
Ab November 2026, [v2.31.3](https://github.com/erddap/erddap/pkgs/container/erddap) Es war die neueste Version. Es ist ratsam, gelegentlich erneut bereitzustellen, um mit Sicherheitslücken Schritt zu halten.
:::

In dieser Konfiguration fügen wir wichtige Umgebungsvariablen ein, um die Zeitzoneneinstellungen zu handhaben, sicherzustellen, dass Tomcat über die richtigen Lese- / Schreibberechtigungen für das Speichervolumen verfügt, und sagen ERDDAP™ Wie man URLs richtig leitet, wenn man hinter einem Kubernetes-Ingress sitzt. Wir montieren auch das PVC zum `/erddapData`   (Ausfall `bigParentDirektorat` ) Seit v2.31 läuft der Bildeintrittspunkt `Schnitt — R` am `/usr/local/tomcat/content/erddap` und Exits bei Ausfall, also die schreibgeschützten ConfigMaps ( `setup.xml` , ` datasets.xml ` ) kann dort nicht direkt montiert werden. Stattdessen a `copy-config` init container mountet die ConfigMaps unter `/erddap-config` und kopiert beide Dateien in die `Inhalt/Erddap` Volumen vor dem ERDDAP Container startet.

Erstellen einer Datei namens `deployment.yaml` :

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
-  **TZ** : Legt die Zeitzone für den Tomcat-Server fest und ERDDAP™ Logarithmus.

-  **TOMCAT USER ID und TOMCAT GROUP ID** Standardmäßig ist die ERDDAP™ Container läuft Tomcat als ein bestimmter Benutzer. Wenn das auf /erddapData gespeicherte persistente Volume einer anderen Benutzer-/Gruppen-ID auf Ihrem Host-Speichersystem gehört, ERDDAP™ wird abstürzen aufgrund der Erlaubnis verweigert Fehler. Das Setzen dieser Variablen zwingt Tomcat, mit den passenden IDs zu laufen.

    :::Spitze
Finden Sie Ihre Benutzer-UID auf dem Server, auf dem das NFS-Halter so ist: `id -u <your-user_name> ` Dies gibt den numerischen Wert zurück, den Sie benötigen.
    :::

-  ** ERDDAP baseUrl & ERDDAP baseHttpsUrl** : Wann ERDDAP™ läuft in Kubernetes hinter einem Service und einem Ingress, Tomcat glaubt, dass es Traffic auf localhost: 8080 bedient. Diese Variablen überschreiben ERDDAP interne URL-Generierung, damit Links (wie Ihr benutzerdefiniertes Logo oder Dataset Links) korrekt auf Ihren öffentlich zugänglichen Domainnamen auflösen.

:::Anmerkung:
Wenn Sie separate Produktions- und QA-Umgebungen ausführen, seien Sie vorsichtig, wenn Sie ein einzelnes PVC teilen. Das Ändern oder Löschen von zwischengespeicherten Daten in einer Umgebung wirkt sich sofort auf die andere aus. Wir verwalten dies mit Bereitstellungs-Overlays für QA und Produktion und Hinzufügen von Unterordnern für jedes Overlay. Dies ermöglicht es uns, QA mit einem QA-Datensatz zu testen. XML vor dem Berühren der Produktionsbereitstellung.
:::
---

## 3. Vernetzung: Service und Ingress
um Ihre ERDDAP™ Pod zum Web, benötigen Sie einen Dienst, um internen Clusterverkehr zu leiten, und einen Ingress, um ihn an einen öffentlichen DNS-Namen zu binden.

Erstellen einer Datei namens `service.yaml` :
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

Erstellen einer Datei namens `ingress.yaml` :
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
## 4. Management von Umgebungen mit Kustomize
Wenn Ihre Bereitstellung wächst, verwalten Sie individuelle YAML-Dateien für verschiedene Umgebungen (z. B. QA vs. Produktion) wird fehleranfällig. Mit Kustomize können Sie eine "Base"-Konfiguration definieren und dann "Overlays" anwenden, um Einstellungen für bestimmte Umgebungen zu optimieren. Organisieren Sie die Dateien in Ihrem GitHub-Repository wie folgt:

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

Erstellen Sie `kustomization.yaml` Datei, um alle Ressourcen zu sammeln und Ihre benutzerdefinierte Einrichtung und Datensätze XML-Dateien abzubilden. Diese werden in deine ERDDAP™ Docker-Image bei der Bereitstellung, damit Sie Ihre ERDDAP™ Seite und fügen Sie Datensätze aus Ihrem GitHub-Repository hinzu, während Sie `Kustomisierung` ordnen Sie sie Ihrem Einsatz zu.

#### Basis ( `base/kustomization.yaml` ) 
Die Basis-Kustomisierung bündelt einfach Ihre Kernressourcen, die über die Overlays verteilt sind. Wir halten die Produktion ` datasets.xml ` und `setup.xml` in der Basis und aktualisieren Sie diese nur nach dem Testen auf QA.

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
apiVersion: kustomize.config.k8s.io/v1beta1
Art: Kustomisierung
Namespace: <your-erddap-namespace> 
Mittel:
- ../../Basis
- ingress.yaml
configMapGenerator:
- Name: setup-xml
Verhalten: Ersetzen # Dieser Override verwendet die lokale Setup-Datei mit dem Logo-Link von der QA-URL.
Dateien:
  - setup.xml
- Name: datasets-xml
Verhalten: Ersetzen # Dieser Override verwendet die lokalen Datensätze xml, um die Datensätze xml in der QA-Bereitstellung zu aktualisieren.
Dateien:
  -  datasets.xml 
Pflaster:
- Pfad: deployment.yaml
namePrefix: qa-
Etiketten:
- includeSelectors: true
Paar:
Umwelt: qa
```

And here's the corresponding Production `kustomization`:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
Art: Kustomisierung
Namespace: <your-erddap-namespace> 
Mittel:
- ../../Basis
- ingress.yaml
Pflaster:
- Pfad: deployment.yaml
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
