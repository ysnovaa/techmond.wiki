# Reglas para Controladores (Vistas):

Nomenclatura de vistas: Utiliza nombres descriptivos para tus vistas que indiquen claramente su función, y sigue la convención de palabras en minúsculas separadas por guiones bajos, por ejemplo, lista_productos o detalle_producto.
Funciones de vistas simples: Mantén tus vistas lo más simples y concisas posible. Evita la lógica de negocio compleja en las vistas; en su lugar, delega la lógica a las funciones auxiliares o métodos de modelos.
Uso de decoradores: Utiliza decoradores de Django, como @login_required, para proteger las vistas que requieran autenticación.
Manejo de formularios: Siempre valida los datos del formulario antes de procesarlos y muestra mensajes de error claros. Usa Django Forms para manejar la validación de datos.
No lógica de negocio en vistas: Las vistas deben encargarse principalmente de procesar solicitudes y renderizar plantillas. La lógica de negocio debe residir en otros lugares, como en los modelos o módulos auxiliares.
Utiliza vistas basadas en clases: Cuando sea posible, utiliza vistas basadas en clases en lugar de funciones. Esto promueve la reutilización de código y hace que el código sea más estructurado.

# Reglas para Modelos:

Nomenclatura de modelos: Usa nombres en singular y en mayúscula para tus modelos, y sigue la convención de palabras en mayúsculas separadas por guiones bajos, por ejemplo, Producto o PedidoItem.
Campos explícitos: Define explícitamente los campos de tus modelos, incluyendo las opciones apropiadas como blank, null, choices, etc.
Evita campos duplicados: Evita duplicar información en tus modelos; en su lugar, normaliza los datos y usa relaciones apropiadas, como ForeignKey o ManyToManyField.
Documentación de modelos: Proporciona comentarios o docstrings explicativos en tus modelos para describir el propósito de cada campo y su relación con otros modelos.
Validación de datos: Utiliza las opciones de validación de campos de Django para garantizar que los datos sean consistentes y válidos.
Migraciones: Realiza migraciones de base de datos con regularidad y asegúrate de mantener un registro de las migraciones para un seguimiento adecuado.

# Reglas para Vistas:

Herencia de plantillas: Extiende la plantilla base en todas tus plantillas HTML y agrega contenido específico en los bloques relevantes.
Contexto de vistas: Proporciona un contexto adecuado para tus plantillas que incluya los datos necesarios para renderizar la página.
Evita lógica en plantillas: Evita colocar lógica compleja en tus plantillas. En su lugar, procesa los datos en las vistas antes de pasarlos a las plantillas.
Usa plantillas reutilizables: Crea plantillas reutilizables para componentes comunes, como encabezados, pie de página y menús de navegación.
Uso de filtros y etiquetas de plantilla: Utiliza los filtros y etiquetas de plantilla de Django de manera efectiva para formatear datos y realizar operaciones en las plantillas.
Estilo CSS y JavaScript: Organiza y nombra tus archivos CSS y JavaScript de manera coherente y utilice la minificación y la concatenación para mejorar el rendimiento.

# Reglas para Rutas (URLs):

Nomenclatura de rutas: Usa nombres descriptivos para las rutas de URL que reflejen la función de la vista correspondiente. Evita rutas ambiguas o genéricas.
Nombres de rutas: Asigna nombres a tus rutas para que puedas referenciarlas de manera más legible en las plantillas y vistas.