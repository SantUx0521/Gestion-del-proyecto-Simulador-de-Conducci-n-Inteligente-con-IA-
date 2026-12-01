# Plan de Gestión de Riesgos — Simulador de Conducción Inteligente con IA

## 1. Identificación y Enunciado de Riesgos

### Pasada 1: Revisión por paquetes de la EDT
Partiendo del registro base identificado por el equipo en los 20 paquetes de la EDT (`1.1` a `6.4`), se consolidan los riesgos verificables del proyecto:

* **R-01 (Paquete 1.1):** Contar con una mala señal desde el mando y que la presión de los botones no se capture o sincronice con su marca de tiempo exacta.
* **R-02 (Paquete 1.2):** Pérdida o corrupción del archivo JSON de telemetría al intentar guardarlo en la base de datos por fallos de red.
* **R-03 (Paquete 2.1):** Fallos de red o sobrecarga visual en HTML5/Canvas que perjudiquen el despliegue fluido de la interfaz (< 100 ms).
* **R-04 (Paquete 2.2):** Activación de la alerta roja de maniobras contradictorias (Freno + Acelerador) en un momento en el que no corresponde.
* **R-05 (Paquete 2.3):** Problemas de transmisión entre el mando físico y la web que impidan responder en menos de 100 ms.
* **R-06 (Paquete 2.4):** Despliegue de alerta de giro sin direccional sin que el usuario haya cometido la falta (desfase en el umbral de 1 segundo previo).
* **R-07 (Paquete 3.1 y 3.3):** Fallos de red al guardar sesiones o errores de software en filtros que muestren reportes de faltas o resúmenes históricos incompletos/equivocados.
* **R-08 (Paquete 3.2 y 4.3):** Cruce de datos en la asignación de sugerencias que entregue consejos repetitivos, poco encaminados o no útiles para el estudiante.
* **R-09 (Paquete 4.1):** Clasificación errónea de maniobras normales como infracciones por parte de la IA, incumpliendo la meta del ≥ 96 % de precisión.
* **R-10 (Paquete 4.2):** Demora superior a 2 segundos al guardar el conteo final de errores o fallo en la base de datos al cerrar la práctica.
* **R-11 (Paquete 5.1):** Falso contacto de cables o botones en la protoboard, o daño de un pin del ESP32 por mala conexión física.
* **R-12 (Paquete 5.2):** Rebote mecánico de los pulsadores que genere dobles clics por error o bloqueo del mando al presionar combinaciones de botones.
* **R-13 (Paquete 5.3):** Red Wi-Fi inestable o con bloqueos que haga que el ESP32 tarde en conectarse y meta retraso en el envío de datos.
* **R-14 (Paquete 5.4):** Demora mayor a 2 segundos en detectar la caída de red o reinicio de la simulación al reconectar borrando el progreso acumulado.
* **R-15 (Paquete 6.1):** Cruce de horarios académicos entre los integrantes que obligue a aplazar las reuniones semanales o las asesorías con el director.
* **R-16 (Paquete 6.2 y 6.3):** Contratiempos no avisados a tiempo en el tablero y entregas documentales de último momento desactualizadas frente al prototipo.
* **R-17 (Paquete 6.4):** Fallo de conexión Wi-Fi o desconexión de algún cable del circuito durante la sustentación en vivo, o incumplimiento del tiempo por falta de ensayo.

### Pasada 2: Supuestos del Acta de Constitución convertidos en riesgos
Tomando los supuestos explícitos definidos en el `Acta-de-constitución.md` y el `Plan-de-calidad.md`, se convierten en riesgos accionables:

* **Supuesto 1:** *El ESP32 contará con conexión Wi-Fi estable para transmitir las acciones al sistema.* $\rightarrow$ **Convertido en R-13.**
* **Supuesto 2:** *Los seis botones montados en protoboard permitirán representar adecuadamente las acciones básicas sin fallos físicos.* $\rightarrow$ **Convertido en R-11.**
* **Supuesto 3:** *El usuario contará con un computador y navegador web compatible para visualizar la simulación sin fallos de red.* $\rightarrow$ **Convertido en R-03.**
* **Supuesto 4:** *Las reglas y eventos para determinar los errores de conducción (frenada brusca, direccional, STOP) estarán definidas con precisión desde el inicio.* $\rightarrow$ **Convertido en R-18.**
* **Supuesto 5:** *El equipo contará con disponibilidad constante de tiempo para cumplir los entregables en ruta crítica.* $\rightarrow$ **Convertido en R-15.**

