# Reglas de negocio

## 1. Definiciones y alcance

- **Caja habilitada:** configuración por negocio que exige sesiones de caja en las operaciones que así lo indiquen.
- **Operaciones comerciales:** ventas, compras, abonos y gastos, incluidos los anulados.
- **Deuda:** importe no pagado de una venta.
- **Abono:** pago total o parcial de una deuda.
- **Fuera de alcance:** conversiones de moneda; deudas con proveedores; reembolsos pendientes, parciales o combinados; registro del método de pago de gastos y compras de inventario.

## 2. Reglas de negocio

### Negocios e integrantes

| ID | Regla |
|---|---|
| RN-001 | Solo un usuario registrado puede crear un negocio. |
| RN-002 | Los datos, integrantes y roles de cada negocio son independientes. Un usuario puede pertenecer a varios negocios con roles distintos. |
| RN-003 | Cada negocio debe tener en todo momento al menos un administrador. |
| RN-004 | Todos los administradores de un negocio tienen los mismos privilegios. |
| RN-005 | La incorporación a un negocio exige tener una cuenta y aceptar una invitación. Se puede invitar a quien aún no tiene cuenta. |
| RN-006 | Una invitación tiene una vigencia de 48 horas. |
| RN-007 | Una invitación pendiente puede revocarse. |
| RN-008 | La salida de un integrante, voluntaria o por desvinculación, conserva su historial y no puede dejar al negocio sin administrador. |
| RN-009 | Un integrante con una sesión de caja abierta debe cerrarla antes de salir del negocio o ser desvinculado. |
| RN-010 | Un negocio archivado es de solo lectura hasta su reactivación. |
| RN-011 | Un negocio solo puede archivarse o eliminarse definitivamente si todas sus sesiones de caja están cerradas. |
| RN-012 | La eliminación definitiva de un negocio es irreversible. |
| RN-013 | Cada negocio opera en una sola moneda, elegida al crearlo. Solo puede cambiarse mientras no existan operaciones comerciales. |
| RN-014 | Cada negocio tiene una zona horaria propia, en la que se interpretan las fechas de sus operaciones y reportes. |
| RN-015 | Cambiar la zona horaria no altera el instante real de las operaciones históricas. |
| RN-016 | Un cambio de zona horaria puede mover operaciones pasadas a otro día en los reportes. Esto debe advertirse antes de confirmar el cambio. |

### Productos e inventario

| ID | Regla |
|---|---|
| RN-017 | Un producto puede tener o no control de inventario. Sin control, se vende sin restricciones de stock y no genera movimientos de existencias. |
| RN-018 | Cada producto tiene una unidad de medida. Las cantidades deben ser positivas, enteras o fraccionarias según la unidad. |
| RN-019 | Las existencias nunca pueden ser negativas. Una venta o ajuste de salida no puede superar las existencias disponibles. |
| RN-020 | El precio de venta y el costo unitario de un producto se establecen manualmente y no pueden ser negativos. |
| RN-021 | Cambiar el precio o el costo no modifica los valores aplicados a ventas anteriores. |
| RN-022 | Los ingresos de stock no recalculan el costo unitario. |
| RN-023 | Un producto solo puede eliminarse definitivamente si no tiene historial comercial ni de inventario. |
| RN-024 | Un producto con historial puede desactivarse y reactivarse. Mientras esté desactivado, no puede venderse. |
| RN-025 | El control de inventario se define al crear el producto. Solo puede modificarse si no existen operaciones comerciales ni movimientos de inventario asociados. |
| RN-026 | Al habilitar el control de inventario, las existencias comienzan en cero. |
| RN-027 | Un producto está en stock bajo cuando tiene control de inventario, su alerta está habilitada y sus existencias son iguales o inferiores al mínimo configurado. |
| RN-028 | Todo ingreso ordinario de existencias es una compra por producto, con cantidad y desembolso total de adquisición. Sin desembolso, el importe es cero. |
| RN-029 | Las compras se consideran pagadas al registrarse. |
| RN-030 | Una compra mal registrada se corrige anulándola con motivo y registrándola de nuevo. La anulación no puede generar stock negativo. |
| RN-031 | Todo ajuste de inventario, positivo o negativo, requiere un motivo del catálogo del negocio. El motivo «Otro» exige una descripción. |
| RN-032 | Los cambios en el catálogo de motivos no alteran los movimientos históricos. |
| RN-033 | Las mermas, pérdidas y demás ajustes negativos reconocidos como pérdida se valoran al costo unitario vigente al momento del ajuste. |
| RN-034 | Un ajuste positivo no genera por sí solo ingresos por ventas ni movimientos de dinero. |
| RN-035 | Los movimientos de inventario confirmados conservan su historial. |
| RN-036 | Una cantidad se corrige con un movimiento compensatorio, vinculado al original y con motivo, que no puede generar stock negativo. |
| RN-037 | Las correcciones no recalculan los costos históricos de las ventas. |

