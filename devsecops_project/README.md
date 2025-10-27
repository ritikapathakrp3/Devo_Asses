    # DevSecOps Candidate Project - Sample Submission

    ## Overview
    This repository contains a sample solution for the DevSecOps Candidate Evaluation Task.

    It includes:
    - Dockerfile for a Node.js app (multi-stage, non-root, distroless runtime)
    - GitHub Actions workflow with Semgrep and Trivy scans
    - Terraform code simulating EKS infrastructure (no AWS account required for validation)
    - Kubernetes manifests with security hardening (PodSecurityContext, resources, NetworkPolicy)
    - Sample scan reports and a security report

    ## Folder structure
    {
  "app": [],
  ".github/workflows": [],
  "terraform": [],
  "k8s": [],
  "scan-reports": []
}

    ## Tools used
    - Docker
    - Trivy (container scanning)
    - Semgrep (static code analysis)
    - GitHub Actions (CI/CD)
    - Terraform (IaC)
    - Checkov / tfsec (IaC scanning)
    - Minikube / kind (local Kubernetes)

    ## Setup steps (local)
    1. Clone the repo
    2. Build the Docker image:
       ```bash
       docker build -t myapp:latest ./app
       ```
    3. Scan the image with Trivy:
       ```bash
       trivy image myapp:latest > scan-reports/trivy.txt
       ```
    4. Validate Terraform:
       ```bash
       cd terraform
       terraform init
       terraform validate > ../scan-reports/terraform-validate.txt
       checkov -d . --config-file checkov-config.yaml > ../scan-reports/checkov.txt
       tfsec . > ../scan-reports/tfsec.txt
       ```
    5. Start local Kubernetes and deploy:
       ```bash
       minikube start
       kubectl apply -f k8s/
       kubectl get pods -A
       ```

    ## Commands to run scans/tests
    - `trivy image myapp:latest`
    - `semgrep --config p/ci ./app`
    - `terraform validate`
    - `checkov -d .`
    - `tfsec .`
