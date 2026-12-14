```mermaid
---
title: "Neptune: diagrama de contexto"
---
flowchart TB
    admin["<b>Administrador</b><br/>[Persona]<br/><br/>Gestiona el negocio, sus operaciones y sus usuarios"]:::person
    seller["<b>Vendedor</b><br/>[Persona]<br/><br/>Realiza operaciones comerciales, con permisos limitados"]:::person
    neptune["<b>Neptune</b><br/>[Sistema de software]<br/><br/>Sistema web de punto de venta para gestionar pequeños negocios"]:::system
    google["<b>Google</b><br/>[Sistema externo]<br/><br/>Permite iniciar sesión con una cuenta existente, como alternativa al correo"]:::external
    mail["<b>Servicio de correo electrónico</b><br/>[Sistema externo]<br/><br/>Envía invitaciones, verificaciones de cuenta y recuperaciones de contraseña"]:::external

    admin -->|"Administra el negocio en"| neptune
    seller -->|"Realiza ventas en"| neptune
    neptune -->|"Autentica usuarios con"| google
    neptune -->|"Envía correos mediante"| mail

    subgraph Leyenda
        direction LR
        l1["Persona"]:::person
        l2["Sistema en foco"]:::system
        l3["Sistema externo"]:::external
    end

    classDef person fill:#08427b,stroke:#052e56,color:#fff
    classDef system fill:#1168bd,stroke:#0b4884,color:#fff
    classDef external fill:#999,stroke:#6b6b6b,color:#fff
```