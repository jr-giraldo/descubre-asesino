# descubre-asesino

# Sala de detectives — prototipo

Herramienta genérica para organizar fichas y pistas sobre escenarios que tú cargas. No contiene páginas, personajes ni casos de ningún libro. El ejemplo es ficticio y sirve para comprobar el flujo, no tiene una solución calculada.

## 1. Probar sin conexión
Abre **index.html** en Chrome, Edge o Safari desde un computador. No necesitas instalar nada.
- Prueba el ejemplo ficticio o selecciona «Preparar nuevo caso».
- Introduce el nombre y las dimensiones de la cuadrícula. Para una cuadrícula de 9 × 9, usa 9 y 9.
- Carga la foto del tablero: pulsa sus cuatro esquinas en orden (superior izquierda, superior derecha, inferior derecha, inferior izquierda) y aplica el recorte. La perspectiva se corrige; una página doblada puede seguir desalineada. Si la foto está muy curvada, toma otra desde arriba con el libro abierto y plano.
- Carga la foto de los personajes. Arrastra un rectángulo sobre un retrato, escribe su nombre y su pista, y añade la ficha. Puedes repetir sin volver a cargar la foto. También hay fichas sin imagen.
- Pulsa «Listo para jugar». Elige un modo y «Jugar en este dispositivo». Las casillas se seleccionan con clic/toque; también se admite arrastrar fichas con ratón. Seleccionar una casilla ocupada reemplaza su ficha. Se puede retirar una ficha o deshacer movimientos locales.
- Exporta el caso con «Guardar caso» para tener una copia JSON privada. Solo la preparación del caso se conserva automáticamente en el navegador; no se guarda el progreso local de la partida al salir.

En modo local no hay sincronización entre distintos equipos ni clasificación. Las dos modalidades ofrecen el mismo tablero local para pruebas.

## 2. Publicar en GitHub Pages
1. Crea un repositorio público nuevo en GitHub (por ejemplo, sala-detectives).
2. Sube **index.html**, **firebase-config.js** y, si quieres, este LEEME. No subas archivos JSON de casos ni las fotografías de ningún libro a un repositorio público.
3. En Settings → Pages, selecciona Deploy from a branch, rama main, carpeta /(root), y guarda.
4. GitHub mostrará la dirección https://TU-USUARIO.github.io/sala-detectives/ cuando termine el despliegue.

Documentación: https://docs.github.com/es/pages/getting-started-with-github-pages/quickstart

## 3. Habilitar partidas online (opcional)
Mantén el proyecto en el plan gratuito Spark, no habilites facturación ni pongas claves de servicio privadas en el repositorio.

1. Abre https://console.firebase.google.com/ y crea un proyecto.
2. Registra una aplicación web en la configuración del proyecto. Obtén su objeto de configuración web.
3. En Authentication → Sign-in method, habilita el proveedor Anónimo. Añade TU-USUARIO.github.io a la lista de dominios autorizados si es necesario.
4. En Realtime Database, crea la base de datos en modo bloqueado. En la pestaña Rules, pega y publica el contenido de **database.rules.json**. Nunca abras globalmente la lectura/escritura.
5. Copia el objeto de configuración de tu propia aplicación web en **firebase-config.js**, reemplazando null. Incluye databaseURL tal como aparece en tu proyecto. Ejemplo conceptual:
   `window.FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", databaseURL: "https://..." , appId: "..." };`
6. Publica la versión actualizada del archivo.

El código de invitación de 24 caracteres es el secreto de acceso. No se pueden listar todas las salas desde el cliente. Comparte el código únicamente con amigos autorizados y borra la sala al terminar con «Cerrar sala». Las reglas permiten que los miembros tengan un tablero compartido o un tablero privado por usuario autenticado anónimamente. Los datos de una sala (incluidas las imágenes) están en Firebase mientras exista. Evita compartir material sin autorización. La sala no caduca automáticamente.

Cuando Firebase esté conectado:
- Cooperativo: todos los miembros ven y modifican un tablero.
- Competitivo: cada participante tiene su propio tablero; se comparte un estado de progreso, no la ubicación de sus fichas ni su hipótesis.
- Ambos permiten registrar hipótesis. No hay comprobación automática, cronómetro ni ganador certificado. Comprueben el resultado por su cuenta o con el anfitrión.

Documentación oficial: https://firebase.google.com/docs/auth/web/anonymous-auth y https://firebase.google.com/docs/database/security

## Estado de esta versión
Prototipo con el código de colocación y comunicaciones preparado. No se ha publicado ni está vinculado a un proyecto Firebase real. La sintaxis JS y lógica básica de colocación se han comprobado, pero las interacciones en navegador y las reglas de seguridad/sincronización requieren una prueba integral con dos dispositivos antes de utilizar la sala online. En el plan gratuito existen límites de consumo.
