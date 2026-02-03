# 🚀 Kubernetes Migration Factory (KMF)

**Kubernetes Migration Factory (KMF)** is a command-line orchestration tool written in **Golang** that enables **large-scale migration of Kubernetes workloads to Amazon EKS**.

KMF automates and coordinates the migration lifecycle—**scanning source clusters, generating deployment blueprints, transforming manifests, and deploying workloads into Amazon EKS**—reducing migration timelines from weeks to minutes while minimizing human error.

---

## 📌 Key Capabilities

* 🔍 Scan source Kubernetes clusters and generate workload blueprints
* 🧩 Identify and transform Kubernetes manifests for Amazon EKS compatibility
* 📦 Generate Helm charts for migrated workloads
* 🔄 Migrate container images from third-party registries to Amazon ECR
* 🤖 Provide AWS-native service recommendations based on workload metadata
* 📊 Support migration at scale through automation and orchestration

---

## 🏗 Architecture

![Architecture](docs/kmf-architecture.jpg)

![KMF CLI Logic](docs/kubernetes-migration-CLI-Logic.jpg)

KMF runs on a workstation or server that has access to both the **source Kubernetes cluster** and the **destination Amazon EKS cluster** using kubeconfig authentication.

---

## 🛠 Prerequisites

Before using KMF, ensure the following:

* An existing **Amazon EKS cluster**

  * Refer to: [https://docs.aws.amazon.com/eks/latest/userguide/create-cluster.html](https://docs.aws.amazon.com/eks/latest/userguide/create-cluster.html)
* kubeconfig access to **both source and destination clusters**
* `kubectl` configured for both clusters
* Go installed (only required if building from source)

  * [https://golang.org/doc/install](https://golang.org/doc/install)
* Docker authentication configured for:

  * Amazon ECR
  * Any third-party registries used (GCR, DockerHub, GitLab, MCR)

---

## 🔐 Required AWS IAM Permissions

KMF requires permissions to create and manage Amazon ECR repositories and push images.

Minimum IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListImagesInRepository",
      "Effect": "Allow",
      "Action": ["ecr:ListImages"],
      "Resource": "arn:aws:ecr:<AWS-REGION>:<AWS-ACCOUNT>:repository/*"
    },
    {
      "Sid": "GetAuthorizationToken",
      "Effect": "Allow",
      "Action": ["ecr:GetAuthorizationToken"],
      "Resource": "*"
    },
    {
      "Sid": "ManageRepositoryContents",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:GetRepositoryPolicy",
        "ecr:DescribeRepositories",
        "ecr:ListImages",
        "ecr:DescribeImages",
        "ecr:BatchGetImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage"
      ],
      "Resource": "arn:aws:ecr:<AWS-REGION>:<AWS-ACCOUNT>:repository/*"
    }
  ]
}
```

---

## 📦 Installing KMF CLI

### Option 1: Use Prebuilt Binary (Recommended)

Download the appropriate binary for your OS from the **Releases** section.

| OS      | Binary Name |
| ------- | ----------- |
| macOS   | `kmf_mac`   |
| Linux   | `kmf`       |
| Windows | `kmf.exe`   |

> Binaries are built for **64-bit (amd64)** systems.

Optional: Add the binary to your system `PATH`.

---

### Option 2: Build from Source

```bash
git clone https://github.com/<org>/kubernetes-migration-factory.git
cd kubernetes-migration-factory
go build -o ./bin/kmf
```

---

## ⚙️ Configuration (`config.ini`)

KMF supports both **interactive mode** and **config-based execution**.

A sample `config.ini`:

```ini
[COMMON]
HELM_CHARTS_PATH=/Users/username/kubernetes-pocs/helm
RESOURCES=all
ACTION=Deploy
NAMESPACES=all

[SOURCE]
CLOUD=GKE
KUBE_CONFIG=/Users/username/.kube/gcp.config
CONTEXT=<source-context>

[TARGET]
CLOUD=AWS
KUBE_CONFIG=/Users/username/.kube/aws.config
CONTEXT=<destination-context>

[MIGRATE_IMAGES]
USERCONSENT=Yes
REGISTRY=GCR
```

---

## ▶️ Running KMF

### Interactive Mode

```bash
./bin/kmf
```

The CLI will prompt for all required inputs.

---

### One-Line Execution Examples

#### Migrate all resources from all namespaces

```bash
./bin/kmf \
--source_kubeconfig ~/.kube/gcp.config \
--destination_kubeconfig ~/.kube/aws.config \
--namespaces all \
--resources all \
--migrate_images yes \
--reg_names gcr,dockerhub,gitlab,mcr \
--source_context <source-context> \
--destination_context <destination-context> \
--helm_path <local-path> \
--action Deploy
```

---

#### Migrate deployments and services from selected namespaces

```bash
./bin/kmf \
--source_kubeconfig ~/.kube/gcp.config \
--destination_kubeconfig ~/.kube/aws.config \
--namespaces dev,default \
--resources deployment,service \
--migrate_images yes \
--reg_names gcr,dockerhub \
--source_context <source-context> \
--destination_context <destination-context> \
--helm_path <local-path> \
--action Deploy
```

---

## 📋 Supported Kubernetes Resources

KMF currently supports migration of:

1. Deployments
2. Services
3. ServiceAccounts
4. Roles & RoleBindings
5. ClusterRoles & ClusterRoleBindings
6. Namespaces
7. DaemonSets
8. Secrets
9. StorageClasses
10. HPAs
11. Jobs & CronJobs
12. ConfigMaps
13. PVCs
14. Ingresses
15. Webhooks
16. PodSecurityPolicies

---

## 🔌 Cluster Integration

KMF connects to Kubernetes clusters using standard **kubeconfig authentication** via the Kubernetes Go client (`client-go`).
Merged kubeconfig files containing both source and destination clusters are fully supported.

---

## ⚠️ Limitations

* Currently validated for **GKE → Amazon EKS** migrations
* Migrates **Kubernetes resources only** (no persistent data migration)

---

## 📦 Third-Party Dependencies

All third-party packages are managed via `go.mod`.
Users should monitor dependency updates and recompile binaries as needed.

Key dependencies include:

* Kubernetes client-go
* AWS SDK for Go v2
* Helm v3
* Docker client libraries

---

## 🗺 Roadmap

* Support for **Custom Resource Definitions (CRDs)**
* Support for additional cloud providers
* On-prem Kubernetes migrations
* Persistent data migration support