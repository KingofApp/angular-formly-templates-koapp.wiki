# Cómo actualizar el proyecto para que se vean los cambios en Builder
=====================================================================

**En formly-koapp**

1. Crear una nueva release con GitFlow
2. Actualizar en el fichero packages.json la versión del paquete
3. Ejecutar por consola el comando `npm run build:prod`
4. Hacer commit con los cambio y cerrar la release

**En builder.kingofapp.com**

1. Modificar en el fichero bower.json la versión de del paquete _angular-formly-templates-koapp_
2. Hacer commit para forzar que carge la nueva versión de la librería
3. Si deseamos llevar los cambios a producción, hacemos una nueva release.