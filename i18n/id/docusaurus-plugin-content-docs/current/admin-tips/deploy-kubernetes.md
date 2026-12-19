# Bagaimana cara menyebarkan ERDDAP™ pada Kubernetes

Menyebarkan ERDDAP™ pada Kubernetes menyediakan lingkungan yang dapat dipersempit dan stabil bagi server data Anda. Panduan ini mencakup komponen penting yang diperlukan untuk host ERDDAP™ menggunakan manifestasi standar Kubernetes, termasuk mengelola penyimpanan persisten, menyebarkan aplikasi, mengatur jaringan, dan menghasilkan data XML langsung dari dalam cluster.

## Prasyarat
Sebelum Anda mulai, pastikan Anda memiliki:
- Sebuah cluster berjalan Kubernetes
-  `kubectl` terpasang dan dikonfigurasi untuk berkomunikasi dengan cluster Anda
- Penyimpanan provisioner yang mampu membuat Solusi Ketepatan (PVs) 
- Anda `setup.xml` dan ` datasets.xml ` siap dikait
-----

## Penyimpanan yang gigih (PVC) 
 ERDDAP™ membutuhkan penyimpanan persisten untuk mempertahankan berkas cache, log, dan state across pod restarts. Menggunakan `Persistent VolumeClaim`   (PVC) memastikan bahwa Anda `Big ParentDirektori`   (dimana ERDDAP™ menyimpan data yang dihasilkan) tidak hilang jika pod turun. Volume ini juga dapat dihubungkan ke lokasi penyimpanan data Anda di mana berkas data mentah akan hidup.

Membuat berkas bernama `pvc.yaml` like so:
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
 **Catatan:** Penyedia penyimpanan Anda perlu mengatur klaim volume pada cluster Kubernetes dan memberi Anda `nama kelas` sebelum kau bisa terhubung dengannya.
:::

----

## 2. ERDDAP™ Penyebaran
Pengisian muatan mengelola ERDDAP™ Pod itu sendiri. Kami sarankan menggunakan gambar resmi erddap / erddap Docker dengan dukungan jangka panjang.

