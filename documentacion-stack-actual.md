# Documentación del Stack AWS actual

Este proyecto define y administra infraestructura de red existente en AWS mediante Terraform.  
Incluye la importación manual de recursos preexistentes para comenzar a gestionarlos como código.

---

## Contenido actual del stack

- VPC importada: `vpc-010018e05cb74e84f`
- Subnet pública importada: `subnet-05ce4c4adf09cc043`
- Organización modular de archivos (carpeta `vpc/`)
- Gestión con Terraform >= 1.6.6 y AWS provider >= 5.0
- Ignorados archivos de estado y binarios con `.gitignore`

---

## Repositorio

Repositorio público disponible en:  
👉 [https://github.com/hokuto06/aws-infra](https://github.com/hokuto06/aws-infra)

---

## Estructura del proyecto

```plaintext
infra/
├── main.tf              # módulo principal (referencia a ./vpc)
├── provider.tf          # configuración AWS
├── versions.tf          # versiones de Terraform y proveedores
├── vpc/
│   ├── vpc.tf           # recurso aws_vpc
│   └── subnet.tf        # recurso aws_subnet
├── .gitignore           # exclusiones de binarios y estado
```

---

## Estado actual

Los recursos fueron importados manualmente usando `terraform import` y luego alineados al código con `terraform show`.  
El estado fue movido correctamente al módulo `vpc/` usando:

```bash
terraform state mv aws_vpc.main module.vpc.aws_vpc.main
terraform state mv aws_subnet.public_a module.vpc.aws_subnet.public_a
```

---

## Próximos pasos

- Importar y modularizar las tablas de rutas (`aws_route_table`)
- Asociar subnets a route tables
- Definir salidas (`outputs.tf`)
- Añadir soporte a entornos dev/staging/prod mediante workspaces o backends S3
