*Grado en Ingeniería Matemática e Inteligencia Artificial - Tecnologías para la digitalización*
*Examen práctico, convocatoria de abril 2025*

# Instrucciones Generales

* La práctica se realizará de forma individual.
* Se debe entregar un breve documento y/o repositorio con los archivos utilizados así como pantallazos de toda creación/modificación de recursos realizada mediante la consola web. **Enviarlo por email a jvherrera@comillas.edu**
* La validación de los retos será realizada "en vivo" por el profesor.
* Se permite consultar la documentación de la asignatura así como la documentación oficial de Google Cloud Computing.
* El cuestionario teórico está en `exam_td_2025.md`.
* **Tiempo:** 90 minutos

# Requisitos

* Proyecto de Google Cloud `imat-td-2026-<TU_ID>`, con App Engine inicializado y su servicio `default` desplegado.
* Rama `simulacro` del repositorio https://github.com/gonzalogarciame/TD-exam2025-alumni

# Challenge 1: Los cimientos

**Objetivo:** Crear con Terraform un clúster de GKE y un bucket de Cloud Storage, completando los ficheros de `terraform/`.

* **Requisitos:**
    * Región `us-central1`, zona `us-central1-c` y red `default`.
    * Clúster zonal llamado `<tu-nombre>-cluster`, con 2 nodos `e2-small`.
    * Bucket llamado `<tu-nombre>-bucket-examen-final`.
    * Los valores se indican en `variables.tf`.

# Challenge 2: Dos mejor que una

**Objetivo:** Desplegar **2 réplicas** de la aplicación del repositorio en GKE. El despliegue debe llamarse **exam2025**.

* **Requisito:** La imagen se llamará `exam2025` y estará en el registro `gcr.io` de tu proyecto, con `imagePullPolicy: Always`.
* **Requisito:** La aplicación recibe el nombre del bucket en la variable de entorno `GCP_BUCKET_NAME`.

# Challenge 3: Hola Mundo

**Objetivo:** Exponer la aplicación anteriormente desplegada (**exam2025**) al mundo exterior en el puerto **80** usando la infraestructura de Google Cloud. El nombre de servicio debe ser **exam2025**.

# Challenge 4: ¿Sigues vivo?

**Objetivo:** Que Kubernetes detecte si la aplicación deja de responder.
aa
* **Tarea:** Configurar en el Deployment del Challenge 2 una `livenessProbe` HTTP sobre `/probe` cada 2 segundos. Los pods deben permanecer sin reinicios.

# Challenge 5: A mano no se toca

**Objetivo:** Configurar un Workflow en GitHub Actions que se dispare automáticamente cada vez que se haga un push a la rama `simulacro`. El pipeline debe construir y subir la imagen con las etiquetas `$GITHUB_SHA` y `latest` y desplegar la aplicación en el clúster de GKE. **(No se debe incluir la creación del clúster).**

* **Requisito:** Usar los secretos `GCP_PROJECT_ID`, `GCP_BUCKET_NAME`, `GCP_SA_KEY`, `GKE_CLUSTER` y `GKE_ZONE`.

**Verificación:** Guardar una frase desde el navegador, comprobar que aparece en el bucket y mostrar cómo un `git push` lanza el despliegue automáticamente.

# Challenge 6: Sin servidores

**Objetivo:** Desplegar la misma aplicación en App Engine desde el Workflow del Challenge 5. El nombre del servicio debe ser **exam2025**.

* **Requisito:** Clase de instancia `F1` y una versión vigente de Python.

**Verificación:** Guardar una frase desde App Engine y comprobar que aparece en el mismo bucket.
