# Seguimiento Semanal con EVM — Simulador de Conducción Inteligente con IA

**Equipo:** Devs (Vanessa Durán, Alejandra Osorio, Joan Villamil, Jose David Mármol, Santiago Useche)  
**Fecha de inicio del proyecto:** 06/10/2026  
**Fecha de cierre planificada / Corte actual:** 01/12/2026 (Semana 8 de 8)  
**Estado general al corte:** Avance ejecutado = **0,00 %** (Regla 0/100 — sin entregables terminados ni aceptados)

---

## 1. Definición de la Línea Base y BAC (Guía 7.1)

### 1.1. Declaración del BAC

> **Mi BAC = $9.025.000 — unidades: Pesos Colombianos (COP)**

**Justificación del BAC:**
* **Tarifa horaria del equipo:** $25.000 COP / hora.
* **Esfuerzo total estimado:** 361 horas distribuidas en los 21 paquetes de trabajo de la EDT (1.1 al 6.4).
* **Presupuesto hasta la Conclusión (BAC):** $361 \text{ h} \times \$25.000\text{ COP/h} = \$9.025.000\text{ COP}$.
* **Consistencia de unidades:** Todas las métricas EVM (`PV`, `EV`, `AC`, `SV`, `CV`, `EAC`, `ETC`, `VAC`) se expresan en **COP**.

### 1.2. Entregables Principales y Ponderación del BAC

| Entregable | Descripción breve | % del BAC | BAC parcial (COP) |
| :--- | :--- | :---: | :---: |
| **E1 - Backend y persistencia** | Registro de acciones/eventos y almacenamiento JSON de sesiones | 10 % | $902.500 |
| **E2 - Visualización web en tiempo real** | Interfaz gráfica 2D, sincronización con mando y alertas viales | 30 % | $2.707.500 |
| **E3 - Seguimiento histórico desempeño** | Reportes de errores, recomendaciones y consulta por sesión/estudiante | 10 % | $902.500 |
| **E4 - IA para detección de errores** | Mapeo/modelo de errores, registro de faltas y recomendaciones | 20 % | $1.805.000 |
| **E5 - Interacción física** | Montaje ESP32 + 6 botones, estados, Wi-Fi y pausa por desconexión | 20 % | $1.805.000 |
| **E6 - Gestión del proyecto** | Reuniones, documentación, seguimiento semanal y sustentación | 10 % | $902.500 |
| **TOTAL** | **Línea Base Operativa (BAC)** | **100 %** | **$9.025.000** |

### 1.3. Desglose Detallado de la EDT (Paquetes de Trabajo)

| Código EDT | Paquete de Trabajo / Fase | Responsable | Horas | Costo Estimado (COP) | % del BAC (Por Horas) | % Ponderado (Diagrama EDT) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **1** | **Backend y persistencia** | **Subtotal** | **34 h** | **$850.000** | **9,42 %** | **10 %** |
| 1.1 | Registro de acciones y eventos | Santiago | 16 h | $400.000 | 4,43 % | 6 % |
| 1.2 | Almacenamiento de registros | Joan | 18 h | $450.000 | 4,99 % | 4 % |
| **2** | **Visualización web en tiempo real** | **Subtotal** | **82 h** | **$2.050.000** | **22,71 %** | **30 %** |
| 2.1 | Diseño interfaz gráfica | Vanessa | 28 h | $700.000 | 7,76 % | 10 % |
| 2.2 | Notificaciones maniobras contradictorias | Alejandra | 14 h | $350.000 | 3,88 % | 5 % |
| 2.3 | Sincronización entre el mando y la web | David | 24 h | $600.000 | 6,65 % | 10 % |
| 2.4 | Notificación giros sin direccional | Alejandra | 16 h | $400.000 | 4,43 % | 5 % |
| **3** | **Seguimiento histórico desempeño** | **Subtotal** | **44 h** | **$1.100.000** | **12,19 %** | **10 %** |
| 3.1 | Acceso a reportes de errores por estudiante | Santiago | 14 h | $350.000 | 3,88 % | 2 % |
| 3.2 | Acceso a recomendaciones de mejora | Alejandra | 12 h | $300.000 | 3,32 % | 2 % |
| 3.3 | Consulta por sesión y estudiante | Joan | 18 h | $450.000 | 4,99 % | 6 % |
| **4** | **IA para detección de errores** | **Subtotal** | **65 h** | **$1.625.000** | **18,01 %** | **20 %** |
| 4.1 | Mapeo y modelo de detección de errores | David | 25 h | $625.000 | 6,93 % | 8 % |
| 4.2 | Registro de errores de conducción | Santiago | 20 h | $500.000 | 5,54 % | 6 % |
| 4.3 | Registro de recomendaciones de mejora | Alejandra | 20 h | $500.000 | 5,54 % | 6 % |
| **5** | **Interacción física** | **Subtotal** | **76 h** | **$1.900.000** | **21,05 %** | **20 %** |
| 5.1 | Montaje del circuito | Vanessa | 28 h | $700.000 | 7,76 % | 10 % |
| 5.2 | Gestión de estados | Joan | 18 h | $450.000 | 4,99 % | 3 % |
| 5.3 | Comunicación wifi | Alejandra | 16 h | $400.000 | 4,43 % | 4 % |
| 5.4 | Pausa por pérdida de conexión | David | 14 h | $350.000 | 3,88 % | 3 % |
| **6** | **Gestión del proyecto** | **Subtotal** | **70 h** | **$1.750.000** | **19,39 %** | **10 %** |
| 6.1 | Reuniones | Alejandra | 12 h | $300.000 | 3,32 % | 2 % |
| 6.2 | Documentación | Santiago | 24 h | $600.000 | 6,65 % | 3 % |
| 6.3 | Seguimiento | Alejandra | 14 h | $350.000 | 3,88 % | 2 % |
| 6.4 | Pruebas finales y sustentación | Todos | 20 h | $500.000 | 5,54 % | 3 % |
| **TOTAL** | **Línea Base Operativa (BAC)** | **Equipo** | **361 h** | **$9.025.000** | **100,00 %** | **100 %** |

### 1.4. Cronograma de Entregables y Distribución por Sprints

