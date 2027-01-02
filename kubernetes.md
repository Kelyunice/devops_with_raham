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
      
           Usually, no. Deployments are preferred because they provide rolling updates, rollback and easier 
           application management.

                 Remember this for interviews:
                   - Deployment = manages releases.
                   - ReplicaSet = maintains replicas.
                   - Pod = runs containers.
  3- Explain the difference between a ClusterIP, NodePort, and LoadBalancer Service. When would you
     actually use each one in a real deployment?

           These are three Kubernetes Service types used to expose applications, but they differ in how 
           traffic reaches your application.

           1. ClusterIP
               Default Service type
               - Exposes an application internally within the Kubernetes cluster.
               - Other pods can communicate with it.
               - It is not directly accessible from the internet.
                 Real-life use: Communication between microservices.

             Example: Your frontend application communicates with your backend through a ClusterIP Service.
          
          2. NodePort
             - Exposes an application on a port on each worker node.
             - You can access the application using a node's IP address and the NodePort.
             - Default NodePort range is 30000–32767.
             Real-life use: Development, testing or simple environments where you need direct access 
             through a worker node.
             
          3. LoadBalancer
              Common for external access on AWS
             - Exposes your application through an external load balancer.
             - In EKS, AWS can provision a load balancer for the Service.
             - Distributes traffic to your application endpoints.
             Real-life use: Exposing a public application to internet users.

             Internet users ==>> AWS ALB ==>> Frontend service -clusterIP ==>> Backend -cluster IP

             For a real production EKS application, I would commonly use:
                 - ClusterIP: Internal communication between microservices.
                 - NodePort: Mostly testing or special networking requirements.
                 - LoadBalancer: Direct external exposure when needed.
                 - Ingress + AWS Load Balancer Controller: To expose multiple applications through managed ALB routing.

            Interview-ready answer
          "ClusterIP provides internal communication between services inside the cluster. NodePort exposes 
          an application through a port on each worker node, mainly useful for testing or specific networking
          requirements. LoadBalancer provisions an external load balancer, commonly through AWS in EKS, to
          expose applications. In production, I generally use ClusterIP for internal services and an ALB 
          through the AWS Load Balancer Controller for external HTTP/HTTPS traffic."
          
          A- How does a LoadBalancer Service on EKS actually get an external IP — what's happening behind the scenes?

            when you create a Kubernetes Service with type: LoadBalancer in EKS, Kubernetes communicates with
            AWS through the cloud integration to provision a load balancer.

            Here's what happens behind the scenes:
             1. You create the Service: You apply a YAML file with type: LoadBalancer.
             2. Kubernetes detects the request: It recognizes that an external load balancer is needed.
             3. AWS provisions the load balancer: The AWS cloud integration provisions an AWS Network Load
                 Balancer (NLB) by default in the standard configuration.
             4. AWS assigns an address: The load balancer receives a DNS name, which resolves to its 
                public IP addresses if configured as internet-facing.
             5. Traffic reaches your application: The load balancer forwards traffic to your Kubernetes 
               Service endpoints and pods.
 
         B- If you have 50 microservices, would you give every one a LoadBalancer Service? Why or why not?
         
             No. I would not give all 50 microservices a LoadBalancer Service because it would increase 
             AWS costs and create unnecessary infrastructure.

             What would I do instead?
                  I would use:
             1. ClusterIP: Give each microservice an internal ClusterIP Service for communication within Kubernetes.
             2. One ALB: Use an AWS Application Load Balancer to receive external traffic.
             3. Ingress: Use Kubernetes Ingress rules to route traffic to the correct microservice based 
             on URL paths or hostnames.

             Interview-ready answer
             "I wouldn't create a LoadBalancer Service for every microservice because it would increase cost 
             and infrastructure complexity. Instead, I would expose internal services using ClusterIP and use
             an ALB with the AWS Load Balancer Controller and Ingress rules to route external traffic to the 
             appropriate microservices."
             
        C- How does an Ingress relate to these three Service types — does it replace them?
           No. Ingress does not replace the three Service types. It works alongside them.

           Think of Ingress as the traffic-routing rule, while a Service provides access to your application pods.
               How they work together
           1. Ingress: Defines how external HTTP/HTTPS traffic should be routed.
           2. LoadBalancer: Provides the external entry point, commonly an AWS ALB.
           3. ClusterIP: Provides internal access to the application pods.
           4. NodePort: Can be used as a backend exposure mechanism in certain Ingress controller configurations.

        Interview-ready answer
        "Ingress does not replace Kubernetes Services. It defines external HTTP/HTTPS routing rules, while Services
        provide stable access to application pods. In EKS, I can use an ALB managed by the AWS Load Balancer
        Controller to route traffic through Ingress to multiple ClusterIP Services."

  4-   "When a pod is stuck in Pending, I first run kubectl describe pod and inspect the Events section to 
        identify the scheduling problem. Then I check node health, available CPU and memory, taints, tolerations,
        node selectors and persistent volume claims. Once I identify the cause, I fix the configuration or 
        increase cluster capacity and verify that the pod becomes Running and Ready."

        A- What's the difference between a scheduling failure and an image pull failure — how do the 
           symptoms differ in kubectl describe?

          - Scheduling failure: Kubernetes cannot find a suitable worker node for the pod.
             Status: Pending

               Events:
               Warning FailedScheduling
                0/3 nodes are available:
               Insufficient cpu
          - Image pull failure: Kubernetes has assigned the pod to a node, but cannot download the container image.
               Status: Pending

               Container State: Waiting
               Reason: ImagePullBackOff

               Events:
              Warning Failed
              Failed to pull image

          Interview-ready answer
           "Scheduling failure occurs when Kubernetes cannot find a suitable node for the pod, usually because of 
             insufficient resources or scheduling constraints. Image pull failure happens after scheduling, when 
            the node cannot download the container image due to an incorrect image reference, authentication or
            network issues."
        B- How would insufficient node resources show up here versus a taint/toleration mismatch?

           - Insufficient node resources
           
           Warning  FailedScheduling
            0/3 nodes are available:
           3 Insufficient cpu. or 3 Insufficient memory.
          
          Increase worker node capacity, Add more nodes, Reduce pod resource requests if appropriate

          - Taint/toleration mismatch

             Warning  FailedScheduling
             0/3 nodes are available:
             3 node(s) had untolerated taint

          - Add the appropriate toleration to the pod Or remove the taint if it is no longer needed.

         Interview-ready answer
         "I would run kubectl describe pod and inspect the Events section. If I see Insufficient cpu or 
         Insufficient memory, I know the nodes lack sufficient resources. If I see untolerated taint,
         I know the pod cannot schedule because it doesn't tolerate the node's taint. I would address 
         each based on its cause."
          
        C- Which component is actually responsible for deciding pod placement, and what does it evaluate?

          The component responsible is the Kubernetes Scheduler (kube-scheduler).

                  It decides which worker node is the best fit for a newly created pod.

          What does it evaluate?
              1. CPU and memory: Does the node have enough available resources?
              2. Node selectors: Does the node have the required labels?
              3. Taints and tolerations: Is the pod allowed to run on that node?
              4. Node affinity: Does the node satisfy the pod's placement rules?
              5. Pod affinity/anti-affinity: Should the pod run near or away from other pods?
              6. Topology spread constraints: Are pods distributed appropriately across nodes or AZs?
  
  5- What is a Kubernetes Controller, conceptually? Can you name a few beyond the Deployment controller
     and explain what each reconciles?

            A Kubernetes Controller is a component that continuously monitors the cluster and ensures 
             the actual state matches the desired state.

           In simple terms, it checks what you want against what currently exists and takes action 
           to correct any differences.

          This process is called reconciliation.

          1. Examples of Kubernetes controllers

              Controller	                               What it reconciles
        Deployment controller	                  Ensures the desired number of application replicas exists.
        ReplicaSet controller	                  Ensures the required number of pods are running.
        StatefulSet controller	                Maintains the required number and identity of stateful pods.
        DaemonSet controller	                  Ensures a pod runs on each eligible node.
        Job controller	                        Ensures a task runs until it completes successfully.
        Node controller	                     Monitors node health and responds when nodes become unavailable.
        Namespace controller	           Ensures resources associated with deleted namespaces are cleaned up.

      A- What is the 'reconcile loop' pattern, and why does Kubernetes use desired-state vs imperative 
         commands everywhere?

         1. What is the reconcile loop?
           The reconcile loop is a continuous process where Kubernetes checks the actual state of the cluster
           against the desired state and takes action to make them match.

         2. Desired state vs imperative commands
           There are two ways to manage infrastructure.

             - Imperative approach:

             You tell Kubernetes exactly what action to perform through a command
              e.g kubectl scale deployment nginx --replicas=3
             
             - Declarative approach:

              You describe the state you want, and Kubernetes works to achieve it though a yaml file
          
          3. Why does Kubernetes use desired state?
             - Self-healing: Replaces failed pods.
             - Consistency: Maintains the configuration you declared.
             - Automation: You don't have to manually fix every failure.
             - Scalability: You can change replica counts or other configurations easily.
             - Reliability: Controllers continuously work to correct differences.

          Interview-ready answer
           "The reconcile loop is a continuous process where Kubernetes controllers compare the actual 
           cluster state with the desired state and take corrective action whenever there is a 
           difference. Kubernetes uses a declarative desired-state model because it provides automation, 
           self-healing, consistency and reliability. Instead of manually instructing Kubernetes on 
           every action, I define what I want, and Kubernetes works to maintain it."

      B- What's the difference between a Job controller and a CronJob controller?
          "A Job controller ensures that a task runs to successful completion, while a CronJob controller 
          schedules Jobs to run at specific times or intervals. For example, I would use a Job for 
          a one-time database migration and a CronJob for daily database backups."
          
      C- Have you ever written or considered writing a custom controller/operator? What would trigger 
         that decision?

         A custom controller extends Kubernetes to manage resources or automate operations that 
         standard Kubernetes controllers don't handle.

         An Operator combines a custom controller with Custom Resource Definitions (CRDs) to manage an
         application throughout its lifecycle.

          Interview-ready answer
          "I haven't built a production custom Kubernetes Operator yet, but I understand when one would
          be useful. I would consider building one when standard Kubernetes controllers and existing tools 
          like Helm cannot handle complex application lifecycle requirements. For example, if I needed to
          automate database provisioning, backups, upgrades and recovery, I could build a custom controller
          using CRDs and the Kubernetes Operator pattern."

