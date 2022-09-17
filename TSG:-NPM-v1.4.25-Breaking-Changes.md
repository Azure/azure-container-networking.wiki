# Existing Behavior < v1.4.25 (with PlaceAzureChainFirst=False)
NPM used to apply security rules *after* kube services in iptables, resulting in some LoadBalancer traffic getting accepted when it should be dropped.

Also, NPM would process every single packet it received, even if the connection had failed before.

# Existing Behavior >= v1.4.25 (with PlaceAzureChainFirst=True)
NPM applies security rules *before* kube services in iptables, so if a Network Policy doesn't accept the LoadBalancer traffic, it will be dropped.

Also, NPM now only processes *new* connections, so if a connection fails, then it won't be "dropped" per se since it won't reach NPM's iptables rules. To be specific, the jump from FORWARD chain to AZURE-NPM chain now has `-m conntrack --state NEW`.

## Mitigation:

One of the below ingress rules will help mitigate this issue. 

### If you know the Source IP Address' and CIDR block

Your network policy isolating the LB service backend pods should allow these two:
1. Azure LoadBalancer health probe IP Address (168.63.129.16/32)
2. allow the list of clients' IP Address CIDR block.


```yaml
ingress:
⁠- from:
    - ipBlock:
        cidr: 168.63.129.16/32
    - ipBlock:
        cidr: <Request originating CIDR block>
```
### If the Source IPs are not known

Adding a port level allow rule for your service will also rectify the issue

```yaml

  ingress:
    - ports:
        - protocol: TCP
          port: <YOUR SERVICE PORT IP>
```

## Identify if your cluster is affected:

**There are two ways to check.**
1. Easier is this first one to get NPM logs. Through logs you can see the NPM version 1 or 2 along with image version. **Version 2 has this change.** 

Command to run: `kubectl logs -n kube-system <npm pod name> | head -n 5`
```
 I0916 21:02:48.930097       1 start.go:77] starting NPM version 2 with image v1.4.32
```
2. through Azure NPM configmap
Command to run: `kubectl get configmap -n kube-system azure-npm-config -oyaml`.
If below two options are true, then you might be affected.  
```
         "EnableV2NPM":             true,
         "PlaceAzureChainFirst":    true
```
```yaml
apiVersion: v1
data:
  azure-npm.json: |
    {
        "ResyncPeriodInMinutes": 15,
        "ListeningPort":         10091,
        "ListeningAddress":      "0.0.0.0",
        "Toggles": {
            "EnablePrometheusMetrics": true,
            "EnablePprof":             false,
            "EnableHTTPDebugAPI":      true,
            "EnableV2NPM":             true,         <- this
            "PlaceAzureChainFirst":    true          <- this
        }
    }
```
# More Detail on the change to LoadBalancer Traffic
See [this PR](https://github.com/Azure/azure-container-networking/pull/1086) for complete details.