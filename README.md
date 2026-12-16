# LanLink

Aplicación instalada para enviar archivos por red local o conexiones cercanas entre Android, iOS, Windows, macOS y Linux. No usa navegador, cuenta ni servidor externo.

## Estado

La app permite encontrar equipos visibles en la red local y conectarse sin QR, o emparejar dos equipos con una invitación QR. En ambos casos el receptor acepta o rechaza la solicitud. Se puede enviar un archivo por vez, ver el progreso y exportar los archivos recibidos. El contenido y los nombres de los archivos se cifran con AES-256-GCM usando una clave diferente para cada par de dispositivos. Cada bloque se autentica con su posición y el archivo terminado se comprueba con SHA-256.

La cámara para leer QR funciona en Android, iOS y macOS. En Windows y Linux se puede pegar el enlace contenido en el QR. Todos los sistemas pueden **mostrar** un QR. El enlace es una invitación secreta de un solo uso; no debe publicarse ni enviarse a personas desconocidas.

## Compartir desde otras aplicaciones (1.4)

LanLink incorpora destinos nativos para compartir archivos, envíos temporales sin vínculo guardado y conexión directa por Wi-Fi entre Apple o Bluetooth LE según el hardware. **[Guía de uso, límites y despliegue paso a paso](docs/compartir-y-desplegar.md)**. Estas rutas nuevas necesitan validación con dispositivos físicos después de instalar; las pruebas automáticas y compilaciones no sustituyen esa comprobación.

## Uso con dispositivos vinculados

1. Instalá y abrí LanLink en los dos dispositivos, conectados a la misma red Wi-Fi o Ethernet.
   LanLink propone un nombre visible a partir del equipo. Podés cambiarlo con el lápiz junto a **Este dispositivo**; el cambio se guarda para los próximos inicios y anuncios en la red.
2. Para aparecer en otros equipos, activá **Visible en la red**. La opción queda guardada y solo anuncia el equipo mientras LanLink está abierto. Viene desactivada inicialmente.
3. En el otro equipo, elegí **Conectar** en **Disponibles en mi red**. También podés seguir usando **Mostrar mi QR** y **Escanear QR**.
4. Aceptá el emparejamiento en el dispositivo receptor.
5. En **Mis dispositivos**, elegí **Enviar archivo** y aceptá la solicitud en el receptor.
6. El archivo queda en **Descargas/LanLink** (en Android, **Download/LanLink**). En iPhone, el destino inicial está en **Archivos → En mi iPhone → LanLink → Downloads/LanLink**; para usar la carpeta Descargas de iCloud u otra ubicación, tocá **Elegir carpeta Descargas** y seleccioná esa carpeta una vez. LanLink crea la subcarpeta **LanLink** y conserva la autorización. iOS no permite elegir automáticamente una carpeta ajena a la app. En Android e iOS, usá el botón de compartir para guardarlo en otra ubicación; en escritorio, el botón de exportar abre un diálogo para elegir destino.

Las dos aplicaciones deben permanecer abiertas durante la transferencia. Si cambia la red o la IP, LanLink busca otra vez al equipo guardado y comprueba su identidad con la clave secreta del vínculo antes de actualizar su dirección. Al menos uno de los dos equipos debe tener **Visible en la red** activado. La indicación **Identidad verificada** señala que la dirección se autenticó en esta sesión; el nombre o la IP publicados por Bonjour no bastan para identificar un equipo. El puerto TCP usado es `47829`; el firewall del equipo debe permitir conexiones locales a la app. Bonjour/mDNS debe poder circular por la red; algunas redes de invitados aíslan los dispositivos. En Linux se necesita el servicio Avahi. Este flujo de dispositivos vinculados requiere una red local. El modo Compartir cerca agrega conexiones directas según sus requisitos; no incluye transferencia por Internet, reanudación de envíos interrumpidos ni recepción permanente en segundo plano.

