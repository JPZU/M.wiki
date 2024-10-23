## **Definir el objetivo del proyecto:**
El proyecto busca sistematizar: facturación, inventarios, cuadres de caja, recibos de caja, notas crédito, ventas por vendedor, ventas a crédito, integración con el CRM de SIIGO NUBE. 

La audiencia es una ferretería enfocada en el sector del mueble y la madera.



## **Especificar los requerimientos funcionales:** 
**FR1: VENDER:**
1. Se debe crear una FACTURA, contiene:

* **Datos del cliente** :(Identificación, nombre completo, número de contacto, correo electrónico).
* **Agregar productos** :(Foto, referencia, nombre del producto, cantidad disponible, precio unitario, precio al por mayor, impuesto).
* **Impuestos de la factura** :(IVA, RTE fuente, ReteICA) / **_Pendiente por SARA_**
* **Estado de la venta** :(Cotización, pendiente por facturar).
* **Enviar compra a SIIGO** :(SI/NO)
* **Medios de pago** :(Transferencia, efectivo, crédito).
* **TOTAL DE VENTA** :( + Subtotal, - Total descuento, + Total IVA, - Otros impuestos, TOTAL).

**Quién puede realizar una factura?**
* Vendedor
* Administrador
* Cajero
* Super admin

**FR2: PRODUCTOS:**
**_Pendiente por SARA_**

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




Lista de funciones y características que debe tener la aplicación (por ejemplo, login, dashboard, CRUD, etc.).
**Especificar los requerimientos no funcionales:**  Rendimiento, escalabilidad, seguridad, etc.