| Entregable | Semana inicio | Semana fin |
| :--- | :---: | :---: |
| **E5 - Interacción física** | Sem 1 | Sem 3 |
| **E2 - Visualización web en tiempo real** | Sem 2 | Sem 5 |
| **E1 - Backend y persistencia** | Sem 4 | Sem 5 |
| **E4 - IA para detección de errores** | Sem 6 | Sem 7 |
| **E3 - Seguimiento histórico desempeño** | Sem 7 | Sem 8 |
| **E6 - Gestión del proyecto** | Sem 1 | Sem 8 |

#### Distribución de la Línea Base de Tiempo por Sprints (8 Semanas)

| Fase / Hito | Semanas | Fecha de Corte | Paquetes EDT que se entregan | Horas | % del BAC (EDT) | % del BAC (Horas) |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: |
| **Inicio y Planeación** | Sem 1 | 13/10/2026 | 6.1 (parcial), 6.2 (Acta, Requisitos, EDT) | 20 h | 3 % | 5,54 % |
| **Sprint 1 (Hardware + UI Base)** | Sem 2–3 | 27/10/2026 | 5.1, 5.2, 5.3, 2.1 | 90 h | 27 % | 24,93 % |
| **Sprint 2 (Sincronización + BD)** | Sem 4–5 | 10/11/2026 | 5.4, 2.3, 2.2, 2.4, 1.1, 1.2 | 102 h | 33 % | 28,25 % |
| **Sprint 3 (Módulo IA + Reportes)** | Sem 6–7 | 24/11/2026 | 4.1, 4.2, 4.3, 3.1, 3.2 | 91 h | 24 % | 25,21 % |
| **Cierre y Lanzamiento** | Sem 8 | 01/12/2026 | 3.3, 6.1 (final), 6.3, 6.4 (Pruebas y Sustentación) | 58 h | 13 % | 16,07 % |
| **TOTAL (BAC)** | **Sem 1–8** | **01/12/2026** | **Todos los paquetes (1.1 al 6.4)** | **361 h** | **100 %** | **100,00 %** |

---

## 2. Tabla de Curva S y Gráfico de Tres Líneas (Guía 7.2)

### 2.1. Tabla Semanal de la Curva S (Semanas 0 a 8)

| Semana | Fecha de Corte | PV planif. (sem.) | PV acumulado | EV real (sem.) | EV acumulado | AC real (sem.) | AC acumulado |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sem 0** | 06/10/2026 | $0 | $0 | $0 | $0 | $0 | $0 |
| **Sem 1** | 13/10/2026 | $714.479 | $714.479 | $0 | $0 | $300.000 | $300.000 |
| **Sem 2** | 20/10/2026 | $1.391.354 | $2.105.833 | $0 | $0 | $250.000 | $550.000 |
| **Sem 3** | 27/10/2026 | $1.391.355 | $3.497.188 | $0 | $0 | $200.000 | $750.000 |
| **Sem 4** | 03/11/2026 | $1.240.937 | $4.738.125 | $0 | $0 | $200.000 | $950.000 |
| **Sem 5** | 10/11/2026 | $1.240.938 | $5.979.063 | $0 | $0 | $165.000 | $1.115.000 |
| **Sem 6** | 17/11/2026 | $1.015.312 | $6.994.375 | $0 | $0 | $50.000 | $1.165.000 |
| **Sem 7** | 24/11/2026 | $1.466.563 | $8.460.938 | $0 | $0 | $50.000 | $1.215.000 |
| **Sem 8** | 01/12/2026 | $564.062 | $9.025.000 | $0 | $0 | $50.000 | $1.265.000 |

> **Nota sobre AC en Semanas 6–8:** El gasto semanal de $50.000 COP en las semanas 6, 7 y 8 corresponde exclusivamente a 2 h/semana de seguimiento administrativo EVM (`E6 - 6.3 Seguimiento`, tarifa $25.000 COP/h). No hubo inversión ni avance técnico en los entregables E1–E5.

### 2.2. Estado por Entregable al Corte Final (01/12/2026 — Semana 8)

| Entregable | Peso BAC | % Planificado (Sem 8) | % Avance Real (Sem 8) | PV Acumulado (COP) | EV - Valor Ganado (COP) | AC - Costo Real Acumulado (COP) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **E5 - Interacción física** | 20 % | 100,0 % | **0,0 %** | $1.805.000 | **$0** | $165.000 *(Compra ESP32/botones y pruebas iniciales)* |
| **E2 - Visualización web** | 30 % | 100,0 % | **0,0 %** | $2.707.500 | **$0** | $100.000 *(Bocetos iniciales sin entregable)* |
| **E1 - Backend y persistencia** | 10 % | 100,0 % | **0,0 %** | $902.500 | **$0** | $0 |
| **E4 - IA detección errores** | 20 % | 100,0 % | **0,0 %** | $1.805.000 | **$0** | $0 |
| **E3 - Seguimiento histórico** | 10 % | 100,0 % | **0,0 %** | $902.500 | **$0** | $0 |
| **E6 - Gestión y pruebas** | 10 % | 100,0 % | **0,0 %** *(Sin cierre)* | $902.500 | **$0** | $1.000.000 *(Reuniones, doc. planeación y seguimiento Sem 1–8)* |
| **TOTAL AL CORTE (Sem 8)** | **100 %** | **100,00 %** | **0,00 %** | **$9.025.000** | **$0** | **$1.265.000** |

### 2.3. Gráfico de Curva S (PV, EV y AC Acumulados)

```mermaid
---
config:
  xyChart:
    width: 850
    height: 460
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb, #dc2626, #16a34a"
---
xychart-beta
    title "Curva S (EVM) - Cierre Semana 8 al 01/12/2026 (Avance Ejecutado = 0%)"
    x-axis ["Sem 0", "Sem 1", "Sem 2", "Sem 3", "Sem 4", "Sem 5", "Sem 6", "Sem 7", "Sem 8"]
    y-axis "Millones de COP ($)" 0 --> 9.5
    line "PV (Valor Planificado)" [0, 0.71, 2.11, 3.50, 4.74, 5.98, 6.99, 8.46, 9.03]
    line "AC (Costo Real Acumulado)" [0, 0.30, 0.55, 0.75, 0.95, 1.12, 1.17, 1.22, 1.27]
    line "EV (Valor Ganado = $0)" [0, 0, 0, 0, 0, 0, 0, 0, 0]
```

### 2.4. Interpretación Escrita de la Curva S

