### 1. Calcula tu capacidad real

- Número de integrantes: 5
- Disponibilidad por integrante: 2 horas diarias.
- Días de trabajo por semana: 5.
- Duración del proyecto: 14 semanas.

Capacidad = 5 integrantes × 2 horas × 5 días × 14 semanas

Capacidad total = 700 horas

Por lo tanto, el equipo cuenta con una capacidad estimada de 700 horas de trabajo durante las 14 semanas del proyecto.

### 2. Estima cada paquete con Planning Poker

| Código | Paquete de trabajo | Horas estimadas |
|---|---|---:|
| 1.1 | Registro de acciones y eventos | 16 |
| 1.2 | Almacenamiento de registros | 18 |
| 2.1 | Diseño interfaz gráfica | 28 |
| 2.2 | Notificaciones maniobras contradictorias | 14 |
| 2.3 | Sincronización entre el mando y la web | 24 |
| 2.4 | Notificación giros sin direccional | 16 |
| 3.1 | Acceso a reportes de errores por estudiante | 14 |
| 3.2 | Acceso a recomendaciones de mejora | 12 |
| 3.3 | Consulta por sesión y estudiante | 18 |
| 4.1 | Mapeo y modelo de detección de errores | 25 |
| 4.2 | Registro de errores de conducción | 20 |
| 4.3 | Registro de recomendaciones de mejora | 20 |
| 5.1 | Montaje del circuito | 28 |
| 5.2 | Gestión de estados | 18 |
| 5.3 | Comunicación Wi-Fi | 16 |
| 5.4 | Pausa por pérdida de conexión | 14 |
| 6.1 | Reuniones | 12 |
| 6.2 | Documentación | 24 |
| 6.3 | Seguimiento | 14 |
| 6.4 | Pruebas finales y sustentación | 20 |
| | **Total** | **371** |

### 3. Suma y compara

| Concepto | Valor |
|---|---:|
| Número de integrantes | 5 |
| Horas diarias por integrante | 2 |
| Días de trabajo por semana | 5 |
| Horas semanales por integrante | 10 |
| Capacidad semanal del equipo | 50 horas |
| Semanas efectivas | 14 |
| **Capacidad total disponible** | **700 horas** |
| Esfuerzo estimado del proyecto | 371 horas |
| **Capacidad restante** | **329 horas** |

El esfuerzo estimado del proyecto es de 371 horas, mientras que el equipo dispone de una capacidad total de 700 horas durante las 14 semanas.

Esto significa que el proyecto cuenta con 329 horas de capacidad adicional. Por lo tanto, existe disponibilidad suficiente para desarrollar los paquetes de trabajo estimados, atender posibles dificultades técnicas y realizar ajustes durante la ejecución.

Sin embargo, esta capacidad debe distribuirse adecuadamente entre los integrantes y las actividades, teniendo en cuenta sus responsabilidades y las dependencias establecidas en la EDT.

### 4. Cuatro puntos donde duele

| Código | Paquete de trabajo | Justificación |
|---|---|---|
| 2.3 | Sincronización entre el mando y la web | Requiere integrar el control físico con la interfaz web y garantizar una comunicación adecuada entre ambos componentes. |
| 4.1 | Mapeo y modelo de detección de errores | Implica desarrollar y validar el modelo de inteligencia artificial para identificar errores de conducción. |
| 5.4 | Pausa por pérdida de conexión | Requiere controlar las interrupciones de comunicación y garantizar que la simulación pueda pausarse cuando se pierda la conexión. |
| 6.4 | Pruebas finales y sustentación | Depende de la integración y validación de los componentes del proyecto, por lo que pueden presentarse dificultades durante las pruebas. |

### 5. La reserva

Para analizar los riesgos de estimación, se seleccionaron cuatro paquetes de trabajo que presentan mayor incertidumbre técnica. Se utilizó el método PERT considerando tres escenarios: optimista (O), más probable (M) y pesimista (P).

| Código | O | M | P | Estimación PERT | Desviación estándar |
|---|---:|---:|---:|---:|---:|
| 2.3 | 18 | 24 | 36 | 25.00 | 3.00 |
| 4.1 | 20 | 25 | 40 | 26.67 | 3.33 |
| 5.4 | 10 | 14 | 24 | 15.00 | 2.33 |
| 6.4 | 15 | 20 | 30 | 20.83 | 2.50 |
| **Total** | | | | **87.50** | |

La estimación PERT conjunta de estos cuatro paquetes es de 87.50 horas.

Suponiendo que las incertidumbres de los cuatro paquetes son independientes, la desviación estándar combinada se calcula mediante la raíz cuadrada de la suma de las varianzas:

Desviación combinada = √(3² + 3.33² + 2.33² + 2.50²)

Desviación combinada ≈ 5.64 horas.

Como referencia, se puede establecer una reserva aproximada de 9.28 horas para cubrir la incertidumbre con un nivel de confianza cercano al 95 %, bajo el supuesto de independencia y una distribución aproximadamente normal.

### 6. Registra las horas reales desde el primer día

| Código | Responsable | Horas estimadas | Horas reales |
|---|---|---:|---:|
| 1.1 | Santiago | 16 | Por registrar |
| 1.2 | Joan | 18 | Por registrar |
| 2.1 | Vanessa | 28 | Por registrar |
| 2.2 | Alejandra | 14 | Por registrar |
| 2.3 | David | 24 | Por registrar |
| 4.1 | David | 25 | Por registrar |
| 5.1 | Vanessa | 28 | Por registrar |
| 6.4 | Todos | 20 | Por registrar |