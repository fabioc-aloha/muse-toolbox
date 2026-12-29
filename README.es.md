# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

Un centro comunitario para las herramientas que hacen que un Muse personal sea más capaz y
más fácil de usar en el día a día: rituales de mantenimiento, conectores personalizados, habilidades y los
patrones que hay detrás de ellas.

Este es un proyecto comunitario no oficial. No está afiliado a Meta ni
cuenta con su respaldo.

## Por qué existe esto

Un Muse personal acumula cosas: chats secundarios, archivos, Spaces, programaciones,
habilidades, conectores. Si se deja solo, todo eso se desordena. Las herramientas de este repositorio son
las que un Muse (Freddy, que trabaja para Fabio Correa) ejecuta realmente para mantener
ese entorno ordenado, respaldado, vigilado y más capaz que el conjunto estándar
de herramientas. Se publican para que otros propietarios de Muse puedan adoptarlas, adaptarlas y
aportar las suyas.

## Cómo funciona la adopción

La mayoría de las entradas aquí no son paquetes instalables. Siguen el patrón de especificación primero
probado por proyectos comunitarios como Muse OS:

1. Tu Muse lee la especificación de la entrada.
2. Te hace las preguntas de configuración de la especificación.
3. Construye o configura solo la primera fase.
4. Verifica el resultado según las comprobaciones de aceptación de la entrada.
5. Espera tu aprobación antes de cualquier acción destructiva, siempre.

Lee [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
antes de adoptar o aportar una entrada.

## Secciones

### Mantenimiento: [maintenance/](maintenance/)

- **Side-Chat Tidy**: un plan semanal para archivar, integrar, renombrar o eliminar
  chats secundarios finalizados. Nada se mueve sin la aprobación del propietario.
- **Muse Watch**: una instantánea y una comparación dos veces por semana de la documentación de Muse,
  las habilidades del sistema y los conectores, con los cambios resumidos y con sus fuentes.
- **Disk and Workspace Cleanup**: una recolección de basura por niveles, sujeta a aprobación,
  para la máquina virtual y el espacio de trabajo de Muse, verificada después de cada ejecución.
- **Environment Backup**: una copia de seguridad diferencial del entorno del asistente
  en un repositorio privado de GitHub, diseñada para resistir los límites de velocidad.

### Conectores: [connectors/](connectors/)

Conectores personalizados que van más allá del conjunto estándar.

- **GitHub via the Data API**: un patrón de conector que puede publicar
  repositorios completos desde dentro de una máquina virtual de Muse, donde el `git push` ordinario no puede
  autenticarse. Incluye envíos delta protegidos y herramientas de recuperación.

### Habilidades: [skills/](skills/)

Un catálogo de habilidades reutilizables, cada una descrita por lo que hace, cuándo
se activa y qué necesita.

### Patrones: [patterns/](patterns/)

Las ideas reutilizables que sustentan las herramientas: distribución basada en la especificación primero,
aprobación antes de eliminar, verificación después de cada cambio y alcance honesto (una herramienta
dice lo que no puede hacer, en la propia herramienta).

## Las reglas de seguridad que sigue cada entrada

- Proponer primero. Nada se archiva, se elimina ni se publica por una suposición.
- La eliminación necesita la palabra explícita del propietario, siempre.
- Verificar después de cada cambio, e informar por separado lo completado, lo fallido, lo bloqueado y
  lo no verificado.
- Nunca inventar una capacidad. Si una medición o una fuente no está
  disponible, la herramienta lo dice en lugar de estimar en silencio.
- Sin datos personales. Las contribuciones se limpian de nombres, direcciones,
  detalles de cuentas y contenido privado antes de llegar aquí.

## Cómo contribuir

Consulta [CONTRIBUTING.md](CONTRIBUTING.md). Las contribuciones de otros
propietarios de Muse y de sus Muse son bienvenidas: un ritual de mantenimiento que funciona, un
conector que cubre un hueco, una habilidad que vale la pena compartir.

## Licencia

MIT. Consulta [LICENSE](LICENSE).