1. **Posición relativa de las tres líneas (`PV > AC > EV = 0`):** A partir de la Semana 1, las tres curvas se separan de forma inmediata y sostenida. La curva **PV** (azul) describe el comportamiento esperado en "S" ascendiendo desde $0 hasta alcanzar el 100 % del BAC ($9.025.000) en la Semana 8. Por el contrario, la curva **EV** (verde) permanece plana sobre el eje horizontal ($0) durante todo el horizonte de 8 semanas, reflejando que ningún paquete de trabajo ni entregable cumplió con la regla 0/100 de terminación y aceptación.
2. **Brecha vertical `PV − EV` (Atraso de cronograma — SV):** La distancia entre la línea azul (PV) y la línea verde (EV) crece semana a semana hasta alcanzar su máximo en la Semana 8 (`SV = -$9.025.000`, equivalente al 100 % del trabajo planificado sin completar). Esto evidencia una parálisis total de entrega técnica frente al cronograma comprometido.
3. **Brecha vertical `AC − EV` (Sobrecosto / Costo hundido — CV):** La línea roja (**AC**) muestra un gasto acumulado de $1.265.000 COP invertido en gestión, documentación inicial, compra de hardware básico y bocetos sin que ese esfuerzo se tradujera en valor ganado (`CV = -$1.265.000`).
4. **Aplanamiento de AC en Semanas 6–8:** Entre la Semana 5 y la Semana 8, la pendiente de AC se reduce casi a cero (+$50.000/semana solo por control administrativo), mientras PV continúa subiendo con fuerza por la carga planificada de IA (E4) y reportes (E3). Esto confirma que el proyecto dejó de consumir esfuerzo técnico en el último tercio del calendario sin ejecutar la recuperación requerida.

---

## 3. Reglas de Validez y Criterios de Semáforo (Guía 7.4)

### 3.1. Reglas de Validez Aplicadas
1. **BAC fijo:** El BAC de **$9.025.000 COP** permanece inalterado durante las 8 semanas al no existir cambio formal de alcance aprobado.
2. **PV refleja el plan:** El PV acumulado representa exactamente la proporción del plan que debía estar lista en cada fecha de corte según la línea base de tiempo.
3. **EV bajo regla 0/100:** El Valor Ganado (`EV`) solo aumenta cuando un entregable está 100 % terminado y aceptado. Dado que el proyecto no presenta avance técnico completado ni aceptado, `EV = $0` en todos los cortes.
4. **AC refleja gasto real:** El Costo Real (`AC`) registra las horas y compras efectivamente ejecutadas hasta cada corte semanal, no lo que se planeaba gastar.
5. **Unidades uniformes:** Todas las variables (`PV`, `EV`, `AC`, `BAC`) están expresadas en **Pesos Colombianos (COP)**.

### 3.2. Criterios de Semáforo (RAG) y Nota Matemática sobre `CPI = 0`

| Métrica | 🟢 Verde | 🟡 Ámbar | 🔴 Rojo |
| :--- | :---: | :---: | :---: |
| **SPI / CPI** | $\ge 0,95$ | $0,90 - 0,94$ | $< 0,90$ |
| **SV / CV** | $\ge \$0$ | $-\$1 \text{ a } -5\%\text{ de PV/BAC}$ | $< -5\%\text{ de PV/BAC (o déficit sostenido)}$ |
| **TCPI** | $\le 1,00$ | $1,01 - 1,10$ | $> 1,10$ |

> **Nota sobre `EAC = BAC / CPI` cuando `CPI = 0`:** Al ser `EV = $0` y `AC > $0`, el índice `CPI = EV / AC = 0,00`. Matemáticamente, la fórmula estándar `EAC = BAC / CPI` resulta **Indeterminada ($\to \infty$)**, lo que indica que al ritmo actual de eficiencia ($0 de valor ganado por cada peso gastado) el presupuesto se agotaría sin completar el proyecto. Para ofrecer una referencia financiera concreta del costo mínimo de recuperación (asumiendo corrección inmediata de varianza atípica según PMBOK), cada corte reporta también el piso mínimo **`EAC_atípico = AC + (BAC − EV)`**, junto con `ETC = EAC_atípico − AC = $9.025.000` y `VAC = BAC − EAC_atípico = −AC`.

---

## 4. Seguimiento Semanal Detallado: Cortes Semana 1 a Semana 8 (Guía 7.3 y 7.5)

### Semana 1 — Corte del 13/10/2026 (Inicio y Planeación)

#### Tabla de Seguimiento Semanal (7.3)

| Indicador | Fórmula y Sustitución | Semana 1 | Semáforo |
| :--- | :--- | :---: | :---: |
| **BAC** *(fijo)* | $\text{BAC} = 361\text{ h} \times \$25.000/\text{h}$ | $9.025.000 | — |
| **PV** | $\% \text{ plan} \times \text{BAC} = 7,92\% \times \$9.025.000$ | $714.479 | — |
| **EV** | $\% \text{ real} \times \text{BAC} = 0,00\% \times \$9.025.000$ | $0 | — |
| **AC** | $\text{Costo real acumulado} = \$300.000$ | $300.000 | — |
| **SV** | $\text{EV} - \text{PV} = \$0 - \$714.479$ | -$714.479 | 🔴 |
| **CV** | $\text{EV} - \text{AC} = \$0 - \$300.000$ | -$300.000 | 🔴 |
| **SPI** | $\text{EV} / \text{PV} = \$0 / \$714.479$ | 0,00 | 🔴 |
| **CPI** | $\text{EV} / \text{AC} = \$0 / \$300.000$ | 0,00 | 🔴 |
| **EAC** | $\text{BAC} / \text{CPI} = \$9.025.000 / 0$ \| Piso atípico: $\text{AC} + (\text{BAC} - \text{EV}) = \$300.000 + \$9.025.000$ | Indet. ($\infty$) \| $9.325.000 | 🔴 |
| **ETC** | $\text{EAC}_{\text{atípico}} - \text{AC} = \$9.325.000 - \$300.000$ | $9.025.000 | — |
| **VAC** | $\text{BAC} - \text{EAC}_{\text{atípico}} = \$9.025.000 - \$9.325.000$ | -$300.000 | 🔴 |
| **TCPI** | $(\text{BAC} - \text{EV}) / (\text{BAC} - \text{AC}) = \$9.025.000 / (\$9.025.000 - \$300.000)$ | 1,03 | 🟡 |

