Proyecto por Simón Betancur, Dónovan Castrillón y Juan Camilo Salazar

El proyecto que estamos proponiendo es la creación de una plataforma web dedicada a la comercialización y promoción de productos ganaderos, así como la organización y divulgación de eventos relacionados con la ganadería.


[Entregable](https://eafit-my.sharepoint.com/:w:/g/personal/jcsalazaru_eafit_edu_co/EXwHZxaBKfNMmfjz2qPbY0MBK7QUK_9N7_ifavrgdYqugw?e=VCPQkk)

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

Al mostrar todos los eventos, se busca el clima del lugar de cada evento cada 5 horas
resources/views/event/index.blade.php

Buscar Productos por supplier
resources/views/product/index.blade.php (linea 9-12)
public/js/product/filterBySupplier.js
routes/api.php
app/Http/Controllers/api/ProductApiController.php
![AdminPanel](https://github.com/juan-c-s/ganaderapp/assets/63207344/cd8e400f-fb79-4bcf-8315-d73695b1f14f)
![Cart](https://github.com/juan-c-s/ganaderapp/assets/63207344/7d1368b5-1c17-45da-83c8-0135337fb773)
![Reviews](https://github.com/juan-c-s/ganaderapp/assets/63207344/b73e1a08-8522-4710-a99b-97419de9c5dd)

