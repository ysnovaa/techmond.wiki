#  **Guía de convención PEP 8 de Python**

# Nomenclatura y Convenciones de Código:

Nombres de Variables: Utiliza nombres de variables descriptivos y en minúsculas, separados por guiones bajos (snake_case). Por ejemplo: nombre_variable.
Nombres de Clases: Utiliza nombres de clases en CamelCase, con la primera letra de cada palabra en mayúscula. Por ejemplo: MiClaseModelo.
Nombres de Funciones: Utiliza nombres de funciones en minúsculas, separados por guiones bajos. Por ejemplo: mi_funcion_util.
Nombres de Métodos: Sigue la misma convención que para las funciones, pero comienza con un guión bajo si el método es privado. Por ejemplo: _metodo_privado.
Constantes: Utiliza letras mayúsculas y guiones bajos para las constantes. Por ejemplo: MI_CONSTANTE.
Longitud de línea: Limita las líneas de código a 79 caracteres para mantener la legibilidad.

# Comentarios y Documentación:

Docstrings: Documenta tus clases, funciones y métodos con docstrings claros que describan su propósito y parámetros.
Comentarios Inline: Utiliza comentarios inline con moderación y solo cuando sea necesario para aclarar la lógica compleja o para proporcionar contexto adicional.
Evita Comentarios Obvios: Evita comentarios que repitan lo que el código ya dice de manera obvia.

# Formato de Código:

Indentación: Usa 4 espacios para la indentación en lugar de tabulaciones.
Espacios en Blanco: Agrega espacios en blanco de manera consistente alrededor de operadores y después de comas. Por ejemplo: variable = valor en lugar de variable=valor.
Líneas en Blanco: Separa las funciones y clases con dos líneas en blanco y las declaraciones dentro de ellas con una línea en blanco.
Importaciones: Organiza las importaciones en grupos y sigue el orden recomendado: importaciones de bibliotecas estándar, importaciones de terceros y luego importaciones locales.
Línea en Blanco al Final: Agrega una línea en blanco al final de cada archivo.

### Django Específico:

Nombres de Aplicaciones: Utiliza nombres de aplicaciones en minúsculas y en plural, como productos o usuarios.
Nombres de Modelos: Utiliza nombres de modelos en singular y en CamelCase, como Producto o Usuario.
Rutas (URLs): Utiliza nombres descriptivos para las rutas y asigna nombres a las rutas para facilitar su referencia en las plantillas y vistas.

# Seguridad:

Protección contra SQL Injection: Utiliza consultas parametrizadas o el sistema de ORM de Django para evitar la inyección de SQL.
Protección contra Cross-Site Scripting (XSS): Escapa o filtra correctamente los datos antes de mostrarlos en las plantillas para prevenir ataques XSS.
Protección contra Cross-Site Request Forgery (CSRF): Asegúrate de que todas las formas estén protegidas contra CSRF utilizando {% csrf_token %} en tus formularios.