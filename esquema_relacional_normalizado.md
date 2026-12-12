# Esquema relacional normalizado y justificación técnica

**Asignatura:** Modelado y Construcción de Bases de Datos Relacionales (Saber 1) · TID-A2  
**Docente:** Paola Andrea Bedoya Toro  
**Grupo / integrantes:** Brian Salazar, Samuel Pava, Dilann Belalcazar

---

## 1. Del MER al modelo relacional

Se aplican las reglas de mapeo al MER preliminar: cada entidad pasa a ser una relación (tabla), la llave foránea se ubica según la cardinalidad y cada relación N:M se convierte en una tabla intermedia.

| Regla de mapeo | Aplicación al MER | Resultado |
|---|---|---|
| Entidad fuerte → relación | Las 13 entidades del MER tienen identificador propio; no hay entidades débiles. | PRODUCTOR, FINCA, CENTRO_ACOPIO, TANQUE, RECEPCION, PRUEBA_CALIDAD, LOTE_PRODUCCION, PRODUCTO, LOTE_PRODUCTO, INVENTARIO, CLIENTE, PEDIDO, ENTREGA |
| Relación 1:N → llave foránea en el lado N | Las 11 relaciones 1:N del MER: posee, tiene, origina, almacena, se somete a, da origen a, genera, se presenta en, se registra en, realiza, se atiende con. | FINCA.id_productor, TANQUE.id_centro, RECEPCION.id_finca, RECEPCION.id_tanque, PRUEBA_CALIDAD.id_recepcion, LOTE_PRODUCCION.id_recepcion, LOTE_PRODUCTO.id_lote, LOTE_PRODUCTO.id_producto, INVENTARIO.id_lote_producto, PEDIDO.id_cliente, ENTREGA.id_pedido |
| Relación N:M → tabla intermedia con llave compuesta | incluye (PEDIDO–PRODUCTO) y despacha (ENTREGA–LOTE_PRODUCTO). | DETALLE_PEDIDO (id_pedido, id_producto) y DETALLE_ENTREGA (id_entrega, id_lote_producto) |
| Participación total del lado N → llave foránea NOT NULL | Toda recepción tiene finca y tanque, todo lote tiene recepción, todo pedido tiene cliente, etc. | Todas las llaves foráneas del esquema |
| Atributo compuesto → atributos atómicos | La ubicación de la finca y del centro de acopio se separa en componentes con significado propio. | FINCA.municipio y vereda; CENTRO_ACOPIO.municipio |
| Atributo multivaluado → relación aparte | Ningún atributo del MER es multivaluado: se registra un teléfono de contacto por productor. Si se requieren varios, se crea PRODUCTOR_TELEFONO (id_productor, telefono). | Sin cambios |
| Normalización (sección 3) | Al revisar las dependencias, el parámetro de calidad se separa de la prueba. | Nueva relación PARAMETRO_CALIDAD |

## 2. Esquema relacional

El esquema resultante tiene 16 relaciones: las 13 entidades del MER, PARAMETRO_CALIDAD (que sale de la normalización) y las dos tablas intermedias. Se indica la llave primaria, las llaves foráneas con la relación que referencian y las restricciones propias de cada una.