*(Miedos descartados: Se descartaron preocupaciones generales sin causa verificable dentro del alcance del proyecto, como "que se corte el fluido eléctrico en toda la ciudad" o "que al cliente no le guste la paleta de colores de la carretera").*

---

## 2. Enunciado Formal de Riesgos y Cobertura de Categorías

Todos los riesgos están redactados bajo la estructura obligatoria de tres partes (**Debido a** [causa verificable], **podría ocurrir** [evento incierto], **lo que provocaría** [efecto sobre el proyecto]) y cubren las cinco categorías exigidas (**Técnico, Externo, Personas, Proceso y Requisitos**):

| ID | Paquete | Categoría | Enunciado del Riesgo (*Debido a... podría ocurrir... lo que provocaría...*) |
| :--- | :---: | :---: | :--- |
| **R-01** | 1.1 | Técnico | **Debido a** interferencias en la señal de envío desde el ESP32, **podría ocurrir** una desincronización al capturar las pulsaciones de los botones, **lo que provocaría** perder eventos o marcas de tiempo de la sesión. |
| **R-02** | 1.2 | Técnico | **Debido a** fallos de red al finalizar la simulación, **podría ocurrir** un error de escritura en el servidor, **lo que provocaría** que el archivo JSON de telemetría no se guarde o quede corrupto en la base de datos. |
| **R-03** | 2.1 | Técnico | **Debido a** fallos de red o sobrecarga en el renderizado HTML5/Canvas, **podría ocurrir** una caída en la velocidad de despliegue visual, **lo que provocaría** superar el umbral máximo de respuesta de 100 ms. |
| **R-04** | 2.2 | Técnico | **Debido a** una lectura simultánea mal filtrada entre freno y acelerador, **podría ocurrir** una activación errónea de la validación, **lo que provocaría** desplegar alertas rojas de maniobras contradictorias sin necesidad. |
| **R-05** | 2.3 | Técnico | **Debido a** problemas en la transmisión de señales entre el mando físico y la aplicación web, **podría ocurrir** un desfase en la comunicación, **lo que provocaría** que la animación del vehículo responda por encima de los 100 ms. |
| **R-06** | 2.4 | Técnico | **Debido a** un desfase en la medición del segundo previo de activación de la direccional, **podría ocurrir** una evaluación incorrecta del giro, **lo que provocaría** mostrar avisos de infracción injustificados al estudiante. |
| **R-07** | 3.1 / 3.3 | Técnico | **Debido a** fallos de red al cerrar prácticas o errores en las consultas por estudiante/fecha, **podría ocurrir** un registro incompleto o cruce de datos, **lo que provocaría** mostrar reportes históricos erróneos al instructor. |
| **R-08** | 3.2 / 4.3 | Técnico | **Debido a** un mapeo rígido o cruce de datos entre faltas y sugerencias en la base de datos, **podría ocurrir** una selección inadecuada de consejos, **lo que provocaría** mostrar recomendaciones repetitivas o poco útiles al estudiante. |
| **R-09** | 4.1 | Técnico | **Debido a** ruido en los datos de telemetría capturados, **podría ocurrir** que el modelo de IA clasifique una maniobra normal como infracción, **lo que provocaría** incumplir la meta del $\ge 96\%$ de precisión. |
| **R-10** | 4.2 | Técnico | **Debido a** un volumen alto de eventos o fallos de conexión con la base de datos, **podría ocurrir** un retraso en el procesamiento final, **lo que provocaría** superar el límite de 2 segundos o no registrar el conteo de fallas. |
| **R-11** | 5.1 | Técnico | **Debido a** que el circuito está armado con cables en una protoboard sin soldadura, **podría ocurrir** que algún botón o cable haga falso contacto, **lo que provocaría** interrupciones en el control o dañar un pin del ESP32. |
| **R-12** | 5.2 | Técnico | **Debido a** el rebote mecánico de los 6 pulsadores físicos, **podría ocurrir** que el firmware registre dobles clics o se bloquee con teclas simultáneas, **lo que provocaría** enviar señales erróneas a la simulación. |
| **R-13** | 5.3 | Externo | **Debido a** una red Wi-Fi inestable o con bloqueos institucionales, **podría ocurrir** que el ESP32 tarde en conectarse o pierda paquetes, **lo que provocaría** retrasos continuos en el envío de datos hacia la web. |
| **R-14** | 5.4 | Técnico | **Debido a** tiempos de espera mal calibrados ante desconexiones Wi-Fi, **podría ocurrir** que el sistema tarde más de 2 segundos en pausar o reinicie la sesión al volver la red, **lo que provocaría** perder el avance del estudiante. |
| **R-15** | 6.1 | Personas | **Debido a** cruces de horarios académicos entre los 5 integrantes del grupo, **podría ocurrir** el aplazamiento de las reuniones semanales o asesorías con el director, **lo que provocaría** retrasos en decisiones de integración. |
| **R-16** | 6.2 / 6.3 | Proceso | **Debido a** contratiempos en tareas críticas no reportados a tiempo en el tablero semanal, **podría ocurrir** un cuello de botella en paquetes dependientes, **lo que provocaría** entregas documentales de último momento desactualizadas frente al prototipo. |
| **R-17** | 6.4 | Externo | **Debido a** fallos de la red Wi-Fi del salón o desconexión de cables durante el traslado, **podría ocurrir** que el prototipo falle en vivo o falte ensayo de tiempos, **lo que provocaría** afectar la sustentación final. |
| **R-18** | 4.1 / 2.4 | Requisitos | **Debido a** ambigüedad inicial en los umbrales exactos de cada infracción (frenada brusca, direccional previa, STOP), **podría ocurrir** una interpretación distinta entre el equipo de web y el de IA, **lo que provocaría** retrabajo al corregir reglas de detección. |

