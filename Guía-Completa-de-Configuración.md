# Guía Completa de Configuración - Desde Cero

Esta guía te llevará desde no saber nada hasta tener el sistema funcionando completamente.

## Parte 1: Preparación del Entorno

### Paso 1.1: Crear Cuenta de AWS

1. Ve a https://aws.amazon.com
2. Clic en "Create an AWS Account"
3. Completa el formulario con:
   - Email
   - Contraseña
   - Nombre de cuenta AWS
4. Ingresa información de pago (tarjeta de crédito)
   - No te cobrarán si usas free tier
5. Verifica tu identidad por teléfono
6. Selecciona plan: **Basic Support - Free**
7. Espera 5-10 minutos hasta que la cuenta esté activa

### Paso 1.2: Instalar AWS CLI

**En Windows:**
1. Descarga: https://awscli.amazonaws.com/AWSCLIV2.msi
2. Doble clic y sigue el instalador
3. Abre PowerShell o CMD
4. Verifica: `aws --version`

**En Linux/WSL/Mac:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

### Paso 1.3: Instalar Terraform

**En Windows:**
1. Ve a: https://www.terraform.io/downloads
2. Descarga el ZIP para Windows
3. Extrae el archivo `terraform.exe`
4. Muévelo a `C:\Windows\System32\`
5. Abre CMD: `terraform --version`

**En Linux/WSL:**
```bash
wget https://releases.hashicorp.com/terraform/1.6.6/terraform_1.6.6_linux_amd64.zip
unzip terraform_1.6.6_linux_amd64.zip
sudo mv terraform /usr/local/bin/
terraform --version
```

### Paso 1.4: Instalar Node.js

1. Ve a: https://nodejs.org
2. Descarga la versión **LTS** (18.x o superior)
3. Instala con todas las opciones por defecto
4. Abre terminal: 
   ```bash
   node --version
   npm --version
   ```

### Paso 1.5: Instalar Git

**Windows:**
1. Descarga: https://git-scm.com/download/win
2. Instala con opciones por defecto
3. Verifica: `git --version`

**Linux:**
```bash
sudo apt update
sudo apt install git
git --version
```

## Parte 2: Configuración de AWS

### Paso 2.1: Crear Usuario IAM con Permisos

1. Inicia sesión en AWS Console: https://console.aws.amazon.com
2. En el buscador superior, escribe: **IAM**
3. Clic en **IAM** (Identity and Access Management)
4. En el menú izquierdo: **Users**
5. Clic en **Create user**
6. Configuración:
   - User name: `terraform-deployment`
   - Marca: **Provide user access to the AWS Management Console**
   - Console password: **Custom password** (crea una contraseña)
   - Desmarca: "User must create new password..."
7. Clic en **Next**
8. Selecciona: **Attach policies directly**
9. Busca y marca TODAS estas políticas:
   - `AdministratorAccess` (para desarrollo)
   - O si prefieres más seguridad, marca solo:
     - `AmazonSESFullAccess`
     - `AmazonDynamoDBFullAccess`
     - `AWSLambda_FullAccess`
     - `AmazonAPIGatewayAdministrator`
     - `CloudWatchFullAccess`
     - `IAMFullAccess`
10. Clic en **Next** → **Create user**
11. **IMPORTANTE**: Descarga el archivo CSV con las credenciales
12. Guárdalo en lugar seguro

### Paso 2.2: Crear Access Keys

1. En la lista de usuarios, clic en `terraform-deployment`
2. Pestaña **Security credentials**
3. Scroll down hasta **Access keys**
4. Clic en **Create access key**
5. Selecciona: **Command Line Interface (CLI)**
6. Marca el checkbox de confirmación
7. Clic en **Next** → **Create access key**
8. **COPIA** el Access Key ID y Secret Access Key
9. O descarga el archivo CSV

### Paso 2.3: Configurar AWS CLI

Abre tu terminal y ejecuta:

```bash
aws configure
```

Te pedirá 4 valores:

```
AWS Access Key ID [None]: AKIAXXXXXXXXXXXXXXXX
AWS Secret Access Key [None]: wJalrXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
Default region name [None]: us-east-1
Default output format [None]: json
```

Pega los valores del paso anterior.

Verificar que funcionó:

```bash
aws sts get-caller-identity
```

Deberías ver tu Account ID y User ARN.

### Paso 2.4: Verificar Email en Amazon SES

Amazon SES requiere que verifiques tu email antes de enviar correos.

```bash
aws ses verify-email-identity --email-address tu-email@gmail.com --region us-east-1
```

Pasos:
1. Ejecuta el comando con TU email real
2. Revisa tu bandeja de entrada (y carpeta de spam)
3. Busca email de: `no-reply-aws@amazon.com`
4. Asunto: "Amazon SES Email Address Verification Request"
5. Haz clic en el link de verificación
6. Espera 1-2 minutos

Verificar el estado:

```bash
aws ses get-identity-verification-attributes \
  --identities tu-email@gmail.com \
  --region us-east-1
