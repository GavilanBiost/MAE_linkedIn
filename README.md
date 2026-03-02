# MAE_linkedIn

## Descripción

Este proyecto demuestra el cálculo e interpretación del **MAE (Mean Absolute Error - Error Absoluto Medio)** en R, una métrica fundamental para evaluar la precisión de modelos predictivos.

El MAE mide el promedio de las diferencias absolutas entre los valores reales y las predicciones, proporcionando una medida directa e interpretable del error de predicción.

## 📊 ¿Qué es el MAE?

El MAE es una métrica de evaluación que calcula el promedio de los errores absolutos:

$$MAE = \frac{1}{n}\sum_{i=1}^{n}|y_i - \hat{y}_i|$$

Donde:
- $y_i$ son los valores reales
- $\hat{y}_i$ son las predicciones
- $n$ es el número de observaciones

**Ventajas del MAE:**
- Fácil de interpretar (mismas unidades que los datos)
- Menos sensible a valores atípicos que otras métricas (como RMSE)
- Proporciona una visión directa del error promedio

## 🚀 Contenido del Proyecto

El archivo `MAE_linkedIn.Rmd` incluye:

1. **Datos de ejemplo**: Valores reales vs predicciones
2. **Cálculo manual del MAE**: Paso a paso
3. **Visualización gráfica**: Comparación entre valores reales y predicciones con líneas de error

## 📋 Requisitos

- R (versión 3.6 o superior)
- RStudio (recomendado)
- Paquetes: `knitr` (para renderizar el documento)

## 🔧 Uso

1. Clona este repositorio:
```bash
git clone https://github.com/GavilanBiost/MAE_linkedIn.git
```

2. Abre el archivo `MAE_linkedIn.Rmd` en RStudio

3. Ejecuta el documento completo o los chunks individuales:
   - Para renderizar: Click en "Knit" o `Ctrl+Shift+K`
   - Para ejecutar chunks: `Ctrl+Enter`

## 📈 Ejemplo de Salida

Con los datos de ejemplo incluidos:
- **Valores reales**: 102, 98, 110, 105, 95, 112, 101
- **Predicciones**: 100, 100, 108, 110, 90, 115, 99

El proyecto calcula el MAE y genera una visualización que muestra:
- Línea azul: valores reales
- Línea roja: predicciones
- Líneas grises punteadas: errores individuales

## 👤 Autor

**Jesús F García Gavilán**

Fecha: Marzo 2026

## 📝 Licencia

Este proyecto está disponible como material educativo para la comunidad de LinkedIn.

---

*Proyecto creado con fines educativos para demostrar conceptos de evaluación de modelos predictivos.*