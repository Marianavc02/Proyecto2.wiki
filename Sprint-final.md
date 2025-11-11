<h2>Pruebas Funcionales Manuales</h2>

<p>
Durante el desarrollo del proyecto <strong>Stanley Black & Decker</strong>, se realizaron pruebas funcionales manuales con el objetivo de verificar que cada módulo del sistema cumpliera correctamente con los requerimientos establecidos. 
Estas pruebas permitieron detectar errores en etapas tempranas, validar el comportamiento esperado de las funcionalidades y asegurar una experiencia de usuario óptima.
</p>

<h3>1. Proceso Aplicado</h3>

<p>
El proceso de pruebas funcionales manuales consistió en la ejecución de distintos casos de prueba diseñados a partir de los requerimientos del sistema. 
Cada caso fue ejecutado manualmente, observando la respuesta de la aplicación ante diferentes escenarios.
Los principales módulos evaluados fueron: autenticación de usuarios, gestión de productos, consulta de catálogo, y registro de pedidos.
</p>

<p>
A continuación, se presenta un ejemplo del formato utilizado para registrar los resultados de las pruebas:
</p>

<table border="1" cellspacing="0" cellpadding="6">
  <thead style="background-color:#f2f2f2;">
    <tr>
      <th>Caso de Prueba</th>
      <th>Descripción</th>
      <th>Resultado Esperado</th>
      <th>Resultado Obtenido</th>
      <th>Estado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CP-01</td>
      <td>Iniciar sesión con credenciales válidas</td>
      <td>El sistema permite acceder al panel principal</td>
      <td>Acceso exitoso</td>
      <td> Aprobado</td>
    </tr>
    <tr>
      <td>CP-02</td>
      <td>Iniciar sesión con contraseña incorrecta</td>
      <td>Mostrar mensaje de error</td>
      <td>Se muestra “Credenciales inválidas”</td>
      <td> Aprobado</td>
    </tr>
    <tr>
      <td>CP-03</td>
      <td>aplicar filtros a productos</td>
      <td>Mostrar productos que cumplan con los filtros</td>
      <td>se mostro con exito los productos</td>
      <td> Aprobado</td>
    </tr>
    <tr>
      <td>CP-03</td>
      <td>aplicar filtros que no se cumplen</td>
      <td>que no muestre productos cuando ninguno cumple/td>
      <td>se mostro mensaje de que no hay productos para mostrar</td>
      <td> Aprobado</td>
    </tr>
  </tbody>
</table>

<h3>2. Resultados Obtenidos</h3>

<p>
Durante el proceso se ejecutaron un total de 20 casos de prueba, de los cuales 18 fueron exitosos y 2 presentaron errores menores relacionados con la muestra de mensajes de erro por parte de la pagina.
Los errores identificados fueron corregidos en la siguiente iteración de desarrollo, lo que permitió mejorar la estabilidad y confiabilidad del sistema.
</p>

<h3>3. Opinión Personal</h3>

<p>
La ejecución de pruebas funcionales manuales fue una experiencia enriquecedora, ya que permitió identificar detalles en la interfaz y en el flujo de la aplicación que no eran evidentes durante la fase de codificación.
Aunque este proceso requiere tiempo y atención al detalle, fue fundamental para garantizar la calidad del producto final y optimizar la experiencia del usuario dentro del sistema.
</p>

<h3>4. Ejemplos Visuales</h3>

<p>
A continuación se presentan algunas evidencias del proceso de prueba (capturas de pantalla, resultados de validaciones y reportes de errores detectados):
</p>

<ul>
  <li>Captura de prueba de inicio de sesión exitosa.</li>

