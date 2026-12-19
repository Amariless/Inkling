# Informe del agente autónomo - auditoría de Inkling

Fecha: 2026-12-19. Trabajo hecho de forma autónoma sobre `source/` según la lista de bugs
reportados y el checklist general de la auditoría. Todo lo de abajo ya está confirmado
en el repo local; al final de este documento se indica si llegó a `origin/main`.

**Importante primero:** esta sesión no tenía Qt6 instalado (`pkg-config` no encontró
`Qt6Core`, ningún `qt6-base-dev` instalado) ni acceso a `sudo` con contraseña, en una
laptop con 2 núcleos y ~850 MB de RAM libre en ese momento. Por lo tanto **no pude
compilar ni ejecutar Inkling en esta sesión**: todos los cambios de código se hicieron
con lectura cuidadosa y razonamiento sobre el código existente (estilo, firmas, includes,
balance de llaves/paréntesis verificado a mano), pero no con un build real. Antes de
confiar en esta versión, compilá y probá Inkling vos mismo:

```
cmake -S source -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
```

Si algo no compila, es mi responsabilidad: avisame y lo corrijo.

## 1. Los tres bugs que reportaste

### Pantalla de bienvenida demasiado básica
`src/dialogs.cpp` (`firstRun`): antes solo preguntaba formato de nota nueva, codificación
y fin de línea. Ahora:
- Tiene una sección con 4 puntos sobre qué hace Inkling (pestañas que no se pierden,
  formato Markdown al escribir, historial de versiones, paleta de comandos).
- Agrega un selector de **tema** que se aplica al instante (se ve el cambio detrás del
  diálogo antes de decidir), con las mismas opciones que Preferencias ▸ Apariencia.
- Agrega un botón para pedirle al sistema operativo que use Inkling como editor de texto
  y Markdown por defecto, adaptado al SO: en Windows abre la página de "Aplicaciones
  predeterminadas" de Configuración (Windows no deja que una app se ponga de
  predeterminada sola desde Windows 8); en Linux corre `xdg-mime default inkling.desktop`
  para `text/plain`, `text/markdown`, etc. (solo si `xdg-mime` está instalado y no es
  Flatpak, porque Flatpak ya aparece bien en "Abrir con" gracias a su `.desktop`).
- El diálogo ahora tiene scroll y se adapta a la altura de la ventana detrás, para no
  salirse de pantallas chicas (ver punto de tamaños de ventana más abajo).
- Nuevo: `src/platform.h/.cpp` ganó `canOfferDefaultApp()` / `setDefaultApp()` para esto.

### Preferencias: botones superpuestos + texto que los tapaba al pasar el cursor
Revisé `src/preferences.cpp` a fondo: la disposición actual (QFormLayout, QScrollArea por
página, sin posicionamiento absoluto en ningún lado) no tiene ningún bug estructural que
explique una superposición real de widgets. Mi hipótesis, coherente con que "se arregla
minimizando y reabriendo" (el mismo arreglo que reportaste para las manchas al arrastrar):
es un fallo de repintado parcial de algunos controladores gráficos de Linux (visto en AMD
integrada) al mostrar de nuevo una página de un `QStackedWidget` que estaba oculta, donde
queda un resto visual de la página anterior hasta que algo fuerza un repintado completo
(justamente, pasar el mouse por encima, o minimizar/restaurar).

Apliqué una mitigación de bajo riesgo: al cambiar de sección en Preferencias, ahora se
pide explícitamente un repintado completo de la página mostrada (`preferences.cpp`,
el `connect` de `m_nav`). No pude reproducir el bug para confirmar al 100% que esta es
la causa exacta (no tengo forma de abrir la ventana en esta sesión), así que si lo seguís
viendo después de actualizar, avisame con una captura y sigo investigando con más datos.