| Relación | Llave primaria | Llaves foráneas | Otros atributos | Restricciones |
|---|---|---|---|---|
| PRODUCTOR | id_productor | — | nombre_productor, direccion_productor, telefono_productor | nombre_productor NOT NULL |
| FINCA | id_finca | id_productor → PRODUCTOR | nombre_finca, municipio, vereda, produccion_diaria, condiciones_entrega | id_productor NOT NULL; produccion_diaria ≥ 0 |
| CENTRO_ACOPIO | id_centro | — | nombre_centro, municipio | nombre_centro NOT NULL |
| TANQUE | id_tanque | id_centro → CENTRO_ACOPIO | capacidad_litros | id_centro NOT NULL; capacidad_litros > 0 |
| RECEPCION | id_recepcion | id_finca → FINCA; id_tanque → TANQUE | fecha_hora_recepcion, volumen_litros, temperatura_carga | FK NOT NULL; UNIQUE (id_tanque, fecha_hora_recepcion); volumen_litros > 0 |
| PARAMETRO_CALIDAD | id_parametro | — | nombre_parametro, tipo_prueba, unidad_medida | nombre_parametro UNIQUE; tipo_prueba ∈ {fisicoquímica, microbiológica} |
| PRUEBA_CALIDAD | id_prueba | id_recepcion → RECEPCION; id_parametro → PARAMETRO_CALIDAD | valor, fecha_prueba | FK NOT NULL |
| LOTE_PRODUCCION | id_lote | id_recepcion → RECEPCION | fecha_lote, volumen_litros, tipo_leche | id_recepcion NOT NULL; volumen_litros > 0 |
| PRODUCTO | id_producto | — | codigo_producto, nombre_producto, tipo_producto, presentacion | codigo_producto UNIQUE NOT NULL |
| LOTE_PRODUCTO | id_lote_producto | id_lote → LOTE_PRODUCCION; id_producto → PRODUCTO | cantidad_producida, fecha_vencimiento | UNIQUE (id_lote, id_producto); cantidad_producida > 0 |
| INVENTARIO | id_inventario | id_lote_producto → LOTE_PRODUCTO | ubicacion_almacenamiento, cantidad_disponible | UNIQUE (id_lote_producto, ubicacion_almacenamiento); cantidad_disponible ≥ 0 |
| CLIENTE | id_cliente | — | nombre_cliente, tipo_cliente | tipo_cliente ∈ {supermercado, tienda, institución} |
| PEDIDO | id_pedido | id_cliente → CLIENTE | fecha_pedido | id_cliente NOT NULL |
| DETALLE_PEDIDO | (id_pedido, id_producto) | id_pedido → PEDIDO; id_producto → PRODUCTO | cantidad, precio_unitario | cantidad > 0; precio_unitario ≥ 0 |
| ENTREGA | id_entrega | id_pedido → PEDIDO | fecha_entrega | id_pedido NOT NULL |
| DETALLE_ENTREGA | (id_entrega, id_lote_producto) | id_entrega → ENTREGA; id_lote_producto → LOTE_PRODUCTO | cantidad_entregada | cantidad_entregada > 0 |

## 3. Dependencias, anomalías y formas normales

### 3.1 Relación inicial sin normalizar

Para analizar las dependencias se parte de una sola relación que reúne el recorrido de trazabilidad hacia atrás (RI-02): de cada producto entregado hasta la finca y el productor de origen de su leche.

```
R(id_entrega, id_lote_producto, id_lote, id_producto, nombre_producto, id_recepcion, fecha_hora_recepcion, id_tanque, id_centro, nombre_centro, id_finca, nombre_finca, id_productor, nombre_productor, cantidad_entregada)
```

Llave: (id_entrega, id_lote_producto). Las dependencias funcionales son:

| Código | Dependencia funcional |
|---|---|
| DF1 | (id_entrega, id_lote_producto) → cantidad_entregada |
| DF2 | id_lote_producto → id_lote, id_producto |
| DF3 | id_producto → nombre_producto |
| DF4 | id_lote → id_recepcion |
| DF5 | id_recepcion → fecha_hora_recepcion, id_tanque, id_finca |
| DF6 | id_tanque → id_centro |
| DF7 | id_centro → nombre_centro |
| DF8 | id_finca → nombre_finca, id_productor |
| DF9 | id_productor → nombre_productor |

Por transitividad: id_lote_producto → id_lote → id_recepcion → id_finca → id_productor → nombre_productor.

### 3.2 Anomalías de la relación inicial

| Anomalía | Efecto en R |
|---|---|
| Inserción | No se puede registrar una finca, un tanque, un centro o un producto nuevo hasta que exista una entrega, porque la llave exige id_entrega e id_lote_producto. |
| Actualización | El nombre de un productor se repite en una fila por cada producto entregado de cada lote de sus fincas; si se cambia en una sola fila, la información queda contradictoria. |
| Eliminación | Al borrar la única entrega que incluye un lote se pierde también su recepción, tanque y finca de origen, justo lo que la trazabilidad necesita conservar. |

### 3.3 Normalización paso a paso

