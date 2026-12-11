# Seguimiento de la evaluación de desempeño y sondeos 2027

El tablero tiene cinco secciones que se cambian con el selector del encabezado (o con Alt+1 a Alt+5), con una transición animada:

- **Evaluación de desempeño** (lo que se describe abajo).
- **SST**: resultados del sondeo de formación en Seguridad y Salud en el Trabajo 2027 (listas SST_Personas y SST_Respuestas). Muestra el avance por persona y área, las categorías de riesgo con sus riesgos específicos, los temas pedidos, un podio de prioridades, los colaboradores por área, un mapa de días y jornadas y las observaciones.
- **ELT**: resultados del sondeo de la Escuela de Liderazgo Transformador 2027 (listas ELT_Personas y ELT_Respuestas). Muestra el avance en un mapa horizontal que se desliza (rueda del mouse, arrastrando o con las flechas), las temáticas, un podio de habilidades, formatos y frecuencia, un cruce de franja y día, periodo, modalidad, la ELT 2026 y las sugerencias.
- **Solicitudes**: solicitudes de capacitación grupal 2027 que llegan por la Power App (lista SCG_Solicitudes, formulario GEHU U-FT-120). Va en morado oscuro. Muestra cuántas solicitudes hay y de qué áreas, un cuadro por solicitud, solicitudes por área y por mes, equipos, espacios, grabación y duración, las actividades propuestas y a quién van dirigidas, y la lista completa con buscador. Cada solicitud abre con todo lo que respondieron. Tiene botones para descargar las solicitudes en CSV y una minipresentación (.pptx) con portada, cifras, áreas, logística y el listado; la presentación se arma en el navegador con PptxGenJS, que se descarga de jsDelivr la primera vez (con verificación de integridad).

- **Mentorías**: solicitudes de mentoría 2027 que llegan por la Power App de mentorías (lista MEN_Solicitudes). Va en verde. Muestra las solicitudes por tipo (competencias, bienestar financiero o tecnológica), por dependencia y por mes, los mentores más elegidos, los temas, herramientas y competencias que piden, y la lista completa con buscador y descarga en CSV. No guarda cédulas.

En SST y ELT cada persona puede responder varias veces. Por defecto cuenta su envío más reciente; el selector "Contar" permite usar todos. En prioridades y habilidades, el primer lugar vale 3 puntos, el segundo 2 y el tercero 1. Cada sección tiene la lista de quién respondió y quién falta, con botones para copiar correos o nombres de pendientes y para descargar las respuestas en CSV.

Al entrar aparece una pantalla de carga corta con el patrón UN del brandbook de la universidad. El mismo patrón va de fondo detrás de los mapas y en la transición entre secciones (está extraído del brandbook 2024 y se dibuja como SVG dentro de `index.html`).

El favorito *Cargar al tablero* lee las ocho listas a la vez. Si la persona tenía el favorito anterior, debe reemplazarlo por el nuevo para que traiga también SST, ELT y las solicitudes. Si una lista de los sondeos no existe, el favorito la omite.

SST, ELT y Solicitudes van dentro de un Shadow DOM, al final de `index.html` (bloques `window.APPS.sst`, `window.APPS.elt` y `window.APPS.scg`), para que sus estilos no se mezclen con los de la evaluación. Usan la tipografía Montserrat.

Diseño: sigue la línea del brandbook Uninorte 2024, igual que la agenda, Cursos abiertos y el álbum de capacitaciones. Todo va en Montserrat, con rojo #960A11, negro #151515 y blanco, y dorado #B78B1E, amarillo #FFCC00 y arena #CFC493 como complementos. Cada sección tiene su banda: Evaluación en rojo con amarillo, SST en negro con amarillo, ELT en rojo oscuro con arena y dorado y Solicitudes en morado oscuro con lavanda (pedido por el área). Las superficies son planas: sin degradados, sin sombras y con esquinas rectas.


Tablero para ver cómo va la campaña de evaluación de desempeño de la Universidad del Norte: qué porcentaje de cuestionarios está respondido, qué líderes de departamento faltan, quién falta dentro de cada equipo y cuál es el promedio de las respuestas.

Es una sola página (`index.html`, sin servidor ni dependencias). **No guarda ni publica datos de evaluación**: los datos se leen en tu navegador, se calculan ahí y desaparecen al cerrar la pestaña. Este repositorio no contiene ninguna respuesta ni lista de personas.

## Qué muestra

