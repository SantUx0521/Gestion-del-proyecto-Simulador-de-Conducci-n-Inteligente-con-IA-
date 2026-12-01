  
**Gestión de Riesgos** 

| Nombre | Riesgo |
| ----- | ----- |
| 1.1 Registro de acciones y eventos | Contar con una mala señal y que la presión de los botones no se sincronice correctamente |
| 1.2 Almacenamiento de registros | Los datos pueden no guardarse en la base de datos o quedar corruptos por fallos de red |
| 2.1 Interfaz grafica | Los fallos de red pueden perjudicar negativamente el despliegue de la interfaz |
| 2.2 Notificaciones maniobras contradictorias | Puede triggerearse en un momento en el que realmente no se necesita. |
| 2.3 Sincronización entre el mando y la web  | Podría darse el caso en el que el mando tenga algún problema para transmitir la señal |
| 2.4 Notificación giros sin direccional | Se puede desplegar sin que el usuario haya realmente cometido la falta |
| 3.1 Acceso a reportes de errores por estudiante  | En caso de que hayan faltas por algún bug en el software, puede mostrar que un estudiante tiene una falla que no cometió |
| 3.2 Acceso a recomendaciones de mejora  | Los consejos pueden no estar lo suficientemente encaminados y pueden no resultar útil para el estudiante |
| 3.3 Consulta por sesión y estudiante | Puede que por fallos en la red durante alguna sesión ésta no se guarde correctamente y el resumen quede incompleto |
| 4.1 Mapeo de categorías de error  | La IA puede clasificar mal una maniobra normal como si fuera una infracción, haciendo que no se cumpla la precisión esperada.  |
| 4.2 Registro de errores de conducción  | Puede que el sistema se demore más de lo esperado al guardar los datos o que por un fallo en la base de datos no se registre el conteo final de la sesión.  |
| 4.3 Registro de recomendaciones de mejora  | El sistema puede cruzar mal los datos y terminar guardando consejos repetitivos o que no corresponden a los errores reales que cometió el estudiante.  |
| 5.1 Montaje del circuito  | Al estar armado en una protoboard, algún cable o botón puede quedar flojo y hacer falso contacto, o se puede llegar a dañar un pin del ESP32 por una mala conexión.  |
| 5.2 Gestión de estados  | Puede darse el caso de que el rebote de los pulsadores haga que se marquen dobles clics por error, o que el mando se bloquee al presionar varios botones al mismo tiempo.  |
| 5.3 Comunicación wifi  | Contar con una red inestable o con bloqueos que haga que el ESP32 tarde en conectarse y meta retraso en el envío de los datos hacia la web.  |
| 5.4 Pausa por pérdida de conexión  | Puede que el sistema tarde más de los 2 segundos en detectar la caída de la red, o que al volver la conexión la simulación se reinicie y se pierda el progreso.  |
| 6.1 Reuniones  | Puede suceder que haya cruce en los horarios de los integrantes del grupo y se terminen aplazando las reuniones semanales o las asesorías con el director.  |
| 6.2 Documentación | Retrasos en los documentos y entrega de último momento, por lo que la información escrita puede no coincidir exactamente con lo que se terminó desarrollando en el prototipo.  |
| 6.3 Seguimiento | Contratiempos de un integrante en una tarea crítica sin aviso a tiempo en el tablero, generando cuellos de botella en el avance de los demás.  |
| 6.4 Sustentación | Fallo en la conexión Wi-Fi o de algún cable del circuito durante la demostración en vivo, o falta de ensayo e incumplir con el límite de tiempo. |

