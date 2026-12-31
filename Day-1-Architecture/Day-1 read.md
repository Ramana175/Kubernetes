

# Kubernetes Architecture

Understanding how Kubernetes manages containerized applications through the Control Plane and Worker Nodes.

## 1. Introduction

Kubernetes (K8s) is an open-source container orchestration platform used to deploy, scale and manage containerized applications.

A Kubernetes cluster consists of a **Control Plane** and **Worker Nodes**. The Control Plane manages the cluster, while Worker Nodes run application workloads.

## 2. Kubernetes Cluster Architecture

```text
                    KUBERNETES CLUSTER
                            |
              +-------------+-------------+
              |                           |
         CONTROL PLANE                WORKER NODES
              |                           |
      +-------+-------+           +-------+-------+
      |       |       |           |               |
   API     Scheduler  etcd      Kubelet      Container
  Server                       Kube-proxy     Runtime
      |
  Controller
   Manager
```

### Control Plane

The Control Plane manages the entire Kubernetes cluster.

Its main responsibilities are:

- Receives and processes cluster requests.
- Maintains the desired state of applications.
- Decides where Pods should run.
- Monitors the cluster and manages its resources.

### Worker Nodes

Worker Nodes are the machines where application Pods run.

They provide the environment required to run and manage application containers.

**Example:** If we deploy `my-app` with three replicas, Kubernetes runs three Pods across the available Worker Nodes.

## 3. Control Plane Components

### 3.1 API Server

The API Server is the main entry point for communicating with the Kubernetes cluster.

- Receives requests from users and Kubernetes components.
- Validates and processes API requests.
- Handles authentication and authorization.
- Provides access to cluster information stored in etcd.

**Example:**

When we execute `kubectl apply -f deployment.yaml`, the request goes to the API Server.

**Key point:** API Server acts as the front door of Kubernetes.

### 3.2 etcd

etcd is a distributed key-value database that stores Kubernetes cluster information.

- Stores cluster configuration and state.
- Stores information about Pods, Deployments, Services and other resources.
- Provides the data required by Kubernetes components.

**Example:** When we create a Deployment for `my-app`, its desired configuration is stored in etcd.

**Key point:** etcd is the backing store of Kubernetes.

### 3.3 Scheduler

The Scheduler decides which Worker Node should run a newly created Pod.

- Watches for Pods that do not have a node assigned.
- Checks available CPU and memory.
- Considers scheduling requirements such as node selectors and affinity.
- Selects a suitable Worker Node and records the assignment through the API Server.

**Example:** If we create three `my-app` Pods, the Scheduler selects suitable Worker Nodes for them.

**Key point:** Scheduler decides where a Pod runs. It does not start containers.

### 3.4 Controller Manager

The Controller Manager runs controllers that continuously monitor the cluster and maintain the desired state.

- Monitors Kubernetes resources.
- Compares the desired state with the actual state.
- Takes action when the two states do not match.
- Runs controllers such as Deployment Controller and ReplicaSet Controller.

**Example:** If our `my-app` Deployment requires three replicas and one Pod gets deleted, the controllers work to create a replacement.

**Key point:** Controllers help Kubernetes maintain the desired state.

### 3.5 Cloud Controller Manager

The Cloud Controller Manager connects Kubernetes with cloud provider infrastructure.

- Integrates Kubernetes with cloud services.
- Manages cloud-related resources.
- Helps manage cloud load balancers, routes and node information.

**Example:** In AWS, it can help Kubernetes integrate with cloud load balancers.

**Key point:** Handles cloud-specific operations and is optional.

## 4. Worker Node Components

### 4.1 Kubelet

Kubelet is an agent that runs on every Worker Node.

- Watches the API Server for Pods assigned to its node.
- Communicates with the container runtime through CRI.
- Makes sure containers run according to the Pod specification.
- Reports Pod and Node status to the API Server.

**Example:** When a `my-app` Pod is assigned to Worker Node 1, kubelet on that node makes sure the Pod runs.

**Key point:** Kubelet manages the Pod lifecycle on its Worker Node.

### 4.2 Container Runtime

The Container Runtime is responsible for running containers.

Common examples:

- containerd
- CRI-O

Its responsibilities include pulling images, creating containers, starting and stopping containers, and managing their execution.

**Example:** When kubelet needs to start a `my-app` container, containerd pulls the required image and starts it.

**Key point:** Kubelet manages Pods; containerd runs containers.

### 4.3 Kube-proxy

Kube-proxy runs on Worker Nodes and helps implement Kubernetes Service networking.

- Maintains network rules for Services.
- Helps forward Service traffic to the appropriate Pods.

**Key point:** Some networking solutions can provide Service proxy functionality without kube-proxy.

