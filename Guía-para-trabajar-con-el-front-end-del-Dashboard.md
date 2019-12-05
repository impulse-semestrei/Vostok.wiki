# Objetivo
Estandarizar el resultado del trabajo de front-end para asegurar calidad y propio funcionamiento.

# Tener el espacio para crear archivos de HTML
### 1. Si se necesita crear un archivo HTML, debe de ir en el folder del app relevante al HTML.
1. Para hacer esto, diríjase a su aplicación, y cree un nuevo folder llamado "templates". Si ya existe, ábralo.
2. Dentro de ese folder, cree otro folder con el nombre de la aplicación. Si ya existe, ábralo.
3. Crear archivo HTML en ese folder.

![Ejemplo del directorio.](https://i.imgur.com/EVUaXeD.png)


### 2. Si va a trabajar en una funcionalidad del dashboard principal, para un usuario registrado, utilice el template base ya creado.
1. Al crear el HTML, es necesario que incluya las siguientes líneas:

![Líneas dentro del HTML necesarias](https://i.imgur.com/hqRUUa3.png)

Estas líneas permiten que ya utilice el template base, con todos sus estilos, scripts, y formatos.

2. Revisar el template completo, lo puede descargar [aquí](https://drive.google.com/a/itesm.mx/file/d/1rOZU7oL0-V-3OvVjpndtUT0QZmwdRNlH/view?usp=sharing). Al abrir el Template, puede utilizar el menú de la izquierda para explorar las formas, tablas, mapas, fuentes, botones, cards, modals, etc. que ya están creados para poder mantener el mismo estilo en toda la página.

3. Obtenga el código de HTML que necesite del template abriéndolo con cualquier editor de texto y seleccionando la parte que se necesita. Puede encontrar el HTML navegando a:

`Adminto_v3.1 / HTML / dark / dist`

### IMPORTANTE
Si toma parte del template, y además va a utilizar el template base del paso 1, COPIE Y PEGUE los scripts y estilos que se usan en ese HTML, y agréguelos al template base que va a usar.  Los archivos .css se referencian en el `<head>`, en la parte titulada "Plugins css". Los .js se ubican al final de `<body>`, en la parte de "Plugins Js". Siempre recuerde agregar todos los necesarios, pero si ya están incluidos, omita los repetidos. Para agregarlos, cambie el href de la siguiente manera para que funcione con Django. 

Ejemplo:

`<link href="assets/libs/multiselect/multi-select.css"  rel="stylesheet" type="text/css" />`

Cambiarlo a

`<link href="{% static 'dashboard/libs/multiselect/multi-select.css' %}"  rel="stylesheet" type="text/css" />`

### /IMPORTANTE

### 3. Trabajar en el front-end
1. Escriba un título de la funcionalidad dentro de `<h1> </h1>` al principio de el archivo HTML.
2. Agregue un `<div class="container-fluid">` después, para meter el contenido dentro de un espacio que lo abarque todo. Cierre el `<div>` cuando acabe el contenido, o necesite crear una separación entre funcionalidades.

Ejemplo:

![Ejemplo del código](https://i.imgur.com/8Yyl0eg.png) 

Este código se ve así: 

![Resultado del código](https://i.imgur.com/WUVvQ2j.png)

