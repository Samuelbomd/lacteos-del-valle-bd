# Diagrama Entidad-Relación Físico (PostgreSQL)

**Proyecto:** Lácteos del Valle S.A.S. · Base de datos relacional normalizada  
**Asignatura:** Modelado y Construcción de Bases de Datos Relacionales (Saber 1) · TID-A2  
**Docente:** Paola Andrea Bedoya Toro  
**Integrantes:** Brian Salazar, Samuel Pava, Dilann Belalcazar  

---

## 1. Modelo físico implementado en PostgreSQL

Este diagrama representa las **16 tablas**, tipos de datos físicos, llaves primarias (`PK`), llaves foráneas (`FK`), llaves únicas (`UK`) y cardinalidades implementadas en el motor PostgreSQL mediante `SCRIPT_ESQUEMA_NORMALIZADO_PG.sql`.

```mermaid
erDiagram
    productor ||--o{ finca : "posee (1:N)"
    centro_acopio ||--o{ tanque : "tiene (1:N)"
    finca ||--o{ recepcion : "origina (1:N)"
    tanque ||--o{ recepcion : "almacena (1:N)"
    recepcion ||--o{ prueba_calidad : "exige (1:N)"
    parametro_calidad ||--o{ prueba_calidad : "define (1:N)"
    recepcion ||--o{ produccion : "abastece (1:N)"
    produccion ||--o{ lote_producto : "genera (1:N)"
    producto ||--o{ lote_producto : "clasifica (1:N)"
    lote_producto ||--o{ inventario : "alimenta (1:N)"
    cliente ||--o{ pedido : "realiza (1:N)"
    pedido ||--o{ detalle_pedido : "incluye (1:N)"
    producto ||--o{ detalle_pedido : "integra (1:N)"
    pedido ||--o{ detalle_despacho : "despacha (1:N)"
    inventario ||--o{ detalle_despacho : "surte (1:N)"
    pedido ||--o| factura : "requiere (1:1)"

    productor {
        int id_productor PK "IDENTITY NOT NULL"
        varchar_150 nombre_productor "NOT NULL"
        varchar_200 direccion_productor "NOT NULL"
        varchar_30 telefono_productor "NOT NULL"
    }

    finca {
        int id_finca PK "IDENTITY NOT NULL"
        int id_productor FK "NOT NULL"
        varchar_150 nombre_finca "NOT NULL"
        varchar_100 municipio "NOT NULL"
        varchar_100 vereda "NOT NULL"
        numeric_10_2 produccion_diaria "NOT NULL (> 0)"
        text condiciones_entrega "NOT NULL"
    }

    centro_acopio {
        int id_centro PK "IDENTITY NOT NULL"
        varchar_150 nombre_centro "NOT NULL"
        varchar_100 municipio "NOT NULL"
    }

    tanque {
        int id_tanque PK "IDENTITY NOT NULL"
        int id_centro FK "NOT NULL"
        numeric_10_2 capacidad_litros "NOT NULL (> 0)"
    }

    recepcion {
        int id_recepcion PK "IDENTITY NOT NULL"
        int id_finca FK "NOT NULL"
        int id_tanque FK, UK "NOT NULL"
        timestamp fecha_hora_recepcion UK "NOT NULL"
        numeric_10_2 volumen_litros "NOT NULL (> 0)"
        numeric_5_2 temperatura_carga "NOT NULL"
    }

    parametro_calidad {
        int id_parametro PK "IDENTITY NOT NULL"
        varchar_100 nombre_parametro UK "NOT NULL"
        varchar_30 tipo_prueba "NOT NULL (fisicoquímica | microbiológica)"
        varchar_30 unidad_medida "NOT NULL"
    }

    prueba_calidad {
        int id_prueba PK "IDENTITY NOT NULL"
        int id_recepcion FK "NOT NULL"
        int id_parametro FK "NOT NULL"
        numeric_10_4 valor "NOT NULL"
        date fecha_prueba "NOT NULL"
    }

    produccion {
        int id_produccion PK "IDENTITY NOT NULL"
        int id_recepcion FK "NOT NULL"
        date fecha_produccion "NOT NULL"
        numeric_10_2 volumen_leche_litros "NOT NULL (> 0)"
        varchar_60 tipo_leche "NOT NULL"
    }

    producto {
        int id_producto PK "IDENTITY NOT NULL"
        varchar_50 codigo_producto UK "NOT NULL"
        varchar_150 nombre_producto "NOT NULL"
        varchar_80 tipo_producto "NOT NULL"
        varchar_80 presentacion "NOT NULL"
    }

    lote_producto {
        int id_lote_producto PK "IDENTITY NOT NULL"
        int id_produccion FK, UK "NOT NULL"
        int id_producto FK, UK "NOT NULL"
        numeric_10_2 cantidad_producida "NOT NULL (> 0)"
        date fecha_vencimiento "NOT NULL"
    }

    inventario {
        int id_inventario PK "IDENTITY NOT NULL"
        int id_lote_producto FK, UK "NOT NULL"
        numeric_10_2 cantidad_disponible "NOT NULL (>= 0)"
        varchar_120 ubicacion_almacenamiento UK "NOT NULL"
    }

    cliente {
        int id_cliente PK "IDENTITY NOT NULL"
        varchar_150 nombre_cliente "NOT NULL"
        varchar_30 tipo_cliente "NOT NULL (supermercado | tienda | institución)"
    }

    pedido {
        int id_pedido PK "IDENTITY NOT NULL"
        int id_cliente FK "NOT NULL"
        date fecha_pedido "NOT NULL"
    }

    detalle_pedido {
        int id_pedido PK, FK "NOT NULL"
        int id_producto PK, FK "NOT NULL"
        numeric_10_2 cantidad "NOT NULL (> 0)"
        numeric_12_2 precio_unitario "NOT NULL (>= 0)"
    }

    factura {
        int id_factura PK "IDENTITY NOT NULL"
        int id_pedido FK, UK "NOT NULL"
        varchar_50 numero_factura UK "NOT NULL"
        date fecha_emision "NOT NULL"
    }

    detalle_despacho {
        int id_pedido PK, FK "NOT NULL"
        int id_inventario PK, FK "NOT NULL"
        numeric_10_2 cantidad_despachada "NOT NULL (> 0)"
        date fecha_despacho "NOT NULL"
    }
```

