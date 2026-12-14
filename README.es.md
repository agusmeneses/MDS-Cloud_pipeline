<p align="right">
  🇬🇧 <a href="README.md">English</a> · 🇪🇸 <b>Español</b>
</p>

# Documentación del Proyecto de Ingeniería de Datos: Pipeline ELT y Modernización Analítica

> **Aviso de Confidencialidad:** Debido a la naturaleza crítica de los datos procesados en este proyecto no se incluyen codigo, datasets originales ni despliegues de los dashboards.

## Introducción y Problema de Negocio

La infraestructura de datos del Ministerio dependía exclusivamente de una base de datos transaccional MySQL compuesta por más de 130 tablas. Dado que este sistema ya centralizaba operaciones críticas diarias, utilizarlo simultáneamente como motor analítico para la generación de reportes generaba una sobrecarga insostenible que comprometía el rendimiento de toda la operatoria.

Frente a este contexto, se me asignó la responsabilidad de liderar el diseño e implementación de una nueva infraestructura en la nube. Mi misión específica consistió en desarrollar una solución automatizada que habilitara la auditoría y visualización de la información en tiempo real, garantizando de forma estricta la privacidad de los datos sensibles del Ministerio.

Para lograr este objetivo, tuve que hacer frente a tres desafíos fundamentales:

1. **Fragmentación y Complejidad Estructural:** Al estar las más de 130 tablas diseñadas puramente para el registro de transacciones, la información se encontraba en "silos". Esto hacía que la lógica para realizar cruces de datos fuera extremadamente compleja.
2. **Seguridad y Cumplimiento Legal:** Existía la necesidad legal y estricta de anonimizar y enmascarar datos personales de beneficiarios y empleados antes de que cualquier registro tocara la infraestructura en la nube.
3. **Latencia en Reportes:** La consolidación de métricas y reportes, por ejemplo de control de asistencia, se hacían de forma manual y tomaban días en ejecutarse.

---

## Arquitectura de la Solución

Se diseñó e implementó una arquitectura ELT (Extract, Load, Transform) Medallion. El flujo comienza con procesamiento local para garantizar la seguridad de los datos, seguido del entorno en la nube de Google Cloud Platform (GCP) para la ingesta, almacenamiento y modelado analítico.

<p align="center">
  <img src="images/arquitectura_elt_ministerio.png" alt="Diagrama de Arquitectura ELT: MySQL a BigQuery" width="90%">
  <br>
  <em>Diagrama de Arquitectura: Flujo de datos desde la extracción local hasta la visualización en Data Studio.</em>
</p>

---

## Fases del Pipeline de Datos

### Fase de Extracción Local y Enmascaramiento (Ingestion & Masking)
* **Entorno:** Linux, Python, Pandas, Docker.
* **Proceso:** Se programó una orquestación en Python de ejecución diaria (off-peak time). El flujo consiste en conectar vía SSH al servidor Linux de la base de datos MySQL, levantar un contenedor Docker que actúa como área de staging, y ejecutar transformaciones de datos utilizando Pandas antes de subir al entorno cloud.
* **Seguridad:** Estas transformaciones aplican algoritmos de anonimización localmente para enmascarar los datos sensibles, garantizando que ninguna información confidencial abandone la red del Ministerio.

### Fase de Aterrizaje en el Data Lake (Data Lake Landing)
* **Entorno:** Google Cloud Storage (GCS).
* **Proceso:** En este punto, los datos transicionan a la capa Silver: aquí se realiza la limpieza estructural, el tipado correcto de columnas y el manejo de nulos. Los datos procesados se transforman al formato Parquet. Posteriormente, se cargan de forma segura en buckets de Google Cloud Storage.

### 3. Fase de Ingesta Serverless y Transformación (ELT)
* **Entorno:** Cloud Run, Eventarc, BigQuery.
* **Proceso de Ingesta:** La llegada de un nuevo archivo Parquet a GCS dispara un evento vía Eventarc, el cual invoca un servicio de Cloud Run que deja los datos listos en Big Query.
* **Modelado (Transform):** Una vez en BigQuery, se utilizan *Scheduled Queries* para transformar y consolidar la información para analítica. El logro técnico principal de esta fase fue la normalización de la estructura original de más de 130 tablas transaccionales en productos de datos de capa *Gold* listos para su consumo.

### 4. Fase de Capa de Servicio y Analítica (Serving & BI)
* **Entorno:** Data Studio / Looker.
* **Proceso:** BigQuery provee los datos limpios y estructurados a los dashboards de control de forma directa.
* **Productos Analíticos Desarrollados:**
  * **Dashboard de Control de Asistencia:** Permite la auditoría de marcas de reloj en rangos de fechas por agente, por área y estado de presentismo.
  * **Dashboard de Gestión de Subsidios, Becas y Programas:** Herramienta interactiva para analizar la distribución del gasto público a nivel provincial, con capacidades de segmentación por departamento y municipio.

---

## Resultados e Impacto en el Negocio

La implementación de esta arquitectura representó la modernización completa del flujo de datos del Ministerio. Los resultados operativos y financieros incluyen:

* **Consolidación de Datos:** Reducción de la complejidad estructural pasando de **130 tablas transaccionales fragmentadas a modelos analíticos listos para su consumo**.
* **Automatización Total:** Operación **100% automatizada** del pipeline (desde la extracción local hasta la actualización del dashboard), eliminando los días de consolidación manual de reportes.
* **Eficiencia Presupuestaria:** Se logró desplegar analítica avanzada y escalable con un impacto nulo en el presupuesto público, manteniendo un costo mensual de infraestructura Cloud **inferior a $10 USD**.
