# Arquitectura Técnica

## Diagrama de topología

El siguiente diagrama representa los ambientes Dev, QA y PRD, desplegados en Azure con control de red, CI/CD, seguridad y trazabilidad:

![Topología Azure DevSecOps](../DevSecOps-Multicloud-Blueprint/docs/Topologia_DevSecOps_Azure.png)

## Capas arquitectónicas

- Capa de red (VNet, NSG, Subnets)
- Capa de aplicación (AKS / App Service / contenedores)
- Capa de CI/CD (GitHub Actions + Workflows)
- Capa de seguridad (Defender, Sentinel, RBAC)
- Capa de API (APIM, tráfico externo controlado)
- Capa de monitoreo y FinOps (Application Insights / Cost Management)