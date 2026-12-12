# Esquema relacional normalizado y justificación técnica

**Asignatura:** Modelado y Construcción de Bases de Datos Relacionales (Saber 1) · TID-A2  
**Docente:** Paola Andrea Bedoya Toro  
**Grupo / integrantes:** Brian Salazar, Samuel Pava, Dilann Belalcazar

---

## 1. Del MER al modelo relacional

Se aplican las reglas de mapeo al MER preliminar: cada entidad pasa a ser una relación (tabla), la llave foránea se ubica según la cardinalidad y cada relación N:M se convierte en una tabla intermedia.

| Regla de mapeo | Aplicación al MER | Resultado |
|---|---|---|
| Entidad fuerte → relación | Las 13 entidades del MER tienen identificador propio; no hay entidades débiles. | PRODUCTOR, FINCA, CENTRO_ACOPIO, TANQUE, RECEPCION, PRUEBA_CALIDAD, PRODUCCION, PRODUCTO, LOTE_PRODUCTO, INVENTARIO, CLIENTE, PEDIDO, FACTURA |
| Relación 1:N → llave foránea en el lado N | Las 10 relaciones 1:N del MER: posee, tiene, origina, almacena, exige, abastece, genera, se presenta en, se registra en, realiza. | FINCA.id_productor, TANQUE.id_centro, RECEPCION.id_finca, RECEPCION.id_tanque, PRUEBA_CALIDAD.id_recepcion, PRODUCCION.id_recepcion, LOTE_PRODUCTO.id_produccion, LOTE_PRODUCTO.id_producto, INVENTARIO.id_lote_producto, PEDIDO.id_cliente |
| Relación 1:1 → llave foránea única en un lado | se factura en (PEDIDO–FACTURA). La factura no existe sin su pedido (participación total de FACTURA), pero un pedido puede estar aún sin factura (RI-10). La llave foránea va en FACTURA, con UNIQUE y NOT NULL, para no dejar valores nulos en PEDIDO. | FACTURA.id_pedido (UNIQUE, NOT NULL) |
| Relación N:M → tabla intermedia con llave compuesta | incluye (PEDIDO–PRODUCTO) y despacha (PEDIDO–INVENTARIO). | DETALLE_PEDIDO (id_pedido, id_producto) y DETALLE_DESPACHO (id_pedido, id_inventario) |
| Participación total del lado N → llave foránea NOT NULL | Toda recepción tiene finca y tanque, toda producción tiene recepción, todo pedido tiene cliente, etc. | Todas las llaves foráneas del esquema |
| Atributo compuesto → atributos atómicos | La ubicación de la finca y del centro de acopio se separa en componentes con significado propio. | FINCA.municipio y vereda; CENTRO_ACOPIO.municipio |
| Atributo multivaluado → relación aparte | Ningún atributo del MER es multivaluado: se registra un teléfono de contacto por productor. Si se requieren varios, se crea PRODUCTOR_TELEFONO (id_productor, telefono). | Sin cambios |
| Normalización (sección 3) | Al revisar las dependencias, el parámetro de calidad se separa de la prueba. | Nueva relación PARAMETRO_CALIDAD |

## 2. Esquema relacional

El esquema resultante tiene 16 relaciones: las 13 entidades del MER, PARAMETRO_CALIDAD (que sale de la normalización) y las dos tablas intermedias (DETALLE_PEDIDO y DETALLE_DESPACHO). Se indica la llave primaria, las llaves foráneas con la relación que referencian y las restricciones propias de cada una.

