# Diseño e Implementación de un Data Warehouse para ComicPlatform 📚📊

**Universidad del Valle (Univalle) - Sede La Paz** **Carrera:** Ingeniería de Sistemas (5to Semestre)  
**Asignatura:** Data Warehouse  

## 👥 Equipo de Desarrollo: The Query Squad
* Miguel Sebastian Mamani Huaycho
* Jeysi Mishel Sinani Quispe

---

## 📝 Descripción del Proyecto
Este repositorio contiene el código fuente y la arquitectura de una solución integral de Inteligencia de Negocios (BI) para "ComicPlatform", una plataforma ficticia de lectura de cómics digitales y manhwas. 

El proyecto abarca el ciclo de vida completo de los datos: desde la creación de una base de datos transaccional normalizada (OLTP), pasando por el diseño de un modelo dimensional en estrella (OLAP), hasta la implementación de flujos ETL y la visualización de indicadores clave de rendimiento (KPIs).

## 🛠️ Stack Tecnológico
* **Motor de Base de Datos:** Microsoft SQL Server (T-SQL)
* **Procesos ETL:** SQL Server Integration Services (SSIS) / Visual Studio
* **Visualización y Analítica:** Power BI Desktop

## 🏗️ Arquitectura de la Solución
1. **Fase OLTP (Transaccional):** Base de datos `ComicPlatform_OLTP` diseñada en 3FN para registrar usuarios, catálogo de obras, compras con dinero real y consumo de monedas virtuales.
2. **Fase OLAP (Data Warehouse):** Base de datos `ComicPlatform_DWH` estructurada bajo la metodología Kimball con dimensiones conformadas (`Dim_Tiempo`, `Dim_Usuario`, `Dim_Obra`) y una tabla de hechos (`Fact_Consumo_Lecturas`).
3. **Flujo ETL:** Paquetes `.dtsx` que realizan la extracción, limpieza (ej. concatenación de nombres, manejo de nulos), búsqueda de Surrogate Keys (Lookups) y carga estructurada asegurando la integridad referencial.
4. **Dashboard:** Panel interactivo en Power BI enfocado en el análisis de rentabilidad por género, consumo geográfico y tendencias de lectura temporal.

## 📂 Estructura del Repositorio
* Los scripts de creación de bases de datos (Transaccional y DWH) y la generación de datos de prueba se encuentran en formato `.sql`.
* El proyecto de extracción, transformación y carga se encuentra empaquetado en la solución de Integration Services (`.sln` / `.dtproj` / `.dtsx`).
* *Nota: Las carpetas temporales y de compilación de Visual Studio (`bin/`, `obj/`, etc.) han sido excluidas mediante `.gitignore` para mantener el repositorio limpio.*
