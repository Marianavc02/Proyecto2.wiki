#  Índice Sprint 2

- [Sección 1. Plan de Negocios (Segunda versión)](#sección-1-plan-de-negocios-segunda-versión)
  - [1.1 Estrategia de Marketing y Ventas](#11-estrategia-de-marketing-y-ventas)
  - [1.2 Finanzas](#12-finanzas)
    - [Presupuesto de pre-operación](#presupuesto-de-pre-operación)
    - [Presupuesto de la operación](#presupuesto-de-la-operación)
    - [Primer año de operación](#primer-año-de-operación)
    - [Balance y punto de equilibrio](#balance-y-punto-de-equilibrio)
- [Sección 2. Protocolo de Pruebas de Usabilidad](#sección-2-protocolo-de-pruebas-de-usabilidad)
- [Sección 3. Pruebas Automáticas de Software](#sección-3-pruebas-automáticas-de-software)
- [Sección 4. Desarrollo de Código (MVP2)](#sección-4-desarrollo-de-código-mvp2)
- [Sección 5. Anexos](#sección-5-anexos)
  - [Evidencias de Reunión](#evidencias-de-reunión)
  - [Link del backlog](#link-del-backlog)
  - [Link del Código](#link-del-código)

---
# Sección 1. Plan de Negocios (Segunda versión)

## 1.1 Estrategia de Marketing y Ventas

La estrategia de marketing y ventas de **SDB ToolBox** se centra en fortalecer la comunicación interna de **Stanley Black & Decker – sede Medellín**, promoviendo el uso de la **nueva aplicación web** como canal exclusivo para que los empleados accedan a su beneficio de compra de herramientas a un **precio más económico que el valor de venta habitual**.  

El objetivo es posicionar la aplicación como una herramienta confiable, moderna y eficiente dentro de la organización, generando visibilidad, confianza y participación activa tanto de los empleados como de los administradores que gestionan el proceso. La estrategia combina acciones digitales internas, comunicación visual y jornadas corporativas de activación, alineadas con la cultura y los canales de comunicación de la empresa.

| **Elemento** | **Contenido** |
|---------------|---------------|
| **Público objetivo** | Empleados de Stanley Black & Decker Medellín (aproximadamente 400 personas), entre personal técnico, administrativo y operativo, junto con los administradores encargados de validar las solicitudes de compra. Este público se caracteriza por un uso frecuente de dispositivos móviles, alta afinidad con herramientas digitales y participación activa en los canales internos de comunicación corporativa. |
| **Estrategias de promoción** | 1. **Campañas digitales internas:** uso del correo corporativo Microsoft 365 y de la red Teams para anunciar las fechas de apertura del beneficio y compartir tutoriales de uso de la aplicación.<br>2. **Comunicación visual corporativa:** instalación de afiches y banners en las áreas comunes de la planta, oficinas y pasillos con mensajes clave y códigos QR que dirijan directamente al acceso web.<br>3. **Jornadas de activación “SBD Days”:** eventos internos en fechas estratégicas (por ejemplo, diciembre o mitad de año) donde los empleados pueden ingresar a la aplicación durante tres días para gestionar sus compras con descuento.<br>4. **Demostraciones guiadas y cápsulas informativas:** breves sesiones presenciales o videos explicativos publicados en los canales corporativos para mostrar el funcionamiento y ventajas del sistema. |
| **Canales de venta** | La aplicación web **SDB ToolBox** será el canal exclusivo de gestión de compras internas. Los empleados realizarán sus pedidos de manera digital y los administradores podrán revisar, aprobar y consolidar las solicitudes mediante un panel de control con generación automática de reportes. |
| **Coherencia** | Las estrategias están alineadas con la **propuesta de valor** del proyecto, que busca mejorar la eficiencia administrativa, optimizar el tiempo de gestión de los beneficios y brindar una experiencia digital moderna al empleado. La comunicación utilizará un tono cercano, profesional y corporativo, enfatizando facilidad, rapidez y seguridad. |
| **Presupuesto** | El presupuesto de marketing contempla costos asociados a diseño de piezas gráficas internas, desarrollo de material audiovisual, generación de contenido automatizado con la API de **Grok**, y campañas digitales internas coordinadas con el área de comunicaciones de Stanley Black & Decker. Los valores detallados se incluyen en la sección de Finanzas. |

## 1.2 Finanzas
###  Presupuesto de pre-operación  

> **Nota:** Los valores del siguiente presupuesto fueron estimados con base en salarios promedio y precios del mercado colombiano (fuentes consultadas: Computrabajo, Glassdoor, Indeed, y tiendas tecnológicas nacionales como Éxito y Alkosto, octubre 2025).  
> Este presupuesto representa una estimación **mensual** de los costos necesarios para la fase de preoperación del proyecto **SDB ToolBox**, contemplando un equipo de cinco ingenieros con distintos roles técnicos.

| **Rubro** | **Propio (equipo emprendedor)** | **Otras fuentes** | **Total (COP)** |
|------------|----------------------------------|-------------------|-----------------|
| **Personal (equipo de desarrollo)** | | | |
| ├─ *1. Diseñador UI/UX* – responsable de la experiencia visual en Figma, prototipos y estructura visual. Salario estimado: **$3.500.000** | $3.500.000 | - | $3.500.000 |
| ├─ *2. Arquitecto de software* – define estructura, bases de datos y despliegue (PostgreSQL, Supabase, Django). Salario estimado: **$4.000.000** | $4.000.000 | - | $4.000.000 |
| ├─ *3. Desarrollador Backend* – programación de la lógica del servidor y conexión con APIs (Grok, Authenticator). Salario estimado: **$3.800.000** | $3.800.000 | - | $3.800.000 |
| ├─ *4. Desarrollador Frontend* – creación de la interfaz y conexión con el backend. Salario estimado: **$3.500.000** | $3.500.000 | - | $3.500.000 |
| ├─ *5. QA Tester / Analista de pruebas* – validación de usabilidad, control de errores, pruebas de integración. Salario estimado: **$2.800.000** | $2.800.000 | - | $2.800.000 |
| **Subtotal Personal (mensual)** | **$17.600.000** | **-** | **$17.600.000** |
| **Equipos (hardware y periféricos)** | | | |
| ├─ 5 Computadores portátiles (Core i5, 16GB RAM, 512GB SSD) × $3.000.000 | $15.000.000 | - | $15.000.000 |
| ├─ Periféricos (mouse ergonómico, teclado, audífonos, mousepad) por persona | $1.000.000 | - | $1.000.000 |
| **Subtotal Equipos** | **$16.000.000** | **-** | **$16.000.000** |
| **Software y herramientas** | | | |
| ├─ Licencia *Figma Pro* (plan mensual) | $100.000 | - | $100.000 |
| ├─ Suscripción *ChatGPT Plus* (plan de IA y documentación técnica) | $80.000 | - | $80.000 |
| ├─ API *Grok* (plan básico mensual IA, 1M tokens aprox.) | - | $150.000 | $150.000 |
| ├─ *Microsoft Authenticator / Azure AD B2C* (uso estimado corporativo mensual) | - | $200.000 | $200.000 |
| ├─ *Supabase* (plan básico nube, almacenamiento y base de datos) | - | $100.000 | $100.000 |
| **Subtotal Software** | **$180.000** | **$450.000** | **$630.000** |
| **Materiales (documentación, diagramas, Wiki interna)** | $150.000 | - | $150.000 |
| **Salidas de campo (reuniones con empresa aliada)** | $0 | - | $0 |
| **Material bibliográfico (manuales técnicos, referencias IA)** | $100.000 | - | $100.000 |
| **Publicaciones / Registro de software (licencia o dominio)** | - | $200.000 | $200.000 |
| **Servicios técnicos (hosting, dominio, pruebas en nube)** | - | $300.000 | $300.000 |
| **Viajes / movilidad (reuniones virtuales)** | $0 | - | $0 |
| **TOTAL PROPIO (equipo emprendedor)** | **$34.130.000** |  |  |
| **TOTAL OTRAS FUENTES (servicios y licencias externas)** |  | **$950.000** |  |
| **TOTAL GENERAL ESTIMADO (mensual)** |  |  | **$35.080.000** |

---

###  **Referencias de mercado consultadas**
- **Salarios promedio (Colombia, 2025):**  
  - Computrabajo: [https://www.computrabajo.com.co](https://www.computrabajo.com.co)  
  - Glassdoor Colombia: [https://www.glassdoor.com.co](https://www.glassdoor.com.co)  
  - Indeed Colombia: [https://co.indeed.com](https://co.indeed.com)  
- **Equipos tecnológicos:**  
  - Tienda Éxito / Alkosto / Mercado Libre (portátiles Dell, Asus, HP, 2025).  
- **Software y licencias:**  
  - Figma Pro: USD $12/mes (≈ $50.000 COP).  
  - ChatGPT Plus: USD $20/mes (≈ $80.000 COP).  
  - Supabase Starter: USD $25/mes (≈ $100.000 COP).  
  - Grok API (IA): USD $35/mes (≈ $150.000 COP).  
  - Microsoft Azure B2C: estimado de $200.000 COP/mes según uso.  
  - Hosting promedio en Google Cloud / Vercel / Render: $300.000 COP mensuales aprox.

---

*Este presupuesto refleja un escenario realista si el proyecto fuera implementado como iniciativa empresarial, considerando la participación de los miembros actuales del equipo y los costos de operación tecnológica en Colombia (octubre de 2025).*


---
##  Presupuesto de la operación

> **Nota:**  
> Suponiendo que el desarrollo completo del proyecto **SDB ToolBox** tomó **tres meses de trabajo**, y considerando el presupuesto preoperativo mensual de **$35.080.000**, el costo total estimado de creación asciende a **$105.240.000 COP**.  
> Este valor refleja lo que costaría llevar la aplicación al punto de lanzamiento, lista para comenzar su operación y distribución interna en Stanley Black & Decker.  
> A continuación, se presenta la estimación de costos fijos y variables mensuales bajo dos escenarios:
> 1. **Versión completa (con APIs y servicios externos).**  
> 2. **Versión ajustada (escenario real con Stanley Black & Decker).**

---

###  Escenario 1: Con todas las APIs y servicios externos

#### **Costos Fijos**

| **Rubro** | **Valor mensual (COP)** | **Descripción** |
|------------|-------------------------|------------------|
| Hosting y mantenimiento (Google Cloud Platform) | $120.000 | Alojamiento del backend Django y base de datos PostgreSQL. |
| Base de datos Supabase (plan starter) | $100.000 | Almacenamiento de usuarios, registros y logs. |
| Autenticación Microsoft / Azure B2C | $200.000 | Sistema de login seguro integrado con cuentas corporativas. |
| API Grok (IA para contenido y reportes) | $150.000 | Generación de textos automatizados y análisis interno. |
| Dominio y certificados SSL | $50.000 | Renovación anual prorrateada mensualmente. |
| Soporte técnico y mantenimiento (outsourcing) | $100.000 | Revisión, actualización y monitoreo del sistema. |
| Comunicaciones internas (campañas, materiales digitales) | $50.000 | Material gráfico y anuncios internos en Teams y correos. |
| **Total mensual estimado (costos fijos)** | **$770.000** |  |

---

#### **Costos Variables**

| **Rubro** | **Valor por unidad / empleado (COP)** | **Descripción** |
|------------|---------------------------------------|------------------|
| Uso de API (tokens IA Grok por reporte) | $200 | Promedio de 2.000 tokens por usuario al mes. |
| Soporte puntual (por solicitud fuera de jornada) | $10.000 | Soporte eventual a empleados o administradores. |
| Material promocional interno (carteles, QR, banners) | $5.000 | Campañas internas por evento. |
| **Promedio mensual por 400 empleados activos** | **$15.200** | Coste variable aproximado por beneficiario. |
---
### Escenario 2: Ajustado al contexto real de Stanley Black & Decker

> **Nota contextual:**  
> En el entorno corporativo de Stanley Black & Decker (sede Medellín), la aplicación web **SDB ToolBox** se implementará como un **proyecto piloto académico** desarrollado por estudiantes de Ingeniería de Sistemas.  
> La empresa otorgó un **incentivo de $3.000.000 COP** al equipo desarrollador como reconocimiento académico, **no como inversión directa en infraestructura o costos de operación**.  
>  
> Para efectos del análisis financiero, se estiman los valores reales que **la empresa asumiría** en caso de implementar el sistema en un entorno en la nube (sin uso de servidores internos).  
>  
> Este escenario **refleja una situación realista y ajustada al contexto académico**, considerando que el sistema no tendrá mantenimiento permanente, sino soporte eventual en caso de ser escalado o reactivado en futuras campañas.

---

###  **Costos Fijos (escenario real)**

| **Rubro** | **Valor mensual (COP)** | **Descripción** |
|------------|-------------------------|------------------|
| Hosting en la nube (Google Cloud / Azure Web Services) | $180.000 | Despliegue del backend Django y base de datos PostgreSQL en un entorno seguro de nube pública. |
| Base de datos PostgreSQL (plan básico Supabase / Azure) | $100.000 | Almacenamiento de usuarios, pedidos y reportes internos. |
| Autenticación Microsoft (Azure B2C) | $200.000 | Licencias de autenticación corporativa mediante cuentas Microsoft. |
| Dominio personalizado (.com o .app) | $50.000 | Registro anual prorrateado y renovación SSL. |
| Soporte y mantenimiento eventual | $150.000 | Valor mensual estimado si la empresa contrata soporte técnico por demanda. |
| **Total mensual estimado (costos fijos)** | **$680.000** | Costos mensuales asumidos por Stanley Black & Decker. |

---

###  **Costos Variables (escenario real)**

| **Rubro** | **Valor por evento / solicitud (COP)** | **Descripción** |
|------------|----------------------------------------|------------------|
| Soporte técnico puntual (por campaña o error del sistema) | $120.000 | Pago eventual por revisión técnica en caso de fallos o ajustes del sistema. |
| Actualización de versiones o compatibilidad | $80.000 | Ajustes en dependencias o despliegues menores. |
| **Promedio por activación de campaña (2–3 veces al año)** | **$200.000** | Gasto promedio asociado a soporte temporal durante las activaciones. |

---

###  **Notas adicionales sobre el escenario real**

- Este presupuesto **no incluye costos de personal ni equipos**, ya que el desarrollo fue ejecutado con recursos académicos y herramientas personales.  
- Los **$3.000.000 COP entregados por Stanley Black & Decker** corresponden a un **incentivo educativo**, no destinado al sostenimiento de la aplicación.  
- En caso de adopción futura a largo plazo, **la empresa asumiría únicamente los costos de hosting, autenticación y dominio**, estimados en **$680.000 mensuales**, más **soporte eventual** durante campañas.  
- El uso de **inteligencia artificial (API Grok)** fue descartado por políticas internas de datos, reduciendo costos y simplificando la arquitectura (Si se implementó funcionalidad porque es requisito de la materia).

---

###  **Referencias y fuentes**
- Precios oficiales 2025 de Google Cloud, Azure, Supabase y dominios .com/.app (Namecheap, GoDaddy).  
- Estimaciones de costos promedio de soporte IT en Colombia (Computrabajo, Indeed).  
- Políticas internas de seguridad y privacidad de Stanley Black & Decker (comunicación product owner Luisa).  
- Incentivo académico validado por la empresa (acta interna 2025, EAFIT – Stanley B&D).

---

 *Este escenario refleja un análisis financiero realista del proyecto SDB ToolBox dentro del marco académico y empresarial, evidenciando sostenibilidad, bajo costo operativo y alineación con las condiciones reales de Stanley Black & Decker Medellín.*



---

## Primer año de operación
##  Tipo de producto o servicio a ofrecer y valor de venta por unidad o cliente

> **Nota contextual:**  
> En este proyecto, **SDB ToolBox** no se comercializa como un producto tradicional, sino que se implementa como una **aplicación web interna a la medida** para **Stanley Black & Decker sede Medellín**.  
>  
> Por tanto, **no genera ingresos directos**, sino que su **valor económico se mide por el ahorro y la eficiencia operativa** que produce en los procesos de gestión de beneficios a empleados.  
>  
> Este valor se expresa en la siguiente tabla:

| **Producto o Servicio** | **Valor por Unidad o Cliente (COP)** |
|--------------------------|--------------------------------------|
| Acceso del empleado a la aplicación web SDB ToolBox | $0 *(beneficio corporativo sin costo para el usuario)* |
| Administración de pedidos y reportes automáticos | $15.000 *(valor estimado de ahorro administrativo por empleado)* |
| Mantenimiento eventual del sistema | $150.000 *(costo promedio mensual de soporte técnico si se contrata externamente)* |
| Ahorro operativo total estimado para la empresa | $6.000.000 / mes *(reducción de carga manual y errores en comparación con el método anterior)* |

> *Estos valores representan el impacto económico de la solución, no precios de venta.  
> El sistema aporta valor mediante la automatización de procesos y la optimización del tiempo de gestión interna.*

##  Proyección del primer año de operación

**Supuestos para la proyección**
- Implementación inicial en sede Medellín (400 empleados potenciales).
- Aumento progresivo en la adopción del sistema durante los primeros meses.
- Costos fijos promedio: $680.000 mensuales.
- Sin ingresos directos; se modela **ahorro operativo** (ingresos “indirectos”) hasta **$6.000.000/mes** cuando la adopción es total.
- Escenario realista ajustado al contexto corporativo 2025.

| Mes | Clientes o ventas estimados | Ingresos (ahorro proyectado) | Egresos (costos operativos) | Balance mensual |
|---:|:----------------------------:|------------------------------:|----------------------------:|----------------:|
| 1  | 100 | $1.500.000 | $680.000 | $820.000 |
| 2  | 150 | $2.250.000 | $680.000 | $1.570.000 |
| 3  | 200 | $3.000.000 | $680.000 | $2.320.000 |
| 4  | 250 | $3.750.000 | $680.000 | $3.070.000 |
| 5  | 300 | $4.500.000 | $680.000 | $3.820.000 |
| 6  | 350 | $5.250.000 | $680.000 | $4.570.000 |
| 7  | 400 | $6.000.000 | $680.000 | $5.320.000 |
| 8  | 400 | $6.000.000 | $680.000 | $5.320.000 |
| 9  | 400 | $6.000.000 | $680.000 | $5.320.000 |
| 10 | 400 | $6.000.000 | $680.000 | $5.320.000 |
| 11 | 400 | $6.000.000 | $680.000 | $5.320.000 |
| 12 | 400 | $6.000.000 | $680.000 | $5.320.000 |
| **Totales anuales** | – | **$56.250.000** | **$8.160.000** | **$48.090.000** |

---

## Balance y punto de equilibrio

**Resumen del año 1 (Escenario real)**

| Concepto | Valor mensual promedio (COP) | Valor anual (COP) | Notas |
|---|---:|---:|---|
| Ingresos (ahorro proyectado) | $6.000.000 | $56.250.000 | Ahorro por automatización (400 empleados) |
| Egresos (costos operativos) | $680.000 | $8.160.000 | Hosting, dominio, autenticación y soporte eventual |
| **Balance neto** | **$5.320.000** | **$48.090.000** | Superávit operativo |

**Claves**
- Operativamente hay **superávit desde el mes 1** (ingresos > egresos).
- Con **inversión de desarrollo ≈ $105.240.000**, el **punto de equilibrio financiero** (ahorro acumulado = inversión) **no se alcanza en el primer año**; se proyecta hacia **mes 18–20** con uso continuo.

##  Análisis financiero — Gráficas de proyección

| Gráfica | Descripción | Interpretación |
|:--:|:--|:--|
| ![Ingresos vs Egresos (Año 1)](https://github.com/user-attachments/assets/2483b23e-dfa8-4c11-b3bd-fe169cdb7c68) | **Ingresos vs Egresos (Año 1)**<br>Esta gráfica muestra la evolución mensual de los ingresos (ahorros operativos) frente a los egresos (costos fijos de operación). |  Durante los tres primeros meses, los ingresos aumentan gradualmente conforme más empleados adoptan la aplicación. A partir del mes 4, los ingresos superan ampliamente los egresos, manteniendo un **superávit mensual constante de $5,32 millones COP**. Esto demuestra una **alta eficiencia y sostenibilidad operativa** del sistema. |
| ![Ahorro neto acumulado vs Inversión inicial](https://github.com/user-attachments/assets/f6927645-0701-4b2b-9911-e84f53850176) | **Ahorro neto acumulado vs Inversión inicial**<br>Compara la acumulación progresiva del ahorro total generado por la herramienta con respecto a la inversión inicial del desarrollo. |  El ahorro acumulado crece de forma constante, alcanzando cerca de **$48 millones COP al cierre del primer año**. Aunque aún no iguala la inversión inicial ($105,24 millones COP), el **punto de equilibrio** se proyecta entre los **meses 18 y 20**, lo cual valida la **viabilidad económica del proyecto** a mediano plazo. |

---

###  Conclusión general

- **Rentabilidad:** SDB ToolBox presenta un margen operativo positivo desde el mes 1.  
- **Sostenibilidad:** Los costos mensuales son bajos ($680.000 COP), mientras que el ahorro potencial es alto ($6.000.000 COP).  
- **Retorno de inversión:** El proyecto recupera aproximadamente el 45 % de su costo en el primer año.  
- **Proyección:** Con continuidad y expansión a otras sedes, el sistema alcanzaría su punto de equilibrio antes del segundo año, generando ahorro neto sostenido para Stanley Black & Decker.


---

# Sección 2. Protocolo de Pruebas de Usabilidad

Planear las pruebas de usabilidad con los usuarios finales que van a utilizar el sistema, usando como referencia el **“Protocolo de Pruebas de Usabilidad”**.  
*Solo se deben planear las pruebas; la ejecución se realizará durante el Sprint 3.*

---

## Tareas

| **Aspecto** | **Criterios de evaluación** |
|--------------|-----------------------------|
| **Tareas** | • Las tareas están redactadas de forma comprensible.<br>• Las tareas representan objetivos reales del usuario. |

### **Tareas propuestas**
1. Iniciar sesión en el sistema y acceder al catálogo de productos.  
2. Buscar un producto específico usando la barra de búsqueda.
3. Buscar productos usando los filtros.
4. Agregar hasta 5 productos distintos al carrito (sin repetir referencias). 
5. Intentar agregar un sexto producto y observar la respuesta del sistema.  
6. Seleccionar un producto con pedido mínimo y verificar la respuesta del sistema.  
7. Revisar y confirmar el pedido final.  
8. Intentar acceder al sistema fuera de temporada y verificar el mensaje mostrado.  
9. **(Administrador)** Consultar reportes de pedidos por empleado o producto.  
10. **(Administrador)** Aplicar filtros de búsqueda en los reportes.  
11. **(Administrador)** Descargar un informe filtrado.  
12. **(Administrador)** Modificar un pedido de un empleado y guardar los cambios.  
13. Observar y evaluar la claridad de los mensajes, alertas y navegación general del sistema.
14. **(Administrador)** Carga un archivo Excel con la información de nuevos empleados en el panel de administración y verifica que los datos se reflejen correctamente en el sistema.
15. **(Administrador)** Carga un archivo Excel con la información de productos en el panel de administración y verifica que los datos se reflejen correctamente en el sistema.
16. **(Administrador)** Generar el acta de constancia de entrega de herramientas para un empleado que realizó un pedido, verificando que los campos básicos se autocompleten y que el documento se pueda descargar correctamente.
17. Visualizar la ventana emergente sobre la política de compra de herramientas al iniciar sesión, revisar el enlace al documento oficial y cerrarla para continuar
18. **(Administrador)** Buscar un empleado en los reportes, usar la opción “Imprimir resumen de pedido” y generar el documento con los campos requeridos en formato imagen o PDF.
---

##  Hipótesis y Preguntas

| **Aspecto** | **Criterios de evaluación** |
|--------------|-----------------------------|
| **Hipótesis y preguntas** | • Las hipótesis están formuladas con base en el diseño o supuestos previos.<br>• Las preguntas de investigación están alineadas con las tareas.<br>• Los criterios de evaluación son medibles (tiempo, tasa de éxito, errores, satisfacción). |

### **Hipótesis**

1. Los empleados podrán completar las tareas básicas (inicio de sesión, búsqueda, compra y validación de reglas) sin requerir asistencia.
2. Los mensajes emergentes, alertas y notificaciones serán comprensibles y guiarán correctamente al usuario.
3. Los usuarios entenderán las restricciones de cantidad, pedido mínimo y disponibilidad estacional sin instrucciones adicionales.
4. El flujo de compra será intuitivo y podrá completarse en menos de 5 minutos.
5. Los administradores podrán gestionar reportes, cargar archivos y generar documentos (actas, resúmenes, etc.) sin dificultad.
6. El sistema autocompletará correctamente los datos en los documentos generados, reduciendo errores manuales.
7. Las opciones para descargar o imprimir archivos serán fáciles de localizar y usar.
8. La ventana emergente de política de compra será visible, comprensible y no interrumpirá de forma molesta la navegación.

---

##  Preguntas de investigación

- ¿Los empleados comprenden las restricciones del sistema (máximo de productos, pedido mínimo, disponibilidad por temporada)?  
- ¿Pueden localizar productos fácilmente usando la búsqueda y los filtros?  
- ¿Qué tan claro y útil es el mensaje emergente de política de compra al iniciar sesión?  
- ¿Los usuarios entienden los mensajes de error o advertencia cuando exceden límites o incumplen reglas?  
- ¿El proceso de compra resulta fluido y sin confusión?  
- ¿El panel administrativo es fácil de usar para consultar reportes, aplicar filtros y descargar informes?  
- ¿Los administradores logran cargar correctamente archivos Excel (empleados o productos) sin errores ni dudas?  
- ¿El sistema genera correctamente el acta de entrega y el resumen de pedido con los datos autocompletados?  
- ¿Los documentos descargados (PDF o imagen) son claros, completos y con formato correcto?  
- ¿Los usuarios están satisfechos con la facilidad general del sistema y su interfaz?
  
---
## Preguntas al usuario (Por tarea)

### 1. Iniciar sesión en el sistema y acceder al catálogo de productos
**Preguntas:**
- ¿Tuviste alguna dificultad para iniciar sesión?  
- ¿El sistema te indicó claramente que habías ingresado correctamente?  
- ¿El acceso al catálogo fue intuitivo?

---

### 2. Buscar un producto específico usando la barra de búsqueda
**Preguntas:**
- ¿Encontraste fácilmente la barra de búsqueda?  
- ¿El resultado coincidió con lo que esperabas?  
- ¿Qué tan rápido respondió el sistema?

---

### 3. Buscar productos usando los filtros
**Preguntas:**
- ¿Los filtros fueron fáciles de entender y usar?  
- ¿Los resultados cambiaron como esperabas al aplicar un filtro?  
- ¿Hubo algún filtro que no comprendiste?

---

### 4. Agregar hasta 5 productos distintos al carrito (sin repetir referencias)
**Preguntas:**
- ¿El proceso de agregar productos fue claro?  
- ¿El sistema confirmó la acción de agregar un producto?  
- ¿Te resultó sencillo identificar productos distintos?

---

### 5. Intentar agregar un sexto producto y observar la respuesta del sistema
**Preguntas:**
- ¿El sistema explicó claramente por qué no podías agregar más productos?  
- ¿El mensaje fue claro y útil?  
- ¿Qué harías si quisieras modificar tu selección?

---

### 6. Seleccionar un producto con pedido mínimo y verificar la respuesta del sistema
**Preguntas:**
- ¿Notaste fácilmente que el producto tenía un pedido mínimo?  
- ¿El mensaje o validación fue clara?  
- ¿El sistema te ayudó a corregir la cantidad?

---

### 7. Revisar y confirmar el pedido final
**Preguntas:**
- ¿La información del pedido era fácil de revisar?  
- ¿Encontraste fácilmente la opción de confirmar?  
- ¿Qué tan confiado te sentiste al finalizar la compra?

---

### 8. Intentar acceder al sistema fuera de temporada
**Preguntas:**
- ¿El mensaje sobre la disponibilidad fue claro?  
- ¿Entendiste por qué no podías acceder?  
- ¿Te pareció informativo o restrictivo?

---

### 9. (Administrador) Consultar reportes de pedidos por empleado o producto
**Preguntas:**
- ¿Encontraste fácilmente la sección de reportes?  
- ¿La información se mostró de forma clara?  
- ¿El flujo fue intuitivo?

---

### 10. (Administrador) Aplicar filtros de búsqueda en los reportes
**Preguntas:**
- ¿Los filtros fueron fáciles de identificar?  
- ¿Los resultados cambiaron como esperabas?  
- ¿El sistema respondió rápidamente?

---

### 11. (Administrador) Descargar un informe filtrado
**Preguntas:**
- ¿La opción de descarga era visible?  
- ¿Entendiste el formato del archivo?  
- ¿El informe descargado fue útil o legible?

---

### 12. (Administrador) Modificar un pedido de un empleado y guardar los cambios
**Preguntas:**
- ¿Fue sencillo encontrar la opción para editar?  
- ¿El sistema confirmó que los cambios se guardaron?  
- ¿Tuviste alguna duda sobre lo que podías modificar?

---

### 13. Observar la claridad de mensajes y navegación general
**Preguntas:**
- ¿Los mensajes te parecieron claros y útiles?  
- ¿En algún momento no entendiste qué hacía el sistema?  
- ¿Qué parte te pareció más fácil o confusa?

---

### 14. (Administrador) Cargar un archivo Excel con nuevos empleados
**Preguntas:**
- ¿Encontraste fácilmente la opción de carga?  
- ¿El sistema indicó el formato correcto del archivo?  
- ¿Los nuevos empleados aparecieron correctamente?

---

### 15. (Administrador) Cargar un archivo Excel con productos
**Preguntas:**
- ¿El proceso fue similar al de carga de empleados?  
- ¿El sistema mostró algún mensaje de éxito o error?  
- ¿Los productos se reflejaron correctamente?

---

### 16. (Administrador) Generar el acta de constancia de entrega de herramientas
**Preguntas:**
- ¿Fue claro el flujo para generar el acta?  
- ¿Los datos autocompletados eran correctos?  
- ¿Pudiste descargar el documento sin problemas?

---

### 17. Visualizar la ventana emergente sobre la política de compra
**Preguntas:**
- ¿Viste la ventana emergente al iniciar sesión?  
- ¿El mensaje fue claro y comprensible?  
- ¿Te resultó fácil cerrarla y continuar?

---

### 18. (Administrador) Buscar un empleado y generar el resumen del pedido
**Preguntas:**
- ¿La opción “Imprimir resumen de pedido” fue fácil de encontrar?  
- ¿El documento mostró toda la información esperada?  
- ¿Qué formato preferirías (imagen o PDF) y por qué?

---

##  Preguntas de investigación

- ¿Los empleados comprenden las restricciones del sistema (máximo de productos, pedido mínimo, disponibilidad por temporada)?  
- ¿Pueden localizar productos fácilmente usando la búsqueda y los filtros?  
- ¿Qué tan claro y útil es el mensaje emergente de política de compra al iniciar sesión?  
- ¿Los usuarios entienden los mensajes de error o advertencia cuando exceden límites o incumplen reglas?  
- ¿El proceso de compra resulta fluido y sin confusión?  
- ¿El panel administrativo es fácil de usar para consultar reportes, aplicar filtros y descargar informes?  
- ¿Los administradores logran cargar correctamente archivos Excel (empleados o productos) sin errores ni dudas?  
- ¿El sistema genera correctamente el acta de entrega y el resumen de pedido con los datos autocompletados?  
- ¿Los documentos descargados (PDF o imagen) son claros, completos y con formato correcto?  
- ¿Los usuarios están satisfechos con la facilidad general del sistema y su interfaz?  
---

## Criterios de Evaluación

| **Criterio** | **Descripción** | **Métrica** |
|---------------|----------------|--------------|
| **Tasa de éxito** | Porcentaje de tareas completadas sin ayuda. | % de tareas exitosas |
| **Tiempo promedio por tarea** | Tiempo que tarda cada participante en completar una tarea. | Segundos / minutos |
| **Errores** | Número de intentos fallidos o acciones incorrectas. | Conteo por tarea |
| **Clicks innecesarios** | Pasos o interacciones adicionales fuera del flujo esperado. | Número de clicks extra |
| **Satisfacción del usuario** | Grado de satisfacción general con la experiencia. | Escala Likert 1–5 |
| **Claridad de mensajes** | Nivel de comprensión de alertas y validaciones del sistema. | % de usuarios que los interpretan correctamente |

---

#  Sección 3. Pruebas Automáticas de Software
**Nota:**  
Cada integrante del equipo realizó las pruebas automáticas correspondientes a las funcionalidades que desarrolló, garantizando cobertura mínima sobre todos los requisitos entregados.

## Pruebas Automáticas – Funcionalidades hasta el momento

| **Funcionalidad** | **Tipo de Prueba** | **Justificación** | **Evidencia** |
|-------------------|--------------------|--------------------|----------------|
| **RF_12 – Agregar producto al carrito** | Unitaria / Integración ligera | Se verifican las reglas de negocio principales: límite de cinco productos, no permitir repetidos y control de existencia. La prueba asegura que el sistema responde correctamente a las acciones del usuario y mantiene la sesión del carrito actualizada. | Todas las pruebas relacionadas pasaron exitosamente (`pytest` → *8 passed, 3 warnings*).<br><br> **Para verificar, ejecutar:** `pytest -q carrito/tests/test_agregar_producto.py`<br><br><img width="624" height="69" alt="image" src="https://github.com/user-attachments/assets/d346ed69-4b18-4e76-9ce7-50f3ac773ce1" /> |
| **RF_13 – Eliminar producto del carrito** | Unitaria / Integración ligera | Se prueba que el sistema elimine correctamente un producto del carrito, actualice la sesión y muestre el mensaje adecuado cuando el carrito queda vacío o cuando se intenta eliminar un producto inexistente. | Ejecución de pruebas completada sin errores (*passed*).<br><br> **Para verificar, ejecutar:** `pytest -q carrito/tests/test_eliminar_producto.py`<br><br><img width="624" height="69" alt="image" src="https://github.com/user-attachments/assets/5e59a1c1-f6fe-4708-9b59-47647e3c1ce4" /> |
| **RF_14 – Ver carrito y resumen** | Integración ligera | Se valida que el sistema renderice la vista del carrito mostrando los productos agregados, el subtotal, el total y los avisos de productos que no cumplen el mínimo de pedido. | Pruebas ejecutadas satisfactoriamente (*passed*).<br><br> **Para verificar, ejecutar:** `pytest -q carrito/tests/test_ver_carrito.py`<br><br><img width="624" height="69" alt="image" src="https://github.com/user-attachments/assets/879729b6-0ddb-4bee-a088-ec9a0dc32089" /> |
| **RF_27 – Descripción automática con IA para productos** | Unitaria / Propiedades | Se realizaron pruebas unitarias verificando la generación automática de descripciones con IA cuando un producto no tiene una descripción completa, el manejo de errores ante falta de API key o conexión, y la correcta presentación de la descripción generada en la interfaz. Estas pruebas aseguran que la integración con la API de IA funcione sin afectar la estabilidad del sistema. | Todas las pruebas ejecutadas exitosamente (`pytest` → *4 passed, 1 warning*).<br>El warning proviene del entorno de prueba y no afecta los resultados.<br><br> **Para verificar, ejecutar:** `pytest -q productos/tests/test_descripcion_ai.py`<br><br><img width="598" height="378" alt="image" src="https://github.com/user-attachments/assets/274e7b0f-2452-4991-bf65-83557598b6c1" /> |
| **RF_15 – Programar fechas de campaña** | Unitaria / Integración ligera | Se validaron las funcionalidades principales de la vista `programar_fechas`, incluyendo la correcta visualización del formulario con los datos actuales, el reseteo de fechas y desactivación de la campaña al eliminarla, y la validación del formulario ante datos inválidos. Estas pruebas garantizan la estabilidad del flujo principal de programación de fechas. | Todas las pruebas ejecutadas correctamente sin errores.<br><br> **Para verificar, ejecutar:** `pytest -q administrador/tests/test_programar_fechas.py`<br><br>**Resultado:** *3 passed, 0 failed, 0 warnings* <br><br><img width="739" height="100" alt="image" src="https://github.com/user-attachments/assets/8837c87f-b2d0-4b8f-b967-4168b7f9096a" /> |
| **RF_08 - Cargar productos** | Funcional / Integración ligera | Verifica que los productos se cargan correctamente desde un archivo Excel, incluyendo todos los campos necesarios, y que se guardan en la base de datos. Asegura que la funcionalidad de carga masiva de productos funciona correctamente, cumpliendo el requisito de ingresar productos de manera eficiente y confiable. | `test_cargar_excel` <br><br> ![Imagen de WhatsApp 2025-10-09 a las 17 49 25_0a012c93](https://github.com/user-attachments/assets/f87bb53e-8977-4457-af43-a00b233dba08)|
| **RF_07 - Cargar empleados** | Funcional / Integración ligera | Comprueba que los empleados se crean correctamente desde un archivo Excel, incluyendo el nombre y correo electrónico, y que se reflejan en la base de datos. Garantiza que la carga masiva de empleados funciona de manera confiable, cumpliendo el requisito de gestión rápida y correcta de los empleados en el sistema. | `test_importar_empleados` <br><br> ![Imagen de WhatsApp 2025-10-09 a las 17 41 37_2f2b6a5b](https://github.com/user-attachments/assets/fd73bae1-6a8a-4c6c-80c2-cb34c4d5049e)|
| **RF_20 - Mostrar reportes por productos** | Funcional / Vista | Verifica que la lista y detalle de productos se muestran correctamente en la interfaz, incluyendo información como SKU, descripción y precio. Asegura que los usuarios puedan visualizar los productos disponibles y sus detalles, cumpliendo el requisito de generar reportes claros y completos de productos. | `test_lista_productos`, `test_detalle_producto` <br><br>![Imagen de WhatsApp 2025-10-09 a las 17 03 57_5492169e](https://github.com/user-attachments/assets/42dcc859-9711-43ed-b461-396c7cdca7ea)|
| **RF_21 - Mostrar reportes por empleado** | Funcional / Vista | Comprueba que los reportes de pedidos por empleado se generan correctamente, mostrando la información del empleado, los pedidos asociados y los totales calculados de manera correcta. Asegura que los usuarios pueden consultar información detallada de cada empleado, cumpliendo el requisito de reportes completos por empleado. | `test_lista_empleados_renderiza`, `test_reporte_empleado_renderiza` <br><br> ![Imagen de WhatsApp 2025-10-09 a las 17 20 36_8648f15b](https://github.com/user-attachments/assets/e1c3db68-7346-41ca-b856-bc49699e9653) ![Imagen de WhatsApp 2025-10-09 a las 17 31 32_b6be4ae7](https://github.com/user-attachments/assets/2721a22b-2b6e-454f-acb4-a17f79aaf92e)|
| **RF_09 - Exportar informes** | Funcional / Integración ligera | Verifica que la vista de exportación genera un archivo Excel válido con los datos de pedidos, productos y empleados. Comprueba que el archivo contiene la información correcta y el tipo de archivo esperado, asegurando que los usuarios puedan exportar informes de manera confiable. | `test_exporta_archivo_excel` <br><br> ![Imagen de WhatsApp 2025-10-09 a las 17 10 01_3ec20aff](https://github.com/user-attachments/assets/588429f5-b149-44af-8e6c-df5a976f9d59) |
| **Permitir búsqueda en reportes** | Funcional / Integración ligera | Comprueba que los reportes permiten filtrar información por criterios de búsqueda, mostrando únicamente los resultados que cumplen los filtros aplicados. Asegura que los usuarios puedan encontrar información específica en los reportes, cumpliendo el requisito de búsqueda eficiente en la interfaz. | `test_con_filtro_query` <br><br> ![Imagen de WhatsApp 2025-10-09 a las 17 03 57_a1f9328c](https://github.com/user-attachments/assets/56fde16e-e07d-4ea9-8c21-f173bb6302a2)|
| **RF_03 - Filtrar productos por marca** | Funcional / Integración ligera | Verifica que los productos pueden ser filtrados por marca o criterios específicos, mostrando solo los productos que cumplen con los filtros aplicados. Garantiza que los usuarios pueden aplicar filtros de manera efectiva, cumpliendo el requisito de segmentar productos según sus atributos. | `test_con_filtro_query` <br><br>![Imagen de WhatsApp 2025-10-09 a las 18 30 00_fe61b5eb](https://github.com/user-attachments/assets/e505a187-d5e0-4995-8ea6-97ddd92722ac)![Imagen de WhatsApp 2025-10-09 a las 17 03 57_d97bb98b](https://github.com/user-attachments/assets/0c3c51e1-1a6d-4931-9cbf-c62a187b8387)|
| **RNF(SEGURIDAD) - Acceso a base administrativa (staff)** | Funcional / Integración ligera | Verifica que solo los usuarios con permisos de staff puedan acceder a la vista administrativa, protegiendo la sección de administración. Asegura que la funcionalidad de control de acceso funciona correctamente y mantiene la seguridad del sistema. | `test_acceso_staff`, `test_acceso_no_staff_redirige` <br><br> ![Imagen de WhatsApp 2025-10-09 a las 16 43 52_8230e332](https://github.com/user-attachments/assets/171e0f8f-d7fa-4ab3-91d1-46b71d015a37)
|**Edición de pedido (administrador elimina items del pedido)** | Funcional / Integración ligera | Verifica que un usuario con permisos de staff puede eliminar items de un pedido propio y que no puede eliminar items que no pertenecen a ese pedido, protegiendo la integridad de datos y la autorización de la operación. | `test_admin_puede_eliminar_item_de_pedido`, `test_404_si_item_no_pertenece_al_pedido` <img width="1095" height="95" alt="image" src="https://github.com/user-attachments/assets/efd86037-ca01-4ab2-8f40-0dc6cc4e54cf" />
|



---

#  Sección 4. Desarrollo de Código (MVP2)

**Entregable asociado:**  
Un desarrollo funcional mínimo viable (MVP) que contenga las funcionalidades de la solución planeadas en el Sprint 2 en el repositorio.

| **Aspecto** | **Preguntas de evaluación** |
|--------------|-----------------------------|
| **Cumplimiento funcional** | • ¿Las historias de usuario planeadas para el Sprint 2 fueron implementadas correctamente en el MVP2? |
| **Gestión técnica del desarrollo** | • ¿Se usaron adecuadamente las herramientas de desarrollo como Git?<br>• ¿El repositorio contiene todo el código correspondiente al MVP2? |

---

#  Sección 5. Anexos

## Evidencias de Reunión
[Weekly](https://github.com/Marianavc02/Proyecto2/wiki/Weekly)

## Link del backlog
[Backlog](https://github.com/users/Marianavc02/projects/6)

## Link del Código
[Código](https://github.com/Marianavc02/Proyecto2.git)
