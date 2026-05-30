
Prerequisites	1
Step 1: Connect to a shared EKS cluster	1
Step 2: Create a namespace	1
Step 3: Sample Deployment & Service	2
Step 4 (Optional): Testing your service using Netshoot	4
Step 4: Creating a Ingress Resource with ExternalDNS & Nginx Controller	5
Step 5: Verify record creation in Route53	6
Step 6: Enable LetsEncrypt TLS cert on your Ingress	7
Step 7: Curl your HTTPS endpoint	8
Discussion	9

Prerequisites
Access to an EKS cluster with kubectl configured.
Tools installed:
AWS CLI
Kubectl
Step 1: Connect to a shared EKS cluster

aws eks update-kubeconfig --name shared-eks-cluster --region <your-region>

Step 2: Create a namespace
Start by organizing your resources in a separate namespace:

kubectl create namespace <your-name>-eks-activity


Verify:

kubectl get namespaces


Step 3: Sample Deployment & Service
Save the following YAML to a file named deployment.yaml:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <your-name>-echo-app
  namespace: <your-name>-eks-activity
spec:
  replicas: 1
  selector:
    matchLabels:
      app: echo-app
  template:
    metadata:
      labels:
        app: echo-app
    spec:
      containers:
      - name: echo-container
        image: hashicorp/http-echo
        args:
          - "-text=Hello, NAME!"
        ports:
        - containerPort: 5678


Save the following YAML to a file named service.yaml:

apiVersion: v1
kind: Service
metadata:
  name: <your-name>-echo-service
  namespace: <your-name>-eks-activity
spec:
  selector:
    app: echo-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5678



Apply the YAML:

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml


Verify that your service and deployment pods are running as expected:

kubectl get pods -n <your-name>-eks-activity
kubectl get svc -n <your-name>-eks-activity
kubectl describe deployment <name of deployment> -n <your-name>-eks-activity

#You can also do a port forwarding to test your service from your localhost:9000
kubectl port-forward service/<your-name>-echo-service 9001:80 -n <your-name>-eks-activity

curl localhost:9001




Alternatively, you may also make use of a netshoot pod to test your service as shown in the next step. 

Step 4 (Optional): Testing your service using Netshoot
If you do not wish to use the port forwarding way above to test your service, you may also set up a netshoot pod within your namespace to curl your service.

https://github.com/nicolaka/netshoot 

apiVersion: v1
kind: Pod
metadata:
  name: netshoot
  namespace: <your-name>-eks-activity
spec:
  containers:
  - name: netshoot
    image: nicolaka/netshoot
    command: ["/bin/bash"]
    args: ["-c", "while true; do ping localhost; sleep 60;done"]


Command to exec into your netshoot pod:

kubectl exec -it netshoot -n <namespace> -- bash


Command to test your service from your netshoot pod:

curl <name of your service>.<namespace of your service>

#E.g. curl jaz-echo-service.jaz-eks-activity




Step 5: Creating a Ingress Resource with ExternalDNS & Nginx Controller

This would create a Route53 A record to point to your Load Balancer, which can then route traffic to your service using the Ingress resource.

Save the following YAML to a file named ingress.yaml:

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <your-name>-echo-app-ingress
  namespace: <your-name>-eks-activity
  annotations:
    external-dns.alpha.kubernetes.io/hostname: "<your-name>-echoapp.sctp-sandbox.com" # Route53 Record
spec:
  ingressClassName: nginx
  rules:
  - host: "<your-name>-echoapp.sctp-sandbox.com" # Route53 Record
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: <your-name>-echo-service
            port:
              number: 80


Apply the YAML:

kubectl apply -f ingress.yaml


Verify your ingress resource:

kubectl get ing -n <your-name>-eks-activity
kubectl describe ing -n <your-name>-eks-activity


Step 6: Verify record creation in Route53
You may have to wait for a few minutes for your record to get created in the Route53 Hosted Zone.



You can then curl your DNS (only http / port 80 for now) to see whether it hits your Service. (You may have to wait for a few minutes for your DNS to propagate.) HTTPS wouldn’t work at this point yet.

curl http://<your-name>-echoapp.sctp-sandbox.com




Step 7: Enable LetsEncrypt TLS cert on your Ingress
Append your ingress.yaml to add the following details (Refer to example YAML in next page):

This would create a TLS cert for your domain and store it as a secret. 

annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - "<your-name>-echoapp.sctp-sandbox.com" # Route53 Record
      secretName: <your-name>-tls


Example YAML file shown below for reference:



Apply the YAML and verify:

kubectl apply -f ingress.yaml
kubectl describe ing -n <your-name>-eks-activity


This time round you would be able to see some certificate issuing events in your ingress. The certificate creation may take a while as well.



You can also make use of the following commands to view your TLS key & cert secret:

kubectl describe secret -n <your-namespace>
kubectl get secret -o yaml -n <your-namespace>



Step 8: Curl your HTTPS endpoint
Finally to verify that everything is working properly, curl your DNS via https (443), instead of http(80).

curl https://<your-name>-echoapp.sctp-sandbox.com





Discussion

What are the possible reasons behind the automated creation of TLS Certificate & Route53 records in this activity?
Do you see any other namespaces created (Other than the ones you created for this activity)? (kubectl get ns)
Explore the deployments/services that are created within those namespaces
Additional Materials:
https://github.com/kubernetes-sigs/external-dns 
https://github.com/kubernetes/ingress-nginx 
https://cert-manager.io/docs/ 
https://repost.aws/knowledge-center/eks-troubleshoot-oidc-and-irsa 
Identify the service that is exposing the Nginx Controller’s metrics. Try accessing the service in the /metrics path. What do you see?
