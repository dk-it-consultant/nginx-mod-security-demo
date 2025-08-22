# Nginx - ModSecurity - ECK stack demo

This is a self contained demo that show how you can setup a KinD cluster with the following features:
- Single node cluster
- MetalLB for routing requests to your ingress without having to use NodePorts, port forwards etc
- Ingress-Nginx with modsecurity enabled and the default OWASP CRS rules activated
- ElasticSearch and Kibana installed within the cluster
- The opentelemetry collector installed and configured to push the pod and modsecurity logs into ElasticSearch


## Used/recommended tools

I have only tested this on a Linux machine since I don't own a Mac of Windows machine. So there might be slight differences and some things may not work on Mac/Windows.
On Windows, use something like Ubuntu on WSL2.

- docker (Docker/Ranger desktop might work, but I am not sure, since on Mac/Windows the "DOCKER_MACHINE" layer might get in your way)
- helm
- kind
- kubectl
- curl (or some other command line http client like wget or httpie)

Optional, nice to have
- k9s
- jq

All these tools can be installed through your distro's package manager, or homebrew (MacOS/Linux)

## Demo infrastucture setup

The image below shows the major components installed in this demo.

![Demo components](./images/components-2025-08-22-1409.png)

### Create a kind demo cluster

``` sh
kind create cluster --config ./kind/demo-cluster.yaml
```

### Install MetalLB loadbalancer

``` sh
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.15.2/config/manifests/metallb-native.yaml
```

Find out your Kind cluster docker network IPAM config to let MetalLB use for its address pool
``` sh
docker network inspect -f '{{ .IPAM.Config }}' kind
```
Which would get you something like this as output. Take note of the network range.
``` sh
[{fc00:f853:ccd:e793::/64   map[]} {172.18.0.0/16  172.18.0.1 map[]}]
```

Update the file `./loadbalancer/metal-lb-pool.yaml` to reflect your IPAM range and apply the config map
``` sh
kubectl apply -f ./loadbalancer/metal-lb-pool.yaml
```

### Install cert-mananager

Cert Manager is used by the ECK stack to generete certificates for internal communication. Furthermore a self-signed issuer is created to allow you to expose the ingress resources on HTTPS.

Install the cert manager using:
``` sh
helm install \
  cert-manager oci://quay.io/jetstack/charts/cert-manager \
  --version v1.18.2 \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true
```

And when the cert manager is up and running, install the self-signed cluster issuer using:
``` sh
kubectl apply -f ./cert-mananger/cluster-issuer.yaml
```

### Install ingress-nginx using helm

Ingress is installed with some extra (override) values to enable *mod_security* and *the default owasp-crs rules* as per the ingress-nginx documentation

``` yaml
controller:
  config:
    # Enables Modsecurity
    enable-modsecurity: "true"

    # Update ModSecurity config and rules
    modsecurity-snippet: |
      # this enables the default OWASP Core Rule Set
      Include /etc/nginx/owasp-modsecurity-crs/nginx-modsecurity.conf

      # Enable prevention mode. Options: DetectionOnly,On,Off (default is DetectionOnly)
      SecRuleEngine On

      # Enable scanning of the request body
      SecRequestBodyAccess On

      # Enable XML and JSON parsing
      SecRule REQUEST_HEADERS:Content-Type "(?:text|application(?:/soap\+|/)|application/xml)/" \
        "id:200000,phase:1,t:none,t:lowercase,pass,nolog,ctl:requestBodyProcessor=XML"

      SecRule REQUEST_HEADERS:Content-Type "application/json" \
        "id:200001,phase:1,t:none,t:lowercase,pass,nolog,ctl:requestBodyProcessor=JSON"

      # Reject if larger (we could also let it pass with ProcessPartial)
      SecRequestBodyLimitAction Reject

      # Send ModSecurity audit logs to the stdout (only for rejected requests)
      SecAuditLog /var/log/nginx/modsecurity_audit.log

      # format the logs in JSON
      SecAuditLogFormat JSON

      # could be On/Off/RelevantOnly
      SecAuditEngine RelevantOnly

```

Add the ingress nginx repo
``` sh
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx && helm repo update
```
And install the chart with the modsecurity plugin enabled and the owasp-crs rules active
``` sh
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
    --namespace ingress-nginx --create-namespace \
    --values ./ingress-nginx/helm-values.yaml
```

### Install echo server (demo application) and create an ingress

``` sh
kubectl apply -f ./demo-app/echo-deployment.yaml
```

To get the loadbalancer ip address of the ingress controller

``` sh
LB_IP=$(kubectl -n ingress-nginx get svc ingress-nginx-controller --output jsonpath='{.status.loadBalancer.ingress[0].ip}')
```

