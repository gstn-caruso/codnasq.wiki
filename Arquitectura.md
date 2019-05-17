![](https://github.com/gstn-caruso/codnasq/raw/master/docs/arquitectura.jpg)

1. En cada commit nuevo, Gitlab ci genera:
- Una imagen docker que hereda de la imagen de CodnasQ (la cual contiene la base de datos), con el código nuevo.
- La imagen de CodnasQ hereda a su vez de una imagen que contiene cuis web.

2. Una vez finaliza el build de la imagen docker con el código nuevo, Gitlab ci envía la imagen a Heroku, y esta pasa a estar accesible.


## Detalles internos de CodnasQ

Los objetos principales de la aplicación son los Conformers, ellos se agrupan en Clusters, y queremos realizar mediciones de la comparación entre cada conformer que forma parte de un mismo Cluster, estas relaciones las llamamos ProteinPair.

La persistencia de cada uno de estos objetos la manejamos mediante repositorios. Estos repositorios simplemente mantienen los objetos en la imagen de Cuis. Por el momento es suficiente, ya que no se realiza ninguna tarea que requiera escritura o transacciones.