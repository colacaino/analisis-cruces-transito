# Plataforma de análisis de cruces y rutas de tránsito

[![CI](https://github.com/colacaino/analisis-cruces-transito/actions/workflows/ci.yml/badge.svg)](https://github.com/colacaino/analisis-cruces-transito/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.2-150458?logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

Aplicación web en Django para equipos de ingeniería de tránsito. Registra los cruces semaforizados que se revisan en terreno y mide, con datos, si un cambio en la programación de un semáforo mejoró o empeoró el tráfico.

La idea central es simple: se suben dos planillas Excel con tiempos de viaje por ruta (**antes** y **después** del cambio) y la plataforma calcula velocidades, variaciones y percentiles por ruta. Con eso clasifica el resultado y genera un reporte ejecutivo que se puede exportar a PDF o Excel, o compartir con un enlace.

> **Aviso.** Es un proyecto independiente que desarrollé para apoyar el trabajo de un profesional del área. **No es un sistema oficial** de ninguna institución. Las capturas usan **datos ficticios**.

## Capturas

| Dashboard | Registro de cruces |
|---|---|
| ![Dashboard](docs/capturas/dashboard.png) | ![Cruces](docs/capturas/cruces.png) |

| Resultado de un análisis | Detalle y metodología |
|---|---|
| ![Análisis](docs/capturas/analisis.png) | ![Detalle](docs/capturas/analisis-rutas.png) |

## Qué hace

- **Registro de cruces.** Código, intersección, comuna, jornada, estado del semáforo y las modificaciones realizadas, con búsqueda y filtros.
- **Importador de bitácoras Excel.** Detecta los encabezados reales de la planilla de terreno y muestra una vista previa con duplicados, errores y advertencias antes de guardar.
- **Motor de análisis antes/después** (pandas):
  - detecta solas las columnas `timestamp`, `routeName`, `length` y `time`, aunque vengan con otros nombres;
  - filtra por ventana horaria, largo mínimo y número mínimo de observaciones;
  - calcula velocidad, tiempo de viaje, desviación y percentiles (P5–P95) por ruta;
  - clasifica cada ruta como *mejora*, *empeora* o *sin cambio* según un umbral configurable.
- **Reporte ejecutivo.** Nivel de riesgo, rutas críticas, mejores mejoras, alertas de cobertura de datos y una sección que explica cómo se calculó cada número.
- **Exportación** a PDF (ReportLab) y Excel (openpyxl), y **enlaces públicos revocables** con fecha de expiración.
- **Dashboard** con gráficos Plotly.
- **Permisos por rol.** El administrador ve todo; cada usuario ve lo suyo y lo que le compartieron.
- **Operación.** Configuración por variables de entorno, límite de tamaño de archivos, comando de respaldo y despliegue con Docker o Render más PostgreSQL.

## Arquitectura

```mermaid
flowchart LR
    U[Usuario] --> V[Vistas Django<br/>+ plantillas]
    V --> F[Formularios y<br/>validación de Excel]
    F --> E[Motor de análisis<br/>pandas]
    E --> M[(PostgreSQL / SQLite<br/>Cruces · Análisis · Archivos)]
    V --> R[Reportes<br/>PDF · Excel · Plotly]
    V --> S[Enlaces públicos<br/>con token y expiración]
```

| Módulo | Responsabilidad |
|---|---|
| `cruces/analysis_engine.py` | Lectura de planillas, métricas por ruta, clasificación y resumen ejecutivo |
| `cruces/importers.py` | Importación de bitácoras con vista previa y detección de errores |
| `cruces/reporting.py` | Exportación a PDF y Excel |
| `cruces/permissions.py` | Visibilidad por rol y por usuarios con acceso compartido |
| `accounts/` | Usuario personalizado con rol y nombre visible |

## Calidad

- Pruebas automatizadas con el runner de Django para el motor de análisis, el importador, los permisos, los enlaces compartidos y el respaldo.
- Integración continua con GitHub Actions en cada push.

```bash
python manage.py test
```

## Cómo ejecutarlo

```bash
python -m venv .venv
.venv/Scripts/activate        # Windows  (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
cp .env.example .env          # opcional: por defecto usa SQLite
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Luego abre <http://127.0.0.1:8000/>. Para revisar la configuración del entorno usa `python manage.py check_uoct_env`.

Con Docker y PostgreSQL:

```bash
docker compose up --build
```

El despliegue en producción está documentado en [DEPLOYMENT.md](DEPLOYMENT.md) y [RENDER_DEPLOY.md](RENDER_DEPLOY.md).

## Formato de los archivos de rutas

Cada planilla debe tener una fila por observación con estas columnas (se aceptan sinónimos como `ruta`, `largo`, `tiempo` o `fecha`):

| Columna | Descripción |
|---|---|
| `timestamp` | Fecha y hora de la observación |
| `routeName` | Nombre de la ruta |
| `length` | Largo de la ruta en metros |
| `time` | Tiempo de viaje en segundos |

## Autor

**Carlos González Uribe**: [GitHub](https://github.com/colacaino) · [LinkedIn](https://www.linkedin.com/in/carlos-gonz%C3%A1lez-uribe-9b2358251)
