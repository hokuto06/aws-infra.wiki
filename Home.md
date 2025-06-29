# Documentación del proyecto AWS Infra

Este espacio reúne toda la documentación técnica relacionada al repositorio [`hokuto06/aws-infra`](https://github.com/hokuto06/aws-infra), que contiene la infraestructura base en AWS gestionada con Terraform.

---

## Secciones disponibles

- [Instalación de Terraform y AWS CLI](instalacion-terraform-y-aws-cli)
- [Documentación del stack actual](documentacion-stack-actual)

---

## Objetivo

Organizar y controlar como código la infraestructura de red existente en AWS, adoptando Terraform como herramienta principal.  
La gestión parte de una VPC y subnet ya creadas, que fueron importadas al estado local para ser versionadas y reproducidas.

---

## Estado actual

✅ VPC y subnet importadas  
✅ Código modular en carpeta `vpc/`  
✅ Proyecto publicado y sincronizado en GitHub  
✅ `.gitignore` aplicado para binarios y estado

---

## Próximos pasos

- Importar y modularizar tablas de rutas
- Asociar subnets a sus route tables
- Definir salidas (`outputs.tf`)
- Añadir otros entornos (dev/staging/prod)
