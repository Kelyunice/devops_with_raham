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


         A. Do running Pods keep serving traffic while the API server is down?

             Yes. Existing Pods can continue running and serving traffic because they run on worker nodes. They don't need the API server for every request.

        B. What can and cannot happen cluster-wide during the outage?
           - Can happen: Existing Pods continue running, applications serve traffic, and existing network rules generally continue working.
           - Cannot reliably happen: Creating or deleting Pods, scaling deployments, updating configurations, scheduling new Pods, or using kubectl to manage the cluster.
        C. Where is cluster state stored?

          In etcd, Kubernetes' distributed key-value database. It stores the cluster's desired and recorded state, including information about Pods, Deployments,
          Services and other resources.

        D. Why is etcd health more critical than API server health?

                Because the API server relies on etcd to read and persist cluster state.
               - API server down: The cluster loses its management interface, but existing workloads may continue running.
               - etcd down: The API server cannot reliably read or save cluster state, severely affecting cluster management.
                  Remember: The API server is the management gateway; etcd is the cluster's data store.
