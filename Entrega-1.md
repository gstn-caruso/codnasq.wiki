# Flujos de navegación
## Agregar confórmeros

1. El administrador ingresa a la ruta `/proteins/new`.
2. Selecciona el archivo CSV que contiene confórmeros.
3. Envía el archivo.
  3.1 El sistema lo redirige a `/proteins/index` donde muestra una lista con todos los code1 de las proteínas.
  3.2 El sistema genera una instancia de `Protein` por cada fila del CSV.

![Subir CSV](https://github.com/gstn-caruso/codnasq/blob/master/docs/cu_admin_sube_csv.png?raw=true)