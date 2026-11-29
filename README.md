# VetAgenda

Sistema web para la gestión de horas y citas veterinarias, desarrollado como proyecto académico para demostrar la implementación de prácticas DevOps, integración continua, infraestructura como código (IaC), contenerización, seguridad, monitoreo y despliegue en la nube.

El proyecto contempla una primera etapa de automatización y despliegue mediante Docker, GitHub Actions y Render, y una segunda etapa orientada a la implementación de infraestructura y servicios de monitoreo y auditoría en Amazon Web Services (AWS).

## 1. Descripción del proyecto

VetAgenda es una aplicación web orientada a la gestión de horas veterinarias.

El proyecto busca demostrar cómo una aplicación puede integrarse con herramientas DevOps y servicios Cloud, permitiendo automatizar validaciones, administrar infraestructura, gestionar accesos y supervisar los recursos desplegados.

### Objetivos

- Implementar una aplicación web utilizando Python y Flask.
- Gestionar el código fuente mediante Git y GitHub.
- Automatizar validaciones y pruebas mediante GitHub Actions.
- Construir y publicar imágenes mediante Docker y Docker Hub.
- Definir infraestructura mediante Terraform.
- Desplegar la aplicación en un entorno AWS.
- Implementar mecanismos de seguridad mediante IAM.
- Incorporar monitoreo y auditoría utilizando CloudWatch y CloudTrail.

### Usuarios principales

- Dueños de mascotas.
- Veterinarios.
- Administradores de la plataforma.

### Alcance actual

La aplicación desarrollada corresponde a un prototipo funcional que permite demostrar la integración de las herramientas DevOps y la infraestructura Cloud.

Actualmente, la aplicación muestra un mensaje de funcionamiento y sirve como base para futuras funcionalidades de gestión de usuarios, mascotas y horas veterinarias.

## 2. Tecnologías y herramientas utilizadas

| Elemento | Tecnología |
|---|---|
| Lenguaje | Python 3.12 |
| Framework | Flask |
| Pruebas automatizadas | Pytest |
| Análisis de código | Flake8 |
| Contenedores | Docker |
| Orquestación | Docker Compose |
| Registro de imágenes | Docker Hub |
| Control de versiones | Git y GitHub |
| Automatización CI/CD | GitHub Actions |
| Infraestructura como código | Terraform |
| Proveedor Cloud | Amazon Web Services |
| Cómputo | Amazon EC2 |
| Gestión de accesos | AWS IAM |
| Monitoreo | Amazon CloudWatch |
| Auditoría | AWS CloudTrail |
| Almacenamiento de auditoría | Amazon S3 |
| Despliegue anterior | Render |

## 3. Arquitectura del proyecto

La arquitectura de VetAgenda integra el repositorio de GitHub, los procesos automatizados de GitHub Actions, la configuración de infraestructura mediante Terraform y los servicios de Amazon Web Services.

### Flujo general

1. El código fuente se administra mediante Git y GitHub.
2. GitHub Actions ejecuta workflows de validación y pruebas.
3. Docker permite construir la imagen de la aplicación.
4. Docker Hub almacena las imágenes publicadas.
5. Terraform define los recursos y configuraciones de infraestructura AWS.
6. Amazon EC2 proporciona el entorno de ejecución de VetAgenda.
7. IAM administra los roles y permisos necesarios.
8. CloudWatch permite supervisar métricas y registros.
9. CloudTrail registra las actividades realizadas en la cuenta AWS.
10. Amazon S3 almacena los archivos de auditoría generados por CloudTrail.

### Diagrama de arquitectura

La arquitectura considera los siguientes componentes:

- GitHub: repositorio y control de versiones.
- GitHub Actions: automatización y validación.
- Terraform: definición de infraestructura.
- Docker y Docker Hub: contenerización y almacenamiento de imágenes.
- Amazon EC2: ejecución de la aplicación.
- IAM: administración de identidades y permisos.
- CloudWatch: monitoreo y registros.
- CloudTrail: auditoría de actividades.
- S3: almacenamiento de registros de auditoría.

El diagrama visual de la infraestructura se encuentra en la carpeta `documentacion/arquitectura/`.

