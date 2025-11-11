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

### Conclusión

Los resultados obtenidos fueron altamente positivos y reflejan un sistema funcional, intuitivo y coherente con las expectativas del usuario final. Todas las tareas propuestas fueron completadas exitosamente, lo que evidencia una estructura de navegación clara y un diseño centrado en la experiencia del usuario.

Las observaciones y comentarios recopilados se enfocaron principalmente en aspectos estéticos o de presentación, sin afectar la comprensión ni el desempeño funcional del sistema. En promedio, los participantes realizaron entre 3 y 4 clics por tarea, con un tiempo de ejecución de aproximadamente un minuto, demostrando una navegación ágil y fluida.

La experiencia resultó altamente enriquecedora para el equipo de desarrollo, ya que permitió obtener una perspectiva externa y objetiva sobre la aplicación. El hecho de que las pruebas fueran realizadas con usuarios finales reales resultó especialmente valioso, pues ayudó a identificar detalles y posibles mejoras que, desde el punto de vista interno, podrían haber pasado inadvertidos.

Asimismo, se evidenció que realizar este tipo de pruebas con mayor anticipación habría permitido implementar con más tiempo los ajustes sugeridos. No obstante, la retroalimentación obtenida fue de gran utilidad y reforzó la importancia de incluir etapas de validación temprana con usuarios reales dentro del proceso de desarrollo.

En conclusión, el sistema cumple de manera satisfactoria con los principios de usabilidad, ofreciendo una experiencia de uso eficiente, agradable y accesible, con oportunidades de mejora centradas únicamente en detalles visuales y de diseño.