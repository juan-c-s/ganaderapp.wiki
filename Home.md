Wiki

[Entregable](https://eafit-my.sharepoint.com/:w:/g/personal/sbetancurb_eafit_edu_co/Ed6GRxwCUKNNua0x9g-Js-cBc7SuWnDzCqGSUAsAd8fZ2w?e=Nd42XZ)
[Estilo de programación](https://docs.google.com/document/d/1fHbAGjj9BOoHhTx0iBzj0MRfmZMtTli_a5JKGyBzV14/edit?usp=sharing) 
[Reglas](https://docs.google.com/document/d/1QSxHP9R8cpuNaUWC2CXWYVUqbDgXw_K9LkiwZsBXHEA/edit?usp=sharing) 
[Manejo de Tareas con Notion](https://www.notion.so/79c1afab2f7b4fe4aa1d0691c9f999f9?v=946df1e903854cc1bfe3285a6733c541) 

El proyecto que estamos proponiendo es la creación de una plataforma web dedicada a la comercialización y promoción de productos ganaderos, así como la organización y divulgación de eventos relacionados con la ganadería.



4 Funcionalidades interesantes:

Buscar eventos que ocurran en una fecha
resources/views/event/event/index.blade.php (linea 5 - 8)
public/js/event/filterByDate.js
routes/api.php
app/Http/Controllers/api/EventApiController.php

Middleware para que solo el creador y el admin puedan actualizar y borrar los productos
app/Http/Middleware/ProductOwnerMiddleware.php
resources/views/product/show.blade.php (línea 34 - 50)

Admin puede borrar eventos y productos por nombre
resources/views/admin/index.blade.php
app/Http/Controllers/AdminController.php
routes/web.php


Buscar Productos por supplier
resources/views/product/index.blade.php (linea 9-12)
public/js/product/filterBySupplier.js
routes/api.php
app/Http/Controllers/api/ProductApiController.php