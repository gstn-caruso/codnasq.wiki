## Flujo de desarrollo
_Aún no implementado_

![](https://github.com/gstn-caruso/codnasq/raw/master/docs/arquitectura.jpg)

1. En cada commit nuevo, Gitlab ci genera:
- Una imagen docker que hereda de la imagen de CodnasQ (la cual contiene la base de datos), con el código nuevo.
- La imagen de CodnasQ hereda a su vez de una imagen que contiene cuis web.

2. Una vez finaliza el build de la imagen docker con el código nuevo, Gitlab ci envía la imagen a Heroku, y esta pasa a estar accesible.

## Detalles internos de CodnasQ

Los objetos principales de la aplicación son los Conformers, ellos se agrupan en Clusters, y queremos realizar mediciones de la comparación entre cada conformer que forma parte de un mismo Cluster, estas relaciones las llamamos ConformerPair.

La persistencia de cada uno de estos objetos la manejamos mediante repositorios. Estos repositorios mantienen los objetos en la imagen de Cuis. Por el momento es suficiente, ya que no se realiza ninguna tarea que requiera escritura o transacciones.

## Detalle de una query
### Detalles de Cluster
La página del detalle de un Cluster es generada de la siguiente manera:

![recorrido cluster show request](https://github.com/gstn-caruso/codnasq/blob/master/docs/cluster_show.png?raw=true)

La request es enviada a http://ufq.unq.edu.ar, url resuelta a un servidor dentro de la red de la UNQ, luego cuis-web renderiza la vista, envía el HTML y en los headers incluye información para que el cliente pueda realizar dos requests más para mostrar la vista 3D de los PDB superpuestos de los conformeros que componen el par máximo por RMSD.

Los PDB son enviados también por cuis-web, dado que han sido alineados específicamente para cada comparación.