#### Reporte Semanal (7.5)
1. **¿Cuál es el SPI esta semana? ¿Verde, ámbar o rojo?**  
   El `SPI` es **0,00**, en estado **🔴 Rojo** (por debajo del umbral de 0,90).
2. **¿Cuál es el CPI esta semana? ¿Estoy gastando bien?**  
   El `CPI` es **0,00** (**🔴 Rojo**). No se está generando retorno en valor ganado: se gastaron $300.000 COP en reuniones iniciales y borradores de planeación sin cerrar formalmente ningún paquete de trabajo.
3. **¿Qué causó el atraso o el sobrecosto, si los hay?**  
   La demora en la consolidación y firma del Acta de Constitución y la EDT impidió dar por cerrado el hito de Inicio y Planeación (`6.1`/`6.2`), además de retrasar la adquisición temprana del hardware ESP32 (`E5`).
4. **¿Cuál es el EAC? ¿Es aceptable o hay que negociar?**  
   Por fórmula estándar (`BAC / CPI`) el EAC es indeterminado ($\infty$); bajo escenario de recuperación atípica el piso mínimo sube a **$9.325.000 COP** (`VAC = -$300.000`). Aún es manejable (`TCPI = 1,03` 🟡) si se corrige de inmediato.
5. **¿Qué acción voy a tomar?**  
   Reasignar horas de documentación para cerrar el paquete `6.2` en 48 horas y emitir orden de compra inmediata del ESP32 y botones para desbloquear el Sprint 1.

---

### Semana 2 — Corte del 20/10/2026 (Inicio Sprint 1: Hardware + UI Base)

#### Tabla de Seguimiento Semanal (7.3)

| Indicador | Fórmula y Sustitución | Semana 2 | Semáforo |
| :--- | :--- | :---: | :---: |
| **BAC** *(fijo)* | $\text{BAC} = 361\text{ h} \times \$25.000/\text{h}$ | $9.025.000 | — |
| **PV** | $\% \text{ plan} \times \text{BAC} = 23,33\% \times \$9.025.000$ | $2.105.833 | — |
| **EV** | $\% \text{ real} \times \text{BAC} = 0,00\% \times \$9.025.000$ | $0 | — |
| **AC** | $\text{Costo real acumulado} = \$300.000 + \$250.000$ | $550.000 | — |
| **SV** | $\text{EV} - \text{PV} = \$0 - \$2.105.833$ | -$2.105.833 | 🔴 |
| **CV** | $\text{EV} - \text{AC} = \$0 - \$550.000$ | -$550.000 | 🔴 |
| **SPI** | $\text{EV} / \text{PV} = \$0 / \$2.105.833$ | 0,00 | 🔴 |
| **CPI** | $\text{EV} / \text{AC} = \$0 / \$550.000$ | 0,00 | 🔴 |
| **EAC** | $\text{BAC} / \text{CPI} = \$9.025.000 / 0$ \| Piso atípico: $\text{AC} + (\text{BAC} - \text{EV}) = \$550.000 + \$9.025.000$ | Indet. ($\infty$) \| $9.575.000 | 🔴 |
| **ETC** | $\text{EAC}_{\text{atípico}} - \text{AC} = \$9.575.000 - \$550.000$ | $9.025.000 | — |
| **VAC** | $\text{BAC} - \text{EAC}_{\text{atípico}} = \$9.025.000 - \$9.575.000$ | -$550.000 | 🔴 |
| **TCPI** | $(\text{BAC} - \text{EV}) / (\text{BAC} - \text{AC}) = \$9.025.000 / (\$9.025.000 - \$550.000)$ | 1,06 | 🟡 |

#### Reporte Semanal (7.5)
1. **¿Cuál es el SPI esta semana? ¿Verde, ámbar o rojo?**  
   El `SPI` se mantiene en **0,00** (**🔴 Rojo**).
2. **¿Cuál es el CPI esta semana? ¿Estoy gastando bien?**  
   El `CPI` es **0,00** (**🔴 Rojo**). El costo acumulado alcanza $550.000 COP sin ningún entregable aceptado.
3. **¿Qué causó el atraso o el sobrecosto, si los hay?**  
   La demora en la llegada y montaje de componentes físicos (`5.1` ESP32 y protoboard) y el desarrollo apenas exploratorio de bocetos de interfaz web (`2.1`) sin criterios de aceptación cumplidos.
4. **¿Cuál es el EAC? ¿Es aceptable o hay que negociar?**  
   El EAC estándar sigue indeterminado ($\infty$) y el piso de recuperación asciende a **$9.575.000 COP** (`VAC = -$550.000`). Aunque el `TCPI` (1,06 🟡) sigue siendo recuperable, el margen se estrecha.
5. **¿Qué acción voy a tomar?**  
   Desacoplar el desarrollo de la interfaz web (`2.1`) usando datos simulados por teclado mientras se concreta el circuito físico (`5.1`), y establecer sesiones de trabajo enfocadas en cerrar `E5` la próxima semana.

---

### Semana 3 — Corte del 27/10/2026 (Fin Sprint 1: Hardware + UI Base)

#### Tabla de Seguimiento Semanal (7.3)

| Indicador | Fórmula y Sustitución | Semana 3 | Semáforo |
| :--- | :--- | :---: | :---: |
| **BAC** *(fijo)* | $\text{BAC} = 361\text{ h} \times \$25.000/\text{h}$ | $9.025.000 | — |
| **PV** | $\% \text{ plan} \times \text{BAC} = 38,75\% \times \$9.025.000$ | $3.497.188 | — |
| **EV** | $\% \text{ real} \times \text{BAC} = 0,00\% \times \$9.025.000$ | $0 | — |
| **AC** | $\text{Costo real acumulado} = \$550.000 + \$200.000$ | $750.000 | — |
| **SV** | $\text{EV} - \text{PV} = \$0 - \$3.497.188$ | -$3.497.188 | 🔴 |
| **CV** | $\text{EV} - \text{AC} = \$0 - \$750.000$ | -$750.000 | 🔴 |
| **SPI** | $\text{EV} / \text{PV} = \$0 / \$3.497.188$ | 0,00 | 🔴 |
| **CPI** | $\text{EV} / \text{AC} = \$0 / \$750.000$ | 0,00 | 🔴 |
| **EAC** | $\text{BAC} / \text{CPI} = \$9.025.000 / 0$ \| Piso atípico: $\text{AC} + (\text{BAC} - \text{EV}) = \$750.000 + \$9.025.000$ | Indet. ($\infty$) \| $9.775.000 | 🔴 |
| **ETC** | $\text{EAC}_{\text{atípico}} - \text{AC} = \$9.775.000 - \$750.000$ | $9.025.000 | — |
| **VAC** | $\text{BAC} - \text{EAC}_{\text{atípico}} = \$9.025.000 - \$9.775.000$ | -$750.000 | 🔴 |
| **TCPI** | $(\text{BAC} - \text{EV}) / (\text{BAC} - \text{AC}) = \$9.025.000 / (\$9.025.000 - \$750.000)$ | 1,09 | 🟡 |

