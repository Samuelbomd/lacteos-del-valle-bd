# Documento de requerimientos y MER preliminar

**Asignatura:** Modelado y Construcción de Bases de Datos Relacionales (Saber 1) · TID-A1  
**Docente:** Paola Andrea Bedoya Toro  
**Grupo / integrantes:** Brian Salazar, Samuel Pava, Dilann Belalcazar

# 1. Contexto y problema

Lácteos del Valle S.A.S. (empresa ficticia del Valle del Cauca) se dedica al acopio, procesamiento, transformación y comercialización de leche y sus derivados. Trabaja con productores de varios municipios, centros de acopio, una planta de procesamiento y una red de distribución (supermercados, tiendas, clientes e instituciones).

**Problema.** La información de la cadena de producción y comercialización está fragmentada, hay falta de interoperabilidad entre sistemas y limitaciones de infraestructura. Esto dificulta la trazabilidad de la leche, limita el análisis de calidad y eficiencia, y reduce la capacidad de decidir con información confiable y oportuna.

# 2. Reglas de negocio, actores y requerimientos

## 2.1 Reglas de negocio

| **Código** | **Regla**                                                                                                                               |
|------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| R1         | Cada producto debe tener un código único de identificación.                                                                             |
| R2         | Toda recepción de leche registra fecha y cantidad.                                                                                      |
| R3         | Cada finca pertenece a un productor; un productor puede tener varias fincas.                                                            |
| R4         | Cada tanque pertenece a un solo centro de acopio.                                                                                       |
| R5         | Cada pedido se asocia con un cliente identificable.                                                                                     |
| R6         | Un cliente puede tener muchos pedidos.                                                                                                  |
| R7         | Cada despacho permite identificar qué productos y qué cantidades salieron.                                                              |
| R8         | Una recepción exige una o varias pruebas de calidad.                                                                                    |
| R9         | Una producción se abastece de una recepción de leche; una recepción puede abastecer varias producciones.                                |
| R10        | Una producción genera uno o varios lotes de producto; cada lote de producto corresponde a un solo producto.                             |
| R11        | Un pedido incluye uno o varios productos y un producto puede estar en varios pedidos.                                                   |
| R12        | Cada producción debe rastrearse hasta su recepción, tanque y fecha de recepción: PRODUCCION → RECEPCION (id_tanque, fecha_recepcion).   |
| R13        | Cada registro de inventario indica qué producto de qué lote, la cantidad disponible y su ubicación; el vencimiento se obtiene del lote. |
| R14        | Un pedido se despacha desde el inventario: se registra qué cantidad de qué producto-lote salió para ese pedido.                         |
| R15        | Cada pedido genera una factura y cada factura corresponde a un solo pedido.                                                             |


## 2.2 Matriz de actores

| **Actor**              | **Necesidad de información**                                   | **Entidades candidatas**            | **Reglas**                |
|------------------------|----------------------------------------------------------------|-------------------------------------|---------------------------|
| Productor / finca      | Producción diaria, ubicación, condiciones de entrega           | PRODUCTOR, FINCA                    | R3                        |
| Centro de acopio       | Cantidades, fechas, rutas y registros de recepción; tanques    | CENTRO_ACOPIO, TANQUE, RECEPCION    | R2, R4, R12               |
| Laboratorio de calidad | Pruebas fisicoquímicas y microbiológicas, temperatura          | PRUEBA_CALIDAD                      | R8                        |
| Planta de producción   | Lotes, insumos, productos terminados, rendimiento              | PRODUCCION, PRODUCTO, LOTE_PRODUCTO | R1, R9, R10               |
| Bodega / inventarios   | Existencias, almacenamiento, vencimientos                      | INVENTARIO                          | R13                       |
| Ventas y distribución  | Pedidos, clientes, despachos, facturas, ventas                 | CLIENTE, PEDIDO, FACTURA            | R5, R6, R7, R11, R14, R15 |
| Gerencia               | Trazabilidad y decisiones con información confiable y oportuna | No es entidad: consume los datos    | R12                       |

## 2.3 Requerimientos de información

Preguntas que la base de datos debe poder responder; más adelante se traducen en consultas SQL.