---

## 3. Análisis Cualitativo y Matriz de Severidad

*Escala de Probabilidad e Impacto: **1** (Muy Bajo) a **5** (Muy Alto). **Severidad** = $\text{Probabilidad} \times \text{Impacto}$.*
* **Zona Roja (15 – 25):** Crítico (Mitigación obligatoria y cuantificación).
* **Zona Ámbar (8 – 14):** Moderado (Monitoreo y disparador definido).
* **Zona Verde (1 – 7):** Bajo (Aceptar dentro de reserva de contingencia).

| ID | Riesgo (Resumen) | Categoría | Prob. (1-5) | Imp. (1-5) | Impacto Estimado (Horas) | Severidad ($P \times I$) | Zona |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **R-13** | Red Wi-Fi inestable o con bloqueos para el ESP32 | Externo | 4 | 5 | 16 h *(paquete 5.3)* | **20** | 🔴 Roja |
| **R-11** | Falsos contactos en protoboard o daño de pin ESP32 | Técnico | 4 | 4 | 14 h *(50 % paquete 5.1)* | **16** | 🔴 Roja |
| **R-09** | Baja precisión de IA ($< 96\%$) por ruido en telemetría | Técnico | 3 | 5 | 15 h *(60 % paquete 4.1)* | **15** | 🔴 Roja |
| **R-05** | Retraso $> 100\text{ ms}$ en sincronización mando-web | Técnico | 3 | 5 | 12 h *(50 % paquete 2.3)* | **15** | 🔴 Roja |
| **R-12** | Rebote de pulsadores (dobles clics) o bloqueo simultáneo | Técnico | 4 | 3 | 6 h *(paquete 5.2)* | **12** | 🟡 Ámbar |
| **R-14** | Demora $> 2\text{ s}$ en pausa o reinicio de sesión por caída Wi-Fi | Técnico | 3 | 4 | 8 h *(paquete 5.4)* | **12** | 🟡 Ámbar |
| **R-15** | Cruce de horarios y aplazamiento de reuniones/asesorías | Personas | 3 | 4 | 10 h *(gestión/integración)* | **12** | 🟡 Ámbar |
| **R-18** | Ambigüedad en umbrales de infracciones (Web vs. IA) | Requisitos | 3 | 4 | 8 h *(ajuste reglas 4.1/2.4)* | **12** | 🟡 Ámbar |
| **R-17** | Fallo de Wi-Fi/cables o incumplimiento de tiempo en sustentación | Externo | 2 | 5 | N/A *(Evaluación final 6.4)* | **10** | 🟡 Ámbar |
| **R-16** | Atrasos sin aviso en tablero y desfase en documentación | Proceso | 3 | 3 | 8 h *(paquetes 6.2/6.3)* | **9** | 🟡 Ámbar |
| **R-06** | Falsos positivos en alertas de giros sin direccional | Técnico | 3 | 3 | 6 h *(paquete 2.4)* | **9** | 🟡 Ámbar |
| **R-02** | Pérdida o corrupción de JSON en base de datos por fallos de red | Técnico | 2 | 4 | 8 h *(paquete 1.2)* | **8** | 🟡 Ámbar |
| **R-01** | Desincronización de pulsaciones por mala señal | Técnico | 2 | 3 | 5 h *(paquete 1.1)* | **6** | 🟢 Verde |
| **R-04** | Activación innecesaria de alerta de maniobras contradictorias | Técnico | 2 | 3 | 4 h *(paquete 2.2)* | **6** | 🟢 Verde |
| **R-10** | Demora $> 2\text{ s}$ o fallo al guardar conteo final de errores | Técnico | 2 | 3 | 4 h *(paquete 4.2)* | **6** | 🟢 Verde |
| **R-03** | Fallos de red que afecten el despliegue fluido de la interfaz | Técnico | 2 | 2 | 4 h *(paquete 2.1)* | **4** | 🟢 Verde |
| **R-07** | Reportes o resúmenes históricos incompletos por fallos de red/bugs | Técnico | 1 | 4 | 4 h *(paquetes 3.1/3.3)* | **4** | 🟢 Verde |
| **R-08** | Consejos repetitivos o poco útiles para el estudiante | Técnico | 2 | 2 | 3 h *(paquetes 3.2/4.3)* | **4** | 🟢 Verde |

