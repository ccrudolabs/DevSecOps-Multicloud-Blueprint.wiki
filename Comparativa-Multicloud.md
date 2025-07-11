# Comparativa Multicloud – DevSecOps (AWS vs Azure vs GCP)

Este documento resume las diferencias y similitudes entre los principales proveedores cloud (AWS, Azure y GCP) desde el punto de vista DevSecOps, FinOps, infraestructura como código y gobierno.

---

## 📦 Infraestructura (Terraform)

| Recurso común      | AWS                     | Azure                    | GCP                        |
|--------------------|-------------------------|--------------------------|-----------------------------|
| Red Virtual        | `aws_vpc`               | `azurerm_virtual_network`| `google_compute_network`   |
| Subred             | `aws_subnet`            | `azurerm_subnet`         | `google_compute_subnetwork`|
| Máquina virtual    | `aws_instance`          | `azurerm_linux_virtual_machine` | `google_compute_instance` |
| Almacenamiento     | `aws_s3_bucket`         | `azurerm_storage_account`| `google_storage_bucket`    |

---

## 🔐 IAM & Control de Acceso

| Característica     | AWS                         | Azure                    | GCP                           |
|--------------------|-----------------------------|--------------------------|--------------------------------|
| Servicio IAM       | IAM                         | Azure RBAC + AD          | Cloud IAM                     |
| Política personalizada | IAM Policy JSON         | `azurerm_role_definition`| `google_project_iam_custom_role` |
| Asignación de rol  | `aws_iam_role`              | `azurerm_role_assignment`| `google_project_iam_binding`  |
| Principales integrados | `Service`, `User`, `Role`| `PrincipalId`            | `user:`, `serviceAccount:`    |

---

## 🔁 CI/CD Integración

| Elemento CI/CD     | AWS                       | Azure                      | GCP                          |
|--------------------|---------------------------|----------------------------|-------------------------------|
| Pipeline nativo    | CodePipeline, CodeBuild   | Azure Pipelines            | Cloud Build                  |
| Orquestador externo| GitHub Actions (soportado)| GitHub Actions (soportado) | GitHub Actions (soportado)  |
| Validación IaC     | `tflint`, `tfsec`, `Checkov` | Igual                     | Igual                        |

---

## 📊 FinOps y Cost Management

| Métrica/Tool       | AWS                        | Azure                      | GCP                          |
|--------------------|----------------------------|----------------------------|------------------------------|
| Reporte de uso     | AWS Cost Explorer          | Azure Cost Management      | Billing Export (BigQuery)    |
| API de costos      | `Get-CECostAndUsage`       | `Get-AzConsumptionUsageDetail` | BigQuery SQL              |
| Dashboard visual   | AWS Budgets + Grafana     | Azure Portal, Grafana      | Looker Studio (ex DataStudio)|

---

## 📋 Compliance y Gobernanza

| Control             | AWS                         | Azure                        | GCP                          |
|---------------------|-----------------------------|------------------------------|------------------------------|
| Políticas           | SCP, IAM, Config Rules      | Azure Policy, Blueprints     | Org Policies                 |
| Registros de auditoría | CloudTrail               | Azure Activity Logs          | Cloud Audit Logs             |
| Normas integradas   | PCI, ISO, FedRAMP           | PCI, ISO, SOC 2              | PCI, ISO, SOC 2              |

---

## 🛡️ DevSecOps (Code Scanning)

| Seguridad código    | AWS                           | Azure                        | GCP                          |
|---------------------|-------------------------------|------------------------------|------------------------------|
| Estático            | CodeQL, Semgrep               | Igual                        | Igual                        |
| Contenedor          | Trivy, Dockle, AWS ECR scan   | Trivy                        | Trivy + Artifact Registry    |
| Secrets & Keys      | Secrets Manager               | Key Vault                    | Secret Manager               |

---

**© Carlos Crudo 2025 – Cloud Solutions IoT®**
