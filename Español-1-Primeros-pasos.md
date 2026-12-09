# Jarvis — Primeros pasos (Español)

> **Info · Próxima actualización (hoja de ruta)**
> - En la versión 1.2.0, Jarvis habla inglés, francés y chino. El alemán, el español y el japonés están traducidos y
>   llegan con la próxima versión; este wiki ya está en esos idiomas.
> - Un botón «Wiki» en el launcher, para abrir este wiki en tu idioma.
>
> Mientras tanto: pon a Jarvis en inglés y di las frases en inglés que aparecen en **negrita** en este wiki (entre
> paréntesis, lo que significan). Jarvis te contestará en inglés.

Jarvis es un asistente de voz para Dyson Sphere Program. Le hablas mientras juegas y te responde en voz alta:
la energía, lo que frena tu fábrica, una veta que se agota, la Niebla Oscura, el rumbo hacia un planeta, tu flota…

- **Todo se queda en tu PC**: el reconocimiento de voz es el de Windows, sin conexión. Sin cuenta, nada que pagar, nada se envía.
- **No pilota el mecha**: pone el rumbo y gestiona las rutas (coloca el marcador del juego); tú vuelas.
- **Solo actúa cuando se lo ordenas**, y para todo lo que cambia tu partida pregunta antes («Shall I pave?» = ¿Pavimento?).
- **Sin trampas**: solo dice lo que tus investigaciones te muestran. Cuando una información está oculta, te dice qué investigación falta.

Páginas de este wiki: **1 Primeros pasos** · **2 Comandos** · **3 Grandes órdenes** · **4 Versiones**.

## Lo que necesitas

- Dyson Sphere Program 0.10.35, Windows 10 u 11, un micrófono (mejor unos auriculares con micrófono).
- **El reconocimiento de voz de Windows en el idioma de Jarvis**: Configuración de Windows > Hora e idioma > Idioma y región >
  el idioma > Opciones > Reconocimiento de voz. Para la versión 1.2.0: añade el inglés, con reconocimiento de voz.

## Instalar

Dos formas, a elegir. El mod es el mismo; solo cambian la instalación y el launcher.

| | Con r2modman (Thunderstore) | Con GitHub |
|---|---|---|
| Lo que descargas | nada a mano: r2modman se encarga | solo `Jarvis.Launcher.exe` |
| Quién instala | r2modman | el launcher: descarga BepInEx y Jarvis, los descomprime y los instala en un perfil |
| Actualizaciones | r2modman | el launcher: «Check for updates» (buscar actualizaciones) y luego «Update» |
| Iniciar el juego | «Start modded» en r2modman, o «Play» en el launcher | «Play» en el launcher, sin r2modman |
| Internet | solo r2modman; su launcher nunca se conecta | el launcher, solo cuando haces clic |
| Cortex (para una IA) | todavía no está en Thunderstore | opción «Jarvis + Cortex» al instalar |

En ambos casos, la primera vez Windows puede decir «Windows protegió su PC»: «Más información», y luego «Ejecutar de todas
formas» (los programas no están firmados). La voz arranca y se detiene con el juego.

### Con r2modman

1. En r2modman (o en el Thunderstore Mod Manager), elige Dyson Sphere Program y un perfil.
2. Busca **Jarvis Voice DSP** e instálalo (BepInEx viene con él).
3. **Start modded**. Las actualizaciones llegan por r2modman.

> **Jarvis Cortex** (el segundo mod, para conectar una IA a tu partida) todavía no está en Thunderstore:
> por ahora solo se instala con el launcher de GitHub. Jarvis funciona perfectamente sin él.

### Con GitHub