### Matriz de Calor (Probabilidad vs. Impacto)

| Probabilidad \ Impacto | 1 (Muy Bajo) | 2 (Bajo) | 3 (Medio) | 4 (Alto) | 5 (Muy Alto) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **5 (Muy Alta)** | | | | | |
| **4 (Alta)** | | | 🟡 R-12 (12) | 🔴 **R-11 (16)** | 🔴 **R-13 (20)** |
| **3 (Media)** | | | 🟡 R-16 (9), R-06 (9) | 🟡 R-14 (12), R-15 (12), R-18 (12) | 🔴 **R-09 (15), R-05 (15)** |
| **2 (Baja)** | | 🟢 R-03 (4), R-08 (4) | 🟢 R-01 (6), R-04 (6), R-10 (6) | 🟡 R-02 (8) | 🟡 R-17 (10) |
| **1 (Muy Baja)** | | | | 🟢 R-07 (4) | |

---

## 4. Cuantificación de Riesgos Críticos y Reserva de Contingencia

*Base financiera: Tarifa horaria del equipo definida en `EVM.md` = **$25.000 COP/hora**.*
*Fórmula: **Costo Esperado (EMV)** = $\text{Probabilidad (\%)} \times \text{Costo del Impacto}$.*

### Cuantificación de Riesgos Críticos (Zona Roja)

