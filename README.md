# descubre-asesino

Sala de detectives: una herramienta web para organizar fichas y pistas sobre escenarios que el usuario carga. El código no contiene páginas, personajes ni casos de libros. El ejemplo de prueba es ficticio y no tiene una solución automática.

## Novedades de esta versión

- Lectura automática de fichas con OCR en español, mediante Tesseract.js 7.0.0 en el navegador. Selecciona el retrato, nombre y pista de una ficha completa; se propone un recorte del retrato y se rellenan los campos de texto. Revisa los datos, especialmente nombres manuscritos o fotos inclinadas.
- «Solo retrato» permite corregir o recortar manualmente la imagen sin modificar el texto. «Solo texto» permite leer únicamente las pistas sin cambiar el retrato. Zoom y modo de desplazamiento para la foto de personajes.
- La biblioteca y el modelo se descargan desde un CDN al usar OCR por primera vez; las imágenes se procesan localmente, no requieren una API de pago. Si falla la lectura, los campos manuales siguen disponibles.


- Ajuste de cuatro esquinas arrastrables, zoom y modo para desplazar la foto en móvil.
- Recorte en perspectiva que conserva la proporción aproximada del escenario y vista previa con zoom. El tablero ahora es una imagen sin cuadrícula superpuesta: las fichas se pueden colocar y arrastrar a cualquier punto. Sus coordenadas relativas se mantienen al hacer zoom o cambiar de pantalla.
- Código aleatorio de ocho caracteres (se conserva al jugar nuevas investigaciones dentro de la misma sala).
- Cronómetro sincronizado en competitivo: el anfitrión inicia, puede detener y elige el ganador manualmente. Se registra un punto por investigación competitiva, una sola vez.
- Clasificación acumulada por el identificador anónimo del participante.
- El anfitrión puede preparar y publicar una investigación nueva sin crear otra sala. Se puede cambiar entre cooperativo y competitivo al preparar la siguiente investigación.

## Importante: actualizar reglas de Firebase
En Firebase Console → Realtime Database → Rules, reemplaza las reglas de la versión anterior por el contenido de **database.rules.json** y pulsa Publish. No habilites el acceso público general. Si las reglas aún no se han actualizado, se conserva un modo anterior de compatibilidad cuando la base rechaza el código corto, pero no incluye las novedades del multijugador. Una vez publicadas las reglas, crea una sala nueva.

## Preparar un caso
1. Abre la página y elige Preparar nuevo caso.
2. Carga una foto, marca las cuatro esquinas en orden y arrástralas para ajustar. Amplía con + y −; en celular alterna Desplazar foto / Marcar esquinas.
3. Pulsa Enderezar y recortar o Usar imagen completa. Comprueba el resultado en la vista previa.
4. Carga la foto de personajes y selecciona «Ficha completa». Enmarca un personaje con su retrato, nombre y pista; al soltar, se leerá automáticamente. Revisa y corrige el resultado, luego pulsa «Añadir ficha». Para corregir el retrato o leer solo texto, selecciona el modo correspondiente. También puedes escribir los datos manualmente.
5. Pulsa Listo para jugar. Puedes exportar/importar casos como archivos JSON privados. Las fotos y los archivos de casos no deben subirse a un repositorio público sin autorización.

## Jugar con amigos
1. Elige cooperativo o competitivo y crea una sala online.
2. Copia el enlace o comparte únicamente con tus amigos autorizados el código de ocho caracteres.
3. En competitivo, espera a que todos hayan entrado y pulsa Iniciar partida. El cronómetro usa las marcas de tiempo de Firebase.
4. Los jugadores seleccionan una ficha y tocan cualquier punto de la imagen, o arrastran una ficha ya colocada. Las fichas pueden superponerse y se pueden seleccionar desde la lista para moverlas o retirarlas. Después registran sus hipótesis. El anfitrión decide quién acertó, selecciona al ganador y confirma. La aplicación no conoce la solución del libro.
5. Para la siguiente investigación, selecciona el modo y pulsa Preparar siguiente investigación; introduce el nuevo caso o impórtalo desde Inicio y luego vuelve al editor. Publica la investigación y utiliza el mismo código. En cooperativo, detén el reloj antes de preparar la siguiente.
6. Si quieres conservar el código y los puntos para otro día, todos pueden pulsar Salir y volver a unirse al mismo código. El anfitrión debe volver desde el mismo navegador/perfil para conservar su identidad. Borrar datos del navegador puede cambiar la identidad y perder el acceso de anfitrión. El botón Eliminar sala y puntos elimina la sala y su historial. El código es un secreto de invitación, no debe publicarse; no existe un listado público de salas.

## Configuración del proyecto
- GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root).
- firebase-config.js incluye la configuración pública web del proyecto Firebase.
- Habilita Authentication → Anónimo y Realtime Database; aplica las reglas incluidas. No subas credenciales privadas.
- Mantén el plan Spark gratuito. Las imágenes se almacenan en las salas de Firebase hasta que se borren. Solo comparte material autorizado.

## Validación y límites
Las reglas necesitan publicarse en Firebase Console. La colocación usa coordenadas relativas de 0 a 1. Los casos antiguos son compatibles y sus posiciones numéricas se convierten a los centros anteriores. Todos los jugadores deben actualizar la página antes de jugar juntos (las versiones antiguas no reconocen las nuevas coordenadas). Este cambio no requiere nuevas reglas de Firebase. La comprobación automática de soluciones no está implementada; el anfitrión decide el ganador. La validación integral en dos dispositivos y la prueba de las nuevas reglas requieren Firebase actualizado. El recorte en perspectiva no puede compensar perfectamente una página muy curvada.