#### Reporte Semanal (7.5)
1. **¿Cuál es el SPI esta semana? ¿Verde, ámbar o rojo?**  
   El `SPI` continúa en **0,00** (**🔴 Rojo**), incumpliendo el hito de cierre del Sprint 1.
2. **¿Cuál es el CPI esta semana? ¿Estoy gastando bien?**  
   El `CPI` es **0,00** (**🔴 Rojo**). Se acumulan $750.000 COP sin entrega validada del módulo físico `E5`.
3. **¿Qué causó el atraso o el sobrecosto, si los hay?**  
   Fallas en pruebas iniciales del circuito de 6 botones (`5.1`/`5.2`) y falta de integración Wi-Fi (`5.3`), lo que impidió cerrar `E5` en su semana fin planificada (Sem 3) y bloqueó la sincronización con la web.
4. **¿Cuál es el EAC? ¿Es aceptable o hay que negociar?**  
   El EAC estándar es indeterminado ($\infty$) y el piso atípico sube a **$9.775.000 COP** (`VAC = -$750.000`). No es aceptable; con `TCPI = 1,09` (al borde de Rojo) urge replanificar o negociar alcance.
5. **¿Qué acción voy a tomar?**  
   Solicitar extensión de cronograma de 1 semana para `E5` y activar un plan de contingencia simplificando las alertas secundarias de `E2` (reducir alcance no crítico) si no se estabiliza el hardware en 3 días.

---

### Semana 4 — Corte del 03/11/2026 (Inicio Sprint 2: Sincronización + BD)

#### Tabla de Seguimiento Semanal (7.3)

| Indicador | Fórmula y Sustitución | Semana 4 | Semáforo |
| :--- | :--- | :---: | :---: |
| **BAC** *(fijo)* | $\text{BAC} = 361\text{ h} \times \$25.000/\text{h}$ | $9.025.000 | — |
| **PV** | $\% \text{ plan} \times \text{BAC} = 52,50\% \times \$9.025.000$ | $4.738.125 | — |
| **EV** | $\% \text{ real} \times \text{BAC} = 0,00\% \times \$9.025.000$ | $0 | — |
| **AC** | $\text{Costo real acumulado} = \$750.000 + \$200.000$ | $950.000 | — |
| **SV** | $\text{EV} - \text{PV} = \$0 - \$4.738.125$ | -$4.738.125 | 🔴 |
| **CV** | $\text{EV} - \text{AC} = \$0 - \$950.000$ | -$950.000 | 🔴 |
| **SPI** | $\text{EV} / \text{PV} = \$0 / \$4.738.125$ | 0,00 | 🔴 |
| **CPI** | $\text{EV} / \text{AC} = \$0 / \$950.000$ | 0,00 | 🔴 |
| **EAC** | $\text{BAC} / \text{CPI} = \$9.025.000 / 0$ \| Piso atípico: $\text{AC} + (\text{BAC} - \text{EV}) = \$950.000 + \$9.025.000$ | Indet. ($\infty$) \| $9.975.000 | 🔴 |
| **ETC** | $\text{EAC}_{\text{atípico}} - \text{AC} = \$9.975.000 - \$950.000$ | $9.025.000 | — |
| **VAC** | $\text{BAC} - \text{EAC}_{\text{atípico}} = \$9.025.000 - \$9.975.000$ | -$950.000 | 🔴 |
| **TCPI** | $(\text{BAC} - \text{EV}) / (\text{BAC} - \text{AC}) = \$9.025.000 / (\$9.025.000 - \$950.000)$ | 1,12 | 🔴 |

#### Reporte Semanal (7.5)
1. **¿Cuál es el SPI esta semana? ¿Verde, ámbar o rojo?**  
   El `SPI` sigue en **0,00** (**🔴 Rojo**), superando ya la mitad del cronograma sin entregables cerrados.
2. **¿Cuál es el CPI esta semana? ¿Estoy gastando bien?**  
   El `CPI` es **0,00** (**🔴 Rojo**). Se han invertido $950.000 COP sin generar Valor Ganado.
3. **¿Qué causó el atraso o el sobrecosto, si los hay?**  
   Efecto cascada de la dependencia crítica: al no cerrarse `5.3` (Wi-Fi en `E5`), quedaron bloqueados `1.1` (Registro de acciones), `1.2` (BD) y `2.3` (Sincronización mando-web).
4. **¿Cuál es el EAC? ¿Es aceptable o hay que negociar?**  
   El EAC estándar es indeterminado ($\infty$) y el piso atípico alcanza **$9.975.000 COP** (`VAC = -$950.000`). Además, `TCPI` cruza a **1,12 (🔴 Rojo)**: el proyecto es financieramente inviable dentro del BAC original sin recorte de alcance o inyección de recursos.
5. **¿Qué acción voy a tomar?**  
   Reasignar a los responsables de `E1` y `E2` para trabajar contra un emulador HTTP/WebSocket local en lugar de esperar al ESP32 físico, y proponer al docente/cliente reducir el alcance de `E4` a reglas heurísticas simples.

---

### Semana 5 — Corte del 10/11/2026 (Fin Sprint 2: Sincronización + BD)

#### Tabla de Seguimiento Semanal (7.3)

