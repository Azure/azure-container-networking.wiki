# Overview
For Kubernetes version >= 1.27, AKS clusters with Azure NPM enabled have a behavior change for k8s services of type LoadBalancer and NodePort.

This change is in-line with the k8s specification for NetworkPolicy.

## Does this change apply to my Cluster?
To determine if this update will affect your cluster and if action is needed, you can also run this [bash script]() or this [powershell script]().

### 1. Does your cluster have a k8s service of type LoadBalancer or NodePort?
See `kubectl get svc --all-namespaces`.

If no, this update will not affect your cluster, and no action is needed.

If yes, proceed to step 2.

### 2. Is there a NetworkPolicy applied on ingress to the backend pods of this k8s service?
If yes, then your cluster will be affected when it gets upgraded to Kubernetes version >= 1.27.

### Clarification
Technically, this change only affects k8s LoadBalancer/NodePort Services with externalTrafficPolicy=Cluster. 

Additionally, this change only affects ingress traffic to 1) the public IP of the k8s LoadBalancer service and 2) the node port of the k8s LoadBalancer or NodePort service.

## Recommended Action
If at least one NetworkPolicy isolates ingress for the backend Pods of the LoadBalancer/NodePort Service, ensure your configuration aligns with the k8s specification for allowing ingress to that service. Specifically, ensure that the same/another NetworkPolicy allows ingress to the service’s target port from the Client IPs (including Azure’s Health Probe IP for LBs - 168.63.129.16).

### Detailed Steps
#### 1. Find Impacted Services
Find LoadBalancer/NodePort services with `kubectl get svc --all-namespaces`.

This change only affects these Services with externalTrafficPolicy=Cluster. You can view this value for the service with `kubectl describe svc -n $namespace`.

If your Services use externalTrafficPolicy=Local, then no action is required. You can take note of this change in case of switching to externalTrafficPolicy=Cluster in the future.

#### 2. Examine the LoadBalancer/NodePort service in question.
Find the Service's Selector using `kubectl get svc -n $namespace -owide`. 

##### If the Service has an empty Selector
Determine the Endpoints (backend Pods) with `kubectl describe svc -n $namespace`. Find those Pods' labels with `kubectl get pod -n $namespace --show-labels`.

#### 3. Look for a NetworkPolicy isolating ingress for the backend Pods
1. View NetworkPolicies with `kubectl get networkpolicy -n $namespace`.
2. Look for each NetworkPolicy that doesn't have a selector ("<none>", which selects all traffic) or has a selector that matches the backend Pods of the Service (e.g. Service selector is "app=test,debug=true" and NetworkPolicy selector is "app=test").
3. For these NetworkPolicies, see if any defines Ingress rules.

#### 4. Ensure Client IPs are allowed
For NetworkPolicies with Ingress rules found in the previous step, ensure at least one NetworkPolicy allows client IPs of the Service to the backend Pods.

Please follow the k8s NetworkPolicy specification in allowing your client IPs.

##### Example Rules
Here are some rules you could use. Again, these suggestions are for Services with externalTrafficPolicy=Cluster. More about this setting in the k8s documentation.

- For k8s LoadBalancer service, allow traffic to the Service's target port from:
    - Azure's Health Probe IP (168.63.129.16)
    - Other client IPs. For example:
        - IPs of clients sending to the LB's external IP
        - Node IPs from which the LoadBalancer can SNAT traffic to another node.
- For traffic destined to a node port via a k8s LoadBalancer or NodePort service, allow traffic to the Service's target port from:
    - (if desired) the IP of node traffic is sent to in the service SNATs traffic to another node.

```
ingress: 
⁠ - ports: 
    - port: <SERVICE TARGET PORT> 
   from: 
    - ipBlock: 
        cidr: <client IP CIDR> 
    - ipBlock: 
        cidr: 168.63.129.16/32 # Azure Health Probe IP 
```

## FAQs
### What version of NPM will this behavior change occur?
This change will occur for AKS clusters with Kubernetes version >= 1.27. To see your cluster's version, run `kubectl get node -owide`.

For Kubernetes 1.27+, NPM will have:
- version v1.4.32+ (run `kubectl describe ds -n kube-system azure-npm`)
- PlaceAzureChainFirst=True run (`kubectl describe cm -n kube-system azure-npm-config`)

### Is all traffic to LoadBalancer/NodePort Services affected?
The behavior change is specifically for these Services with externalTrafficPolicy=Cluster. The change is strictly for:
- ingress to LoadBalancer Public IPs
- ingress to the node port of LoadBalancer/NodePort Services