## 4. Control de versiones y estrategia de ramas

El proyecto utiliza Git y GitHub para administrar el código fuente, registrar modificaciones y facilitar el trabajo mediante ramas independientes.

Se utiliza una estrategia basada en GitHub Flow, adaptada al contexto académico.

- `main`: rama principal.
- `feature/backend`: desarrollo inicial del backend.
- `feature/cloud-terraform`: trabajo relacionado con infraestructura.
- `feature/cd-render`: implementación del despliegue anterior.
- `feature/cd-v2`: evolución de la aplicación.

Los cambios se integran mediante Pull Requests, permitiendo revisar modificaciones y comprobar los resultados de los workflows antes de incorporarlos a la rama principal.

## 5. Integración continua y automatización

La integración continua se implementa mediante GitHub Actions.

El repositorio contiene diferentes workflows orientados a validar la aplicación, Docker Compose y la infraestructura AWS.

### Workflows principales

**CI (`ci.yml`)**

- Configuración de Python 3.12.
- Instalación de dependencias.
- Análisis de código mediante Flake8.
- Ejecución de pruebas mediante Pytest.
- Construcción y publicación de imágenes Docker según las condiciones del workflow.

**Docker Compose Test (`compose-test.yml`)**

- Validación de la configuración de Docker Compose.
- Construcción de la imagen.
- Comprobación de ejecución del servicio.

**Terraform AWS (`terraform-aws.yml`)**

- Configuración de Terraform 1.7.5.
- Validación de formato.
- Inicialización de Terraform.
- Validación de archivos de infraestructura.
- Ejecución de pruebas automatizadas mediante Terraform Test.

El workflow de Terraform realiza validaciones y pruebas, pero no ejecuta automáticamente `terraform apply`. La implementación de los recursos AWS se realizó desde la consola de administración de AWS.

## 6. Contenerización con Docker

El proyecto utiliza Docker para empaquetar la aplicación Flask y sus dependencias.

El archivo `Dockerfile` utiliza `python:3.12-slim` como imagen base, configura el directorio de trabajo `/app`, instala las dependencias y expone el puerto 5000.

Las imágenes se publican en Docker Hub:

`docker.io/simonvf10/vetagenda`

Se utilizan etiquetas como `latest` y el SHA del commit para identificar las versiones publicadas.

Docker Compose permite definir la construcción y ejecución del servicio en un entorno local o automatizado.

## 7. Infraestructura como código (IaC)

La infraestructura AWS se organiza en el directorio `infraestructura-aws/`.

Terraform permite declarar los recursos y sus configuraciones mediante archivos `.tf`, facilitando su revisión, mantenimiento y validación.

### Archivos principales

| Archivo | Responsabilidad |
|---|---|
| `main.tf` | Configuración principal de Terraform y proveedor. |
| `provider.tf` | Configuración del proveedor AWS. |
| `compute.tf` | Definición de recursos de cómputo. |
| `security_group.tf` | Configuración de grupos de seguridad. |
| `security.tf` | Roles, políticas y permisos IAM. |
| `monitoring.tf` | Recursos de monitoreo CloudWatch. |
| `cloudtrail.tf` | Configuración de auditoría CloudTrail. |
| `variables.tf` | Variables de infraestructura. |
| `outputs.tf` | Salidas de Terraform. |
| `tests.tf` | Configuraciones de pruebas. |
| `infrastructure.tftest.hcl` | Pruebas automatizadas de infraestructura. |

### Validaciones realizadas

Se utilizó Terraform 1.7.5 para comprobar la configuración.

Resultados registrados:

- `terraform init -backend=false`: ejecución exitosa.
- `terraform validate`: ejecución exitosa.
- `terraform test`: 1 prueba aprobada y 0 fallidas.

## 8. Servicios AWS implementados

### Amazon EC2

Se utiliza una instancia EC2 como entorno de ejecución de VetAgenda.

La aplicación se ejecuta mediante Docker, utilizando una imagen publicada en Docker Hub.

La instancia permite alojar el prototipo y comprobar el funcionamiento de la solución dentro de AWS.

### AWS IAM