```

Debe mostrar:
```json
{
    "VerificationAttributes": {
        "tu-email@gmail.com": {
            "VerificationStatus": "Success"
        }
    }
}
```

Si dice "Pending", espera un poco más y vuelve a verificar.

## Parte 3: Descargar y Configurar el Proyecto

### Paso 3.1: Clonar el Repositorio

```bash
# Navega a donde quieras guardar el proyecto
cd ~/Documents  # o C:\Users\TuUsuario\Documents en Windows

# Clona el repositorio
git clone https://github.com/camram06/fleet-alert-serverless.git

# Entra al directorio
cd fleet-alert-serverless
```

### Paso 3.2: Ver la Estructura

```bash
ls -la  # Linux/Mac
dir     # Windows

# Deberías ver:
# lambda/
# terraform/
# test-events.js
# README.md
# etc.
```

### Paso 3.3: Instalar Dependencias de Lambda

```bash
cd lambda
npm install
```

Esto descargará los paquetes de AWS SDK. Tardará 1-2 minutos.

Verificar:
```bash
ls node_modules  # Deberías ver carpetas como @aws-sdk
cd ..
```

## Parte 4: Despliegue del Sistema

### Método A: Script Automatizado (Más Fácil)

```bash
# Dar permisos de ejecución
chmod +x deploy.sh

# Ejecutar (reemplaza con tu email)
./deploy.sh tu-email@gmail.com
```

El script hará todo automáticamente. Sigue las instrucciones en pantalla.

### Método B: Manual (Paso a Paso)

#### 4.1: Configurar Variables

```bash
cd terraform

# Copiar archivo de ejemplo
cp terraform.tfvars.example terraform.tfvars

# Editar el archivo
nano terraform.tfvars  # o usa notepad en Windows
```

Cambia esta línea:
```hcl
alert_email  = "TU-EMAIL-REAL@gmail.com"
```

Guarda y cierra (Ctrl+O, Enter, Ctrl+X en nano).

#### 4.2: Inicializar Terraform

```bash
terraform init
```

Verás:
```
Initializing the backend...
Initializing provider plugins...
- Installing hashicorp/aws...
Terraform has been successfully initialized!
```

#### 4.3: Ver el Plan

```bash
terraform plan
```

Terraform te mostrará todo lo que va a crear:
- 1 Lambda function
- 1 API Gateway
- 1 DynamoDB table
- Varios IAM roles
- CloudWatch logs
- Alarmas

Revisa que todo se vea bien.

#### 4.4: Aplicar los Cambios

```bash
terraform apply
```

Te preguntará:
```
Do you want to perform these actions?
  Enter a value:
```

Escribe: **yes** y presiona Enter

Esto tardará 2-5 minutos. Verás mensajes como:
```
aws_dynamodb_table.events: Creating...
aws_lambda_function.event_processor: Creating...
...
Apply complete! Resources: 15 added, 0 changed, 0 destroyed.
```

#### 4.5: Guardar el Endpoint

Al final, Terraform mostrará outputs:

```
Outputs:

api_endpoint = "https://abc123xyz.execute-api.us-east-1.amazonaws.com/prod/events"
lambda_function_name = "fleet-alert-serverless-processor"
...
```

**COPIA** el `api_endpoint` completo.

## Parte 5: Configurar y Probar

### Paso 5.1: Configurar Script de Prueba

```bash
cd ..  # Volver al directorio raíz
nano test-events.js  # o abre con tu editor favorito
```

Busca la línea (cerca de la línea 5):
```javascript
API_ENDPOINT: 'REEMPLAZAR-CON-TU-ENDPOINT',
```

Cámbiala por tu endpoint real:
```javascript
API_ENDPOINT: 'https://abc123xyz.execute-api.us-east-1.amazonaws.com/prod/events',
```

Guarda el archivo.

### Paso 5.2: Prueba Individual

```bash
node test-events.js single
```

Deberías ver:
```
PRUEBA DE EVENTO INDIVIDUAL

Enviando emergencia: {
  "vehicleId": "VEH-00001",
  ...
}

✓ Evento enviado exitosamente
  Status: 202

Verifica tu email en 30 segundos
```

Revisa tu email (y spam). Deberías recibir un email con:
- Asunto: "ALERTA DE EMERGENCIA - Vehiculo VEH-XXXXX"
- Información del vehículo
- Ubicación con link a Google Maps
- Estado del vehículo

### Paso 5.3: Prueba de Carga (1000 eventos)

```bash
node test-events.js load
```

Verás una barra de progreso:
```
[████████████████████████████████████░] 95.0% (950/1000)
EMERGENCIA: VEH-00027
...
```

Tardará ~35 segundos. Al final mostrará:
```
REPORTE DE PRUEBA
============================================================
Total eventos:           1000
Exitosos:                982
Fallidos:                18
Emergencias:             41
Tasa de exito:           98.20%
...
```

Deberías recibir aproximadamente 50 emails de emergencia.

## Parte 6: Monitoreo y Verificación

### Ver Logs en Tiempo Real

```bash
aws logs tail /aws/lambda/fleet-alert-serverless-processor --follow --region us-east-1
```

Verás logs como:
```
{"level":"INFO","message":"Event processed successfully",...}
{"level":"ALERT","message":"EMERGENCY DETECTED",...}
```

Presiona Ctrl+C para salir.

### Verificar DynamoDB

Contar eventos totales:
```bash
aws dynamodb scan \
  --table-name fleet-alert-serverless-events \
  --select "COUNT" \
  --region us-east-1 \
  --query 'Count'
