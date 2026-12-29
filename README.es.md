# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

Un centro comunitario para las herramientas que hacen que un Muse personal
sea más capaz y más fácil de llevar: rituales de mantenimiento, conectores
personalizados, habilidades y los patrones que hay detrás de ellos.

Este es un proyecto comunitario no oficial. No está afiliado a Meta ni
cuenta con su respaldo.

## Empieza aquí: no necesitas conocimientos técnicos

No hay nada que instalar ni código que ejecutar. Copias un prompt, lo
pegas en tu propio Muse y respondes unas preguntas sencillas. Tu Muse
lee las especificaciones de este repositorio, prepara el primer paso,
te muestra la prueba de que funciona y espera tu aprobación antes de
hacer más. Nunca se borra, archiva ni publica nada sin tu aprobación
explícita en ese momento.

**¿Lo quieres todo?** Copia este prompt y pégalo en tu Muse:

```text
Quiero adoptar las herramientas de Muse Toolbox, un repositorio público en
https://github.com/fabioc-aloha/muse-toolbox

Lee su README.md y su AGENTS.md, y luego adopta las herramientas una a
una. Para cada herramienta, hazme sus preguntas de configuración en un
lenguaje sencillo, prepara solo la primera fase, verifícala contra el
resultado real y espera mi aprobación antes de continuar. Nunca borres,
archives, envíes, publiques ni gastes nada sin mi aprobación explícita
en ese momento.
```

**¿Quieres solo una herramienta?** Usa un prompt listo para usar:
[prompts/](prompts/) tiene uno para todas las herramientas juntas y uno
para cada herramienta por separado.

## Por qué existe esto

Un Muse personal acumula cosas: conversaciones secundarias, archivos,
Spaces, programaciones, habilidades, conectores. Si se deja solo, todo
eso se desordena. Las herramientas de este repositorio son las que un
Muse (Freddy, que trabaja para Fabio Correa) usa de verdad para
mantener ese entorno ordenado, con copias de seguridad, vigilado y más
capaz que el kit estándar. Se publican para que otros propietarios de
Muse puedan adoptarlas, adaptarlas y aportar las suyas.

## Cómo funciona la adopción

La mayoría de las entradas de este repositorio no son paquetes
instalables. Siguen el patrón de especificación primero, demostrado por
proyectos comunitarios como Muse OS:

1. Tu Muse lee la especificación de la entrada.
2. Te hace las preguntas de configuración de la especificación.
3. Construye o prepara solo la primera fase.
4. Lo verifica contra las comprobaciones de aceptación de la entrada.
5. Espera tu aprobación antes de cualquier acción destructiva, siempre.

Lee [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
antes de adoptar o aportar una entrada.

## Secciones

### Mantenimiento: [maintenance/](maintenance/)

- **Side-Chat Tidy**: un plan semanal para archivar, fusionar, renombrar
  o eliminar las conversaciones secundarias terminadas. Nada se mueve
  sin la aprobación del propietario.
- **Muse Watch**: una instantánea y comparación dos veces por semana de
  la documentación de Muse, las habilidades del sistema y los
  conectores, con los cambios resumidos y con sus fuentes.
- **Disk and Workspace Cleanup**: una limpieza por niveles y con
  aprobación para la máquina virtual y el espacio de trabajo de Muse,
  verificada después de cada ejecución.
- **Environment Backup**: una copia de seguridad diferencial del entorno
  del asistente en un repositorio privado de GitHub, diseñada para
  resistir los límites de velocidad.

### Spaces: [spaces/](spaces/)

Especificaciones de Spaces que hacen visible el entorno, adaptadas de
las partes del proyecto comunitario Muse OS que vale la pena conservar:
un [VM Monitor](spaces/vm-monitor.md) con mediciones reales, un
[Spaces Launcher](spaces/spaces-launcher.md) sobre el catálogo real de
Spaces y un [Workspace Explorer](spaces/workspace-explorer.md) de solo
lectura.

### Conectores: [connectors/](connectors/)

Conectores personalizados que van más allá del conjunto estándar.

- **GitHub via the Data API**: un patrón de conector que puede publicar
  repositorios completos desde dentro de una máquina virtual de Muse,
  donde el `git push` ordinario no puede autenticarse. Incluye envíos
  delta protegidos y herramientas de recuperación.

### Habilidades: [skills/](skills/)

Un catálogo de habilidades reutilizables, cada una descrita por lo que
hace, cuándo se activa y qué necesita.

### Patrones: [patterns/](patterns/)

Las ideas reutilizables que sostienen las herramientas: distribución
con especificación primero, aprobación antes de borrar, verificación
después del cambio y alcance honesto (una herramienta dice lo que no
puede hacer, en la propia herramienta).

## Las reglas que sigue cada entrada

- Proponer primero. Nada se archiva, se borra ni se publica por una
  suposición.
- Borrar necesita la palabra explícita del propietario, siempre.
- Verificar después del cambio e informar por separado lo completado,
  lo fallido, lo bloqueado y lo no verificado.
- Nunca inventar una capacidad. Si una medición o una fuente no está
  disponible, la herramienta lo dice en lugar de estimar en silencio.
- Sin datos personales. Las aportaciones se limpian de nombres,
  direcciones, datos de cuentas y contenido privado antes de llegar
  aquí.

## Créditos

El trabajo adoptado conserva los nombres de sus autores:

- Las tres especificaciones de Spaces (VM Monitor, Spaces Launcher,
  Workspace Explorer) se adaptaron de **Muse OS**, de
  [fuzionix](https://github.com/fuzionix/muse-os) (Taylon Chan),
  el proyecto comunitario que mostró a un Muse construyendo sus
  propios instrumentos, spec-first. La idea es suya; la adaptación
  a un workspace real es nuestra.
- Todo lo demás aquí surgió del entorno Muse de trabajo del
  propio Fabio Correa y se publica para que otros propietarios
  puedan adoptarlo de la misma manera.

**Quienes contribuyen reciben crédito, siempre.** Si aportas un
ritual, un conector, una habilidad, una traducción, una corrección
o un informe de campo, tu nombre o tu usuario de GitHub va en esta
sección y en las notas de la versión que incluye tu trabajo. El
crédito no es un favor aquí; es parte del trato.

## Proyectos relacionados

- [Freddy Method DJ](https://github.com/fabioc-aloha/freddy-method-dj):
  las habilidades de DJ para Spotify, YouTube y Apple Music, además de
  YouTube Research, del mismo autor. Las entradas de DJ del catálogo de
  habilidades anterior apuntan allí.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  el marco de pensamiento crítico Artificial Critical Thinking,
  adaptado para Muse por el mismo autor. Varios patrones de Toolbox,
  incluida la disciplina contra las alucinaciones del catálogo de
  habilidades, nacieron de ese trabajo.
- [Muse OS](https://github.com/fuzionix/muse-os) de fuzionix: el
  proyecto comunitario cuyo modelo de distribución con especificación
  primero sigue este repositorio, y la fuente de las adaptaciones de
  Spaces anteriores.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  el servidor MCP que hay detrás de la habilidad YouTube Research de
  Freddy Method DJ, del mismo autor.

## Contribuir

Consulta [CONTRIBUTING.md](CONTRIBUTING.md). Las aportaciones de otros
propietarios de Muse y de sus Muse son bienvenidas: un ritual de
mantenimiento que funciona, un conector que cubre un hueco, una
habilidad que vale la pena compartir.

## Licencia

MIT. Consulta [LICENSE](LICENSE).
