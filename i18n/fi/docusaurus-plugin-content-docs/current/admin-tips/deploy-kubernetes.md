# Miten käynnistät ERDDAP™ "Kubernetes"

Käyttöönotto ERDDAP™ Kubernetes tarjoaa skaalautuvan ja joustavan ympäristön datapalvelimellesi. Tämä opas kattaa keskeiset osat, joita tarvitaan ERDDAP™ Käyttämällä standardia Kubernetes manifestit, mukaan lukien jatkuvan varastoinnin hallinta, sovelluksen käyttöönotto, verkottumisen konfigurointi ja uusien tiedostojen XML:ien luominen suoraan klusterin sisältä.

## Edellytykset
Ennen kuin aloitat, varmista:
- Juokseva Kubernetes-rykelmä
-  `kubektli` asennettu ja määritetty kommunikoimaan klusterisi kanssa
- Varastontarjoaja, joka pystyy luomaan pysyviä määriä (PV) 
- Sinun `setup.xml` sekä ` datasets.xml ` valmiina asennettavaksi
-----

## 1. Pysyvä varastointi (PVC) 
 ERDDAP™ vaatii jatkuvaa tallennusta säilyttää välimuistin tiedostoja, lokit, ja ilmoittaa koko kapseli käynnistää uudelleen. a `PersonalVolumeClaim`   (PVC) varmistaa, että `bigPentDirectory`   (jossa ERDDAP™ tallentaa luodut tiedot) ei mene hukkaan, jos kapseli kaatuu. Tämä määrä voidaan liittää myös tietojen tallennuspaikkaan, jossa raakadatatiedostot elävät.

Luo tiedosto nimeltä `PVc.yaml` Näin:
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

:::kärki
 **Huom:** Varastontarjoajan on perustettava määrä vaatimus Kubernetes klusteri ja antaa sinulle `storageClassName` Ennen kuin saat yhteyden siihen.
:::

----

## 2. ERDDAP™ Käyttöönotto
Käyttöönotto manifesti hallinnoi ERDDAP™ Itse kapseli. Suosittelemme käyttämään virallista erddap/erddap Docker-kuvaa pitkän aikavälin tuella.

