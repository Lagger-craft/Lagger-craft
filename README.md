# 👋 ¡Hola! Soy Francisco

> Ingeniero en Informática (DuocUC) · Linux cuatro años · Self-hosting · IA aplicada desde la terminal

Busco **maximizar mi conocimiento antes de saltar a la siguiente tecnología** para comprenderla de verdad.
No tengo una larga hoja de servicios, pero tengo algo que considero igual de importante:
**curiosidad insaciable y la capacidad de aprender haciendo**.

Mientras tanto, mantengo mi propio servidor, experimento con IA local y documento todo lo que aprendo.

📄 **Curriculum / portafolio en formato web:** <https://lagger-craft.github.io/portfolio/>

---

## 🖥️ Lo que hago en mi tiempo

### Self-hosting & Servidores

Mantengo un servidor propio. Sostengo **tres stacks** —Immich, ImmichGallery y Syncthing— más el
**acceso remoto** con un servidor WireGuard propio, todo orquestado con Docker Compose:

- **[Immich](https://immich.app/)** — Alternativa self-hosted a Google Photos, con scripts propios de respaldo a un disco aparte y verificación del backup antes de confiar en él
- **ImmichGallery** — Servidor web en Flask para explorar y administrar ese Immich (álbumes, orden, filtros, subida con cola en background, borrado), con login propio, scrypt, CSRF, rate limiting y revalidación SSRF en cada request. Reemplazó al reproductor de música web que mantenía antes
- **IA en la terminal** — Trabajo con modelos de IA **exclusivamente desde la terminal**: uso **Gentle-Shell** sobre el agente **Pi**, con la API key del plan pago **OpenCode Go** como proveedor. Su configuración **gentleman programming** es un set de reglas de trabajo que le agregué: planificar por tareas, delegar en subagentes y revisar antes de cerrar (antes usaba OpenCode como agente). Reparto así:
  - `Qwen3.8-flash` → **orquestador**, la sesión principal que planifica y cierra
  - `glm-5.3-flash` → trabajo delegado acotado (exploración, edición puntual, verificación)
  - `mimo-v2.6-flash` → apoyo cuando conviene por costo o respuesta, y los lentes de revisión automática
  - modelos locales vía [Ollama](https://ollama.com/) cuando no tienen que salir de la máquina

  Dejé de lado las interfaces web para IA (OpenWebUI) y el plan de Xiaomi con `mimo-v2.6-pro`: el terminal es donde puedo automatizar, versionar y medir
- **Syncthing** — Sincronización de archivos entre los dispositivos de la casa y el servidor, con la GUI escuchando solo en el propio host
- **Pipelines personalizados** — Scripts en Python que extienden el flujo de trabajo con IA (filtros, funciones, integraciones)
- **[Tailscale](https://tailscale.com/)** — VPN para acceso seguro remoto a todos los servicios
- **WireGuard propio (wg-easy)** — Estoy migrando el acceso remoto a un servidor WireGuard con panel propio + DDNS, para que los dispositivos lleguen a los servicios **sin importar la red ni la dirección IP** desde la que estén

Los stacks tienen que volver solos después de un reinicio y sobre cualquier montaje. Para **self-hosting prefiero systemd** (units y timers declarativos para levantar, respaldar y reenganchar después del reboot): binds con
`create_host_path: false` para que compose falle claro en vez de crear carpetas vacías, reintentos
mientras la interfaz de red no tiene dirección; y cuando el host es Void Linux, la adaptación a
**runit** con puertas de montaje y de red que fallan cerrado antes de tocar la base de datos.

### 🐧 Linux

**Cuatro años de uso diario como sistema principal**, pasando por las distros que más tiempo me
duraron: **Arch Linux, CachyOS, Nobara, Fedora, Linux Mint, Ubuntu**. También probé **Void Linux** y
sabores inmutables como **Bazzite**.

Cada cambio tuvo un criterio, no es coleccionismo:

| Distro | Qué me llevó a cambiar |
| --- | --- |
| Ubuntu · Fedora | La **telemetría**: necesitaba un sistema sin servicios de reporte saliendo de la máquina |
| Linux Mint | **No marcaba una diferencia real frente a Windows en el uso diario**: el escritorio venía resuelto y no permitía intervenir las capas que quería entender |
| Nobara · Bazzite (inmutables) | Su **arquitectura no es personalizable**; el sistema fixeado choca con la forma en que armo mi entorno |
| Void Linux | Me **convenció su modelo de servicios**: consumo bajo y runit/dinit mucho más livianos que systemd. Los stacks de servidor los adapté a runit, pero para self-hosting sigo prefiriendo systemd |
| CachyOS | Volví porque el trabajo que hago pide **systemd completo**: los stacks se sostienen con units y timers, y hay software cuyo soporte está atado a systemd (entre él, entretenimiento interactivo que exige validación a nivel de kernel). CachyOS me da eso sin salir del ecosistema Arch |

Me quedo con **Arch y sus derivadas**: se construyen a mano y obligan a entender lo que hay debajo del escritorio.

**Uso Wayland como base.** En el día a día uso **Hyprland** y **KDE Plasma 6**; **Niri** y **Umbriel** están en evaluación. La asistente que mantengo ([Ana](https://github.com/Lagger-craft/Ana)) está
probada a diario sobre kwin_wayland y también corre en Hyprland y Niri.

### 🛡️ Ciberseguridad

No trabajo solo con IA: tengo una base formada en seguridad, que es la parte que sostiene una web,
una app de escritorio o un servidor bien montado.

- **Ciberseguridad y Privacidad 101 / 202 / 303** — Hixec
- **Detección y Protección contra Malware** — Hixec
- **Redes para Hacking Ético** — Hixec
- **Título de Ingeniero en Informática** — Instituto Profesional DuocUC (nota de titulación 5,6, en la escala chilena de 1 a 7)

Las constancias están publicadas en el [portafolio](https://lagger-craft.github.io/portfolio/#ciberseguridad)
como imágenes de referencia, con los datos personales y los códigos de validación cubiertos; los
archivos originales se adjuntan junto con el CV cuando se necesita verificarlos.

### 📚 Lo que aprendo y documento

Tengo un vault de notas donde registro todo lo que voy aprendiendo. No son apuntes genéricos — son
guías prácticas que escribo para mi yo del futuro (y para quien quiera leerlas):

- 🐧 **Linux** — Arch Linux y derivadas, comandos esenciales, gestión de servicios con systemd y también con runit
- 🐳 **Docker** — instalación, composición de servicios, redes entre stacks, troubleshooting
- 🖥️ **Wayland** — compositores e interacción con el escritorio desde la terminal
- ⚡ **JavaScript** — engines (V8, SpiderMonkey), JIT/AOT, tipado dinámico, performance
- 📚 **Y más** — cada tema nuevo se convierte en nota documentada

---

## 🧰 Proyectos

| Proyecto | Estado |
| --- | --- |
| **[Ana](https://github.com/Lagger-craft/Ana)** — asistente virtual con voz, visión y overlay para Linux/Wayland | 🟢 Activo |
| **[OfertasTelefonos](https://github.com/Lagger-craft/OfertasTelefonos)** — tracker local de precios de reacondicionados, solo stdlib | 🟢 Activo |
| **mi_boleta** — Flutter: OCR de boletas chilenas, 100% local | 🟡 Beta cerrada previa a Play Store, funcional en celular · repositorio privado, demo y código a solicitud |
| **ImmichGallery** — galería web sobre Immich (Flask) | 🔵 Corriendo en mi servidor, repo todavía privado |
| **[mango-desktop](https://github.com/Lagger-craft/mango-desktop)** — setup MangoWM + Quickshell | ⚪ Sin mantenimiento (migré a Hyprland), queda como referencia |

Algunos proyectos todavía no están públicos: se están desarrollando en repos privados y se suman
cuando tienen código que valga la pena mostrar.

---

## 📝 Filosofía de aprendizaje

No me conformo con que "funcione". Necesito entender **por qué** funciona.

Si instalo Docker, quiero saber cómo levanta un contenedor. Si uso React, quiero entender qué pasa
con el Virtual DOM. Si corro un modelo de IA local, quiero saber cómo se conecta todo.

Esa obsesión por entender las capas inferiores es lo que me diferencia.

---

> *"Arch no se instala, se construye. Y una vez que lo construís, entendés cómo funciona una computadora de verdad."*
