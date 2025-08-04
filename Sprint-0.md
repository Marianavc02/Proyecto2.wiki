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
![DiagramaDeArquitectura](https://github.com/user-attachments/assets/cbc8175e-de2e-4107-8b21-2cbc6e62ca7a)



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

![User Story Map](https://github.com/user-attachments/assets/be71d412-a03b-4fd4-a168-996a95bf14ed)


### 3.2 Backlog
### 3.3 Sprint 1 Planning

# 4. Diseño de la arquitectura.
### 4.1 Alcance
### 4.2 Dimensiones del sistema y Requisitos no funcionales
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
### 5.2 Prueba de prototipo
