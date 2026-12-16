# Dashboard de Recursos Humanos

Proyecto de análisis de datos de Recursos Humanos desarrollado a partir de una base de empleados. El proyecto integra **SQL Server, Excel y Power BI** para explorar los datos, obtener indicadores y construir dashboards orientados al análisis de personal.

## Objetivo

Analizar la información de los empleados para identificar patrones y características relevantes de la organización, principalmente en relación con:

- Distribución del personal por departamento.
- Salarios y salarios promedio.
- Cargos y niveles salariales.
- Formación académica.
- Horas extras y rotación.
- Distribución de empleados por rango de edad.

## Dataset

Para el análisis se utilizó el dataset **IBM HR Analytics Employee Attrition & Performance**, publicado en Kaggle.

| Característica | Detalle |
|---|---|
| Fuente | Kaggle |
| Dataset | IBM HR Analytics Employee Attrition & Performance |
| Registros | 1.470 |
| Columnas | 35 |
| Formato | CSV |
| Archivo utilizado en el proyecto | `Empleados.csv` |

**Fuente de datos:** [IBM HR Analytics Employee Attrition & Performance – Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset).

El archivo original fue incorporado al proyecto con el nombre `Empleados.csv`. La base contiene datos de ejemplo/ficticios y se utiliza con fines educativos y de práctica; no corresponde a registros reales de empleados de una empresa.

## Etapas del análisis

1. **Exploración de datos con SQL Server:** revisé la estructura de la tabla `Empleados` y utilicé consultas SQL para explorar la información y obtener resultados agrupados por departamento, cargo, formación académica, salario, horas extras, rotación y edad.
2. **Análisis y organización en Excel:** trabajé con los resultados para organizar indicadores y construir gráficos que permitieran comparar las distintas dimensiones de Recursos Humanos.
3. **Visualización en Power BI:** desarrollé un dashboard interactivo para reunir los principales indicadores y facilitar la exploración de los resultados.

## Herramientas utilizadas

- **SQL Server:** exploración y análisis de los datos mediante consultas SQL.
- **Microsoft Excel:** construcción de un dashboard con indicadores y gráficos.
- **Power BI:** desarrollo de un dashboard interactivo para visualizar los principales resultados.
- **GitHub:** documentación y publicación del proyecto.

## Análisis SQL

Las consultas SQL se utilizaron como etapa inicial del análisis, permitiendo explorar la información de empleados antes de construir las visualizaciones.

### Consulta principal

La consulta utilizada para visualizar la tabla de empleados es:

```sql
SELECT *
FROM Empleados;
```

<img src="Consultas SQL/Tabla_de_Empleados.png" alt="Tabla de Empleados" width="100%">


Esta consulta permite obtener la información completa de la tabla de empleados y utilizarla como punto de partida para los análisis posteriores.

### Principales análisis realizados

- Cantidad de empleados por departamento.
- Salario promedio por departamento.
- Distribución de empleados según formación académica.
- Salario por cargo.
- Relación entre horas extras y rotación.
- Distribución de empleados por rango de edad.

## KPIs principales

El dashboard presenta los siguientes indicadores:

| Indicador | Resultado |
|---|---:|
| Total de empleados | **1.470** |
| Departamento con mayor cantidad de empleados | **Research & Development** |
| Empleados del departamento principal | **961** |
| Departamento con mayor salario promedio | **Sales** |
| Mayor salario promedio por departamento | **$6.959** |
| Formación académica predominante | **Life Sciences** |
| Empleados con formación predominante | **606** |

## Dashboards

El proyecto cuenta con dos versiones del dashboard: **Excel** y **Power BI**.

### Excel

El dashboard de Excel reúne los principales indicadores y visualizaciones del análisis en una única vista.

Incluye:

- Total de empleados.
- Departamento principal.
- Mayor salario promedio por departamento.
- Formación académica predominante.
- Empleados por departamento.
- Salario promedio por departamento.
- Formación académica.
- Salario por cargo.
- Horas extras vs. rotación.
- Distribución por rango de edad.

<img src="Gráficos Excel/Dashboard_Recursos_Humanos.png" alt="Dashboard Recursos Humanos" width="100%">

<img src="Gráficos Excel/Dashboard_Recursos_Humanos_2.png" alt="Dashboard Recursos Humanos 2" width="100%">



### Power BI

La versión en Power BI presenta los mismos análisis mediante visualizaciones interactivas, facilitando la exploración de los datos y la comparación entre diferentes dimensiones de Recursos Humanos.

![Dashboard de Recursos Humanos en Power BI](dashboard-powerbi.png)

## Visualizaciones

### Empleados por departamento

Compara la cantidad de empleados por departamento. Research & Development es el departamento con mayor cantidad de empleados.

