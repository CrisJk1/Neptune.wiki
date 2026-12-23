# Requisitos funcionales

## Cuentas y acceso

| ID | Requisito | RN |
|---|---|---|
| RF-001 | El sistema deberá permitir registrar usuarios. | — |
| RF-002 | El sistema deberá permitir iniciar sesión con correo electrónico o con una cuenta de Google. | — |
| RF-003 | El sistema deberá verificar las cuentas mediante correo electrónico. | — |
| RF-004 | El sistema deberá permitir recuperar la contraseña mediante correo electrónico. | — |
| RF-085 | El sistema deberá permitir cerrar la sesión de usuario. | — |

## Negocios e integrantes

| ID | Requisito | RN |
|---|---|---|
| RF-005 | El sistema deberá permitir a un usuario registrado crear negocios, eligiendo su moneda. | RN-001, RN-013 |
| RF-006 | El sistema deberá permitir a un usuario pertenecer a varios negocios y cambiar de contexto entre ellos, manteniendo separados sus datos, integrantes y roles. | RN-002 |
| RF-007 | El sistema deberá permitir asignar en cada negocio el rol de administrador o vendedor, con iguales privilegios para todos los administradores. | RN-002, RN-004 |
| RF-008 | El sistema deberá impedir toda acción que deje un negocio sin administrador. | RN-003, RN-008 |
| RF-009 | El sistema deberá permitir invitar por correo a personas con o sin cuenta, e incorporarlas solo cuando tengan cuenta y acepten la invitación. | RN-005 |
| RF-010 | El sistema deberá hacer vencer las invitaciones a las 48 horas. | RN-006 |
| RF-011 | El sistema deberá permitir revocar invitaciones pendientes. | RN-007 |
| RF-012 | El sistema deberá permitir que un integrante salga del negocio o sea desvinculado, conservando su historial. | RN-008 |
| RF-013 | El sistema deberá impedir la salida o desvinculación de un integrante con una sesión de caja abierta. | RN-009 |
| RF-014 | El sistema deberá permitir archivar y reactivar un negocio, dejándolo en solo lectura mientras esté archivado. | RN-010 |
| RF-015 | El sistema deberá permitir eliminar definitivamente un negocio, de forma irreversible. | RN-012 |
| RF-016 | El sistema deberá impedir archivar o eliminar un negocio con sesiones de caja abiertas. | RN-011 |
| RF-017 | El sistema deberá permitir cambiar la moneda solo mientras no existan operaciones comerciales. | RN-013 |
| RF-018 | El sistema deberá permitir configurar la zona horaria de cada negocio e interpretar en ella las fechas de operaciones y reportes, sin alterar el instante real de las operaciones históricas. | RN-014, RN-015 |
| RF-019 | El sistema deberá advertir, antes de confirmar un cambio de zona horaria, que operaciones pasadas pueden pasar a otro día en los reportes. | RN-016 |

## Productos e inventario

| ID | Requisito | RN |
|---|---|---|
| RF-020 | El sistema deberá permitir crear, consultar y editar productos con unidad de medida, precio de venta y costo unitario no negativos. | RN-018, RN-020 |
| RF-021 | El sistema deberá validar que las cantidades sean positivas, y enteras o fraccionarias según la unidad. | RN-018 |
| RF-022 | El sistema deberá permitir definir al crear un producto si tiene control de inventario, y cambiarlo solo si no tiene operaciones ni movimientos asociados. | RN-017, RN-025 |
| RF-023 | El sistema deberá iniciar en cero las existencias al habilitar el control de inventario. | RN-026 |
| RF-024 | El sistema deberá vender sin restricciones de stock, y sin generar movimientos, los productos sin control de inventario. | RN-017 |
| RF-025 | El sistema deberá impedir cualquier operación que deje existencias negativas. | RN-019 |
| RF-026 | El sistema deberá conservar los precios y costos aplicados a ventas anteriores cuando estos cambien. | RN-021 |
| RF-027 | El sistema deberá permitir eliminar definitivamente solo los productos sin historial comercial ni de inventario. | RN-023 |
| RF-028 | El sistema deberá permitir desactivar y reactivar productos con historial, e impedir la venta de los desactivados. | RN-024 |
| RF-029 | El sistema deberá permitir configurar un stock mínimo y habilitar su alerta por producto. | RN-027 |
| RF-030 | El sistema deberá alertar los productos cuyas existencias sean iguales o inferiores al mínimo, si tienen control de inventario y alerta habilitada. | RN-027 |
| RF-031 | El sistema deberá permitir registrar compras por producto, con cantidad y desembolso total (cero si no lo hubo), consideradas pagadas y sin recalcular el costo unitario. | RN-022, RN-028, RN-029 |
| RF-032 | El sistema deberá permitir anular una compra con motivo, siempre que no genere stock negativo. | RN-030 |
| RF-033 | El sistema deberá permitir ajustar el inventario en positivo o negativo con un motivo del catálogo, exigiendo descripción si es «Otro». | RN-031 |
| RF-034 | El sistema deberá permitir gestionar el catálogo de motivos de ajuste sin alterar movimientos históricos. | RN-032 |
| RF-035 | El sistema deberá valorar las pérdidas de inventario al costo unitario vigente al momento del ajuste. | RN-033 |
| RF-036 | El sistema deberá registrar los ajustes positivos sin generar ingresos por ventas ni movimientos de dinero. | RN-034 |
| RF-037 | El sistema deberá conservar y permitir consultar el historial de movimientos de inventario. | RN-035 |
| RF-038 | El sistema deberá permitir corregir cantidades con un movimiento compensatorio vinculado al original, con motivo, sin generar stock negativo ni recalcular costos de ventas. | RN-036, RN-037 |

