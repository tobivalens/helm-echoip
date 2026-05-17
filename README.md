## **Helm Deployment of EchoIP**

Katerine Valens Orejuela - A00399512

The objective of this practice was to deploy the EchoIP application into a Kubernetes cluster using Helm. EchoIP is a lightweight web application that displays information about IP addresses and HTTP requests. During the practice, a local Kubernetes cluster was created, the Helm chart was validated and rendered, the application was deployed, and its accessibility was tested using port forwarding and curl commands.


**PROCCESS**

The first step was to verify that the Kubernetes cluster was running correctly. The output showed that the node named helmechoip was in the Ready state and acting as the control plane node.
![alt text](image.png)

After verifying the cluster, the Helm chart was validated with helm lint . The linting process checks the syntax and structure of the Helm chart files to detect configuration errors before deployment. 

![alt text](image-1.png)

The application was deployed using "helm install echoip ." The deployment output confirmed that the release named echoip was successfully installed in the default namespace. This step created the Kubernetes resources defined in the Helm templates.

![alt text](image-2.png)

Now is important to verify the health of the other resources, first of all the pods are running successfully. Then the service verification shows that was created with clusterIP type, meaning that is only accessible from inside the cluster. Finally the verification of the deployments confirms that is healthy and available.


![alt text](image-3.png)

To access the aplication is necesary doing a port forward to expose the service, creating a tunnel between the local machine and the Kubernetes service, allowing local access to the application.

![alt text](image-4.png)

There are two ways to test: using curls or web interface testing

After deploying the application and configuring port forwarding, the EchoIP web interface was accessed through the browser using http://localhost:8080

The application successfully displayed information related to the queried IP address. In this case, the displayed IP was 127.0.0.1, which corresponds to the localhost address of the local machine.

The interface also showed additional information such as IP address, decimal representation of the IP and hostname associated with the IP address

The “Location” section displayed the message: No coordinates available for this IP address.

This occurred because the application was not configured with GeoIP database files, which are required to retrieve geographic information such as country, city, or coordinates.

![alt text](image-5.png)

The JSON API endpoint was tested with a curl 

![alt text](image-7.png)

The practice successfully demonstrated the deployment of an application on Kubernetes using Helm. Throughout the process, several important steps were completed, including Kubernetes cluster verification, Helm chart validation, application deployment, resource verification, port forwarding configuration, and application testing. The EchoIP application was successfully deployed and accessed locally through Kubernetes networking mechanisms, confirming that the deployment worked correctly. In addition, this practice reinforced important concepts related to Helm charts, Kubernetes Services, Deployments, and port forwarding within a Kubernetes environment.