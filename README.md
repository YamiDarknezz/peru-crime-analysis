# Análisis de Criminalidad Denunciada y Percepción Ciudadana en Perú (2019-2023)

## 📋 Descripción del Proyecto

Este proyecto realiza un análisis exploratorio integral de la criminalidad denunciada y la percepción ciudadana sobre la Policía Nacional del Perú (PNP) durante el período 2019-2023. Utilizando datos abiertos oficiales del Gobierno del Perú, se integran tres fuentes de datos principales para identificar patrones territoriales, tendencias temporales y correlaciones entre delitos registrados y confianza institucional.

El análisis busca responder preguntas clave sobre cómo se distribuye la criminalidad en el territorio nacional, qué regiones presentan desajustes entre la realidad delictiva y la percepción ciudadana, y cómo evolucionaron estas dimensiones durante eventos coyunturales como la pandemia de COVID-19.

## 🎯 Objetivos

### Objetivo General

Analizar la distribución de delitos denunciados en el Perú (2019-2023) y su relación con la percepción ciudadana de confianza en la PNP a partir de datos abiertos oficiales, utilizando técnicas de análisis exploratorio de datos.

### Objetivos Específicos

- Identificar departamentos con mayor y menor cantidad de delitos denunciados
- Determinar regiones con niveles más altos y bajos de confianza ciudadana en la PNP
- Explorar correlaciones entre delitos denunciados y nivel de confianza
- Visualizar tendencias anuales y detectar zonas críticas de riesgo
- Analizar casos especiales (ej: Lima) y su evolución temporal
- Comprender desconexiones entre criminalidad registrada y percepción ciudadana

## 📊 Principales Hallazgos

- **Concentración delictiva**: Lima concentra más de 3.2 millones de delitos denunciados (2019-2023), significativamente mayor que otros departamentos
- **Correlación débil**: La correlación entre delitos denunciados y confianza en la PNP es muy débil (Pearson ≈ 0.13, Spearman ≈ 0.08) y no estadísticamente significativa
- **Desajustes territorio-percepción**: Regiones como Puno tienen baja criminalidad pero la confianza más baja (~7%), mientras que Lima mantiene confianza relativa (~25%) pese a alta criminalidad
- **Impacto pandemia**: En 2020, los delitos cayeron 36% y la confianza alcanzó su pico (26.6%), sugiriendo factores contextuales coyunturales
- **Patrón nacional consistente**: Delitos "contra la vida/cuerpo y salud" y delitos patrimoniales dominan en todos los departamentos

## 📁 Estructura del Proyecto

```
peru-crime-analysis/
├── README.md                          # Este archivo
├── data_sources.txt                   # Referencias y fuentes de datos
├── datasets/                          # Datos abiertos descargados
│   ├── DATASET_Victimización...csv    # Encuestas de percepción ciudadana
│   ├── delitos denunciados 2019.csv   # Delitos denunciados 2019
│   ├── delitos denunciados 2020.csv   # Delitos denunciados 2020
│   ├── delitos denunciados 2021.csv   # Delitos denunciados 2021
│   ├── delitos denunciados 2022.csv   # Delitos denunciados 2022
│   ├── delitos-denunciados-2023.csv   # Delitos denunciados 2023
│   └── TB_UBIGEOS.csv                 # Datos geográficos y administrativos
└── notebooks/
    └── crime_analysis.ipynb           # Notebook principal con análisis completo
```

## 🔧 Tecnologías Utilizadas

- **Apache Spark (PySpark)**: Procesamiento distribuido y limpieza de grandes volúmenes de datos
- **Pandas**: Análisis exploratorio estructurado y manipulación de datos
- **Seaborn & Matplotlib**: Visualización de datos e identificación de patrones
- **Jupyter Notebook**: Entorno interactivo para análisis reproducible
- **Python 3.x**: Lenguaje de programación principal
- **SciPy**: Cálculos estadísticos (correlación de Pearson y Spearman)

## 📦 Requisitos

### Dependencias principales

```
pyspark>=3.0.0
pandas>=1.3.0
seaborn>=0.11.0
matplotlib>=3.4.0
scipy>=1.7.0
jupyter>=1.0.0
```

