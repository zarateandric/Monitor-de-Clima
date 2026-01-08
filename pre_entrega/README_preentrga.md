\# Documentación de Pre-entrega: Monitor de Clima para Logística

\*\*1. Nombre del Caso\*\*: Sistema de Alertas Meteorológicas para Equipos de Campo.

\*\*2. Trigger\*\*: El flujo se activa mediante un Schedule Trigger. Está configurado para ejecutarse automáticamente cada día al mediodía, permitiendo que el equipo reciba las instrucciones de seguridad cuando estos tengan que salir a campo.

\*\*3. Descripción de los Nodos\*\*

- Schedule Trigger: Inicia el proceso de manera automatizada en horarios predefinidos, eliminando la necesidad de intervención manual.
- Date & Time: Captura la fecha del sistema y la formatea (DD/MM/YYYY). Esto asegura que el mensaje sea dinámico y el usuario sepa que la información es del día de hoy.
- HTTP Request: Realiza una llamada GET a la API de Open-Meteo. Obtiene parámetros climáticos (temperatura y velocidad del viento) sin requerir tokens, optimizando la velocidad de respuesta.
- Edit Fields: Extrae los valores específicos del JSON de la API y los renombra a variables simples como temperatura.
- Switch: Clasifica la temperatura en tres rutas lógicas (Frío, Templado, Calor) para segmentar las recomendaciones de seguridad.
- Edit Fields (Mensajes): Define el cuerpo del texto personalizado para cada escenario.
- Telegram Node: Actúa como el canal de salida, entregando la notificación final de forma instantánea al chat del supervisor.

\*\*4. Lógica Condicional\*\*

El nodo Switch evalúa la variable numérica de temperatura. Se eligió este nodo en lugar de un IF simple porque permite evaluar más condiciones de manera sencilla.

\*\*5. Configuración de la Notificación\*\*

La notificación se configuró mediante la plataforma Telegram:

1. `	`Se creó un bot a través de @BotFather para obtener un API Token.
1. `	`Se identificó el Chat ID del receptor mediante el bot @userinfobot.
1. `	`En n8n, se vincularon estas credenciales para permitir que el flujo envíe mensajes de forma autónoma.

\*\*6. Buenas Prácticas Aplicadas\*\*

- Seguridad: Uso estricto del Gestor de Credenciales de n8n. No hay tokens ni IDs expuestos directamente en el JSON del flujo.
- Logs y Visibilidad: El flujo está diseñado para que cada ejecución sea rastreable en el historial de n8n.
- Idempotencia: El sistema es seguro de re-ejecutar. Si el flujo se dispara dos veces por error, simplemente actualiza la información sin causar fallos en la lógica ni conflictos de datos.