- Porcentaje de cuestionarios respondidos (respondidos de total), cuántos faltan, cuántos llegaron hoy y en los últimos 7 días, y los días que faltan para el cierre.
- Un mapa de cuestionarios: un cuadro por cuestionario, agrupados en un bloque por líder. Los respondidos se ven en amarillo roble y los pendientes, apagados. Al tocar un bloque se abre el resumen de ese líder: avance, promedios, gráfica y personas evaluadas o pendientes.
- Promedio general, promedio por pregunta y por bloque (Gestión, Servicio, Seguridad y salud en el trabajo), y respuestas por día.
- Líderes de departamento agrupados en Sin iniciar, En curso y Completos. La lista arranca en Todos y se busca por líder o por técnico o auxiliar, según lo que se elija antes de escribir. Basta con el primer nombre y un apellido, en cualquier orden. Por técnico o auxiliar la lista muestra solo a esas personas, cada una con el nombre de su líder al lado.
- Al abrir un líder: quién falta por evaluar y quién ya fue evaluado (con fecha y promedio), y al lado del nombre el porcentaje de evaluaciones respondidas.
- Al tocar a alguien ya evaluado: su respuesta completa, con todas las preguntas, su gráfica y un botón para descargarla en PDF. El PDF se arma en el navegador.
- Top calificaciones: personas ordenadas por promedio, de mejor a peor por defecto; el ícono de filtro cambia el orden.
- Respuestas en gráfica: línea con la calificación en el eje vertical y la pregunta en el horizontal, para el promedio de todos o para una persona.
- Qué pregunta es cuál: el texto completo de G1 a SST3.
- Botones para copiar los nombres de los líderes que faltan o descargarlos en CSV, para armar los recordatorios.
- "Revisión de datos": respuestas que no coinciden con ninguna relación líder–subordinado (no cuentan en el avance ni en el promedio) y nombres repetidos.

## Cómo cargar los datos

**Opción 1: favorito "Cargar al tablero" (recomendada).**
1. Abre el tablero y arrastra el botón *Cargar al tablero* (pantalla de inicio o *Actualizar datos*) a la barra de favoritos. Solo hay que hacerlo una vez.
2. Abre cualquiera de las listas Relaciones o Respuestas en SharePoint ("Mis listas" de capacitacion@uninorte.edu.co) y pulsa el favorito.
3. El favorito lee las dos listas con tu sesión (solo lectura) y se las entrega al tablero. Los datos no pasan por ningún servidor. El tablero solo acepta datos que vengan de `uninorte-my.sharepoint.com` o `uninorte.sharepoint.com`.

**Opción 2: archivos.** En cada lista usa Exportar → Exportar a CSV y sube ambos archivos a la vez (*Elegir archivos* o arrastrándolos). Acepta `.csv` con coma o punto y coma, y `.xlsx`/`.xls` (para Excel descarga el lector SheetJS desde cdnjs la primera vez).

Sin datos, el tablero ofrece *Ver datos de ejemplo*, con información inventada.

## Cómo se calcula

- Un cuestionario cuenta como respondido cuando existe una fila en Respuestas con el mismo líder y subordinado que en Relaciones. Los nombres se comparan sin tildes, sin importar mayúsculas ni espacios dobles.
- Si hay varias respuestas para el mismo par, cuenta la más reciente.
- El promedio es el de la columna Promedio de cada respuesta (media simple de las 12 preguntas).
- La escala se asume de 1 a 5. Si en los datos aparece un valor mayor, la escala se ajusta sola. Si la app califica de otra forma, cámbialo en `CONFIG.escalaMax`.

## Configuración

Todo está en el bloque `CONFIG` al inicio del script de `index.html`: fecha de cierre, zona horaria, escala, orígenes de SharePoint permitidos, nombres de las listas, bloques y preguntas, nombre corto (`textos`) y texto completo (`completas`) de cada pregunta, y niveles de respuesta (`niveles`).

## Diseño

Colores de la marca Uninorte (rojo hondo, rojo, amarillo roble y negro) y tipografía Nunito, que se pide a Google Fonts (esa petición solo descarga la letra; no lleva datos de la evaluación). Si no carga, se usan Poppins e Inter, incrustadas en `index.html` (licencia SIL OFL 1.1). Hay tema claro y oscuro, y animaciones que se apagan si el sistema pide reducir el movimiento.

## Publicación

GitHub Pages, desde la rama `main` y la carpeta raíz. El archivo `.nojekyll` evita que Pages procese la carpeta. Cualquier cambio en `index.html` se publica solo al hacer push.

## Privacidad

El repositorio es público porque no tiene datos. La evaluación es confidencial: no cargues datos reales en copias del tablero que alojes en otro sitio ni subas exportaciones (CSV) al repositorio.
