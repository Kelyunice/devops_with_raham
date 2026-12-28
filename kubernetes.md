                    INTERVIEW QUESTIONS

    1- walk me through the k8s control plane architecture-what does each component do, and what happens if the API server goes down for five minutes? 
       do running pods keep serving traffic while the API server is down ? why?what can and cannot happen cluster-wide during that outage. where is 
       cluster state stored , and why is etcd health more critical than the API server's? friend just brief answers without going into details


                  Kubernetes control plane architecture
  
                    Component	                                What it does
               API Server	                    Entry point for all Kubernetes management requests.
               etcd	                          Stores the cluster's state and configuration.
               Scheduler	                    Decides which worker node should run a new Pod.
               Controller Manager	            Ensures the cluster matches the desired state.
               Cloud Controller Manager     	Connects Kubernetes to cloud provider services such as AWS.

                  Worker node components:
                 - Kubelet: Ensures assigned Pods are running.
                 - Kube-proxy: Maintains network rules for Service traffic (where deployed).
                 - Container Runtime: Runs containers, e.g. containerd.


              What happens if the API Server goes down for five minutes?


                     Activity                                             	Expected result
                   Existing Pods	                                        Continue running.
                   Existing application traffic	                          Generally continues.
                   Create new Pods	                                      Not possible through the API.
                   Scale deployments	                                    Cannot be managed through the API.
                   Schedule new Pods	                                    Scheduler cannot access the API to assign them.
                   kubectl commands	                                      Most management commands fail.
                   Existing containers	                                  Continue running unless another issue affects them.


         A. Do running Pods keep serving traffic while the API server is down?

             Yes. Existing Pods can continue running and serving traffic because they run on worker nodes. 
                  They don't need the API server for every request.

        B. What can and cannot happen cluster-wide during the outage?
           - Can happen: Existing Pods continue running, applications serve traffic, and existing network
              rules generally continue working.
           - Cannot reliably happen: Creating or deleting Pods, scaling deployments, updating configurations, 
              scheduling new Pods, or using kubectl to manage the cluster.
        C. Where is cluster state stored?

          In etcd, Kubernetes' distributed key-value database. It stores the cluster's desired and recorded
            state, including information about Pods, Deployments, Services and other resources.

        D. Why is etcd health more critical than API server health?

                Because the API server relies on etcd to read and persist cluster state.
               - API server down: The cluster loses its management interface, but existing workloads
                                  may continue running.
               - etcd down: The API server cannot reliably read or save cluster state, severely 
                            affecting cluster management.
                  Remember: The API server is the management gateway; etcd is the cluster's data store.

 2- what the difference between a deployment, a Rs, and a pod- and why does k8s need all 3 layers 
    instead of just one? if you edit a deploy"s image tag, what actually happens underneath-does it 
    touch the old rs or create a new one? how does this laying enable rolling updates and rollback 
    specifically? Can you have a rs without a deployment managing it? would you ever do that in practice?
    friend brief answers please.

           A. Difference between Deployment, ReplicaSet and Pod
                            Think of them as three management layers:
                    
                    Component	                             Responsibility
                    Deployment	                    Manages application updates and rollbacks.
                    ReplicaSet (RS)	               Ensures the required number of Pods are running.
                    Pod	                           Runs your application container(s).


          B. Why does Kubernetes need all three?
                    Because each has a different responsibility:
                - Deployment: controls the application lifecycle.
                - ReplicaSet: maintains the number of replicas.
                - Pod: actually runs the application.
                  Separating responsibilities makes updates, scaling and recovery easier.

          C. What happens when you change a Deployment's image tag?
                       For example, you change:

                       nginx:1.25 → nginx:1.27

                           Kubernetes:
                     1. Detects the Deployment template has changed.
                     2. Creates a new ReplicaSet for nginx:1.27.
                     3. Gradually creates new Pods.
                     4. Gradually scales down the old ReplicaSet.
                     5. Eventually, the new ReplicaSet manages the desired number of Pods.
                  Important: It creates a new ReplicaSet; it does not simply overwrite the old one.
          
          D. How do rolling updates and rollbacks work?
              - Rolling update: Kubernetes gradually replaces old Pods with new Pods, helping avoid downtime.
              - Rollback: Kubernetes can scale the previous ReplicaSet back up and scale the newer one down.
               The old ReplicaSet is retained (subject to revision history limits), making rollback possible.

          E. Can you have a ReplicaSet without a Deployment?
                   Yes. You can create a ReplicaSet directly using a YAML manifest.

                   Would you do it in practice?

      Usually, no. Deployments are preferred because they provide rolling updates, rollback and easier application management.

                 Remember this for interviews:
                   - Deployment = manages releases.
                   - ReplicaSet = maintains replicas.
                   - Pod = runs containers.

       ==========================================================================================================

                                           NOTES

      we can deploy app using Ec2, lambda , container. In mordern world we use k8s pods which run on the
       back end

      A pod is the smallest unit in k8s and are ephemeral (short living object). Usually a pod can have
      1 or more containers. containers in a pod share the same storage volume and network namespace .

                                 MULTI CONTAINER

      INIT: When you need to download the code, library and dependencies. ones this is done the container
            dies down (e.g connecting the databases,
            libraries and dependencies. Its a temporary container and runs sequentially to the main container.
            It used for setup and health checks

      SIDECAR CONTAINER:here we have the main container which runs the app, since user are doing to accessing
                        the app the logs generated in the process are given to the sidecar container ( logging,
                        monitoring, proxy and security). It has a continuous lifecycle to the main container
                        and runs parallel to the main container.

      interview Question: how do logs collected in one container find itself in another container
      
                        Because both containers are running inside the same pod so the share the same volume.

      Interview Question 2: How do you check the logs when you are running 2 containers inside the same pod?
                         kubectl logs (deployment name) -c (container name)
      ============================================================================================================

                                        JOBS
      - Job is like a pod which can perform activity in a k8s cluster. Jobs are mostly for one time activities .e.g 
      - cronjobs are used for jobs that run regularly on a daily basis. cronjobs create jobs, jobs create
         pods , and the pods perform the particular activity
                         kubectl get cronjobs.batch

      ==========================================================================================================

                                 METRIC SERVER

      - when we have hubernetes object it cannot monitor the metrics so we need metric server to collect 
         metrics from pods/nodes
         
         (CPU, RAM,Disk, etc)
      ==========================================================================================================

                               HPA and VPA

     - HORIZONTAL POS AUTOSCALER:
        It automatically increases or decreases pod counts based on CPU, memory, or custom metrics. For example 
        we have an E-commerce app having website traffic increase during sales. HPA automatically scales pods 
        from 2 - 10 . After traffic reduces HPA scales pods back to save cost. 

        - WHY HPA IS USED
          It handeles sudden traffic spikes
          improve application availability
          To reduce cloud cost during low traffic
          To avoid manual scaling operations
          To maintain stable application performance

          ========================================================================================================

           - start by creating a deployment 
                =>> kubectl create deployment (name) --replicas (number) --image (which image) --dry-run=client -o yaml
                ==>> repeat command > deployment.yml
                =>> kubectl create -f deployment.yml
           - create autoscaling manifest
              =>> kubectl autoscale deployment kely --cpu (if it reach what %) --min 2 --max 10 --dry-run=client -o yaml
              =>> repeat command > hpa.yml
              =>> kubectl create hpa.yml

            to check if hpa works 
             - go back to aws and connect the vm
             - kubectl get po
             -  kubectl exec -it (kely-c5c6cbb59-6c2kg) -- /bin/bash
             - apt update && apt install stress -y && stress -cpu 10
             -  kubectl get po -w to get plus pods ip addres

        Interview Question: after increasing the pods due to high traffic how do you reduce the pods when loads is less?
                               We use stabilising window to provide custom scale down.
                                 here you can use the % base method or you define the value based also
          
    ====================================================================================================================
          HOW IT WORKS
  - HPA monitors metrics from Metric server, it checks CPU/memory utilization and based on threshold it scales Pods automatically.

  - No pod restart and is good for stateless apps

                   VERTICAL POD AUTOSCALER

          It automatically increases or decreases CPU and Memory resources inside pods.

                    WHY VPA IS USED
          - To optimize resource utilization automatically
          - To avoid CPU and memory wastage
          - To prevent application crashes due to insufficient memory
          - To reduce manual resource tuning effort
          - To improve application performance stability.

                   HOW VPA WORKS
          - VPA observes Pod resources usage history
          - It recommends or updates CPU/Memory requests
          - Sometimes Pods are restarted to apply changes and its good for resource-heavy apps
      ===============================================================================================================

    
                           CONFIGMAPS AND SECRETS
           This used when we want to pass like a name or password into a pod.
           we create the configMap first then we inject it into the pod
           The data must not be above 1NB. incase our data is more than 1 MB we use volumes
           if we are using CLI to pass the values we use (fom Literal)
              kubectl create cm kely --from-literal=password=kely02

              or

              kubectl create cm kely --from-file=password=kely02
              
              ( kubectl create cm kely1 --from-literal=user=unice --from-literal=password=test12 --dry-run=client -o yaml)

          ===========================

          secrets don't encrypt data
          it encodes them in Base64

          when a pod is created, the secret is injected

          secrets are not encrypted , only encode so DO NOT PUSH TO GITHUB

          - secrets can be created as ==>> generic
                                      ==>> TLS
                                      ==>> Docker
          ==>> create the manifest file by coping that of configmap ( cp cm-pod.yml secret-pod.yml)
                 kubectl create -f secret-pod.yml
    =================================================================================================================
                             NAMESPACES IN KUBERNETES

       There are 4 types of namespaces in kubernetes
       1- DEFAULT NAMESPACES:
                  It is the default namespace in k8s
       2- KUBE-NODE LEASE:
                  
       3- KUBE-PUBLIC
       4- KUBE-SYSTEM:
               It stores objects that are created by kubernetes
               It is the most important

    ================================================================================================================

                               DAEMONSET   ==>> to delete all resources created at once kubectl delete -f .

       The main purpose of using daemon set is for Logging and monitoring, and for agent installations
        
       It used to create ONLY ONE POD on each worker node. If we create a new node, a pod will be automatically created.
       If we delete an old node, a pd will be automatically removed. DaemonSets will not be removed at any case in real 
       time.
       
       Kube-Proxy is deployed as a DaemonSet in all nodes.

       Daemon Set uses NODEAFFINITY and DEFAULT SCHEDULER to place pods

       we can exec into a pod and create a file from the terminal
            kubectl exec -it (pod name)  -- touch (filename)

            kubectl exec -it pod name -- ls

      ================================================================

      In real life for web tier we use proxy containers which will expose the app to the internet without exposing the real container
                   for app tier we use deployment which will run in the backend
                   for database we use staefulset

      ===================================================================

               STATEFUL SET

      stateful set are pods which stores data permanently:
                       here is s pod dies it comes back with the same name( same storage and identity)
                       pods are created sequentially
                       Each pod is attached to its own persistent volume
                       Each pod gets a fixed name like: mysql-o

        they are used for databases : mySQL, PostgrSQL, MOongo DB,
                          Distributed sytems : Kafka, Zookeeper
                          
      stateless are those which stores data temporarily
    ==============================================================================================================

    
                              PV and PVC (EBS)
        In k8s we have 3 types of volumes 

         1- EMPTYDIR:
               here we have a pod and there exist a folder in the pod which stores the volume. If the pod get deleted 
               the volume also deletes
         2- HOSTPATH
              Here the data is stored in a hostpath which is a node (/path/on/node) > if the pod is deleted , the data 
              remains on the host which is the node. The data here is only available in a single node
         3- Persistent volume and PVC:
              If a user/pod request for a volume (PVC), the claim then creates the PV(storage). PV represents and actual
              storage resource in the cluster. PVC is a request for a storage by a user or a pod.
              
               PVC are where user can select volumes from the group of minimal volumes as per requirements whereas PV is
               a cluster wide group of volumes created by Admin.

               if a user wants to use a volume , they need to create PVC

               Once PVC is created, Kubernetes will bind PV based on request and properties.

               To bound specific PVC to PV use Labels and selector.

               Each PVC is bound to only one PV, even if we have additional storage,

               If we create PVC and No PV is available , so PVC will be on pending state.
               
        interview Question: if you have PVC and PV on the backend and both are not binding how do you troubleshoot them?
                        check if the accessModes of both PVC and PV are matching

                        Inorder to bind the volumes
                                use manifest files from k8s to create both
                                check both accessModes
                                create a deployment


                           KUBERNETES ACCESS MODES

           1- RWO: here single node mount the volume as read-write at a time
           2- ROX : here multiple nodes mount the volume as read-only simultaneously
           3- RWX: Multiple nodes mount the volume as read-write simultaneously
           4- RWOP; The volume to be mounted as read-write by a single pod

           RECLAIM POLICY: This tell what happens to a PV once PVC is deleted
            1- RETAIN: here if PVC is deleted , PV will be available but not reusable(cannot be used ) by any PVC
                                               used for Prod environment

            2- RECYCLE: here if PVC is deleted , PV will be available but DATA will be deleted ( the PV will lose 
                                               it content or data or memory ) dev and local environments

            3- once PVC is deleted , PV will be deleted automatically. Dev environments

          ===================================================================================================================
                              STORAGE CLASSES

           This is a traditional approach  PV AND PVC, In this approach PV and PVC storage is created and increased manually

           With storage classes: here we can have 1 single node with 3 pods . storage classes will automatically provision 
           the storage to pods.

           By using SC , no need to maintain PV. It simplifies storage management and saves time.

           interview Question: how do you increase the volume for pv in the backend?
                              we can go and increase it manually on aws but its not a good idea because if we are having 
                              dynamic scaling why use the static 

          ====================================================================================================================
                                     HELM CHART

            A helm chart is a collection of manifest files. It helps package, deploy, manage, and upgrade, and rollback with ease.
                                  - deployment.yml
                                  - service.yml
                                  - configmap.yml
                                  - secrets.yml
                                  - quotas.yml
                                  - role.yml
                                  - rolebind.yml
                                  - serviceaccount.yml
                                  - ingress.yml
                                  - statefulset.yml
                                  - daemonset.yml
                                  - pdb.yml
                                  - vrd.yml

        With the help of helm charts we can deploy the application, and we can install tools
        It allows the same application to be deployed with different configurations.
        Helm can easily upgrade applications without recreating everything.

         Helm chart has 3 folder
             1- chart.yml/
                helm apiVersion
                helm type

            2- templates/
               all the manifest files are stored in this folder
            3- values.yaml
               where the variables are stored
        ==============================================================================================================
        
           To deploy an app ==>> helm install (release_name) .
                            ==>> kubectl get po
                                 helm uninstall (release_name) .
                            ==>> To rollback helm rollback release_name (revision number)

          Inorder to be able to control EKS cluster we need bastion/jumphost

          =============================================================================================================

                                GitOps WORKFLOW

          1- source of Truth:
                All k8s configurations are stored and managed in Git
          2- Changes starts:
                Any app or infrastructure changes starts with a Git commit
          3- Detect Changes:
                Tools like Argo CD or Flux continuously watch the Git repo
          4- Auto sync:
                The k8s cluster is automatically updated to match the desired state in Git
          5- Self healing:
                If someone changes resources manually. GitOps restores them back to the Git-defined state.
          6- Easy Rollback:
                Reverting to a previous version is as simple as reverting a Git commit
          7- Security and Auditing:
                Every change is tracked through Git history with full visibility
          8- Best use case:
                Managing k8s applications consistently across dev, staging, and production env

                GitOps is a deployment approach where Git acts as the source of truth and automatically keeps k8s 
                clusters synchronized with the desired state stored in Git.
        ===============================================================================================================
                                  CREATE EKS using terraform ===>. to connect to eks cluster we need bastion/jumphost 
                                                                   because nobody can connect directly

                                  2- connect through ssh to the ecs instance
                                  3- sudo -i
                                  4- download 2 dependencies (check eks.sh in all-setupss repo)
                                        kubectl
                                        ekctl
                                  5- install argoCD (use helm-tools.sh in all=setupss reo)
                                     install metric-server
                                     create a separate namespace
                                     install argoCD chart in the namespace created
                                     helm install argocd argo-cd/argo-cd -n argocd
                                     kubectl get all -n argocd
                                     kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}' kubectl get all -n argocd
                                  

                  The jump host is helping you reach the private EKS endpoint. It is not itself the Kubernetes control plane.

                  Jumphost is communicating through eks using kubeconfig ; for this project the kubconfig has the information 
                                                                            to connect to eks cluster
                  Argo CD uses Kubernetes' in-cluster authentication.
                  When Argo CD is installed inside EKS, its application controller runs as a Kubernetes Pod with a ServiceAccount.


                              6- if you want to update any property for any ogject in k8s , use patch
                                 to change how we expose ardoCD server from clusterIP to Loadbalancer
                              7- if there are 100 files and someone modifies 1 file , how do you know which one was modified?
                                 go to your argocd web , click on diff ==>> inline diff and compact diff both enable them
                              8- if we want that each there is a modification it should sync automatically
                                  on web ==>>details ==>> enable auto sync

                              9- How do you upgrade your cluster?
                                 on aws , under cluser infos ==>> actions ==>. upgrade cluster
                                 or
                                 in terraform i modify terraform.tfvars and ==>> terraform apply -auto=approve
                     ===========================================================================

                     To connect to your EKS cluster, you generally need:
                              - AWS CLI installed.
                              - AWS credentials with permission to access the cluster.
                              - kubectl installed.
                              - Network connectivity to the EKS API endpoint.

                    How does Argo CD communicate with EKS?
                              - Argo CD is installed inside the same EKS cluster it manages.
                              - Argo CD manages a different EKS cluster.
                                       Argo CD is installed in EKS cluster A.
                                       Your application runs in EKS cluster B.

                                      Argo CD needs:
                              1. Credentials and appropriate Kubernetes RBAC permissions for cluster B.
                              2. Network connectivity to cluster B's API endpoint.
                              3. The target cluster registered with Argo CD.

          ==============================================================================================================
                                 ARGOCD ARCHITECTURE

            1- API Server
                 application management and status reporting
                 invoking of application operations (e.g. sync, rollback, user-defined actions)
                 repository and cluster credential management (stored as K8s secrets)
                 authentication and auth delegation to external identity providers
                 RBAC enforcement
                 listener/forwarder for Git webhook events
            2- Repository Server (responsible to bring the code from git to arg
                 The repository server is an internal service which maintains a local cache of the Git repository holding the application manifests
            3- Application Controller
                 The application controller is a Kubernetes controller which continuously monitors running applications and compares the current,
                 live state against the desired target state (as specified in the repo). It detects OutOfSync application state and optionally 
                 takes corrective action. It is responsible for invoking any user-defined hooks for lifecycle events (PreSync, Sync, PostSync)
            4- sync Hooks.
                  responsible for self healing, pruning, auto sync


                     if we do kubectl get all -n argocd
              1- argocd-server: to communicate to the UI
              2- argocd-repo-server: to download the code
              3- argocd-redis: To cache the code in the local
              4- argocd-notifications-controller: if you deploy your application through argocd and want to send the notification through slack
              5- argocd-dex-server: if the repo is private it helps in taking care of authentication
              6- argocd-applicationset-controller: helps deploy the resources


          Interview question: if you are deploying your app through argocd but argocd is not able to get the code from github actually, as a 
          devops engineer how do you go troubleshoot this?

          Answer: I go and check the repo-server. If the repo is working but authentication is failing we need to check the logs of dex-server,
                  if all good i check the events

        ======================================================================================================================
                                    K8s CLUSTER UPGRADE
                  There are 3 strategies to upgrade a cluster?
                         1- ROLLING UPDATE
                             here if we have 4 nodes in our cluster. Once we start with the first worker node, the remaining 
                             nodes are serving traffic to users. We cordon the node and make it schelable, then we drain the 
                             node and move the pods to other nodes. when draining i ignore daemonsets
                                         kubectl drain <node-name> --ignore-daemonsets
                             Then we upgrade the version in the backend or replace it. ones done I uncordon the node
                                        kubectl uncordon <node-name>
                             ones done with that node, i move to the next node
                             
                         2- here we cordon all nodes in our cluster and drain them all at once.
                             here there will be down time
                         3- BLUE- GREEN
                           we can decide to create new worker nodes with a higher version than our current version. 
                           we move our workloads and move in into the cluster

                           in k8s max of nodes: 5000
                                  max of pods in node 101
                                  total max 150,000 pods 

                Before doing upgrade we always take a backup through aws backup service (backup plans) ==>> create on-demand backup
                ===================================================================================================================        
                                           SELF HEALING IN ARGOCD
                                           
                          It is enabled by ==>> details ==>> enable self healing at the bottom.
                          this helps when someone modifies anything manually but the source code doesn't have the changes, argocd will automatically 
                          revert to what is stated in the code

        ========================================================================================================================

                                            SECURITY IN K8S
          
          when we send a request, It goes throught the API server, then the API server will authenticate ( verify who is making 
          the request), it will authorize ( check what they are allowed to do) , then it will validate ( validate the request and 
          its data) . The ETCD then stores the changes safely, and sends back success or error.
                    
                Authentication = who is making the request
                Authorization = are you allowed to make such request , the validate

          in order to Authenticate a user we 
                - generate a key using openssl = openssl genra -out dev1.key 2048
                - generate a client sign request = openssl req -new -key dev1.key -out dev1.csr -subj "/CN=dev1/O=group1"
                - generate the cerificate = openssl x509 -req -in dev1.csr -CA ~/.minikube/ca.crt -CAkey ~/.minikube/ca.key -CAcreateserial -out dev1.crt -days 500

                create role
                create rolebinding

                interview Question: how can you give a user the permission to see only a specific cm( specific resource) 
                especially when you so many resources?

                      In the role file we make use of = resourceNames: [""]

                Interview: How can i give permission to the user for all namespaces in the cluster?

                       we use cluster role instead of role
                          kubectl create clusterrole devclusterrole --resource=pods --verb=create, .. --dry-run=client -o yaml > devclusterrole.yaml

                          and also bind it with devclusterrolebinding
        ======================================================================================================================

                                     SERVICE ACCOUNT

            Here if we have maybe Jenkins wants to deploy the app to production namespace.

            service accounts give pods a secure identity to access what they need.

            Pods use service accounts to access cluster resources securely

            Every namespace has a default service account

            custom service accounts should be used for better security.

            service accounts are commonly tested inCKA and CKAD exams

            if we are working with 
                cloud: to access cloud resources
                CI/CD pipeline: for automated deployments and intergrations
                API access: To interact with third-part or internal APIs
                server to server communication: for microservices and backend operations

                kubectl create as jenkins -n prod --dry-run=client -o yaml

                create the role and rolebinding.

                To check the permission for a service account: we use "auth" command
                       kubectl auth can-i list pods --as=sytem:serviceaccount:kube-sytem:jenkins -n prod
      ==================================================================================================

                                  SECURITY CONTEXT

              This is to restrict access of a container.
              Inside a cluster we use RBAC but inside a container we use security context

              - security context helps to block ROOT USER permission
              - It can block every linux command
              - It can be applicable to both container level and pod level
        ============================================================================================================

                            SUPPLY CHAIN MANAGEMENT
          
          There are 3 kinds of images
            1- Traditional Heavy: they are simple to troubleshoot and all OS utilities available. 
               contains package managers , shell, and system libraries prune to vulnersbilities.
            2- Multi-Stage Build: smaller download footprint, separates build tools from runtime.
               The runtime is drastically smaller but still contains minimal utilities like sh and apk.
            3- Distroless Runtime: absolute minimum size, optimized performance, faster pulls.
               zero shell access(bash/sh removed) , preventing attackers from executing commands easilty

            SECURE SOFTWARE SUPPLY CHAIN ON K8S
             1- Artifacts -Build: here we use distroless image
             2- Metadat -inspect: scan the image and generate an SBOM to identify vulnerable libraries-use Trivy or syft
             3- Attestations -verify: Digitally sign the image and prove it came from your authorized CI/CD pipeline. 
                use cosign & Tekton chains.
            4- Policies - allow or block: k8s checks the image signature before allowing the application to run.
              use kyverno or OPA

          Interview question: how do you implement security in k8s.
                               mention all 4 steps

        ===================================================================================================================

                                KUSTOMIZE

              It is used to deploy and app in multiple environments

      ======================================================================================================================
                               DevSevOps

             COREDNS IN K8s 
          CoreDns helps Pods find services by name instead of remembering the IP addresses
                    it resolves service name to service IP

        Example: An application Pod needs to connect to MySQL service, the pod asks coreDNS to find the MySQL service. 
                 coreDNS looks up the servvice name in DNS. CoreDNS returns the IP address of the MySQL service. The pod
                 connects to the MySQL service using the IP

        To check if a pod is able to connect to a service in the k8s cluster we can use the default nslookup command

         kubectl exec -it pod1 --nslookup kubernetes.default.svc.cluster.local

           if we don't have nslookup command in our cluster WE NEED TO INSTALL IT . we can a container which already 
           has nslookup command

        summary: coreDNS(which is a backend service)  allow us to use nslookup to lookup if a particular pod can be
                 able to communicate with a particular service in the k8s cluster

                  NETWORK POLICY in K8S

                  It is a firewall for pod communication

            - it is used to control which pods can talk to each other
            - It allows only approved connections
            - It Protects sensitive applications
            - By default pods can talk to all other pods
                           
      
                Request Flow

          Web application                ===>>               Backend pods          ====>>       database
          
            You start by blocking all ingress traffic using "default-deny' in networkPolicy

            to check if it was applied 
                    kubectl exec -it frontend -- curl http://ip of backend pod
          ===========================================================================================
                     Example for network policy

          How does a frontend pod inside a cluster communicate with a database like RDS on aws which is not inside the EKS cluster.

          ANSWER; over the aws the vpc
                               1. Your frontend application runs inside a Pod in EKS.
                               2. Your RDS database runs separately as an AWS managed service.
                               3. Both EKS worker nodes and RDS are connected to the same VPC (or connected VPCs).
                               4. Your frontend pod sends database requests through the network to the RDS endpoint.
                               5. RDS processes the request and returns the results.

                 1. VPC COnnectivity
                      EKS and RDS must have network connectivity, usually through the same VPC or VPC peering.
                 2. Security groups
                    - RDS security group: Allows inbound database traffic from the EKS worker node security group 
                       or an appropriately configured pod security group.
                    - EKS security group: Allows outbound traffic to RDS.
                        For example, PostgreSQL uses port 5432, while MySQL uses port 3306.

                3. Database credentials

                      Your application needs:
                  - RDS endpoint.
                  - Database name.
                  - Username.
                  - Password.
                  - Database port.
              4.  create the database secret using a manifest file and also a frontend deployment using the credentials in 3
      =============================================================================================================
                            CNI (container network interface)

               - Its provides network connectivity for pods
               - Every Pod gets its own IP address through the CNI plugin
               - Pods can communicate with each other without NAT
               - k8s uses CNI plugins to set up pod networking automatically
               - Without a CNI plugin, Pods cannot communicate across nodes
               - Different CNI plugins offer different networking features and performance
               - Popular CNI plugins include CALICO, FLANNEL, CILIUM, and WEAVE NET
               - some CNI plugins also provide Network policies for security
               - CNI works on every node to connect pods to the cluster
               - Proper CNI configuration is essential for application communication.

          Interview Question: where can we configure CNI?
                            - in kubeadm we configure it in /etc/cni/net.d/
                            - check k8s docs ==>. addons ==>> copy the command to install the CNI
      =================================================================================================
                         PROBES IN KUBERNETES

                          HTTPGet: checks a web endpoint such as /health (200 means success anything else not okay)
                          TCP Socket: checks whether a port is accepting connections
                          EXEC command: run  a command inside the container and checks the result

              1- liveness Probe:
              2- Readiness Probe:  If not ready the pod will be removed 
              3- Startup Probe: it use for containers that take long to start (Java, spring Boot, or data based app) caching
                               to speed up the startup process.
                               once it is done k8s takes over
                             if start up probe fails k8s restarts the container
      ===============================================================================================
                          CRD ( custom resource Definition), ADMISSION CONTROLLER (use kyervano in real life)

              Admission controller is a component in k8s which when you send a request its checks the request and if
              there's anything lacking it will go ahead and create it

              Check in k8s doc for admission controller

              it checks authentication and authorization in 2 ways
              1- validating: accept or rejects the request
              2- Mutating : modifies the objects

              to enable this we  
                          vi /etc/kubernetes/manifests/kube-apiserver.yaml

                          then add

                          --enable-admission-plugins=NodeRestriction,NamespaceAutoProvison

                          then wait for few minutes for api pod to recreate

            admission controller creates the dependency of the missing object before you create it
    ======================================================================================================================

                               CRD (custom resource definition)
            it helps you to create your own object inside the k8s cluster for your own specific use cases.
            
     ====================================================================================================================   
                                  STATIC PODS
      During cluster creation all the components of the k8s are created and the y are created as static pods. All components 
      created without the help of the API-server are considered as static pods. As long as you are adding a file to the path

                              /etc/kubernetes/manifests/

      As you add the file to the above path, kubelet reads and monitors the file, and goes to create a STATIC POD which is 
      managed by kubelet. The API server did not create the pod but it know about the pod (it shows Read-Only) mirror of
      the pod)
      ====================================================================================================================
                                    TAINTS AND TOLERATION

      A taint is applied on a node

               kubectl taint node (name) pod=name:Noschedule
               
      A toleration is applied on a pod to be able to schedule on the tainted node
             create a deployment and define at the bottom the toleration for the node

             toleration specification must match taint effect

      It does not guarantee that a pod will not be scheduled on a different node
  ======================================================================================================================
                          NODE SELECTOR
      This is implemented with the help of labels. It guarantee that a pod will be scheduled on a particular node 
      but its is limited to 1 node only so if you have multiple node it will be difficult. 
      
      we add specific labels to our node in the deployment manifest with the help of the k8s conecept 
      
                                        (nodeselector ) at the bottom of the deployment file
        Node selector is best used in Production (Not used in real life)
    ============================================================================================================
                        NODE AFFINITY 

      label: requiredDuringSchedulingIgnoredDuringExecution

           This means the "Key" and "values" must match during scheduling and after that both might not match

     for node ANti-affinty we the "operator": NotIn to schedule on node not specified in the values section

     It is mostly used when we have multiple nodes
     =======================================================================================================
                        POD AFFINITY AND ANTI-AFFINITY

      For pod affinity all pods must be scheduled on the same Node
      
                    Every deamonSet e.g Node exporters are schedulled using pod anti affinity
                        
      For Pod anti-affinity if Pod1 is Node1, Pod2 goes to Node 2
      ======================================================================================================
                                      INGRESS

      It is used to expose application

      It is used for path based routing to particular micro services.
      
      Generally if we want to work with a node , we need a node controller and if we want to work with ingress
      we also need an ingress controller

        Annotation in Ingress: is used to pass a message

     first install the ingress controller:

    kubectl create -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.2.1/deploy/static/provider/cloud/deploy.yaml

    kubectl apply -f ingress.yml

    kubectl get ing
    ======================================================================================================
                                  DEPLOYMENT STRATEGIES

        1- ROLLING UPDATE:
           once a new pod is created then one old one is deleted. One at a time (using maxsurge and maxunavailable at a time)
           you can modify it
        2- Recreating strategy:
           Here all pods will be deleted first then new pods will be created. It has downtime.
        3- CANARY
           It is common social media app. A new feature(new version) can be released but its not available to all users
           because is shifted progressively. first 25% of users, later 50%, then 75%
        4- BLUE GREEN:
           here we have 2 env . The blue the old env and green the new env
    =========================================================================================================

                  POD IDENTITY 9Alternetive is IRSA through OIDC identity provider, it is used if works and env don't support PI) 
         1-  Usually when we build an image we push it to ECR or any private image registry. 
          
             NEVER USE LATEST IMAGE in prod, always use a version tag

        2- when we have pods running in the back(service), we nee to upload the data to S3. How can we give access 
           to a specific pod only to upload data to S3

           We can use EKS POD IDENTITY

           how to do this
           1- check the EKS workload identity on all setups (create the pod identity by adding the addons)
           2- Give an IAM custom policy not IAM ROLE ( you can also use create from JSON and edit the bucket
              name on the file)
              
              Bucket name should be the name of an existing bucket you already created.

              policy name can be anything
        3- Create a Role for the pod identity and add to the Pod
            Here when creating the role,under service or use select "EKS-service" and "EKS-Pod identity"
 
        4- Create the pod identity association (Now attach the addons to the EKS cluster) 
            verify if pod can communicate

            kubectl -n media exec awscli --aws sts get-caller-identity  (print the identity of that aws user )

          IN REAL NOT ALL PODS COMMUNICATE TO OUR S3 ONLY A PARTICULAR POD DOes
          
        5- IF a Pod role is deleted or removed the pod can still communicate with the s3 bucket, but 
            if we disable the policy completely it wouldn't work.

           The default time out for any IAM role is 1 hour. it can be edited but max is 3 months
           all credential in the pod will still be available because they are static credentials

           even if the identity is deleted it will still access the s3 bucket its 1 hours expires
      ===================================================================================================

                KYVERNO (used to limit pod access and secret keys) Alternative is Admission controller
                
          - it is used to write all the policies for resources in the cluster, For example  
               all pods should not create with credentials
               pods running with latest image should be blocked
               all pods running without security context should be blocked
          - install kyverno through Helm charts

          -  we can either block the creation of pods which don't respect our defined policies by using " Denied"
             or we simple audit the pod where it will be created but will not be running because of the access 
             and secret keys ( to check kubectl get policyreport -A and look for PASS FAIL)

         =====================================================================================================

                                Snyk
                                
           If we want to implement security in dependency level - dependeabot
           but if we want to implement security in container level - trivy or appseck

           if we wan to use a common tool for all of them we use snyk
         

          -  it is a developer security platform that helps teams find and fix vulnerabilities in application
             dependencies , source code, container images and infrastructure as code (IAC). It's opensource
             but its not free
        =====================================================================================================

                     OIDC

           (in real life when you want to give permission to 3rd party we use IAM)
              access key, secret key and user
           Instead of IAM we can use OIDC to make sure secure connection will be there

      1-

      2-

      3-  An aws account with permission to create IAM OIDC providers, IAM roles/policies and an s3 state bucket
          - a github repo
          - Terraform CLI (use the the same version locally and in CI)
          - AWS CLI v2
          - GIt.
          - A protected main branch
                check your local toold
                           aws --version
                           terraform version
                           git --version

                aws sts get-caller-identity

     4- Understand the 2 IAM policies
                IAM has 2 concepts
                - Trust policy = purpose  (who can assume the role?) ==> can this GitHub workflow log in?
                - Permissions policy = What can the role do after login? ==>> can terraform create this VPC,
                  s3 bucket, IAM role, etc?

     5-  Create the GitHub OIDC identity provider in AWS

          AWS console ==>> IAM ==> identity provider ==>> Add provider  ==> Provider type: OpenID Connect 
              provider URL == https://token.actions.githubusercontent.com
              AUdience = sts.amazonaws.com
     6- Get the Immutable GitHub repo and owner IDs
            Download GitHub cli for windows ==>> winget install --id GitHub.cli

            curl.exe -s https://api.github.com/repos/devopsbyraham/eks-code |
                 jq '{owner: .owner.login,owner_id: .owner.id, repository: .name, repository_id: .id}'

     7- create the GitHub production env

             - open Github repo ==>> settings ==>> environments ==>> new env ==>> name: production
             - enable Required reviewers and add the appropriate prod approvers
             - Enable Deployment branches and tags restrictions ==>> Allow only the MAIN branch ==>> save the env
     8- create the IAM deployment role

          - Trusted entity type: Web identity
          - Identity provider: token.actions.githubusercontent.com
          - Audience: sts.amazonaws.com
          - create the role with a descriptive name ==>> GitHubTerraformProductionRole

         DON NOT ATTACH : AdministratorAccess

          - create the role, then edit its Trust relationships
        Before triggeriing the pipeline Add the secrets in github

    ==================================================================================================

                  In real life we use separate workflows
        1-
        2- 

     ===============================================================================================

                       K8S VERSION UPGRADES AVAILABILITY, EKS AND HELMS

        I- You're leading an upgrade of a production EKS cluster from one minor version to the next with
           zero-downtime requirement.

           Walk me through your upgrade strategy end-to-end?

          End-to-end EKS upgrade strategy
            1. Pre-upgrade assessment
              - Check the current Kubernetes version.
              - Review deprecated APIs and incompatible workloads.
              - Check node health, available capacity and cluster add-ons.
             - Back up important resources and Terraform state.
           2. Test in a non-production environment
   
               Upgrade a staging cluster first.
   
                 Test application compatibility, networking, storage and deployments.
           3. Upgrade the EKS control plane
   
              Upgrade the EKS control plane to the next minor version.
   
                For example, Kubernetes 1.35 → 1.36.
   
                EKS manages the control-plane upgrade. Check cluster health afterwards.
           4. Upgrade EKS add-ons
   
                 Upgrade compatible versions of:
               - VPC CNI
               - CoreDNS
               - kube-proxy
               - EBS CSI driver, if installed
                  Validate that all add-ons are healthy.
           5. Upgrade worker nodes gradually
   
                 I would use a rolling node replacement strategy.
               - Create a new node group with the upgraded Kubernetes version.
               - Ensure the new nodes become Ready.
               - Cordon and drain old nodes gradually.
               - Allow workloads to move to the new nodes.
               - Remove the old node group after validation.
            6. Validate application health
   
                      Check:
                - Application availability.
                - Pod readiness.
                - Service connectivity.
                - Ingress and load balancer traffic.
                - Logs, metrics and alerts.
              Confirm that users are not experiencing downtime.
            7. Clean up and monitor
   
               Remove the old node group after confirming stability.
               Continue monitoring application performance and cluster health.

                           ============ How I would prevent downtime ============================

                 FEATURE                              PURPOSE
             Multiple replicas                       Keeps application instances available
            Pod Disruption Budget (PDB)             Limits voluntary pod disruptions
            Readiness probes                        Prevents traffic reaching unready pods
            Rolling updates                         Replaces pods gradually

                            ============= What about Rollback? =====================================

           - If the new nodes fail, keep workloads on the old node group.
           - If add-ons cause problems, investigate and restore compatible versions where supported.
           - If application compatibility fails, roll back the application deployment.
           - EKS control-plane minor-version upgrades cannot simply be downgraded. That's why
              pre-upgrade testing is essential.
                       =====================   interview -ready answer ==============================

               "I would start with a pre-upgrade assessment, check deprecated APIs, back up important
             resources and test the upgrade in staging. Then I would upgrade the EKS control plane one
             minor version at a time, followed by the cluster add-ons. Next, I would introduce a new
             node group and gradually migrate workloads using rolling replacement, Pod Disruption Budgets
            and readiness probes. Finally, I would validate application availability, monitor metrics
           and logs, and remove the old node group only after confirming stability. This approach
           minimizes disruption and maintains service availability."

    
 II- What breaks most often when upgrading Kubernetes minor versions, and how do you catch it before 
     it hits production?
     
     Compability issue – node level , app dependency , controllers etc etc 
      Deprecated or removed apis 

     - First I check the target k8s version’s deprecated and removed apis and scan all manifests ,helm charts
     - Second I will the compatibility of eks add ons such vpc cni , kube proxy etc 
     - Third I test the actual workload against the target k8s version…crash loop bacoff , pending pods…
        Smoke test and monitor the app level metrics

III- How do you handle a rollback if an EKS control plane upgrade causes unexpected issues?
    ==============================================================================================













           
