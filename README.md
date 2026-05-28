# Módulo de Redes AWS - VPC

## Objetivos del repositorio
Aislar y gestionar de manera completamente desacoplada toda la infraestructura de red requerida para el entorno de la evaluación, permitiendo un despliegue modular y limpio.

## Propósito general del código Terraform
Automatizar la creación de una Virtual Private Cloud (VPC) en Amazon Web Services (AWS) que incluya una Subnet pública con asignación dinámica de IPs y un Grupo de Seguridad (Security Group) perimetral que permita conexiones remotas seguras a través del protocolo SSH.

## Instrucciones básicas de uso
Para consumir este módulo desde el entorno principal (Main), añade el siguiente bloque de configuración en tu archivo principal llamando a la versión correspondiente:

```hcl
module "redes" {
  source      = "git::[https://github.com/aransalazar-code/terraform-aws-vpc-Auy1105-001D-as.git?ref=v0.1.0](https://github.com/aransalazar-code/terraform-aws-vpc-Auy1105-001D-as.git?ref=v0.1.0)"
  cidr_vpc    = "10.0.0.0/16"
  cidr_subnet = "10.0.1.0/24"
  environment = "dev"
}