```sql
Select Department,
       COUNT(*) AS Cantidad_Empleados
From Empleados
GROUP BY Department
ORDER BY Cantidad_Empleados DESC;


```
<img src="Consultas SQL/Empleados_por_departamento.png" alt="Empleados por departamento" width="100%">

<img src="Gráficos Excel/Empleados_por_departamento.png" alt="Empleados por departamento" width="100%">



### Salario promedio por departamento

Compara el salario promedio entre los departamentos. **Sales** presenta el mayor salario promedio, con aproximadamente **$6.959**.

```sql
SELECT Department,
       AVG(MonthlyIncome) AS Salario_Promedio
FROM Empleados
GROUP BY Department
ORDER BY Salario_Promedio DESC;
```
<img src="Consultas SQL/Salario_promedio_por_departamento.png" alt="Salario promedio por departamento" width="100%">

<img src="Gráficos Excel/Salario_promedio_por_departamento.png" alt="Salario promedio por departamento" width="100%">



### Formación académica

Muestra la cantidad de empleados según su campo de formación. **Life Sciences** es la formación predominante, con **606 empleados**.

```sql
SELECT EducationField,
       COUNT(*) AS Cantidad_Empleados
FROM Empleados
GROUP BY EducationField
ORDER BY Cantidad_Empleados DESC;
```
<img src="Consultas SQL/Formación_académica.png" alt="Formación académica" width="100%">

<img src="Gráficos Excel/Formación_académica.png" alt="Formación académica" width="100%">



### Horas extras vs. rotación

Compara la realización de horas extras con la rotación de los empleados, permitiendo analizar diferencias en la distribución de empleados según ambas variables.

```sql
SELECT OverTime,
       Attrition,
       COUNT(*) AS Cantidad_Empleados
FROM Empleados
GROUP BY OverTime, Attrition
ORDER BY OverTime, Attrition;
```
<img src="Consultas SQL/Horas_extras_vs_rotación.png" alt="Horas extras vs rotación" width="100%">

<img src="Gráficos Excel/Horas_extras_vs_rotación.png" alt="Horas extras vs rotación" width="100%">



### Salario por cargo

Compara el salario promedio de los diferentes cargos de la organización mediante un gráfico de barras.

```sql
SELECT JobRole,
       AVG(MonthlyIncome) AS Salario_Promedio,
       COUNT(*) AS Cantidad_Empleados
FROM Empleados
GROUP BY JobRole
ORDER BY Salario_Promedio DESC;
```
<img src="Consultas SQL/Salario_por_cargo.png" alt="Salario por cargo" width="100%">

<img src="Gráficos Excel/Salario_por_cargo.png" alt="Salario por cargo" width="100%">



### Distribución por rango de edad

Muestra la cantidad de empleados según los diferentes rangos de edad definidos para el análisis.

```sql
SELECT
    CASE
        WHEN Age BETWEEN 18 AND 25 THEN '18-25'
        WHEN Age BETWEEN 26 AND 35 THEN '26-35'
        WHEN Age BETWEEN 36 AND 45 THEN '36-45'
        ELSE '46+'
    END AS Rango_Edad,
    COUNT(*) AS Cantidad
FROM Empleados
GROUP BY
    CASE
        WHEN Age BETWEEN 18 AND 25 THEN '18-25'
        WHEN Age BETWEEN 26 AND 35 THEN '26-35'
        WHEN Age BETWEEN 36 AND 45 THEN '36-45'
        ELSE '46+'
    END
ORDER BY Rango_Edad;
```
<img src="Consultas SQL/Distribución_por_rango_de_edad.png" alt="Distribución por rango de edad" width="100%">

<img src="Consultas SQL/Distribución_por_rango_de_edad_2.png" alt="Distribución por rango de edad 2" width="100%">

<img src="Gráficos Excel/Distribución_por_rango_de_edad.png" alt="Distribución por rango de edad" width="100%">



## Conclusión general

La dotación de empleados está concentrada principalmente en **Research & Development**, que reúne **961 de los 1.470 empleados**. En cuanto a formación académica, **Life Sciences y Medical** son los campos más frecuentes, con **606 y 464 empleados**, respectivamente. **Sales** presenta el mayor salario promedio entre los departamentos, con aproximadamente **$6.959 mensuales**. La distribución etaria muestra una mayor concentración de empleados entre los **26 y 45 años**.


## Estructura del proyecto

El proyecto reúne el proceso completo de análisis de datos:

**SQL Server → Exploración y consultas → Excel / Power BI → Visualización → Conclusiones**

## Autor

**Mariano Zamora**

Proyecto desarrollado como parte de mi portfolio de **análisis de datos**.
