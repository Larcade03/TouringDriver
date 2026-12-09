# Plataforma Touring Driver — Sistema Web e Infraestructura como Código (IaC)

## Descripción General del Proyecto


Este sistema está diseñado para gestionar reservas de clases prácticas, horarios de instructores, disponibilidad de vehículos, expedientes médicos y simulacros de examen dentro de la Escuela de Conductores **Touring Driver**. Tiene como objetivo  digitalizar y ordenar el control académico y operativo, asegurando una alta disponibilidad, escalabilidad y seguridad.

Los actores principales son:

* **Alumnos (`Students`)** → se registran, consultan horarios disponibles, reservan turnos de práctica, revisan su progreso y rinden simulacros de examen.
* **Instructores (`Instructors`)** → gestionan su disponibilidad horaria y registran el avance práctico de los alumnos asignados.
* **Administradores (`Admins`)** → supervisan expedientes médicos, categorías de licencia (`A-I`, `A-IIa`, `A-IIb`, `A-IIIa`), flota vehicular, personal y métricas generales.

---

## Contexto y Problemática

La gestión tradicional utilizada actualmente en la Escuela de Conductores **Touring Driver** presentaba desafíos que limitaban el rendimiento y la confiabilidad del servicio:

* **Gestión manual y turnos cruzados:** Reservas coordinadas sin validar en tiempo real la disponibilidad simultánea de instructor y vehículo.
* **Falta de seguridad y control de acceso:** Ausencia de autenticación robusta por roles y riesgo sobre expedientes médicos y documentos de identidad.
* **Notificaciones poco confiables:** Demoras o fallos al enviar correos de confirmación que bloqueaban la experiencia del alumno.
* **Picos de concurrencia:** Degradación del servicio y saturación de conexiones en temporadas de alta demanda (100–150 usuarios habituales y picos de 200 concurrentes).

---

## Solución Propuesta: Arquitectura en AWS

Se implementó una arquitectura **serverless y modular** sobre AWS (región `us-east-2`) definida como código con **Terraform** y automatizada con **GitHub Actions**.

### Beneficios Clave

* **Escalabilidad:** Uso de **AWS Lambda + API Gateway HTTP API + RDS Proxy** para absorber picos de tráfico sin saturar la base de datos.
* **Seguridad:** Integración con **Amazon Cognito** (JWT y grupos RBAC), **AWS WAFv2**, subredes privadas e **IAM Roles** con principio de mínimo privilegio.
* **Disponibilidad:** **Amazon S3 + CloudFront (OAC)** para servir el frontend globalmente por HTTPS y **RDS Multi-AZ (Standby síncrona)** con failover automático menor a 10 minutos.
* **Observabilidad:** **Amazon CloudWatch** centralizando logs (30 días), VPC Flow Logs y alarmas conectadas a **Amazon SNS**.
* **Automatización y Desacoplamiento:** **Amazon SQS + DLQ** para procesar notificaciones asíncronas con **Amazon SES** sin bloquear las reservas.

---

## Atributos de Calidad Priorizados

El diseño arquitectónico ayuda a mitigar riesgos críticos en torno a **dos atributos de calidad principales**:

1. **Disponibilidad y Tolerancia a Fallos**
   - **Riesgo mitigado:** Caída del sistema en horas pico de reserva o pérdida de confirmaciones de matrícula por fallos en el proveedor de correo.
   - **Mecanismo en AWS:** Operación redundante en dos Zonas de Disponibilidad (`AZ-a` y `AZ-b`) con **RDS Multi-AZ Standby**, 6 funciones **Lambda** aisladas por dominio, **RDS Proxy** para evitar agotamiento de conexiones en PostgreSQL y **SQS + DLQ** con 3 reintentos automáticos.