| Forma normal | Análisis y resultado |
|---|---|
| 1FN | Todos los atributos de R son atómicos y la relación tiene llave definida. Ya cumple 1FN (la ubicación se descompuso en municipio y vereda; el teléfono es un solo valor). |
| 2FN | DF2 a DF9 dependen solo de id_lote_producto, que es una parte de la llave compuesta (dependencias parciales). Solo cantidad_entregada depende de la llave completa. Se separa DETALLE_ENTREGA (id_entrega, id_lote_producto, cantidad_entregada); el resto queda en R2 con llave id_lote_producto. |
| 3FN | En R2 hay dependencias transitivas: un atributo no clave determina a otros (id_producto, id_lote, id_recepcion, id_tanque, id_centro, id_finca, id_productor). Cada determinante se convierte en llave primaria de su propia relación y queda como llave foránea en la relación que lo referencia. Resultado: LOTE_PRODUCTO, PRODUCTO, LOTE_PRODUCCION, RECEPCION, TANQUE, CENTRO_ACOPIO, FINCA y PRODUCTOR. |
| FNBC | En todas las relaciones resultantes cada determinante es llave candidata (sección 3.6), por lo que el esquema cumple FNBC. |

La descomposición es sin pérdida de información: cada separación se hizo por una dependencia cuyo determinante pasa a ser llave, así que la reunión por llave foránea reconstruye R sin tuplas espurias. También preserva las dependencias: DF1 a DF9 quedan cada una dentro de una relación del esquema.

### 3.4 Segundo caso: calidad de la leche

En la relación inicial de pruebas PRUEBA_CALIDAD (id_prueba, id_recepcion, parametro, tipo_prueba, unidad_medida, valor, fecha_prueba) un parámetro se mide siempre con la misma unidad y pertenece a un solo tipo de prueba: parametro → tipo_prueba, unidad_medida. Como parametro no es llave, hay una dependencia transitiva (id_prueba → parametro → tipo_prueba) que incumple 3FN y repite el tipo y la unidad en cada prueba.

Se separa PARAMETRO_CALIDAD (id_parametro, nombre_parametro, tipo_prueba, unidad_medida) y PRUEBA_CALIDAD queda con id_parametro como llave foránea. Así la unidad o el tipo se corrigen en un solo lugar y se pueden registrar parámetros nuevos antes de la primera prueba.

### 3.5 Decisiones de diseño relacionadas con 2FN y 3FN

- precio_unitario está en DETALLE_PEDIDO y no en PRODUCTO: es el precio pactado de ese producto en ese pedido, así que depende de la llave completa (id_pedido, id_producto). Si dependiera solo de id_producto sería una dependencia parcial y debería ir en PRODUCTO.
- valor_total no se almacena en PEDIDO: se calcula con cantidad × precio_unitario y guardarlo crearía un dato derivado que puede contradecir al detalle.
- fecha_vencimiento está en LOTE_PRODUCTO y no en INVENTARIO: depende del lote del producto, no de la ubicación ni de la cantidad en bodega.
- fecha_hora_recepcion registra fecha y hora para que (id_tanque, fecha_hora_recepcion) sea llave alterna y la llave común de trazabilidad (lote, tanque, fecha de recepción) identifique una sola recepción.

### 3.6 Verificación de dependencias y forma normal por relación

