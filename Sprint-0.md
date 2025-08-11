1. [Generalidades del Proyecto](#1-generalidades-del-proyecto)  
   - [1.1 Descripción del problema y su solución software](#11-descripción-del-problema-y-su-solución-software)  
   - [1.2 Personas y roles del proyecto](#12-personas-y-roles-del-proyecto)  
   - [1.3 Público objetivo y contexto](#13-público-objetivo-y-contexto)  
   - [1.4 Descripción del proceso de interacción](#14-descripción-del-proceso-de-interacción)  
   - [1.5 Glosario de términos](#15-glosario-de-términos)  

2. [Determinación de necesidades](#2-determinación-de-necesidades)  
   - [2.1 Requisitos funcionales](#21-requisitos-funcionales)  
   - [2.2 Exploración de antecedentes](#22-exploración-de-antecedentes)  

3. [User Story Mapping y Backlog del Producto](#3-user-story-mapping-y-backlog-del-producto)  
   - [3.1 Story Mapping](#31-story-mapping)  
   - [3.2 Backlog](#32-backlog)  
   - [3.3 Sprint 1 Planning](#33-sprint-1-planning)  

4. [Diseño de la Arquitectura](#4-diseño-de-la-arquitectura)  
   - [4.1 Alcance](#41-alcance)  
   - [4.2 Dimensiones del sistema y Requisitos no funcionales](#42-dimensiones-del-sistema-y-requisitos-no-funcionales)  
   - [4.3 Modelado del dominio](#43-modelado-del-dominio)  
   - [4.4 Descripción de los componentes](#44-descripción-de-los-componentes)  
   - [4.5 Diagrama de componentes del sistema](#45-diagrama-de-componentes-del-sistema)  

5. [Diseño de Interfaces](#5-diseño-de-interfaces)  
   - [5.1 Prototipo](#51-prototipo)  
   - [5.2 Prueba de prototipo](#52-prueba-de-prototipo)  
-----

# 1. Generalidades del Proyecto
     
   
### 1.1 Descripción del problema y su solución software
----
En la sede Medellín de la empresa Stanley BLack & Decker, actualmente no existe un sistema que permita a los empleados acceder al beneficio de adquirir productos a precio de fábrica, tal como ocurre en otras sedes. Como respuesta a esta necesidad, la empresa decidió implemnetar un piloto que consistía en compartir un archivo Excel con el catálogo de productos (incluyendo imagen, referencia, código de barras, precio y cantidad mínima de pedido), y un formulario de Microsoft Forms donde los empleados debían ingresar su ID, correo electrónico y los códigos de los productos deseados.

Este proceso resultó ser ineficiente tanto para los empleados como para el administrador. Para los usuarios, la experiencia era confusa y poco intuitiva, ya que debían buscar manualmente en un extenso Excel, copiar los códigos de los productos y luego pegarlos en el formulario. Para el administrador, la revisión de las solicitudes era aún más compleja: debía filtrar, corregir, aprobar o editar manualmente cada pedido, además de asegurarse de cumplir cuertas reglas d enegocio, lo que hacía que el proceso fuera largo, propenso a errores y difícil de escalar.

Nuestra solución consiste en el desarrollo de una plataforma web centralizada, que permita a los empleados acceder de forma segura mediante autenticación con correo y contraseña. Desde allí, podrán visualizar un catálogo interactivo de productos (similar a una tienda en línea) en el que podrán filtrar por características como nombre, marca o tipo de herramienta, y agregar productos a un carrito para realizar su pedido de forma sencilla.

El sistema incorporará reglas de negocio, como:

* Límite de 5 productos por pedido.

* Cada producto debe ser de una referencia distinta.

* Algunas herramientas estarán sujetas a compra colectiva (solo serán procesadas si un número mínimo de empleados las solicita).

Desde el lado administrativo, la plataforma permitirá:

* Visualizar y descargar informes detallados de los pedidos realizados por cada empleado.

* Consultar el valor total del pedido, ya que este se descuenta vía nómina.

* Configurar fechas de apertura y cierre del sistema de pedidos, dado que el beneficio solo está disponible por temporadas específicas.

Esta solución busca optimizar la experiencia del usuario, reducir errores y automatizar tareas que actualmente consumen mucho tiempo, brindando una herramienta más eficiente y escalable tanto para empleados como para el área administrativa.


**Diagrama de arquitectura:**

![DiagramaDeArquitectura](https://github.com/user-attachments/assets/12c89375-837f-4962-8caa-edc62e418263)



---

### Acuerdos con el cliente.

Durante la reunión inicial sostenida con el cliente, se definieron los siguientes acuerdos para garantizar una adecuada ejecución del proyecto y mantener una comunicación fluida entre ambas partes:

**a. Acuerdo de confidencialidad:**
 
Ambas partes se comprometen a firmar un acuerdo de confidencialidad con el fin de proteger la información sensible y los datos entregados por el cliente durante el desarrollo del proyecto.

**b. Periodicidad de las Reuniones:**

Se acordó realizar reuniones de seguimiento Aproximadamnete cada dos semanas con el cliente, con el objetivo de presentar avances, resolver inquietudes y recibir retroalimentación sobre el estado del proyecto.

**c. Canales de Comunicación:**

Para facilitar la comunicación entre el equipo de desarrollo y el cliente, se definieron como canales oficiales Microsoft Teams, correo outlook y WhatsApp. Se utilizarán según la naturaleza y urgencia de los temas a tratar.

**d. Disponibilidad del Cliente:**

El cliente se comprometió a estar disponible para revisar entregables y proporcionar información o aprobaciones necesarias para el avance oportuno del proyecto.

**e. Propiedad intelectual:**

Se acuerda que toda la propiedad intelectual generada durante el desarrollo del proyecto —incluyendo el código fuente, documentación técnica y cualquier otro entregable pertenece exclusivamente al cliente. El equipo de desarrollo no podrá reutilizar, replicar ni divulgar el contenido técnico o funcional del proyecto sin autorización expresa del cliente.

Sin embargo, el equipo podrá hacer mención del proyecto de forma general como parte de su experiencia profesional o académica, indicando únicamente el nombre del cliente, el tipo de solución desarrollada y su rol en el equipo, sin revelar detalles técnicos, comerciales ni información confidencial.

- Evidencias de las ceremonias.

Todas las evidencias y registros detallados de las reuniones semanales (weekly) podrán ser consultados en el siguiente enlace del repositorio del proyecto:

[Weekly Reports](https://github.com/Marianavc02/Proyecto2/wiki/Weekly)

### 1.2 Personas y roles del proyecto 
<h2>Equipo de Trabajo</h2>

<table>
  <thead>
    <tr>
      <th>Nombre</th>
      <th>Correo</th>
      <th>Roles</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Alexandra Hurtado David</td>
      <td>ahurtadod@eafit.edu.co</td>
      <td>Scrum Master / Diseño</td>
    </tr>
    <tr>
      <td>Mariana Valderrama Castañeda</td>
      <td>mvalderrc1@eafit.edu.co</td>
      <td>UX / Arquitecta</td>
    </tr>
    <tr>
      <td>Maria Alejandra Ocampo Giraldo</td>
      <td>maocampog1@eafit.edu.co</td>
      <td>Arquitecta / Diseño</td>
    </tr>
    <tr>
      <td>Luis Angel Nerio Pereira</td>
      <td>laneriop@eafit.edu.co</td>
      <td>Tester / Programador</td>
    </tr>
    <tr>
      <td>Camilo Salazar Acevedo</td>
      <td>csalazara@eafit.edu.co</td>
      <td>Tester / Programador</td>
    </tr>
  </tbody>
</table>

### 1.3 Público objetivo y contexto 
**Publico Objetivo:**

Luisa es la administradora encargada de gestionar las solicitudes de compra de herramientas para los empleados de la Stanley Black & Decker sede Medellín. Su labor incluye compartir un catalogo de herramientas que se encunetra en un archivo Excel y un formulario para las solicitudes con los colaboradores, además de revisar, corregir, editar y aprobar manualmente cada solicitud. Esta gestión manual consume gran parte de su tiempo y hace que el proceso pierda eficiencia.
<img width="1024" height="768" alt="Mapa empatía Admin" src="https://github.com/user-attachments/assets/d2771c2b-09f4-4486-a58e-b28d8d157c5a" />



Por otro lado, Valeria, una empleada interesada en acceder al beneficio (tal como lo hacen sus compañeros de otra sede) se enfrentó a un proceso poco amigable. Durante el piloto, notó que debía desplazarse por el catalogo en Excel extenso para identificar las herramientas deseadas, copiar el código de barras de cada una y luego diligenciar un formulario en Microsoft Forms con esa información. Este flujo de trabajo no solo resulta largo y tedioso, sino que además tiene un alto riesgo de errores humanos, dificultando su experiencia como usuario.

<img width="1024" height="768" alt="Mapa empatía Empleado" src="https://github.com/user-attachments/assets/61b73509-64e4-4a0f-9319-93dd1909abb3" />

### Diagrama de contexto.
<img width="966" height="622" alt="image" src="https://github.com/user-attachments/assets/432b9d93-df15-4bd0-b842-41cc60f119cd" />

###  1.4 Descripción del proceso de interacción

Una descripción textual o a través de un diagrama de flujo que demuestra cómo CADA TIPO DE USUARIO interactúa con el sistema.


### 1.5 Glosario de términos
- **Catálogo de productos**: Conjunto de herramientas disponibles para los empleados, organizado por nombre, imagen, referencia, código de barras, precio y cantidad mínima. Originalmente compartido en un archivo Excel.

- **Formulario de solicitud**: Herramienta digital usada por los empleados para ingresar sus datos personales y los códigos de los productos que desean adquirir. Inicialmente implementado con Microsoft Forms.

- **Reglas de negocio**: Conjunto de condiciones preestablecidas que regulan cómo deben procesarse los pedidos (ej. máximo de productos por pedido, referencias distintas, compras colectivas).

- **Compra colectiva**: Modalidad de pedido que requiere que un número mínimo de empleados soliciten un mismo producto para que el pedido sea procesado.

- **Plataforma web centralizada**: Solución digital propuesta que integra en un solo sistema todas las funcionalidades del proceso de solicitud, revisión y aprobación de productos.

- **Catálogo interactivo**: Versión digital del catálogo que permite buscar y filtrar herramientas por características específicas como nombre, tipo o marca.

- **Carrito de compras**: Funcionalidad de la plataforma donde los empleados pueden agregar productos de interés antes de confirmar su pedido.

- **Panel administrativo**: Interfaz interna destinada al personal encargado de revisar, aprobar o rechazar pedidos, y generar reportes.

- **Autenticación**: Proceso de verificación de identidad de los empleados, que permite el acceso seguro al sistema mediante correo y contraseña.

- **Microsoft Authenticator**: Aplicación usada para implementar autenticación segura en la plataforma, añadiendo una capa adicional de seguridad.

- **Reporte de pedidos**: Documentos generados por el sistema que resumen los pedidos por usuario, producto o fechas, útiles para la gestión contable y administrativa.

- **Deducción por nómina**: Método mediante el cual se descuenta el valor del pedido directamente del salario del empleado.

- **Arquitectura del sistema**: Estructura técnica del software que incluye los componentes frontend, backend, base de datos y módulos adicionales.

- **Frontend**: Parte visual de la plataforma con la que interactúan los usuarios. Desarrollada con HTML5, CSS3 y Bootstrap 5.

- **Backend**: Lógica del servidor y procesamiento de datos, implementada con Django (Python).

- **PostgreSQL**: Sistema de gestión de base de datos utilizado para almacenar usuarios, productos, pedidos e historial.

- **Power Automate**: Herramienta de Microsoft utilizada para automatizar tareas como el envío de notificaciones por correo electrónico.

- **Sprint Planning**: Actividad de planificación de trabajo ágil, donde se definen tareas y objetivos para un periodo de desarrollo (Sprint).

- **User Story Mapping**: Técnica de visualización que permite organizar las funcionalidades del sistema según el recorrido del usuario y sus necesidades.

- **Scrum Master**: Rol dentro del equipo de desarrollo encargado de facilitar el cumplimiento de la metodología ágil Scrum y eliminar obstáculos para el equipo.

- **Tester**: Persona encargada de verificar el correcto funcionamiento del sistema, detectar errores y validar que se cumplan los requisitos.

- **Prototipo**: Representación visual preliminar de la plataforma, usada para validar la experiencia del usuario antes de la implementación final.

- **Django**: Framework de desarrollo web en Python utilizado para crear el backend del sistema. Facilita la gestión de rutas, vistas, lógica de negocio y conexión con bases de datos.

- **Bootstrap 5**: Framework de diseño frontend que permite construir interfaces gráficas responsivas y modernas con HTML, CSS y JavaScript.

- **HTML5**: Lenguaje de marcado estándar utilizado para estructurar el contenido de páginas web.

- **CSS3**: Lenguaje de hojas de estilo que define la presentación visual del contenido HTML, como colores, fuentes y diseño.

- **JavaScript (JS)**: Lenguaje de programación que permite añadir interactividad a las páginas web, como la actualización dinámica del carrito de pedidos.

- **PostgreSQL**: Sistema de gestión de base de datos relacional, robusto y de código abierto, usado para almacenar de manera estructurada la información de usuarios, productos y pedidos.

- **Django Admin**: Interfaz administrativa automática generada por Django que permite gestionar modelos de datos como productos, usuarios y pedidos.

- **CRUD (Create, Read, Update, Delete)**: Conjunto de operaciones básicas que se pueden realizar sobre los datos: crear, leer, actualizar y eliminar registros.

- **API (Application Programming Interface)**: Conjunto de reglas que permiten que diferentes sistemas se comuniquen entre sí. En el proyecto se utiliza para conectar el frontend con el backend.

- **Autenticación segura**: Proceso técnico que garantiza que solo los usuarios autorizados puedan acceder a ciertas funcionalidades del sistema.

- **Microsoft Teams**: Plataforma de colaboración utilizada como canal de comunicación oficial durante el desarrollo del proyecto.

- **Correo SMTP**: Protocolo estándar de envío de correos electrónicos. Usado en el sistema para enviar notificaciones a los empleados.

- **Power Automate**: Servicio de Microsoft que permite automatizar flujos de trabajo, como enviar correos automáticos cuando se aprueba un pedido.

- **Hosting en AWS**: Servicio en la nube de Amazon utilizado para desplegar y escalar la plataforma, garantizando disponibilidad y rendimiento.

- **Control de versiones con GitHub**: Herramienta para gestionar el historial de cambios en el código fuente del proyecto, facilitando la colaboración entre los desarrolladores.

- **Recomendador (IA)**: Módulo propuesto basado en inteligencia artificial (OpenAI o Gemini) que podría sugerir productos a los empleados según sus preferencias o historial.

- **Diagrama de arquitectura**: Representación gráfica de los componentes del sistema y su interacción. Útil para entender la estructura general del software.

- **Microservicios**: Enfoque de arquitectura en el que el sistema está compuesto por pequeños servicios independientes que se comunican entre sí, mejorando la escalabilidad.

- **Encriptación de contraseñas (bcrypt/Argon2)**: Técnicas para almacenar contraseñas de forma segura en la base de datos, protegiendo los datos de los usuarios en caso de filtraciones.

- **TLS (Transport Layer Security)**: Protocolo de seguridad para cifrar la comunicación entre el cliente y el servidor, garantizando confidencialidad de los datos.

- **SaaS (Software as a Service)**: Modelo de negocio en el cual el software se ofrece como un servicio en la nube accesible mediante suscripción.



# 2. Determinación de necesidades
### 2.1 Requisitos funcionales 
<table border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th>#</th>
      <th>Nombre</th>
      <th>Requisito</th>
      <th>Criterios de Aceptación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Visualizar productos</td>
      <td>El sistema debe permitir a cualquier usuario visualizar la lista completa de productos disponibles.</td>
      <td>
        • Se muestra una lista con todos los productos disponibles en la base de datos.<br>
        • Cada producto incluye nombre, imagen y precio.<br>
        • El listado es accesible sin necesidad de iniciar sesión.
      </td>
    </tr>
    <tr>
      <td>2</td>
      <td>Visualizar detalles de producto</td>
      <td>El sistema debe permitir a los usuarios visualizar los detalles de un producto al hacer clic sobre él.</td>
      <td>
        • Se muestra una página con el nombre, imagen, descripción, precio y estado del pedido mínimo del producto seleccionado.<br>
        • El enlace desde la lista de productos redirige correctamente a la página de detalles.
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>Filtrar productos por marca</td>
      <td>El sistema debe permitir a los usuarios filtrar los productos por marca.</td>
      <td>
        • Existe un menú desplegable o filtro para seleccionar la marca.<br>
        • Al seleccionar una marca, se muestran solo los productos correspondientes a esa marca.<br>
        • El filtro es aplicable desde la vista general de productos.
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>Autenticar usuarios</td>
      <td>El sistema debe permitir el inicio de sesión a los usuarios mediante autenticación con dos factores (2FA).</td>
      <td>
        • El usuario debe ingresar credenciales válidas (usuario y contraseña).<br>
        • Después, debe validar un segundo factor (por ejemplo, código enviado al correo o app).<br>
        • Si ambas validaciones son exitosas, el usuario accede al sistema.
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>Registrar cuentas</td>
      <td>El sistema debe permitir al administrador registrar nuevas cuentas de usuario.</td>
      <td>
        • Existe una vista exclusiva para el administrador con un formulario de registro.<br>
        • El administrador puede registrar al menos nombre, correo y rol del nuevo usuario.<br>
        • Se muestra confirmación de registro exitoso.
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>Ingresar como administrador</td>
      <td>El sistema debe permitir el ingreso exclusivo del administrador mediante autenticación.</td>
      <td>
        • El administrador accede usando sus credenciales.<br>
        • Se verifica el rol del usuario y se permite el acceso solo si es administrador.<br>
        • Redirección a la vista de administración al iniciar sesión.
      </td>
    </tr>
    <tr>
      <td>7</td>
      <td>Cargar empleados</td>
      <td>El sistema debe permitir al administrador cargar datos de empleados mediante archivos Excel.</td>
      <td>
        • Se acepta archivos .xlsx con formato predeterminado.<br>
        • Los datos se almacenan correctamente en la base de datos.<br>
        • Se muestran errores si el formato del archivo es incorrecto.
      </td>
    </tr>
    <tr>
      <td>8</td>
      <td>Cargar productos</td>
      <td>El sistema debe permitir al administrador cargar productos desde archivos Excel.</td>
      <td>
        • El sistema valida la estructura del archivo.<br>
        • Se insertan correctamente los productos nuevos o se actualizan si ya existen.<br>
        • Se genera una notificación de éxito o errores detectados.
      </td>
    </tr>
    <tr>
      <td>9</td>
      <td>Exportar informes</td>
      <td>El sistema debe permitir exportar informes en formato Excel.</td>
      <td>
        • El administrador puede seleccionar el tipo de informe (productos, empleados, etc.).<br>
        • El sistema genera un archivo .xlsx con los datos solicitados.<br>
        • El archivo puede ser descargado directamente desde la interfaz.
      </td>
    </tr>
    <tr>
      <td>10</td>
      <td>Permitir Búsqueda general</td>
      <td>El sistema debe permitir a los usuarios buscar productos por nombre o palabra clave.</td>
      <td>
        • El usuario introduce una palabra clave en una barra de búsqueda.<br>
        • Se muestra una lista de productos que coinciden parcial o totalmente.<br>
        • La búsqueda es sensible a mayúsculas y minúsculas.
      </td>
    </tr>
    <tr>
    <td>11</td>
    <td>Permitir Búsqueda con filtros</td>
    <td>El sistema debe permitir a los usuarios realizar búsquedas de productos aplicando filtros como marca o precio.</td>
    <td>
      • Se permite combinar varios filtros (marca, rango de precio, categoría, etc.).<br>
      • El sistema actualiza la lista de productos en tiempo real o tras aplicar los filtros.<br>
      • Se muestra un mensaje si no hay resultados.
    </td>
  </tr>
  <tr>
    <td>12</td>
    <td>Agregar productos al carrito</td>
    <td>El sistema debe permitir a los usuarios agregar productos al carrito, con un máximo de cinco productos.</td>
    <td>
      • El usuario puede agregar productos desde la lista o detalles.<br>
      • El sistema impide agregar más de cinco productos.<br>
      • Se muestra un mensaje de advertencia si se supera el límite.
    </td>
  </tr>
  <tr>
    <td>13</td>
    <td>Eliminar productos del carrito</td>
    <td>El sistema debe permitir a los usuarios eliminar productos del carrito.</td>
    <td>
      • Junto a cada producto en el carrito hay un botón de "Eliminar".<br>
      • Al hacer clic, el producto se elimina del carrito y se actualiza la vista.<br>
      • Se muestra un mensaje de confirmación o alerta si el carrito queda vacío.
    </td>
  </tr>
  <tr>
    <td>14</td>
    <td>Acceder al carrito</td>
    <td>El sistema debe permitir a los usuarios acceder y visualizar su carrito de productos.</td>
    <td>
      • El usuario puede acceder al carrito desde cualquier vista mediante un botón o enlace.<br>
      • El carrito muestra los productos agregados, cantidades y subtotal.
    </td>
  </tr>
  <tr>
    <td>15</td>
    <td>Programar fechas</td>
    <td>El sistema debe permitir al administrador programar fechas importantes para la campaña (inicio, fin, etc.).</td>
    <td>
      • El administrador accede a un formulario para definir fechas.<br>
      • El sistema valida que la fecha de fin sea posterior a la de inicio.<br>
      • Se almacena la configuración en la base de datos.
    </td>
  </tr>
  <tr>
    <td>16</td>
    <td>Programar disponibilidad de la página</td>
    <td>El sistema debe permitir al administrador establecer la duración de disponibilidad de la página.</td>
    <td>
      • Se muestra una opción para definir intervalo de disponibilidad.<br>
      • El sistema restringe el acceso fuera de ese intervalo, mostrando un mensaje.<br>
      • Se notifica al usuario el período de disponibilidad en la interfaz.
    </td>
  </tr>
  <tr>
    <td>17</td>
    <td>Visualizar mensaje de pedido mínimo</td>
    <td>El sistema debe mostrar un mensaje al usuario si el pedido en el carrito no cumple con un monto mínimo requerido.</td>
    <td>
      • Se muestra automáticamente un mensaje si el valor total no alcanza el mínimo.<br>
      • El mensaje incluye el monto faltante para cumplir el mínimo.<br>
      • No se permite finalizar el pedido hasta cumplir el monto.
    </td>
  </tr>
  <tr>
    <td>18</td>
    <td>Notificar estado de pedido</td>
    <td>El sistema debe notificar al usuario el estado de su pedido una vez finalice la campaña.</td>
    <td>
      • El sistema envía una notificación (correo o interna) con el estado del pedido.<br>
      • La notificación se activa automáticamente al finalizar la campaña.<br>
      • El usuario puede consultar el estado también desde su perfil.
    </td>
  </tr>
  <tr>
    <td>19</td>
    <td>Mostrar estado mínimo del pedido</td>
    <td>El sistema debe mostrar el estado del cumplimiento del pedido mínimo en los detalles del producto.</td>
    <td>
      • En la página del producto se muestra cuántas unidades han sido solicitadas.<br>
      • Se indica si ya se cumplió el mínimo requerido o cuánto falta.<br>
      • La información se actualiza en tiempo real o periódicamente.
    </td>
  </tr>
  <tr>
    <td>20</td>
    <td>Mostrar reportes por producto</td>
    <td>El sistema debe permitir al administrador visualizar reportes detallados por producto.</td>
    <td>
      • Se presenta un listado con métricas como total de pedidos, estado del mínimo, etc.<br>
      • Se puede exportar el reporte en Excel.<br>
      • Los datos se actualizan diariamente o al cierre de la campaña.
    </td>
  </tr>
  <tr>
    <td>21</td>
    <td>Mostrar reportes por empleado</td>
    <td>El sistema debe permitir al administrador visualizar reportes detallados por empleado.</td>
    <td>
      • Se muestra el desempeño de cada empleado (ventas, cumplimiento, etc.).<br>
      • Se puede seleccionar un empleado específico para ver su reporte.<br>
      • El reporte es exportable a Excel.
    </td>
  </tr>
  <tr>
    <td>22</td>
    <td>Permitir búsqueda en reportes</td>
    <td>El sistema debe permitir al administrador realizar búsquedas dentro de los reportes.</td>
    <td>
      • Existe un campo de búsqueda en la vista de reportes.<br>
      • Se pueden buscar productos o empleados por nombre o ID.<br>
      • La búsqueda filtra dinámicamente los resultados.
    </td>
  </tr>
  <tr>
    <td>23</td>
    <td>Calcular de nómina</td>
    <td>El sistema debe calcular automáticamente la nómina de cada empleado y verificar que se cumpla el salario mínimo legal vigente.</td>
    <td>
      • El cálculo considera ventas u otras métricas establecidas.<br>
      • Se genera una alerta si algún empleado no cumple con el mínimo legal.<br>
      • El administrador puede revisar los cálculos y exportarlos.
    </td>
  </tr>
  </tbody>
</table>


### 2.2 Exploración de antecedentes 
Estas con algunos de los istemas que encontramos con similitud a lo requerido 
### Comparativa de Plataformas de Beneficios para Empleados

<table>
  <thead>
    <tr>
      <th>Aspecto</th>
      <th>Bonda</th>
      <th>CSC de la Alcaldía de Medellín</th>
      <th>Empuls</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Funcionalidad</strong></td>
      <td>Cupones, reconocimientos, puntos, comunicación y sorteos</td>
      <td>Catálogo de herramientas y beneficios con buscador y filtros.<br>Carrito de compras interno.</td>
      <td>Combina beneficios, acceso anticipado a salarios, gamificación.</td>
    </tr>
    <tr>
      <td><strong>UX</strong></td>
      <td>Interfaz atractiva, navegación fácil, buena onboarding</td>
      <td>Interfaz intuitiva y responsive.<br>Login con autenticación segura</td>
      <td>Experiencia personalizada con IA.</td>
    </tr>
    <tr>
      <td><strong>Tecnologías</strong></td>
      <td>Infraestructura con AWS, Google Cloud, autoescalable.<br>Integración con SSO y API’s</td>
      <td>React, Angular o Vue.js.<br>PostgreSQL / MySQL.<br>AWS</td>
      <td>Backend inteligente, nube, analítica avanzada.</td>
    </tr>
    <tr>
      <td><strong>Modelo de Negocio</strong></td>
      <td>Pago según módulos elegidos (gratis módulos iniciales) y servicios</td>
      <td>Plataforma interna corporativa</td>
      <td>SaaS escalable por usuario</td>
    </tr>
    <tr>
      <td><strong>Seguridad</strong></td>
      <td>Datos cifrados TLS 1.2 y AES-256 en reposo.<br>Infraestructura certificada AWS / Google</td>
      <td>Encriptación de contraseñas (bcrypt/Argon2).<br>HTTPS y TLS.</td>
      <td>Cifrado de datos.<br>Cumplimiento de estándares.</td>
    </tr>
    <tr>
      <td><strong>Rendimiento</strong></td>
      <td>Plataforma altamente escalable en LATAM atendiendo miles de usuarios</td>
      <td>Redis / Memcached.<br>Escalabilidad horizontal con microservicios.</td>
      <td>Enfoque en engagement y retención.</td>
    </tr>
  </tbody>
</table>


# 3. User Story Mapping y Backlog del Producto  
### 3.1 Story Mapping 

![User Story Map](https://github.com/user-attachments/assets/abf764fb-0cb3-4193-be4f-b2c984dfc614)



### 3.2 Backlog

El backlog propuesto para el proyecto puede ser encontrado en el enlace a continuación:
[Backlog](https://github.com/users/Marianavc02/projects/6)
### 3.3 Sprint 1 Planning

Los requisitos Definidos para realizarse durante el sprint 1 pueden visualizarse en el backlog del proyecto, allí estan definidas con su respectivo responsable, criterios de aceptación, además de su prioridad y estimación (Días).
 
Pueden ser identificados con la etiqueta Sprint 1 de color azul. 
La primera reunión para dar incio al trabajo para este sprint esta programada con el equipo de trabajo y el cliente el día 12 de Agosto a las 10:30 am. 

[Backlog](https://github.com/users/Marianavc02/projects/6/views/1)

# 4. Diseño de la arquitectura.
### 4.1 Alcance

# Alcance del MVP

El MVP (Producto Mínimo Viable) del sistema consistirá en una aplicación web empresarial cerrada, diseñada para facilitar la venta interna de productos a empleados a precio de fabricación, durante campañas temporales definidas por la empresa.

## Funcionalidades mínimas del MVP

El MVP incluirá al menos 20 de los 23 requisitos funcionales definidos, distribuidos en 3 sprints, priorizando aquellos directamente relacionados con:

- Visualización y filtrado de productos
- Gestión del carrito con restricciones de compra
- Control de acceso seguro (solo usuarios autorizados)
- Subida de productos y empleados desde archivos Excel
- Generación de reportes y control de nómina
- Fechas de inicio y duración de campañas

Si durante el desarrollo alguna funcionalidad prioritaria no puede ser completada en su sprint, será trasladada al siguiente, y funcionalidades menos críticas podrán ser descartadas.

---


### 4.2 Dimensiones del sistema y Requisitos no funcionales

# Dimensiones del sistema y requisitos no funcionales

A continuación, se describen las principales dimensiones y consideraciones técnicas que deben guiar el diseño del sistema:

## Dimensiones clave

- **Usuarios esperados:** Aprox. 400 empleados habilitados para usar la plataforma.
- **Administradores:** 1 a 3 usuarios con permisos especiales.
- **Disponibilidad:** Solo durante campañas (3 a 7 días), con baja actividad fuera de campaña.
- **Picos de concurrencia:** Se espera entre 50 y 100 usuarios concurrentes en momentos clave.
- **Peticiones por segundo:** Estimadas entre 10 y 30 durante horas pico.
- **Tiempo máximo de respuesta aceptable:** < 2 segundos por solicitud.

---

# Requisitos No Funcionales

| Nº | Nombre                                         | Descripción                                                                 |
|----|-----------------------------------------------|-----------------------------------------------------------------------------|
| 1  | Soporte para múltiples usuarios simultáneos    | El sistema debe soportar al menos 400 usuarios conectados simultáneamente sin afectar el rendimiento. |
| 2  | Interfaz comprensible                          | La interfaz debe ser fácil de entender para usuarios sin experiencia técnica, con iconos claros y textos explicativos. |
| 3  | Compatibilidad con dispositivos                | La aplicación debe ser completamente funcional tanto en dispositivos móviles (celulares y tabletas) como en computadores de escritorio. |
| 4  | Sección de ayuda                               | Debe existir una sección de ayuda dentro del sistema que permita resolver dudas frecuentes y brindar soporte básico. |
| 5  | Tiempo de carga de productos                   | La lista de productos debe cargarse completamente en menos de 2 segundos bajo condiciones normales de red. |
| 6  | Autenticación segura                           | El sistema debe usar Microsoft Authenticator y cuentas de Outlook para verificar la identidad de los usuarios. No se permite el registro libre. |
| 7  | Control de acceso por roles                    | El sistema debe restringir funcionalidades según el rol del usuario (administrador o empleado). |
| 8 | Protección de datos                            | Toda la información debe ser cifrada en tránsito (HTTPS) y en reposo. |
| 9 | Validación de condiciones de negocio           | El sistema debe evitar que un usuario agregue productos si con ello su salario baja del mínimo legal vigente. |
| 10 | Accesibilidad básica                           | El sistema debe cumplir con WCAG 2.1 nivel AA para accesibilidad mínima. |
| 11 | Usabilidad en campañas                         | Los mensajes deben ser claros cuando no se cumple el pedido mínimo o el salario mínimo. |
| 12 | Automatización de campañas                     | El sistema debe activar y desactivar automáticamente las campañas según las fechas configuradas por el administrador. |
| 13 | Exportación de reportes                        | El sistema debe permitir exportar reportes de empleados y productos en formato Excel. |
| 14 | Disponibilidad durante campañas                | El sistema debe garantizar una disponibilidad del 99.9% durante las campañas activas. |
| 15 | Rendimiento bajo carga                         | El sistema debe mantener un tiempo de respuesta inferior a 2 segundos con hasta 100 usuarios concurrentes. |
| 16 | Escalabilidad mínima                           | La arquitectura debe permitir escalar vertical u horizontalmente en caso de que se extienda el uso. |

---


### 4.3 Modelado del dominio
<img width="1074" height="692" alt="image" src="https://github.com/user-attachments/assets/838e934e-22ba-4e13-b638-19210b3b947c" />

### 4.4 Descripción de los componentes
<table border="1" cellspacing="0" cellpadding="8"> <thead> <tr> <th>#</th> <th>Componente</th> <th>Descripción</th> <th>Funcionalidad</th> <th>Tecnología</th> </tr> </thead> <tbody> <tr> <td>1</td> <td>Frontend Web</td> <td>Interfaz gráfica para usuarios y administradores</td> <td>Visualizar catálogo, gestionar pedidos, acceso a paneles</td> <td>HTML5, CSS3, Bootstrap 5</td> </tr> <tr> <td>2</td> <td>Backend</td> <td>Servidor que procesa la lógica del sistema</td> <td>Gestionar datos, aplicar reglas de negocio, servir API</td> <td>Django (Python)</td> </tr> <tr> <td>3</td> <td>Base de Datos</td> <td>Almacenamiento estructurado y persistente</td> <td>Guardar usuarios, productos, pedidos, logs</td> <td>PostgreSQL</td> </tr> <tr> <td>4</td> <td>Módulo de Autenticación</td> <td>Control de acceso al sistema</td> <td>Login, roles, recuperación de contraseña</td> <td>Microsoft Authenticator, Django auth</td> </tr> <tr> <td>5</td> <td>Gestión del Catálogo</td> <td>Muestra y administra los productos disponibles</td> <td>CRUD de productos, filtros, búsqueda</td> <td>Django (API), Bootstrap (interfaz)</td> </tr> <tr> <td>6</td> <td>Carrito de Pedidos</td> <td>Área donde el usuario agrega productos</td> <td>Agregar, modificar, eliminar productos antes de confirmar</td> <td>Frontend (HTML/JS), Django (lógica)</td> </tr> <tr> <td>7</td> <td>Gestión de Pedidos</td> <td>Creación y control de pedidos realizados</td> <td>Confirmar pedidos, validación, revisión de estado</td> <td>Django (Python), PostgreSQL</td> </tr> <tr> <td>8</td> <td>Panel Administrativo</td> <td>Herramienta para la gestión interna</td> <td>Aprobar/rechazar pedidos, gestionar productos</td> <td>HTML5, Bootstrap, Django Admin</td> </tr> <tr> <td>9</td> <td>Módulo de Reportes</td> <td>Generación de estadísticas e informes</td> <td>Exportar datos por fechas, usuarios, productos</td> <td>Django (CSV/Excel export), PostgreSQL</td> </tr> <tr> <td>10</td> <td>Sistema de Notificaciones</td> <td>Informa a los usuarios sobre el estado de sus pedidos</td> <td>Enviar confirmaciones, rechazos, actualizaciones</td> <td>Power Automate, correo SMTP</td> </tr> </tbody> </table>

### 4.5 Diagrama de componentes del sistema
![DiagramaComponentes](https://github.com/user-attachments/assets/a6f27853-2ed7-47f4-a258-f45ec56c2b0b)


### 4.6 Tecnologías 
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>COMPONENTE</th>
      <th>TECNOLOGÍA</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Frontend</td>
      <td>HTML5, CSS3, Bootstrap 5</td>
    </tr>
    <tr>
      <td>Backend</td>
      <td>Django (Python)</td>
    </tr>
    <tr>
      <td>Base de datos</td>
      <td>PostgreSQL</td>
    </tr>
    <tr>
      <td>Recomendador</td>
      <td>Open AI o Gemini</td>
    </tr>
    <tr>
      <td>Hosting</td>
      <td>Hosting propio de la empresa o AWS</td>
    </tr>
    <tr>
      <td>Control de versiones</td>
      <td>GitHub</td>
    </tr>
  </tbody>
</table>

# 5. Interfaces.

### 5.1 Prototipo
<!-- Contenedor general -->
<div style="display: flex; flex-wrap: wrap; gap: 20px;">

  <!-- Bloque vistas de escritorio -->
  <div style="flex: 1; min-width: 300px;">
    <p>
      <strong>Vista de escritorio:</strong> presenta la experiencia del usuario desde un computador, ideal para uso administrativo y navegación más amplia.
    </p>
    <img width="952" height="786" alt="Vista de escritorio general" src="https://github.com/user-attachments/assets/a8fdb388-2929-49ff-a0e6-1159041addd1" /><br>
    <ul>
      <li>
        <a href="https://www.figma.com/proto/dEMdRUjiGwbP4BbgiObwPx/Stanley-Black---Decker?page-id=0%3A1&node-id=144-5&p=f&viewport=144%2C246%2C0.1&t=hDhIzjxibaJYbDI5-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=144%3A5&show-proto-sidebar=1" target="_blank">
          Ver prototipo PC empleados
        </a>
      </li>
      <li>
        <a href="https://www.figma.com/proto/dEMdRUjiGwbP4BbgiObwPx/Stanley-Black---Decker?page-id=216%3A5&node-id=216-6&viewport=259%2C31%2C0.18&t=INlC6fX6ddYtvWqC-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=216%3A6" target="_blank">
          Ver prototipo PC administrador
        </a>
      </li>
    </ul>
  </div>

  <!-- Bloque vistas móviles -->
  <div style="flex: 1; min-width: 300px;">
    <p>
      <strong>Vista móvil:</strong> muestra cómo los empleados y administradores podrán acceder desde su celular de forma cómoda y responsive.
    </p>
    <ul>
      <li>
        <img width="237" height="306" alt="Vista móvil empleados" src="https://github.com/user-attachments/assets/6bfbd0a7-a1fe-4f5a-b158-03fe37dfadb0" /><br>
        <a href="https://www.figma.com/proto/dEMdRUjiGwbP4BbgiObwPx/Stanley-Black---Decker?page-id=76%3A3&node-id=76-5&viewport=159%2C117%2C0.29&t=62zwLlSkqYsLZhRq-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=76%3A5" target="_blank">
          Ver prototipo móvil empleados
        </a>
      </li>
      <li>
        <img width="448" height="366" alt="Vista móvil administrador" src="https://github.com/user-attachments/assets/34006290-361a-4abd-938c-c94824bf2e7e" /><br>
        <a href="https://www.figma.com/proto/dEMdRUjiGwbP4BbgiObwPx/Stanley-Black---Decker?page-id=205%3A4&node-id=205-721&viewport=289%2C95%2C0.16&t=xlNpWjQnjML4Kno7-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=205%3A721" target="_blank">
          Ver prototipo móvil administrador
        </a>
      </li>
    </ul>
  </div>

</div>


### 5.2 Prueba de prototipo

En la entrega realizada al cliente se realizaron algunas pruebas del mockup con su flujo básico y este fue aprobado por Luisa Vallejo quien es la encragada del proyecto, sin emabrgo, como grupo estamos a la espera de recibir la retroalimentación realizada por sus superiores. Esta retroalimentación la tendremos en una reunión que se llevará a cabo el día Martes 12 de Agosto a las 10:30 Am.