---

## 2. Resumen de restricciones implementadas en PostgreSQL

| Tipo de restricción | Detalle en el esquema físico |
|---|---|
| **Llaves primarias (`PRIMARY KEY`)** | Autoincrementales con `INT GENERATED BY DEFAULT AS IDENTITY` en las 14 tablas principales, y llaves primarias compuestas `(id_pedido, id_producto)` en `detalle_pedido` e `(id_pedido, id_inventario)` en `detalle_despacho`. |
| **Llaves únicas (`UNIQUE`)** | `producto.codigo_producto`, `parametro_calidad.nombre_parametro`, `factura.id_pedido`, `factura.numero_factura`, `(id_tanque, fecha_hora_recepcion)` en `recepcion`, `(id_produccion, id_producto)` en `lote_producto` e `(id_lote_producto, ubicacion_almacenamiento)` en `inventario`. |
| **Integridad referencial (`FOREIGN KEY`)** | Todas las 16 relaciones foráneas son `NOT NULL` y aplican `ON DELETE RESTRICT` para impedir registros huérfanos y proteger la trazabilidad completa desde el despacho hasta el productor. |
| **Validaciones de dominio (`CHECK`)** | `produccion_diaria > 0`, `capacidad_litros > 0`, `volumen_litros > 0`, `volumen_leche_litros > 0`, `cantidad_producida > 0`, `cantidad > 0`, `cantidad_despachada > 0`, `cantidad_disponible >= 0`, `precio_unitario >= 0`, `tipo_prueba IN ('fisicoquímica', 'microbiológica')` y `tipo_cliente IN ('supermercado', 'tienda', 'institución')`. |