### Ventas, pagos y deudas

| ID | Regla |
|---|---|
| RN-038 | Una venta contiene al menos un producto, con cantidades válidas. |
| RN-039 | Al confirmar una venta se descuentan las existencias de los productos con control de inventario y se conservan los precios y costos unitarios aplicados. |
| RN-040 | Una venta admite un solo descuento general, fijo o porcentual, que no modifica los precios habituales. |
| RN-041 | El total final de una venta debe ser mayor que cero. |
| RN-042 | Una venta confirmada no puede editarse ni eliminarse. Solo puede anularse en su totalidad, conservando el registro original. |
| RN-043 | Toda anulación de venta registra motivo, responsable, fecha y hora. No tiene plazo máximo. |
| RN-044 | Al anular una venta se reincorporan solo las cantidades recuperables de productos con inventario, sin superar las vendidas. Las no recuperables son pérdida al costo histórico de la venta. |
| RN-045 | Anular una venta revierte su importe y costo y cancela su saldo pendiente. |
| RN-046 | Si la venta tuvo pagos o abonos, la anulación exige registrar en el mismo acto la devolución completa de lo efectivamente recibido, con un único método de pago activo. |
| RN-047 | Si la venta no tuvo pagos, no corresponde reembolso. |
| RN-048 | Un vendedor autorizado solo puede anular sus propias ventas. |
| RN-049 | Un método de pago desactivado no puede usarse en operaciones nuevas. Su desactivación no altera el historial. |
| RN-050 | Cada negocio dispone inicialmente de efectivo, transferencia, tarjeta de débito y tarjeta de crédito. |
| RN-051 | Una venta admite uno o varios métodos de pago y puede quedar pagada, parcialmente pagada o impagada. |
| RN-052 | La suma aplicada no puede superar el total. El efectivo recibido en exceso sobre la parte a pagar en efectivo se devuelve como vuelto. |
| RN-053 | La deuda no es un método de pago, no tiene vencimiento y no genera intereses ni recargos automáticos. |
| RN-054 | Toda venta con deuda requiere un cliente del negocio. En ventas totalmente pagadas es opcional. |
| RN-055 | El único dato personal obligatorio de un cliente es su nombre o alias. Cada cliente debe ser identificable inequívocamente, aunque otro tenga el mismo nombre o alias. |
| RN-056 | Un cliente puede tener varias deudas. Un cliente con historial comercial puede desactivarse, pero no eliminarse definitivamente. |
| RN-057 | Cada abono se asigna manualmente a una deuda concreta y no puede superar su saldo pendiente. Para pagar varias deudas se registra un abono por cada una. |
| RN-058 | Se conserva el historial de los pagos. |
| RN-059 | Para cobrar una deuda, un vendedor puede ver de una venta ajena solo el detalle necesario para el cobro. |
| RN-060 | Un abono confirmado no puede editarse ni eliminarse. Si fue un error, puede anularse, con motivo e historial, mientras la venta siga vigente. Esto restituye el saldo pendiente. |
| RN-061 | Anular un abono no implica por sí mismo devolver dinero. |

### Gastos y caja

