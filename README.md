## Requisitos Previos

### AWS Academy Learner Lab

1. **Iniciar el Lab** y obtener credenciales temporales:
   - AWS Access Key ID
   - AWS Secret Access Key
   - AWS Session Token

2. **Crear Bucket S3 para el estado de Terraform**:
   ```bash
   aws s3 mb s3://chacon-terraform-state --region us-east-1
   ```

3. **Crear tabla DynamoDB para locking**:
   ```bash
   aws dynamodb create-table \
     --table-name chacon-terraform-locks \
     --attribute-definitions AttributeName=LockID,AttributeType=S \
     --key-schema AttributeName=LockID,KeyType=HASH \
     --billing-mode PAY_PER_REQUEST \
     --region us-east-1
   ```

## Configuración Paso a Paso

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/chacon-PruebaCloud.git
cd chacon-PruebaCloud
```

### 2. Actualizar backend.tf con tu bucket

Editar `environments/dev/backend.tf`:
```hcl
bucket         = "chacon-terraform-state"
dynamodb_table = "chacon-terraform-locks"
```

### 3. Configurar variables

Editar `environments/dev/terraform.tfvars`:
```hcl
aws_region   = "us-east-1"
project_name = "technova"
vpc_cidr     = "10.0.0.0/16"
ami_id       = ""          # Dejar vacío en primer deploy
db_password  = "Chacon2025!Secure"
email_sns    = "gab.chacon@duocuc.cl"
app_version  = "v1.0.0"
```

### 4. Configurar Secrets en GitHub

En **Settings > Secrets and variables > Actions**:

| Secret | Valor |
|--------|-------|
| `AWS_ACCESS_KEY_ID` | De AWS Academy |
| `AWS_SECRET_ACCESS_KEY` | De AWS Academy |
| `AWS_SESSION_TOKEN` | De AWS Academy |
| `EMAIL_SNS` | `tu@email.com` |

### 5. Desplegar

```bash
cd environments/dev
terraform init
terraform plan
terraform apply
```

O hacer push a `main` para que GitHub Actions lo despliegue automáticamente.

## Componentes Creados

### Networking
- VPC CIDR 10.0.0.0/16
- 2 subredes públicas (us-east-1a, us-east-1b)
- 2 subredes privadas App (us-east-1a, us-east-1b)
- 2 subredes privadas Data (us-east-1a, us-east-1b)
- Internet Gateway + 2 NAT Gateways

### Compute
- Launch Template con AMI personalizada (t3.small, 50GB gp3 cifrado)
- Auto Scaling Group: mín 2, deseado 2, máx 3
- Docker + Docker Compose instalado vía user-data
- CloudWatch Agent habilitado

### Load Balancer
- Application Load Balancer (ALB) público
- Target Group puerto 80 (HTTP)
- Health checks configurados

### Database
- RDS MySQL 8.0, instancia db.t4g.small
- Multi-AZ habilitado (standby en 1b)
- Storage: 50GB gp3 cifrado
- Retención de backups: 7 días

### Monitoreo
- SNS Topic → notificaciones a gab.chacon@duocuc.cl
- Alarmas CloudWatch:
  - CPU ASG > 75% → alerta
  - CPU RDS > 75% → alerta
  - ALB errores 5XX → alerta
  - Instancias ASG < 2 → alerta crítica
- Dashboard con métricas de CPU, red y RDS

### Backup
- AWS Backup Plan diario
- Retención 7 días
- Cubre EC2 y RDS

## Pruebas de Alta Disponibilidad

### Prueba de failover EC2
```bash
# Terminar una instancia desde la consola AWS
# El ASG automáticamente lanza una nueva instancia
# El ALB redirige tráfico a la instancia saludable
```

### Prueba de failover RDS
```bash
# Desde la consola: RDS > Instancia > Acciones > Reiniciar con failover
# La instancia standby pasa a ser primaria
```

![Imagen](685210205681ae1390baac25521b9184.jpg)