| Relación | Llave primaria | Llaves foráneas | Otros atributos | Restricciones |
|---|---|---|---|---|
| PRODUCTOR | id_productor | — | nombre_productor, direccion_productor, telefono_productor | nombre_productor NOT NULL |
| FINCA | id_finca | id_productor → PRODUCTOR | nombre_finca, municipio, vereda, produccion_diaria, condiciones_entrega | id_productor NOT NULL; produccion_diaria ≥ 0 |
| CENTRO_ACOPIO | id_centro | — | nombre_centro, municipio | nombre_centro NOT NULL |
| TANQUE | id_tanque | id_centro → CENTRO_ACOPIO | capacidad_litros | id_centro NOT NULL; capacidad_litros > 0 |
| RECEPCION | id_recepcion | id_finca → FINCA; id_tanque → TANQUE | fecha_hora_recepcion, volumen_litros, temperatura_carga | FK NOT NULL; UNIQUE (id_tanque, fecha_hora_recepcion); volumen_litros > 0 |
| PARAMETRO_CALIDAD | id_parametro | — | nombre_parametro, tipo_prueba, unidad_medida | nombre_parametro UNIQUE; tipo_prueba ∈ {fisicoquímica, microbiológica} |
| PRUEBA_CALIDAD | id_prueba | id_recepcion → RECEPCION; id_parametro → PARAMETRO_CALIDAD | valor, fecha_prueba | FK NOT NULL |
| PRODUCCION | id_produccion | id_recepcion → RECEPCION | fecha_produccion, volumen_leche_litros, tipo_leche | id_recepcion NOT NULL; volumen_leche_litros > 0 |
| PRODUCTO | id_producto | — | codigo_producto, nombre_producto, tipo_producto, presentacion | codigo_producto UNIQUE NOT NULL |
| LOTE_PRODUCTO | id_lote_producto | id_produccion → PRODUCCION; id_producto → PRODUCTO | cantidad_producida, fecha_vencimiento | UNIQUE (id_produccion, id_producto); cantidad_producida > 0 |
| INVENTARIO | id_inventario | id_lote_producto → LOTE_PRODUCTO | ubicacion_almacenamiento, cantidad_disponible | UNIQUE (id_lote_producto, ubicacion_almacenamiento); cantidad_disponible ≥ 0 |
| CLIENTE | id_cliente | — | nombre_cliente, tipo_cliente | tipo_cliente ∈ {supermercado, tienda, institución} |
| PEDIDO | id_pedido | id_cliente → CLIENTE | fecha_pedido | id_cliente NOT NULL |
| DETALLE_PEDIDO | (id_pedido, id_producto) | id_pedido → PEDIDO; id_producto → PRODUCTO | cantidad, precio_unitario | cantidad > 0; precio_unitario ≥ 0 |
| DETALLE_DESPACHO | (id_pedido, id_inventario) | id_pedido → PEDIDO; id_inventario → INVENTARIO | cantidad_despachada, fecha_despacho | cantidad_despachada > 0 |
| FACTURA | id_factura | id_pedido → PEDIDO | numero_factura, fecha_emision | id_pedido UNIQUE NOT NULL; numero_factura UNIQUE NOT NULL |

## 3. Dependencias, anomalías y formas normales

### 3.1 Relación inicial sin normalizar

Para analizar las dependencias se parte de una sola relación que reúne el recorrido de trazabilidad hacia atrás (RI-02): de cada despacho de un pedido hasta la finca y el productor de origen de su leche.

```
R(id_pedido, id_inventario, id_lote_producto, id_produccion, id_producto, nombre_producto, id_recepcion, fecha_hora_recepcion, id_tanque, id_centro, nombre_centro, id_finca, nombre_finca, id_productor, nombre_productor, cantidad_despachada, fecha_despacho)
```

Llave: (id_pedido, id_inventario). Las dependencias funcionales son:

| Código | Dependencia funcional |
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

Por transitividad: id_inventario → id_lote_producto → id_produccion → id_recepcion → id_finca → id_productor → nombre_productor.

### 3.2 Anomalías de la relación inicial

| Anomalía | Efecto en R |
|---|---|
| Inserción | No se puede registrar una finca, un tanque, un centro o un producto nuevo hasta que exista un despacho, porque la llave exige id_pedido e id_inventario. |
| Actualización | El nombre de un productor se repite en una fila por cada despacho de cada inventario de sus fincas; si se cambia en una sola fila, la información queda contradictoria. |
| Eliminación | Al borrar el único despacho que usó un registro de inventario se pierde también su producción, recepción, tanque y finca de origen, justo lo que la trazabilidad necesita conservar. |

### 3.3 Normalización paso a paso

| Forma normal | Análisis y resultado |
|---|---|
| 1FN | Todos los atributos de R son atómicos y la relación tiene llave definida. Ya cumple 1FN (la ubicación se descompuso en municipio y vereda; el teléfono es un solo valor). |
| 2FN | DF2 a DF10 dependen solo de id_inventario, que es una parte de la llave compuesta (dependencias parciales). Solo cantidad_despachada y fecha_despacho dependen de la llave completa. Se separa DETALLE_DESPACHO (id_pedido, id_inventario, cantidad_despachada, fecha_despacho); el resto queda en R2 con llave id_inventario. |
| 3FN | En R2 hay dependencias transitivas: un atributo no clave determina a otros (id_lote_producto, id_produccion, id_producto, id_recepcion, id_tanque, id_centro, id_finca, id_productor). Cada determinante se convierte en llave primaria de su propia relación y queda como llave foránea en la relación que lo referencia. Resultado: INVENTARIO, LOTE_PRODUCTO, PRODUCTO, PRODUCCION, RECEPCION, TANQUE, CENTRO_ACOPIO, FINCA y PRODUCTOR. |
| FNBC | En todas las relaciones resultantes cada determinante es llave candidata (sección 3.7), por lo que el esquema cumple FNBC. |

