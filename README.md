# Simulacro 6 — Examen final (práctica + test)

Estos ficheros son el **repositorio de partida**. Contienen errores, erratas y huecos, como en el examen.
El enunciado paso a paso (partes A–F, capturas y tiempos) está en `Simulacro6_Enunciado.pdf`.

| Dato | Valor |
|---|---|
| API (Flask) | servicio de Compose `flowers-api`, imagen `flower-api`, puerto **5050** |
| Web (Streamlit) | servicio `flowers-web`, imagen `flower-web`, puerto 8501 |
| Métrica | `flower_predictions_total` (etiqueta `species`) |
| Kubernetes | Services `flower-api-svc` (ClusterIP) y `flower-web-svc` (LoadBalancer) |
| Proyecto de GCP | el tuyo: sustituye `id-de-tu-proyecto` por el ID real |
| Cluster y zona | `mlops-gke-cluster`, `us-central1-a`, 2 nodos |

**Orden sugerido:** A entorno y repositorio → B local (Docker, Compose, Prometheus, Grafana) → C Google Cloud y cluster →
D secretos y variables en GitHub → E YAML de Kubernetes y workflow → F capturas y limpieza (¡borra el cluster!).

---

## Test de teoría (20 preguntas, 4 puntos)

Como en el examen: 20 preguntas de teoría que suman 4 puntos. Hazlo **sin mirar apuntes** (20 minutos).
Las respuestas están fuera de este zip.

### Consideraciones del examen

- 0.2 puntos cada pregunta correcta
- No penalizan las respuestas incorrectas.
- Todas las preguntas pueden tener mas de una respuesta válida.
- Solo puntua la pregunta contestada con todas sus respuestas correctas.
- Contestar en el campo Respuesta al final de cada pregunta en este formato: Respuesta: a,c


**1. ¿Qué diferencias caracterizan a MLOps respecto a DevOps clásico?**
* A. El entrenamiento continuo (CT) es un componente propio de MLOps.
* B. Un modelo puede degradarse en producción sin que cambie el código (drift).
* C. En MLOps no hace falta CI/CD porque el entrenamiento lo sustituye.
* D. Además del código, hay que versionar los datos y los modelos.

Respuesta: A,B,D


**2. En DVC, ¿qué es cierto sobre la caché (`.dvc/cache`)?**
* A. `git push` la sube al repositorio de GitHub.
* B. `dvc checkout` puede restaurar una versión desde la caché sin volver a descargarla del remoto.
* C. Almacena localmente el contenido de los ficheros versionados, identificados por su hash.
* D. Se versiona con Git junto al código.

Respuesta: B,C


**3. Si cambias solo un parámetro de `params.yaml` que usa la etapa `train`, ¿qué hace `dvc repro`?**
* A. Reejecuta siempre todas las etapas del pipeline.
* B. Borra la caché y vuelve a descargar los datos del remoto.
* C. No hace nada hasta que ejecutes `dvc push`.
* D. Reejecuta la etapa afectada y las que dependen de sus salidas, y omite las demás.

Respuesta: D


**4. ¿Qué función cumple el Model Registry de MLflow?**
* A. Sustituir a Git para el código fuente.
* B. Gestionar las versiones de los modelos registrados y su promoción entre fases o alias.
* C. Versionar los datos de entrada en lugar de DVC.
* D. Entrenar los modelos automáticamente cuando cambian los datos.

Respuesta: B


**5. En Feast, ¿qué es la corrección point-in-time (point-in-time correctness)?**
* A. Se aplica en la recuperación histórica desde el offline store.
* B. Usar, para cada ejemplo de entrenamiento, solo los valores de las features conocidos hasta su instante, evitando data leakage.
* C. Elimina la necesidad de tener marcas de tiempo en los datos.
* D. Acelerar la materialización de los datos al online store.

Respuesta: A,B


**6. En Gitflow, ¿qué afirmaciones son ciertas?**
* A. `develop` integra el trabajo en curso y `main` contiene versiones estables.
* B. Las ramas `feature` salen de `develop`.
* C. Las ramas `release` sirven para preparar una versión antes de publicarla.
* D. Las ramas `hotfix` salen de `develop`.

Respuesta: A


**7. ¿Qué diferencia hay entre entrega continua y despliegue continuo?**
* A. La entrega continua mantiene el software siempre listo para desplegarse.
* B. El despliegue continuo prescinde de las pruebas automáticas.
* C. En la entrega continua el paso a producción requiere aprobación manual; en el despliegue continuo es automático.
* D. Son exactamente lo mismo.

Respuesta: C


