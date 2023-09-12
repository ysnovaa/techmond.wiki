# Entregable # 1 – Arquitectura MVC

## Logo equipo
![banner1](https://github.com/ysnovaa/techmond/assets/73599932/f7ccebfb-cc4d-4410-8b59-32bfe2f2afe4)

## Concepto del Proyecto:
### El proyecto consiste en crear una página web de comercio electrónico dedicada a la venta de accesorios y repuestos para computadoras. Esta plataforma permitirá a los clientes encontrar una amplia gama de productos relacionados con la informática, como cables, adaptadores, teclados, mouse, discos duros, tarjetas gráficas, memorias RAM, y más. Los clientes podrán navegar, buscar productos, realizar compras en línea de manera segura y recibir los productos en la comodidad de sus hogares.

## Alcance del proyecto:

### Abarca los siguientes aspectos:
### 1- Desarrollo de una plataforma de comercio electrónico con una interfaz de usuario atractiva y fácil de usar.
### 2- Implementación de un sistema de carrito de compras, procesamiento de pagos seguros y seguimiento de pedidos.
### 3- Integración de un sistema de administración de inventario para controlar la disponibilidad de productos.
### 4- Creación de perfiles de usuario para clientes, que les permita guardar sus datos y realizar un seguimiento de sus pedidos.
### 5- Categorización de productos para facilitar la navegación y búsqueda.
### 6- Implementación de medidas de seguridad para proteger los datos del cliente y la información de pago.
### 7- Desarrollo de una sección de soporte al cliente para manejar consultas y problemas.
### 8- Configuración de un sistema de análisis de datos para evaluar el rendimiento y las preferencias de los clientes.
### 9- Implementación de un sistema de recomendación para que cada vez que los usuarios ingresen tenga una mejor usabilidad, y le recomienden productos de su elección.

## Actores involucrados:

### Propietario del Negocio: Dueño de la tienda en línea o personas de interés que quieran adquirir el software de Techmond Accessories.
### Equipo de Desarrollo: Programadores, diseñadores web, expertos en comercio electrónico. 
### Proveedores de productos: Empresas afines con accesorios de computadoras, que sirvan como suministro de accesorios tecnológicos.
### Proveedores de servicios de envío: Empresa encargada de la distribución de los productos.
### Clientes: Personas interesadas en comprar accesorios y repuestos de computadoras.

## Beneficios de la propuesta:

### La propuesta de "Techmond Accessories" proporciona varios beneficios:
### 1. Ampliación de mercado: Al tener presencia en línea, podrás llegar a un público más amplio, incluyendo a clientes de diferentes ubicaciones geográficas.
### 2. Mayor comodidad: Los clientes podrán comprar productos desde cualquier lugar y en cualquier momento, lo que aumentará la conveniencia.
### 3.Variedad de productos: Ofrecer una amplia gama de productos relacionados con la informática aumentará la posibilidad de ventas cruzadas y la retención de clientes.
### 4.Mejor gestión de inventarios: Un sistema de administración de inventario eficiente reducirá la posibilidad de errores y garantizará que los productos estén disponibles.
### 5. Análisis de datos: La recopilación y análisis de datos de los clientes permitirá tomar decisiones informadas sobre la estrategia de negocio y la selección de productos.
### 6. Branding e identidad: Siguiendo el consejo inicial, el proyecto se beneficiará de una identidad de marca sólida que permitirá a los clientes recordar y asociar la tienda con facilidad.
### 7. Crecimiento potencial: La plataforma se puede escalar para incluir más categorías de productos y servicios en el futuro.


## Diagrama de clases:

https://app.diagrams.net/#G1-sajDnWyABuwcE9JTjqihKQVWhdcX6xv 

## Diagrama de arquitectura:





### Cliente (Navegador web): Los clientes interactúan con la tienda web a través de sus navegadores web, realizando solicitudes a través de Internet.
### Servidor (Django): Django actúa como el servidor web que recibe las solicitudes de los clientes, procesa las solicitudes y envía las respuestas correspondientes. Django maneja las solicitudes y respuestas, así como la lógica de negocio de la aplicación.
### Capa de Modelo (M): En esta capa se encuentra la base de datos y los modelos de datos que definen cómo se almacenan y recuperan los datos relacionados con los productos, usuarios, pedidos, etc. También incluye consultas SQL u otras interacciones con la base de datos.
### Capa de Vista (V): La capa de vista se encarga de procesar las solicitudes del cliente, gestionar la lógica de negocio y devolver las respuestas adecuadas. Esto incluye el enrutamiento de URL, la gestión de formularios y la manipulación de datos.
### Capa de Template (T): Aquí se encuentran las plantillas HTML/CSS que se utilizan para renderizar la interfaz de usuario. Estas plantillas pueden incluir variables y datos dinámicos que se rellenan desde la capa de vista.

### La comunicación entre las capas se produce a medida que Django procesa las solicitudes del cliente. Django utiliza las rutas URL definidas en la capa de vista para enrutar las solicitudes a las vistas correspondientes, que luego interactúan con los modelos de datos y utilizan plantillas para generar la respuesta que se envía al cliente.
