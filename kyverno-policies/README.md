# Kyverno Policies for GCP

This directory contains Kyverno validating policies designed to enforce security best practices and compliance standards for Google Cloud Platform (GCP) resources in the Terraform Example Foundation.

## Overview

These policies are written as Kyverno `ValidatingPolicy` resources that use CEL (Common Expression Language) expressions to validate GCP resources before they are created or modified. They help prevent misconfigurations and ensure compliance with security standards such as CIS Benchmarks and GKE hardening guidelines.

## Policy Categories

### 🛡️ GKE Security (13 policies)

Policies for securing Google Kubernetes Engine clusters:

| Policy | Severity | Description |
|--------|----------|-------------|
| `gke-private-cluster.yaml` | High | Ensures GKE clusters are configured as private clusters |
| `gke-disable-legacy-abac.yaml` | High | Disables legacy Attribute-Based Access Control |
| `gke-disable-legacy-endpoints.yaml` | High | Disables legacy GKE metadata endpoints |
| `gke-disable-default-service-account.yaml` | High | Prevents use of default service account |
| `gke-dashboard-disable.yaml` | Medium | Disables the Kubernetes dashboard |
| `gke-enable-alias-ip-ranges.yaml` | High | Ensures IP aliasing is enabled |
| `gke-master-authorized-networks.yaml` | High | Requires authorized networks for master access |
| `gke-node-auto-repair.yaml` | Medium | Enforces automatic node repair |
| `gke-node-auto-upgrade.yaml` | Medium | Enforces automatic node upgrades |
| `gke-node-service-account-scopes.yaml` | High | Validates service account scopes on nodes |
| `gke-container-optimized-os.yaml` | Medium | Enforces use of Container-Optimized OS |
| `gke-restrict-client-auth-methods.yaml` | High | Restricts client authentication methods |
| `gke-restrict-pod-traffic.yaml` | Medium | Ensures network policies restrict pod traffic |

### 🔐 IAM Security (1 policy)

Policies for Identity and Access Management:

| Policy | Severity | Description |
|--------|----------|-------------|
| `iam-deny-public.yaml` | High | Prevents public access via IAM bindings (allUsers, allAuthenticatedUsers) |

### 🌐 Network Security (5 policies)

Policies for VPC networks and firewall rules:

| Policy | Severity | Description |
|--------|----------|-------------|
| `firewall-restrict-ssh-world-open.yaml` | High | Prevents SSH (port 22) access from the internet |
| `firewall-restrict-rdp-world-open.yaml` | High | Prevents RDP (port 3389) access from the internet |
| `firewall-restrict-world-open.yaml` | High | Prevents firewall rules open to the internet |
| `network-enable-flow-logs.yaml` | Medium | Ensures VPC Flow Logs are enabled |
| `network-enable-private-google-access.yaml` | Medium | Ensures Private Google Access is enabled |

### 🗄️ SQL Security (2 policies)

Policies for Cloud SQL instances:

| Policy | Severity | Description |
|--------|----------|-------------|
| `sql-prevent-public-ip.yaml` | High | Prevents public IP assignment to Cloud SQL instances |
| `sql-require-ssl.yaml` | High | Requires SSL/TLS connections to Cloud SQL |

### 📦 Storage Security (2 policies)

Policies for Cloud Storage buckets:

| Policy | Severity | Description |
|--------|----------|-------------|
| `storage-deny-public-access.yaml` | High | Prevents public access to Cloud Storage buckets |
| `storage-bucket-policy-only.yaml` | Medium | Enforces uniform bucket-level access |

## Usage

### Prerequisites

- Kyverno installed and configured in your environment
- Kyverno CLI for testing (optional but recommended)

### Applying Policies

To apply all policies:

```bash
kubectl apply -f kyverno-policies/
```

To apply policies for a specific category:

```bash
kubectl apply -f kyverno-policies/gke/
kubectl apply -f kyverno-policies/network/
kubectl apply -f kyverno-policies/sql/
kubectl apply -f kyverno-policies/storage/
kubectl apply -f kyverno-policies/iam/
```

### Testing Policies

Use the Kyverno CLI to test policies against resources:

```bash
kyverno apply kyverno-policies/gke/gke-private-cluster.yaml \
  --resource <your-gke-resource.yaml>
```

## Policy Structure

Each policy follows this structure:

- **apiVersion**: `kyverno.io/v1`
- **kind**: `ValidatingPolicy`
- **metadata**: Contains policy name and annotations
  - `policies.kyverno.io/title`: Human-readable title
  - `policies.kyverno.io/category`: Category (e.g., GKE Security, Network Security)
  - `policies.kyverno.io/severity`: Severity level (high, medium, low)
  - `policies.kyverno.io/description`: Detailed description and rationale
- **spec**: Contains validation rules using CEL expressions

## Compliance Standards

These policies help enforce compliance with:

- **CIS Google Cloud Platform Foundation Benchmark**
- **GKE Hardening Guidelines**
- **Google Cloud Security Best Practices**
- **Principle of Least Privilege**
- **Defense in Depth**

## Customization

To customize policies for your organization:

1. Clone the policy file
2. Modify the CEL expression in the `validate.cel.expressions` section
3. Update the policy name and description
4. Test thoroughly before applying in production

## Integration with Terraform Example Foundation

These policies are designed to work alongside the Terraform Example Foundation infrastructure-as-code patterns. They provide an additional layer of validation to:

- Prevent security misconfigurations
- Enforce organizational standards
- Catch issues before resources are deployed
- Provide clear error messages for remediation

## Severity Levels

- **High**: Critical security controls that should always be enforced
- **Medium**: Important security practices with some flexibility
- **Low**: Recommended practices with minimal security impact

## Contributing

When adding new policies:

1. Place them in the appropriate category directory
2. Follow the naming convention: `<category>-<description>.yaml`
3. Include comprehensive metadata annotations
4. Write clear, actionable error messages
5. Test against valid and invalid resources

## Resources

- [Kyverno Documentation](https://kyverno.io/docs/)
- [CEL Language Specification](https://github.com/google/cel-spec)
- [CIS Google Cloud Platform Benchmarks](https://www.cisecurity.org/benchmark/google_cloud_computing_platform)
- [GKE Security Hardening](https://cloud.google.com/kubernetes-engine/docs/how-to/hardening-your-cluster)
- [Google Cloud Security Best Practices](https://cloud.google.com/security/best-practices)

## License

These policies are provided as-is under the same license as the Terraform Example Foundation project.