```

Contar emergencias:
```bash
aws dynamodb query \
  --table-name fleet-alert-serverless-events \
  --index-name eventType-timestamp-index \
  --key-condition-expression "eventType = :et" \
  --expression-attribute-values '{":et":{"S":"Emergency"}}' \
  --select "COUNT" \
  --region us-east-1 \
  --query 'Count'
```

### Ver en la Consola Web

Abre tu navegador:

- **Lambda**: https://console.aws.amazon.com/lambda/home?region=us-east-1
- **DynamoDB**: https://console.aws.amazon.com/dynamodb/home?region=us-east-1
- **CloudWatch Logs**: https://console.aws.amazon.com/cloudwatch/home?region=us-east-1
- **API Gateway**: https://console.aws.amazon.com/apigateway/home?region=us-east-1

## Parte 7: Solución de Problemas Comunes

### Problema 1: Email no llega

**Verificar email:**
```bash
aws ses get-identity-verification-attributes \
  --identities tu-email@gmail.com \
  --region us-east-1
```

Si no dice "Success", repite el paso 2.4.

**Revisar logs:**
```bash
aws logs tail /aws/lambda/fleet-alert-serverless-processor --since 5m
```

Busca líneas con "Emergency email sent".

### Problema 2: API retorna "Internal server error"

**Ver logs de errores:**
```bash
aws logs filter-log-events \
  --log-group-name /aws/lambda/fleet-alert-serverless-processor \
  --filter-pattern "ERROR" \
  --region us-east-1
```

**Ver variables de entorno:**
```bash
aws lambda get-function-configuration \
  --function-name fleet-alert-serverless-processor \
  --region us-east-1 \
  --query 'Environment.Variables'
```

Deben estar: `DYNAMODB_TABLE`, `ALERT_EMAIL`, `REGION`

### Problema 3: Terraform falla

**Opción 1: Destruir y recrear**
```bash
cd terraform
terraform destroy -auto-approve
terraform apply
```

**Opción 2: Limpiar estado**
```bash
rm -rf .terraform terraform.tfstate*
terraform init
terraform apply
```

### Problema 4: Lambda existe pero no funciona

**Actualizar código manualmente:**
```bash
cd lambda
zip -r lambda-update.zip .
aws lambda update-function-code \
  --function-name fleet-alert-serverless-processor \
  --zip-file fileb://lambda-update.zip \
  --region us-east-1
```

## Parte 8: Limpieza y Eliminación

Cuando termines de probar y quieras eliminar todo:

```bash
cd terraform
terraform destroy
```

Te preguntará:
```
Do you really want to destroy all resources?
  Enter a value:
```

Escribe: **yes**

Esto eliminará:
- Lambda function
- API Gateway
- DynamoDB table
- IAM roles
- CloudWatch logs
- Todas las alarmas

**No te cobrarán** después de eliminar los recursos.

## Costos Estimados

Con el **AWS Free Tier** (primeros 12 meses):
- Lambda: 1M invocaciones gratis/mes → $0
- API Gateway: 1M requests gratis/mes → $0
- DynamoDB: 25GB gratis → $0
- SES: 62,000 emails gratis/mes → $0
- **Total: $0**

Después del Free Tier (1M eventos/mes):
- API Gateway: ~$3.50
- Lambda: ~$0.20
- DynamoDB: ~$1.25
- SES: ~$5.00
- **Total: ~$10/mes**

## Validación Final

Tu sistema está correctamente configurado si:

- [ ] AWS CLI funciona (`aws sts get-caller-identity`)
- [ ] Email verificado en SES (status "Success")
- [ ] Terraform apply completado sin errores
- [ ] API endpoint funcional (curl retorna 202)
- [ ] Recibes emails de emergencia
- [ ] Logs visibles en CloudWatch
- [ ] Datos guardados en DynamoDB
- [ ] Prueba de 1000 eventos >95% éxito

## Siguientes Pasos

Una vez que todo funciona:

1. Personaliza el contenido del email en `lambda/index.js`
2. Ajusta los umbrales de las alarmas en `terraform/main.tf`
3. Agrega autenticación al API Gateway
4. Implementa un dashboard web
5. Configura notificaciones SMS con SNS
6. Agrega más tipos de eventos

## Recursos de Ayuda

- Documentación AWS Lambda: https://docs.aws.amazon.com/lambda/
- Terraform AWS Provider: https://registry.terraform.io/providers/hashicorp/aws/
- AWS SES: https://docs.aws.amazon.com/ses/
- Abrir issue en GitHub: https://github.com/camram06/fleet-alert-serverless/issues