Los archivos recibidos con versiones anteriores se migran al nuevo destino al abrir la app. No se sobrescriben archivos con el mismo nombre. En Android moderno se publica cada archivo verificado con MediaStore, sin pedir acceso a todo el almacenamiento; las transferencias incompletas quedan privadas.

## Vinculación con clave y equipos de confianza

En el botón de la llave de la barra superior, escribí tu clave y elegí **Guardar y activar**. La única restricción es tener **al menos 6 caracteres**; no se exige mezclar letras, números ni símbolos. El indicador **Muy débil / Débil / Media / Fuerte** es orientativo y nunca bloquea el guardado. También podés usar **Generar clave corta** para crear una de 12 caracteres. Los espacios y las mayúsculas se conservan exactamente.

La clave queda en el almacenamiento seguro del sistema. **Copiar** y **Compartir** usan únicamente la clave guardada; si hay cambios sin guardar, se desactivan. Compartir abre el mecanismo disponible en el sistema (en algunos equipos, un correo nuevo), y si no está disponible se puede copiar. Para vincular, en el otro equipo elegí **Disponibles en mi red → Conectar → Vincular con clave**. El receptor no pide confirmación. Ambos equipos deben estar abiertos en la misma red y el receptor debe tener **Visible en la red** activado. Las claves personalizadas requieren la versión 1.2 o posterior en ambos; las claves anteriores `LL1-` se conservan y siguen funcionando.

La clave nunca se anuncia por Bonjour ni se transmite en texto claro durante la vinculación. Las claves personalizadas usan PBKDF2-HMAC-SHA256 antes del intercambio autenticado y se limitan los intentos remotos. Esto no vuelve fuerte una clave corta o común: el indicador es una estimación. Cambiar la clave conserva los vínculos existentes.

En **Mis dispositivos → Opciones → Aceptar archivos automáticamente**, podés marcar un equipo como de confianza. Solo ese receptor aceptará automáticamente sus ofertas autenticadas. Los vínculos nuevos y los guardados por versiones anteriores piden aprobación por defecto. **Pedir aprobación para archivos** desactiva la confianza.

**Desvincular en ambos equipos** elimina inmediatamente el vínculo y su confianza en este equipo y envía una notificación autenticada al otro. Si está desconectado, LanLink conserva una notificación pendiente y la reintenta cuando vuelve a encontrarlo, incluso después de reiniciar. Ambos deben usar esta versión o una posterior. Los archivos recibidos se conservan. Al desvincular, también se renueva la clave general de vinculación si estaba activada, para impedir que el equipo eliminado vuelva a entrar con una copia de esa clave. Los demás vínculos no se borran.

## Desarrollo

Requiere Flutter 3.47 o posterior. No se genera una versión web.

```sh
flutter pub get
flutter analyze
flutter test
flutter run -d macos    # o windows, linux, android, ios
```

Las compilaciones de iOS y macOS requieren Xcode en un Mac. Android requiere Android SDK; Windows requiere Visual Studio con el entorno de C++; Linux requiere las bibliotecas de desarrollo de Flutter. Los identificadores de paquete generados por Flutter siguen siendo provisionales y deben configurarse antes de distribuir la app.

Para las pruebas en Android, el flujo manual **Android de prueba firmado** usa una clave de firma estable guardada fuera del repositorio y como secretos de GitHub Actions. Instalar por primera vez esta versión sobre un APK de depuración con otra firma requiere desinstalar aquel APK; las siguientes versiones generadas por este flujo pueden actualizarse sin borrar los vínculos. La clave de prueba no debe usarse para publicar en una tienda.

Para actualizar la app de macOS sin volver a pedir acceso al llavero en cada compilación, firmá todas las versiones locales con el **mismo certificado** y conservá el identificador `com.example.lanlink`. Las compilaciones ad hoc cambian de identidad con cada versión. En el Mac que tiene el certificado, consultá `security find-identity -p codesigning -v` y ejecutá:

```sh
export LANLINK_MACOS_SIGNING_IDENTITY=SHA1_DEL_CERTIFICADO_APPLE_DEVELOPMENT
export LANLINK_MACOS_TEAM_ID=ID_DEL_EQUIPO_APPLE
./scripts/build_macos_signed.sh
```

El paquete queda en `build/macos-signed/dist/LanLink-macOS-signed.zip`. El script comprueba la firma también después de extraer el ZIP. No se guardan certificados ni claves privadas en el repositorio. Al pasar desde una versión ad hoc a la primera firmada, macOS puede pedir autorización **una vez** para el elemento existente del llavero; elegí **Permitir siempre** e ingresá la contraseña directamente en el diálogo del sistema. Las siguientes actualizaciones firmadas con ese mismo certificado deberían mantener el permiso. Esta firma de desarrollo es para instalaciones locales; la distribución pública fuera del Mac requiere su propio proceso de firma y notarización.

## Protocolo y seguridad

Desde 1.4.2, los dispositivos vinculados que tengan ambos la actualización usan
transmisión binaria continua por Wi-Fi: una solicitud para el archivo, sin esperar
una confirmación por cada bloque pequeño. Se conservan AES-256-GCM, SHA-256 y los
vínculos existentes. La recepción mantiene abierto el temporal y sincroniza el
disco al terminar. Con versiones anteriores se utiliza automáticamente el flujo
compatible. La velocidad efectiva sigue dependiendo de la red y de los equipos.

El protocolo v1 está descrito en [docs/protocol.md](docs/protocol.md). Usa HTTP sobre TCP para transportar mensajes cifrados por la propia aplicación. Aunque la conexión HTTP local no emplea TLS, el emparejamiento cercano usa X25519 y cada mensaje de archivo se protege con AES-256-GCM. El anuncio Bonjour contiene una clave pública temporal, nunca una clave secreta. La app guarda las claves de pares en el almacenamiento seguro del sistema. La aprobación por nombre no protege frente a un atacante activo que suplante anuncios en la red; para redes que no sean de confianza, preferí el QR. Este protocolo todavía no tiene auditoría externa; no se presenta como listo para datos de alta sensibilidad.

La clave guardada de un dispositivo vinculado nunca se sustituye por otra solo porque un anuncio de red use el mismo identificador. Si uno de los equipos perdió su clave, hay que desvincular el equipo anterior y vincularlo de nuevo. Para el primer vínculo en una red no confiable, usá QR: el emparejamiento por proximidad todavía requiere una verificación visual mutua para resistir a un intermediario activo. Un atacante que controle la red puede impedir o retransmitir conexiones, aunque no puede descifrar ni autenticar mensajes sin la clave del par.

La publicación en las tiendas se decidirá por separado.

## Interfaz

La versión 1.3 organiza la app en **Dispositivos** y **Recibidos**, con navegación inferior en el teléfono y lateral en escritorio. Los archivos tienen iconos vectoriales por tipo y formato, búsqueda por nombre y filtros por categoría. Las acciones **Abrir con**, **Compartir** y **Exportar** conservan su función según la plataforma.

El diseño se adapta al tamaño de ventana, al texto ampliado y al modo claro u oscuro del sistema. Para generar las vistas previas de la interfaz con datos de ejemplo:

```sh
LANLINK_DESIGN_PREVIEW=1 flutter test test/dashboard_test.dart
```

Las capturas quedan en `build/design-preview`; no contienen archivos ni dispositivos reales del usuario.

## Despliegue desde este Mac

Con los cambios guardados en un commit y publicados en `origin/main`, ejecutá:

```sh
python3 scripts/deploy.py
```