:::info
Pada November 2026, [v2.31.3](https://github.com/erddap/erddap/pkgs/container/erddap) adalah versi terbaru. Adalah bijaksana untuk kembali menyebarkan kadang-kadang untuk menjaga dengan kerentanan keamanan.
:::

Dalam konfigurasi ini, kami menyuntikkan variabel lingkungan kunci untuk menangani pengaturan zona waktu, pastikan Tomcat memiliki hak akses baca / tulis untuk volume penyimpanan, dan kirim ERDDAP™ bagaimana untuk benar rute URL ketika duduk di belakang sebuah Kubernetes Ingress. Kami juga memasang PVC ke `/ erddapData`   (baku `Big ParentDirektori` ) Sejak v2.31 gambar entrypoint berjalan `chown -R` nyala `/ usr / local / tomcat / content / erddap` dan keluar pada saat gagal, sehingga configmapel hanya baca-saja ( `setup.xml` , ` datasets.xml ` ) tidak dapat dipasang disana secara langsung. Sebaliknya, `copy- config` init kontainer mount ConfigMaps di bawah `/ erddad-config` dan menyalin kedua berkas ke dalam `isi / erddap` volume sebelum ERDDAP Kontainer dimulai.

Membuat berkas bernama `Pengisian.` :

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
-  **TZ** : Mengatur zona waktu untuk server Tomcat dan ERDDAP™ log.

-  **TOMCAT _ USER _ ID & TOMCAT _ GROUP _ ID** : Secara default, ERDDAP™ kontainer menjalankan Tomcat sebagai pengguna tertentu. Jika volume yang gigih dikait ke / erddapData dimiliki oleh ID grup / pengguna berbeda pada sistem penyimpanan host Anda, ERDDAP™ akan kecelakaan karena izin ditolak kesalahan. Mengatur variabel ini memaksa Tomcat untuk menjalankan dengan ID yang cocok.

    :::tip
Cari UID pengguna Anda di server di mana kait NFS seperti ini: `id -u <your-user_name> ` Ini akan mengembalikan nilai numerik yang kau butuhkan.
    :::

-  ** ERDDAP _ BaseUrl & ERDDAP _ BaseHttpsUrl** : Ketika ERDDAP™ berjalan di Kubernetes belakang Layanan dan Ingress, Tomcat berpikir itu adalah melayani lalu lintas di localhost: 8080. Variabel ini override ERDDAP pembuatan URL internal sehingga link (like your custom logo or dataset links) benar-benar menyelesaikan ke publikasi Anda menghadap nama domain.

:::catatan
Jika Anda berjalan terpisah Produksi dan lingkungan QA, berhati-hatilah tentang berbagi PVC tunggal. Mengubah atau menghapus data cached di satu lingkungan akan segera mempengaruhi yang lain. Kami mengelola ini menggunakan lapisan penyebaran untuk QA dan Produksi dan menambahkan subfolder untuk setiap overlay. Hal ini memungkinkan kita untuk menguji QA dengan data QA. XML sebelum menyentuh penyebaran produksi.
:::
---

## 3.
Untuk mengekspos Anda ERDDAP™ pod ke web, Anda perlu layanan untuk rute lalu lintas kelompok internal, dan Ingress untuk mengikatnya ke nama DNS publik.

Membuat berkas bernama `Service.yaml` :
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

Membuat berkas bernama `Mechanss.yaml` :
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
## Kelola Lingkungan dengan Kustomi
Sebagai penyebaran Anda tumbuh, mengelola individu berkas YAML untuk lingkungan yang berbeda (Misalnya, QA vs Produksi) menjadi salah - rentan. Kustomi memungkinkan Anda untuk mendefinisikan sebuah konfigurasi "Dasar" dan kemudian menerapkan "Overplain" untuk tweak pengaturan untuk lingkungan tertentu. Dalam repositori GitHub Anda, tata berkas sebagai berikut:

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

Buat `kustomization.yaml` berkas untuk mengumpulkan semua sumber daya dan peta pengaturan suai dan tata data berkas XML Anda. Ini akan masuk ke Anda ERDDAP™ Gambar docker ketika dikerahkan sehingga Anda dapat gaya Anda ERDDAP™ halaman dan tambahkan dataset dari repositori GitHub anda ketika membiarkan `kustomi` peta mereka untuk penyebaran Anda.

#### Dasar ( `base / kustoomization.yaml` ) 
Dasar kustoisasi hanya bundles sumber daya inti Anda berbagi di overlay. Kami terus produksi ` datasets.xml ` dan `setup.xml` di pangkalan dan hanya update ini setelah pengujian di QA.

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
apiversion: kustoomize.config.k8S.io / v1beta1
jenis: kustomisasi
namespace: <your-erddap-namespace> 
Sumber daya:
- .. /.. / dasar
- Mechanss.yaml
konfigurasi MapGenerator:
- nama: setup -xml
perilaku: ganti # override ini akan menggunakan berkas setup lokal dengan link logo dari URL QA.
berkas:
  - setup.xml
- nama: datasets-xml
perilaku: ganti # override ini akan menggunakan dataset xml lokal untuk memperbarui data xml dalam penyebaran QA.
berkas:
  -  datasets.xml 
patch:
- Path: Deplatyment.yaml
namePrefix: qa
label:
- Include Selectors: true
pasangan:
lingkungan: qa
```

And here's the corresponding Production `kustomization`:
```yaml
apiversion: kustoomize.config.k8S.io / v1beta1
jenis: kustomisasi
namespace: <your-erddap-namespace> 
Sumber daya:
- .. /.. / dasar
- Mechanss.yaml
patch:
- Path: Deplatyment.yaml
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
