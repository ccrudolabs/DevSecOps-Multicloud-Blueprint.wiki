# 🧭 Frameworks y Buenas Prácticas Multicloud – DevSecOps

Esta página documenta las referencias arquitectónicas oficiales y prácticas recomendadas para implementar un enfoque DevSecOps robusto, basado en los marcos de arquitectura de Azure, AWS y GCP.

---

## 🔷 Azure – Cloud Adoption Framework (CAF)

📘 [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/browse/)

### Niveles principales:
- **Strategy & Plan**: metas de adopción, impacto empresarial
- **Ready**: creación de landing zones, redes, identidad
- **Govern**: políticas (Azure Policy), control de costos (Cost Mgmt)
- **Manage**: monitoreo, alertas, automatización
- **Adopt**: uso de IaC (Terraform/Bicep), modernización de apps
- **Secure**: Defender for Cloud, PIM, Sentinel, RBAC

🛠️ Buenas prácticas:
- Usar Azure Policy como auditor y aplicador
- Aplicar controles en la raíz del tenant (Management Group)
- Integrar GitHub Actions con tfsec + tflint

---

## 🟧 AWS – Well-Architected Framework (WAF)

📘 [AWS Architecture Center](https://aws.amazon.com/architecture/)
📘 [AWS WAF Whitepaper](https://docs.aws.amazon.com/wellarchitected/latest/framework/)

### Pilares fundamentales:
- **Security**: IAM, SCP, Secrets Manager, GuardDuty
- **Reliability**: múltiples zonas, recuperación
- **Performance Efficiency**: escalado automático, contenedores
- **Cost Optimization**: Budgets, Cost Explorer
- **Operational Excellence**: automatización, alertas

🛠️ Buenas prácticas:
- Aplicar políticas SCP para entornos Dev y QA
- Usar S3 con versionado y bloqueo para el `tfstate`
- Habilitar CloudTrail y AWS Config en toda la organización

---

## 🟨 GCP – Architecture Framework

📘 [GCP Architecture Framework](https://cloud.google.com/architecture/framework)

### Dimensiones clave:
- **Security**: Identity, encryption, secrets, firewalls
- **Resiliency**: diseño sin punto único de falla
- **Cost Optimization**: Budget, Labels, Reports
- **Operational Excellence**: observabilidad, monitorización
- **Performance Efficiency**: Cloud Run, autoscaling

🛠️ Buenas prácticas:
- Usar Google Cloud IAM con Policy Troubleshooter
- Activar Cloud Audit Logs y SCC
- Integrar Cloud Build con tfsec + lint + plan + apply

---

## ✨ Comparativa central disponible

📄 Ver tabla completa: [Comparativa Multicloud](https://github.com/ccrudolabs/DevSecOps-Multicloud-Blueprint/wiki/Comparativa-Multicloud)

---

© Carlos Crudo – DevSecOps Multicloud 2025