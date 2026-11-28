# Analysis-of-urban-mobility-and-economic-productivity-in-Latin-American-cities

# 🚦 Movilidad Urbana y Productividad Económica en Latinoamérica (2024)

Análisis exploratorio de datos (EDA) desarrollado en Python para evaluar cómo se relaciona la congestión vehicular con la productividad económica en las principales metrópolis de América Latina durante el año 2024, con el objetivo de identificar en qué ciudades resulta prioritario invertir en infraestructura de transporte.

---

## 📋 ¿De qué trata este proyecto?

Este proyecto aborda un problema clave de planificación urbana y asignación de recursos: **¿Existe una relación clara entre la congestión vial y el desarrollo económico (PIB per cápita) en las ciudades latinoamericanas, y qué urbes presentan el mayor desbalance para justificar una inversión prioritaria en transporte?**

Para responderlo, se procesaron, limpiaron y cruzaron dos fuentes de datos reales correspondientes al periodo **2024**, cubriendo **15 ciudades** de **7 países** de la región:
* **TomTom Traffic Index (`tomtom_traffic.csv`):** Métricas de movilidad y congestión en tiempo real e histórico (`jams_delay`, `traffic_index_live`, `jams_length_in_kms`, `jams_count`, `mins_delay` y tiempos de viaje por cada 10 km).
* **OECD Cities (`oecd_city_economy.csv`):** Indicadores económicos y demográficos por ciudad (`city_gdp_capita`, tasa de desempleo `unemployment_pct`, población y calidad del aire `pm_25`).

### 💡 Hallazgos clave del análisis
* **Sin correlación lineal entre PIB y congestión:** Un mayor PIB per cápita no implica necesariamente menor ni mayor congestión vehicular. **Montevideo** registra el mayor PIB per cápita (`$26,176 USD`) con el nivel más bajo de atascos (`50.20` en `jams_delay`), mientras que **Ciudad de México** combina un PIB alto (`$21,111 USD`) con la mayor congestión de la muestra (`2833.06`).
* **Ciudades prioritarias para inversión:**
  * **Bogotá** presenta el desbalance más crítico entre una alta congestión vehicular (`1141.55` en `jams_delay`) y una productividad económica moderada (`$11,442 USD`), posicionándose como prioridad directa para inversión en infraestructura de transporte.
  * **São Paulo** ocupa el segundo lugar en congestión de toda la región (`1729.19`) combinada con una economía sólida (`$14,703 USD`), reflejando el reto de una gran metrópoli industrial con congestión crónica severa.
* **Valores atípicos (Outliers):** En el análisis de distribución (media de tráfico de `629.52`), **Ciudad de México** actúa como un outlier superior extremo en congestión (`2833.06`), mientras que **Santiago** destaca como un caso atípico inverso con un PIB per cápita muy bajo en el registro (`$2,277 USD`) frente a un nivel de congestión considerable (`629.87`), lo que sugiere validar fuentes locales e incorporar variables como densidad poblacional y oferta de transporte público.

---

## 📂 ¿Qué contiene este repositorio?

```text
├── S5_ladb_mobility_economy_project_student.ipynb   # Notebook principal con todo el flujo ETL, EDA y gráficos
├── ladb_mobility_economy_2024_clean.csv             # Dataset final limpio y unificado (2024)
└── README.md                                        # Documentación del proyecto