La descomposición es sin pérdida de información: cada separación se hizo por una dependencia cuyo determinante pasa a ser llave, así que la reunión por llave foránea reconstruye R sin tuplas espurias. También preserva las dependencias: DF1 a DF10 quedan cada una dentro de una relación del esquema.

### 3.4 Facturación

FACTURA se relaciona 1:1 con PEDIDO (R15). Sus dependencias son id_factura → id_pedido, numero_factura, fecha_emision, y también id_pedido → id_factura y numero_factura → id_factura. Los tres determinantes son llaves candidatas, así que la relación cumple FNBC.

- Ubicación de la llave foránea: va en FACTURA (id_pedido, UNIQUE y NOT NULL). Una factura no existe sin su pedido, pero un pedido puede estar aún sin factura (RI-10); ponerla en PEDIDO dejaría valores nulos.
- Número y fecha de emisión no se guardan en PEDIDO: dependen de la factura, no del pedido, y separarlos evita atributos que quedan vacíos mientras el pedido no se factura.
- No se crea DETALLE_FACTURA: como cada pedido tiene una sola factura, esta usa las líneas de DETALLE_PEDIDO (cantidad y precio_unitario). Si se permitiera facturar un pedido en partes, la relación pasaría a 1:N y haría falta ese detalle.
- El subtotal, el IVA y el total no se almacenan: se calculan con el detalle, para evitar dependencias derivadas que se contradigan.

### 3.5 Calidad de la leche

En la relación inicial de pruebas PRUEBA_CALIDAD (id_prueba, id_recepcion, parametro, tipo_prueba, unidad_medida, valor, fecha_prueba) un parámetro se mide siempre con la misma unidad y pertenece a un solo tipo de prueba: parametro → tipo_prueba, unidad_medida. Como parametro no es llave, hay una dependencia transitiva (id_prueba → parametro → tipo_prueba) que incumple 3FN y repite el tipo y la unidad en cada prueba.

Se separa PARAMETRO_CALIDAD (id_parametro, nombre_parametro, tipo_prueba, unidad_medida) y PRUEBA_CALIDAD queda con id_parametro como llave foránea. Así la unidad o el tipo se corrigen en un solo lugar y se pueden registrar parámetros nuevos antes de la primera prueba.

### 3.6 Decisiones de diseño relacionadas con 2FN y 3FN

- precio_unitario está en DETALLE_PEDIDO y no en PRODUCTO: es el precio pactado de ese producto en ese pedido, así que depende de la llave completa (id_pedido, id_producto). Si dependiera solo de id_producto sería una dependencia parcial y debería ir en PRODUCTO.
- valor_total no se almacena en PEDIDO ni en FACTURA: se calcula con cantidad × precio_unitario y guardarlo crearía un dato derivado que puede contradecir al detalle.
- fecha_vencimiento está en LOTE_PRODUCTO y no en INVENTARIO: depende del lote del producto, no de la ubicación ni de la cantidad en bodega.
- DETALLE_DESPACHO tiene llave (id_pedido, id_inventario): cantidad_despachada y fecha_despacho dependen de la llave completa. Con esa llave un pedido se despacha una sola vez desde cada registro de inventario; si se necesitaran despachos parciales en fechas distintas desde el mismo registro, fecha_despacho pasaría a formar parte de la llave.
- fecha_hora_recepcion registra fecha y hora para que (id_tanque, fecha_hora_recepcion) sea llave alterna y la llave común de trazabilidad (producción, tanque, fecha de recepción) identifique una sola recepción.

### 3.7 Verificación de dependencias y forma normal por relación