2. **Seguridad y Confidencialidad**
   - **Riesgo mitigado:** Filtración de expedientes médicos, DNI o licencias, así como ataques web (inyección SQL, XSS, fuerza bruta).
   - **Mecanismo en AWS:** Defensa en profundidad mediante **AWS WAFv2** en el borde, **CloudFront** forzando HTTPS, buckets **S3** privados con **Origin Access Control (OAC)**, validación **JWT** por grupos RBAC en **Cognito/API Gateway**, base de datos en subredes privadas aisladas y cifrado en reposo en S3, RDS, SQS, SNS y Secrets Manager.

---

# Diagrama de Arquitectura y Justificación Multi-AZ

![Diagrama de Arquitectura AWS](DIAGRAMA.png)

---

## Estructura del Repositorio

```text
IAC/
├── .github/workflows/
│   ├── terraform-ci.yml          # Validación Terraform, análisis Checkov y costos Infracost (PRs)
│   ├── terraform-deploy.yml      # Despliegue automático en AWS vía OIDC (rama development)
│   └── terraform-destroy.yml     # Destrucción controlada con confirmación manual ("DESTROY")
├── infra/                        # Infraestructura como Código en Terraform
│   ├── provider.tf               # Proveedor AWS (~> 5.40, us-east-2 + alias us-east-1 para WAF)
│   ├── backend.tf                # Backend remoto S3 (lab09/dev/terraform.tfstate)
│   ├── variables.tf              # Variables parametrizables (región, CIDR, ambiente, correo)
│   ├── outputs.tf                # URLs, endpoints y ARNs de salida
│   ├── vpc.tf                    # VPC Multi-AZ (6 subredes), NAT Gateway, VPC Endpoint S3 y Flow Logs
│   ├── waf.tf                    # AWS WAFv2 (Rate limit 100 req/5min + reglas OWASP)
│   ├── s3.tf                     # Bucket Web privado (OAC) y Bucket Expedientes (AES-256 + versionado)
│   ├── cloudfront.tf             # CDN HTTPS para SPA React y enrutamiento /api/* hacia API Gateway
│   ├── cognito.tf                # User Pool, expiración 1h y grupos (Students, Instructors, Admins)
│   ├── apigateway.tf             # HTTP API con Autorizador JWT, throttling y logs en CloudWatch
│   ├── lambda.tf                 # 6 Lambdas de negocio (Multi-AZ) + LambdaNotificaciones + Log Groups (30d)
│   ├── rds.tf                    # RDS PostgreSQL Multi-AZ, respaldos diarios y Secrets Manager
│   ├── rds_proxy.tf              # RDS Proxy para pooling de conexiones
│   ├── sqs.tf                    # Cola principal SQS + Dead Letter Queue (3 reintentos) con SSE
│   ├── ses.tf                    # Identidad de correo transaccional SES
│   ├── sns.tf                    # Tópico SNS cifrado para alertas al equipo técnico
│   ├── cloudwatch.tf             # Alarmas (5xx, latencia > 2s, DLQ > 0, CPU RDS >= 80%)
│   └── terraform.tfvars.example  # Ejemplo de variables para despliegue
├── src/
│   ├── web/                      # Frontend React + Vite + Nginx (Dockerfile)
│   └── backend/                  # API REST Node.js + Express + SQLite/Postgres + handlers Lambda
├── docker-compose.yml            # Entorno local multicontenedor (Web + API)
└── README.md
```

---

## Arquitectura por Capas

### Frontend y Seguridad Perimetral
* **Amazon S3 (`s3.tf`):** Almacena los archivos estáticos del frontend (`touring-driver-web-frontend-dev`) y, en un bucket separado con versionado y cifrado AES-256, los expedientes de los alumnos (`touring-driver-student-files-dev`). Ambos buckets bloquean todo acceso público.
* **Amazon CloudFront (`cloudfront.tf`):** CDN que distribuye el frontend por HTTPS mediante **Origin Access Control (OAC)** y enruta las peticiones `/api/*` hacia API Gateway bajo el mismo dominio.
* **AWS WAFv2 (`waf.tf`):** Firewall de aplicaciones web en `us-east-1` que aplica *Rate Limiting* (100 peticiones/5 min por IP) y reglas administradas de AWS contra SQL Injection y XSS.