| Relación | Dependencias funcionales | Forma normal |
|---|---|---|
| PRODUCTOR | id_productor → nombre_productor, direccion_productor, telefono_productor | FNBC |
| FINCA | id_finca → id_productor, nombre_finca, municipio, vereda, produccion_diaria, condiciones_entrega | FNBC |
| CENTRO_ACOPIO | id_centro → nombre_centro, municipio | FNBC |
| TANQUE | id_tanque → id_centro, capacidad_litros | FNBC |
| RECEPCION | id_recepcion → id_finca, id_tanque, fecha_hora_recepcion, volumen_litros, temperatura_carga; (id_tanque, fecha_hora_recepcion) → id_recepcion | FNBC (ambos determinantes son llaves candidatas) |
| PARAMETRO_CALIDAD | id_parametro → nombre_parametro, tipo_prueba, unidad_medida; nombre_parametro → id_parametro | FNBC |
| PRUEBA_CALIDAD | id_prueba → id_recepcion, id_parametro, valor, fecha_prueba | FNBC |
| LOTE_PRODUCCION | id_lote → id_recepcion, fecha_lote, volumen_litros, tipo_leche | FNBC |
| PRODUCTO | id_producto → codigo_producto, nombre_producto, tipo_producto, presentacion; codigo_producto → id_producto | FNBC |
| LOTE_PRODUCTO | id_lote_producto → id_lote, id_producto, cantidad_producida, fecha_vencimiento; (id_lote, id_producto) → id_lote_producto | FNBC |
| INVENTARIO | id_inventario → id_lote_producto, ubicacion_almacenamiento, cantidad_disponible; (id_lote_producto, ubicacion_almacenamiento) → id_inventario | FNBC |
| CLIENTE | id_cliente → nombre_cliente, tipo_cliente | FNBC |
| PEDIDO | id_pedido → id_cliente, fecha_pedido | FNBC |
| DETALLE_PEDIDO | (id_pedido, id_producto) → cantidad, precio_unitario | FNBC |
| ENTREGA | id_entrega → id_pedido, fecha_entrega | FNBC |
| DETALLE_ENTREGA | (id_entrega, id_lote_producto) → cantidad_entregada | FNBC |

No se aplica desnormalización: ninguna consulta requerida (RI-01 a RI-09) lo exige. Si más adelante una consulta frecuente necesitara reunir muchas tablas, se resolvería con una vista, sin duplicar datos.

## 4. Criterios de integridad y calidad

### 4.1 Restricciones de integridad

| Tipo | Criterio |
|---|---|
| Entidad | Toda llave primaria es única y NOT NULL. Llaves alternas con UNIQUE: PRODUCTO.codigo_producto, PARAMETRO_CALIDAD.nombre_parametro, (id_tanque, fecha_hora_recepcion), (id_lote, id_producto) e (id_lote_producto, ubicacion_almacenamiento). |
| Referencial | Las 16 llaves foráneas del esquema usan ON DELETE RESTRICT y ON UPDATE RESTRICT: no se permiten valores huérfanos ni eliminaciones en cascada, para no perder el recorrido de la leche. |
| Dominio | volumen_litros, capacidad_litros, cantidad_producida, cantidad, cantidad_entregada > 0; cantidad_disponible, precio_unitario y produccion_diaria ≥ 0; tipo_prueba ∈ {fisicoquímica, microbiológica}; tipo_cliente ∈ {supermercado, tienda, institución}; temperatura_carga dentro del rango que defina el laboratorio. |
| Definidas por el usuario | (1) fecha_vencimiento ≥ fecha_lote. (2) El producto de un lote entregado debe estar en el detalle del mismo pedido. (3) Lo entregado de un lote_producto no supera lo producido. (4) fecha_entrega ≥ fecha_pedido. (5) La suma de volumen_litros de los lotes de una recepción no supera el volumen de esa recepción. Se validan con triggers o desde la aplicación. |

### 4.2 Calidad de los datos

| Dimensión | Cómo la garantiza el esquema |
|---|---|
| Exactitud | Tipos de dato y rangos (CHECK) en volúmenes, cantidades y temperatura; unidad_medida definida una sola vez en PARAMETRO_CALIDAD. |
| Completitud | Llaves foráneas NOT NULL y atributos clave del negocio obligatorios (fecha, volumen, cantidad). |
| Consistencia | Cada dato se guarda en un solo lugar (3FN/FNBC) y las llaves foráneas impiden referencias a registros inexistentes. |
| Unicidad | Llaves primarias y llaves alternas evitan duplicar productos, parámetros, recepciones y asociaciones. |

## 5. Diagrama del esquema relacional

```mermaid
erDiagram
    direction LR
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
    PARAMETRO_CALIDAD ||--o{ PRUEBA_CALIDAD : "se mide en"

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
    PARAMETRO_CALIDAD {
        int id_parametro PK
        string nombre_parametro UK
        string tipo_prueba
        string unidad_medida
    }
    PRUEBA_CALIDAD {
        int id_prueba PK
        int id_recepcion FK
        int id_parametro FK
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
        string ubicacion_almacenamiento
        float cantidad_disponible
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