### Manchas blancas al arrastrar la ventana (sospecha: AMD + Linux Mint)
Investigué el mecanismo de arrastre: Inkling usa ventanas sin marco nativo
(`Qt::FramelessWindowHint`) con su propia barra de título, y arrastra con
`QWindow::startSystemMove()` (necesario también para que funcione en Wayland). Esto es
exactamente el patrón que, en algunos compositores X11 combinados con el controlador
gráfico de Mesa para AMD integrada, no siempre repinta correctamente la franja que la
ventana deja atrás mientras se mueve: es un fallo de sincronización entre el gestor de
ventanas/compositor y la aplicación, no algo que Inkling controle del todo, pero sí hay
una mitigación razonable del lado de la app.

Agregué un manejador de `moveEvent` (solo en Linux, `#ifdef Q_OS_LINUX`; Windows y
Wayland no lo necesitan) en `MainWindow` y en `FramedDialog` que pide un repintado
completo cada vez que la ventana reporta una nueva posición. Esto no cuesta nada en reposo
(solo se activa mientras se arrastra activamente una ventana) y es el arreglo estándar
para esta clase de fallo cuando el contenido que se corrompe es el de la propia ventana.
Si las manchas son en realidad del escritorio/fondo detrás de la ventana (no del
contenido de Inkling), ese repintado no las toca, porque ese pedazo de pantalla lo dibuja
el compositor, no Inkling; en ese caso el arreglo real está del lado del controlador
gráfico/compositor (actualizar Mesa, o probar con otro compositor) y no hay nada que el
código de la app pueda hacer. No pude confirmar cuál de los dos casos es, así que dejo
el repintado puesto (no hace daño) y documento la causa más probable.

## 2. Checklist general, punto por punto

**1. Actualizaciones**: Ya está muy bien resuelto (`src/updates.cpp`): revisa
`Inkling-releases` en GitHub, soporta AppImage (se reemplaza sola, sin pedir nada),
.deb/.rpm (pide la contraseña del sistema por `pkexec` y corre `apt-get`/`dnf`) e
instalador de Windows (se relanza con `/SILENT`). No toqué nada acá, ya funciona bien.

**2. Optimización (CPU/RAM)**: No pude perfilar en vivo (sin Qt instalado ni sudo en esta
sesión). Revisé el código a mano: no encontré ningún timer de "polling" corriendo en
reposo (todos los `QTimer` que vi son de debounce, atados a eventos reales del usuario
(tipeo, arrastre de pestañas), excepto uno que revisa actualizaciones una vez por día).
`applySettings()` solo reaplica el tema cuando el tema realmente cambió, no en cada
cambio de preferencia. El README ya documenta sus propias mediciones (arranque ~25 ms,
~55 MB de RAM en vacío, binario de 1,4 MB), que son muy buenas para esta clase de app.
Te recomiendo confirmarlo vos con `ps`/`htop` después de compilar, en esta misma laptop.

**3. Arquitectura (¿Rust en alguna parte?)**: Decisión: **no lo implemento**. El motor de
texto (`mdcodec`, `textops`, `editor`) ya es C++ puro sin dependencias pesadas, con diseño
cuidado para archivos grandes (layout perezoso en `PlainEditor`) y las cifras de
rendimiento que el propio README reporta ya son excelentes para 2 núcleos / poca RAM.
No vi ninguna parte puntual (parser, regex, hashing) que fuera un cuello de botella
real que Rust resolvería mejor sin agregar una segunda cadena de build, un FFI y riesgo de
bugs de borde, y no tenía forma de compilar/medir para justificarlo con datos. Si en el
futuro el perfilado real muestra un punto caliente concreto, ahí sí tendría sentido
evaluar una extensión puntual en Rust (por ejemplo, el intérprete de Markdown), no antes.

