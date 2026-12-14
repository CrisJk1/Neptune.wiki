# Visión y alcance del sistema

## 1. Contexto

La gestión de pequeños negocios requiere mantener un control adecuado de las ventas, los gastos y el inventario, así como disponer de información que permita conocer su estado financiero.

El proyecto se orienta a emprendedores, comerciantes independientes y pequeños negocios que necesitan una herramienta digital para gestionar sus operaciones comerciales sin incorporar la complejidad de un sistema de gestión empresarial avanzado.

## 2. Definición del problema

La gestión de operaciones comerciales mediante herramientas manuales, dispersas o poco adecuadas puede generar dificultades relacionadas con:

- Registro y seguimiento de transacciones comerciales.
- Control y actualización del inventario.
- Seguimiento de ingresos, gastos, ganancias y deudas.
- Interpretación de la información financiera.
- Administración simultánea de múltiples negocios.
- Acceso a la información desde diferentes dispositivos.
- Coordinación de operaciones entre administradores y vendedores.

Estas dificultades pueden afectar la eficiencia operativa y la toma de decisiones comerciales.

## 3. Visión del sistema

Proporcionar un sistema web de punto de venta (POS) orientado a pequeños negocios, que centralice sus operaciones comerciales mediante una plataforma simple, intuitiva, segura y accesible.

El sistema priorizará la facilidad de uso y la claridad de la información, evitando funcionalidades que incorporen una complejidad innecesaria.

## 4. Objetivos

### 4.1. Objetivo general

Desarrollar un sistema web de punto de venta que facilite la gestión y el seguimiento de las operaciones comerciales de pequeños negocios.

### 4.2. Objetivos específicos

- Centralizar el registro de ventas, gastos e inventario.
- Permitir la gestión independiente de múltiples negocios.
- Facilitar la consulta e interpretación de la información financiera.
- Proporcionar una interfaz intuitiva y adaptable a diferentes dispositivos.
- Controlar el acceso a las funcionalidades mediante roles.
- Garantizar la separación de información entre negocios.
- Favorecer la mantenibilidad y extensibilidad del sistema.

## 5. Alcance funcional

El sistema contemplará las siguientes funcionalidades:

- Registro y autenticación de usuarios.
- Creación y gestión de múltiples negocios.
- Cambio de contexto entre negocios.
- Invitación y administración de usuarios.
- Gestión de productos.
- Registro y anulación de ventas.
- Registro de gastos.
- Gestión de métodos de pago, incluyendo pagos combinados.
- Registro y gestión de deudas.
- Registro de ingresos y ajustes de inventario.
- Historial de movimientos de inventario.
- Alertas de stock.
- Cierre de caja.
- Exportación de datos.
- Visualización de ingresos, gastos, ganancias y deudas, tanto a nivel general del negocio como por producto.

## 6. Usuarios del sistema

El sistema permitirá el registro de usuarios y la creación de negocios, así como la participación en negocios existentes mediante invitaciones.

Se contemplarán dos roles dentro de cada negocio:

| Rol | Descripción |
|---|---|
| Administrador | Responsable de la gestión integral del negocio, sus operaciones y usuarios. |
| Vendedor | Responsable de realizar operaciones comerciales con permisos limitados. |

Los roles serán asignados de manera independiente dentro de cada negocio.

## 7. Exclusiones del alcance

- Facturación electrónica.
- Integración con sistemas bancarios y terminales de pago.
- Contabilidad avanzada.
- Comercio electrónico.
- Gestión de proveedores.
- Gestión de múltiples sucursales por negocio.
- Funcionamiento sin conexión a Internet.
- Migración de datos históricos desde otros sistemas.

## 8. Restricciones

- El sistema deberá ser accesible mediante navegadores web.
- Deberá admitir su utilización desde computadores, teléfonos móviles y tablets.
- Requerirá una conexión a Internet para su funcionamiento.
- Su despliegue y operación deberán realizarse mediante infraestructura y servicios gratuitos.

## 9. Criterios de éxito

El sistema se considerará satisfactorio cuando permita:

- Realizar las operaciones comerciales definidas en el alcance.
- Gestionar múltiples negocios de forma independiente.
- Consultar información financiera clara, precisa y consistente.
- Restringir el acceso a la información según los roles asignados.
- Proporcionar una experiencia de usuario intuitiva en diferentes dispositivos.
- Operar sin costos de infraestructura y servicios.
- Facilitar su mantenimiento y evolución.