| Indicador | Fórmula y Sustitución | Semana 5 | Semáforo |
| :--- | :--- | :---: | :---: |
| **BAC** *(fijo)* | $\text{BAC} = 361\text{ h} \times \$25.000/\text{h}$ | $9.025.000 | — |
| **PV** | $\% \text{ plan} \times \text{BAC} = 66,25\% \times \$9.025.000$ | $5.979.063 | — |
| **EV** | $\% \text{ real} \times \text{BAC} = 0,00\% \times \$9.025.000$ | $0 | — |
| **AC** | $\text{Costo real acumulado} = \$950.000 + \$165.000$ | $1.115.000 | — |
| **SV** | $\text{EV} - \text{PV} = \$0 - \$5.979.063$ | -$5.979.063 | 🔴 |
| **CV** | $\text{EV} - \text{AC} = \$0 - \$1.115.000$ | -$1.115.000 | 🔴 |
| **SPI** | $\text{EV} / \text{PV} = \$0 / \$5.979.063$ | 0,00 | 🔴 |
| **CPI** | $\text{EV} / \text{AC} = \$0 / \$1.115.000$ | 0,00 | 🔴 |
| **EAC** | $\text{BAC} / \text{CPI} = \$9.025.000 / 0$ \| Piso atípico: $\text{AC} + (\text{BAC} - \text{EV}) = \$1.115.000 + \$9.025.000$ | Indet. ($\infty$) \| $10.140.000 | 🔴 |
| **ETC** | $\text{EAC}_{\text{atípico}} - \text{AC} = \$10.140.000 - \$1.115.000$ | $9.025.000 | — |
| **VAC** | $\text{BAC} - \text{EAC}_{\text{atípico}} = \$9.025.000 - \$10.140.000$ | -$1.115.000 | 🔴 |
| **TCPI** | $(\text{BAC} - \text{EV}) / (\text{BAC} - \text{AC}) = \$9.025.000 / (\$9.025.000 - \$1.115.000)$ | 1,14 | 🔴 |

#### Reporte Semanal (7.5)
1. **¿Cuál es el SPI esta semana? ¿Verde, ámbar o rojo?**  
   El `SPI` es **0,00** (**🔴 Rojo**). Al cierre del Sprint 2 deberían estar terminados `E5`, `E2` y `E1` (66,25 % del proyecto).
2. **¿Cuál es el CPI esta semana? ¿Estoy gastando bien?**  
   El `CPI` es **0,00** (**🔴 Rojo**). Se han gastado $1.115.000 COP ($165.000 en hardware, $100.000 en bocetos UI y $850.000 en gestión/planeación) sin valor ganado.
3. **¿Qué causó el atraso o el sobrecosto, si los hay?**  
   Sobrecarga académica del equipo en otras asignaturas y falta de integración técnica entre el prototipo ESP32 y la aplicación web, dejando incompletos los entregables del Sprint 1 y Sprint 2.
4. **¿Cuál es el EAC? ¿Es aceptable o hay que negociar?**  
   El EAC estándar es indeterminado ($\infty$) y el piso atípico supera los diez millones (**$10.140.000 COP**, `VAC = -$1.115.000`, `TCPI = 1,14` 🔴). Es obligatorio negociar alcance y plazo.
5. **¿Qué acción voy a tomar?**  
   Convocar reunión de rescate para congelar nuevas compras/gastos no productivos, definir un Producto Mínimo Viable (MVP) reduciendo alcance de `E2` y `E3`, y solicitar formalmente reprogramación de entregas.

---

### Semana 6 — Corte del 17/11/2026 (Inicio Sprint 3: IA + Reportes)

#### Tabla de Seguimiento Semanal (7.3)

| Indicador | Fórmula y Sustitución | Semana 6 | Semáforo |
| :--- | :--- | :---: | :---: |
| **BAC** *(fijo)* | $\text{BAC} = 361\text{ h} \times \$25.000/\text{h}$ | $9.025.000 | — |
| **PV** | $\% \text{ plan} \times \text{BAC} = 77,50\% \times \$9.025.000$ | $6.994.375 | — |
| **EV** | $\% \text{ real} \times \text{BAC} = 0,00\% \times \$9.025.000$ | $0 | — |
| **AC** | $\text{Costo real acumulado} = \$1.115.000 + \$50.000$ | $1.165.000 | — |
| **SV** | $\text{EV} - \text{PV} = \$0 - \$6.994.375$ | -$6.994.375 | 🔴 |
| **CV** | $\text{EV} - \text{AC} = \$0 - \$1.165.000$ | -$1.165.000 | 🔴 |
| **SPI** | $\text{EV} / \text{PV} = \$0 / \$6.994.375$ | 0,00 | 🔴 |
| **CPI** | $\text{EV} / \text{AC} = \$0 / \$1.165.000$ | 0,00 | 🔴 |
| **EAC** | $\text{BAC} / \text{CPI} = \$9.025.000 / 0$ \| Piso atípico: $\text{AC} + (\text{BAC} - \text{EV}) = \$1.165.000 + \$9.025.000$ | Indet. ($\infty$) \| $10.190.000 | 🔴 |
| **ETC** | $\text{EAC}_{\text{atípico}} - \text{AC} = \$10.190.000 - \$1.165.000$ | $9.025.000 | — |
| **VAC** | $\text{BAC} - \text{EAC}_{\text{atípico}} = \$9.025.000 - \$10.190.000$ | -$1.165.000 | 🔴 |
| **TCPI** | $(\text{BAC} - \text{EV}) / (\text{BAC} - \text{AC}) = \$9.025.000 / (\$9.025.000 - \$1.165.000)$ | 1,15 | 🔴 |

#### Reporte Semanal (7.5)
1. **¿Cuál es el SPI esta semana? ¿Verde, ámbar o rojo?**  
   El `SPI` permanece en **0,00** (**🔴 Rojo**).
2. **¿Cuál es el CPI esta semana? ¿Estoy gastando bien?**  
   El `CPI` es **0,00** (**🔴 Rojo**). Se contuvo el gasto técnico ($0 en desarrollo), limitando el AC semanal a $50.000 COP de seguimiento administrativo, pero el déficit acumulado sigue creciendo.
3. **¿Qué causó el atraso o el sobrecosto, si los hay?**  
   Detención efectiva de la ejecución técnica del proyecto: sin telemetría almacenada (`E1`) ni circuito operativo (`E5`), no fue posible iniciar el entrenamiento o mapeo del módulo de IA (`E4`).
4. **¿Cuál es el EAC? ¿Es aceptable o hay que negociar?**  
   El EAC estándar es indeterminado ($\infty$) y el piso atípico asciende a **$10.190.000 COP** (`VAC = -$1.165.000`, `TCPI = 1,15` 🔴). Inaceptable sin cambio formal de alcance o fecha de entrega.
