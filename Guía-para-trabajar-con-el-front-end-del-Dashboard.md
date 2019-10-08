# Tener el espacio para crear archivos de HTML
### 1. Si se necesita crear un archivo HTML, debe de ir en el folder del app relevante al HTML.
1. Para hacer esto, dirígete a tu aplicación, y crea un nuevo folder llamado "templates". Si ya existe, ábrelo.
2. Dentro de ese folder, crea otro folder con el nombre de la aplicación. Si ya existe, ábrelo.
3. Crear archivo HTML en ese folder.

![Ejemplo del directorio.](https://i.imgur.com/EVUaXeD.png)


### 2. Si vas a trabajar en una funcionalidad del dashboard principal, para un usuario registrado, utiliza el template base ya creado.
1. Al crear tu HTML, es necesario que incluyas las siguientes líneas:

![Líneas dentro del HTML necesarias](https://i.imgur.com/hqRUUa3.png)

Estas líneas permiten que ya utilizes el template base, con todos sus estilos, scripts, y formatos.

2. Revisar el template completo, lo puedes descargar [aquí](https://drive.google.com/a/itesm.mx/file/d/1rOZU7oL0-V-3OvVjpndtUT0QZmwdRNlH/view?usp=sharing). Al abrir el Template, puedes utilizar el menú de la izquierda para explorar las formas, tablas, mapas, fuentes, botones, cards, modals, etc. que ya están creados para poder mantener el mismo estilo en toda la página.

3. Obten el código de HTML que necesites del template abriéndolo con cualquier editor de texto y seleccionando la parte que se necesita. Puedes encontrar el HTML navegando a:

`Adminto_v3.1 / HTML / dark / dist`

### IMPORTANTE
Si tomas parte del template, y además vas a utilizar el template base del paso 1, COPIA Y PEGA los scripts y estilos que se usan en ese HTML, y agrégalos al template base que vas a usar.  Los archivos .css se referencian en el `<head>`, en la parte titulada "Plugins css". Los .js se ubican al final de `<body>`, en la parte de "Plugins Js". Siempre recuerda agregar todos los necesarios, pero si ya están incluidos, omite los repetidos. Para agregarlos, cambia el href para que funcione con Django. 

Ejemplo:

`<link href="assets/libs/multiselect/multi-select.css"  rel="stylesheet" type="text/css" />`

Cambiarlo a

`<link href="{% static 'dashboard/libs/multiselect/multi-select.css' %}"  rel="stylesheet" type="text/css" />`

### /IMPORTANTE

### 3. Trabajar en tu front-end
1. Ten un título de la funcionalidad dentro de `<h1> </h1>` al principio de tu archivo HTML.
2. Agrega un `<div class="container-fluid">` después, para meter el contenido dentro de un espacio que lo abarque todo. Cierra el `<div>` cuando acabe tu contenido, o necesites crear una separación entre funcionalidades.

Ejemplo:

![Ejemplo del código](https://i.imgur.com/8Yyl0eg.png) 

Este código se ve así: 

![Resultado del código](https://i.imgur.com/WUVvQ2j.png)

