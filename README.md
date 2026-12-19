# WordPress on Amazon EKS with Helm and Autoscaling

Deploying WordPress on Amazon EKS with a Helm chart I scaffolded and customized, with resource limits and a Horizontal Pod Autoscaler, then load-testing it with Siege.

This is the follow-up to my [LAMP lift and shift](https://github.com/SomoneL/AWS-Lift-and-Shift-Project). That project ran WordPress on a single EC2 instance, so one failed server meant downtime. This one runs the same app on Kubernetes, which replaces failed pods and can scale with demand.

## Architecture

<!-- Add a diagram here: docs/architecture.png -->

| Layer | Tool | What it does |
|---|---|---|
| Cluster | **eksctl** | Creates the VPC across multiple AZs, the managed control plane, IAM roles and a managed node group (3 nodes, scales 3–6) |
| Operate | **kubectl** | Connects to the cluster and inspects pods, services and the HPA |
| Install | **Helm** | Chart scaffolded with `helm create` and customized: WordPress image, Service (type LoadBalancer), CPU and memory requests and limits |
| Scale | **HPA + Metrics Server** | Adds pods when average CPU passes 50% (1–5 replicas) |
| Test | **Siege** | Load test from outside the cluster |

## Build

```bash
# 1. Create the cluster (managed node group, 3 nodes, scales to 6)
eksctl create cluster \
  --name enterprise-cluster-2 \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.micro \
  --nodes 3 --nodes-min 3 --nodes-max 6 \
  --managed

# 2. Connect kubectl and confirm the nodes are Ready
aws eks update-kubeconfig --name enterprise-cluster-2 --region us-east-1
kubectl get nodes

# 3. Install the app with Helm
helm install my-microservice ./my-microservice
helm status my-microservice
kubectl get pods,svc

# 4. Add the autoscaler
kubectl apply -f hpa.yaml
kubectl get hpa
```

## Repo layout

```
my-microservice/   Helm chart (Chart.yaml, values.yaml, templates/)
hpa.yaml           Horizontal Pod Autoscaler: 50% CPU, 1–5 replicas
```

![eksctl creating the cluster](docs/01-eksctl-create.png)
![Three worker nodes Ready](docs/02-nodes-ready.png)
![Helm release deployed with a LoadBalancer service](docs/03-helm-status.png)

Once the Service shows an `EXTERNAL-IP`, that address loads the WordPress setup page.

**Scope note:** this version runs the WordPress container only, with no database or persistent volume. It proves the cluster, the Helm deploy, the load balancer and autoscaling. A database is the first item under improvements.

## Security

- eksctl creates separate, scoped IAM roles for the control plane and the worker nodes.
- CPU and memory **limits** stop one pod from starving the others on a node.
- No credentials are committed to this repo.

## Results

- **Deployment:** the Helm release installed and the WordPress setup page loaded from the load balancer's external address.

  ![WordPress setup page served through the load balancer](docs/04-wordpress-setup.png)
- **Load test:** Siege ran as a pod in the cluster with 100 concurrent users against the load balancer: **15,231 transactions in about 4 minutes, 99.76% availability**, 223 ms average response time, 37 failed requests.

  ![Siege results](docs/06-siege-results.png)
- **Autoscaling:** the HPA was configured and reporting live CPU metrics, but CPU stayed under the 50% target during the test, so **no scale-out occurred**. The next step is a heavier test to show it adding pods.

  ![HPA reporting CPU against the 50% target](docs/05-hpa-fix.png)

## Troubleshooting notes

- **HPA showed `<unknown>` targets.** It pointed at a deployment named `wordpress`, but Helm had named it `my-microservice`. After fixing the target name and confirming Metrics Server was running, it reported real CPU numbers.
- **`persistence.enabled: true` did nothing.** I set it in `values.yaml`, but the generic chart from `helm create` has no template that reads it, so no volume was ever created. A values setting only works if a template uses it.

## Teardown

Order matters, or a load balancer keeps billing:

```bash
kubectl delete all --all            # removes the load balancer first
eksctl delete cluster --name enterprise-cluster-2 --region us-east-1
```

Then check EC2, Load Balancers and VPC in the console for anything left behind.

## What I'd improve

- Add a database: **Amazon RDS** for MySQL, so the WordPress pods stay stateless and data survives pod restarts.
- Replace the per-service load balancer with an **ALB Ingress** through the AWS Load Balancer Controller.
- Define the cluster in **Terraform** instead of eksctl.
- Add **HTTPS** with ACM.
- Add the **Cluster Autoscaler** or Karpenter so nodes scale with pods.
- Push heavier load to prove HPA scale-out.
