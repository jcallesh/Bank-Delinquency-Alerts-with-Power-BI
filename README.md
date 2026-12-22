# Bank-Delinquency-Alerts-with-Power-BI

Cada mes, ¿qué carteras de los bancos grandes de Chile se deterioran más que el sistema y conviene revisar? Este tablero de Power BI responde con la mora de 90 días o más que publica la [CMF](https://www.cmfchile.cl/portal/estadisticas/626/w4-propertyvalue-28914.html), en 58 archivos de Excel entre enero de 2022 y octubre de 2026.

![Tablero](dashboard.png)

El indicador (KRI) es cuánto cambió la mora de una cartera en 12 meses, menos lo que cambió la del sistema en la misma cartera. Así se descuenta el ciclo que afecta a todos los bancos.

| Color | Regla |
|---|---|
| Rojo | KRI sobre 0,56 puntos porcentuales, el percentil 95 de 2023 a 2025 |
| Amarillo | KRI sobre 0,23, el percentil 80 del mismo período |
| Verde | KRI hasta 0,23 |
| Gris | Las colocaciones del banco cambiaron más de 60% en 12 meses, por ejemplo por una fusión, y la variación no es comparable |

Solo entran los bancos con al menos 1% de las colocaciones del mes, porque en una cartera chica la mora salta mucho. Los umbrales quedan fijos y 2026 se evalúa con ellos.

En octubre de 2026 hay 3 alertas rojas y 3 amarillas entre 32 carteras evaluadas, y otras 8 están en gris. Durante 2026 hubo entre 1 y 5 rojas por mes. Una de las rojas de octubre todavía tiene menos mora que el sistema, y aparece porque el KRI mide el cambio y no el nivel.

## Cómo está hecho

Power Query combina los archivos de `data/`, saca el mes del título de cada uno y deja una fila por banco, mes y cartera. Ahí también se calculan el KRI y las reglas de tamaño. El modelo es una estrella con una tabla de hechos y las dimensiones de fecha, banco y cartera. Los umbrales, el color y el conteo de alertas son medidas en DAX.

Como control, la suma de la mora en pesos de los bancos se compara cada mes con la del sistema. Calza en 57 de los 58 meses. La excepción es julio de 2023, que la CMF publicó sin los datos del sistema, así que ese mes y julio de 2024 quedan sin KRI.

## Cómo usarlo

Abre `alertas_mora.pbix` en Power BI Desktop, elige un mes y haz clic en una celda de la tabla para ver su serie contra la del sistema.

Para agregar un mes, copia el Excel de la CMF en `data/` y actualiza. En otro computador hay que cambiar primero la ruta de la carpeta, en la configuración de origen de datos. La minuta de la página es un texto fijo de octubre de 2026 y se escribe a mano.
