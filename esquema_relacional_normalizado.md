# Esquema relacional normalizado y justificación técnica

**Asignatura:** Modelado y Construcción de Bases de Datos Relacionales (Saber 1) · TID-A2  
**Docente:** Paola Andrea Bedoya Toro  
**Grupo / integrantes:** Brian Salazar, Samuel Pava, Dilann Belalcazar

---

## 1. Del MER al modelo relacional

- Cada entidad pasa a ser una tabla con su llave primaria.
- Las relaciones 1:N llevan la llave foránea en el lado N (por ejemplo, FINCA.id_productor).
- La relación 1:1 entre PEDIDO y FACTURA lleva la llave foránea en FACTURA, única y obligatoria: la factura no existe sin su pedido, pero un pedido puede estar sin facturar.
- Las relaciones N:M (incluye y despacha) se convierten en las tablas intermedias DETALLE_PEDIDO y DETALLE_DESPACHO, cuya llave está formada por las dos llaves foráneas.
- La ubicación de la finca y del centro de acopio se separa en municipio y vereda (atributos atómicos). Se guarda un teléfono por productor.
- Al normalizar se agrega la tabla PARAMETRO_CALIDAD (ver 3.4).

## 2. Esquema relacional

El esquema tiene 16 tablas: las 13 entidades del MER, PARAMETRO_CALIDAD y las dos tablas intermedias.

| Tabla | Llave primaria | Llaves foráneas | Otros atributos |
|---|---|---|---|
| PRODUCTOR | id_productor | — | nombre, dirección, teléfono |
| FINCA | id_finca | id_productor | nombre_finca, municipio, vereda, producción diaria, condiciones de entrega |
| CENTRO_ACOPIO | id_centro | — | nombre_centro, municipio |
| TANQUE | id_tanque | id_centro | capacidad en litros |
| RECEPCION | id_recepcion | id_finca, id_tanque | fecha y hora de recepción, volumen en litros, temperatura de carga |
| PARAMETRO_CALIDAD | id_parametro | — | nombre_parametro, tipo_prueba, unidad_medida |
| PRUEBA_CALIDAD | id_prueba | id_recepcion, id_parametro | valor, fecha_prueba |
| PRODUCCION | id_produccion | id_recepcion | fecha_produccion, volumen de leche usado, tipo de leche |
| PRODUCTO | id_producto | — | código (único), nombre, tipo, presentación |
| LOTE_PRODUCTO | id_lote_producto | id_produccion, id_producto | cantidad producida, fecha de vencimiento |
| INVENTARIO | id_inventario | id_lote_producto | cantidad disponible, ubicación de almacenamiento |
| CLIENTE | id_cliente | — | nombre_cliente, tipo_cliente |
| PEDIDO | id_pedido | id_cliente | fecha_pedido |
| DETALLE_PEDIDO | id_pedido + id_producto | id_pedido, id_producto | cantidad, precio unitario |
| DETALLE_DESPACHO | id_pedido + id_inventario | id_pedido, id_inventario | cantidad despachada, fecha de despacho |
| FACTURA | id_factura | id_pedido (único) | número de factura (único), fecha de emisión |

## 3. Normalización

### 3.1 Tabla inicial y dependencias funcionales

Se parte de una sola tabla que une el recorrido de trazabilidad hacia atrás: del despacho de un pedido hasta el productor de origen de la leche.

```
R(id_pedido, id_inventario, id_lote_producto, id_produccion, id_producto, nombre_producto, id_recepcion, fecha_hora_recepcion, id_tanque, id_centro, nombre_centro, id_finca, nombre_finca, id_productor, nombre_productor, cantidad_despachada, fecha_despacho)
```

La llave es (id_pedido, id_inventario) y las dependencias funcionales son:

| Código | Dependencia |
|---|---|
| DF1 | (id_pedido, id_inventario) → cantidad_despachada, fecha_despacho |
| DF2 | id_inventario → id_lote_producto |
| DF3 | id_lote_producto → id_produccion, id_producto |
| DF4 | id_producto → nombre_producto |
| DF5 | id_produccion → id_recepcion |
| DF6 | id_recepcion → fecha_hora_recepcion, id_tanque, id_finca |
| DF7 | id_tanque → id_centro |
| DF8 | id_centro → nombre_centro |
| DF9 | id_finca → nombre_finca, id_productor |
| DF10 | id_productor → nombre_productor |

### 3.2 Anomalías

- Inserción: no se puede registrar una finca, un tanque o un producto nuevo hasta que exista un despacho.
- Actualización: el nombre del productor se repite en cada despacho; si se cambia en una sola fila queda información contradictoria.
- Eliminación: al borrar el único despacho de un inventario se pierde su producción, recepción, tanque y finca de origen, que son los datos de la trazabilidad.

### 3.3 Formas normales

