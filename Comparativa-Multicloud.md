# 🌐 Comparativa Multicloud – DevSecOps en Azure, AWS y GCP

Esta página ofrece una comparación técnica de los servicios y prácticas DevSecOps más relevantes en las tres principales plataformas de nube: Microsoft Azure, Amazon Web Services (AWS) y Google Cloud Platform (GCP).

| Componente                  | Azure                                 | AWS                                 | GCP                                 |
|----------------------------|----------------------------------------|--------------------------------------|--------------------------------------|
| **CI/CD**                  | GitHub Actions / Azure DevOps         | CodePipeline + CodeBuild            | Cloud Build                          |
| **IaC**                    | Terraform / Bicep                     | Terraform / CloudFormation          | Terraform / Deployment Manager       |
| **Almacenamiento tfstate** | Azure Blob Storage (con bloqueo)      | S3 + DynamoDB                       | Google Cloud Storage (GCS)           |
| **Control de acceso**      | Entra ID, RBAC, PIM                   | IAM + SCP                           | IAM + Políticas de Organización      |
| **Gestión de secretos**    | Azure Key Vault                       | Secrets Manager                     | Secret Manager                       |
| **Monitoreo / Logs**       | Monitor + Log Analytics               | CloudWatch + CloudTrail             | Cloud Monitoring + Logging           |
| **SIEM / SOC**             | Microsoft Sentinel                    | GuardDuty + Security Hub            | Security Command Center              |
| **Validaciones de IaC**    | tfsec, tflint, Defender for DevOps    | tfsec, tflint, Inspector, CodeGuru  | tfsec, tflint, Security Scanner      |
| **Auditoría**              | Azure Activity Logs, Sentinel         | CloudTrail                          | Cloud Audit Logs                     |
| **Costeo / FinOps**        | Azure Cost Management + Advisor       | Cost Explorer + Budgets             | Cloud Billing Reports + Budgets      |
| **Gateway de API**         | Azure API Management (APIM)           | Amazon API Gateway                  | Apigee / API Gateway                  |

## ✅ Buenas prácticas comunes

- Separar ambientes Dev, QA, PRD con tagging y control de costos
- Aplicar políticas desde la raíz (Azure Policy, SCP, Org Policies)
- Usar validaciones automáticas en CI antes de aplicar Terraform
- Bloquear el archivo `tfstate` para evitar conflictos
- Activar auditoría, escaneo de secretos y revisión de PR obligatoria

---

© Carlos Crudo – DevSecOps Multicloud 2025