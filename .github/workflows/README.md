# Documentación de GitHub Actions – VetAgenda

## 1. Introducción

El proyecto VetAgenda utiliza GitHub Actions como herramienta de automatización para implementar prácticas de integración continua (CI), validación de configuraciones, pruebas automatizadas y gestión de infraestructura como código (IaC).

Los workflows se encuentran almacenados en el directorio:

`.github/workflows/`

Estos archivos utilizan configuraciones YAML para definir los eventos que activan cada proceso, los trabajos que deben ejecutarse y las acciones necesarias para validar el proyecto.

Actualmente, el repositorio contiene cuatro workflows principales:

- `ci.yml`
- `compose-test.yml`
- `terraform-aws.yml`
- `terraform.yml`

## 2. Workflow de integración continua (ci.yml)

**Nombre:** CI VetAgenda

**Archivo:** `.github/workflows/ci.yml`

Este workflow automatiza las validaciones del código fuente y el proceso de construcción y publicación de la imagen Docker.

### Eventos de ejecución

Se ejecuta cuando:

- Se realiza un push en la rama `main`.
- Se realiza un push en ramas que utilizan el prefijo `feature/`.
- Se crea o actualiza un Pull Request dirigido a `main`.

### Etapas del proceso

1. **Descargar código:** utiliza `actions/checkout@v4` para obtener el código fuente del repositorio.

2. **Configurar Python:** utiliza `actions/setup-python@v5` para establecer Python 3.12.

3. **Instalar dependencias:** actualiza pip e instala los paquetes declarados en `requirements.txt`.

4. **Análisis de código:** ejecuta Flake8 mediante el comando:

   `flake8 app tests`

5. **Pruebas automatizadas:** ejecuta Pytest mediante:

   `PYTHONPATH=. pytest -q`

6. **Construcción Docker:** genera una imagen utilizando dos etiquetas:
   - SHA del commit.
   - `latest`.

7. **Autenticación en Docker Hub:** utiliza los secretos `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN`.

8. **Publicación de imagen:** envía las imágenes al repositorio Docker Hub.

9. **Despliegue en Render:** realiza una solicitud HTTP POST utilizando el secreto `RENDER_DEPLOY_HOOK`.

### Condiciones de publicación

La autenticación, publicación de imágenes y solicitud de despliegue se ejecutan únicamente cuando el evento corresponde a un push en la rama `main`.

De esta manera, las ramas de desarrollo y los Pull Requests pueden ejecutar las validaciones y construir la imagen sin publicar automáticamente una nueva versión.

### Fragmento de configuración

```yaml
- name: Ejecutar pruebas
  run: PYTHONPATH=. pytest -q

- name: Construir imagen Docker
  run: |
    docker build \
      -t simonvf10/vetagenda:${{ github.sha }} \
      -t simonvf10/vetagenda:latest .
```

Este workflow permite mantener un proceso automatizado de revisión y publicación de la aplicación.

## 3. Workflow de validación Docker Compose (compose-test.yml)

**Nombre:** Docker Compose Test

**Archivo:** `.github/workflows/compose-test.yml`

Este workflow permite comprobar que la configuración de Docker Compose sea válida y que el servicio pueda construirse e iniciarse correctamente dentro del entorno de GitHub Actions.

### Eventos de ejecución

Se ejecuta cuando:

- Se realiza un push en ramas `feature/**`.
- Se crea o actualiza un Pull Request dirigido a `main`.

### Etapas del proceso

1. **Descargar código:** obtiene el contenido del repositorio.

2. **Validar configuración:** ejecuta:

   `docker compose -f docker-compose.yml config`

   Comprueba que la configuración del archivo sea válida.

3. **Construir imagen:** ejecuta:

   `docker compose -f docker-compose.yml build`

4. **Iniciar servicio:** ejecuta:

   `docker compose -f docker-compose.yml up -d`

5. **Comprobar contenedor:** utiliza:

   `docker compose -f docker-compose.yml ps`

6. **Revisar registros:** obtiene los registros del servicio mediante:

   `docker compose -f docker-compose.yml logs`

7. **Detener servicio:** ejecuta:

   `docker compose -f docker-compose.yml down`

