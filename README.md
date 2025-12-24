

### Diagram / Screenshot 1
![Image 1](images/image.png)

### Diagram / Screenshot 2
![Image 2](images/image2.png)

## Getting Started

### Prerequisites

- Java 17+
- Maven
- Docker
- Minikube
- `kubectl`

### Build and Run Locally

1. **Build the application:**
   ```bash
   mvn clean package
   ```

2. **Run locally:**
   ```bash
   java -jar target/demo-k8s-0.0.1-SNAPSHOT.jar
   ```

### Deploy to Kubernetes (Minikube)

1. **Start Minikube:**
   ```bash
   minikube start
   ```

2. **Build Docker image in Minikube environment:**
   ```bash
   eval $(minikube docker-env)
   docker build -t demo-k8s:1.0.0 .
   ```

3. **Apply Kubernetes manifests:**
   ```bash
   kubectl create namespace lab-k8s
   kubectl apply -f k8s-configmap.yaml
   kubectl apply -f k8s-deployment.yaml
   kubectl apply -f k8s-service.yaml
   ```

4. **Access the application:**
   You can access the service via NodePort or port-forwarding:
   ```bash
   kubectl port-forward svc/demo-k8s-service 9092:8080 -n lab-k8s
   ```
   Then visit: `http://localhost:9092/api/hello`
