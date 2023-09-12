
![banner1](https://github.com/ysnovaa/techmond/assets/73599932/e37fe42d-801f-445a-ae70-fe996debdfb2)

# ¡Bienvenido a Techmond Accessories!

## Mercado online de repuestos y accesorios para computadores y todo lo relacionado con la tecnología. 

Techmond Accessories es una plataforma de comercio electrónico especializada en la venta de accesorios y repuestos para computadoras. Ofrece una amplia gama de productos relacionados con la informática, como cables, adaptadores, teclados, mouse, discos duros, tarjetas gráficas, memorias RAM y más. Esta plataforma se destaca por su enfoque en satisfacer las necesidades de aquellos que buscan mejorar, mantener o reparar sus dispositivos informáticos.

### Integrantes: 

* Yhilmar Andrés Chaverra Castaño 
* Santiago Toro Orozco
* Yoban Steban Nova Aranda

# Recomendaciones adicionales de instalación

Para instalar la plataforma de comercio electrónico utilizando Django, junto con las bibliotecas "django-widget-tweaks", "sqlparse" y "xhtml2pdf", sigue estos pasos:

Configura un Entorno Virtual (Opcional, pero recomendado):
Si aún no tienes un entorno virtual configurado, puedes crear uno para este proyecto para evitar conflictos con otras dependencias de Django. Abre una terminal y ejecuta los siguientes comandos:

bash:
# Instala virtualenv si aún no lo tienes
pip install virtualenv

# Crea un nuevo entorno virtual (sustituye 'nombre_entorno' por el nombre que desees)
virtualenv nombre_entorno

# Activa el entorno virtual
source nombre_entorno/bin/activate  # En Windows: nombre_entorno\Scripts\activate

Instala Django:
Si aún no tienes Django instalado, puedes hacerlo utilizando pip:

bash:
pip install django
Crea un Proyecto Django:
Crea un nuevo proyecto Django ejecutando el siguiente comando en la ubicación donde desees crear tu proyecto:

bash:
django-admin startproject nombre_proyecto

Configura tu Proyecto:
Ingresa al directorio de tu proyecto recién creado:

bash:
cd nombre_proyecto

Instala las Bibliotecas Adicionales:
Instala las bibliotecas "django-widget-tweaks", "sqlparse" y "xhtml2pdf" utilizando pip:

bash:
pip install django-widget-tweaks sqlparse xhtml2pdf

Agrega las Bibliotecas a tu settings.py:
Abre el archivo settings.py de tu proyecto y agrega las bibliotecas instaladas en la lista INSTALLED_APPS:

python
Copy code
INSTALLED_APPS = [
    # ... Otras aplicaciones ...
    'widget_tweaks',
    'sqlparse',
]
Ejecuta Migraciones Iniciales:
Asegúrate de aplicar las migraciones iniciales para configurar la base de datos:

bash:
python manage.py migrate
Inicia el Servidor de Desarrollo:
Ejecuta el servidor de desarrollo para verificar que todo funcione correctamente:

bash:
python manage.py runserver
Desarrolla tu Proyecto:
Ahora puedes comenzar a desarrollar tu plataforma de comercio electrónico utilizando Django y las bibliotecas instaladas. Asegúrate de seguir las mejores prácticas de Django y los estándares de desarrollo de Python.

Documentación y Recursos Adicionales:
Consulta la documentación oficial de Django (https://docs.djangoproject.com/) y la documentación de las bibliotecas adicionales para obtener más detalles sobre cómo utilizarlas en tu proyecto.