1. Descarga **[Jarvis.Launcher.exe](https://github.com/Zikfreed-Mods/Jarvis-DSP/releases/latest/download/Jarvis.Launcher.exe)**
   (página de versiones: [Releases](https://github.com/Zikfreed-Mods/Jarvis-DSP/releases)) y ejecútalo.
2. **Install Jarvis** (instalar Jarvis): elige el perfil de mods (si no hay ninguno, se crea un perfil «Jarvis»), luego
   «Jarvis only» (solo Jarvis) o «Jarvis + Cortex», e **Install**. Con el juego cerrado: el launcher se cierra unos segundos
   para instalar y luego vuelve.
3. **Play** (jugar). Más adelante, el mismo botón se convierte en **Update**.

![El launcher de GitHub](https://raw.githubusercontent.com/wiki/Zikfreed-Mods/Jarvis-DSP/images/launcher-github-es.png)

![La instalación](https://raw.githubusercontent.com/wiki/Zikfreed-Mods/Jarvis-DSP/images/installation-es.png)

## Ajustar la voz

El **Jarvis Launcher** (en la carpeta del mod, o di **«Jarvis, settings»**). Este es el de r2modman; el de GitHub tiene
además el botón de instalar y actualizar.

![El Jarvis Launcher](https://raw.githubusercontent.com/wiki/Zikfreed-Mods/Jarvis-DSP/images/launcher-es.png)

- **Idioma** de Jarvis: arriba (reconocimiento y respuestas).
- **Play** (jugar): inicia el juego con este perfil sin abrir r2modman.
- **Set up Jarvis** (configurar Jarvis), **Settings** (ajustes) y **How to use** (modo de empleo): ver más abajo.

**Set up Jarvis**: su nombre, su voz, el efecto de radio y una prueba del micrófono con unas frases. Hazla una vez:
el reconocimiento se acostumbra a tu voz durante esta prueba. No se graba nada.

![Set up Jarvis](https://raw.githubusercontent.com/wiki/Zikfreed-Mods/Jarvis-DSP/images/configurer-es.png)

**Settings** (ajustes):
- **Combat orders by voice** (órdenes de combate por voz): desmárcala si no quieres que toque la flota.
- **Open the launcher when the game starts** (abrir el launcher al iniciar el juego; salvo si lo iniciaste con «Play»).
- **Resume the last game at launch** (continuar la última partida): cuenta atrás de 10 s sobre «Continuar», se cancela con una tecla.
- **Open the command manual at each launch** (abrir el manual en cada inicio).
- **I play with a headset** (juego con auriculares): puedes responder «yes» o «no» sin esperar el pitido.
- **Desktop shortcut** (acceso directo en el escritorio), que puede iniciar el juego directamente (con Mayús pulsada: abre el launcher).
- **Check for updates when this window opens** (buscar actualizaciones al abrir): solo el launcher de GitHub (pregunta a GitHub).

![Settings](https://raw.githubusercontent.com/wiki/Zikfreed-Mods/Jarvis-DSP/images/parametres-es.png)

## Hablar con Jarvis

- Di **«Jarvis»**, espera el pitido corto y luego tu frase: **«Jarvis, power status»** (estado de la energía).
  Habla con normalidad, no hace falta gritar. También puedes decirlo todo de una vez.
- **Teclas** (al final de la configuración de teclas del juego): **hablar** (mantener para hablar sin decir «Jarvis»),
  **encender** y **apagar**. Por defecto: botón «atrás» del ratón = hablar, «adelante» = apagar, y luego encender.
  Apagado, «hablar» sigue funcionando: entonces solo escucha mientras pulsas.
- **Preguntas**: responde **«yes»** o **«no»**, sin repetir su nombre. Con auriculares, marca en los Settings
  «I play with a headset»: puedes responder mientras habla.
- **«Jarvis, stop»** lo calla. **«Jarvis, pause»**: solo espera **«Jarvis, wake up»**
  (útil para hablar con otra persona).
- **«Jarvis, open the manual»**: todos los comandos en tu navegador, con un buscador.

## Los anuncios

Jarvis también habla sin que se lo pidas. Elige cuáles en las opciones del juego, pestaña **Jarvis** (esenciales, importantes o todos).
- **Alertas del juego**: ataque en tierra o en el espacio, relé que llega, escudo planetario caído, semilla que se acerca,
  edificio destruido, veta o pozo de petróleo agotado.
- **Vuelo**: salto warp iniciado y tiempo de vuelo, paradas para recargar, llegada, peligro en la ruta, combustible del mecha.
- **Combate**: flota enemiga en camino y tiempo hasta el contacto, fin del ataque, informe corto, pérdidas, objetivos terminados
  («What do we attack?» = ¿Qué atacamos?), flota a bordo.
- **Semillas**: una semilla sale, a tiro, nos hemos pasado, destruida, y los pitidos para cortar el warp.
- **Limpieza**: planeta limpio, sistema limpio, siguiente objetivo de la purga.
- **Obras**: producción en marcha, pavimentado terminado o detenido.

## Ajustes y archivos

- **Opciones del juego, pestaña Jarvis**: volumen, anuncios, vetas agotadas, órdenes de combate, un botón hacia la ventana de la voz.
- **Launcher**: voz y micrófono (Set up Jarvis), Settings (ver más arriba).
- Tus archivos: `%APPDATA%\Jarvis DSP` (ajustes, registros, manual). Nunca se graba sonido.
  Allí, `08 Réglages.txt` contiene todos los ajustes, incluso los que no tienen botón (llevar un registro, umbral de reconocimiento…).

## ¿Un problema?

- **No entiende**: repite la prueba del micrófono (Set up Jarvis), habla más cerca del micrófono, comprueba que el
  reconocimiento de voz de Windows está instalado para el idioma elegido. Con auriculares no se oye a sí mismo.
- **No responde nada**: ¿se inició el juego con el perfil que contiene a Jarvis?
- **«Windows protegió su PC»**: ver Instalar, más arriba.
- **Informar de un error**: abre un issue en [GitHub](https://github.com/Zikfreed-Mods/Jarvis-DSP/issues) con
  `JarvisVoix.log` y el registro del día (`Historique\<partida>\Commandes <día>.txt`), ambos en `%APPDATA%\Jarvis DSP`.
  Escribe en español, no hay problema.