### Instalación

1. Clonar el repositorio:

```bash
git clone https://github.com/tu-usuario/peru-crime-analysis.git
cd peru-crime-analysis
```

2. Crear un entorno virtual (recomendado):

```bash
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
```

3. Instalar dependencias:

```bash
pip install -r requirements.txt
```

4. Ejecutar Jupyter Notebook:

```bash
jupyter notebook notebooks/crime_analysis.ipynb
```

## 🔍 Metodología

### Proceso ETL (Extract, Transform, Load)

1. **Ingesta de datos**: Lectura de 5 archivos CSV con datos de delitos (2019-2023) y 1 archivo de percepción ciudadana
2. **Limpieza**: Manejo de valores nulos, detección de duplicados, corrección de tipos de datos
3. **Normalización**: Estandarización de nombres de departamentos y fechas para integración
4. **Detección de outliers**: Aplicación del método IQR (Rango Intercuartílico) con justificación contextual
5. **Agregación**: Consolidación por año y departamento
6. **Análisis**: Cálculo de estadísticas descriptivas y correlaciones
7. **Visualización**: Generación de gráficos explicativos

### Técnicas Estadísticas

- **Estadísticas descriptivas**: Media, mediana, desviación estándar, percentiles
- **Correlación de Pearson**: Relación lineal entre variables
- **Correlación de Spearman**: Relación monótona (rangos)
- **Segmentación territorial**: Análisis por departamento y región
- **Análisis temporal**: Identificación de tendencias por año

## 📈 Visualizaciones Principales

- Series temporales de delitos y confianza (2019-2023)
- Gráficos de barras con top 10 departamentos (delitos y confianza)
- Scatter plots de correlación entre variables
- Box plots de distribuciones por departamento
- Facet grids con análisis por año

## 🔐 Licencia

Este proyecto está licenciado bajo la **Licencia Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**.

### Términos principales:

- ✅ **Permitido**: Compartir, adaptar y reutilizar el análisis con atribución
- ✅ **Permitido**: Uso comercial y modificaciones
- ⚠️ **Requerido**: Dar crédito al autor original (Erick [Tu apellido si lo deseas])
- ⚠️ **Requerido**: Indicar cambios realizados

Para más detalles, consulta: https://creativecommons.org/licenses/by/4.0/deed.es

## 📚 Fuentes de Datos

Todos los datos utilizados son **datos abiertos oficiales** del Gobierno del Perú:

- **Delitos denunciados**: Ministerio Público - Observatorio de Criminalidad
- **Percepción ciudadana**: INEI - Encuestas de Victimización y Confianza en la PNP
- **Datos geográficos**: INEI - Ubicaciones Geográficas (Ubigeo)

Portal: https://datosabiertos.gob.pe/

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para cambios significativos, por favor:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## ⚖️ Limitaciones y Consideraciones

- **Subregistro**: Los datos solo incluyen delitos denunciados oficialmente; existe subregistro especialmente en zonas rurales
- **Percepción vs. Realidad**: La confianza ciudadana está influida por múltiples factores no reflejados en los datos (crisis políticas, hechos de alto impacto, campañas mediáticas)
- **Correlación ≠ Causalidad**: Las correlaciones identificadas no implican relaciones causales directas
- **Contexto temporal**: El período incluye la pandemia de COVID-19, que afectó significativamente ambas variables

## 👤 Autor

**Erick Plasencia** - Análisis exploratorio de datos para políticas públicas de seguridad ciudadana

## 📞 Contacto y Soporte

Para preguntas, sugerencias o reportes sobre el análisis:

- 📧 Email: erick.plasencia54@gmail.com
- 🐙 GitHub: [YamiDarknezz](https://github.com/YamiDarknezz)

## 🔗 Referencias Académicas

El proyecto se basa en literatura sobre:

- Análisis de big data en seguridad ciudadana (Fernández-Osorio et al., 2024)
- Relación entre victimización y confianza institucional (Hernández-Breña et al., 2022)
- Desigualdades territoriales en criminalidad (López, 2014; Soto & Gutiérrez, 2023)

---

**Última actualización**: Octubre 2025  
**Estado**: Análisis completado y documentado
