# Existing Behavior < v1.4.25 (with PlaceAzureChainFirst=False)
NPM used to apply security rules *after* kube services in iptables, resulting in some LoadBalancer traffic getting accepted when it should be dropped.

Also, NPM would process every single packet it received, even if the connection had failed before.

# Existing Behavior >= v1.4.25 (with PlaceAzureChainFirst=True)
NPM applies security rules *before* kube services in iptables, so if a Network Policy doesn't accept the LoadBalancer traffic, it will be dropped.

Also, NPM now only processes *new* connections, so if a connection fails, then it won't be "dropped" per se since it won't reach NPM's iptables rules. To be specific, the jump from FORWARD chain to AZURE-NPM chain now has `-m conntrack --state NEW`.

## Mitigation:

This below ingress rule will help mitigate this issue. Along with this rule, allowed the list of clients to connect to your pod should also be allowed. 

```yaml
ingress:
⁠- from:
    - ipBlock:
        cidr: 168.63.129.16/32
```

# More Detail on the change to LoadBalancer Traffic
See [this PR](https://github.com/Azure/azure-container-networking/pull/1086) for complete details.