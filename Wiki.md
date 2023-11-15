Proyecto por Simón Betancur, Dónovan Castrillón y Juan Camilo Salazar

El proyecto que estamos proponiendo es la creación de una plataforma web dedicada a la comercialización y promoción de productos ganaderos, así como la organización y divulgación de eventos relacionados con la ganadería.


[Entregable](https://eafit-my.sharepoint.com/:w:/g/personal/sbetancurb_eafit_edu_co/Ed6GRxwCUKNNua0x9g-Js-cBc7SuWnDzCqGSUAsAd8fZ2w?e=Nd42XZ)

[Estilo de programación](https://github.com/juan-c-s/ganaderapp/wiki/Gu%C3%ADa-de-estilo-de-programaci%C3%B3n)

[Reglas](https://github.com/juan-c-s/ganaderapp/wiki/Reglas-de-Programaci%C3%B3n) 

[Manejo de Tareas con Notion](https://www.notion.so/79c1afab2f7b4fe4aa1d0691c9f999f9?v=946df1e903854cc1bfe3285a6733c541) 

4 Funcionalidades interesantes:

Buscar eventos que ocurran en una fecha
resources/views/event/event/index.blade.php (linea 5 - 8)
public/js/event/filterByDate.js
routes/api.php
app/Http/Controllers/api/EventApiController.php

Middleware para que solo el creador y el admin puedan actualizar y borrar los productos
app/Http/Middleware/ProductOwnerMiddleware.php
resources/views/product/show.blade.php (línea 34 - 50)

Para cada Evento, se guarda el clima del lugar asociado
/Users/juancamilosalazar/Desktop/si/Universidad/VII/Topicos Software/ganaderapp/app/Http/Controllers/EventController.php


Buscar Productos por supplier
resources/views/product/index.blade.php (linea 9-12)
public/js/product/filterBySupplier.js
routes/api.php
app/Http/Controllers/api/ProductApiController.php