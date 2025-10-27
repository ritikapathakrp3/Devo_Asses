# Security & Compliance Summary

## Risks Identified
- Base images can contain vulnerabilities; a distroless runtime reduces attack surface.
- Secrets management is not implemented in this demo (use Kubernetes Secrets or cloud secrets manager in prod).
- Terraform modules may require tighter IAM policies when deployed to real AWS.

## Hardening Implemented
- Multi-stage Docker build to exclude build-time files from runtime image.
- Distroless runtime image and non-root user enforced in container.
- CI/CD pipeline includes Semgrep (SAST) and Trivy (container scanning) and will fail on critical/high findings.
- Kubernetes manifests include PodSecurityContext, non-root enforcement, resource requests/limits, and NetworkPolicy for default deny.
- Terraform code includes Checkov configuration to scan IaC.

## Remaining Gaps / Recommendations
- Integrate a secrets management solution (Vault / AWS Secrets Manager / Kubernetes Secrets with encryption).
- Add image signing (cosign) and attestation for supply chain security.
- Implement RBAC and least-privilege IAM roles for EKS and node groups.
- Run CIS Benchmarks and kube-bench for cluster hardening.

## Conclusion
This demo project provides a strong baseline for secure containerized deployments. Before production, the above recommendations should be implemented and validated through additional security scans and penetration testing.
