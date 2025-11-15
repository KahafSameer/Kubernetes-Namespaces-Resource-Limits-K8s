# Kubernetes Namespaces and Resource Management

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![YAML](https://img.shields.io/badge/YAML-000000?style=for-the-badge&logo=yaml&logoColor=white)](https://yaml.org/)

**Learn how to effectively manage resources in Kubernetes using Namespaces, Resource Requests, and Limits!**

## 📖 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Files Explanation](#files-explanation)
  - [namespace.yaml](#namespaceyaml)
  - [pod-limits.yaml](#pod-limitsyaml)
- [Notes](#notes)
  - [Memory Units](#memory-units)
  - [CPU Units](#cpu-units)
  - [Best Practices](#best-practices)
- [Further Reading](#further-reading)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## 🎯 Overview

This project provides a practical demonstration of how to create and configure Kubernetes Namespaces along with Resource Quotas (Requests and Limits) for Pods. This is crucial for optimizing resource utilization and isolating different environments within a shared Kubernetes cluster.

The project includes two YAML files:

-   **`namespace.yaml`**: Defines a Kubernetes Namespace named `dev-ns` to provide logical isolation for resources.
-   **`pod-limits.yaml`**: Defines a Pod within the `dev-ns` namespace, configured with specific CPU and memory resource requests and limits.

The Pod utilizes the `busybox` image and executes a sleep command for demonstration purposes.

## 🛠️ Prerequisites

Before you begin, ensure you have the following:

-   A running Kubernetes cluster (e.g., Minikube, Kind, or a cloud provider like GKE/AKS).
-   `kubectl` CLI tool installed and configured to connect to your cluster.
-   Basic understanding of Kubernetes concepts, including Namespaces, Pods, and Resource Management.

## 🚀 Setup

Follow these steps to deploy the example:

1.  **Clone the Repository:**

    ```bash
    git clone <your-repo-url>
    cd "Kubernetes Namespaces & Resource Limits  K8s"
    ```

2.  **Apply the Namespace:**

    ```bash
    kubectl apply -f namespace.yaml
    ```

3.  **Apply the Pod with Resource Limits:**

    ```bash
    kubectl apply -f pod-limits.yaml
    ```

4.  **Verify the Deployment:**

    -   Check the Namespace:

        ```bash
        kubectl get namespaces
        ```

    -   Check the Pod:

        ```bash
        kubectl get pods -n dev-ns
        ```

    -   View Pod Details:

        ```bash
        kubectl describe pod limited-pod -n dev-ns
        ```

## 📁 Files Explanation

### namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev-ns
```

-   This file creates a Namespace called `dev-ns`, enabling you to logically isolate Kubernetes resources.

### pod-limits.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: limited-pod
  namespace: dev-ns
spec:
  containers:
    - name: busyboxcontainers
      image: busybox
      command: ["sh", "-c", "sleep 3600"]
      resources:
        limits:
          memory: "128Mi"
          cpu: "200m"
        requests:
          memory: "64Mi"
          cpu: "100m"
```

-   This file defines a Pod with resource constraints.
    -   **Limits**: Specifies the maximum amount of resources a container can use.
    -   **Requests**: Specifies the guaranteed minimum amount of resources allocated to the container.

## 📝 Notes

### Memory Units

-   **Mebibytes (Mi)**: The standard unit for memory in Kubernetes. 1 Mi = 1,048,576 bytes (binary-based).
-   **Megabytes (MB)**: 1 MB = 1,000,000 bytes (decimal-based).
-   Note: Mebibytes are slightly larger than megabytes. For example, 128 Mi is approximately 134 MB.

### CPU Units

-   **Millicores (m)**: Fractional CPU units used for fine-grained CPU allocation.
    -   1000m = 1 full CPU core.
    -   100m = 10% of a CPU core.
-   This allows precise control over CPU allocation in multi-tenant environments.

### Best Practices

-   Always define both `requests` and `limits` to ensure predictable resource usage and prevent resource contention.
-   Monitor resource usage with `kubectl top pods -n dev-ns` to dynamically adjust limits based on application needs.
-   Leverage Namespaces to isolate different environments (e.g., development, staging, production).

## 📚 Further Reading

-   [Kubernetes Namespaces Documentation](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
-   [Kubernetes Resource Quotas Documentation](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
-   [Kubernetes Resource Management Documentation](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

## 🤝 Contributing

We welcome contributions! Feel free to fork this repository and submit pull requests for improvements, bug fixes, or new examples.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

## 🧑‍💻 Author

Kahaf Sameer, a DevOps Engineer.
