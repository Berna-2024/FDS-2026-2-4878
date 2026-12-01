# TB2 de Fundamentos de Data Science — UPC, Grupo 3

**Universidad Peruana de Ciencias Aplicadas (UPC)**

- **Carrera:** Ciencias de la Computación
- **Curso:** Fundamentos de Data Science
- **Ciclo:** 2026-02
- **Sección:** 4878
- **Docente:** Nérida Isabel Manrique Tunque
- **País analizado:** Estados Unidos

## Objetivo

Analizar los registros históricos de videos en tendencia de YouTube en Estados Unidos mediante la metodología CRISP-DM, con la finalidad de identificar patrones de presencia, alcance e interacción de la audiencia según las categorías y canales. Asimismo, desarrollar y evaluar un modelo de regresión que permita estimar las vistas de los videos en su primera aparición registrada en tendencia, proporcionando información que contribuya a la toma de decisiones de una empresa de marketing digital.

## Dataset

Se utilizó el conjunto de datos [Trending YouTube Video Statistics](https://www.kaggle.com/datasets/datasnaek/youtube-new), publicado por Mitchell J. en Kaggle y modificado para los fines académicos del curso.

- **Periodo analizado:** 14/11/2017 – 14/06/2018.
- **Registros originales:** 40 949.
- **Registros preparados:** 40 899.
- **Variables originales:** 20.
- **Variables después de la preparación:** 32.
- **Videos únicos:** 6 351.
- **Categorías:** 16.

Cada registro representa la aparición de un video en la lista de tendencias en una fecha determinada. Las métricas de vistas, likes, dislikes y comentarios corresponden a valores acumulados al momento de cada registro.

Las variables geográficas fueron simuladas para fines académicos y no representan ubicaciones reales de la audiencia.

## Estructura del repositorio

- `data/raw/`: archivos originales USvideos_cc50_202101.csv y US_category_id.json.
- `data/processed/`: base preparada USvideos_preparado.csv y bitacora_preparacion.csv.
- `code/`: notebook de Python que contiene el desarrollo del análisis y modelado.
- `README.md`: documentación general del proyecto.
- `.gitignore`: configuración para excluir archivos innecesarios del repositorio.

## Integrantes

| Código | Apellidos y nombres | Rol |
|---|---|---|
| U202324035 | Huerta Ramirez, Leonardo | Data Engineer |
| U20241F602 | Gonzales Galan, Bernabe | Data Analyst |
| U20241F798 | Condori Valeriano, Andy Cristian | Data Scientist |
| U202320909 | Palacios Paulino, Matias Alessandro | Business Analyst |

## Metodología y herramientas

El proyecto se desarrolló siguiendo la metodología CRISP-DM, considerando el entendimiento del negocio, entendimiento de los datos, preparación, modelado, evaluación y propuesta de implementación.

## Conclusiones

- Entertainment y Music concentran aproximadamente el 40,1 % de los registros de tendencia, siendo las categorías con mayor presencia durante el periodo analizado.
- Music presenta el mayor volumen acumulado observado de likes y dislikes, mientras que categorías como Pets & Animals y Education destacan por su proporción favorable de reacciones.
- Existe una asociación positiva fuerte entre las vistas y los comentarios, con una correlación de Pearson de 0,8523 en escala logarítmica, aunque esto no implica causalidad.
- ESPN es el canal con mayor frecuencia de aparición, con 202 registros de tendencia.
- El modelo de regresión lineal múltiple obtuvo un R² de 0,1450 y un MAE de 671 239 vistas en el conjunto de prueba. Su utilidad es orientativa y no resulta suficiente para establecer metas exactas de alcance o presupuestos publicitarios.

Los resultados se limitan a los videos registrados en tendencia en Estados Unidos durante el periodo estudiado.

## Licencia de uso

Este proyecto fue desarrollado con fines académicos como parte del curso Fundamentos de Data Science de la Universidad Peruana de Ciencias Aplicadas.

El conjunto de datos original publicado en Kaggle se encuentra bajo la licencia CC0: Public Domain. La redistribución de la versión modificada para el curso está sujeta a las condiciones establecidas por sus responsables.

El código y la documentación son de autoría de los integrantes del Grupo 3.