| Relación | Dependencias funcionales | Forma normal |
|---|---|---|
| PRODUCTOR | id_productor → nombre_productor, direccion_productor, telefono_productor | FNBC |
| FINCA | id_finca → id_productor, nombre_finca, municipio, vereda, produccion_diaria, condiciones_entrega | FNBC |
| CENTRO_ACOPIO | id_centro → nombre_centro, municipio | FNBC |
| TANQUE | id_tanque → id_centro, capacidad_litros | FNBC |
| RECEPCION | id_recepcion → id_finca, id_tanque, fecha_hora_recepcion, volumen_litros, temperatura_carga; (id_tanque, fecha_hora_recepcion) → id_recepcion | FNBC (ambos determinantes son llaves candidatas) |
| PARAMETRO_CALIDAD | id_parametro → nombre_parametro, tipo_prueba, unidad_medida; nombre_parametro → id_parametro | FNBC |
| PRUEBA_CALIDAD | id_prueba → id_recepcion, id_parametro, valor, fecha_prueba | FNBC |
| PRODUCCION | id_produccion → id_recepcion, fecha_produccion, volumen_leche_litros, tipo_leche | FNBC |
| PRODUCTO | id_producto → codigo_producto, nombre_producto, tipo_producto, presentacion; codigo_producto → id_producto | FNBC |
| LOTE_PRODUCTO | id_lote_producto → id_produccion, id_producto, cantidad_producida, fecha_vencimiento; (id_produccion, id_producto) → id_lote_producto | FNBC |
| INVENTARIO | id_inventario → id_lote_producto, ubicacion_almacenamiento, cantidad_disponible; (id_lote_producto, ubicacion_almacenamiento) → id_inventario | FNBC |
| CLIENTE | id_cliente → nombre_cliente, tipo_cliente | FNBC |
| PEDIDO | id_pedido → id_cliente, fecha_pedido | FNBC |
| DETALLE_PEDIDO | (id_pedido, id_producto) → cantidad, precio_unitario | FNBC |
| DETALLE_DESPACHO | (id_pedido, id_inventario) → cantidad_despachada, fecha_despacho | FNBC |
| FACTURA | id_factura → id_pedido, numero_factura, fecha_emision; id_pedido → id_factura; numero_factura → id_factura | FNBC (los tres determinantes son llaves candidatas) |

No se aplica desnormalización: ninguna consulta requerida (RI-01 a RI-10) lo exige. Si más adelante una consulta frecuente necesitara reunir muchas tablas, se resolvería con una vista, sin duplicar datos.

## 4. Criterios de integridad y calidad

### 4.1 Restricciones de integridad

| Tipo | Criterio |
|---|---|
| Entidad | Toda llave primaria es única y NOT NULL. Llaves alternas con UNIQUE: PRODUCTO.codigo_producto, PARAMETRO_CALIDAD.nombre_parametro, FACTURA.id_pedido, FACTURA.numero_factura, (id_tanque, fecha_hora_recepcion), (id_produccion, id_producto) e (id_lote_producto, ubicacion_almacenamiento). |
| Referencial | Las 16 llaves foráneas del esquema usan ON DELETE RESTRICT y ON UPDATE RESTRICT: no se permiten valores huérfanos ni eliminaciones en cascada, para no perder el recorrido de la leche ni la relación entre pedido y factura. |
| Dominio | volumen_litros, volumen_leche_litros, capacidad_litros, cantidad_producida, cantidad y cantidad_despachada > 0; cantidad_disponible, precio_unitario y produccion_diaria ≥ 0; tipo_prueba ∈ {fisicoquímica, microbiológica}; tipo_cliente ∈ {supermercado, tienda, institución}; temperatura_carga dentro del rango que defina el laboratorio. |
| Definidas por el usuario | (1) fecha_vencimiento ≥ fecha_produccion. (2) El producto de un inventario despachado debe estar en el detalle del mismo pedido. (3) cantidad_despachada ≤ cantidad_disponible, y la existencia se descuenta al registrar el despacho. (4) fecha_despacho ≥ fecha_pedido. (5) fecha_emision ≥ fecha_pedido. (6) La suma de volumen_leche_litros de las producciones de una recepción no supera el volumen de esa recepción. Se validan con triggers o desde la aplicación. |

### 4.2 Calidad de los datos

| Dimensión | Cómo la garantiza el esquema |
|---|---|
| Exactitud | Tipos de dato y rangos (CHECK) en volúmenes, cantidades y temperatura; unidad_medida definida una sola vez en PARAMETRO_CALIDAD. |
| Completitud | Llaves foráneas NOT NULL y atributos clave del negocio obligatorios (fecha, volumen, cantidad, número de factura). |
| Consistencia | Cada dato se guarda en un solo lugar (3FN/FNBC); los totales de pedido y factura se calculan con el detalle; las llaves foráneas impiden referencias a registros inexistentes. |
| Unicidad | Llaves primarias y alternas evitan duplicar productos, parámetros, recepciones, facturas y asociaciones. |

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
