# Alerta-de-divergencia

# 📉 Alerta de Divergencia Bajista (Precio vs RSI)

## 📌 Descripción

Este proyecto implementa una **detección de divergencia bajista** entre el precio de un activo y su indicador de momentum (RSI).

Una divergencia bajista ocurre cuando:

* 📈 El precio alcanza un **nuevo máximo**
* 📉 Pero el RSI muestra un **máximo menor que el anterior**

Este patrón es utilizado en análisis técnico como una **señal temprana de posible reversión a la baja**.

---

## 🎯 Objetivo

Identificar activos financieros donde existe una discrepancia entre:

* El comportamiento del precio (máximos crecientes)
* El momentum (RSI decreciente)

👉 Esto puede indicar **debilidad en la tendencia alcista**.

---

## 🧠 Lógica de la Solución

La consulta realiza los siguientes pasos:

1. **Unificación de datos**

   * Se combinan precios diarios con indicadores técnicos (RSI)

2. **Identificación de máximos**

   * Se rankean los precios de cierre por activo usando `ROW_NUMBER()`

3. **Selección de máximos relevantes**

   * Máximo actual (rn = 1)
   * Máximo anterior (rn = 2)

4. **Detección de divergencia**

   * El precio actual es mayor al anterior
   * El RSI actual es menor al anterior

---

## ⚙️ Query SQL

```sql
WITH MaximosRSI AS (
    SELECT
        p.ticker_id,
        p.fecha,
        p."close",
        i.rsi_14,
        ROW_NUMBER() OVER (
            PARTITION BY p.ticker_id 
            ORDER BY p."close" DESC, p.fecha DESC
        ) AS rn_close
    FROM
        precios_diarios p
    INNER JOIN
        indicadores_tecnicos i 
        ON p.ticker_id = i.ticker_id 
        AND p.fecha = i.fecha
)

SELECT
    a.ticker_id,
    a.fecha AS fecha_maximo_actual,
    a."close" AS maximo_actual,
    a.rsi_14 AS rsi_actual,
    b.fecha AS fecha_maximo_anterior,
    b."close" AS maximo_anterior,
    b.rsi_14 AS rsi_anterior,
    'Divergencia Bajista Detectada' AS alerta
FROM
    MaximosRSI a
INNER JOIN
    MaximosRSI b 
    ON a.ticker_id = b.ticker_id
WHERE
    a.rn_close = 1
    AND b.rn_close = 2
    AND a."close" > b."close"
    AND a.rsi_14 < b.rsi_14
ORDER BY
    a.ticker_id;
```

---

## 📊 Estructura de Datos

### Tabla: `precios_diarios`

| columna   | descripción              |
| --------- | ------------------------ |
| ticker_id | identificador del activo |
| fecha     | fecha del registro       |
| close     | precio de cierre         |

---

### Tabla: `indicadores_tecnicos`

| columna   | descripción              |
| --------- | ------------------------ |
| ticker_id | identificador del activo |
| fecha     | fecha del indicador      |
| rsi_14    | RSI de 14 períodos       |

---

## 📈 Interpretación del Resultado

El output muestra activos donde:

* Se alcanzó un nuevo máximo de precio
* Pero el momentum (RSI) es más débil que antes

👉 Esto puede interpretarse como:

* pérdida de fuerza en la tendencia
* posible corrección futura
* señal de alerta para traders o sistemas automáticos

---

## ⚠️ Consideraciones

* No todas las divergencias generan una reversión inmediata
* Puede haber falsos positivos
* Se recomienda combinar con otros indicadores

---

## 🚀 Posibles Extensiones

* Detectar divergencias alcistas
* Incorporar múltiples indicadores (MACD, volumen)
* Integrar alertas en tiempo real
* Usar ventanas temporales (en lugar de máximos absolutos)

---

## 🧠 Aplicaciones

* Sistemas de trading algorítmico
* Alertas de riesgo en portfolios
* Análisis técnico automatizado

---

## 🎯 Conclusión

Esta consulta demuestra cómo aplicar lógica analítica avanzada en SQL para detectar patrones relevantes en datos financieros, combinando:

✔ análisis técnico
✔ procesamiento de datos
✔ lógica de negocio

---

## 📬 Contacto

Abierto a oportunidades en Data Science, Quant Analytics e IA aplicada a finanzas.


*****

📉 Detectando señales de debilidad en el mercado con SQL

Estuve trabajando en un caso interesante de análisis técnico:
👉 identificar divergencias entre el precio de un activo y su momentum (RSI).

---

💡 ¿Qué es una divergencia bajista?

Es cuando:

📈 el precio alcanza un nuevo máximo
📉 pero el RSI no lo acompaña (es menor que en el máximo anterior)

👉 Esto puede indicar que la tendencia alcista está perdiendo fuerza.

---

🔍 Lo interesante del ejercicio fue llevar este concepto a datos reales y resolverlo con SQL.

La lógica fue:

* Identificar los máximos de precio por activo
* Comparar el RSI en esos puntos
* Detectar cuándo el precio sube pero el momentum cae

---

⚙️ Resultado:

Un query que permite detectar automáticamente este patrón y generar alertas tipo:

“Divergencia bajista detectada”

---

🧠 Lo más valioso no fue el query en sí, sino el aprendizaje:

* Cómo traducir conceptos financieros a lógica de datos
* Cómo usar SQL para análisis más allá de reporting
* Cómo detectar señales que pueden tener impacto en decisiones

---

📌 Próximo paso:
Llevar esto a un sistema más completo combinando:

* múltiples indicadores
* ventanas temporales
* integración con modelos de ML

---

Si trabajás en data, finanzas o trading algorítmico, me encantaría intercambiar ideas 🙌

#DataAnalytics #SQL #Fintech #Quant #DataScience