| Forma | Resultado |
|---|---|
| 1FN | Todos los atributos son atómicos y la tabla tiene llave. R ya cumple 1FN. |
| 2FN | DF2 a DF10 dependen solo de id_inventario, una parte de la llave (dependencia parcial). Se separa DETALLE_DESPACHO (id_pedido, id_inventario, cantidad_despachada, fecha_despacho) y el resto queda con llave id_inventario. |
| 3FN | Quedan dependencias transitivas (id_inventario → id_lote_producto → id_produccion → id_recepcion → id_finca → id_productor). Cada determinante pasa a ser la llave de su propia tabla: INVENTARIO, LOTE_PRODUCTO, PRODUCTO, PRODUCCION, RECEPCION, TANQUE, CENTRO_ACOPIO, FINCA y PRODUCTOR. |
| FNBC | En todas las tablas cada determinante es llave candidata, así que el esquema cumple FNBC. |

La descomposición no pierde información (se reconstruye uniendo por las llaves foráneas) y conserva todas las dependencias, porque DF1 a DF10 quedan dentro de alguna tabla.

### 3.4 Otros ajustes de normalización

- PARAMETRO_CALIDAD: en las pruebas, el parámetro determina el tipo de prueba y la unidad (parámetro → tipo_prueba, unidad_medida). Era una dependencia transitiva, así que se separó el parámetro en su propia tabla y PRUEBA_CALIDAD guarda solo id_parametro.
- FACTURA: sus tres identificadores (id_factura, id_pedido y numero_factura) son llaves candidatas, por lo que cumple FNBC. No lleva detalle propio porque usa el de DETALLE_PEDIDO.
- precio_unitario está en DETALLE_PEDIDO (es el precio de ese producto en ese pedido); valor_total, subtotal e IVA no se guardan en PEDIDO ni en FACTURA: se calculan con el detalle.
- fecha_vencimiento está en LOTE_PRODUCTO y no en INVENTARIO, porque depende del lote y no de la bodega.
- La fecha de recepción incluye la hora, para que (id_tanque, fecha_hora_recepcion) identifique una sola recepción. No se desnormaliza: ningún requerimiento lo necesita.

## 4. Integridad y calidad

| Restricción | Criterio |
|---|---|
| Entidad | Llaves primarias únicas y no nulas. UNIQUE en código de producto, nombre de parámetro, número de factura, FACTURA.id_pedido, (id_tanque, fecha_hora_recepcion), (id_produccion, id_producto) e (id_lote_producto, ubicación). |
| Referencial | Las 16 llaves foráneas son obligatorias y usan ON DELETE RESTRICT: no se permiten registros huérfanos ni borrados en cascada, para no perder la trazabilidad. |
| Dominio | Volúmenes y cantidades mayores que cero; precios y existencias no negativos; tipo de prueba (fisicoquímica o microbiológica) y tipo de cliente (supermercado, tienda o institución) con valores definidos. |
| Definidas por el usuario | La fecha de vencimiento no es anterior a la de producción; lo despachado no supera la cantidad disponible y la existencia se descuenta al despachar; el producto despachado debe estar en el pedido; la factura no es anterior al pedido. |
| Calidad de los datos | Exactitud con tipos y rangos; completitud con llaves foráneas y campos clave obligatorios; consistencia con la normalización; unicidad con llaves primarias y alternas. |

## 5. Diagrama del esquema relacional

```mermaid
erDiagram
    PRODUCTOR ||--o{ FINCA : posee
    CENTRO_ACOPIO ||--o{ TANQUE : tiene
    FINCA ||--o{ RECEPCION : origina
    TANQUE ||--o{ RECEPCION : almacena
    RECEPCION ||--o{ PRUEBA_CALIDAD : exige
    PARAMETRO_CALIDAD ||--o{ PRUEBA_CALIDAD : "se mide en"
    RECEPCION ||--o{ PRODUCCION : abastece
    PRODUCCION ||--o{ LOTE_PRODUCTO : genera
    PRODUCTO ||--o{ LOTE_PRODUCTO : "se presenta en"
    LOTE_PRODUCTO ||--o{ INVENTARIO : "se registra en"
    CLIENTE ||--o{ PEDIDO : realiza
    PEDIDO ||--o{ DETALLE_PEDIDO : incluye
    PRODUCTO ||--o{ DETALLE_PEDIDO : "se pide en"
    PEDIDO ||--o{ DETALLE_DESPACHO : despacha
    INVENTARIO ||--o{ DETALLE_DESPACHO : "se despacha en"
    PEDIDO ||--o| FACTURA : "se factura en"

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
        string municipio
        string vereda
        float produccion_diaria
        string condiciones_entrega
    }
    CENTRO_ACOPIO {
        int id_centro PK
        string nombre_centro
        string municipio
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
        datetime fecha_hora_recepcion
        float volumen_litros
        float temperatura_carga
    }
    PRUEBA_CALIDAD {
        int id_prueba PK
        int id_recepcion FK
        int id_parametro FK
        float valor
        date fecha_prueba
    }
    PARAMETRO_CALIDAD {
        int id_parametro PK
        string nombre_parametro UK
        string tipo_prueba
        string unidad_medida
    }
    PRODUCCION {
        int id_produccion PK
        int id_recepcion FK
        date fecha_produccion
        float volumen_leche_litros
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
        int id_produccion FK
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
    FACTURA {
        int id_factura PK
        int id_pedido FK, UK
        string numero_factura UK
        date fecha_emision
    }
    DETALLE_DESPACHO {
        int id_pedido PK, FK
        int id_inventario PK, FK
        float cantidad_despachada
        date fecha_despacho
    }
```
