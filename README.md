# Documentación del Proyecto de Ingeniería de Datos: Pipeline ELT y Modernización Analítica

> **Aviso de Confidencialidad:** Debido a la naturaleza crítica de los datos procesados en este proyecto no se incluyen codigo, datasets originales ni despliegues en vivo de los dashboards.

## Introducción y Problema de Negocio

El Ministerio operaba con una infraestructura de datos basada en una base de datos MySQL altamente fragmentada, compuesta por más de 120 tablas transaccionales. Este sistema gestionaba operaciones críticas como el seguimiento de expedientes, la asignación de subsidios y el control de asistencia del personal. 

El modelo operativo presentaba tres desafíos fundamentales:
1. **Silos de Datos:** La arquitectura transaccional compleja impedía la realización de cruces analíticos eficientes y consultas rápidas.
2. **Seguridad y Cumplimiento Legal:** Existía la necesidad legal y estricta de anonimizar y enmascarar datos personales de beneficiarios y empleados antes de que cualquier registro tocara la infraestructura en la nube.
3. **Latencia en Reportes:** La consolidación de métricas de control de asistencia y distribución de gastos requería procesos manuales que tomaban días en ejecutarse.

La tarea empresarial consistió en diseñar una infraestructura en la nube que permitiera auditoría y visualización en tiempo real, garantizando la privacidad de los datos sensibles y operando bajo un esquema de optimización de costos.

---

## Arquitectura de la Solución

Se diseñó e implementó una arquitectura ELT (Extract, Load, Transform) Medallion. El flujo comienza con procesamiento *on-premise* para garantizar la seguridad inicial de los datos, seguido de un entorno *serverless* en Google Cloud Platform (GCP) para la ingesta, almacenamiento y modelado analítico.

<p align="center">
  <img src="assets/images/arquitectura_elt_ministerio.png" alt="Diagrama de Arquitectura ELT: MySQL a BigQuery" width="90%">
  <br>
  <em>Diagrama de Arquitectura: Flujo de datos desde la extracción local hasta la visualización en Looker.</em>
</p>

---

## Fases del Pipeline de Datos (Data Engineering Lifecycle)

Para este desarrollo, el ciclo de vida del dato se estructuró en cuatro fases orientadas a la ingeniería y escalabilidad del sistema:

### 1. Fase de Extracción Local y Enmascaramiento (Ingestion & Masking)
* **Entorno:** Servidor local, Python, Pandas, Docker.
* **Proceso:** Se desarrollaron scripts en Python, encapsulados en contenedores Docker. Estos scripts se conectan a la base de datos MySQL transaccional para extraer los registros crudos diaramente off-peak time.
* **Seguridad:** En esta etapa se aplican localmente algoritmos de anonimización para enmascarar datos sensibles.

### 2. Fase de Aterrizaje en el Data Lake (Data Lake Landing)
* **Entorno:** Google Cloud Storage (GCS).
* **Proceso:** Los datos procesados y sanitizados en la fase anterior se transforman al formato Parquet. Posteriormente, se cargan de forma segura en buckets de Google Cloud Storage, estableciendo la capa *Bronze* del Data Lake.

### 3. Fase de Ingesta Serverless y Transformación (ELT)
* **Entorno:** Cloud Run, Eventarc, BigQuery.
* **Proceso de Ingesta:** La llegada de un nuevo archivo Parquet a GCS dispara un evento vía Eventarc, el cual invoca un servicio *serverless* en Cloud Run. En este punto, los datos transicionan a la capa Silver: aquí se realiza la limpieza estructural, el tipado correcto de columnas y el manejo de nulos.
* **Modelado (Transform):** Una vez en BigQuery, se utilizan *Scheduled Queries* para transformar y consolidar la información para analítica. El logro técnico principal de esta fase fue la normalización de la estructura original de más de 120 tablas transaccionales en productos de datos de capa *Gold* listos para su consumo.

### 4. Fase de Capa de Servicio y Analítica (Serving & BI)
* **Entorno:** Data Studio / Looker.
* **Proceso:** BigQuery provee los datos limpios y estructurados a los tableros de control de forma directa.
* **Productos Analíticos Desarrollados:**
  * **Dashboard de Control de Asistencia:** Permite la auditoría de marcas de reloj en rangos de fechas por agente, por área y estado de presentismo.
  * **Dashboard de Gestión de Subsidios, Becas y Programas:** Herramienta interactiva para analizar la distribución del gasto público a nivel provincial, con capacidades de segmentación por departamento y municipio.

---

## Resultados e Impacto en el Negocio

La implementación de esta arquitectura representó la modernización completa del flujo de datos del Ministerio. Los resultados operativos y financieros incluyen:

* **Consolidación de Datos:** Reducción de la complejidad estructural pasando de **120 tablas transaccionales fragmentadas a 2 modelos analíticos**.
* **Automatización Total:** Operación **100% automatizada** del pipeline (desde la extracción local hasta la actualización del dashboard), eliminando los días de consolidación manual de reportes.
* **Eficiencia Presupuestaria:** Se logró desplegar analítica avanzada y escalable con un impacto nulo en el presupuesto público, manteniendo un costo mensual de infraestructura Cloud **inferior a $10 USD**.
