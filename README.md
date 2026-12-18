# 📊 Dashboard de Ventas Olist – Power BI

Dashboard interactivo en **Power BI** sobre el e-commerce brasileño **Olist** (2016–2018): ventas, clientes, logística y satisfacción.

Es el tercer proyecto de mi portfolio de análisis de datos, después de [SQL](https://github.com/jonathanezequiellujan-blip/analisis-ventas-sql) y [Python](https://github.com/jonathanezequiellujan-blip/analisis-ventas-python), con el mismo dataset.

---

## 🖼️ Vista previa

### Página 1 – Resumen ejecutivo
![Resumen ejecutivo](imagenes/01-resumen-ejecutivo.png)

### Página 2 – Logística y satisfacción
![Logística y satisfacción](imagenes/02-logistica-satisfaccion.png)

---

## 🗂️ Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle): unos 100 mil pedidos reales entre 2016 y 2018.

Tablas usadas: `pedidos`, `Items`, `Clientes`, `Productos`, `Categorias`, `pagos` y `reviews`, más una tabla `Calendario` creada en Power BI.

### Modelo de datos
![Modelo de datos](imagenes/03-modelo-datos.png)

---

## 🛠️ Herramientas

- **Power BI Desktop**
- **Power Query** para cargar y transformar los datos
- **DAX** para las medidas
- Modelo **estrella**, con relaciones de varios a uno y la tabla de fechas `Calendario`

---

## 📐 Medidas DAX principales

```DAX
Ventas Totales = SUM(Items[price])

Ticket Promedio = DIVIDE([Ventas Totales], [Total Pedidos])

Clientes Unicos = CALCULATE(DISTINCTCOUNT(Clientes[customer_unique_id]), pedidos)

Dias Entrega Promedio =
AVERAGEX(
    FILTER(pedidos, NOT ISBLANK(pedidos[order_delivered_customer_date])),
    DATEDIFF(pedidos[order_purchase_timestamp], pedidos[order_delivered_customer_date], DAY)
)

Cantidad Reviews = COUNTROWS(reviews)
```

Además: `Total Pedidos`, `Review Promedio`, `% Entregas a Tiempo` y `Costo Envío`.

---

## 📈 Principales hallazgos

**Ventas**
- **R$ 13,59 millones** en ventas, con **99 mil pedidos** y **96 mil clientes únicos**.
- El ticket promedio es de **R$ 136,68**.
- El pico de ventas fue en **noviembre de 2017** (Black Friday).
- Las categorías que más venden son **health_beauty**, **watches_gifts** y **bed_bath_table**.
- **São Paulo (SP)** concentra la mayor parte de las ventas, muy por encima de RJ y MG.

**Logística y satisfacción**
- El **91,9 %** de los pedidos llega a tiempo, en un promedio de **12,5 días**.
- Los estados del norte (**RR, AP, AM**) tardan **más del doble**: entre 26 y 29 días.
- El tiempo de entrega **bajó en 2018**, lo que muestra una mejora logística.
- La review promedio es de **4,09**. Las reviews están **polarizadas**: 57 mil de 5 estrellas y 11 mil de 1 estrella.

---

## 🧩 Desafíos resueltos

- **Relación mal configurada:** al principio casi todas las ventas aparecían como "(En blanco)" en el ranking de categorías. La relación `Productos` → `Categorias` unía el nombre en portugués con el nombre en inglés. Lo corregí en la vista de modelo uniendo `product_category_name` con `product_category_name`.
- **Medida que no respondía a filtros:** `Clientes Unicos` no cambiaba al filtrar por fecha. Lo resolví con `CALCULATE(..., pedidos)`, para contar solo los clientes con pedidos en el período filtrado.

---

## 📁 Estructura del repositorio

```
dashboard-ventas-olist/
├── dashboard-ventas-olist.pbix
├── README.md
└── imagenes/
    ├── 01-resumen-ejecutivo.png
    ├── 02-logistica-satisfaccion.png
    └── 03-modelo-datos.png
```

---

## 👤 Autor

**Jonathan Luján**: Analista de Datos & IT
[LinkedIn](https://www.linkedin.com/in/jonathan-lujan) · [GitHub](https://github.com/jonathanezequiellujan-blip)
