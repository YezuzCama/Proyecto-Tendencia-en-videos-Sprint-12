# Proyecto-Tendencia-en-videos-Sprint-12

Trabajas como analista de vídeos publicitarios en la agencia de publicidad Sterling & Draper. Dedicas mucho tiempo a analizar tendencias de vídeos en YouTube para determinar qué contenido merece atención para la mercadotecnia.

Cada video tiene una categoría específica (entretenimiento, música, noticias y política, etc.), una región y una fecha en que se hace tendencia.

Un video puede estar en la sección de tendencias durante varios días seguidos.

Cada semana, las nuevas empleadas Melanie y Ashok te preguntan esto:

- ¿Qué categorías estaban en las tendencias de la semana pasada?
- ¿Cómo se distribuyeron en diversas regiones?
- ¿Qué categorías fueron particularmente populares en los Estados Unidos?

En tu sexta semana en el trabajo, decides que ya es momento de que el proceso sea automático. Vas a crear un dashboard para Melanie y Ashok.

Pregunta

**¿Qué pasos deben tomarse para diseñar y crear el dashboard?**

Hablar con los administradores de la base de datos y preguntar qué datos recolectan. Entonces, trabajar con los ingenieros de datos para diseñar tablar de agregación y la estructura de tubería y esperar a que la desarrollen. Después de eso, crear el dashboard. Por último, anunciarles solemnemente a Melanie y Ashok que pueden analizar los datos por su cuenta.

Necesitas crear el código del dashboard de inmediato. Debe aceptar datos brutos directamente. Sin tablas de agregación ni pipelines. Así le ahorraremos tiempo a los ingenieros de datos. Cuando el dashboard esté listo, avisa a Melanie y Ashok.

Necesitas hablar con Melanie y Ashok para saber de dónde obtener los datos y en cuáles bases almacenar la información de agregación. Tú te encargarás de diseñar los elementos del dashboard. No se necesita hablar con los administradores de la base ni con los ingenieros, ellos no saben de problemas analíticos.

Necesitas hablar con Melanie y Ashok sobre los contenidos de los dashboards, su diseño y los datos que se deben presentar. Luego, habla con los administradores de la base de datos y los ingenieros para saber de dónde y cómo se recolectan los datos necesarios y cómo se pueden transformar. No olvides preguntarles dónde almacenar las tablas de agregación. Por último, crea el pipeline y el dashboard.

¡Correcto! Primero hablamos con los gerentes sobre el borrador del dashboard y los requisitos técnicos. Luego, vamos con los administradores. El código es lo último.

**¡Tu comprensión del material es impresionante!**

Después de hablar con los administradores de la base de datos, reuniste unos requisitos técnicos:

- Objetivo de negocios: analizar el historial de tendencias de videos en YouTube
- Con qué frecuencia se usará el dashboard: al menos una vez al día
- Usuario objetivo del dashboard: gerentes de planificación de videos publicitarios
- Contenido de los datos del dashboard:
    - Tendencias pasadas de videos, ordenadas por día y categoría
    - Tendencias de videos, ordenadas por país
    - Una tabla de correspondencia entre categorías y países
- Parámetros para agrupar los datos:
    - Fecha y hora de tendencia
    - Categoría de video
    - País
- Los datos:
    - Historial de tendencias — valores absolutos ordenados por día (dos gráficos: números absolutos y proporción de porcentaje)
    - Eventos, ordenados por país — valores relativos (% de eventos)
    - La correspondencia entre las categorías y los países — valores absolutos (una tabla)
- Importancia: todos los gráficos son igualmente importantes
- Fuentes de datos para el dashboard: los ingenieros prometieron crear una tabla de agregación llamada `trending_by_time`. Esta es la estructura:
    - `record_id`: la clave primaria
    - `region`: país/región geográfica
    - `trending_date` fecha y hora
    - `category_title` categoría del video
    - `videos_count` número de videos en la sección de tendencias
- La tabla está en la base de datos `youtube`, que se creó especialmente para tus necesidades.
- Intervalo de actualización de los datos: una vez cada 24 horas, a la media noche UTC
- Gráficos, controles de dashboard y su orden:

![image](https://practicum-content.s3.us-west-1.amazonaws.com/resources/moved_11.5.2ES_1655899599.png)

.

# **Parte 2. Crear el dashboard**

Vamos a echarle otro vistazo al borrador:

![image](https://practicum-content.s3.us-west-1.amazonaws.com/resources/moved_11.5.3ES_1655899618.png)

El filtro de fecha y hora y el de país debería modificar todos los gráficos del dashboard. Fíjate que los gráficos de historial de interacción "Historial de tendencias" e "Historial de tendencias, %" deben tener fecha y hora en el eje X.
"Historial de tendencias" debería tener el número de videos en la sección de tendencias (el campo `videos_count`) en el eje Y y el otro gráfico debería tener el porcentaje ahí.
