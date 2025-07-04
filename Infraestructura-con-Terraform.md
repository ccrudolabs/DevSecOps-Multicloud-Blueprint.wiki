# Infraestructura como Código (IaC) con Terraform

## Estructura

```
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars.example
```

## Ambientes
- Dev / QA / PRD con separación lógica o módulos reutilizables
- Remote backend en Azure Blob o AWS S3 con bloqueo
- Control de versiones por rama (`dev`, `release`, `main`)

## Buenas prácticas
- Validaciones antes de aplicar
- Uso de workspaces si aplica
- Automatización del plan con revisión manual