**8. Sobre GitHub Actions, ¿qué afirmaciones son ciertas?**
* A. Los jobs se ejecutan en paralelo por defecto, salvo que se declare `needs`.
* B. Un step solo puede usar acciones, no comandos de shell.
* C. Cada job se ejecuta en un runner con un entorno limpio.
* D. Un workflow se define en un fichero YAML dentro de `.github/workflows/`.

Respuesta: A,C,D


**9. ¿Para qué se usa CML en un pipeline de ML?**
* A. Para sustituir a Docker como motor de contenedores.
* B. Para publicar informes con métricas y gráficos, por ejemplo como comentario en una pull request.
* C. Para versionar los datos en lugar de DVC.
* D. Para aprovisionar runners en la nube, por ejemplo con GPU, para ejecutar los trabajos.

Respuesta: B


**10. Sobre `CMD` y `ENTRYPOINT` en un Dockerfile, ¿qué es cierto?**
* A. Solo cuenta el último `CMD` del Dockerfile.
* B. `CMD` define el comando por defecto y puede sustituirse al ejecutar `docker run <imagen> <otro comando>`.
* C. `EXPOSE` publica el puerto en el host.
* D. `ENTRYPOINT` define el ejecutable principal y `CMD` puede aportarle argumentos por defecto.

Respuesta: A,B,D


**11. ¿Qué diferencia a un contenedor de una máquina virtual?**
* A. El aislamiento se basa en namespaces y cgroups del kernel.
* B. El contenedor incluye un sistema operativo completo con su propio kernel.
* C. El contenedor comparte el kernel del sistema operativo del host.
* D. El contenedor suele arrancar más rápido y pesar menos.

Respuesta: A,C,D


**12. ¿Qué hace un Deployment en Kubernetes?**
* A. Permite actualizaciones progresivas (rolling update) y vuelta atrás (rollback).
* B. Expone por sí mismo la aplicación a Internet.
* C. Reparte el tráfico entre los pods.
* D. Gestiona ReplicaSets para mantener el número de réplicas deseado.

Respuesta: A,C,D


**13. ¿Qué tipo de Service de Kubernetes solicita un balanceador de carga externo al proveedor cloud?**
* A. LoadBalancer
* B. NodePort
* C. ClusterIP
* D. ExternalName

Respuesta: A


**14. ¿Qué diferencia hay entre `livenessProbe` y `readinessProbe`?**
* A. Si la liveness falla, Kubernetes reinicia el contenedor.
* B. Si la readiness falla, el pod deja de recibir tráfico del Service.
* C. Son equivalentes y se pueden intercambiar.
* D. Si la readiness falla, Kubernetes reinicia siempre el pod.

Respuesta: A,B 


**15. En KServe, ¿qué recurso personalizado (CRD) define un modelo servido?**
* A. Deployment
* B. ModelServer
* C. InferenceService
* D. PodMonitor

Respuesta: C


**16. Sobre Docker Model Runner, ¿qué afirmaciones son ciertas?**
* A. Expone una API compatible con la de OpenAI.
* B. Necesita un cluster de Kubernetes para funcionar.
* C. Permite descargar modelos desde Docker Hub con `docker model pull`.
* D. Sustituye a Docker Compose.

Respuesta: A,C


**17. ¿Qué medidas ayudan a mitigar ataques a la cadena de suministro en MLOps?**
* A. Descargar modelos de cualquier repositorio público sin verificarlos para ahorrar tiempo.
* B. Fijar las versiones de las imágenes base y de las dependencias.
* C. Verificar el origen y la firma de las imágenes y de los modelos que se usan.
* D. Escanear imágenes y dependencias con herramientas como Trivy.

Respuesta: B,C,D


**18. Comparando FastAPI y Flask, ¿qué afirmaciones son ciertas?**
* A. FastAPI se basa en ASGI y admite funciones asíncronas.
* B. Flask genera de forma nativa la documentación interactiva en `/docs`.
* C. FastAPI valida las entradas con modelos pydantic y genera documentación OpenAPI en `/docs`.
* D. Flask valida automáticamente el cuerpo de la petición contra un esquema.

Respuesta: C


**19. ¿Cuáles son señales doradas (golden signals) para monitorizar un servicio?**
* A. Tráfico
* B. Saturación
* C. Número de commits
* D. Latencia

Respuesta: A,B,D


**20. Sobre los tipos de métricas de Prometheus, ¿qué es cierto?**
* A. Un Counter es el tipo adecuado para medir la memoria usada.
* B. Un Counter solo aumenta (o se reinicia a cero).
* C. Un Gauge puede subir y bajar.
* D. Un Histogram agrupa observaciones en buckets, útil para latencias.

Respuesta: B,C,D