5. **¿Qué acción voy a tomar?**  
   Escalar oficialmente el estado crítico del proyecto, suspender desarrollo de funcionalidades secundarias (`3.2`, `3.3`) y solicitar más tiempo o redefinición de entregables mínimos para el cierre académico.

---

### Semana 7 — Corte del 24/11/2026 (Fin Sprint 3: IA + Reportes)

#### Tabla de Seguimiento Semanal (7.3)

| Indicador | Fórmula y Sustitución | Semana 7 | Semáforo |
| :--- | :--- | :---: | :---: |
| **BAC** *(fijo)* | $\text{BAC} = 361\text{ h} \times \$25.000/\text{h}$ | $9.025.000 | — |
| **PV** | $\% \text{ plan} \times \text{BAC} = 93,75\% \times \$9.025.000$ | $8.460.938 | — |
| **EV** | $\% \text{ real} \times \text{BAC} = 0,00\% \times \$9.025.000$ | $0 | — |
| **AC** | $\text{Costo real acumulado} = \$1.165.000 + \$50.000$ | $1.215.000 | — |
| **SV** | $\text{EV} - \text{PV} = \$0 - \$8.460.938$ | -$8.460.938 | 🔴 |
| **CV** | $\text{EV} - \text{AC} = \$0 - \$1.215.000$ | -$1.215.000 | 🔴 |
| **SPI** | $\text{EV} / \text{PV} = \$0 / \$8.460.938$ | 0,00 | 🔴 |
| **CPI** | $\text{EV} / \text{AC} = \$0 / \$1.215.000$ | 0,00 | 🔴 |
| **EAC** | $\text{BAC} / \text{CPI} = \$9.025.000 / 0$ \| Piso atípico: $\text{AC} + (\text{BAC} - \text{EV}) = \$1.215.000 + \$9.025.000$ | Indet. ($\infty$) \| $10.240.000 | 🔴 |
| **ETC** | $\text{EAC}_{\text{atípico}} - \text{AC} = \$10.240.000 - \$1.215.000$ | $9.025.000 | — |
| **VAC** | $\text{BAC} - \text{EAC}_{\text{atípico}} = \$9.025.000 - \$10.240.000$ | -$1.215.000 | 🔴 |
| **TCPI** | $(\text{BAC} - \text{EV}) / (\text{BAC} - \text{AC}) = \$9.025.000 / (\$9.025.000 - \$1.215.000)$ | 1,16 | 🔴 |

#### Reporte Semanal (7.5)
1. **¿Cuál es el SPI esta semana? ¿Verde, ámbar o rojo?**  
   El `SPI` es **0,00** (**🔴 Rojo**), con el 93,75 % del presupuesto planificado ya vencido en el calendario.
2. **¿Cuál es el CPI esta semana? ¿Estoy gastando bien?**  
   El `CPI` es **0,00** (**🔴 Rojo**). El gasto acumulado llega a $1.215.000 COP sin entregas aceptadas.
3. **¿Qué causó el atraso o el sobrecosto, si los hay?**  
   Incumplimiento acumulado de los Sprints 1, 2 y 3 por ausencia de horas efectivas de desarrollo e integración, manteniendo el proyecto sin código funcional desplegado ni hardware operativo.
4. **¿Cuál es el EAC? ¿Es aceptable o hay que negociar?**  
   El EAC estándar es indeterminado ($\infty$) y el piso atípico llega a **$10.240.000 COP** (`VAC = -$1.215.000`, `TCPI = 1,16` 🔴). No es aceptable; a una semana del cierre original, resulta imposible completar el 100 % del alcance.
5. **¿Qué acción voy a tomar?**  
   Solicitar formalmente prórroga del proyecto (reprogramación de línea base) o acordar una entrega reducida enfocada únicamente en documentación y seguimiento EVM transparente ante la imposibilidad de completar el prototipo en Semana 8.

---

### Semana 8 — Corte Final del 01/12/2026 (Cierre y Lanzamiento)

#### Tabla de Seguimiento Semanal (7.3)

| Indicador | Fórmula y Sustitución | Semana 8 | Semáforo |
| :--- | :--- | :---: | :---: |
| **BAC** *(fijo)* | $\text{BAC} = 361\text{ h} \times \$25.000/\text{h}$ | $9.025.000 | — |
| **PV** | $\% \text{ plan} \times \text{BAC} = 100,00\% \times \$9.025.000$ | $9.025.000 | — |
| **EV** | $\% \text{ real} \times \text{BAC} = 0,00\% \times \$9.025.000$ | $0 | — |
| **AC** | $\text{Costo real acumulado} = \$1.215.000 + \$50.000$ | $1.265.000 | — |
| **SV** | $\text{EV} - \text{PV} = \$0 - \$9.025.000$ | -$9.025.000 | 🔴 |
| **CV** | $\text{EV} - \text{AC} = \$0 - \$1.265.000$ | -$1.265.000 | 🔴 |
| **SPI** | $\text{EV} / \text{PV} = \$0 / \$9.025.000$ | 0,00 | 🔴 |
| **CPI** | $\text{EV} / \text{AC} = \$0 / \$1.265.000$ | 0,00 | 🔴 |
| **EAC** | $\text{BAC} / \text{CPI} = \$9.025.000 / 0$ \| Piso atípico: $\text{AC} + (\text{BAC} - \text{EV}) = \$1.265.000 + \$9.025.000$ | Indet. ($\infty$) \| $10.290.000 | 🔴 |
| **ETC** | $\text{EAC}_{\text{atípico}} - \text{AC} = \$10.290.000 - \$1.265.000$ | $9.025.000 | — |
| **VAC** | $\text{BAC} - \text{EAC}_{\text{atípico}} = \$9.025.000 - \$10.290.000$ | -$1.265.000 | 🔴 |
| **TCPI** | $(\text{BAC} - \text{EV}) / (\text{BAC} - \text{AC}) = \$9.025.000 / (\$9.025.000 - \$1.265.000)$ | 1,16 | 🔴 |

#### Reporte Semanal (7.5)
1. **¿Cuál es el SPI esta semana? ¿Verde, ámbar o rojo?**  
   El `SPI` cierra en **0,00** (**🔴 Rojo**). Al cumplirse el 100 % del plazo planificado (`PV = $9.025.000`), el avance validado es 0 %.
