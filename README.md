# descubre-asesino

Sala de detectives: una herramienta web para organizar fichas y pistas sobre escenarios que el usuario carga. El código no contiene páginas, personajes ni casos de libros. El ejemplo de prueba es ficticio y no tiene una solución automática.

## Novedades de esta versión

- Ajuste de cuatro esquinas arrastrables, zoom y modo para desplazar la foto en móvil.
- Recorte en perspectiva que conserva la proporción aproximada del escenario, dimensiones independientes para filas y columnas, previsualización, líneas horizontales y verticales ajustables y casillas bloqueadas. Las fichas se ajustan a los nuevos límites.
- Código aleatorio de ocho caracteres (se conserva al jugar nuevas investigaciones dentro de la misma sala).
- Cronómetro sincronizado en competitivo: el anfitrión inicia, puede detener y elige el ganador manualmente. Se registra un punto por investigación competitiva, una sola vez.
- Clasificación acumulada por el identificador anónimo del participante.
- El anfitrión puede preparar y publicar una investigación nueva sin crear otra sala. Se puede cambiar entre cooperativo y competitivo al preparar la siguiente investigación.

## Importante: actualizar reglas de Firebase
En Firebase Console → Realtime Database → Rules, reemplaza las reglas de la versión anterior por el contenido de **database.rules.json** y pulsa Publish. No habilites el acceso público general. Si las reglas aún no se han actualizado, se conserva un modo anterior de compatibilidad cuando la base rechaza el código corto, pero no incluye las novedades del multijugador. Una vez publicadas las reglas, crea una sala nueva.

## Preparar un caso
1. Abre la página y elige Preparar nuevo caso.
2. Introduce número de filas y columnas. En las cuadrículas irregulares cuenta también las celdas exteriores vacías.
3. Carga una foto, marca las cuatro esquinas en orden y arrástralas para ajustar. Amplía con + y −; en celular alterna Desplazar foto / Marcar esquinas.
4. Endereza y recorta. Selecciona una guía vertical u horizontal por su número y desplaza la barra hasta que coincida con la imagen. Usa zoom de vista previa si hace falta. Cambia a Bloquear casillas y toca los espacios inválidos.
5. Añade fichas con nombre y pista; se pueden recortar retratos de una sola foto.
6. Pulsa Listo para jugar. Puedes exportar/importar casos como archivos JSON privados. Las fotos y los archivos de casos no deben subirse a un repositorio público sin autorización.

## Jugar con amigos
1. Elige cooperativo o competitivo y crea una sala online.
2. Copia el enlace o comparte únicamente con tus amigos autorizados el código de ocho caracteres.
3. En competitivo, espera a que todos hayan entrado y pulsa Iniciar partida. El cronómetro usa las marcas de tiempo de Firebase.
4. Los jugadores colocan fichas y registran sus hipótesis. El anfitrión decide quién acertó, selecciona al ganador y confirma. La aplicación no conoce la solución del libro.
5. Para la siguiente investigación, selecciona el modo y pulsa Preparar siguiente investigación; introduce el nuevo caso o impórtalo desde Inicio y luego vuelve al editor. Publica la investigación y utiliza el mismo código. En cooperativo, detén el reloj antes de preparar la siguiente.
6. Si quieres conservar el código y los puntos para otro día, todos pueden pulsar Salir y volver a unirse al mismo código. El anfitrión debe volver desde el mismo navegador/perfil para conservar su identidad. Borrar datos del navegador puede cambiar la identidad y perder el acceso de anfitrión. El botón Eliminar sala y puntos elimina la sala y su historial. El código es un secreto de invitación, no debe publicarse; no existe un listado público de salas.

## Configuración del proyecto
- GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root).
- firebase-config.js incluye la configuración pública web del proyecto Firebase.
- Habilita Authentication → Anónimo y Realtime Database; aplica las reglas incluidas. No subas credenciales privadas.
- Mantén el plan Spark gratuito. Las imágenes se almacenan en las salas de Firebase hasta que se borren. Solo comparte material autorizado.

## Validación y límites
Las reglas necesitan publicarse en Firebase Console. Los movimientos, límites de cuadrícula, formato de códigos, temporizador y ranking se han comprobado con pruebas de lógica local. La comprobación automática de soluciones no está implementada; el anfitrión decide el ganador. La validación integral en dos dispositivos y la prueba de las nuevas reglas requieren Firebase actualizado. El editor permite modificar líneas rectas, pero no puede compensar perfectamente una página muy curvada.
