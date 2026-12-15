# FireGuard 360 — Predicción de Incendios Forestales

Sistema integral de ciencia de datos, bases de datos relacionales/NoSQL y aprendizaje automático para la predicción y monitoreo de incendios forestales en Ecuador. Combina datos climáticos diarios, focos de calor satelitales (MODIS/FIRMS) e índices de vegetación (NDVI), almacenamiento en **SQL Server** y **MongoDB**, modelos de clasificación (**Scikit-learn**, **XGBoost**) y un dashboard geoespacial interactivo en **Streamlit**.

## Características principales

- **Arquitectura híbrida de datos:** Scripts SQL completos para creación de base de datos, índices, vistas, triggers de auditoría, roles/permisos y respaldos (`sql/`), complementados con integración **MongoDB** (`pymongo`).
- **Pipeline ETL y ML:** Notebooks y scripts para carga de datos, análisis exploratorio (EDA), clustering y entrenamiento de modelos supervisados (`modelo_incendios.pkl`).
- **Visualización geoespacial interactiva:** Dashboard en **Streamlit** (`app_v2.py`) con mapas de calor (`Folium` / `HeatMap`), gráficos dinámicos (`Plotly`) y métricas de evaluación (curva ROC, importancia de variables, silueta y codo).

## Stack tecnológico

- **Lenguaje:** Python 3.10+
- **Machine Learning y Datos:** Scikit-learn, XGBoost, Pandas, NumPy, Joblib
- **Bases de Datos:** SQL Server (`pyodbc`, `SQLAlchemy`), MongoDB (`pymongo`)
- **Frontend y Visualización:** Streamlit, Streamlit-Folium, Folium, Plotly, Matplotlib, Seaborn

## Estructura del proyecto

```text
FireGuard_360_BD/
├── data/                       # Datasets climáticos, MODIS y NDVI (.csv)
├── graficas/                   # Gráficas de evaluación (ROC, silueta, codo, features)
├── notebooks/                  # Notebooks de ETL, EDA y entrenamiento ML
├── scripts/                    # Scripts de carga SQL y pipeline ML
├── sql/                        # Scripts DDL/DCL/DRP (tablas, índices, triggers, roles)
├── app_v2.py                   # Aplicación principal en Streamlit
├── modelo_incendios.pkl        # Modelo entrenado serializado
└── requirements.txt            # Dependencias del proyecto
```

## Capturas de pantalla

<img width="540" height="499" alt="image" src="https://github.com/user-attachments/assets/6e5c212d-a7a9-47a1-82f1-60690883975b" />
<img width="705" height="376" alt="image" src="https://github.com/user-attachments/assets/404d3c8b-048e-4189-ad45-53b663c7e384" />
<img width="658" height="367" alt="image" src="https://github.com/user-attachments/assets/695b2329-17ee-4ac9-b515-db815201316b" />
<img width="662" height="394" alt="image" src="https://github.com/user-attachments/assets/ae67a0f3-efe3-46dc-b9e8-3bd5a343b768" />
<img width="595" height="483" alt="image" src="https://github.com/user-attachments/assets/dfec7702-54b6-44f1-972e-391299abe1ea" />
<img width="706" height="579" alt="image" src="https://github.com/user-attachments/assets/417f7ffc-0710-476e-a361-eee7c10ab61f" />






## Instalación y ejecución local

1. **Clonar el repositorio y acceder al directorio:**
```bash
git clone https://github.com/Ordones18/FireGuard_360_BD.git
cd FireGuard_360_BD
```

2. **Crear y activar un entorno virtual:**
```bash
python -m venv .venv
# En Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# En Linux / macOS:
source .venv/bin/activate
```

3. **Instalar dependencias:**
```bash
pip install -r requirements.txt
```

4. **Ejecutar la aplicación en Streamlit:**
```bash
streamlit run app_v2.py
```

## Autor

**Luis Gonzalo Ordoñez Yaguana** — Ciencia de Datos e IA (UNACH) | [LinkedIn](https://www.linkedin.com/in/luisordonez25) | [GitHub](https://github.com/Ordones18)