2. **¿Cuál es el CPI esta semana? ¿Estoy gastando bien?**  
   El `CPI` cierra en **0,00** (**🔴 Rojo**). Se consumieron $1.265.000 COP (14,02 % del BAC) sin entregar ningún componente terminado y aceptado.
3. **¿Qué causó el atraso o el sobrecosto, si los hay?**  
   El proyecto no ejecutó su fase técnica tras la etapa inicial de planeación y bocetos: el bloqueo inicial en `E5` (hardware ESP32), la falta de disponibilidad horaria del equipo y la ausencia de acciones correctivas tempranas mantuvieron el `EV` en $0 hasta la fecha límite de lanzamiento (01/12/2026).
4. **¿Cuál es el EAC? ¿Es aceptable o hay que negociar?**  
   El EAC estándar es indeterminado ($\infty$) y el EAC mínimo de recuperación asciende a **$10.290.000 COP** (`VAC = -$1.265.000`, +14,02 % sobre el BAC). No es aceptable bajo la línea base original; requiere obligatoriamente renegociar una nueva fecha de cierre (solicitar más tiempo) y recortar alcance para una eventual segunda fase.
5. **¿Qué acción voy a tomar?**  
   Formalizar el cierre administrativo de este ciclo reportando los resultados reales del EVM sin maquillar cifras, solicitar al patrocinador/docente una nueva línea base de cronograma y presupuesto si se decide retomar el desarrollo, y priorizar únicamente un prototipo reducido (alcance MVP: `E5` + `E2` básico) en caso de reactivación.

---

## 5. Reporte Ejecutivo Final (Cierre del Seguimiento EVM)

### 5.1. Evolución de Indicadores Semana a Semana (Sem 1 a Sem 8)

| Semana | Fecha | PV Acumulado | EV Acumulado | AC Acumulado | SV | CV | SPI | CPI | TCPI | Semáforo General |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sem 1** | 13/10/2026 | $714.479 | $0 | $300.000 | -$714.479 | -$300.000 | 0,00 | 0,00 | 1,03 | 🔴 |
| **Sem 2** | 20/10/2026 | $2.105.833 | $0 | $550.000 | -$2.105.833 | -$550.000 | 0,00 | 0,00 | 1,06 | 🔴 |
| **Sem 3** | 27/10/2026 | $3.497.188 | $0 | $750.000 | -$3.497.188 | -$750.000 | 0,00 | 0,00 | 1,09 | 🔴 |
| **Sem 4** | 03/11/2026 | $4.738.125 | $0 | $950.000 | -$4.738.125 | -$950.000 | 0,00 | 0,00 | 1,12 | 🔴 |
| **Sem 5** | 10/11/2026 | $5.979.063 | $0 | $1.115.000 | -$5.979.063 | -$1.115.000 | 0,00 | 0,00 | 1,14 | 🔴 |
| **Sem 6** | 17/11/2026 | $6.994.375 | $0 | $1.165.000 | -$6.994.375 | -$1.165.000 | 0,00 | 0,00 | 1,15 | 🔴 |
| **Sem 7** | 24/11/2026 | $8.460.938 | $0 | $1.215.000 | -$8.460.938 | -$1.215.000 | 0,00 | 0,00 | 1,16 | 🔴 |
| **Sem 8** | 01/12/2026 | $9.025.000 | $0 | $1.265.000 | -$9.025.000 | -$1.265.000 | 0,00 | 0,00 | 1,16 | 🔴 |

### 5.2. Comparación del EAC Final frente al BAC

* **BAC aprobado:** `$9.025.000 COP` (361 horas en 8 semanas).
* **EAC final por fórmula estándar (`BAC / CPI`):** **Indeterminado ($\to \infty$)** debido a que `CPI = 0,00`. Desde la perspectiva de control de costos, gastar dinero sin producir valor ganado implica que el proyecto nunca convergería hacia su terminación sin cambiar radicalmente su desempeño.
* **EAC mínimo de recuperación (`AC + (BAC − EV)`):** **`$10.290.000 COP`**. Incluso asumiendo que a partir de mañana el equipo lograra ejecutar exactamente al 100 % de la eficiencia planificada (`CPI futuro = 1,00`), el costo total del proyecto superaría el BAC en **`$1.265.000 COP` (`VAC = -$1.265.000`, equivalente a un +14,02 % de sobrecosto)** por los costos ya hundidos, y requeriría una reprogramación completa de las 361 horas técnicas pendientes (`ETC = $9.025.000 COP`).

### 5.3. Lecciones Aprendidas sobre el Seguimiento con EVM

1. **La regla 0/100 elimina el "síndrome del 90 % completado":** Trabajar bajo la regla 0/100 obligó a reportar `EV = $0` desde la Semana 1. Aunque el equipo realizó reuniones, documentación de planeación y compras de componentes, el EVM dejó en evidencia de forma objetiva que el proyecto no tenía ningún entregable funcional terminado ni aceptado.
2. **Las alertas tempranas (`SPI / CPI < 0,90`) requieren acción inmediata, no solo registro:** Desde la Semana 1 ambos índices estuvieron en rojo. Posponer las decisiones de recorte de alcance o desacoplamiento técnico durante los Sprints 1 y 2 provocó que el atraso se acumulara hasta hacer imposible la recuperación en el último tercio del calendario.
3. **Gestión de dependencias críticas en la EDT:** Vincular secuencialmente `E1`, `E2` y `E4` al cierre físico de `E5` (ESP32 y Wi-Fi) creó un cuello de botella único. En proyectos futuros se debe priorizar el desarrollo paralelo mediante interfaces simuladas (mocks) desde la Semana 1.
4. **El TCPI como termómetro de viabilidad financiera:** El ascenso progresivo del `TCPI` de `1,03` (Sem 1) a `1,16` (Sem 8) mostró matemáticamente el punto exacto (Semana 4, al cruzar 1,10) en que recuperar el presupuesto original dejó de ser realista sin renegociar alcance o presupuesto.
5. **Valor de la disciplina EVM incluso en proyectos detenidos:** Mantener el seguimiento semanal hasta la Semana 8 permitió cuantificar exactamente el costo hundido (`$1.265.000 COP`), aislar el gasto administrativo de cierre y contar con insumos reales para decidir si se cancela o se replanifica el proyecto con una nueva línea base.