### Autenticación, API y Roles
* **Amazon Cognito (`cognito.tf`):** Administra usuarios, políticas de contraseña, expiración de tokens de 1 hora y separación en tres grupos: `Students`, `Instructors` y `Admins`.
* **Amazon API Gateway HTTP API (`apigateway.tf`):** Valida el token JWT de Cognito en el borde antes de invocar cualquier microservicio, aplicando límites de ráfaga (*throttling*) y registro de accesos.
* **AWS IAM (`lambda.tf`, `rds_proxy.tf`):** Roles específicos por servicio bajo el principio de mínimo privilegio (acceso acotado a SQS, SES, SNS, S3 y Secrets Manager).

### Backend – Lambdas (`lambda.tf`)
Microservicios serverless desacoplados por dominio:
* **6 Lambdas de negocio (en subredes privadas `AZ-a` y `AZ-b`):**
  * `LambdaReservas`: Crea, modifica y cancela turnos de práctica y publica avisos en SQS.
  * `LambdaInstructor`: Gestiona horarios y disponibilidad de instructores.
  * `LambdaProgreso`: Registra y consulta el avance práctico de cada alumno.
  * `LambdaSimulacro`: Administra el banco de preguntas y calificación de simulacros.
  * `LambdaEstudiante`: Gestiona matrícula, perfil y expedientes en S3.
  * `LambdaVehiculo`: Controla disponibilidad y estado de la flota vehicular.
* **1 Lambda asíncrona (fuera de VPC):**
  * `LambdaNotificaciones`: Consumida desde SQS (`batch_size = 5`) para enviar correos mediante Amazon SES sin consumir tráfico del NAT Gateway.

### Mensajería Asíncrona (`sqs.tf`, `sns.tf`, `ses.tf`)
* **Amazon SQS + DLQ:** Desacopla las reservas del envío de correos con cifrado SSE; si un aviso falla 3 veces, pasa automáticamente a la **Dead Letter Queue (DLQ)** con retención de 14 días.
* **Amazon SES y SNS:** SES envía las confirmaciones transaccionales a los alumnos y SNS notifica alertas técnicas al equipo de soporte.

### Persistencia de Datos (`rds.tf`, `rds_proxy.tf`)
* **Amazon RDS PostgreSQL Multi-AZ:** Base de datos relacional (`db.t4g.medium`, `gp3` cifrado) con instancia primaria en `AZ-a` y réplica **Standby síncrona** en `AZ-b`, respaldos diarios automáticos (2:00–4:00 a.m. UTC-5) y credenciales gestionadas en **AWS Secrets Manager**.
* **Amazon RDS Proxy:** Agrupa y reutiliza conexiones desde las 6 Lambdas hacia PostgreSQL, evitando saturación ante picos de concurrencia.

### Monitoreo y Auditoría (`cloudwatch.tf`, `vpc.tf`)
* **Amazon CloudWatch:** Centraliza logs de API Gateway y Lambdas (retención de 30 días), **VPC Flow Logs** (14 días) y 4 alarmas automáticas (errores 5XX, latencia > 2 s, mensajes en DLQ y CPU de RDS ≥ 80%) conectadas a SNS.

---

## Seguridad, Calidad IaC y Ejecución Local

* **Principio de mínimo privilegio:** Roles IAM acotados por servicio y rol OIDC de despliegue restringido a los recursos del proyecto.
* **Análisis estático y costos (`.github/workflows/terraform-ci.yml`):** Validación con **Checkov** (167 controles aprobados) y estimación mensual con **Infracost** (**\$138.42 USD/mes** base en `us-east-2`).
* **Entorno Local (Docker):**
  ```bash
  docker-compose up --build
  ```
  * Frontend: `http://localhost:80` | Backend: `http://localhost:5000`
* **Validación Terraform Local:**
  ```bash
  cd infra
  terraform init -backend=false
  terraform validate
  ```
