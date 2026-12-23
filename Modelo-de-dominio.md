```mermaid
---
title: "Neptune: modelo de dominio"
---
classDiagram
  direction TB
 
  class Usuario {
    nombre : String
    email : String
  }
  class Integrante {
    rol : String
  }
  class Negocio {
    nombre : String
    moneda : String
    zona_horaria : String
  }
  class Producto {
    nombre : String
    unidad : String
    precio : Decimal
    costo : Decimal
    stock : Decimal
  }
  class Movimiento["Movimiento de inventario"] {
    fecha : DateTime
    tipo : String
    cantidad : Decimal
    motivo : String
    desembolso : Decimal
  }
  class Cliente {
    nombre : String
  }
  class Venta {
    fecha : DateTime
    total : Decimal
    descuento : Decimal
    estado : String
  }
  class Detalle["Detalle de venta"] {
    cantidad : Decimal
    precio_unitario : Decimal
    costo_unitario : Decimal
  }
  class Pago {
    fecha : DateTime
    monto : Decimal
    metodo : String
  }
  class Gasto {
    fecha : Date
    descripcion : String
    categoria : String
    monto : Decimal
  }
  class Sesion["Sesión de caja"] {
    fecha_apertura : DateTime
    fecha_cierre : DateTime
    efectivo_inicial : Decimal
    efectivo_contado : Decimal
  }
 
  Usuario "1" --> "0..*" Integrante : participa como
  Negocio "1" --> "1..*" Integrante : tiene
  Negocio "1" --> "0..*" Producto : ofrece
  Negocio "1" --> "0..*" Cliente : atiende
  Negocio "1" --> "0..*" Gasto : registra
 
  Integrante "1" --> "0..*" Sesion : abre
  Integrante "1" --> "0..*" Venta : registra
  Cliente "0..1" --> "0..*" Venta : realiza
 
  Venta "1" --> "1..*" Detalle : contiene
  Venta "1" --> "0..*" Pago : recibe
  Producto "1" --> "0..*" Detalle : aparece en
  Producto "1" --> "0..*" Movimiento : tiene
 
  note for Pago "Incluye los abonos a deudas.<br/>La deuda es el total menos lo pagado."
```