| **Código** | **La base debe permitir…**                                                                                               | **Entidades involucradas**                                                                                             |
|------------|--------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| RI-01      | Trazabilidad hacia adelante: dado un lote, saber qué clientes recibieron productos de ese lote.                          | PRODUCCION, LOTE_PRODUCTO, INVENTARIO, DETALLE_DESPACHO, PEDIDO, CLIENTE                                               |
| RI-02      | Trazabilidad hacia atrás: dado un producto despachado, saber de qué producción, recepción, tanque y finca vino la leche. | DETALLE_DESPACHO, INVENTARIO, LOTE_PRODUCTO, PRODUCCION, RECEPCION, TANQUE, FINCA, PRODUCTOR                           |
| RI-03      | Conocer las condiciones de temperatura de la leche usada en una producción.                                              | RECEPCION (temperatura_carga); lecturas continuas del tanque en la base no relacional, enlazadas por id_tanque y fecha |
| RI-04      | Consultar resultados de calidad por recepción, finca o productor.                                                        | PRUEBA_CALIDAD, RECEPCION, FINCA, PRODUCTOR                                                                            |
| RI-05      | Consultar el volumen acopiado por finca, productor, centro de acopio y periodo.                                          | RECEPCION, FINCA, PRODUCTOR, TANQUE, CENTRO_ACOPIO                                                                     |
| RI-06      | Calcular el rendimiento de una producción (litros usados frente a unidades producidas).                                  | PRODUCCION, LOTE_PRODUCTO                                                                                              |
| RI-07      | Consultar existencias por producto y lote, y productos próximos a vencer.                                                | INVENTARIO, LOTE_PRODUCTO, PRODUCTO                                                                                    |
| RI-08      | Consultar pedidos y ventas por cliente, producto y periodo.                                                              | CLIENTE, PEDIDO, DETALLE_PEDIDO, PRODUCTO, FACTURA                                                                     |
| RI-09      | Saber qué productos y cantidades se despacharon para cada pedido y de qué lote salieron.                                 | PEDIDO, DETALLE_DESPACHO, INVENTARIO, LOTE_PRODUCTO                                                                    |
| RI-10      | Consultar la factura de cada pedido y los pedidos que aún no tienen factura.                                             | PEDIDO, FACTURA                                                                                                        |


## 2.4 Elementos que no son entidades

- Informe de laboratorio: es un documento generado a partir de PRUEBA_CALIDAD.

- Reportes de ventas e inventario: resultado de consultas sobre PEDIDO, DETALLE_PEDIDO, FACTURA e INVENTARIO.

- Gerencia: es un actor que consume información, no un registro del negocio.

# 3. MER preliminar

## 3.1 Diagrama en notación Chen

![MER preliminar en notación Chen](img/mer_chen.svg)

La versión en Mermaid, con las tablas intermedias y las llaves foráneas, está en [diagrama_MER.md](diagrama_MER.md).

## 3.2 Entidades y atributos

| **Entidad**                       | **Atributos**                                                                                                                              |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| PRODUCTOR                         | id_productor (PK), nombre, dirección, teléfono                                                                                             |
| FINCA                             | id_finca (PK), id_productor (FK), nombre, ubicación, producción diaria, condiciones de entrega                                             |
| CENTRO_ACOPIO                     | id_centro (PK), nombre, ubicación                                                                                                          |
| TANQUE                            | id_tanque (PK), id_centro (FK), capacidad en litros                                                                                        |
| RECEPCION                         | id_recepcion (PK), id_finca (FK), id_tanque (FK), fecha, volumen en litros, temperatura de carga                                           |
| PRUEBA_CALIDAD                    | id_prueba (PK), id_recepcion (FK), tipo de prueba, parámetro, valor, fecha                                                                 |
| PRODUCCION                        | id_produccion (PK), id_recepcion (FK), fecha, volumen de leche usado en litros, tipo de leche                                              |
| PRODUCTO                          | id_producto (PK), código (único), nombre, tipo, presentación                                                                               |
| LOTE_PRODUCTO                     | id_lote_producto (PK), id_produccion (FK), id_producto (FK), cantidad producida, fecha de vencimiento. Única: (id_produccion, id_producto) |
| INVENTARIO                        | id_inventario (PK), id_lote_producto (FK), cantidad disponible, ubicación de almacenamiento                                                |
| CLIENTE                           | id_cliente (PK), nombre, tipo de cliente (supermercado, tienda, institución)                                                               |
| PEDIDO                            | id_pedido (PK), id_cliente (FK), fecha                                                                                                     |
| DETALLE_PEDIDO (asociativa N:M)   | id_pedido (PK, FK), id_producto (PK, FK), cantidad, precio unitario                                                                        |
| FACTURA                           | id_factura (PK), id_pedido (FK, único), número de factura (único), fecha de emisión                                                        |
| DETALLE_DESPACHO (asociativa N:M) | id_pedido (PK, FK), id_inventario (PK, FK), cantidad despachada, fecha de despacho                                                         |