IAM permite administrar los permisos y roles utilizados por los recursos de la infraestructura.

Se definió el rol:

`vetagenda_ec2_role`

También se contempla el perfil de instancia:

`vetagenda_profile`

El rol incorpora permisos específicos relacionados con el envío de registros y métricas a CloudWatch, siguiendo el principio de mínimo privilegio.

### Amazon CloudWatch

CloudWatch se utiliza para supervisar los recursos y centralizar información de monitoreo.

La configuración Terraform contempla:

- Grupo de registros `/aws/ec2/${var.project_name}`.
- Retención de registros de 7 días.
- Alarma de utilización de CPU.
- Umbral de CPU del 80%.
- Promedio de utilización en periodos de 300 segundos.
- Evaluación de dos periodos consecutivos.

La configuración permite establecer mecanismos de supervisión de los recursos y detectar posibles condiciones de alta utilización.

### AWS CloudTrail

CloudTrail se utiliza para registrar actividades y eventos relacionados con la cuenta AWS.

Los registros permiten revisar operaciones realizadas sobre los recursos y mejorar la trazabilidad de la infraestructura.

Se configuró el almacenamiento de registros mediante un bucket de Amazon S3.

### Amazon S3

S3 almacena los archivos de auditoría generados por CloudTrail.

El bucket utilizado sigue la nomenclatura:

`vetagenda-cloudtrail-<ACCOUNT_ID>-us-east-2`

Se verificó la existencia de archivos de registros de CloudTrail dentro del almacenamiento.

También se comprobó la configuración de bloqueo de acceso público del bucket.

## 9. Seguridad de la infraestructura

La seguridad de VetAgenda contempla diferentes mecanismos para proteger los recursos y controlar el acceso.

### Gestión de identidades y permisos

Se utiliza AWS IAM para administrar roles y políticas de acceso.

El rol asociado a la infraestructura contempla permisos específicos para las operaciones necesarias de monitoreo.

Se busca aplicar el principio de mínimo privilegio, evitando conceder permisos innecesarios.

### Gestión de credenciales

Las credenciales utilizadas en los procesos de automatización deben mantenerse protegidas mediante mecanismos de almacenamiento de secretos.

El repositorio utiliza GitHub Repository Secrets para las credenciales requeridas por sus workflows anteriores.

No se deben publicar claves de acceso, tokens ni credenciales AWS en el código fuente.

### Protección de almacenamiento

El bucket utilizado para almacenar registros de CloudTrail cuenta con bloqueo de acceso público.

### Autenticación multifactor (MFA)

Se revisaron las opciones de autenticación multifactor de IAM.

Debido a las restricciones de permisos del entorno académico AWS Academy, no fue posible verificar completamente la configuración y el funcionamiento de MFA a nivel de cuenta.

Por este motivo, no se considera una funcionalidad cuya implementación efectiva haya quedado demostrada.

## 10. Monitoreo y auditoría

La solución incorpora dos servicios principales para mejorar la visibilidad y trazabilidad de la infraestructura.

| Servicio | Función |
|---|---|
| CloudWatch | Supervisión de métricas y registros. |
| CloudTrail | Registro de actividades y eventos de la cuenta. |
| S3 | Conservación de los registros de auditoría. |

La integración de estos servicios permite disponer de información para revisar el comportamiento de los recursos y consultar las actividades realizadas en el entorno AWS.

## 11. Despliegue de la aplicación

La implementación de VetAgenda en AWS se realizó utilizando una instancia EC2 y Docker.

El proceso contempla:

1. Preparación de los recursos AWS.
2. Configuración de accesos y permisos.
3. Preparación del entorno de ejecución.
4. Obtención de la imagen Docker publicada.
5. Ejecución del contenedor.
6. Comprobación del funcionamiento de la aplicación.

El despliegue en AWS se realizó desde la consola de administración. Terraform y GitHub Actions se utilizaron para mantener y validar la configuración de infraestructura.

### Etapa anterior: Render

Durante una etapa anterior del proyecto se utilizó Render como plataforma de despliegue.

La configuración se mantuvo mediante `render.yaml` y GitHub Actions, utilizando Docker