Las últimas dos etapas utilizan la condición `always()`, permitiendo consultar los registros y detener los servicios incluso cuando una etapa anterior falla.

### Fragmento de configuración

```yaml
- name: Validar Docker Compose
  run: docker compose -f docker-compose.yml config

- name: Construir imagen
  run: docker compose -f docker-compose.yml build

- name: Iniciar servicio
  run: docker compose -f docker-compose.yml up -d
```

### Objetivo

Este workflow permite verificar automáticamente la configuración y ejecución del servicio mediante Docker Compose, reduciendo la necesidad de realizar estas comprobaciones manualmente.

## 4. Workflow de infraestructura AWS (terraform-aws.yml)

**Nombre:** Terraform AWS VetAgenda

**Archivo:** `.github/workflows/terraform-aws.yml`

Este workflow está orientado a validar la infraestructura como código definida para AWS mediante Terraform.

Su finalidad es comprobar que los archivos de infraestructura mantengan un formato correcto, que la configuración sea válida y que las pruebas automatizadas puedan ejecutarse correctamente.

### Eventos de ejecución

Se ejecuta mediante:

- Ejecución manual utilizando `workflow_dispatch`.
- Push en las ramas `feature/aws-infrastructure` y `main`, cuando existen modificaciones dentro de `infraestructura-aws/` o del propio workflow.
- Pull Requests dirigidos a `main`, cuando se modifican esos mismos archivos.

### Permisos

El workflow declara:

```yaml
permissions:
  contents: read
```

Esto limita los permisos del workflow a la lectura del contenido del repositorio.

### Etapas del proceso

1. **Descargar código:** utiliza `actions/checkout@v4`.

2. **Configurar Terraform:** utiliza `hashicorp/setup-terraform@v3` y establece la versión 1.7.5.

3. **Comprobar formato:** ejecuta:

   `terraform fmt -check -recursive`

   Permite comprobar que los archivos Terraform mantengan el formato esperado sin modificarlos automáticamente.

4. **Inicializar Terraform:** ejecuta:

   `terraform init -backend=false`

   Inicializa la configuración sin configurar un backend remoto.

5. **Validar configuración:** ejecuta:

   `terraform validate`

   Comprueba la consistencia de la configuración Terraform.

6. **Ejecutar pruebas:** ejecuta:

   `terraform test`

   Permite comprobar las pruebas automatizadas definidas para la infraestructura.

### Fragmento de configuración

```yaml
- name: Configurar Terraform
  uses: hashicorp/setup-terraform@v3
  with:
    terraform_version: 1.7.5

- name: Comprobar formato Terraform
  working-directory: infraestructura-aws
  run: terraform fmt -check -recursive

- name: Inicializar Terraform
  working-directory: infraestructura-aws
  run: terraform init -backend=false

- name: Validar configuracion Terraform
  working-directory: infraestructura-aws
  run: terraform validate

- name: Ejecutar pruebas automatizadas
  working-directory: infraestructura-aws
  run: terraform test
```

### Consideración importante

Este workflow realiza validaciones y pruebas automatizadas, pero no ejecuta `terraform apply`.

Por lo tanto, no crea, modifica ni elimina recursos AWS automáticamente.

La implementación de la infraestructura de VetAgenda se realizó mediante la consola de administración AWS, mientras que Terraform y GitHub Actions permiten mantener y comprobar las configuraciones de infraestructura.

## 5. Workflow Terraform de la etapa anterior (terraform.yml)

**Nombre:** Terraform VetAgenda

**Archivo:** `.github/workflows/terraform.yml`

Este workflow corresponde a la configuración Terraform utilizada durante la etapa anterior del proyecto, relacionada con el despliegue en Render.

A diferencia del workflow de AWS, este archivo trabaja sobre el directorio:

`terraform/`

### Evento de ejecución

Se activa manualmente mediante `workflow_dispatch`.

### Etapas del proceso

1. **Descargar código:** obtiene el repositorio.

2. **Configurar Terraform:** utiliza `hashicorp/setup-terraform@v3`.

3. **Inicializar Terraform:** ejecuta `terraform init`.

