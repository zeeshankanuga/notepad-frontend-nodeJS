# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

# Notepad Frontend – Kubernetes Deployment

This project demonstrates how to deploy a **Notepad frontend application** to a Kubernetes cluster using **Namespace, Deployment, and Service** resources.

The application container image is hosted on Docker Hub and runs inside a Kubernetes pod.

---

# Architecture

```
User
 │
 ▼
NodeIP:30007
 │
 ▼
Kubernetes Service (NodePort)
 │
 ▼
Pod (Notepad Application)
```

---

# Prerequisites

Ensure the following tools are installed:

* Kubernetes Cluster
* kubectl
* Docker
* Cloud VM / Server (Example: AWS EC2)

Verify kubectl installation:

```
kubectl version --client
```

---

# Project Structure

```
kubernetes/
│
├── namespace.yaml
├── deployment.yaml
├── service.yaml
└── README.md
```

---

# Step 1: Create Namespace

Create a namespace for isolating the application resources.

Apply the namespace configuration:

```
kubectl apply -f namespace.yaml
```

Verify namespace:

```
kubectl get ns
```

---

# Step 2: Deploy Application

Deploy the notepad application using a Kubernetes deployment.

Apply the deployment configuration:

```
kubectl apply -f deployment.yaml
```

Verify pod status:

```
kubectl get pods -n notepad
```

---

# Step 3: Expose Application Using Service

Create a NodePort service to expose the application externally.

Apply the service configuration:

```
kubectl apply -f service.yaml
```

Verify service:

```
kubectl get svc -n notepad
```

Example output:

```
NAME          TYPE       CLUSTER-IP      PORT(S)
notepad-svc   NodePort   10.96.x.x       80:30007/TCP
```

---

# Step 4: Access the Application

Open the application in a browser using:

```
http://<NodeIP>:30007
```

Example:

```
http://65.1.132.108:30007
```

---

# Step 5: Configure Firewall (AWS EC2)

If the application is running on an EC2 instance, ensure the **NodePort is open in the Security Group**.

Add an inbound rule:

| Type       | Protocol | Port  | Source    |
| ---------- | -------- | ----- | --------- |
| Custom TCP | TCP      | 30007 | 0.0.0.0/0 |

---

# Step 6: Debugging Kubernetes

Check all resources:

```
kubectl get all -n notepad
```

Describe pod:

```
kubectl describe pod <pod-name> -n notepad
```

Check pod logs:

```
kubectl logs <pod-name> -n notepad
```

Example:

```
kubectl logs notepad-54c56c4956-s25d2 -n notepad
```

---

# Step 7: Verify Service Endpoints

Ensure the service is connected to the running pod.

```
kubectl get endpoints -n notepad
```

Expected output should show the **pod IP and container port**.

---

# Step 8: Test Service from Node

SSH into the server and test the service:

```
curl localhost:30007
```

---

# Step 9: Port Forwarding (Alternative Access)

Forward pod port:

```
kubectl port-forward -n notepad pod/<pod-name> 8080:3000
```

Access in browser:

```
http://localhost:8080
```

Forward service port (recommended):

```
kubectl port-forward -n notepad svc/notepad-svc 8080:80
```

---

# Useful Kubernetes Commands

Get all resources:

```
kubectl get all -n notepad
```

Delete deployment:

```
kubectl delete deployment notepad -n notepad
```

Delete service:

```
kubectl delete svc notepad-svc -n notepad
```

Delete namespace:

```
kubectl delete ns notepad
```

---

# Kubernetes Service Types

| Type         | Description                           |
| ------------ | ------------------------------------- |
| ClusterIP    | Internal communication within cluster |
| NodePort     | Exposes service on node port          |
| LoadBalancer | Creates external load balancer        |
| ExternalName | Maps service to external DNS          |

---

# Summary

In this project we:

* Created a Kubernetes namespace
* Deployed a containerized application
* Exposed the application using a NodePort service
* Verified the application using kubectl commands
* Used port forwarding as an alternative access method

---

# Author

Zeeshan Kanuga
