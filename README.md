# Análisis de clientes de ConnectaTel

Análisis del uso de llamadas y mensajes de 4.000 clientes de ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia. El objetivo es identificar patrones de uso, detectar comportamientos atípicos y segmentar a los clientes para mejorar la oferta de planes.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/reyesgiovani310784-dot/connectatel-analysis/blob/main/notebooks/connectatel_analysis.ipynb)

> Proyecto del bootcamp de Data Analyst de TripleTen. La empresa y los datos son un caso de estudio del curso.

## Preguntas de negocio

- ¿Qué segmentos de clientes usan más o menos el servicio?
- ¿Qué clientes tienen un uso atípico?
- ¿Cómo cambia el uso según la edad y el plan contratado?
- ¿Qué mejoras se pueden proponer en los planes?

## Datos

| Archivo | Contenido | Tamaño |
|---|---|---|
| `plans.csv` | Precio y beneficios de cada plan | 2 planes |
| `users_latam.csv` | Edad, ciudad, fecha de registro, plan y fecha de salida | 4.000 clientes |
| `usage.csv` | Llamadas y mensajes registrados en 2024 | 40.000 registros |

## Etapas del análisis

1. Carga y exploración de las tres tablas.
2. Identificación de nulos, valores inválidos y fechas imposibles.
3. Limpieza de los datos.
4. Resumen del uso por cliente y unión con sus datos.
5. Histogramas, boxplots y detección de outliers con el método IQR.
6. Segmentación por nivel de uso y por edad.
7. Conclusiones y recomendaciones para el negocio.

## Problemas corregidos en los datos

| Problema | Tratamiento |
|---|---|
| 55 clientes (1,4 %) con edad -999 | Se reemplazó por la mediana, 48 años |
| 96 clientes (2,4 %) con ciudad `?` | Se marcaron como nulos |
| 40 clientes (1 %) registrados en 2026, fuera del periodo | Se marcó la fecha como nula |

## Hallazgos

1. **La edad no explica el uso.** Jóvenes, adultos y adultos mayores promedian unos 5,5 mensajes, 4,5 llamadas y entre 23 y 24 minutos.
2. **Premium y Basico se usan casi igual.** Premium cuesta 25 USD y Basico 12 USD, pero sus clientes hablan 24,1 y 22,9 minutos en promedio, y envían 5,5 mensajes en ambos casos.
3. **La mayoría es de uso medio.** Son 2.943 clientes (73,6 %), frente a 779 de bajo uso (19,5 %) y 278 de alto uso (7 %).
4. **Hay 109 clientes con minutos atípicos** (más de 61,9). Se mantuvieron en el análisis porque un uso alto es posible.

## Recomendaciones

- Segmentar las ofertas por nivel de uso y no por edad.
- Ofrecer un plan más económico a los 779 clientes de bajo uso.
- Diseñar beneficios para retener a los 278 clientes de alto uso.
- Analizar el consumo de datos (GB) antes de modificar el plan Premium, porque podría ser la razón por la que lo eligen.

## Limitaciones

- La información no incluye el consumo de GB de cada cliente.
- Hay 16 mensajes registrados con una duración de 120 minutos, un posible error que aumenta los minutos de algunos clientes.

## Estructura del repositorio

```
connectatel-analysis/
├── README.md                        Descripción del proyecto
└── notebooks/
    └── connectatel_analysis.ipynb   Análisis completo
```

## Cómo reproducir el análisis

1. Abre el notebook con el botón **Open in Colab** del inicio. El código, los gráficos y los resultados se ven sin ejecutar nada.
2. Para ejecutarlo necesitas los tres archivos del curso: `plans.csv`, `users_latam.csv` y `usage.csv`.
3. Súbelos a Colab y cambia las rutas `/datasets/...` por la ubicación de tus archivos.
4. Ejecuta las celdas en orden.

## Herramientas

Python, pandas, NumPy, Matplotlib, Seaborn y Jupyter Notebook.

## Autor

**Giovanni Reyes**, Data Analyst en formación
