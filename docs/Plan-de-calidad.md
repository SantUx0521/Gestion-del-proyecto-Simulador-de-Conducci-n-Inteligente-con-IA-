# Plan de calidad del proyecto

## 1. Atributos de calidad con umbral

| Atributo | Qué esperan los interesados | Umbral verificable | Cómo se verifica | Tareas (responsable) |
|---|---|---|---|---|
| **Precisión de la detección** | El instructor quiere una evaluación objetiva, sin discusión sobre si el estudiante "exageró" (acta: puntos de dolor) | ≥ 96 % de eventos anómalos identificados y bien categorizados, y 0 falsos positivos críticos | Sesión guionizada de 25 eventos conocidos (5 por categoría: frenada brusca, pedales simultáneos, direccional omitida, colisión, STOP) y conteo de aciertos | 4.1 (David), 4.2 (Santiago), 2.4 (Alejandra) |
| **Tiempo de respuesta** | El estudiante entiende la relación causa-efecto al ver que el carro reacciona al presionar el botón | ≤ 100 ms entre la pulsación y la animación o alerta (2.1, 2.2, 2.3); direccional validada con 1 s previo | Marca de tiempo en el ESP32 y en la pantalla, 100 pulsaciones; se mide el 95 % de los casos | 2.1 (Vanessa), 2.2 (Alejandra), 2.3 (David) |
| **Integridad y continuidad de datos** | El director y el instructor exigen que una caída de wifi no pierda la sesión (restricción explícita del acta) | Pausa automática si la red cae más de 2 s; 0 registros perdidos o modificados en 10 desconexiones; reanuda en el punto exacto; errores guardados en < 2 s tras terminar | Apagar el wifi a propósito y comparar el JSON antes y después; pruebas de lectura/escritura | 5.4 (David), 1.1 (Santiago), 1.2 (Joan), 4.2 (Santiago) |
| **Usabilidad de los reportes** | El instructor consulta el avance de un alumno sin ayuda y el estudiante entiende qué corregir | Reporte de un estudiante en ≤ 3 clics y ≤ 30 s, logrado por 4 de 5 usuarios de prueba sin instrucciones; 100 % de los tipos de falta con al menos una recomendación | Prueba con 5 usuarios de prueba y cronómetro; revisión del contenido por el PO | 3.1 (Santiago), 3.2 (Alejandra), 3.3 (Joan), 4.3 (Alejandra) |

## 2. Definición de terminado

Una tarea está terminada solo si cumple estas cinco condiciones:

1. Cumple el **criterio de aceptación** escrito para esa tarea en el diccionario de la EDT.
2. Otro integrante la **revisó y aprobó** (código, circuito o diseño), distinto de quien la realizó (R en la RACI).
3. Las **pruebas pasan**, y si toca hardware, se probó en el circuito real con los 6 botones.
4. Está **integrada en la rama principal** sin romper lo anterior y **documentada**.
5. Cumple el **umbral** del atributo de calidad que le corresponde y **Joan (PO) la acepta**.

## 3. Prácticas elegidas

- **Revisión por pares cruzada.** Quien hace una tarea no la revisa. Se propone que revise alguien marcado como C en la RACI, por ejemplo David o Alejandra en las tareas de Santiago (1.1, 3.1, 4.2). Es barata y atrapa errores antes de que lleguen a la ruta crítica.
- **Pruebas automatizadas de las reglas de detección.** Cada regla de 4.1, 2.2 y 2.4 queda con casos de prueba sobre JSON de telemetría guionizados, que se ejecutan en cada cambio. Así se verifica el umbral del 96 % sin repetir pruebas a mano.

Se deja fuera la integración continua completa y la programación en pareja, porque con cinco personas y tareas de hardware es mejor cumplir dos prácticas que abandonar cuatro.

## 4. Métricas (10 minutos por semana, dentro de la reunión de seguimiento 6.1/6.3)

| Métrica | Quién la registra | Frecuencia | Meta / alerta |
|---|---|---|---|
| **Defectos abiertos por severidad** | Alejandra (Scrum Master) | Semanal | 0 críticos abiertos; alerta si hay más de 5 abiertos |
| **% de tareas cerradas que cumplen la definición de terminado** | Joan (PO, quien acepta) | Semanal | 100 %; alerta si alguna tarea se reabre |
| **Umbrales cumplidos** (de los 4, cuántos pasan en la última prueba) | David (por la IA y la latencia) | Semanal desde el día 31 | 4/4 antes del día 69; alerta si baja respecto a la semana anterior |

Si una métrica entra en alerta en una tarea crítica, se trata primero en la reunión, antes de planear trabajo nuevo.
