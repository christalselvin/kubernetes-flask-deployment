![Flask on Kubernetes — a blue ship’s wheel](docs/cover.jpg)

# Flask on Kubernetes

[![Checks](https://github.com/christalselvin/kubernetes-flask-deployment/actions/workflows/checks.yml/badge.svg)](https://github.com/christalselvin/kubernetes-flask-deployment/actions/workflows/checks.yml)

A local deployment lab with two Flask replicas. The [Service](service.yaml) selects pods labeled `app: flask-app` and forwards port 5000 to the application. The [Deployment](deployment.yaml) uses a local image with `imagePullPolicy: Never`.

![A Kubernetes Service routes each example connection to one of two Flask pods on port 5000.](docs/workflow.svg)

## Run with kind

Use Docker, kind and kubectl on a development machine. The commands create a dedicated cluster named `flask-lab`. Use an unused cluster name and check your active context first.

```sh
kind create cluster --name flask-lab
docker build -t flask-k8s-app:latest .
kind load docker-image flask-k8s-app:latest --name flask-lab
kubectl --context kind-flask-lab apply -f deployment.yaml -f service.yaml
kubectl --context kind-flask-lab rollout status deployment/flask-deployment --timeout=120s
kubectl --context kind-flask-lab get pods -l app=flask-app
kubectl --context kind-flask-lab port-forward service/flask-service 8080:5000
```

In a second terminal, run `curl -fsS http://127.0.0.1:8080/`. Expect **Kubernetes Deployment Successful**.

## Troubleshooting

- **ErrImageNeverPull** means the node cannot find the local image. Check the cluster name and image tag, then repeat the image load.
- **No service endpoints** means you should compare the Service selector with pod labels and check pod readiness.
- **NodePort unavailable** can reflect the local container network. Port forwarding avoids relying on direct access to node port 30007.

Stop port forwarding with Ctrl+C. To remove only the disposable cluster created above, run `kind delete cluster --name flask-lab`.

[Christal Selvin · DevOps portfolio](https://github.com/christalselvin)