## 5. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes. A Pod contains one or more containers. Containers inside a Pod share the same network namespace and can share storage volumes. Kubernetes manages containers through Pods.

**Example:** If we configure three replicas for `my-app`, Kubernetes creates three Pods to run the application.

## 6. CRI vs CNI

| CRI | CNI |
|---|---|
| Container Runtime Interface | Container Network Interface |
| Connects kubelet with the container runtime | Provides an interface for Pod networking |
| Used for container management | Used for Pod network configuration |
| Example: containerd | Example: Calico |

**In simple terms:**

- CRI → Container management.
- CNI → Pod networking.

## 7. Kubernetes Application Workflow

Let's understand how Kubernetes works with a practical example.

**Scenario:** Deploy `my-app` with three replicas across two Worker Nodes.

### 7.1 Deployment Flow

```text
                    USER
                      |
                      | kubectl apply
                      v
                  API SERVER
                      |
             +--------+--------+
             |                 |
             v                 v
           etcd        CONTROLLER MANAGER
                              |
                              | Creates ReplicaSet
                              | and Pod objects
                              v
                          SCHEDULER
                              |
                              | Assigns Pods
                              v
                 +------------+------------+
                 |                         |
                 v                         v
            WORKER NODE 1             WORKER NODE 2
                 |                         |
              Kubelet                   Kubelet
                 |                         |
          Container Runtime        Container Runtime
                 |                         |
                 v                         v
             my-app Pod 1             my-app Pod 2
                                      my-app Pod 3
```

**Workflow:**

1. We submit the Deployment YAML using `kubectl apply`.
2. API Server receives and validates the request.
3. etcd stores the cluster state.
4. Deployment Controller creates a ReplicaSet.
5. ReplicaSet Controller creates three Pod objects.
6. Scheduler assigns the Pods to suitable Worker Nodes.
7. Kubelet receives the assigned Pod specifications.
8. Kubelet communicates with the container runtime.
9. Container runtime pulls the image and starts the containers.
10. Kubelet reports the Pod status to the API Server.

**Result:** Three `my-app` Pods are running across the two Worker Nodes.

### 7.2 Application Traffic Flow

Once the application Pods are running, users can access them through a Kubernetes Service.

```text
                 USER / CLIENT
                       |
                       | Application Request
                       v
                KUBERNETES SERVICE
                       |
                 +-----+-----+
                 |           |
                 v           v
              POD 1        POD 2
                 |           |
                 v           v
              my-app       my-app
                 |           |
                 +-----+-----+
                       |
                       v
                    RESPONSE
                       |
                       v
                      USER
```

**Workflow:**

1. User sends a request to the application Service.
2. Service identifies the available Pods using its selector.
3. Traffic is forwarded to one of the selected Pods.
4. The application processes the request.
5. The response is returned to the user.

**Remember:** Deployment manages Pods, while Service provides a stable way to access them.

## 8. Interview Questions

### 1. What is the difference between Docker and Kubernetes?

Docker is a platform used to build, package and run containers. Kubernetes is a container orchestration platform used to deploy, manage and scale containers across multiple machines.

**Example:** Docker builds and runs the `my-app` container, while Kubernetes manages multiple `my-app` Pods across Worker Nodes.

### 2. What is a Kubernetes cluster, and how does it work?

A Kubernetes cluster is a group of machines working together to run containerized applications. It consists of a Control Plane and Worker Nodes.

The Control Plane manages the cluster, while Worker Nodes run application Pods.

**Example:** When we deploy `my-app` with three replicas, the Control Plane manages the deployment and schedules the three Pods on available Worker Nodes.

### 3. What are the main parts of Kubernetes architecture?

Control Plane and Worker Nodes.

### 4. What is the role of API Server?

It is the entry point for Kubernetes API requests.

### 5. What is etcd?

It is the key-value database that stores Kubernetes cluster information.

### 6. What is the role of Scheduler?

It selects a suitable Worker Node for a Pod.

### 7. What is the role of Controller Manager?

It runs controllers that maintain the desired state of the cluster.

### 8. What is kubelet?

It is an agent that manages Pod execution on a Worker Node.

### 9. What is a Container Runtime?

It runs and manages containers. Examples include containerd and CRI-O.

### 10. What is the difference between a Pod and a Container?

A Pod is the smallest deployable unit in Kubernetes and can contain one or more containers.

### 11. What is CRI?

CRI is the interface between kubelet and the container runtime.

### 12. What is CNI?

CNI provides an interface used by network plugins to configure Pod networking.

## 9. Official Documentation

- [Kubernetes Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes Nodes](https://kubernetes.io/docs/concepts/architecture/nodes/)

