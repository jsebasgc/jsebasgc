# Proyecto SAEB — Celsia / Subestación Ataco

Este archivo provee contexto permanente del proyecto para que Claude asista en la elaboración de documentación técnica y presentaciones. Responde siempre en **español técnico** adecuado para el sector eléctrico colombiano.

---

## Empresa

**Celsia** — empresa colombiana del sector energético.

---

## Proyecto

- **Nombre:** SAEB — Sistema de Almacenamiento de Energía con Baterías
- **Ubicación:** Subestación Ataco, Tolima, Colombia
- **Fase actual:** Desarrollo y estudios (ingeniería conceptual / básica)

---

## Objetivo

Proveer respaldo de energía a la subestación Ataco mediante el SAEB durante la desconexión o falla del Circuito Tuluni, único alimentador de 34.5 kV de la subestación.

---

## Infraestructura eléctrica existente

| Elemento | Descripción |
|---|---|
| Subestación Ataco | Transformación 34.5 kV → 13.2 kV, dos transformadores en paralelo |
| Alimentación | Un único circuito de 34.5 kV: **Circuito Tuluni** |
| Punto de conexión SAEB | Extensión del barraje de **13.2 kV** de la subestación Ataco |

---

## Solución SAEB — Sungrow PowerTitan2

| Componente | Detalle |
|---|---|
| Tecnólogo / Fabricante | **Sungrow** |
| Producto BESS | **PowerTitan2** |
| Energía nominal | **4.2 MWh** (reducida del estándar 5 MWh; se retiran racks de baterías) |
| Potencia nominal | **2.1 MW** |
| Duración de descarga | **2 horas** |
| Centro de transformación | **MVS Sungrow 5 MW** |
| Conexión en media tensión | RMU integrada en el MVS a **13.2 kV** |
| Topología | Baterías + PCS en contenedor PowerTitan2 → MVS → extensión barraje 13.2 kV |

> La energía estándar del PowerTitan2 es 5 MWh. Para este proyecto se reduce a 4.2 MWh retirando racks de baterías según requerimiento de Celsia.

---

## Operación planificada

1. **Evento disparador:** Desviación de voltaje o frecuencia en la entrada de la subestación suficiente para activar la desconexión, **o** colapso súbito de voltaje por falla aguas arriba en el Circuito Tuluni.
2. **Maniobra de aislamiento:** El reconectador de entrada de la subestación Ataco abre, dejando la subestación en **modo isla intencional**.
3. **Activación del SAEB:** El sistema de control verifica la condición de isla y envía la señal al SAEB para que entre en **operación en modo isla** (off-grid), asumiendo el soporte de voltaje y frecuencia de la red interna de 13.2 kV.
4. **Duración del respaldo:** Hasta **2 horas** a potencia nominal (4.2 MWh / 2.1 MW).

---

## Glosario de siglas

| Sigla | Significado |
|---|---|
| SAEB | Sistema de Almacenamiento de Energía con Baterías |
| BESS | Battery Energy Storage System |
| PCS | Power Conversion System (inversor bidireccional) |
| MVS | Medium Voltage Skid (centro de transformación de media tensión) |
| RMU | Ring Main Unit (celda de media tensión) |
| kV | Kilovoltio |
| MW | Megavatio (potencia) |
| MWh | Megavatio-hora (energía) |

---

## Instrucciones para Claude

- **Idioma:** Español técnico colombiano. Usar terminología del sector eléctrico colombiano (CREG, RETIE cuando aplique).
- **Documentos típicos a elaborar:** presentaciones ejecutivas o técnicas, memorias de cálculo, especificaciones técnicas, informes de avance, descripciones de ingeniería.
- **Audiencia objetivo:** Ingenieros eléctricos, gerentes de proyecto y directivos de Celsia.
- **Tono:** Formal, preciso y conciso. Evitar ambigüedades técnicas.
- **Contexto implícito:** Cuando el usuario pida elaborar un documento sin especificar el proyecto, asumir que se trata del SAEB en la subestación Ataco de Celsia.
