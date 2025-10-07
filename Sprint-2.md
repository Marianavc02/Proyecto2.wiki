# Índice Sprint 2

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
- [Sección 5. Sustentación](#sección-5-sustentación)
  - [5.1 Para el Cliente](#51-para-el-cliente)
  - [5.2 Para el Profesor](#52-para-el-profesor)

---

# Sección 1. Plan de Negocios (Segunda versión)

## 1.1 Estrategia de Marketing y Ventas
| Elemento | Contenido |
|-----------|-----------|
| **Público objetivo** | Define y justifica el público con base en datos reales del mercado. |
| **Estrategias de promoción** | Detalla cómo se dará a conocer el producto o servicio. |
| **Canales de venta** | Indica los medios o plataformas de comercialización. |
| **Coherencia** | Asegúrate de que las estrategias estén alineadas con la propuesta de valor. |
| **Presupuesto** | Incluye los costos en la sección de finanzas. |

---

## 1.2 Finanzas

### Presupuesto de pre-operación
| Rubro | Propio (equipo) | Otras fuentes | Total |
|--------|----------------|----------------|--------|
| Personal | | | |
| Equipos | | | |
| Software | | | |
| Materiales | | | |
| Salidas de campo | | | |
| Material bibliográfico | | | |
| Publicaciones / Registro | | | |
| Servicios técnicos | | | |
| Viajes | | | |
| **TOTAL** | | | |

> Este presupuesto refleja los costos para desarrollar el producto y llevarlo al mercado.

---

### Presupuesto de la operación
| Tipo | Descripción | Ejemplo |
|------|--------------|----------|
| **Costos fijos** | Gastos que no dependen del número de productos o clientes. | Personal, alquiler, impuestos. |
| **Costos variables** | Dependen de la cantidad de productos o clientes. | Insumos, materiales, hosting. |

---

### Primer año de operación
| Mes | Clientes estimados | Ingresos | Egresos | Total |
|-----|--------------------|-----------|----------|--------|
| 1 | | | | |
| 2 | | | | |
| ... | | | | |
| 12 | | | | |

> Detalla la proyección mensual durante el primer año con base en costos y ventas realistas.

---

### Balance y punto de equilibrio
| Elemento | Contenido |
|-----------|-----------|
| **Balance anual** | Resume los ingresos y egresos del primer año. |
| **Gráfica de equilibrio** | Representa visualmente el punto donde los ingresos igualan los egresos. |
| **Análisis** | Explica cuándo el proyecto comienza a generar ganancias. |

---

# Sección 2. Protocolo de Pruebas de Usabilidad
| Elemento | Contenido |
|-----------|-----------|
| **Objetivo** | Planear las pruebas con los usuarios finales (solo planeación). |
| **Tareas** | Redactadas de forma clara y comprensible, representando objetivos reales del usuario. |
| **Hipótesis** | Basadas en el diseño o supuestos del sistema. |
| **Preguntas** | Alineadas con las tareas de prueba. |
| **Criterios de evaluación** | Medibles: tiempo, tasa de éxito, errores o satisfacción del usuario. |
| **Ejecución** | Se realizará durante el Sprint 3. |

---

# Sección 3. Pruebas Automáticas de Software
| Funcionalidad | Tipo de Prueba | Justificación |
|----------------|----------------|----------------|
| Ejemplo: Login de usuario | Unitaria | Verificar que la autenticación funcione correctamente. |
| Ejemplo: Flujo de compra | E2E | Validar el proceso completo desde el carrito hasta el pago. |

### Recomendaciones
- Corregir errores detectados por herramientas de análisis estático (flake8, pylint, etc.).  
- Ejecutar las pruebas automáticamente en cada Pull Request.  
- Bloquear merges si las pruebas fallan.  
- Medir el **coverage** del código (porcentaje probado).  

---

# Sección 4. Desarrollo de Código (MVP2)
| Elemento | Contenido |
|-----------|-----------|
| **Cumplimiento funcional** | Las historias planeadas fueron implementadas correctamente. |
| **Gestión técnica** | Uso adecuado de Git y buenas prácticas de versionamiento. |
| **Repositorio** | Contiene todo el código correspondiente al MVP2, actualizado y limpio. |
| **Revisión de código** | Evidencia de pull requests revisados y aprobados. |

---

# Sección 5. Sustentación

## 5.1 Para el Cliente
| Elemento | Contenido |
|-----------|-----------|
| **Formato** | Presentación tipo *pitch* (corta y visual). |
| **Contenido** | Mostrar objetivo del sprint, avances y pendientes. |
| **Enfoque** | Valor agregado para el cliente, claridad visual. |

---

## 5.2 Para el Profesor
| Área | Descripción |
|------|--------------|
| **Desarrollo de código** | Demo de las funcionalidades implementadas. |
| **Plan de Negocios** | Resumen de la actualización (marketing y finanzas). |
| **Pruebas de Usabilidad** | Presentación del protocolo planeado. |
| **Pruebas Automáticas** | Resultados, cobertura y demostración técnica. |

---

> 📌 **Recuerda:** todo debe quedar documentado en la herramienta de gestión (wiki o equivalente) y no en archivos separados.