| ID | Regla |
|---|---|
| RN-062 | Los gastos operacionales pertenecen al negocio, no a productos. Un importe incluido en el costo unitario de un producto no se registra además como gasto. |
| RN-063 | Cada gasto tiene descripción, importe positivo y categoría del negocio. |
| RN-064 | Los cambios en las categorías no alteran el historial. |
| RN-065 | Un gasto confirmado no puede editarse ni eliminarse. Se corrige mediante su anulación por un administrador, con motivo e historial, y un nuevo registro si corresponde. |
| RN-066 | La caja solo puede deshabilitarse si no hay sesiones abiertas. Su historial permanece disponible. |
| RN-067 | Con la caja deshabilitada, las operaciones comerciales no requieren sesión. |
| RN-068 | Con la caja habilitada, registrar una venta exige una sesión abierta. |
| RN-069 | Cada usuario puede tener como máximo una sesión abierta por negocio. Las sesiones no tienen duración máxima. |
| RN-070 | Toda sesión se abre con un efectivo inicial mayor o igual a cero. |
| RN-071 | Los pagos en efectivo de ventas y abonos aumentan el efectivo esperado. Las devoluciones en efectivo lo disminuyen. |
| RN-072 | Con la caja habilitada, los abonos y devoluciones en efectivo exigen una sesión abierta. |
| RN-073 | Al registrar un gasto o una compra puede indicarse que el dinero se retiró de la caja activa. |
| RN-074 | Anular un abono en efectivo, o un gasto o compra pagados desde caja, ajusta el efectivo esperado si la sesión de origen sigue abierta. Si está cerrada, no se modifica. |
| RN-075 | Todo ingreso o retiro manual de efectivo requiere importe positivo, motivo, responsable, fecha y hora. |
| RN-076 | Un ingreso o retiro manual no constituye por sí mismo una venta ni un gasto. Ninguna operación asociada a caja se contabiliza dos veces. |
| RN-077 | El cierre compara el efectivo esperado con el contado y conserva la diferencia. La diferencia no impide cerrar. |
| RN-078 | Solo un administrador puede cerrar la sesión de otro usuario, y queda identificado. |
| RN-079 | Una sesión cerrada no puede modificarse ni reabrirse. |
| RN-080 | Una anulación posterior no altera la conciliación original. Una devolución en efectivo afecta la sesión abierta en la que se realiza. |

### Resultados

| ID | Regla |
|---|---|
| RN-081 | El ingreso por ventas es el total final de las ventas confirmadas, cobradas o no. Los abonos no generan nuevas ventas. |
| RN-082 | Cobros netos = pagos y abonos válidos − devoluciones realizadas. |
| RN-083 | Ganancia bruta estimada = venta neta − costo histórico de los productos vendidos. |
| RN-084 | Ganancia estimada del negocio = ganancia bruta estimada − gastos operacionales − pérdidas de inventario. |
| RN-085 | Las compras son desembolsos de adquisición y no se descuentan de nuevo de la ganancia. |
| RN-086 | Las ventas y el margen por producto se calculan antes del descuento general, que solo se refleja en los totales del negocio. Las deudas y los gastos no se atribuyen a productos. |
| RN-087 | Los resultados corresponden a las operaciones del período consultado y los saldos pendientes, a su fecha de corte. |
| RN-088 | Las anulaciones se reconocen en su fecha, sin modificar los resultados de períodos anteriores. |

### Autorización

**RN-089:** Los administradores acceden a todas las operaciones permitidas en el negocio. Los vendedores, solo a las que indica la matriz, con los límites de estas reglas. Cada negocio decide si sus vendedores pueden anular ventas y abonos.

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
| Gestionar y consultar su propia sesión de caja | Sí | Sí |
| Consultar y cerrar sesiones de otros usuarios | Sí | No |
| Consultar su historial de ventas | Sí | Sí |
| Consultar ventas de otros usuarios | Sí | No |
| Consultar indicadores financieros y costos | Sí | No |
| Exportar datos del negocio | Sí | No |
| Gestionar usuarios, configuración y catálogos | Sí | No |
| Archivar, reactivar o eliminar el negocio | Sí | No |