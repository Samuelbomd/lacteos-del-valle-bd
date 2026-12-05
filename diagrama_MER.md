# Diagrama entidad-relación

## Notación Chen

![MER preliminar en notación Chen](img/mer_chen.svg)

## Con tablas intermedias y llaves foráneas

```mermaid
erDiagram
    PRODUCTOR ||--o{ FINCA : posee
    CENTRO_ACOPIO ||--o{ TANQUE : tiene
    FINCA ||--o{ RECEPCION : origina
    TANQUE ||--o{ RECEPCION : almacena
    RECEPCION ||--o{ PRUEBA_CALIDAD : "se somete a"
    RECEPCION ||--o{ LOTE_PRODUCCION : "da origen a"
    LOTE_PRODUCCION ||--o{ LOTE_PRODUCTO : genera
    PRODUCTO ||--o{ LOTE_PRODUCTO : "se presenta en"
    LOTE_PRODUCTO ||--o{ INVENTARIO : "se registra en"
    CLIENTE ||--o{ PEDIDO : realiza
    PEDIDO ||--o{ DETALLE_PEDIDO : incluye
    PRODUCTO ||--o{ DETALLE_PEDIDO : "se pide en"
    PEDIDO ||--o{ ENTREGA : "se atiende con"
    ENTREGA ||--o{ DETALLE_ENTREGA : despacha
    LOTE_PRODUCTO ||--o{ DETALLE_ENTREGA : "sale en"

    PRODUCTOR {
        int id_productor PK
        string nombre_productor
        string direccion_productor
        string telefono_productor
    }
    FINCA {
        int id_finca PK
        int id_productor FK
        string nombre_finca
        string ubicacion
        float produccion_diaria
        string condiciones_entrega
    }
    CENTRO_ACOPIO {
        int id_centro PK
        string nombre_centro
        string ubicacion
    }
    TANQUE {
        int id_tanque PK
        int id_centro FK
        float capacidad_litros
    }
    RECEPCION {
        int id_recepcion PK
        int id_finca FK
        int id_tanque FK
        date fecha_recepcion
        float volumen_litros
        float temperatura_carga
    }
    PRUEBA_CALIDAD {
        int id_prueba PK
        int id_recepcion FK
        string tipo_prueba
        string parametro
        float valor
        date fecha_prueba
    }
    LOTE_PRODUCCION {
        int id_lote PK
        int id_recepcion FK
        date fecha_lote
        float volumen_litros
        string tipo_leche
    }
    PRODUCTO {
        int id_producto PK
        string codigo_producto UK
        string nombre_producto
        string tipo_producto
        string presentacion
    }
    LOTE_PRODUCTO {
        int id_lote_producto PK
        int id_lote FK
        int id_producto FK
        float cantidad_producida
        date fecha_vencimiento
    }
    INVENTARIO {
        int id_inventario PK
        int id_lote_producto FK
        float cantidad_disponible
        string ubicacion_almacenamiento
    }
    CLIENTE {
        int id_cliente PK
        string nombre_cliente
        string tipo_cliente
    }
    PEDIDO {
        int id_pedido PK
        int id_cliente FK
        date fecha_pedido
    }
    DETALLE_PEDIDO {
        int id_pedido PK, FK
        int id_producto PK, FK
        float cantidad
        float precio_unitario
    }
    ENTREGA {
        int id_entrega PK
        int id_pedido FK
        date fecha_entrega
    }
    DETALLE_ENTREGA {
        int id_entrega PK, FK
        int id_lote_producto PK, FK
        float cantidad_entregada
    }
```
