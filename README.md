# Urban Scooter — Análisis y Pruebas Funcionales Web (UI/UX)

**Proyecto:** Urban Scooter — Web Testing  
**Aplicación bajo prueba:** Urban Scooter Web (Plataforma de alquiler de monopatines eléctricos)  
**Modalidad:** QA Funcional / Manual & Análisis de Requisitos  
**Herramientas:** Chrome DevTools, Figma, Jira, Tablas de Decisión, Clases de Equivalencia y Valores Límite  

---

## 1. Resumen

Este proyecto comprende el análisis integral de requisitos, diseño de casos de prueba y aseguramiento de calidad sobre la interfaz web de **Urban Scooter**. Se aplicaron técnicas formales de diseño de pruebas (Partición en Clases de Equivalencia, Análisis de Valores Límite y Tablas de Decisión) para optimizar la cobertura funcional, validando flujos críticos como registro de órdenes, cálculo de períodos de alquiler, búsqueda de pedidos y cancelación.

---

## 2. Objetos de prueba y alcance

Se descompuso la aplicación en bloques atómicos a partir de las especificaciones y maquetas de Figma:

- **Landing Page & Catálogo:** Navegación, visualización de tarifas, botones de llamado a la acción (CTA) y kit de interfaz (UI Kit).
- **Formulario "Para quién es el scooter" (Datos del cliente):** Validación de inputs obligatorios, formatos de nombres, selección de estación de metro y número telefónico.
- **Formulario "Renta" (Detalles del alquiler):** Selección de fecha inicial (picker), selección de período (1 a 7 días), selector de color del scooter y comentarios al repartidor.
- **Seguimiento y Estado de Pedido (`order_status`):** Consulta por número de track, visualización de estados en tiempo real y manejo de páginas de error (404 Not Found).
- **Cancelación de Pedido:** Flujo de confirmación modal y persistencia del estado cancelado.

---

## 3. Técnicas de diseño aplicadas

| Técnica | Módulo Aplicado | Beneficio obtenido |
|---------|-----------------|--------------------|
| **Partición en Clases de Equivalencia (EP)** | Inputs de texto (Nombre, Teléfono) y fechas de alquiler | Reducción de casos redundantes clasificando datos en rangos válidos e inválidos. |
| **Análisis de Valores Límite (BVA)** | Período de alquiler (mínimo 1 día, máximo 7 días) | Detección de fallos en fronteras numéricas y límites permitidos. |
| **Tablas de Decisión** | Combinatorias de selección de colores + métodos de entrega | Verificación sistemática de todas las ramas lógicas de negocio. |
| **Inspección de Tráfico con DevTools** | Solicitudes HTTP de formularios | Verificación de payloads enviados al backend y códigos de respuesta de red. |

---

## 4. Gestión de defectos (Jira)

Los hallazgos de discrepancias entre los requisitos documentados y el comportamiento de la UI/red fueron reportados formalmente en Jira siguiendo el estándar:
- **Resumen del defecto**
- **Pasos para reproducir (Step-by-Step)**
- **Resultado obtenido vs. Resultado esperado**
- **Severidad y Prioridad de negocio**
- **Evidencia adjunta (capturas de pantalla y trazas de red DevTools)**

---

## 5. Habilidades y competencias demostradas

- Interpretación de maquetas de diseño (Figma) y detección temprana de ambigüedades en requisitos funcionales.
- Mapeo mental de arquitectura de información del flujo de usuario.
- Optimización de suites de pruebas evitando sobre-pruebas (Test Suite Optimization).