6-

  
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

                  POD IDENTITY (Alternetive is IRSA through OIDC identity provider, it is used if works and env don't support PI) 
         1-  Usually when we build an image we push it to ECR or any private image registry. 
          
             NEVER USE LATEST IMAGE in prod, always use a version tag

        2- when we have pods running in the back(service), we need to upload the data to S3. How can we give access 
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

      EKS control-plane upgrades cannot be rolled back to the previous Kubernetes minor version.
   
       1. Identify the problem: Check EKS cluster health, events, logs and API server connectivity.

       2. Stabilize workloads: Keep existing worker nodes running if they are compatible with the upgraded
           control plane. Avoid unnecessary node replacements.

      3. Fix compatibility issues: Update incompatible add-ons, API configurations or Kubernetes resources.

      4. Protect application availability: Ensure healthy replicas remain available and traffic continues
        flowing.

      5. Recover if necessary: If the cluster is seriously affected, restore workloads into a separately
         prepared recovery cluster using backups and infrastructure-as-code.

     6. Monitor: Confirm that nodes, add-ons and applications are healthy.

         Interview-ready answer:

     "I would first investigate the issue and stabilize workloads. Since EKS control-plane upgrades cannot
      be downgraded, I would fix compatibility problems rather than   attempt a version rollback. If recovery
      is not possible, I would fail over to a separately prepared cluster using backups and infrastructure-as-code."

      Upgrade: control plane ==>> add-ons ==>> worker nodes ==>> Validate and remove old nodes
      
                  ============= Kubernetes Availability & Resilience ========================

IV- Q4. Design a highly available architecture for a stateless web application running on EKS across multiple 
        Availability Zones. What specific Kubernetes and AWS constructs would you use?

             I would design the EKS architecture across at least three Availability Zones, using 
             Kubernetes replicas, AWS load balancing, and managed networking to eliminate single points of failure. 

             1. AWS architecture
                 - VPC: Public and private subnets across three AZs.
                 - Application Load Balancer (ALB): Distributes incoming traffic across healthy application targets.
                 - NAT Gateway: One per AZ for resilient outbound connectivity.
                 - EKS: Managed control plane with worker nodes distributed across AZs.
            2. Kubernetes constructs
                 - Deployment: Run at least three application replicas.
                 - Pod anti-affinity / Topology Spread Constraints: Distribute pods across AZs.
                 - Service (ClusterIP): Provides stable internal access to pods.
                 - Ingress + AWS Load Balancer Controller: Routes external traffic through ALB.
                 - Horizontal Pod Autoscaler (HPA): Scales pods based on CPU or memory.
                 - Pod Disruption Budget (PDB): Limits voluntary disruptions.
                 - Readiness and Liveness Probes: Detect unhealthy application instances.

               Interview-ready answer
             "I would deploy EKS across three Availability Zones, with worker nodes in private subnets. 
              I would use an ALB with the AWS Load Balancer Controller to distribute traffic. At Kubernetes 
              level, I would use Deployments with multiple replicas, topology spread constraints, readiness
              probes, HPA and Pod Disruption Budgets. This ensures that if one pod, node or Availability Zone
              fails, traffic can continue flowing to healthy replicas in other zones."

V-  What is the difference between high availability at the control plane level versus the application/workload 
     level, and how do you ensure both on EKS?

              1. Control plane high availability
                 This ensures the Kubernetes management system remains available.

                 The control plane manages:
                     - API server
                     - Scheduler
                     - Controller manager
                     - etcd (cluster state)
                 How I ensure it on EKS:
                     - EKS provides a managed control plane.
                     - AWS distributes the control plane across multiple Availability Zones.
                     - I monitor EKS cluster health and API availability.
              
              2. Application/workload high availability
               This ensures the applications running inside Kubernetes remain available even when pods or nodes fail.

                How I ensure it:
                   - Run multiple pod replicas using Deployments.
                   - Distribute pods across multiple AZs using topology spread constraints.
                   - Use an ALB to distribute incoming traffic.
                   - Use readiness and liveness probes.
                   - Use HPA to scale workloads.
                   - Use Pod Disruption Budgets to limit voluntary disruptions.

                      Interview-ready answer
                  "Control plane high availability ensures Kubernetes management components remain operational,
                  while workload high availability ensures applications continue serving users during failures. 
                  On EKS, AWS manages control plane availability across multiple AZs. For workloads, I use 
                  multiple replicas, distribute pods across AZs, configure health probes, HPA, PDBs and an 
                  Application Load Balancer. Together, these provide high availability at both levels."

VI- A single node goes down unexpectedly in production. Walk through what happens automatically in Kubernetes 
    and what you'd verify manually afterward.

             when a worker node goes down unexpectedly, Kubernetes tries to keep the application running
             by moving workloads to healthy nodes.

            1. What happens automatically?
           - Node failure detection: Kubernetes detects that the node is no longer responding. The node 
             condition eventually changes to NotReady.
           - Pod status changes: Pods running on that node become unavailable from Kubernetes' perspective.
           - Traffic stops: The Service stops sending traffic to pods that are no longer considered ready.
           - Pod replacement: The Deployment controller creates replacement pods to maintain the desired 
             replica count.
           - Rescheduling: The scheduler places replacement pods on other healthy nodes, provided sufficient 
             resources are available.
           - Traffic recovery: Once replacement pods pass their readiness probes, they become eligible to 
             receive traffic again.
           
           2. What would I verify manually?
           
               I would run these commands:
 
                      Command	                              What I check
                kubectl get nodes	                      Identify the failed node
                kubectl get pods -A -o wide	            Check pod locations and statuses
                kubectl get deployments -A	            Verify desired and available replicas
                kubectl get events -A	                  Investigate scheduling and node errors
                kubectl get pdb -A	                    Check disruption budget status

                  I would also check:
               - AWS EC2 instance status checks.
               - Auto Scaling Group or managed node group health.
               - CloudWatch logs and metrics.
               - Application availability through the ALB.

                   Interview-ready answer
              "If a worker node fails, Kubernetes detects the node failure and marks it NotReady. 
              The Service stops routing traffic to unhealthy pods. The Deployment controller works 
              to maintain the desired replica count by creating replacement pods, which the scheduler 
              places on healthy nodes with sufficient capacity. I would manually verify node status, 
              pod health, deployment replicas, events, AWS instance health and application availability."

             Important: Kubernetes does not automatically repair every failed EC2 instance. For node 
             replacement, I would also ensure the EKS managed node group's Auto Scaling Group can launch 
             replacement instances.

                   =========================== EKS =============================================
                   
VII - Explain the shared responsibility model between AWS and the customer for an EKS cluster.

            The shared responsibility model means AWS manages the underlying EKS infrastructure, while
            the customer is responsible for configuring and securing the Kubernetes environment and
            applications running on it.

            1. AWS responsibility
              AWS is responsible for the infrastructure and managed control plane.
            - Managing the EKS control plane.
            - Maintaining the Kubernetes API server.
            - Managing control-plane availability across multiple AZs.
            - Securing the underlying infrastructure.
            - Maintaining the physical data centres, networking and hardware.
            - Patching and maintaining the managed control-plane infrastructure.
            
            2. Customer responsibility
               As the DevOps engineer, you are responsible for how the cluster is configured and used.
            - Managing worker nodes and node groups.
            - Securing Kubernetes workloads and containers.
            - Managing IAM roles and permissions.
            - Configuring network policies and security groups.
            - Managing Kubernetes RBAC.
            - Updating cluster add-ons and worker nodes.
            - Monitoring applications and managing backups.
            - Managing secrets and application configurations.

               Interview-ready answer
              "The shared responsibility model means AWS is responsible for securing and maintaining the 
              underlying EKS infrastructure and managed control plane, while the customer is responsible 
              for securing and managing worker nodes, IAM permissions, Kubernetes RBAC, networking 
              configurations, add-ons and application workloads. Some areas, such as networking and IAM,
              involve shared responsibilities."

VIII- How would you design IAM access for a multi-team EKS cluster where each team should only manage 
      their own namespace?

             I would use IAM authentication + Kubernetes RBAC to implement namespace-level access control.

             1. Create separate namespaces
                 For example:
              - dev-team
              - qa-team
              - frontend-team
              - backend-team
           
            2. Create IAM roles for each team
                I would create separate IAM roles:
             - DevTeamRole
             - QATeamRole
             - FrontendTeamRole
             - BackendTeamRole
               Each team assumes its own IAM role to access EKS.

            3. Configure EKS access entries
                I would associate each IAM role with an EKS access entry.

              This allows EKS to authenticate team members using their IAM identities.

            4. Configure Kubernetes RBAC
               Create a Role and RoleBinding for each namespace.

              For example, the Dev team's Role would grant permissions to manage deployments, 
              pods and services inside the dev-team namespace.

            5. Enforce least privilege
               - Dev team cannot manage QA resources.
               - QA team cannot manage Dev resources.
               - Only platform administrators have cluster-wide administrative access.
               - Avoid giving developers cluster-admin permissions.

              Interview-ready answer
           "I would create separate IAM roles for each team and configure EKS access entries to authenticate 
           them. Then I would use Kubernetes RBAC with namespace-specific Roles and RoleBindings to restrict
           each team to its own namespace. I would follow the principle of least privilege and reserve 
           cluster-wide permissions for platform administrators."

IX-  What are the trade-offs between EKS managed node groups, self-managed node groups, and Fargate,
        and how would you choose for a given workload?

        The main difference is how much infrastructure management you want to handle yourself.

        "I would choose based on workload requirements, operational complexity and cost. For most production
        applications, I prefer EKS managed node groups because they simplify node lifecycle management while
        retaining EC2 flexibility. I would use self-managed nodes when I need greater control over the 
        infrastructure or custom configurations. For lightweight workloads that don't require node-level 
        access, I would consider Fargate to avoid managing worker nodes."

            ========================  HELM =========================================================
            
X- Your team manages the same application across dev, staging, and production using Helm. How do you 
    structure charts and values to avoid duplication while keeping environments safely isolated?

          I would use one reusable Helm chart with separate values files for each environment.
          This avoids duplicating Kubernetes manifests while allowing each environment to have its 
          own configuration.

         1. Structure the Helm repository
            - templates/: Shared Kubernetes manifests. (deployment.yml, service.yml,ingress.yml,hpa.yml)
            - values.yaml: Common default configuration.
            - dev-values.yaml: Development settings.
            - staging-values.yaml: Staging settings.
            - production-values.yaml: Production settings.

         2. Keep environment configurations separate
           - dev-values.yaml ( replicaCount=1, cpu:100m, memory:128mi)
           - stag-values.yaml (replicaCount=2, cpu:200m, memory:250mi)
           - prod-values.yaml (replicaCount=3, cpu:500m, memory:512mi)

         3. Isolate environments
            I would use separate Kubernetes namespaces:
          - dev
          - staging
          - production
        
           I would also configure:
          - Separate IAM permissions and RBAC.
          - Separate secrets for each environment.
          - Separate resource quotas and limits.
          - Separate ingress hostnames.
          - Separate production approval processes.
           For stronger isolation, especially in production, I would consider separate EKS clusters or AWS accounts.

        4. Deploy using Helm
          - helm upgrade --install myapp ./my-application -n dev --create-namespace -f
             environments/dev-values.yaml
          - helm upgrade --install myapp ./my-application -n staging --create-namespace -f
              environments/staging-values.yaml
          - helm upgrade --install myapp ./my-application -n prod --create-namespace -f 
            environments/prod-values.yaml

           "I would maintain one reusable Helm chart containing common Kubernetes templates and use 
           separate values files for development, staging and production. Each environment would have 
           its own namespace, secrets, resource limits and access permissions. I would automate deployments 
           through CI/CD, promoting tested image versions from development to staging and production, 
           with approval gates for production. This reduces duplication while maintaining environment isolation."

XI- A Helm upgrade partially fails midway through, leaving the release in a broken state. How do you diagnose and recover?

          If a Helm upgrade partially fails, I would first identify what failed, check the release 
          history, and then decide whether to fix forward or roll back.

          1- Diagnose the problem
             helm list -n production
             helm history myapp -n production
             helm status myapp -n production
          2. Investigate Kubernetes resources
             kubectl get pods -n production
             kubectl get deployments -n production
             kubectl get events -n production --sort-by=.metadata.creationTimestamp
             kubectl describe pod <pod-name> -n production
             kubectl logs <pod-name> -n production
          3. Recover the release
             Option A: Roll back
            If the previous release was healthy, roll back to it:
             helm rollback myapp 2 -n production
             
             Option B: Fix forward
             If the problem is a configuration or image issue, correct the values or chart and upgrade again
           4. Validate recovery
              Confirm:
             - Release status is deployed.
             - All pods are Running and Ready.
             - Desired replicas are available.
             - Application is responding to requests.
           5. Prevent future failures
              I would use:
             - helm upgrade --atomic to automatically roll back failed upgrades where supported.
             - helm upgrade --wait to wait for resources to become ready.
             - CI/CD validation before production deployment.
             - Health checks and monitoring.
             - Tested chart versions and image tags.

          Interview-ready answer
          "I would first check the Helm release status and history, then inspect Kubernetes pods, deployments,
          events and logs to identify the failure. If the previous revision was healthy, I would use Helm 
          rollback. If the issue is a configuration or application problem, I would fix forward with another 
          upgrade. Finally, I would verify that all resources are healthy and use Helm atomic upgrades and 
          readiness checks to reduce the risk of future failures."

          Important: Helm rollback does not automatically reverse database migrations or external changes made 
          by hooks. Those need separate recovery planning.
            
XII-  How do you manage Helm chart dependencies (subcharts) for a microservices application, and how do 
      you handle version pinning across environments?

         I would manage Helm dependencies using Chart.yaml, version pinning and a Chart.lock file to ensure 
         consistent deployments across development, staging and production.

        1. Manage dependencies using Chart.yaml
             Suppose my application has three microservices:
           - Frontend
           - Backend
           - Payment service
          I can define them as subcharts in the parent chart.

         2. Generate Chart.lock
         3. Handle version pinning across environments
          I would use the same chart and dependency versions across dev, staging and production.

            Only environment-specific values would change.

         4. Control upgrades
            hen a new subchart version is released:
           1. Update the dependency version in Chart.yaml.
           2. Run helm dependency update.
           3. Test in development.
           4. Promote to staging.
           5. Get production approval.
           6. Deploy the same tested chart version to production.

           Interview-ready answer
          "I manage Helm subcharts through the dependencies section in Chart.yaml, where I specify the chart
          repositories and exact versions. I generate and commit Chart.lock to ensure reproducible builds. 
          Across dev, staging and production, I maintain the same dependency versions and change only 
          environment-specific values. When upgrading a dependency, I test it in development, promote it through 
          staging and deploy the tested version to production."

Remember: Chart.yaml defines dependencies, Chart.lock locks their resolved versions, and helm dependency build reproduces them.

==============================================================================================================================


Company: HSBC
Role: DevOps Engineer
Experience Required: 4–8 Years
Interview Mode: Virtual
Interview Date: 19 December 2026

🔹 1. Linux + Shell Scripting
• 1. How do you investigate a slow transaction-processing host?
        1. Check CPU usage: Use top or htop to see if the CPU is overloaded.
        2. Check memory: Use free -h to identify memory shortages or swapping.
        3. Check disk I/O: Use iostat to see whether the disk is slow or overloaded.
        4. Check network: Look for high latency, packet loss, or connectivity issues.
        5. Check application logs: Look for errors, timeouts, or slow transactions.
        6. Check database performance: Investigate slow queries, locks, and connection bottlenecks.
        7. Check running processes: Identify processes consuming excessive resources.
        
• 2. Write a Bash script to monitor disk and alert before it fills.

     
      #!/bin/bash

      THRESHOLD=80

      df -P -x tmpfs -x devtmpfs | awk 'NR>1 {print $5, $6}' | while read usage mount
      do
          usage=${usage%\%}

           if [ "$usage" -ge "$THRESHOLD" ]; then
              echo "WARNING: Disk usage on $mount is ${usage}%!"
           else
               echo "OK: Disk usage on $mount is ${usage}%."
           fi
       done

       chmod +x disk-monitor.sh
       ./disk-monitor.sh
       
🔹 2. Docker + Containers
• 3. How do you build secure, minimal images? (best Dockerfile practices)

       1. Use small base images: Choose images like alpine or distroless.
       2. Use multi-stage builds: Keep build tools out of the final image.
       3. Avoid running as root: Create and use a non-root user.
       4. Scan for vulnerabilities: Use tools like Trivy.
       5. Use specific image tags: Avoid the latest tag.
       6. Remove unnecessary files: Don't include temporary files, caches or development dependencies.
       7. Use trusted base images: Download images from official and verified sources.
       
• 4. How do you troubleshoot CrashLoopBackOff?
       1- Check pod status
       2- Describe the pod
       3- Check container logs - kubectl logs(pod name)
       4- Check previous container logs- kubectl logs (pod name) --previous
       5. Check configuration: Verify environment variables, ConfigMaps, Secrets and volume mounts.
       6. Check resource limits: Ensure the container has enough CPU and memory.
       7. Fix the problem and redeploy.

            Common causes:
         - Application errors.
         - Incorrect configuration.
         - Missing environment variables.
         - Insufficient memory (OOMKilled).
         - Failed liveness probes.
         
🔹 3. Kubernetes
• 5. How do you run stateful workloads reliably?
          1. StatefulSets: Manage applications that need stable identities and persistent storage,
             such as databases.
          2. Persistent Volumes (PV): Provide storage that survives pod restarts.
          3. Persistent Volume Claims (PVC): Allow pods to request storage.
          4. StorageClasses: Dynamically provision storage.
          5. Backups: Regularly back up data to prevent data loss.
          6. Readiness and liveness probes: Monitor application health.
          7. Replication: Run multiple replicas where the application supports it.
            
             Example: For a MySQL database, I would use a StatefulSet with a PVC so that if 
                      the pod restarts, it can reconnect to its existing data.

             Remember: StatefulSet manages the pod identity, while persistent storage protects the data

         
• 6. How do you enforce pod security and resource limits?
             I enforce pod security using Kyverno policies to prevent insecure configurations, 
             such as privileged containers and running as root. I also define CPU and memory 
             requests and limits in deployment manifests to ensure workloads use resources responsibly.

             Define CPU and memory requests and limits in your deployment YAML.

       1. Pod security
          - Use Kyverno to enforce security policies.
          - Prevent containers from running as root.
          - Prevent privileged containers.
          - Restrict which container images can be deployed.
          - Enforce Kubernetes Pod Security Standards.
          
🔹 4. CI/CD + Compliance
• 7. How do you add approvals and an auditable release trail?
          I use GitHub branch protection and environment approval rules to control production
          releases. I maintain an auditable release trail using Git tags, commit SHAs,
          Docker image versions and GitHub Actions deployment logs.

          Approvals control who can release; Git history and pipeline logs provide the audit trail.

         GitHub Actions, protected environments and Git history.
        1. Require approvals: Configure GitHub Environment protection rules so a designated 
           reviewer must approve before production deployment.
        2. Protect branches: Require pull requests and code reviews before merging into the main branch.
        3. Use version tags: Tag releases, for example v1.0.0, so every deployment has an 
            identifiable version.
        4. Keep deployment logs: GitHub Actions records who triggered a workflow, who approved it
           and whether deployment succeeded.
        5. Maintain release records: Record the commit SHA, Docker image tag and deployment details.
        
• 8. How do you sign and verify artifacts?
       "I use Cosign to sign container images after building them and verify their signatures 
       before deployment. This ensures that only trusted and authentic images are deployed into production."

         How does it work?
       1. Build your Docker image.
       2. Push the image to Docker Hub or another registry.
       3. Sign the image using Cosign.
       4. Before deployment, verify the signature.
       5. Only deploy images that pass verification.

🔹 5. Cloud + Infrastructure
• 9. How do you design DR with clear RTO and RPO?
        DR (Disaster Recovery) is a plan for restoring systems after a major failure.
        
       I design disaster recovery by defining clear RTO and RPO targets, choosing an appropriate 
       recovery strategy, automating backups and replication, and regularly testing failover and recovery."

       I design it using these steps:
     1. Define RTO: Recovery Time Objective — how long the system can be down.
     2. Define RPO: Recovery Point Objective — how much data loss is acceptable, measured in time.
     3. Choose a DR strategy:
        - Backup and restore.
        - Pilot light.
        - Warm standby.
        - Multi-site active-active.
     4. Automate backups: Regularly back up databases, application data and infrastructure configurations.
     5. Choose a recovery region: Prepare another AWS region to host the application if the 
        primary region fails.
     6. Test the DR plan: Regularly simulate failures to confirm that recovery works.

        Practical example
          Imagine an application running in AWS Singapore.
        - RTO = 1 hour: The application must be restored within one hour.
        - RPO = 15 minutes: We can afford to lose at most 15 minutes of data.
       
• 10. Explain least-privilege IAM with a real example.
        Least-privilege IAM means giving a user or service only the permissions it needs to
        perform its job, and nothing more.

        I implement least-privilege IAM by granting users and services only the permissions required 
        for their tasks. For example, a GitHub Actions pipeline that pushes images to ECR receives 
        only the necessary ECR permissions rather than full AWS administrator access.

        Real AWS example
       Imagine you have a DevOps engineer who needs to upload Docker images to Amazon ECR.

       Instead of giving them AdministratorAccess, you create an IAM policy that allows only the 
       necessary ECR actions, such as:
        - Authenticate to ECR.
        - Upload Docker image layers.
        - Push Docker images.
        - Check repository details.

      You don't give them permission to:
        - Delete EC2 instances.
        - Create IAM users.
        - Modify VPCs.
        - Access unrelated AWS services.
        
🔹 6. Terraform + IaC
• 11. How do you manage state for many environments?

       when managing Terraform state across multiple environments (Dev, Staging and Production), 
       I use a remote backend such as Amazon S3.

       I manage Terraform state using an S3 remote backend with separate state files for 
       Dev, Staging and Production. I enable state locking, versioning and IAM access 
       controls to prevent conflicts and protect infrastructure state.
       
      How I manage it
     1. Remote state: Store Terraform state in an S3 bucket instead of locally.
     2. Separate state files: Give each environment its own state file.
     3. State locking: Use locking to prevent two people or pipelines from modifying
       the same state simultaneously.
     4. Versioning: Enable S3 versioning so previous state versions can be recovered.
     5. Access control: Use IAM policies to restrict who can access or modify each environment's state.
      
• 12. How do you enforce guardrails with policy as code?
        Policy as Code means defining security and compliance rules in code and automatically 
        enforcing them.

        I use tools such as OPA (Open Policy Agent), Checkov and Kyverno.

        I enforce guardrails using Policy as Code tools such as OPA, Checkov and Kyverno. 
        I integrate policies into CI/CD pipelines to automatically detect and block insecure 
        infrastructure configurations before deployment."

          How I enforce guardrails
         1. Define policies: Set rules for what developers can and cannot deploy.
         2. Integrate into CI/CD: Run policy checks before deployment.
         3. Block violations: Reject deployments that break the rules.
         4. Monitor compliance: Keep records of policy violations.

      I use tools such as OPA (Open Policy Agent), Checkov and Kyverno.

         Imagine a developer creates a Terraform configuration that allows SSH access from anywhere (0.0.0.0/0).

         I can use Checkov or OPA to detect this security violation and fail the pipeline before
         the infrastructure is deployed.

        For Kubernetes, I can use Kyverno to prevent privileged containers from running
        
🔹 7. Monitoring + Observability
• 13. How do you design alerting that teams trust?
        designing alerting that teams trust means creating alerts that are accurate, actionable and not noisy.

        I design reliable alerting using Prometheus and Alertmanager. I define meaningful thresholds,
        classify alerts by severity, route them to the responsible teams and continuously reduce false
        positives and alert fatigue."

           How I do it
        1. Set meaningful thresholds: Alert when CPU, memory or disk usage reaches critical levels.
        2. Avoid false alarms: Use appropriate thresholds and alert conditions.
        3. Set severity levels: Classify alerts as Warning, Critical or Informational.
        4. Include useful details: Show the affected service, problem and possible cause.
        5. Route alerts correctly: Send alerts to the responsible team through Slack, email or PagerDuty.
        6. Monitor and improve: Review alerts regularly and remove unnecessary notifications.

            Real DevOps example
       Using Prometheus and Alertmanager:
          - Disk usage above 80% → Warning.
          - Disk usage above 90% → Critical.
          - Application unavailable → Critical.

  
• 14. How do you investigate with logs, metrics and traces?

      I use the three pillars of observability: Logs, Metrics and Traces to investigate application problems.

       - Logs = What happened?
       - Metrics = How much or how often?
       - Traces = Where did the request spend time?

       I investigate incidents by combining logs, metrics and distributed traces. Metrics help identify 
       performance issues, logs explain errors, and traces show where requests are delayed across services. 
       Together, they help me identify the root cause faster."

      1. Logs – What happened?
         Logs show individual events, errors and application messages.

         Example: Check application logs to find database connection errors. 
                Tools: ELK Stack, Loki, CloudWatch.
     
     2. Metrics – How is the system performing?
        Metrics show numerical measurements of system performance.

        Example: Check CPU, memory, request rate and error rate to identify resource problems.
                Tools: Prometheus, Grafana.
                
     3. Traces – Where did the request slow down?
         Traces follow a request as it travels through different services.

        Example: A request passes through the frontend, backend and database. 
        Tracing helps identify which service is causing the delay.

        Tools: Jaeger, Zipkin, OpenTelemetry.

          Real-world example
       Imagine your application is responding slowly.
        - Metrics: Prometheus shows high response times.
        - Logs: Loki shows database timeout errors.
        - Traces: Jaeger shows that most of the delay happens during the database call

      
🔹 8. Scenario
• 15. A cross-region failover is slow. How do you make it reliable?

       "I improve cross-region failover by continuously replicating data, pre-provisioning 
       infrastructure, implementing automated health checks and traffic routing, and regularly
       testing disaster recovery to meet RTO and RPO targets.

       1. Replicate data: Continuously replicate databases and important files to the secondary AWS region.
       2. Prepare infrastructure: Use Terraform to provision the recovery environment in advance.
       3. Use health checks: Monitor the primary region to detect failures quickly.
       4. Automate failover: Use Route 53 health checks and DNS failover to redirect traffic.
       5. Keep configurations consistent: Ensure both regions have matching application versions and configurations.
       6. Test regularly: Perform disaster recovery drills to identify delays and failures.
       7. Monitor RTO and RPO: Ensure recovery meets the agreed recovery time and data-loss targets.

            Real AWS example
           If your application runs in Singapore (ap-southeast-1) and the region fails:
         - Traffic is redirected to Mumbai (ap-south-1).
         - The application runs using the pre-provisioned infrastructure.
         - The database uses replicated data.
         
• 16. Write a script to health-check a service and restart on failure.

cat <<'EOF' > service-health.sh
#!/bin/bash

SERVICE="nginx"

if systemctl is-active --quiet "$SERVICE"; then
    echo "OK: $SERVICE is running."
else
    echo "WARNING: $SERVICE is down. Restarting..."

    sudo systemctl restart "$SERVICE"

    if systemctl is-active --quiet "$SERVICE"; then
        echo "SUCCESS: $SERVICE restarted successfully."
    else
        echo "ERROR: Failed to restart $SERVICE."
    fi
fi
EOF

===========================================================================================

  Guardrails in Terraform and Infrastructure as Code (IaC).

Guardrails are rules and restrictions put in place to prevent developers from creating 
insecure, incorrect or non-compliant infrastructure.

Real AWS example
 Imagine a developer is using Terraform to create an EC2 instance.

You can establish guardrails such as:
- Do not allow public SSH access (0.0.0.0/0).
- Do not allow unapproved EC2 instance types.
- Require encryption for EBS volumes.
- Require mandatory resource tags.
- Prevent deletion of critical production resources.

=================================================================================

   what is DHCP

      DHCP (Dynamic Host Configuration Protocol) is a network protocol that automatically
      assigns IP addresses to devices connected to a network.

         How it works
       Imagine you connect your laptop to Wi-Fi.
       1. Your laptop requests network configuration.
       2. The DHCP server offers an available IP address.
       3. Your laptop accepts the offer.
       4. The DHCP server confirms the assignment.

          DHCP also provides:
       - Subnet mask.
       - Default gateway.
       - DNS server address.

           Real example
        Your laptop might automatically receive:
       - IP address: 192.168.1.10
       - Subnet mask: 255.255.255.0
       - Gateway: 192.168.1.1
       - DNS: 8.8.8.8
   
   What is a Proxy server

        a Proxy Server is an intermediary between a client and another server. It receives 
        requests from the client and forwards them to the destination server.

        How it works
          Imagine you want to access a website:
        1. Your computer sends a request to the proxy server.
        2. The proxy forwards the request to the website.
        3. The website sends its response back to the proxy.
        4. The proxy forwards the response to your computer.

        Types of proxy servers
       - Forward Proxy: Sits between clients and the internet.
       - Reverse Proxy: Sits between users and backend servers.

       Real DevOps example
         You deploy an application with Nginx as a reverse proxy.

       Nginx receives incoming traffic and forwards it to your backend application.

   =======================================================================================






















      
