# Instalación de Terraform y AWS CLI para gestionar infraestructura existente

Este procedimiento documenta la instalación funcional de Terraform y AWS CLI para administrar infraestructura existente en AWS.  
Luego de varios intentos fallidos con herramientas como Terraformer, se descartó su uso y se adoptó una estrategia estable basada exclusivamente en `terraform import` más bloques manuales.

---

## Instalación de Terraform

```bash
sudo rm -f /usr/local/bin/terraform
wget https://releases.hashicorp.com/terraform/1.6.6/terraform_1.6.6_linux_amd64.zip
unzip terraform_1.6.6_linux_amd64.zip
sudo mv terraform /usr/local/bin/
terraform -version
```

---

## Instalación de AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

---

## Configuración de credenciales

```bash
aws configure
```

---

## Importación de recursos existentes (método funcional)

1. Crear un bloque vacío en `.tf`:

```hcl
resource "aws_vpc" "main" {}
```

2. Importar el recurso existente:

```bash
terraform import aws_vpc.main vpc-xxxxxxxxxxxxxxxxx
```

3. Inspeccionar su estado:

```bash
terraform show -no-color > estado.txt
```

4. Completar a mano los atributos relevantes en los `.tf` (por ejemplo: `cidr_block`, `tags`, etc.)

Este método es el más predecible y estable para adoptar control sobre infraestructura existente en AWS, permitiendo mantener un stack limpio, mantenible y versionado.
