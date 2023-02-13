# Overview
For Kubernetes version >= 1.27, AKS clusters with Azure NPM enabled have a behavior change for k8s services of type LoadBalancer and NodePort.

This change only affects ingress traffic to 1) the public IP of the k8s LoadBalancer service and 2) the node port of the k8s LoadBalancer or NodePort service. Also, there is no change in behavior for services with `externalTrafficPolicy=Local`.

## Is my Cluster Affected?
### Required Kubectl Version
NOTE: Please upgrade `kubectl` to version >= 1.23.16 (the oldest stable version). Otherwise, jsonpath can have unexpected output. For information on binaries, see https://kubernetes.io/releases/download/#binaries.

This TSG has been tested on a cluster with k8s v1.24.9 using `kubectl` 1.23.16.

### 1. Get all relevant services
#### Linux
`kubectl get svc --all-namespaces -o jsonpath="{range .items[*]}{.metadata.namespace} {.metadata.name} type={.spec.type} externalTrafficPolicy={.spec.externalTrafficPolicy} selector={.spec.selector} {'\n'}{end}" | grep "type=LoadBalancer\|type=NodePort" | grep -v "externalTrafficPolicy=Local" > tmp-svc.txt`

#### Windows
`kubectl get svc --all-namespaces -o jsonpath="{range .items[*]}{.metadata.namespace} {.metadata.name} type={.spec.type} externalTrafficPolicy={.spec.externalTrafficPolicy} selector={.spec.selector} {'\n'}{end}" | Select-String "type=LoadBalancer|type=NodePort" | Select-String -notMatch "externalTrafficPolicy=Local" > tmp-svc.txt`

### 2. For each Service, find relevant NetworkPolicies
#### Linux
`kubectl get networkpolicy -n $serviceNamespace -o jsonpath="{range .items[*]}{.metadata.namespace} {.metadata.name} podSelector={.spec.podSelector} policyTypes={.spec.policyTypes} {'\n'}{end}" | grep 'policyTypes=\["Ingress"\|policyTypes=\["Egress","Ingress"\]' > tmp-netpol-$serviceNamespace.txt`

#### Windows
`kubectl get networkpolicy -n $serviceNamespace -o jsonpath="{range .items[*]}{.metadata.namespace} {.metadata.name} podSelector={.spec.podSelector} policyTypes={.spec.policyTypes} {'\n'}{end}" | Select-String 'policyTypes=\["Ingress"|policyTypes=\["Egress","Ingress"\]' > tmp-netpol-$serviceNamespace.txt`

### 3. Align NetworkPolicies with k8s specification
#### Does this NetworkPolicy isolate ingress to this Service?
Compare the Service's selector from step 1 to the NetworkPolicy's podSelector from step 2. 

> NOTE: `podSelector={}` means the NetworkPolicy isolates *all* traffic.

##### Service has no selector?
If the Service does *not* have a selector, find the Endpoints (backend Pods) e.g. with `kubectl describe svc -n $namespace`. Then find those Pods' labels e.g. with `kubectl get pod -n $namespace --show-labels`.

#### Review/Update NetworkPolicies
If at least one NetworkPolicy isolates ingress to the Service, ensure your configuration allows all client IPs to the Service, in-line with the k8s specification.

##### Example Rules
Again, these suggestions are for Services with `externalTrafficPolicy=Cluster`. For more information about this setting, see https://kubernetes.io/docs/concepts/services-networking/service/.

###### Example Rules for traffic sent to LoadBalancer Public IP
Allow traffic to the Service's target port from:
- Azure's Health Probe IP (168.63.129.16)
- Other client IPs. For example:
    - IPs of clients sending to the LB's Public IP
    - Node IPs (in case the service SNATs traffic to another node as defined under `externalTrafficPolicy=Cluster`).

###### Example Rules for traffic sent to a node port (LoadBalancer or NodePort service)
Allow traffic to the Service's target port from:
- the IP of the node to which traffic is sent (in case the service SNATs traffic to another node as defined under `externalTrafficPolicy=Cluster`).

###### Example Yaml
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

# FAQs
### What version of NPM will this behavior change occur?
This change will occur for AKS clusters with Kubernetes version >= 1.27. To see your cluster's version, run `kubectl get node -owide`.

For Kubernetes 1.27+, NPM will have:
- version v1.4.32+ (run `kubectl describe ds -n kube-system azure-npm`)
- PlaceAzureChainFirst=True run (`kubectl describe cm -n kube-system azure-npm-config`)

### Is all traffic to LoadBalancer/NodePort Services affected?
This change only affects ingress traffic to 1) the public IP of the k8s LoadBalancer service and 2) the node port of the k8s LoadBalancer or NodePort service. Also, there is no change in behavior for services with `externalTrafficPolicy=Local`.