4. **Validar configuración:** ejecuta `terraform validate`.

5. **Planificar cambios:** ejecuta `terraform plan`, utilizando los secretos y variables necesarios:
   - `RENDER_API_KEY`.
   - `github.sha` como etiqueta de imagen.

6. **Aplicar configuración:** ejecuta `terraform apply -auto-approve`.

### Fragmento de configuración

```yaml
- name: Terraform Plan
  working-directory: terraform
  env:
    TF_VAR_render_api_key: ${{ secrets.RENDER_API_KEY }}
    TF_VAR_image_tag: ${{ github.sha }}
  run: terraform plan

- name: Terraform Apply
  working-directory: terraform
  env:
    TF_VAR_render_api_key: ${{ secrets.RENDER_API_KEY }}
    TF_VAR_image_tag: ${{ github.sha }}
  run: terraform apply -auto-approve
```

### Consideración

Este workflow pertenece a la etapa anterior de infraestructura y despliegue mediante Render.

Su ejecución contempla una aplicación automática de los cambios aprobados por Terraform, por lo que debe distinguirse del workflow `terraform-aws.yml`, que solamente realiza validaciones y pruebas.

## 6. Seguridad en los workflows

Los workflows utilizan diferentes mecanismos para proteger las credenciales y controlar los permisos de ejecución.

### GitHub Repository Secrets

Se utilizan secretos almacenados en la configuración del repositorio:

| Secreto | Finalidad |
|---|---|
| `DOCKERHUB_USERNAME` | Identificación de la cuenta Docker Hub. |
| `DOCKERHUB_TOKEN` | Autenticación para publicar imágenes Docker. |
| `RENDER_DEPLOY_HOOK` | Solicitar despliegues en Render. |
| `RENDER_API_KEY` | Autenticación ante la API de Render en el workflow Terraform anterior. |

Los valores de estos secretos no se incorporan directamente en los archivos YAML.

### Control de permisos

El workflow de Terraform AWS declara permisos de lectura del contenido del repositorio mediante `contents: read`.

Además, la separación entre los workflows permite diferenciar las validaciones de infraestructura AWS de los procesos de despliegue de la etapa anterior.

## 7. Relación con las prácticas DevOps

Los workflows implementados contribuyen a diferentes prácticas DevOps:

| Práctica | Implementación |
|---|---|
| Integración continua | GitHub Actions y validaciones CI. |
| Control de calidad | Flake8. |
| Pruebas automatizadas | Pytest y Terraform Test. |
| Contenerización | Docker. |
| Validación de contenedores | Docker Compose Test. |
| Infraestructura como código | Terraform. |
| Validación de infraestructura | Terraform fmt y validate. |
| Automatización de publicación | Docker Hub. |
| Despliegue continuo anterior | Deploy Hook de Render. |

## 8. Evidencias de funcionamiento

Para demostrar la implementación de los workflows se consideran las siguientes evidencias:

- Captura de la carpeta `.github/workflows/` del repositorio.
- Ejecución exitosa del workflow CI.
- Resultado de las pruebas automatizadas Pytest.
- Ejecución exitosa de Docker Compose Test.
- Ejecución del workflow Terraform AWS.
- Resultado de `terraform fmt`, `terraform validate` y `terraform test`.
- Historial de ejecuciones de GitHub Actions.

Estas evidencias permiten comprobar la automatización y validación de los diferentes componentes del proyecto.

## 9. Conclusión

La incorporación de GitHub Actions en VetAgenda permitió automatizar diferentes etapas del desarrollo y validación de la solución.

Los workflows implementados cubren la integración continua, las pruebas automatizadas, la construcción de imágenes Docker, la validación de Docker Compose y la revisión de infraestructura como código mediante Terraform.

La separación entre el workflow Terraform de Render y el workflow Terraform AWS permite mantener diferenciadas las dos etapas de evolución del proyecto.

En conjunto, estas automatizaciones contribuyen a mejorar la calidad del código, la trazabilidad de los cambios y la confiabilidad de las configuraciones utilizadas en VetAgenda.

---

**Proyecto académico – VetAgenda**  
**Documentación de automatización y herramientas DevOps**