![inicioDeSesiuonExitoso](https://github.com/user-attachments/assets/0be302e9-b0fa-49ee-a2e4-dc26391fbd47)

  <li>Captura de prueba de inicio de sesión con contraseña incorrecta.</li>

![contraseñaNoValida](https://github.com/user-attachments/assets/01c98e25-2ce2-4cbc-956f-e56b9bf8a67b)

  <li>captura de prueba de aplicacion de filtros.</li>

![aplicacionDeFiltros](https://github.com/user-attachments/assets/e26f0c58-6ae1-44f3-a939-2db4f9c5ecc9)

 <li>captura de prueba de aplicar filtros que no se cumplen.</li>

![FiltrosSIinProductos](https://github.com/user-attachments/assets/4fc895bb-7c78-45df-abdb-0173455e135d)

</ul>

<p>
En conclusión, las pruebas funcionales manuales desempeñaron un papel esencial en la validación del sistema <strong>Stanley Black & Decker</strong>, asegurando que cada funcionalidad operara conforme a los objetivos establecidos y ofreciendo una base sólida para futuras mejoras.
</p>



# Pruebas de usabilidad

Durante la ejecución de las pruebas de usabilidad se realizaron observaciones con usuarios reales pertenecientes al público objetivo del sistema. Estas pruebas permitieron evaluar aspectos como la facilidad de uso, la claridad de la interfaz, la eficiencia en la navegación y el nivel general de satisfacción del usuario; en estas pruebas fueron evaluadas 18 de las funcionalidades más relevantes del sistema. 

Las pruebas fueron llevadas a cabo con siete integrantes de la compañía Stanley Black & Decker Service Colombia S.A.S., quienes participaron tanto en pruebas de usuario como en pruebas de administrador. La sesión tuvo una duración total de una hora y se realizó de forma presencial en la sede de la compañía ubicada en El Poblado, el día 30 de octubre de 2025, por temas de disponibilidad de los participantes cada tarea se pudo probar solamnete con una persona.

Indicadores principales:

* Tiempo promedio de ejecución de las tareas: 1 minuto

* Cantidad de errores o dificultades presentadas: 2

* Nivel de satisfacción del usuario: 4/5

* Claridad de la interfaz y flujo de navegación: 4/5

## Resultados

### Efectividad

La efectividad se refiere al grado de exactitud y completitud con el que los usuarios logran los objetivos propuestos durante la interacción con el sistema.
En las pruebas, todos los participantes consiguieron completar las tareas planteadas exitosamente, reflejando un 100 % de tasa de éxito y un mínimo de errores (solo se registraron dos dificultades menores, sin impacto funcional).

Esto evidencia que las funcionalidades principales del sistema son comprensibles y que los usuarios pudieron realizar las acciones sin requerir asistencia o instrucciones adicionales. En términos de exactitud, no se identificaron casos de tareas mal ejecutadas, lo que demuestra una comprensión clara de los flujos de trabajo y objetivos dentro del sistema.

Resultado: Alta efectividad, con ejecución exitosa de todas las tareas y errores mínimos.

### Eficiencia

La eficiencia se midió observando el tiempo promedio y el número de interacciones necesarias para completar cada tarea. Los participantes realizaron las acciones con un promedio de 3 a 4 clics por tarea y un tiempo promedio de ejecución de 1 minuto, lo que indica un desempeño ágil y una navegación intuitiva.

Asimismo, los usuarios no necesitaron muchas ayudas externas ni repeticiones de tareas, lo cual muestra que el aprendizaje del sistema es rápido y que su diseño facilita la orientación inmediata. En comparación con estándares de usabilidad para entornos administrativos, el sistema presenta una relación óptima entre tiempo y exactitud, reforzando su carácter eficiente.

Resultado: Eficiencia elevada, con tiempos de ejecución bajos y procesos de navegación claros.

### Satisfacción

La satisfacción se relaciona con el grado de comodidad y actitud positiva de los usuarios frente al uso del sistema. En las pruebas, el nivel de satisfacción promedio fue de 4 sobre 5, lo que refleja una percepción muy favorable. Los comentarios expresados por los participantes destacaron la facilidad de uso, la claridad de la interfaz y la fluidez en las interacciones.

Además, se valoró positivamente la estética general del sistema, aunque algunos usuarios sugirieron pequeñas mejoras visuales y de alineación. Estas observaciones no afectan la funcionalidad, pero representan oportunidades para perfeccionar la experiencia visual.

Resultado: Alta satisfacción, con excelente aceptación general y observaciones estéticas menores.

### Conclusión General

La evaluación de usabilidad permitió recopilar información valiosa y retroalimentar de manera constructiva al equipo de desarrollo. La experiencia fue sumamente enriquecedora, ya que involucró a usuarios reales ajenos al equipo, lo cual proporcionó una perspectiva fresca y objetiva sobre la aplicación.

Este ejercicio ayudó a detectar detalles que podrían haber pasado inadvertidos internamente por nosotros como equipo de desarrollo y reafirmó la importancia de incluir pruebas con usuarios finales durante el proceso de diseño, incluso en etapas tempranas. Por ello, llegamos también a la conclusión de que la realización de estas pruebas con mayor anticipación habría permitido incorporar la totalidad de los ajustes sugeridos antes del cierre del desarrollo.

En términos globales, el sistema demuestra altos niveles de efectividad, eficiencia y satisfacción, cumpliendo con los principios de usabilidad y garantizando una experiencia de usuario clara, rápida y agradable, con oportunidades de mejora enfocadas principalmente en la presentación visual.


<section id="usabilidad-usuario-general">
  <h1>Prueba de Usabilidad – Usuario General</h1>

  <h2>1. Datos Generales</h2>
  <ul>
    <li><strong>Proyecto:</strong> SBD ToolBox</li>
    <li><strong>Fecha:</strong> 30/10/2025</li>
    <li><strong>Lugar:</strong> Stanley Black &amp; Decker Medellín</li>
    <li><strong>Evaluador:</strong> María Alejandra Ocampo</li>
    <li><strong>Tipo de usuario:</strong> Usuario</li>
  </ul>

  <h3>Duración estimada por prueba</h3>
  <table>
    <thead>
      <tr>
        <th>Prueba</th>
        <th>Tiempo estimado</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>1</td><td>3 min</td></tr>
      <tr><td>2</td><td>2 min</td></tr>
      <tr><td>3</td><td>2 min</td></tr>
      <tr><td>4</td><td>5 min</td></tr>
      <tr><td>5</td><td>1 min</td></tr>
    </tbody>
  </table>

  <h2>2. Información del participante</h2>
  <article>
    <h3>Participante 1</h3>
    <ul>
      <li><strong>Nombre/Código:</strong> Estefanía Segovia</li>
      <li><strong>Edad:</strong> 25</li>
      <li><strong>Cargo/Rol:</strong> HR Intern</li>
      <li><strong>Experiencia (1–5):</strong> 5</li>
      <li><strong>Observaciones iniciales:</strong> Ninguna</li>
    </ul>
  </article>
  <article>
    <h3>Participante 2</h3>
    <ul>
      <li><strong>Nombre/Código:</strong> Tatiana Cardona</li>
      <li><strong>Edad:</strong> 24</li>
      <li><strong>Cargo/Rol:</strong> HR Intern</li>
      <li><strong>Experiencia (1–5):</strong> 5</li>
      <li><strong>Observaciones iniciales:</strong> Ninguna</li>
    </ul>
  </article>

  <h2>3. Instrucciones generales</h2>
  <p>
    Evaluaremos qué tan fácil resulta usar el panel de usuario del sistema. Realiza las tareas tal como lo harías normalmente.
    Si algo no es claro, coméntalo en voz alta. Queremos conocer tu experiencia, no tus conocimientos técnicos.
  </p>
  <p>
    Tanto Estefanía como Tatiana realizaron las mismas pruebas, y cada una dio sus opiniones pertinentes.
  </p>

  <h2>4. Tareas a realizar</h2>
  <table>
    <thead>
      <tr>
        <th>#</th>
        <th>Tarea</th>
        <th>Completó (Estefanía)</th>
        <th>Tiempo (Estefanía)</th>
        <th>Errores (Estefanía)</th>
        <th>Clics (Estefanía)</th>
        <th>Dificultad (Estefanía)</th>
        <th>Completó (Tatiana)</th>
        <th>Tiempo (Tatiana)</th>
        <th>Errores (Tatiana)</th>
        <th>Clics (Tatiana)</th>
        <th>Dificultad (Tatiana)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>1</td>
        <td>Iniciar sesión en el sistema y acceder al catálogo de productos.</td>
        <td>Sí</td><td>1 min 15 s</td><td>0</td><td>4</td><td>1</td>
        <td>Sí</td><td>1 min 9 s</td><td>0</td><td>5</td><td>1</td>
      </tr>
      <tr>
        <td>2</td>
        <td>Buscar un producto específico usando la barra de búsqueda.</td>
        <td>Sí</td><td>9 s</td><td>0</td><td>2</td><td>1</td>
        <td>Sí</td><td>17 s</td><td>0</td><td>3</td><td>1</td>
      </tr>
      <tr>
        <td>3</td>
        <td>Buscar productos usando los filtros.</td>
        <td>Sí</td><td>38 s</td><td>0</td><td>5</td><td>1</td>
        <td>Sí</td><td>52 s</td><td>0</td><td>5</td><td>1</td>
      </tr>
      <tr>
        <td>4</td>
        <td>Agregar hasta 5 productos distintos al carrito (sin repetir referencias).</td>
        <td>Sí</td><td>5 min 32 s</td><td>0</td><td>17</td><td>1</td>
        <td>Sí</td><td>6 min 21 s</td><td>0</td><td>22</td><td>1</td>
      </tr>
      <tr>
        <td>5</td>
        <td>Intentar agregar un sexto producto y observar la respuesta del sistema.</td>
        <td>Sí</td><td>25 s</td><td>0</td><td>3</td><td>1</td>
        <td>Sí</td><td>15 s</td><td>0</td><td>2</td><td>1</td>
      </tr>
    </tbody>
  </table>

  <h2>5. Preguntas por tarea</h2>
  <article>
    <h3>Tarea 1 — Iniciar sesión y acceder al catálogo</h3>
    <h4>Comentario Estefanía</h4>
    <p>Iniciar sesión fue sencillo. El único inconveniente fue el tiempo de carga, explicado por el despliegue incompleto del sistema. Valoró la autenticación y el diseño del login por ser intuitivo y agradable.</p>
    <h4>Comentario Tatiana</h4>
    <p>Proceso rápido y simple; notó pequeño retraso. Destacó el login atractivo y claro. Al inicio no entendió el “catálogo”, luego comprendió su uso y le pareció práctico.</p>
  </article>

  <article>
    <h3>Tarea 2 — Buscar con barra</h3>
    <h4>Comentario Estefanía</h4>
    <p>Encontró fácilmente la barra de búsqueda y los resultados fueron correctos. Sistema rápido y eficiente.</p>
    <h4>Comentario Tatiana</h4>
    <p>Ubicación visible; resultados correctos. Sugirió agregar autocompletar. Buen tiempo de respuesta.</p>
  </article>

  <article>
    <h3>Tarea 3 — Buscar con filtros</h3>
    <h4>Comentario Estefanía</h4>
    <p>Filtros fáciles de usar pero pocos. Sugirió categorías por tipo de producto y nombres más claros.</p>
    <h4>Comentario Tatiana</h4>
    <p>Filtros simples pero categorías confusas. Funcionamiento correcto, especialmente el filtro de precio.</p>
  </article>

  <article>
    <h3>Tarea 4 — Agregar productos al carrito</h3>
    <h4>Comentario Estefanía</h4>
    <p>Proceso intuitivo, similar a una tienda virtual. Propuso ampliar el ícono del carrito. Notó mensajes sobre pedidos mínimos que podrían confundir sin leer políticas.</p>
    <h4>Comentario Tatiana</h4>
    <p>Flujo práctico, confirmaciones claras. Catálogo bien organizado y fácil de usar.</p>
  </article>

  <article>
    <h3>Tarea 5 — Intentar agregar un sexto producto</h3>
    <h4>Comentario Estefanía</h4>
    <p>El banner que indicaba el límite fue claro y útil. En caso de cambiar selección, eliminaría un producto.</p>
    <h4>Comentario Tatiana</h4>
    <p>Mensaje emergente automático. Texto corto y claro; indicó que reemplazaría un producto por otro.</p>
  </article>

  <h2>6. Evaluación de la experiencia (1 = Muy en desacuerdo, 5 = Muy de acuerdo)</h2>
  <article>
    <h3>Evaluación — Estefanía</h3>
    <table>
      <thead><tr><th>Ítem</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th></tr></thead>
      <tbody>
        <tr><td>La aplicación es fácil de entender y usar</td><td></td><td></td><td></td><td></td><td>X</td></tr>
        <tr><td>Los íconos y textos son claros</td><td></td><td></td><td></td><td></td><td>X</td></tr>
        <tr><td>Las funciones principales son fáciles de encontrar</td><td></td><td></td><td></td><td></td><td>X</td></tr>
        <tr><td>El diseño visual me resulta agradable</td><td></td><td></td><td></td><td></td><td>X</td></tr>
        <tr><td>Usaría esta aplicación nuevamente</td><td></td><td></td><td></td><td></td><td>X</td></tr>
      </tbody>
    </table>
  </article>

  <article>
    <h3>Evaluación — Tatiana</h3>
    <table>
      <thead><tr><th>Ítem</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th></tr></thead>
      <tbody>
        <tr><td>La aplicación es fácil de entender y usar</td><td></td><td></td><td></td><td></td><td>X</td></tr>
        <tr><td>Los íconos y textos son claros</td><td></td><td></td><td></td><td></td><td>X</td></tr>
        <tr><td>Las funciones principales son fáciles de encontrar</td><td></td><td></td><td></td><td></td><td>X</td></tr>
        <tr><td>El diseño visual me resulta agradable</td><td></td><td></td><td></td><td>X</td><td></td></tr>
        <tr><td>Usaría esta aplicación nuevamente</td><td></td><td></td><td></td><td></td><td>X</td></tr>
      </tbody>
    </table>
  </article>

  <h2>7. Comentarios finales</h2>
  <article>
    <h3>Opinión de Estefanía</h3>
    <ul>
      <li><strong>Lo que más le gustó:</strong> Interfaz intuitiva, colores armónicos (amarillo y negro) agradables a la vista.</li>
      <li><strong>Parte confusa:</strong> Ninguna; todo fue claro y organizado.</li>
      <li><strong>Mejoras sugeridas:</strong> Reducir tiempos de carga, más imágenes, categorías precisas, barra de búsqueda más visible y filtros generales.</li>
    </ul>
  </article>
  <article>
    <h3>Opinión de Tatiana</h3>
    <ul>
      <li><strong>Lo que más le gustó:</strong> Interfaz limpia y ordenada, aunque le gustaría más elementos visuales.</li>
      <li><strong>Parte confusa:</strong> Ninguna; aplicación fácil de manejar.</li>
      <li><strong>Mejoras sugeridas:</strong> Mejorar rendimiento del sistema y añadir más imágenes.</li>
    </ul>
  </article>
</section>



<section id="usabilidad-usuario-no-admin">
  <h1>Prueba de Usabilidad – Usuario no administrador</h1>

  <h2>1. Datos Generales</h2>
  <ul>
    <li><strong>Proyecto:</strong> SBDToolbox</li>
    <li><strong>Fecha:</strong> 30 de octubre de 2025</li>
    <li><strong>Lugar:</strong> Oficinas Stanley Black &amp; Decker</li>
    <li><strong>Evaluador:</strong> Camilo Salazar</li>
    <li><strong>Duración estimada:</strong> 1 hora</li>
    <li><strong>Tipo de usuario:</strong> Usuario no administrador</li>
  </ul>

  <h2>2. Información del participante</h2>
  <article>
    <h3>Participante 1</h3>
    <ul>
      <li><strong>Nombre/Código:</strong> Yerline Moreno</li>
      <li><strong>Edad:</strong> N/A</li>
      <li><strong>Cargo/Rol:</strong> EHS</li>
      <li><strong>Nivel de experiencia con sistemas administrativos (1–5):</strong> 2</li>
      <li><strong>Observaciones iniciales:</strong> El objetivo de la página es interesante.</li>
    </ul>
  </article>
  <article>
    <h3>Participante 2</h3>
    <ul>
      <li><strong>Nombre/Código:</strong> Juan José Ángel</li>
      <li><strong>Edad:</strong> N/A</li>
      <li><strong>Cargo/Rol:</strong> Customer Service HR</li>
      <li><strong>Nivel de experiencia con sistemas administrativos (1–5):</strong> 3</li>
      <li><strong>Observaciones iniciales:</strong> El objetivo de la página es interesante.</li>
    </ul>
  </article>

  <h2>3. Instrucciones generales</h2>
  <p>
    Evaluaremos qué tan fácil resulta usar el panel de usuario del sistema. Realiza las tareas tal como lo harías normalmente. 
    Si algo no es claro, coméntalo en voz alta. Queremos conocer tu experiencia, no tus conocimientos técnicos.
  </p>

  <h2>4. Tareas a realizar</h2>
  <table>
    <thead>
      <tr>
        <th>#</th>
        <th>Tarea</th>
        <th>Completó (Sí/No)</th>
        <th>Tiempo</th>
        <th>Errores</th>
        <th>Clics</th>
        <th>Dificultad (1–5)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>6</td>
        <td>Seleccionar un producto con pedido mínimo y verificar la respuesta del sistema.</td>
        <td>Sí</td>
        <td>30 s</td>
        <td>N/A</td>
        <td>3</td>
        <td>1</td>
      </tr>
      <tr>
        <td>7</td>
        <td>Revisar y confirmar el pedido final.</td>
        <td>Sí</td>
        <td>10 s</td>
        <td>N/A</td>
        <td>1</td>
        <td>2</td>
      </tr>
      <tr>
        <td>8</td>
        <td>Intentar acceder al sistema fuera de temporada y verificar el mensaje mostrado.</td>
        <td>No</td>
        <td>N/A</td>
        <td>N/A</td>
        <td>N/A</td>
        <td>N/A</td>
      </tr>
      <tr>
        <td>13</td>
        <td>Observar y evaluar la claridad de los mensajes, alertas y navegación general del sistema.</td>
        <td>Sí</td>
        <td>10 s</td>
        <td>N/A</td>
        <td>2</td>
        <td>2</td>
      </tr>
    </tbody>
  </table>

  <h2>5. Preguntas por tarea</h2>

  <article id="tarea6">
    <h3>Tarea 6 — Seleccionar un producto con pedido mínimo</h3>
    <p><strong>Pregunta:</strong> ¿Notaste fácilmente que el producto tenía un pedido mínimo? ¿El mensaje o validación fue clara?</p>
    <p><strong>Comentario:</strong> Fue evidente el pedido mínimo del producto, y el mensaje de validación fue claro.</p>
  </article>

  <article id="tarea7">
    <h3>Tarea 7 — Revisar y confirmar el pedido final</h3>
    <ul>
      <li><strong>¿La información del pedido era fácil de revisar?</strong> Sí.</li>
      <li><strong>¿Encontraste fácilmente la opción de confirmar?</strong> Sí, la opción de confirmar fue sencilla de hallar.</li>
      <li><strong>¿Qué tan seguro te sientes de que se pidió lo que seleccionaste?</strong> Está confiado de que se pidió correctamente lo que seleccionó.</li>
    </ul>
  </article>

  <article id="tarea8">
    <h3>Tarea 8 — Intentar acceder al sistema fuera de temporada</h3>
    <ul>
      <li><strong>¿El mensaje sobre la disponibilidad fue claro?</strong> N/A</li>
      <li><strong>¿Entendiste por qué no podías acceder?</strong> N/A</li>
      <li><strong>¿Te pareció informativo o restrictivo?</strong> N/A</li>
    </ul>
  </article>

  <article id="tarea13">
    <h3>Tarea 13 — Observar y evaluar la claridad de mensajes, alertas y navegación</h3>
    <ul>
      <li><strong>¿Los mensajes te parecieron claros y útiles?</strong> Sí, los mensajes guiaban por el recorrido de la página.</li>
      <li><strong>¿En algún momento no entendiste qué hacía el sistema?</strong> No, todo fue claro durante el uso.</li>
      <li><strong>¿Qué parte te pareció más fácil o confusa?</strong> La parte más confusa fue al seleccionar un producto.</li>
    </ul>
  </article>

  <h2>6. Evaluación de la experiencia (1 = Muy en desacuerdo, 5 = Muy de acuerdo)</h2>
  <table>
    <thead>
      <tr>
        <th>Pregunta</th>
        <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>La aplicación es fácil de entender y usar</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
      <tr>
        <td>Los íconos y textos son claros</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
      <tr>
        <td>Las funciones principales son fáciles de encontrar</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
      <tr>
        <td>El diseño visual me resulta agradable</td>
        <td></td><td></td><td></td><td>X</td><td></td>
      </tr>
      <tr>
        <td>Usaría esta aplicación nuevamente</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
    </tbody>
  </table>

  <h2>7. Comentarios finales</h2>
  <ul>
    <li><strong>¿Qué fue lo que más te gustó de la app?</strong> Todo se hace en pocos pasos y es agradable a la vista.</li>
    <li><strong>¿Qué parte te resultó más confusa o difícil?</strong> La selección de productos; al no mostrarse todos juntos puede resultar confuso.</li>
    <li><strong>¿Qué mejorarías o agregarías?</strong> Reemplazar los nombres de las empresas por sus logos, permitir aplicar filtros a todos los productos a la vez y añadir un pie de página.</li>
  </ul>
</section>

<section id="usabilidad-admin-andrea-franco">
  <h1>Prueba de Usabilidad – Administrador</h1>

  <h2>1. Datos Generales</h2>
  <ul>
    <li><strong>Proyecto:</strong> SBD ToolBox</li>
    <li><strong>Fecha:</strong> 30/10/2025</li>
    <li><strong>Lugar:</strong> Oficinas Stanley Black &amp; Decker Medellín (Poblado, edificio One Plaza)</li>
    <li><strong>Evaluador:</strong> Alexandra Hurtado David</li>
    <li><strong>Duración estimada:</strong> 1 hora</li>
    <li><strong>Tipo de usuario:</strong> Administrador</li>
  </ul>

  <h2>2. Información del participante</h2>
  <ul>
    <li><strong>Nombre/Código:</strong> Andrea Franco</li>
    <li><strong>Cargo/Rol:</strong> HR Assistant</li>
    <li><strong>Nivel de experiencia con sistemas administrativos (1–5):</strong> 3</li>
    <li><strong>Observaciones iniciales:</strong>Será una de las administradoras del sistema</li>
  </ul>

  <h2>3. Instrucciones generales</h2>
  <p>
    Evaluaremos qué tan fácil resulta usar el panel administrativo del sistema. 
    Realiza las tareas tal como lo harías normalmente. 
    Si algo no es claro, coméntalo; queremos que pienses todo el tiempo en voz alta. 
    Nuestro objetivo es conocer tu experiencia, no tus conocimientos técnicos.
  </p>

  <h2>4. Tareas a realizar</h2>
  <table>
    <thead>
      <tr>
        <th>Tarea</th>
        <th>Completó (Sí/No)</th>
        <th>Tiempo</th>
        <th>Errores</th>
        <th>Clics</th>
        <th>Dificultad (1–5)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Cargar un archivo Excel con nuevos empleados</td>
        <td>Sí</td>
        <td>3 s</td>
        <td>No</td>
        <td>3</td>
        <td>1</td>
      </tr>
      <tr>
        <td>Cargar un archivo Excel con productos</td>
        <td>Sí</td>
        <td>1 min</td>
        <td>Ingresó al archivo incorrecto. Sugirió mejorar los nombres para que sean más explícitos.</td>
        <td>5</td>
        <td>2</td>
      </tr>
      <tr>
        <td>Visualizar la ventana emergente sobre la política de compra</td>
        <td>Sí</td>
        <td>0.5 s</td>
        <td>No</td>
        <td>1</td>
        <td>1</td>
      </tr>
    </tbody>
  </table>

  <h2>5. Preguntas por tarea</h2>

  <article id="tarea14">
    <h3>Tarea 14 — Cargar archivo Excel con nuevos empleados</h3>
    <ul>
      <li><strong>¿Encontraste fácilmente la opción de carga?</strong> Sí.</li>
      <li><strong>¿El sistema indicó el formato correcto del archivo?</strong> Sí.</li>
      <li><strong>¿Los empleados aparecieron correctamente?</strong> Sí.</li>
    </ul>
  </article>

  <article id="tarea15">
    <h3>Tarea 15 — Cargar archivo Excel con productos</h3>
    <ul>
      <li><strong>¿El proceso fue similar al de carga de empleados?</strong> Sí, aunque requirió un archivo adicional.</li>
      <li><strong>¿El sistema mostró algún mensaje de éxito o error?</strong> Sí, se mostró una notificación de carga exitosa.</li>
      <li><strong>¿Los productos se reflejaron correctamente?</strong> Sí, con sus campos completos.</li>
    </ul>
  </article>

  <article id="tarea17">
    <h3>Tarea 17 — Visualizar ventana emergente de política de compra</h3>
    <ul>
      <li><strong>¿Viste la ventana emergente al iniciar sesión?</strong> Sí, se visualizaron las políticas de compra.</li>
      <li><strong>¿El mensaje fue claro y comprensible?</strong> Sí, era un documento oficial de la compañía.</li>
      <li><strong>¿Te resultó fácil cerrarla y continuar?</strong> Sí, el proceso fue rápido.</li>
    </ul>
  </article>

  <h2>6. Evaluación de la experiencia (1 = Muy en desacuerdo, 5 = Muy de acuerdo)</h2>
  <table>
    <thead>
      <tr>
        <th>Pregunta</th>
        <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>La aplicación es fácil de entender y usar</td>
        <td></td><td></td><td></td><td>X</td><td></td>
      </tr>
      <tr>
        <td>Los íconos y textos son claros</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
      <tr>
        <td>Las funciones principales son fáciles de encontrar</td>
        <td></td><td></td><td></td><td>X</td><td></td>
      </tr>
      <tr>
        <td>El diseño visual me resulta agradable</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
      <tr>
        <td>Usaría esta aplicación nuevamente</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
    </tbody>
  </table>

  <h2>7. Comentarios finales</h2>
  <ul>
    <li><strong>¿Qué fue lo que más te gustó de la app?</strong> Es bastante interactiva e intuitiva; la interfaz es estética y acorde a la compañía.</li>
    <li><strong>¿Qué parte te resultó más confusa o difícil?</strong> La carga de productos puede ser un poco confusa, ya que requiere más de un documento, aunque comprendió el motivo.</li>
    <li><strong>¿Qué mejorarías o agregarías?</strong> Ninguna mejora adicional sugerida.</li>
  </ul>
</section>

<section id="usabilidad-admin-mateo-quintero">
  <h1>Prueba de Usabilidad – Administrador</h1>

  <h2>1. Datos Generales</h2>
  <ul>
    <li><strong>Proyecto:</strong> SANTALEY BLACK AND DECKER</li>
    <li><strong>Fecha:</strong> 30 de octubre de 2025</li>
    <li><strong>Lugar:</strong> One Plaza</li>
    <li><strong>Evaluador:</strong> Mariana Valderrama</li>
    <li><strong>Duración estimada:</strong> 1 hora</li>
    <li><strong>Tipo de usuario:</strong> Administrador</li>
  </ul>

  <h2>2. Información del participante</h2>
  <ul>
    <li><strong>Nombre/Código:</strong> Mateo Quintero</li>
    <li><strong>Edad:</strong> 33</li>
    <li><strong>Cargo/Rol:</strong> Bienestar</li>
    <li><strong>Nivel de experiencia con sistemas administrativos (1–5):</strong> 3</li>
    <li><strong>Observaciones iniciales:</strong> Le gustó la vista de la página.</li>
  </ul>

  <h2>3. Instrucciones generales</h2>
  <p>
    Evaluaremos qué tan fácil resulta usar el panel administrativo del sistema. 
    Realiza las tareas tal como lo harías normalmente. 
    Si algo no es claro, coméntalo en voz alta. 
    Queremos conocer tu experiencia, no tus conocimientos técnicos.
  </p>

  <h2>4. Tareas a realizar</h2>
  <table>
    <thead>
      <tr>
        <th>Tarea</th>
        <th>Completó (Sí/No)</th>
        <th>Tiempo</th>
        <th>Errores</th>
        <th>Clics</th>
        <th>Dificultad (1–5)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Consultar reportes de pedidos por empleado o producto</td>
        <td>Sí</td>
        <td>47 s</td>
        <td>0</td>
        <td>2 clics</td>
        <td>1</td>
      </tr>
      <tr>
        <td>Aplicar filtros de búsqueda en los reportes</td>
        <td>Sí</td>
        <td>1 min</td>
        <td>2</td>
        <td>3 clics</td>
        <td>1</td>
      </tr>
      <tr>
        <td>Descargar un informe filtrado</td>
        <td>Sí</td>
        <td>1 min</td>
        <td>0</td>
        <td>2 clics</td>
        <td>1</td>
      </tr>
    </tbody>
  </table>

  <h2>5. Preguntas por tarea</h2>

  <article id="tarea9">
    <h3>Tarea 9 — Consultar reportes de pedidos</h3>
    <ul>
      <li><strong>¿Encontraste fácilmente la sección de reportes?</strong> “Sí, la verdad está muy claro cuáles y dónde hacerlos.”</li>
      <li><strong>¿La información se mostró de forma clara?</strong> “Sí, y también veo que es útil.”</li>
      <li><strong>¿El flujo fue intuitivo?</strong> “Sí.”</li>
    </ul>
  </article>

  <article id="tarea10">
    <h3>Tarea 10 — Aplicar filtros de búsqueda</h3>
    <ul>
      <li><strong>¿Los filtros fueron fáciles de identificar?</strong> “Sí, aunque no dejaría puntos suspensivos al final.”</li>
      <li><strong>¿Los resultados cambiaron como esperabas?</strong> “Sí.”</li>
      <li><strong>¿El sistema respondió rápidamente?</strong> “Sí.”</li>
    </ul>
  </article>

  <article id="tarea11">
    <h3>Tarea 11 — Descargar informe filtrado</h3>
    <ul>
      <li><strong>¿La opción de descarga era visible?</strong> “Sí, es bastante evidente.”</li>
      <li><strong>¿Entendiste el formato del archivo?</strong> “Sí.”</li>
      <li><strong>¿El informe descargado fue útil o legible?</strong> “Sí, me parecen útiles y están bien organizados.”</li>
    </ul>
  </article>

  <h2>6. Evaluación de la experiencia (1 = Muy en desacuerdo, 5 = Muy de acuerdo)</h2>
  <table>
    <thead>
      <tr>
        <th>Pregunta</th>
        <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>La aplicación es fácil de entender y usar</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
      <tr>
        <td>Los íconos y textos son claros</td>
        <td></td><td></td><td></td><td>X</td><td></td>
      </tr>
      <tr>
        <td>Las funciones principales son fáciles de encontrar</td>
        <td></td><td></td><td></td><td>X</td><td></td>
      </tr>
      <tr>
        <td>El diseño visual me resulta agradable</td>
        <td></td><td></td><td></td><td>X</td><td></td>
      </tr>
      <tr>
        <td>Usaría esta aplicación nuevamente</td>
        <td></td><td></td><td></td><td>X</td><td></td>
      </tr>
    </tbody>
  </table>

  <h2>7. Comentarios finales</h2>
  <ul>
    <li><strong>¿Qué fue lo que más te gustó de la app?</strong> Que fue intuitiva.</li>
    <li><strong>¿Qué parte te resultó más confusa o difícil?</strong> Ninguna, todo le pareció fácil e intuitivo.</li>
    <li><strong>¿Qué mejorarías o agregarías?</strong> Agregaría que al momento de filtrar empleados y buscar un producto, con un solo botón se eliminen todos los productos de los empleados que pidieron ese producto filtrado.</li>
  </ul>
</section>

<section id="usabilidad-admin-luisa-vallejo">
  <h1>Prueba de Usabilidad – Administrador</h1>

  <h2>1. Datos Generales</h2>
  <ul>
    <li><strong>Proyecto:</strong> STANLEY BLACK AND DECKER</li>
    <li><strong>Fecha:</strong> 30/10/2025</li>
    <li><strong>Lugar:</strong> One Plaza</li>
    <li><strong>Evaluador:</strong> Luis Ángel Nerio Pereira</li>
    <li><strong>Duración estimada:</strong> 15 minutos</li>
    <li><strong>Tipo de usuario:</strong> Administrador</li>
  </ul>

  <h2>2. Información del participante</h2>
  <ul>
    <li><strong>Nombre/Código:</strong> Luisa Vallejo</li>
    <li><strong>Edad:</strong> 21</li>
    <li><strong>Cargo/Rol:</strong> Human Resources Associate</li>
    <li><strong>Nivel de experiencia con sistemas administrativos (1–5):</strong> 3</li>
    <li><strong>Observaciones iniciales:</strong> Estética, bien lograda, muy individualizado por empleado.</li>
  </ul>

  <h2>3. Instrucciones generales</h2>
  <p>
    Evaluaremos qué tan fácil resulta usar el panel administrativo del sistema. 
    Realiza las tareas tal como lo harías normalmente. 
    Si algo no es claro, coméntalo en voz alta. 
    Queremos conocer tu experiencia, no tus conocimientos técnicos.
  </p>

  <h2>4. Tareas a realizar</h2>
  <table>
    <thead>
      <tr>
        <th>#</th>
        <th>Tarea</th>
        <th>Completó (Sí/No)</th>
        <th>Tiempo</th>
        <th>Errores</th>
        <th>Clics</th>
        <th>Dificultad (1–5)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>1</td>
        <td>Modificar un pedido de un empleado y guardar cambios</td>
        <td>Sí</td>
        <td>1 min</td>
        <td>No</td>
        <td>5</td>
        <td>2</td>
      </tr>
      <tr>
        <td>2</td>
        <td>Generar acta de constancia de entrega de herramientas</td>
        <td>Sí</td>
        <td>1 min</td>
        <td>No</td>
        <td>6</td>
        <td>3</td>
      </tr>
      <tr>
        <td>3</td>
        <td>Buscar empleado y generar resumen de pedido</td>
        <td>Sí</td>
        <td>1 min</td>
        <td>No</td>
        <td>6</td>
        <td>3</td>
      </tr>
    </tbody>
  </table>

  <h2>5. Preguntas por tarea</h2>

  <article id="tarea1">
    <h3>Tarea 1 — Modificar un pedido de un empleado y guardar cambios</h3>
    <ul>
      <li><strong>¿Fue sencillo encontrar la opción para editar?</strong> Sí.</li>
      <li><strong>¿El sistema confirmó que los cambios se guardaron?</strong> Los guardó, pero no tuvo notificación.</li>
      <li><strong>¿Tuviste alguna duda sobre lo que podías modificar?</strong> No.</li>
    </ul>
  </article>

  <article id="tarea2">
    <h3>Tarea 2 — Generar acta de constancia de entrega de herramientas</h3>
    <ul>
      <li><strong>¿Fue claro el flujo para generar el acta?</strong> Sí.</li>
      <li><strong>¿Los datos autocompletados eran correctos?</strong> Sí.</li>
      <li><strong>¿Pudiste descargar el documento sin problemas?</strong> Sí.</li>
    </ul>
  </article>

  <article id="tarea3">
    <h3>Tarea 3 — Buscar empleado y generar resumen de pedido</h3>
    <ul>
      <li><strong>¿La opción “Imprimir resumen de pedido” fue fácil de encontrar?</strong> Sí.</li>
      <li><strong>¿El documento mostró toda la información esperada?</strong> Sí, con excepción del ID (debería verse como cédula) y el orden de la información.</li>
      <li><strong>¿El documento fue claro y legible?</strong> Sí.</li>
    </ul>
  </article>

  <h2>6. Evaluación de la experiencia (1 = Muy en desacuerdo, 5 = Muy de acuerdo)</h2>
  <table>
    <thead>
      <tr>
        <th>Pregunta</th>
        <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>La aplicación es fácil de entender y usar</td>
        <td></td><td></td><td>X</td><td></td><td></td>
      </tr>
      <tr>
        <td>Los íconos y textos son claros</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
      <tr>
        <td>Las funciones principales son fáciles de encontrar</td>
        <td></td><td></td><td>X</td><td></td><td></td>
      </tr>
      <tr>
        <td>El diseño visual me resulta agradable</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
      <tr>
        <td>Usaría esta aplicación nuevamente</td>
        <td></td><td></td><td></td><td></td><td>X</td>
      </tr>
    </tbody>
  </table>

  <h2>7. Comentarios finales</h2>
  <ul>
    <li><strong>¿Qué fue lo que más te gustó de la app?</strong> Que facilita el proceso y permite consultar todas las estadísticas en una sola interfaz.</li>
    <li><strong>¿Qué parte te resultó más confusa o difícil?</strong> Entender la diferencia entre acta, pedido, descarga e individualización del empleado.</li>
    <li><strong>¿Qué mejorarías o agregarías?</strong> Mejorar las descargas de actas, permitir generar resúmenes de pedidos de varios empleados en un solo PDF, y mejorar la visualización de datos e identificación del ID.</li>
  </ul>
</section>