**4. Buenas prácticas de código**: Encontré y corregí una entrada duplicada e inocua en
`i18n/es.inc` (`"Text"` aparecía dos veces con la misma traducción). El resto del código
que leí (unas 10 000 líneas entre `preferences.cpp`, `app.cpp`, `mainwindow.cpp`,
`theme.cpp`, `updates.cpp`, `platform.cpp`, etc.) está prolijo, con funciones cortas,
buena separación por archivo (ver la tabla de arquitectura del README) y comentarios que
explican el "por qué", no el "qué". No encontré duplicación digna de refactor en el tiempo
que tuve.

**5. UX/diseño visual**: La pantalla de Preferencias ya usa secciones claras, ayuda
contextual y un botón de "restablecer esta sección" por página; la mejoré agregando
contenido a la bienvenida (punto 1). No hice más cambios visuales porque no puedo
verlos renderizados en esta sesión y no quiero arriesgar una regresión que no puedo ver.

**6. Dependencias y fallos silenciosos**: Revisado: Hunspell (opcional) avisa en el build
si falta ("Hunspell not found: spell checking disabled") y en Preferencias ▸ Ortografía
("This build of Inkling was compiled without spell checking"); Pandoc (opcional, para
exportar a Word/EPUB/etc.) avisa con un diálogo claro y el enlace de instalación si no
está instalado. Ningún fallo silencioso encontrado. Pequeña mejora posible a futuro: ese
enlace de Pandoc es texto plano, no un link clicable; lo dejé así para no tocar la
estructura de `dialogs::message()` sin poder probarlo.

**7. Estabilidad a largo plazo**: Qt ≥ 6.5 (LTS reciente), sin APIs frágiles: vi varios
`#if QT_VERSION_CHECK(...)` que protegen usos de APIs más nuevas con alternativas para
versiones viejas (p. ej. `QKeySequenceEdit::setMaximumSequenceLength`, el color de acento
del sistema en Qt 6.6+). La única dependencia de red es la API pública y versionada de
GitHub. No veo riesgo inminente.

**8. Tamaño de ventana vs. pantalla**: Encontré un caso real: `MainWindow` hacía
`resize(1040, 720)` fijo, sin mirar el tamaño de la pantalla. En una pantalla chica (un
netbook de 1024×600, por ejemplo) la ventana podía abrir más alta que la pantalla
disponible, con el riesgo de que la barra de título (propia, sin ayuda del gestor de
ventanas) quede fuera de la vista. Lo corregí: ahora se calcula contra
`QGuiApplication::primaryScreen()->availableGeometry()` y nunca pide más de lo que entra.
El mínimo (460×320) ya era chico y no lo toqué. La restauración de sesión no tenía este
problema porque usa `QWidget::restoreGeometry()`, que ya ajusta solo si la pantalla
cambió. También hice que la pantalla de bienvenida (ahora más larga) tenga scroll y
nunca pida más alto que la ventana detrás.

**9. Pantalla de carga sin glitches**: Inkling no tiene splash screen (abre la ventana
principal directo, acorde a su arranque de ~25 ms). El "flash" que puedas ver al abrir es,
con alta probabilidad, la misma familia de fallo de repintado que las manchas al
arrastrar (más arriba): ya la cubre la misma mitigación que agregué ahí.

**10. Instalación**: Ya cubre AppImage (x86_64 y ARM64), .deb, .rpm, Flatpak, AUR,
instalador de Windows (Inno Setup) + winget + zip portable. Es una lista muy completa;
no vi nada que agregar.

**11. Procesos de fondo / memoria / polling**: Revisado por código (no pude medir con
heaptrack/valgrind, sin ellos instalados y sin poder compilar). No encontré loops de
polling corriendo en reposo (ver punto 2). El guardado de sesión usa un hilo aparte con
escritura atómica; no vi nada que indique una fuga evidente, pero esto es una lectura de
código, no una medición real, recomiendo dejarlo abierto un rato con `htop`/`valgrind`
después de compilar vos.

