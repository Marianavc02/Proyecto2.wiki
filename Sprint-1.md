# Índice Sprint 1

- [Sección 1. Resumen ejecutivo](#sección-1-resumen-ejecutivo)
- [Sección 2. Descripción del Negocio](#sección-2-descripción-del-negocio)
- [Sección 3. Análisis del Mercado](#sección-3-análisis-del-mercado)
- [Sección 4. Producto o servicio](#sección-4-producto-o-servicio)
- [Sección 5. Implementación](#sección-5-implementación)
- [Sección 6. Desarrollo Sprint 1](#sección-6-desarrollo-sprint-1)
- [Sección 7. Casos de pruebas (CP)](#sección-7-casos-de-pruebas-cp)
- [Sección 8. Checklist Calidad del Software](#sección-8-checklist-calidad-del-software)
  - [Estándares de nombramiento](#estándares-de-nombramiento)
  - [Análisis estático de código](#análisis-estático-de-código)
  - [Extras](#extras)
- [Sección 9. Calidad del software](#sección-9-calidad-del-software)
- [Sección 10. Anexos](#sección-10-anexos)
  - [Evidencias de Reunión](#evidencias-de-reunión)
  - [Link del backlog](#link-del-backlog)
  - [Link del Código](#link-del-código)

---

# Sección 1. Resumen ejecutivo
| Elemento | Contenido |
|----------|-----------|
| **Descripción del Negocio** | Stanley Black & Decker es una multinacional con más de 175 años de experiencia en la fabricación de herramientas manuales, eléctricas e industriales. Su propuesta de valor se centra en ofrecer soluciones confiables, innovadoras y sostenibles para profesionales y hogares en todo el mundo. En Medellín, el proyecto responde a la necesidad de los empleados de acceder a productos a precio de fábrica de forma digital y eficiente, mediante una plataforma centralizada que mejora la experiencia del usuario y optimiza los procesos administrativos. |
| **Fundadores / Equipo de Gestión** | Fundada por **Frederick T. Stanley (1843)** y **S. Duncan Black & Alonzo Decker (1910)**; la fusión en 2010 dio origen a Stanley Black & Decker. A nivel local, el equipo del proyecto está conformado por desarrolladores, testers y diseñadores bajo un modelo Scrum, con roles definidos (Scrum Master, UX, Arquitectura, Programación, Testing) y acompañamiento de la administradora Luisa (cliente). |
| **Productos / Servicios** | **Global:** Herramientas eléctricas y manuales (DEWALT, Stanley, Black+Decker), soluciones industriales (Irwin), almacenamiento y equipos para exteriores. <br> **Local (Medellín):** Plataforma web interna que ofrece catálogo digital, carrito de compras, autenticación segura, validación de reglas de negocio, panel administrativo y reportes automáticos. |
| **Mercado Objetivo** | **Global:** Profesionales de la construcción, manufactura, bricolaje y sectores industriales a nivel mundial. <br> **Local:** Aprox. 400 empleados de la sede Medellín que acceden a beneficios corporativos. Segmentos clave: jóvenes técnicos (que priorizan usabilidad móvil) y administradores (que requieren reportes automatizados y reducción de carga operativa). |
| **Competencia** | **Actual:** Procesos con Excel + Microsoft Forms (ventaja: bajo costo; desventaja: poco escalable y propenso a errores). <br> **Externa:** Plataformas de beneficios laborales más completas, pero costosas y menos adaptadas a las reglas de negocio de Stanley. <br> **Ventaja competitiva:** Respaldo global de la marca, diferenciación por innovación, confiabilidad y adaptación a necesidades locales. |
| **Objetivos a Corto y Largo Plazo** | **Corto Plazo:** Implementar y consolidar el piloto de la plataforma en Medellín, optimizar pedidos, reducir errores y mejorar experiencia de usuario.|


# Sección 2. Descripción del Negocio
| Elemento | Contenido |
|----------|-----------|
| **Historia y Antecedentes** | Stanley Black & Decker nace de la fusión de Stanley Works (1843) y Black & Decker (1910), consolidada en 2010. La empresa ha crecido a través de innovación constante y adquisiciones de marcas icónicas (DeWalt, Craftsman, Irwin, Proto, Lenox). En Medellín, se detectó que el beneficio de compra de herramientas a empleados se gestionaba manualmente, lo que motivó el desarrollo de un sistema digital centralizado. |
| **Misión y Visión** | **Misión global:** “For Those Who Make The World” — herramientas y soluciones para quienes construyen, reparan y protegen lo que más valoramos. <br> **Visión global:** Ser líder mundial en soluciones innovadoras y sostenibles, reconocida entre las empresas más responsables y sostenibles. <br> **Mega local (Colombia Services):** Mejorar la experiencia de empleados y administradores en el acceso a beneficios corporativos mediante una plataforma digital intuitiva y eficiente. |
| **Valores** | **Globales:** Innovación, integridad, excelencia, sostenibilidad y responsabilidad social. Se materializan en compromisos como neutralidad de carbono al 2030, impulso a la formación técnica (“Grow the Trades”) y mejora continua de procesos. <br> **Locales:** Coherencia con los valores globales, aplicados en el proyecto mediante confiabilidad, transparencia, simplicidad de uso y eficiencia administrativa. |


# Sección 3. Análisis del Mercado

| **Subsección** | **Contenido** |
|----------------|---------------|
| **Investigación de mercado** | Actualmente, Stanley Black & Decker ofrece a sus empleados en diferentes sedes beneficios de compra de productos a precio de fábrica, sin embargo, en la sede Medellín este beneficio no contaba con una solución tecnológica adecuada. El piloto con Excel y Forms evidenció la necesidad de un sistema centralizado.<br><br>Se identificó que existen prácticas similares en otras empresas del sector industrial y de manufactura, donde los beneficios a empleados se gestionan mediante plataformas internas, lo que confirma la viabilidad y pertinencia de esta propuesta. |
| **Segmentación del mercado** | **Usuarios principales:** empleados de la sede Medellín (aprox. 400 personas) que pueden acceder al beneficio.<br><br>**Usuarios administrativos:** 1 a 3 personas encargadas de gestionar, validar y controlar las solicitudes.<br><br>**Segmentos clave:**<br>- Colaboradores jóvenes y técnicos, que esperan plataformas rápidas, usables en dispositivos móviles.<br>- Administradores, que requieren reportes claros y procesos automatizados para reducir carga laboral. |
| **Clientes objetivo** | - **Empleado (colaborador):** busca una experiencia sencilla, intuitiva y confiable para adquirir herramientas a precio de fábrica.<br>- **Administrador (ej. Luisa):** necesita optimizar la gestión de pedidos, reducir errores y contar con informes automatizados. |
| **Análisis de competencia** | - **Alternativa actual:** uso de Excel + Microsoft Forms.<br>  - Ventaja → bajo costo y fácil de implementar.<br>  - Desventaja → poco escalable, propenso a errores y mala experiencia de usuario.<br><br>- **Competencia externa (otras plataformas de beneficios laborales):** ofrecen soluciones avanzadas, pero suelen ser costosas y no se ajustan a las reglas de negocio específicas de Stanley Black & Decker.<br><br>**Oportunidad:** construir una plataforma propia y adaptada a las necesidades internas, que combine la facilidad de uso para el colaborador con la eficiencia administrativa. |

---

# Sección 4. Producto o servicio

| **Subsección** | **Contenido** |
|----------------|---------------|
| **Descripción del producto / servicio** | Se propone el desarrollo de una plataforma web centralizada para la gestión de pedidos de herramientas a precio de fábrica.<br><br>**Características principales:**<br>- Catálogo interactivo con filtros (marca, tipo de herramienta, nombre).<br>- Carrito de compras con validación automática de reglas de negocio.<br>- Autenticación con correo y contraseña.<br>- Panel administrativo para gestionar pedidos y generar reportes.<br>- Configuración de fechas de apertura y cierre de campañas. |
| **Propuesta de valor** | - **Para empleados:** una experiencia intuitiva y rápida, que les permite realizar pedidos sin errores ni procesos engorrosos.<br>- **Para administradores:** reducción del trabajo manual, consolidación automática de pedidos y facilidad en la toma de decisiones gracias a reportes claros.<br>- **Para la empresa:** escalabilidad del beneficio a otras sedes y optimización de recursos administrativos. |
| **Ciclo de vida del producto / servicio** | - **Introducción:** Implementación piloto en la sede Medellín con aprox. 400 empleados.<br>- **Crecimiento:** Extensión a otras sedes de Colombia, mejorando funcionalidades con base en retroalimentación.<br>- **Madurez:** Plataforma consolidada como el canal oficial de beneficios de compra para empleados, con integración a sistemas internos (ej. nómina, inventario).<br>- **Mantenimiento y mejora:** Actualización de reglas de negocio, incorporación de nuevas categorías de productos y mejoras de seguridad/usabilidad. |


# Sección 5. Implementación
| Implementación      |                                                                                                                                                                                                                                                   |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Cronograma**      | <img width="500" height="314" alt="image" src="https://github.com/user-attachments/assets/f4287672-3507-484b-bb97-883e3f656125" /><br><br>- El proyecto se organizó en **3 sprints**, con reuniones cada **8 días** (aprox. 4 reuniones: 2 con Luisa y 2 internas).<br>- También se realizaron reuniones extraordinarias para resolver dificultades puntuales.<br>- Al inicio hubo problemas con la **base de datos**, principalmente en la carga y estructura de la información, lo que retrasó el cronograma.<br>- Con apoyo de Luisa se obtuvo una nueva base de datos, y a partir de ese momento, en **2 semanas** se logró avanzar rápidamente en el código.<br>- Aunque el cronograma no se cumplió al pie de la letra debido a estas dificultades, se alcanzaron los objetivos planeados de manera satisfactoria. |
| **Hitos Clave**     | - **Entrega y corrección de la base de datos** con Luisa.<br>- **Adaptación del código** al nuevo esquema de datos.<br>- **Finalización de las funcionalidades del Sprint 1** en un MVP funcional.<br>- Los hitos fueron importantes, coherentes con la meta del proyecto, y además **medibles y alcanzables**. |
| **Recursos Necesarios** | - Se trabajó con **PostgreSQL** como base de datos principal, la cual fue migrada a la nube mediante **Supabase**.<br>- La justificación de este recurso es que la aplicación dependía totalmente de la base de datos, y la migración a Supabase permitió un trabajo colaborativo y acceso remoto seguro.<br>- La principal dificultad fue que la base de datos estaba **incompleta en el apartado de imágenes**, lo que generó retrasos en algunos procesos.<br>- Aun así, el recurso fue fundamental para el desarrollo del proyecto. |


# Sección 6. Desarrollo Sprint 1

| Desarrollo Sprint1           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Cumplimiento funcional**    | - Las **historias de usuario** planificadas para el Sprint 1 fueron implementadas correctamente en el **MVP1**.<br>- Funcionalidades logradas:<br>  • Visualizar detalles de producto.<br>  • Agregar y eliminar productos del carrito.<br>  • Acceder y gestionar el carrito.<br>  • Cargar y visualizar productos.<br>  • Cargar lista de empleados.<br>  • Permitir una búsqueda general.<br>  • Filtrar productos por marca.<br>  • Visualizar mensaje de pedido mínimo.<br>  • Mostrar el estado mínimo de pedido.<br><br>[Repositorio en GitHub](https://github.com/Marianavc02/Proyecto2.git) |
| **Gestión técnica del desarrollo** | - Al inicio se creó un **repositorio en GitHub**, el cual permitió organizar el proyecto de manera colaborativa.<br>- Una de las primeras tareas realizadas fue la **creación del proyecto y la carga de la base de datos**, que sirvió como base para que los demás integrantes pudieran continuar con el desarrollo de las funcionalidades planificadas.<br>- Además de los requisitos funcionales, se implementaron **requisitos no funcionales** como el diseño del *Home* y la **barra de navegación (navbar)**, que no estaban contemplados inicialmente como historias de usuario, pero resultaron necesarios para mejorar la estética y usabilidad de la aplicación.<br>- La gestión del código se realizó utilizando **Git**, donde cada integrante trabajó en su **propia rama** para desarrollar su parte del proyecto.<br>- Antes de hacer *merge* a la rama principal, el código era **revisado y validado por el Scrum Master**, lo que aseguraba calidad y coherencia en las entregas.<br>- Este flujo de trabajo permitió que el repositorio se mantuviera **organizado, versionado y con todas las funcionalidades correspondientes al MVP1**, garantizando un desarrollo ordenado y colaborativo. |



# Sección 7. Casos de pruebas (CP)

# Casos de Prueba Funcionales

| ID CP        | RF Relacionado               | Descripción                                                    | Precondiciones                                   | Pasos de Prueba                                                                                   | Datos de Prueba                      | Resultado Esperado                                                                              | Estado       |
|--------------|-----------------------------|---------------------------------------------------------------|-------------------------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------|------------------------------------------------------------------------------------------------|-------------|
| CP_RF01_01   | RF_01 Visualizar productos  | Verificar que todos los productos se listan sin iniciar sesión | Productos registrados en BD                     | 1. Acceder al sistema sin iniciar sesión.<br>2. Navegar a la sección de productos.              | -               | Lista con todos los productos visibles (nombre, imagen, precio).                               | Aprobado  |
| CP_RF02_01   | RF_02 Visualizar detalles   | Verificar detalles de un producto seleccionado                | Producto con datos completos en BD              | 1. Abrir la lista de productos.<br>2. Hacer clic en un producto.                                | Producto: Pure220+ 610ml                | Página con referencia, sbu, categoría, descripción, precio y estado de pedido mínimo.                     | Aprobado   |
| CP_RF03_01   | RF_03 Filtrar productos     | Comprobar filtro por marca                                    | Productos de varias marcas                      | 1. Seleccionar marca "Stanley".<br>2. Verificar listado.                                        | Marca: Stanley                      | Solo productos Stanley visibles.                                                              | Aprobado   |
| CP_RF07_01   | RF_07 Cargar empleados      | Validar carga de empleados desde Excel                       | Archivo válido                  | 1. Acceder a página de carga empleados<br>2. Subir archivo `empleados.xlsx`.                             | empleados.xlsx                      | Empleados cargados y mensaje de éxito.                                                        | Pendiente   |
| CP_RF07_02   | RF_07 Cargar empleados      | Validar errores de formato en archivo                        | Archivo inválido                | 1. Subir archivo con formato incorrecto.                                                       | empleados_invalido.xlsx             | Mensaje de error indicando formato inválido.                                                  | Fallado   |
| CP_RF08_01   | RF_08 Cargar productos      | Validar carga correcta de productos                          | Archivo válido                  | 1. Subir archivo `productos.xlsx`.                                                             | productos.xlsx                      | Productos nuevos insertados y existentes actualizados.                                        | Aprobado   |
| CP_RF08_02   | RF_08 Cargar productos      | Validar errores de formato                                   | Archivo inválido                | 1. Subir archivo con errores.                                                                 | productos_invalido.xlsx             | Mensaje de error detallado.                                                                   | Fallado   |
| CP_RF10_01   | RF_10 Búsqueda general      | Validar búsqueda por palabra clave                           | Productos en BD                                 | 1. Introducir "Compresor" en barra de búsqueda.<br>2. Presionar buscar.                         | "Compresor                          | Productos relacionados mostrados sin importar mayúsculas.                                     | Aprobado   |
| CP_RF12_01   | RF_12 Agregar al carrito    | Validar límite de 5 productos                                | Usuario logueado                                | 1. Agregar 5 productos.<br>2. Intentar agregar uno más.                                        | 6 productos                         | Mensaje de advertencia al superar el límite.                                                  | Aprobado   |
| CP_RF13_01   | RF_13 Eliminar del carrito  | Validar eliminación de productos                             | Carrito con productos                           | 1. Hacer clic en "Eliminar" junto a un producto.                                               | -                                   | Producto eliminado y carrito actualizado.                                                    | Aprobado   |
| CP_RF13_02   | RF_13 Eliminar del carrito  | Validar mensaje carrito vacío                                | Carrito con un solo producto                    | 1. Eliminar último producto.                                                                  | -                                   | Mensaje indicando carrito vacío.                                                             | Aprobado   |
| CP_RF14_01   | RF_14 Acceder al carrito    | Verificar acceso al carrito desde cualquier vista            | Usuario logueado                                | 1. Hacer clic en botón del carrito desde cualquier vista.                                     | -                                   | Vista de carrito con productos, cantidades y subtotal.                                       | Aprobado   |
| CP_RF17_01   | RF_17 Pedido mínimo         | Validar mensaje de pedido mínimo insuficiente                | Carrito con valor menor al mínimo               | 1. Intentar finalizar pedido con monto insuficiente.                                          | Total < monto mínimo                | Mensaje con monto faltante y bloqueo de compra.                                              | Pendiente   |
| CP_RF19_01   | RF_19 Estado mínimo pedido  | Validar información de estado mínimo                         | Producto con mínimo establecido                 | 1. Visualizar detalles del producto.<br>2. Revisar estado de mínimo.                          | Producto con mínimo                 | Indicación clara si se alcanzó o falta cumplir mínimo.                                       | Aprobado   |


# Sección 8. Checklist Calidad del Software

## Estándares de nombramiento
Para mantener consistencia en el código, seguiremos el estándar oficial PEP8 de Python junto con las guías de estilo de Django, el cual tiene como reglas principales:

* Variables y funciones → snake_case

* Clases y modelos → PascalCase

* Constantes → MAYÚSCULAS_CON_GUIONES

* Archivos y carpetas → nombres en minúsculas, con guiones bajos si es necesario

* Plantillas (templates) → minúsculas con guiones bajos

* Migraciones → Django ya las nombra automáticamente, se respetarán los nombres generados.


**Referencias:**

[PEP8 for Python](https://peps.python.org/pep-0008/)

[Djando Coding Style](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/)

## Análisis estático de código
En este proyecto se integraron herramientas de análisis y formateo de código para asegurar que el desarrollo sea consistente, limpio y mantenible.
Para ello usamos las siguientes herramientas:
* **Flake8:** Usado para nalizar el código en busca de errores de sintaxis, malas prácticas y estilos que no cumplen con PEP8, detectando problemas como importaciones o variables no usadas.
* **Black:** Este es un formateador automatico de código, elimina discusiones sobre estilo de código en el equipo, ya que el formato se aplica de manera uniforme y automática.
* **isort:** Se encarga de ordenar los import de cada archivo, mantiene los imports ordenados y evita duplicados, lo que mejora la claridad y la consistencia del código.

Estas herramientas son recomendadas por la comunidad de Python y ampliamente utilizadas en proyectos Django y otros frameworks. Adoptarlas en nuestro proyecto garantiza que seguimos buenas prácticas reconocidas internacionalmente, facilitando la colaboración y el mantenimiento futuro.


## Extras
### Estrategia de Branching: 
**En este proyecto hemos decidido usar una estrategia de ramas personales.**

* Cada integrante tiene su propia rama permanente, con nombre identificador 
(alexa, maria, mari, cami, luis, **main**(Principal))

* Cada integrante realiza sus cambios y commits en su rama personal.

* Antes de trabajar, cada integrante debe asegurarse de que su rama está actualizada con los últimos cambios de main.
Esto se hace sincronizando su rama personal con main.

**Cuando los cambios en la rama personal están listos y probados localmente:**
* El integrante hace merge de su rama personal con main.

* Luego hace push directo al main.

* No se requiere revisión por pares ni pull requests; cada integrante es responsable de que su código no rompa el funcionamiento del proyecto.

**Justificación:**
* Es un modelo conocido y anteriormente usado por el equipo de trabajo.
* Cada integrante trabaja en su propia rama sin preocuparse por crear ramas nuevas para cada funcionalidad lo que evita confusiones en el manejo de múltiples ramas.
* Cada miembro tiene control total sobre su rama, lo que facilita trabajar en paralelo sin bloquear a otros.

Estamos evaluando la posibilidad de migrar hacia un modelo como GitHub Flow, que incluye pull requests y revisiones por pares, para mejorar la calidad y seguridad en la integración.

### Pipeline y Herramientas de analisis de seguridad

Se configuró un pipeline de integración continua (CI) que puede visualizarse en el archivo .github/workflows/ci.yml dentro del repositorio.

Al realizar un pull request hacia la rama main, el pipeline ejecuta automáticamente los jobs definidos, que incluyen:

**1. Job lint-and-format (Formateo y estilo de código)**

Se encarga del análisis estático del código, asegurando que se cumplan los estándares de estilo y formateo antes de que los cambios se fusionen en main.

**Herramientas utilizadas:**

* black: formatea el código automáticamente.

* isort: organiza las importaciones de manera ordenada.

* flake8: realiza revisión de estilo y detección de errores comunes.

**2. Job security (Seguridad de código y dependencias)**

Se encarga de asegurar la seguridad del código y sus dependencias, identificando posibles vulnerabilidades.

**Herramientas utilizadas:**

* bandit: analiza el código fuente en busca de posibles problemas de seguridad (por ejemplo, contraseñas en texto plano o fuera de .env).

* safety: verifica las dependencias listadas en requirements.txt para detectar vulnerabilidades conocidas.


Además de esto el pull request debe ser revisado por al menos 1 de los integrantes del equipo antes de ser aprovado para ir al main. 

Las herramientas seleccionadas para este pipeline fueron elegidas porque son altamente recomendadas por la comunidad de Python y Django, ampliamente utilizadas en proyectos profesionales para asegurar la calidad, consistencia y seguridad del código.

# Sección 9. Anexos

## Evidencias de Reunión
[Weekly](https://github.com/Marianavc02/Proyecto2/wiki/Weekly)
## Link del backlog
[Backlog](https://github.com/users/Marianavc02/projects/6)
## Link del Código
[Código](https://github.com/Marianavc02/Proyecto2.git)
