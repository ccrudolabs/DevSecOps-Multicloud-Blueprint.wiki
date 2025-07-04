# CI/CD Seguro con GitHub Actions

Este repositorio utiliza un pipeline GitHub Actions (`terraform.yml`) que realiza:

- `terraform fmt`: validación de formato
- `terraform validate`: sintaxis y lógica
- `tflint` (opcional): reglas avanzadas
- `tfsec` (opcional): escaneo de seguridad en código
- `plan`: genera archivo de despliegue con revisión previa

## Control de aprobadores

El archivo `.github/CODEOWNERS` define reviewers obligatorios por módulo.
La rama `main` está protegida por:
- Pull Request obligatorio
- Aprobaciones mínimas (2)
- Tests CI exitosos