:::info
Marraskuusta 2026 alkaen, [v2.31.3](https://github.com/erddap/erddap/pkgs/container/erddap) oli viimeisin versio. On viisasta ottaa ajoittain uudelleen käyttöön turvallisuusriskit.
:::

Tässä konfiguraatiossa injektoimme keskeisiä ympäristömuuttujia aikavyöhykeasetuksiin, varmistamme, että Tomcatilla on oikeat luku-/kirjoitusoikeudet tallennustilavuuteen, ja kerromme ERDDAP™ miten oikein ohjata URL kun istuu takana Kubernetes Ingress. Kiinnitämme myös PVC `/erddapData`   (oletus `bigPentDirectory` ) . Koska v2.31 kuvan tulopiste toimii `cown - R` 8. `/usr/local/tomcat/content/erddap` ja poistuu epäonnistuessa, joten luku-vain asetukset ( `setup.xml` , ` datasets.xml ` ) ei voida asentaa suoraan sinne. Sen sijaan `kopioikonfig` init kontti asentaa ConfigMaps alla `/erddap-config` ja kopioida molemmat tiedostot `Sisällys` tilavuus ennen ERDDAP Kontti alkaa.

Luo tiedosto nimeltä `käyttöönotto.yaml` :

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
-  **TZ** : Asettaa aikavyöhykkeen Tomcat-palvelimelle ja ERDDAP™ lokit.

-  **TOMCAT USER ID & TOMCAT GROUP ID** : Oletuksena, ERDDAP™ Säiliö pitää Tomcatia tietynä käyttäjänä. Jos /erddapDataan asennettu jatkuva tilavuus on toisen käyttäjän/ryhmän tunnisteen omistuksessa isäntämuistissa, ERDDAP™ kaatuu, koska lupa evätty virheitä. Näiden muuttujien asettaminen pakottaa Tomcatin käyttämään vastaavia tunnuksia.

    :::kärki
Etsi käyttäjäsi UID palvelimelta, jossa NFS-asennus on tällainen: `id-u <your-user_name> ` Tämä palauttaa tarvitsemasi numeroarvon.
    :::

-  ** ERDDAP BaseUrl & ERDDAP BaseHtpsUrl** : Milloin ERDDAP™ Kubernetes palvelu- ja ingressin takana Tomcat uskoo, että se palvelee liikennettä paikallisessahostissa:8080. Nämä muuttujat ohittavat ERDDAP 's sisäinen URL- sukupolvi niin, että linkit (kuten custom logo tai tiedostolinkkejä) oikein ratkaista sinun julkinen verkkotunnus.

:::Huomautus
Jos käytät erillisiä tuotanto- ja QA-ympäristöjä, ole varovainen yksittäisen PVC:n jakamisessa. Välimuistitietojen muuttaminen tai poistaminen yhdessä ympäristössä vaikuttaa välittömästi toiseen. Hoidamme tätä käyttämällä käyttöönotto päällekkäin QA ja Production ja lisäämällä alikansioita kunkin päällekkäin. Tämän avulla voimme testata QA-tiedostoilla. XML ennen tuotannon käyttöönottoa.
:::
---

## 3. Verkostoituminen: Palvelu ja sisääntulo
Paljastaa ERDDAP™ Kapseli verkkoon, tarvitset palvelun reitin sisäisen klusteriliikenteen, ja Ingress sitoa sen julkisen DNS nimi.

Luo tiedosto nimeltä `service.yaml` :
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

Luo tiedosto nimeltä `ingress.yaml` :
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
## 4. Ympäristöjen hallinta Kustomizella
Kun käyttöönotto kasvaa, hallita yksittäisiä YAML-tiedostoja eri ympäristöissä (Esimerkiksi, QA vs. tuotanto) tulee virhealtis. Kustomize avulla voit määritellä "Base"-konfiguraation ja sitten soveltaa "Overlays" muuttaa asetuksia tiettyjen ympäristöjen. Järjestä tiedostot GitHub-arkistossasi seuraavasti:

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

Luo `kustomization.yaml` tiedosto kerätä kaikki resurssit ja kartoittaa mukautetun asetukset ja tiedostot XML-tiedostoja. Nämä menevät sinun ERDDAP™ Docker-kuva, kun käytössä, jotta voit tyylittää ERDDAP™ sivu ja lisää tiedostoja GitHub-arkistosta `kustomize` Kartoita heidät.

#### Perus ( `emäs/kustomisation.yaml` ) 
Base kustomisation yksinkertaisesti niputtaa ydinresurssit jaettu päällekkäin. Pidämme tuotannon. ` datasets.xml ` sekä `setup.xml` Perussa ja päivittää näitä vasta testauksen jälkeen QA.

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
laji: Kustomointi
nimitila: <your-erddap-namespace> 
resurssit:
- ../../perus
- ingress.yaml
ConfigMapGenerator:
- nimi: setup-xml
käyttäytyminen: korvata # Tämä ohitus käyttää paikallista asetustiedostoa logolinkki QA URL.
tiedostot:
  - setup.xml
- nimi: tietoaineistot-xml
käyttäytyminen: korvata # Tämä ohitus käyttää paikallisia tiedostoja xml päivittää tietoaineistot xml QA käyttöönotto.
tiedostot:
  -  datasets.xml 
Laastarit:
- polku: käyttöönotto.yaml
nimiPrefix: qa-
etiketti:
- sisältääValikoijat: totta
Pari:
ympäristö: qa
```

And here's the corresponding Production `kustomization`:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
laji: Kustomointi
nimitila: <your-erddap-namespace> 
resurssit:
- ../../perus
- ingress.yaml
Laastarit:
- polku: käyttöönotto.yaml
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