## Ventas, pagos y deudas

| ID | Requisito | RN |
|---|---|---|
| RF-039 | El sistema deberá permitir registrar ventas con uno o más productos y cantidades válidas. | RN-038 |
| RF-040 | El sistema deberá, al confirmar una venta, descontar existencias y guardar los precios y costos unitarios aplicados. | RN-039 |
| RF-041 | El sistema deberá permitir aplicar un solo descuento general, fijo o porcentual, sin modificar los precios habituales. | RN-040 |
| RF-042 | El sistema deberá impedir confirmar una venta cuyo total no sea mayor que cero. | RN-041 |
| RF-043 | El sistema deberá permitir gestionar los métodos de pago del negocio, creando inicialmente efectivo, transferencia, débito y crédito. | RN-050 |
| RF-044 | El sistema deberá permitir desactivar métodos de pago, impidiendo su uso en operaciones nuevas sin alterar el historial. | RN-049 |
| RF-045 | El sistema deberá permitir combinar métodos de pago y registrar ventas pagadas, parcialmente pagadas o impagadas. | RN-051 |
| RF-046 | El sistema deberá impedir que los pagos aplicados superen el total y calcular el vuelto del efectivo recibido en exceso. | RN-052 |
| RF-047 | El sistema deberá registrar como deuda el saldo impagado, sin vencimiento, intereses ni recargos. | RN-053 |
| RF-048 | El sistema deberá exigir un cliente en las ventas con deuda y permitirlo de forma opcional en las pagadas. | RN-054 |
| RF-049 | El sistema deberá permitir gestionar clientes exigiendo solo nombre o alias, y distinguir inequívocamente a los que lo compartan. | RN-055 |
| RF-050 | El sistema deberá permitir desactivar clientes con historial comercial e impedir eliminarlos definitivamente. | RN-056 |
| RF-051 | El sistema deberá permitir consultar las deudas, incluidas varias de un mismo cliente. | RN-056 |
| RF-052 | El sistema deberá permitir registrar abonos asignados manualmente a una deuda, sin superar su saldo pendiente. | RN-057 |
| RF-053 | El sistema deberá conservar el historial de pagos y abonos. | RN-058 |
| RF-054 | El sistema deberá mostrar a un vendedor, de una venta ajena, solo el detalle necesario para cobrar su deuda. | RN-059 |
| RF-055 | El sistema deberá permitir anular un abono con motivo mientras la venta siga vigente, restituyendo el saldo sin implicar una devolución de dinero. | RN-060, RN-061 |
| RF-056 | El sistema deberá impedir editar o eliminar ventas y abonos confirmados. | RN-042, RN-060 |
| RF-057 | El sistema deberá permitir anular una venta solo en su totalidad y sin plazo máximo, conservando el original y registrando motivo, responsable, fecha y hora. | RN-042, RN-043 |
| RF-058 | El sistema deberá permitir indicar las cantidades recuperables al anular una venta, reincorporarlas y registrar el resto como pérdida al costo histórico. | RN-044 |
| RF-059 | El sistema deberá, al anular una venta, revertir su importe y costo y cancelar su saldo pendiente. | RN-045 |
| RF-060 | El sistema deberá exigir, al anular una venta con pagos, registrar en el mismo acto la devolución completa con un único método activo; sin pagos, no habrá reembolso. | RN-046, RN-047 |
| RF-086 | El sistema deberá permitir consultar el historial y detalle de ventas, incluidas las anuladas. El vendedor solo verá las propias, salvo el detalle necesario para cobrar una deuda. | RN-042, RN-059, RN-089 |

## Gastos y caja

