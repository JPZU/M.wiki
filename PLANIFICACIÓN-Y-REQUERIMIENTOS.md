## **Definir el objetivo del proyecto:**
El proyecto busca sistematizar: facturación, inventarios, cuadres de caja, recibos de caja, notas crédito, ventas por vendedor, ventas a crédito, integración con el CRM de SIIGO NUBE. 

La audiencia es una ferretería enfocada en el sector del mueble y la madera.



## **Especificar los requerimientos funcionales:** 
**FR1: VENDER:**
1. Se debe crear una FACTURA, contiene:

* **Datos del cliente** :(Identificación, nombre completo, número de contacto, correo electrónico).
* **Agregar productos** :(Foto, referencia, nombre del producto, cantidad disponible, precio unitario, precio al por mayor, impuesto).
* **Impuestos de la factura** :(IVA, RTE fuente, ReteICA) / **_Pendiente por SARA_**
* **Estado de la venta** :(Cotización, pendiente por facturar) - _Hay una ventana aparte que muestra los pendientes_ 
* **Enviar compra a SIIGO** :(SI/NO)
* **Medios de pago** :(Transferencia, efectivo, crédito).
* **TOTAL DE VENTA** :( + Subtotal, - Total descuento, + Total IVA, - Otros impuestos, TOTAL).

**Quién puede realizar una factura?**
* Vendedor
* Administrador
* Cajero
* Super admin

**FR2: CREAR PRODUCTOS:**
* Código
* Referencia (obligatorio)
* Nombre del producto (obligatorio)
* Descripción 
* Precio unitario (obligatorio)
* Precio unitario por mayor
* Precio costo inventario (obligatorio)
* Tipo producto (producto, servicio)
* Impuesto


**FR3: AGREGAR FACTURAS DE COMPRA:**
* **Agregar proveedor** (NIT, nombre, dirección, email).
* **Agregar producto** (Referencia, nombre producto, costo unitario, precio venta, impuesto, cantidad, cantidad devolución, subtotal, total).
* **Prefijo de compra** (Por ejemplo: FC, FGB...).
* **Enviar compra a SIIGO** (SI/NO).
* **Impuestos** (ReteIVA, ReteFUENTE, ReteICA...).
* **Forma de pago:** (Efectivo (fecha de compra), crédito (fecha de pago + fecha de compra).
* **Totales.**


**Quién puede ingresar una factura?**
* Vendedor
* Administrador
* Cajero
* Super admin

**FR4: CRÉDITOS**
* Cliente
* Saldo crédito actual

**Quién puede ingresar a créditos?**
* Administrador
* Super admin

**FR5: RECIBOS DE CAJA**
* Buscar cliente 
* Agregar recibo de caja (cliente, fecha recibo de caja, valor recibo, forma de pago, observación).
* Se despliega un historial donde sale los nombres de los clientes saldo actual de cada uno.


**Quién puede ingresar a recibos de caja?**
* Administrador
* Super admin


**FR6: PRÉSTAMOS ENTRE LOCALES**
* Fecha (préstamo realizado)
* Tienda (préstamo realizado)
* Usuario (préstamo realizado)
* Valor total (préstamo realizado)

_Se realizan dos ventanas, una para préstamos realizados a otros puntos y otra a préstamos realizados para este punto._ 

**Quién puede ingresar a recibos de caja?**
* Vendedor
* Cajero
* Administrador
* Super admin

**FR7: CIERRE MES**
* Ventas SIIGO (se despliega el total y aparte el IVA)
* Ventas remisión (se despliega el total y aparte el IVA)
* Total de ventas (suma VENTAS SIIGO + VENTAS REMISIÓN).

* Ventas por medio de pago
* Ingresos _(verificar con Juan Pablo)_
* Egresos _(verificar con Juan Pablo)_
* Total pago proveedores _(verificar con Juan Pablo)_


**Quién puede ingresar a CIERRE MES?**
* Super admin

**FR8: MARGEN DE UTILIDAD**
Contiene gráficos y tablas en donde se pone:
* Nombre grupo
* Cantidad
* Total venta
* Costo promedio
* Total utilidad 
* Margen de utilidad

_Estos datos se pueden exportar a EXCEL_

**FR9: REPORTE TOTAL DE VENTAS POR VENDEDOR**
* Fecha inicial
* Fecha final
* Nombre vendedor 
* Cantidad de ventas
* Total de ventas

_Este reporte debe quedar diario en los cuadres de caja y acumulado al mes_

**Quién puede ingresar a VENTAS POR VENDEDOR?**
* Super admin

**FR10: CUADRE DE CAJA**
* Total día.
* Total ventas.
* Total efectivo (Efectivo facturado, efectivo remisión).
* Formas de pago (cantidad de ventas por transferencia y efectivo).
* Total ventas por vendedor.

**Quién puede ingresar a VENTAS POR VENDEDOR?**
* Cajero (con restricción, no puede ver total de ventas por vendedor).
* Super admin


Lista de funciones y características que debe tener la aplicación (por ejemplo, login, dashboard, CRUD, etc.).


## DASHBOARD
Debe incluir: 
* Fecha inicial
* Fecha final
* Total ventas por rango de fecha
* Total pedidos por rango de fecha 
* Total de productos vendidos por rango de fecha
Aquí se realizan tablas para ver estadísticas.

**Quién puede ingresar?**
* Super admin


**Especificar los requerimientos no funcionales:**  Rendimiento, escalabilidad, seguridad, etc.