No usa modelos ni APIs de IA. Ejecuta compilaciones locales firmadas para Mac/iPhone y reutiliza o solicita los instaladores de GitHub Actions del **mismo commit** para Android/Windows. Requiere Python 3.11+, Flutter, Xcode con la cuenta Apple configurada, un certificado Apple Development válido, `gh` autenticado, `adb` y Parallels para Windows. El SDK Flutter de este workspace se detecta automáticamente; en otro Mac se puede indicar `--flutter` y, si hace falta, `--identity`/`--team`. Las claves privadas y contraseñas de firma no se guardan en el script.

Cada equipo se procesa independientemente. En Terminal, si falta desbloquear o autorizar un dispositivo, podés elegir **reintentar**, **esperar** o **saltear**; los otros equipos continúan. La confianza del desarrollador en el iPhone y la vinculación inicial de ADB siguen requiriendo intervención en el teléfono; el script no las saltea ni pide contraseñas. No desinstala Android para resolver diferencias de firma, porque eso borraría datos.

Ejemplos:

```sh
python3 scripts/deploy.py --devices android
python3 scripts/deploy.py --devices macos,windows,android
python3 scripts/deploy.py --non-interactive --wait-timeout 60
python3 scripts/deploy.py --android 192.168.1.134:PUERTO --ios UDID --vm 'Windows 11 Home'
python3 scripts/deploy.py --plan
```

`--non-interactive` espera hasta el límite configurado y saltea lo que siga bloqueado. Los logs por equipo y `summary.json` quedan en `build/deploy/logs/FECHA-HORA`; nunca se agregan al repositorio. Códigos de salida: **0** todos verificados, **1** algún fallo, **2** algún equipo saltado. El resumen indica qué se comprobó (firma/perfil, versión/build, instalación y arranque), no certifica todas las funciones de la app ni los formatos de video del reproductor instalado. Un proceso abierto tampoco garantiza que el usuario vea la pantalla principal si el teléfono está bloqueado.

Los paquetes se guardan por commit en `build/deploy/cache` y se verifican sus hashes antes de reutilizarlos. Si la descarga normal de GitHub falla o supera 90 segundos, el script intenta recuperarla por bloques, muestra el avance y exige que el ZIP completo coincida con el SHA256 publicado por GitHub antes de extraer el instalador. Las direcciones temporales de descarga y las credenciales no se escriben en los logs. `--rebuild` recompila los paquetes locales de Apple, útil para renovar un perfil vencido. El perfil iOS debe incluir el dispositivo y seguir vigente. La app del Mac conserva un respaldo del ejecutable previo para volver atrás si falla el arranque. Los archivos recibidos y el llavero no se borran. Linux se verifica en CI; este comando no inventa un equipo Linux de destino.

En Android, tocar un archivo recibido o **Abrir con** abre el selector de aplicaciones compatibles con permiso de lectura del archivo. Las acciones muestran su nombre: **Abrir con** y **Compartir** (icono de compartir); en escritorio se muestra **Exportar**. Los archivos tienen iconos según su extensión: video, imagen, audio, PDF, documento, planilla, presentación, comprimido o código. Un formato o códec no soportado por el reproductor puede seguir necesitando otra aplicación; LanLink no modifica ni convierte el video original.

Si Android no se descubre automáticamente, en Terminal el script pide la dirección **IP:puerto**, la verifica contra la identidad del teléfono y la guarda en `~/.config/lanlink/deploy.json` (permisos solo para el usuario). Siempre intenta el descubrimiento antes de reutilizar esa dirección; si cambia la red, podés ingresar la nueva. `--android IP:puerto` permite actualizarla directamente y `--config /ruta/config.json` cambia el archivo local. No se guarda ningún código de vinculación ni clave ADB. Si cambiás de teléfono, `--android-serial SERIAL` selecciona explícitamente la nueva identidad para evitar instalar por error en otro dispositivo que reutilice la misma IP.

## Licencia

El código original de LanLink se distribuye bajo la [licencia MIT](LICENSE). Las dependencias y los recursos de terceros conservan sus respectivas licencias.
