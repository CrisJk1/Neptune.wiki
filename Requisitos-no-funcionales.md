# Requisitos no funcionales

| ID | Requisito |
|---|---|
| RNF-001 | El servidor deberá verificar los permisos y la pertenencia al negocio en cada solicitud. |
| RNF-002 | Las operaciones que afecten ventas, pagos, inventario o caja deberán aplicarse por completo o no aplicarse. |
| RNF-003 | Las operaciones simultáneas o reenviadas no deberán duplicar registros, producir existencias negativas ni pagos superiores al saldo. |
| RNF-004 | Los importes y cantidades deberán calcularse con aritmética decimal exacta. |
| RNF-005 | La configuración deberá ser externa al código, y los cambios de la base de datos deberán aplicarse mediante migraciones que conserven los datos. |
| RNF-006 | Las contraseñas deberán almacenarse con un algoritmo de hash seguro y con salt, y el repositorio no deberá contener claves ni credenciales. |
