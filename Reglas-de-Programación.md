## Reglas para Controladores
1. **Evitar Echos:** Nunca utilizar 'echo' o 'print' dentro de un controlador. Todo dato que necesite ser enviado a la vista debe pasar como un parámetro por el controlador.
2. **Responsabilidad Única:** Cada controlador debe tener una responsabilidad única.
3. **Interacción con la Vista:** Los controladores deben pasar los datos a la vistas utilizando la función 'view()', si son muchos datos pasar un arreglo con llaves 'viewData'.
4. **Uso de Request:** Utilizar clase 'Request' para acceder y validar los datos de entrada.

## Reglas para Modelos
1. **Nomenclatura:** Los nombres de los modelos deben estar en singular.
2. **Relaciones:** Definir las relaciones 'hasOne', 'hasMany', 'belongsTo', etc, en los modelos para expresar conexiones entre diferentes entidades.
3. **Lógica de Negocio:** Mantener la lógica de negocio dentro de los modelos, no en los controladores ni las vistas.

## Reglas para Vistas
1. **Uso de Blade:** Todas las vistas deben usar Blade y guardar los archivos con la estención '.blade.php'.
2. **Extensión de Layout:** Toda vista debe extender del layout principal.
3. **Evitar PHP Crudo:** Nunca abrir etiquetas PHP dentro de las vistas Blade.

## Reglas para Rutas
1. **Asociación con Controladores:** Todas las rutas deben estar asociadas a un controlador. No implementar lógica de la aplicación directamente en las rutas.
2. **Nombramiento Consistente:** Seguir un esquema de nombramiento consistente para las rutas.