| ID | Requisito | RN |
|---|---|---|
| RF-061 | El sistema deberá permitir registrar gastos operacionales del negocio con descripción, importe positivo y categoría. | RN-062, RN-063 |
| RF-062 | El sistema deberá permitir gestionar las categorías de gasto sin alterar el historial. | RN-064 |
| RF-063 | El sistema deberá impedir editar o eliminar gastos y permitir que un administrador los anule con motivo. | RN-065 |
| RF-087 | El sistema deberá permitir a los administradores consultar el historial y detalle de gastos, incluidos los anulados. Los vendedores no podrán consultarlos. | RN-065, RN-089 |
| RF-064 | El sistema deberá permitir habilitar o deshabilitar la caja por negocio, deshabilitándola solo sin sesiones abiertas y conservando su historial. | RN-066 |
| RF-065 | El sistema deberá exigir una sesión abierta para ventas, abonos en efectivo y devoluciones en efectivo cuando la caja esté habilitada, y no exigirla cuando esté deshabilitada. | RN-067, RN-068, RN-072 |
| RF-066 | El sistema deberá permitir abrir sesiones con efectivo inicial no negativo, con un máximo de una abierta por usuario y negocio y sin duración máxima. | RN-069, RN-070 |
| RF-067 | El sistema deberá actualizar el efectivo esperado con los pagos, abonos y devoluciones en efectivo. | RN-071 |
| RF-068 | El sistema deberá permitir indicar que un gasto o compra se pagó desde la caja activa. | RN-073 |
| RF-069 | El sistema deberá ajustar el efectivo esperado al anular abonos en efectivo, o gastos o compras pagados desde caja, solo si la sesión de origen sigue abierta. | RN-074 |
| RF-070 | El sistema deberá permitir registrar ingresos y retiros manuales con importe positivo, motivo, responsable, fecha y hora. | RN-075 |
| RF-071 | El sistema deberá evitar que una operación de caja se contabilice dos veces o que un movimiento manual cuente como venta o gasto. | RN-076 |
| RF-072 | El sistema deberá permitir cerrar una sesión registrando el efectivo contado y su diferencia con el esperado, aunque no coincidan. | RN-077 |
| RF-073 | El sistema deberá permitir que solo un administrador cierre la sesión de otro usuario, dejándolo identificado. | RN-078 |
| RF-074 | El sistema deberá impedir modificar o reabrir sesiones cerradas, incluida su conciliación ante anulaciones posteriores. | RN-079, RN-080 |
| RF-088 | El sistema deberá permitir consultar el historial de sesiones de caja. El vendedor solo verá las propias. | RN-066, RN-089 |

## Resultados

| ID | Requisito | RN |
|---|---|---|
| RF-075 | El sistema deberá mostrar las ventas netas como el total de las ventas confirmadas, cobradas o no, descontando descuentos y anulaciones, sin contar los abonos como ventas. | RN-081, RN-088 |
| RF-076 | El sistema deberá mostrar los cobros netos: pagos y abonos válidos menos devoluciones. | RN-082 |
| RF-077 | El sistema deberá mostrar la ganancia bruta estimada: venta neta menos costo histórico de lo vendido. | RN-083 |
| RF-078 | El sistema deberá mostrar la ganancia estimada del negocio: ganancia bruta menos gastos operacionales y pérdidas de inventario, sin descontar de nuevo las compras. | RN-084, RN-085 |
| RF-079 | El sistema deberá mostrar ventas y margen por producto antes del descuento general, sin atribuirles deudas ni gastos. | RN-086 |
| RF-080 | El sistema deberá permitir consultar resultados por período y saldos pendientes a una fecha de corte. | RN-087 |
| RF-081 | El sistema deberá reconocer las anulaciones en su fecha, sin modificar resultados de períodos anteriores. | RN-088 |
| RF-089 | El sistema deberá mostrar a los administradores los siguientes indicadores financieros: ventas netas, cobros netos, deudas pendientes, compras de inventario, costo de ventas, gastos operacionales, pérdidas de inventario y ganancia estimada. | RN-081 a RN-087, RN-089 |
| RF-082 | El sistema deberá permitir exportar los datos del negocio en formato CSV o XLSX. | RN-089 |

## Autorización

| ID | Requisito | RN |
|---|---|---|
| RF-083 | El sistema deberá restringir las operaciones según la siguiente matriz. | RN-048, RN-089 |
| RF-084 | El sistema deberá permitir configurar en cada negocio si sus vendedores pueden anular ventas y abonos y registrar la devolución asociada. | RN-089 |

| Operación | Administrador | Vendedor |
|---|:---:|:---:|
| Registrar ventas y descuentos generales | Sí | Sí |
| Consultar productos y stock | Sí | Sí |
| Gestionar productos, precios y costos | Sí | No |
| Registrar y anular compras, y ajustar inventario | Sí | No |
| Gestionar clientes, consultar deudas y registrar abonos | Sí | Sí |
| Anular ventas | Sí | Configurable, solo propias |
| Anular abonos | Sí | Configurable |
| Registrar la devolución completa incluida en una anulación | Sí | Configurable |
| Registrar y anular gastos | Sí | No |
| Consultar gastos | Sí | No |
| Gestionar y consultar su propia sesión de caja | Sí | Sí |
| Consultar y cerrar sesiones de otros usuarios | Sí | No |
| Consultar su historial de ventas | Sí | Sí |
| Consultar ventas de otros usuarios | Sí | No |
| Consultar indicadores financieros y costos | Sí | No |
| Exportar datos del negocio | Sí | No |
| Gestionar usuarios, configuración y catálogos | Sí | No |
| Archivar, reactivar o eliminar el negocio | Sí | No |