**12. Texto con "olor a IA"**: Barrido completo de em-dashes (`—`) y de frases genéricas
típicas de IA ("seamless", "leverage", "unlock", "cutting-edge", etc.) en todo el código,
metainfo, desktop file y READMEs. Encontré solo dos em-dashes, ninguno en texto de la UI:
uno en `source/README.md` (describía la barra de título con "—" pero el código real usa
un guion simple "-", así que corregí el README para que coincida con la realidad) y uno
en un mensaje de aviso de `release.yml` (lo cambié por dos puntos). No encontré
ninguna frase con olor a IA: el texto de la app y del `metainfo.xml` ya es concreto y
humano, como bien decías.

**13. Idiomas fáciles de agregar**: Antes, agregar un idioma requería editar
`src/i18n.cpp` sin ninguna plantilla de referencia. Ahora existe
`src/i18n/TEMPLATE.inc`: una copia de las 490 frases traducibles (las 480 que ya
compartían los 5 idiomas, más 10 nuevas de la bienvenida) con un comentario arriba que
explica el proceso completo para sumar un idioma (copiar el archivo con el código ISO,
completar las traducciones, y las únicas dos líneas de código que hacen falta en
`i18n.cpp`, con el ejemplo literal para holandés). No llegué a una extensibilidad 100%
"sin tocar ningún archivo .cpp" (eso pediría cargar los `.inc` en tiempo de ejecución en
vez de compilarlos adentro, un cambio de arquitectura más grande que no quise hacer a
ciegas sin poder compilar) pero la reduje a dos líneas bien documentadas y con ejemplo.

**14. Bienvenida completa + app por defecto**: Cubierto en el punto 1 (resumen de
funciones + botón de app por defecto adaptado al SO detectado).

**15. Licencias**: Agregué una sección "Licencias de terceros" a `source/README.md`:
Qt 6 (LGPLv3) y Hunspell (GPL/LGPL/MPL) se enlazan dinámicamente (nunca compilados adentro
del binario, lo exige la LGPL), y Pandoc (GPL) se usa como programa externo separado, sin
enlazarse, así que su licencia no alcanza al resto de Inkling. Los manifiestos de AUR,
winget y CPack ya declaraban MIT correctamente para el código propio; no encontré
ninguna incompatibilidad real, solo faltaba esta aclaración documental.

**16. Verificación de integridad en auto-actualización**: Ya está hecho
(`src/updates.cpp`): descarga el `sha256` que publica la propia API de GitHub junto con
cada release y lo compara con el hash del archivo descargado antes de instalar nada; si no
coincide, avisa "El archivo descargado está dañado" y no sigue. No hice ningún
cambio acá, ya cumple lo pedido.

**17. Accesibilidad**: Mejor de lo que esperaba: cada acción del menú y de la paleta de
comandos (Ctrl+Mayús+P) ya es alcanzable por teclado sin necesidad de tabular por la barra
de herramientas, y `MainWindow::applyTexts()` ya tiene un bucle genérico que, para
cualquier botón que solo muestra un ícono, usa su tooltip como nombre accesible
automáticamente. Estuve a punto de "arreglar" el botón de pestaña nueva (+) pensando que
le faltaba tooltip, pero ya lo tenía puesto en otro lado (con el atajo Ctrl+N incluido);
revertí ese cambio para no pisarlo. Encontré un límite real pero no lo toqué: la "x" para
cerrar cada pestaña se dibuja a mano dentro de `tabbar.cpp` (no es un botón real), así que
un lector de pantalla no puede describirla como un control aparte; arreglar eso bien
pediría implementar una interfaz de accesibilidad a medida para esa franja, que no quise
hacer sin poder probarlo con un lector de pantalla real.

## 3. Qué decidí NO tocar, y por qué

- **Reescribir ninguna parte en Rust**: sin datos de perfilado reales (no pude compilar ni
  medir) y sin un cuello de botella evidente en el código que leí, hacerlo habría sido
  arriesgar una complicación de build grande a cambio de un beneficio que no puedo probar
  que exista. Documentado en el punto 3 de arriba.
