# Koda-Lab
1. Descripción del proyecto y problemática que resuelve
Descripción del proyecto
Aplicación web desarrollada con Django enfocada en centralizar, organizar y presentar contenido sobre anime, K-pop y novelas chinas bajo una identidad visual moderna y estructurada. El sitio permite consultar fichas, categorías y recomendaciones desde una interfaz web dinámica conectada a una base de datos.

Problemática que resuelve
Quienes siguen anime, K-pop y novelas chinas suelen dispersar su información entre múltiples plataformas, redes sociales, listas desordenadas y sitios sin una estructura unificada. Este proyecto resuelve:

Fragmentación de contenido: reúne tres temáticas relacionadas en un solo sistema organizado por categorías y atributos.

Falta de estructura y consulta ágil: reemplaza notas o enlaces sueltos por modelos de datos estructurados y vistas web reutilizables.

Mantenimiento repetitivo: centraliza la lógica y las plantillas HTML para actualizar o escalar el catálogo sin duplicar código.

2. Características clave del sitio
Arquitectura modular con Django: separación clara entre modelos de datos, lógica de vistas y plantillas HTML/CSS.

Gestión de contenido estructurado: almacenamiento y consulta de registros (obras, artistas, series o entradas) mediante el ORM de Django.

Navegación por categorías y secciones: acceso rápido a las áreas de anime, K-pop y novelas chinas desde una interfaz coherente.

Plantillas dinámicas y estilos personalizados: renderizado de datos en HTML con hojas de estilo CSS para mantener una estética consistente.

Escalabilidad base: estructura lista para incorporar búsqueda, filtros, autenticación de usuarios o panel administrativo.
---

## 3. Arquitectura Cliente-Servidor

El proyecto utiliza una arquitectura Cliente-Servidor en la que el navegador web se comunica con el servidor Django mediante solicitudes HTTP (GET y POST).

Django procesa las solicitudes mediante sus URLs y vistas, consulta o actualiza la información utilizando el ORM y la base de datos, y devuelve una respuesta al navegador.

![Arquitectura Cliente-Servidor](Diagramas/Arquitectura_Cliente_Servidor.jpeg)

## 4. Arquitectura MVT (Model-View-Template)

El proyecto implementa el patrón arquitectónico MVT de Django, compuesto por tres elementos principales:

- **Model:** define la estructura de los datos y permite interactuar con la base de datos mediante el ORM.
- **View:** recibe las solicitudes, ejecuta la lógica del proyecto y obtiene los datos necesarios.
- **Template:** presenta la información mediante páginas HTML dinámicas.

![Arquitectura MVT](Diagramas/Patron_MVT.jpeg)