| ID | Riesgo Crítico | Escenario SIN Mitigación | Costo Esperado SIN Mitigación | Acción y Costo de Mitigación | Escenario CON Mitigación | Costo Esperado CON Mitigación | Decisión Justificada con Números |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: | :--- |
| **R-13** | Red Wi-Fi inestable o bloqueada (ESP32) | Prob: 70 %<br>Imp: 16 h ($400.000) | **$280.000 COP** | Configurar red Wi-Fi dedicada para el prototipo y rutina de reconexión (3 h = $75.000) | Prob: 15 %<br>Imp: 4 h ($100.000) | **$15.000 COP**<br>*(Total con mitig.: $90.000)* | **Mitigar.** Reduce la exposición financiera en **$190.000 COP** frente a asumir el riesgo sin control. |
| **R-11** | Falsos contactos en protoboard / daño pin | Prob: 65 %<br>Imp: 14 h + ESP32 ($390.000) | **$253.500 COP** | Asegurar cables y 6 botones en protoboard y contar con ESP32 de respaldo (3 h + repuesto = $115.000) | Prob: 15 %<br>Imp: 3 h ($75.000) | **$11.250 COP**<br>*(Total con mitig.: $126.250)* | **Mitigar.** Genera un ahorro neto esperado de **$127.250 COP** y protege el inicio de la ruta crítica (`5.1`). |
| **R-09** | Precisión de IA $< 96\%$ por ruido en datos | Prob: 50 %<br>Imp: 15 h ($375.000) | **$187.500 COP** | Calibrar el modelo con sesión guionizada de 25 eventos conocidos antes de integrar (4 h = $100.000) | Prob: 15 %<br>Imp: 4 h ($100.000) | **$15.000 COP**<br>*(Total con mitig.: $115.000)* | **Mitigar.** Evita retrabajo en la ruta crítica (`4.1`) y ahorra **$72.500 COP** esperados. |
| **R-05** | Retraso $> 100\text{ ms}$ entre mando y web | Prob: 50 %<br>Imp: 12 h ($300.000) | **$150.000 COP** | Optimizar el formato de paquetes enviados entre ESP32 y web (3 h = $75.000) | Prob: 10 %<br>Imp: 3 h ($75.000) | **$7.500 COP**<br>*(Total con mitig.: $82.500)* | **Mitigar.** Reduce el costo esperado total en **$67.500 COP** y asegura el umbral de calidad de tiempo de respuesta. |

### Cálculo de la Reserva de Contingencia (Riesgos Aceptados — Zona Verde)

La reserva de contingencia se calcula sumando los costos esperados ($\text{Probabilidad \%} \times \text{Costo del Impacto}$) de los 6 riesgos de **Zona Verde** cuya estrategia es **Aceptar**:

| ID | Riesgo Aceptado (Zona Verde) | Probabilidad (%) | Impacto (Horas / Valor) | Costo Esperado (EMV) |
| :--- | :--- | :---: | :---: | :---: |
| **R-01** | Desincronización de pulsaciones por mala señal | 20 % | 5 h ($125.000) | **$25.000 COP** |
| **R-04** | Activación innecesaria de alerta de maniobras contradictorias | 20 % | 4 h ($100.000) | **$20.000 COP** |
| **R-10** | Demora $> 2\text{ s}$ o fallo al guardar conteo final de errores | 20 % | 4 h ($100.000) | **$20.000 COP** |
| **R-03** | Fallos de red que afecten el despliegue fluido de la interfaz | 15 % | 4 h ($100.000) | **$15.000 COP** |
| **R-08** | Consejos repetitivos o poco útiles para el estudiante | 15 % | 3 h ($75.000) | **$11.250 COP** |
| **R-07** | Reportes o resúmenes históricos incompletos por fallos de red/bugs | 10 % | 4 h ($100.000) | **$10.000 COP** |
| **TOTAL** | **Reserva de Contingencia** | — | **4,05 horas** | **$101.250 COP** |

> **Conclusión financiera:** Se establece una **Reserva de Contingencia de $101.250 COP** (equivalente a **4,05 horas** de esfuerzo de respaldo a $25.000 COP/h) derivada de los riesgos aceptados en zona verde.

---

## 5. Plan de Respuesta a Riesgos

Los responsables asignados corresponden exactamente a los roles ejecutores (`R` en la matriz `RACI.md` y cédulas de la `OBS.md`):

### Riesgos Críticos (Zona Roja — Obligatorio)