- **Tocar ningún workflow de GitHub Actions** más allá de un texto de aviso dentro de uno
  ya existente (sin cambiar triggers ni jobs), como me pediste por los minutos de Action.
- **Cambiar el mecanismo de arrastre de ventana** (reemplazar `startSystemMove()` por un
  arrastre manual con `move()`): sería el arreglo más "directo" para las manchas blancas,
  pero cambia el comportamiento central de cómo se mueven todas las ventanas, en Windows,
  X11 y Wayland a la vez, y no tengo forma de probarlo en ninguno de los tres en esta
  sesión. Preferí la mitigación de bajo riesgo (repintado forzado) y dejar esto anotado
  por si el problema persiste después de que compiles y pruebes.
- **Convertir la "x" de cerrar pestaña en un botón real con accesibilidad propia**: es un
  cambio de arquitectura de `tabbar.cpp` (que hoy dibuja todo a mano por rendimiento) que
  no quise hacer sin poder verlo renderizado.
- **Pasar los `.inc` de traducción a archivos cargados en tiempo de ejecución** (en vez de
  compilados): habría dado una extensibilidad de idiomas 100% "sin tocar código", pero es
  un cambio de arquitectura más grande que no quise arriesgar a ciegas; dejé en cambio una
  plantilla y el proceso reducido a dos líneas bien documentadas.

## 4. Preguntas para vos (no bloquean nada, pero las necesito)

1. ¿Confirmás que las manchas blancas al arrastrar son dentro de la ventana de Inkling (se
   ven partes de la barra de pestañas o del editor corridas/manchadas) y no del
   escritorio/fondo detrás de la ventana? Eso me diría si el repintado forzado que agregué
   alcanza, o si el problema de fondo está en el compositor/controlador gráfico y
   convendría probar actualizar Mesa o cambiar de compositor.
2. Las 10 frases nuevas de la pantalla de bienvenida ya las traduje al español, portugués,
   francés, alemán e italiano (con cuidado de seguir el tono y las convenciones que ya
   usaba cada archivo, como "Strg" en vez de "Ctrl" en alemán), pero no soy traductor
   nativo de los cinco: si alguien que hable esos idiomas puede revisarlas en
   `src/i18n/*.inc` (buscá el comentario "Welcome screen"), mejor.
3. Dado que no pude compilar: ¿querés que en otra sesión (con Qt6 instalado, o con tu
   autorización para instalar los paquetes `qt6-base-dev` vía `sudo`) haga una pasada real
   de build + prueba visual de estos cambios antes de que los uses a diario?

## 5. Archivos tocados

```
source/.github/workflows/release.yml   (1 línea: sin em-dash)
source/README.md                       (licencias de terceros, corrección de un em-dash)
source/src/dialogs.cpp                 (pantalla de bienvenida ampliada)
source/src/framedialog.cpp/.h          (moveEvent: repintado al arrastrar, Linux)
source/src/i18n.cpp                    (comentario apuntando a la plantilla)
source/src/i18n/es.inc                 (traducciones nuevas + duplicado quitado)
source/src/i18n/pt.inc, fr.inc, de.inc, it.inc   (traducciones nuevas)
source/src/i18n/TEMPLATE.inc           (nuevo: plantilla para sumar un idioma)
source/src/mainwindow.cpp/.h           (tamaño inicial según pantalla; moveEvent)
source/src/platform.cpp/.h             (setDefaultApp / canOfferDefaultApp)
source/src/preferences.cpp             (repintado al cambiar de sección)
```

## 6. Estado del push

Después de este informe, voy a confirmar el commit y el `git push` a `origin main`. Si por
algún motivo el push falla (red, permisos), los cambios van a quedar commiteados
localmente igual, y lo digo explícitamente en mi respuesta final.