Next generate an ingress definition for the demo app and apply directly:
``` sh
cat << EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: echo-ingress
spec:
  ingressClassName: nginx
  rules:
  - host: echo-${LB_IP}.nip.io
    http:
      paths:
      - backend:
          service:
            name: echoserver
            port:
              number: 80
        path: /
        pathType: Prefix
EOF
```

Validate the app is reachable by calling (the `| jq` part is optional, but gives you a nice readable output)

``` sh
curl echo-${LB_IP}.nip.io | jq
```
And the following request should get you in trouble (HTTP 403 forbidden)
``` sh
curl -vv "echo-{$LB_IP}.nip.io/?param=\"><script>alert(1);</script>"
```
Check the logs
``` sh
curl -vv "echo-{$LB_IP}.nip.io/?param=\"><script>alert(1);</script>"
```
There should be something like this at the end of the logs
``` plain
2025/08/21 17:09:24 [error] 1193#1193: *9743 [client 10.244.0.1] ModSecurity: Access denied with code 403 (phase 2). Matched "Operator `Ge' with parameter `5' against variable `TX:BLOCKING_INBOUND_ANOMALY_SCORE' (Value: `20' ) [file "/etc/nginx/owasp-modsecurity-crs/rules/REQUEST-949-BLOCKING-EVALUATION.conf"] [line "222"] [id "949110"] [rev ""] [msg "Inbound Anomaly Score Exceeded (Total Score: 20)"] [data ""] [severity "0"] [ver "OWASP_CRS/4.15.0"] [maturity "0"] [accuracy "0"] [tag "anomaly-evaluation"] [tag "OWASP_CRS"] [hostname "echo-172.18.200.200.nip.io"] [uri "/"] [unique_id "175579616486.476418"] [ref ""], client: 10.244.0.1, server: echo-172.18.200.200.nip.io, request: "GET /?param="><script>alert(1);</script> HTTP/1.1", host: "echo-172.18.200.200.nip.io"
10.244.0.1 - - [21/Aug/2025:17:09:24 +0000] "GET /?param=\x22><script>alert(1);</script> HTTP/1.1" 403 146 "-" "curl/8.14.1" 125 0.000 [default-echoserver-80] [] - - - - 99aa89aadf01e5a1c82ae586598758c3
```

## Sending (modsecurity) logs to ElasticSearch using the OpenTelemetry collector

Before we can send any data to ElasticSearch, we first need to deploy it. We will deploy it on our demo cluster. Since we're running a KinD (K8S in Docker) cluster
we need to make sure you docker runtime has enough resources. Please follow the guidelines on the [ElasticSearch Docker](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-docker-prod) page.

### Deploy the ECK stack into the demo cluster

Add the Elastic helm repo
``` sh
helm repo add elastic https://helm.elastic.co && helm repo update
```
And install the elastic operator chart using
``` sh
helm upgrade --install eck-operator --namespace elastic-system --create-namespace elastic/eck-operator
```

Next, add the ECK quickstart chart, which install ElasticSearch and Kibana in a single node setup with some sane defaults.
``` sh
helm upgrade --install es-kb-quickstart elastic/eck-stack -n elastic-stack --create-namespace
```
It will take a few minutes before all is up and running. You can use the `kubectl -n elastic-stack get all` command to see if all pod are up and ready.

You can get the initial super user password for logging into the Kibana UI, by using
``` sh
KIBANA_SU_PWD=$(kubectl -n elastic-stack get secrets elasticsearch-es-elastic-user -o jsonpath='{.data.elastic}' | base64 -d) && echo $KIBANA_SU_PWD
```

If you port-forward the Kibana UI, you should be able to login with the username `elastic` and the password you just fetched
``` sh
kubectl -n elastic-stack port-forward deployments/es-kb-quickstart-eck-kibana-kb 5601:5601
```
To login open your browser at https://localhost:5601/ (and accept the certificate warning)

You also need this password to setup the OpenTelemetry collector.

## OTEL Collector

Add the OTEL helm repo
``` sh
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts && helm repo update
```
Next, update the `./otel/helm-values.yaml` file on line 10 with the elastic superuser password you fetched earlier.

And install the collector
``` sh
helm upgrade --install otel-collector open-telemetry/opentelemetry-collector \
    --namespace log-collection --create-namespace \
    --values ./otel/helm-values.yaml
```
After a few minutes you should see data coming into ElasticSearch.

Hit the echo service a few times with good and bad requests, and you should see them in the logs

![Screenshot of logs](./images/screenshot_20250822-134647.png)