| ID | Estrategia | Acción Concreta | Responsable | Disparador (*Trigger*) |
| :--- | :---: | :--- | :---: | :--- |
| **R-13** | **Mitigar** | Configurar el ESP32 en una red Wi-Fi dedicada para el prototipo e implementar reconexión automática en el firmware. | **Alejandra Osorio** *(R en 5.3)* | El ESP32 tarda más de 5 segundos en conectar o pierde paquetes consecutivos durante las pruebas de red. |
| **R-11** | **Mitigar** | Fijar firmemente los 6 botones y cables en la protoboard verificando continuidad por pin y mantener un ESP32 de respaldo. | **Vanessa Durán** *(R en 5.1)* | Se detecta falso contacto o intermitencia en alguno de los 6 botones al manipular el mando físico. |
| **R-09** | **Mitigar** | Calibrar las reglas/modelo de IA ejecutando la sesión guionizada de 25 eventos conocidos (5 por categoría) del Plan de Calidad antes de cerrar el sprint. | **Jose David Mármol** *(R en 4.1)* | En las pruebas automatizadas del módulo `4.1`, la precisión de detección cae por debajo del 96 %. |
| **R-05** | **Mitigar** | Optimizar las tramas de envío entre el ESP32 y la interfaz web midiendo marcas de tiempo en 100 pulsaciones de prueba. | **Jose David Mármol** *(R en 2.3)* | La latencia medida entre la pulsación física y la respuesta visual en Canvas supera los 100 ms. |

### Riesgos Moderados (Zona Ámbar — Disparador y Plan de Control)

| ID | Estrategia | Acción Concreta | Responsable | Disparador (*Trigger*) |
| :--- | :---: | :--- | :---: | :--- |
| **R-12** | **Mitigar** | Programar el control de estados y filtro antirrebote en el ESP32 validando pulsaciones individuales y combinaciones simultáneas. | **Joan Villamil** *(R en 5.2)* | Al presionar un botón una sola vez se registran dobles clics o señales erróneas en las pruebas del mando. |
| **R-14** | **Mitigar** | Implementar validación periódica de enlace entre el ESP32 y la web para congelar la simulación en menos de 2 s sin borrar el JSON acumulado. | **Jose David Mármol** *(R en 5.4)* | Al desconectar el Wi-Fi por más de 2 s en pruebas, la simulación no se pausa o reinicia los datos en cero. |
| **R-15** | **Mitigar** | Fijar horarios semanales de reunión con agenda previa y redistribuir cargas en el tablero cuando existan cruces académicos. | **Alejandra Osorio** *(R en 6.1)* | Un integrante reporta cruce de horario que impide asistir a la sesión semanal o a la asesoría con el director. |
| **R-18** | **Mitigar** | Documentar los umbrales exactos de cada infracción (frenada brusca, direccional 1 s previo, STOP) antes de integrar los módulos `2.4` y `4.1`. | **Jose David Mármol / Alejandra Osorio** *(R en 4.1 y 2.4)* | Se detecta discrepancia entre las infracciones alertadas en vivo en la web y las categorizadas por la IA al cierre. |
| **R-17** | **Mitigar / Contingencia** | Ejecutar el plan de pruebas funcionales extremo a extremo (Hardware–Web–IA) y realizar un ensayo cronometrado previo a la fecha de entrega. | **Santiago Useche** *(A en 6.4, PM)* | Faltan 3 días para la sustentación (`6.4`) y aún no se ha completado una prueba integrada exitosa dentro del tiempo límite. |
| **R-16** | **Mitigar** | Actualizar semanalmente el tablero de seguimiento y revisar la documentación cada vez que se cierre un paquete de la ruta crítica. | **Santiago Useche / Alejandra Osorio** *(R en 6.2 y 6.3)* | Una tarea crítica presenta más de 3 días de retraso en el tablero sin actualización de estado o documentación. |
| **R-06** | **Mitigar** | Validar mediante marcas de tiempo que la direccional correspondiente haya estado activa al menos 1 segundo previo al giro. | **Alejandra Osorio** *(R en 2.4)* | El sistema despliega alerta de giro sin direccional aun cuando el usuario activó la direccional 1 segundo antes. |
| **R-02** | **Mitigar** | Ejecutar pruebas de lectura/escritura y verificación de integridad del archivo JSON asociado al ID de estudiante antes de cerrar la sesión. | **Joan Villamil** *(R en 1.2)* | Se detecta corrupción de datos o fallo de escritura en la base de datos al finalizar una simulación de prueba.


