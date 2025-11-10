# Informe Final — Desempeño Alura Store

## Objetivo
Identificar la tienda con menor desempeño para venderla e invertir en un nuevo negocio.

## Métricas Clave por Tienda

- **tienda_1**: ingresos $1,150,880,400.00, calificación promedio NaN, envío promedio NaN, ventas 2359.
- **tienda_2**: ingresos $1,116,343,500.00, calificación promedio NaN, envío promedio NaN, ventas 2359.
- **tienda_3**: ingresos $1,098,019,600.00, calificación promedio NaN, envío promedio NaN, ventas 2359.
- **tienda_4**: ingresos $1,038,375,700.00, calificación promedio NaN, envío promedio NaN, ventas 2358.

## Ranking (Score Compuesto)

- tienda_1: score 1.00 (r_ingreso=1, r_calif=1, r_envio=1)
- tienda_2: score 1.33 (r_ingreso=2, r_calif=1, r_envio=1)
- tienda_3: score 1.67 (r_ingreso=3, r_calif=1, r_envio=1)
- tienda_4: score 2.00 (r_ingreso=4, r_calif=1, r_envio=1)

## Recomendación

Con base en los datos y el score compuesto, la tienda con **peor desempeño** es **tienda_4**; se recomienda considerarla para la venta.

### Justificación

- El score compuesto penaliza bajo ingreso y baja calificación, y penaliza costos de envío más altos.
- La tienda identificada presenta un balance desfavorable en estas dimensiones frente a las demás.

## Consideraciones Adicionales

- Analizar tendencias temporales (¿mejora o empeora?).
- Verificar costos fijos/márgenes por categoría.
- Evaluar elasticidad precio/envío y canibalización entre tiendas.
- Revisar mix de categorías y rotación de inventario.