## 3.3 Relaciones y cardinalidades justificadas

Cada asociación se justifica con una regla. Las cardinalidades se leen de A hacia B.

| **#** | **Relación**   | **A**         | **Card.** | **B**                             | **Regla** |
|--------|----------------|---------------|-----------|-----------------------------------|-----------|
| 1      | posee          | PRODUCTOR     | 1:N       | FINCA                             | R3        |
| 2      | tiene          | CENTRO_ACOPIO | 1:N       | TANQUE                            | R4        |
| 3      | origina        | FINCA         | 1:N       | RECEPCION                         | R2        |
| 4      | almacena       | TANQUE        | 1:N       | RECEPCION                         | R12       |
| 5      | exige          | RECEPCION     | 1:N       | PRUEBA_CALIDAD                    | R8        |
| 6      | abastece       | RECEPCION     | 1:N       | PRODUCCION                        | R9        |
| 7      | genera         | PRODUCCION    | 1:N       | LOTE_PRODUCTO                     | R10       |
| 8      | clasifica      | PRODUCTO      | 1:N       | LOTE_PRODUCTO                     | R1        |
| 9      | alimenta       | LOTE_PRODUCTO | 1:N       | INVENTARIO                        | R13       |
| 10     | realiza        | CLIENTE       | 1:N       | PEDIDO                            | R5, R6    |
| 11     | incluye        | PEDIDO        | N:M       | PRODUCTO (vía DETALLE_PEDIDO)     | R11       |
| 12     | despacha       | PEDIDO        | N:M       | INVENTARIO (vía DETALLE_DESPACHO) | R7, R14   |
| 13     | requiere       | PEDIDO        | 1:1       | FACTURA                           | R15       |

**Camino de trazabilidad hacia adelante (RI-01):** PRODUCCION → LOTE_PRODUCTO → INVENTARIO → DETALLE_DESPACHO → PEDIDO → CLIENTE.

**Camino hacia atrás (RI-02):** DETALLE_DESPACHO → INVENTARIO → LOTE_PRODUCTO → PRODUCCION → RECEPCION → (TANQUE, FINCA → PRODUCTOR).

La llave común (producción, tanque, fecha de recepción) se reconstruye con PRODUCCION.id_produccion, RECEPCION.id_tanque y RECEPCION.fecha_recepcion.

## 3.4 Decisiones de modelado y su justificación

| **Decisión**                                                                                       | **Justificación**                                                                                                                                                                        | **Alternativa**                                                                           |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Se separa PRODUCTO (catálogo y presentación) de LOTE_PRODUCTO (lo producido en una producción).    | Sin esa separación el producto se repite por lote y no hay dónde guardar cantidad y vencimiento sin duplicar datos (3FN). El despacho necesita llegar al lote para responder RI-01.      | Dejar id_produccion en PRODUCTO; obliga a una fila de producto por producción.            |
| El despacho es N:M entre PEDIDO e INVENTARIO, con DETALLE_DESPACHO. No existe una entidad ENTREGA. | Un pedido sale de varios registros de inventario y un registro de inventario puede atender varios pedidos. Así se descuenta la existencia y se llega al lote para RI-01.                 | Mantener ENTREGA como entidad entre PEDIDO y el lote; agrega una tabla sin datos propios. |
| valor_total no se guarda en PEDIDO ni en FACTURA.                                                  | Se calcula con cantidad × precio_unitario; guardarlo crea una dependencia derivada que puede contradecir al detalle.                                                                     | Guardarlo como campo calculado si la docente lo exige.                                    |
| fecha_vencimiento está en LOTE_PRODUCTO y no en INVENTARIO.                                        | Depende del lote-producto, no de la ubicación ni de la cantidad en bodega (3FN).                                                                                                         | Repetirlo en INVENTARIO.                                                                  |
| LOTE_PRODUCCION se renombra PRODUCCION.                                                            | PRODUCCION es el proceso (recibe la leche y genera productos) y LOTE_PRODUCTO es el resultado (cantidad y vencimiento). Con el nombre anterior las dos entidades parecían la misma cosa. | Mantener LOTE_PRODUCCION junto a LOTE_PRODUCTO.                                           |
| FACTURA es una entidad 1:1 con PEDIDO.                                                             | Cada pedido necesita su factura. Separarla permite guardar número y fecha de emisión sin mezclarlos con los datos del pedido.                                                            | Guardar número y fecha de factura como campos de PEDIDO.                                  |
