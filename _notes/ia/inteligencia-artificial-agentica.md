---
title: Inteligencia artificial agéntica
date: 2026-11-25
layout: note
notebook: IA
resumen: "Que son las inteligencias artificiales basadas en agentes"
color: "--cuaderno-azul-verdoso"
toc: true
---

La IA agéntica es un enfoque de inteligencia artificial en el que los sistemas actúan de forma autónoma para cumplir un objetivo, dividiéndolo en pasos, usando herramientas externas y adaptándose sobre la marcha con poca supervisión humana. A diferencia de una IA generativa tradicional —que espera un prompt y responde con texto o contenido—, un sistema agéntico planifica y ejecuta acciones de principio a fin.

Cómo funciona y en qué se diferencia

• De pedir a delegar: En lugar de decirle «redáctame un correo» o «búscame opciones», le marcas un meta y el sistema decide qué pasos dar, consulta datos y ejecuta las tareas necesarias.
• Ciclo continuo: Suele percibir información de su entorno, razonar qué hacer, actuar mediante herramientas (APIs, bases de datos, calendarios, software) y revisar resultados para corregir el rumbo si algo falla.
• IA agéntica vs. agente de IA: Un agente de IA es una pieza o componente de software enfocado en una función; la IA agéntica (o sistema agéntico) es el conjunto y la forma de coordinar uno o varios agentes para completar procesos complejos. Como explican desde IBM y Mecalux, estos sistemas pueden orquestar distintos modelos, herramientas y agentes para lograr metas concretas.

Ejemplos de uso habituales

• Productividad y viajes: Investigar opciones, comparar precios, coordinar agendas y preparar reservas encadenando varios pasos.
• Atención al cliente y soporte: Revisar el historial de un pedido o incidencia, consultar políticas o sistemas internos y resolver o escalar el caso sin que un humano tenga que copiar y pegar entre pantallas.
• Marketing, ventas y operaciones: Segmentar audiencias, programar campañas o revisar inventario y logística para detectar cuellos de botella.
• Desarrollo de software: Planificar cambios, escribir y probar código o revisar fallos dentro de un flujo de trabajo guiado por objetivos.


---

## Un equipo de desarrollo con 4 agentes de IA"

> Apuntes a partir de [este short de YouTube](https://www.youtube.com/shorts/gsH0_0gB4IY). Los modelos están actualizados respecto al vídeo.

### La idea

Se pueden coordinar cuatro agentes especializados para que funcionen como un equipo de desarrollo y saquen adelante funcionalidades sin supervisión continua, por ejemplo mientras duermes.

### Los cuatro agentes

| Agente | Qué hace | Modelo |
|---|---|---|
| **Planificador** (*planner*) | Convierte una petición vaga en una especificación detallada: rutas exactas de los archivos, firmas de las funciones y casos límite. | Opus 5.6 |
| **Programador** (*coder*) | Lee la especificación y construye exactamente lo que dice. | Sonnet 5.6 |
| **Tester** | Lee el código y escribe pruebas para el camino feliz (*happy path*) y los casos límite. | No lo indica |
| **Revisor** (*reviewer*) | Lee la especificación y los cambios, ejecuta `git diff` y da un veredicto antes de que se toque la rama principal. No puede editar código. | No lo indica |

**Por qué esos modelos:** la calidad del plan marca el techo de todo lo demás, así que conviene un modelo potente para planificar. El programador ya recibe el camino de implementación definido, así que puede usar uno más barato.

Según el vídeo, el revisor es la pieza más importante del sistema.

<img width="800" alt="flujo-agentes" src="https://github.com/user-attachments/assets/2f21be68-a3f1-4201-9176-920145fa7ea9" />

### Cómo se comunican

Cada agente escribe en una carpeta compartida, `.pipeline/`, y el siguiente lee de ella. Así cada uno tiene el contexto del anterior.

- El planificador genera `.pipeline/specs.md`, que lee el programador.
- El programador deja constancia en `.pipeline/changes.md`, que leen los siguientes.

### Orquestación con un solo comando

Se crea un único comando *slash* (`/comando`) que encadena a los cuatro:

```
petición → planificador → programador → tester → revisor
```

Ejemplo de petición: «añade un límite de peticiones (*rate limiting*) al endpoint de inicio de sesión».

### Conceptos clave

- **Especialización:** cada agente tiene una única responsabilidad.
- **Contexto mediante archivos:** el traspaso de información queda escrito y se puede revisar.
- **Modelo según la tarea:** el caro para planificar, el barato para ejecutar.
- **Permisos mínimos:** quien revisa no modifica.

### Mejoras sobre la propuesta del vídeo

1. **Ejecutar las pruebas**, no solo escribirlas, y guardar el resultado en `.pipeline/tests.md`.
2. **Cerrar el bucle:** si el revisor rechaza, se vuelve al programador, como máximo dos veces.
3. **Aprobar el plan** antes de programar.
4. **No fusionar automáticamente:** trabajar en una rama aparte y hacer el *merge* a mano.
5. **Vigilar el «solo lectura»:** con acceso a la terminal, el revisor podría modificar archivos. Conviene limitar los comandos en los permisos.
6. **Simplificar en tareas pequeñas:** basta un agente que programe y otro que revise.

Con la aprobación del plan, el sistema deja de ser totalmente desatendido: te espera antes de programar.

### Ejemplo en Claude Code

Los alias `opus` y `sonnet` evitan fijar una versión concreta del modelo.

`.claude/agents/planner.md`

```markdown
---
name: planner
description: Convierte una petición en una especificación detallada
tools: Read, Grep, Glob, Write
model: opus
---
Analiza el código y escribe .pipeline/specs.md con rutas exactas,
firmas de funciones y casos límite. No modifiques el código.
```

`.claude/agents/coder.md`

```markdown
---
name: coder
description: Implementa la especificación aprobada
tools: Read, Grep, Glob, Edit, Write, Bash
model: sonnet
---
Implementa exactamente .pipeline/specs.md. Si existe .pipeline/review.md,
corrige lo que señala. Anota los cambios en .pipeline/changes.md.
```

`.claude/agents/tester.md`

```markdown
---
name: tester
description: Escribe y ejecuta las pruebas de los cambios
tools: Read, Grep, Glob, Edit, Write, Bash
model: sonnet
---
Lee specs.md y changes.md en .pipeline/. Escribe pruebas del camino
feliz y los casos límite, ejecútalas y guarda el resultado en
.pipeline/tests.md. No cambies el código de la aplicación.
```

`.claude/agents/reviewer.md`

```markdown
---
name: reviewer
description: Revisa los cambios y da un veredicto
tools: Read, Grep, Glob, Bash
model: opus
---
Lee los archivos de .pipeline/ y revisa git status y git diff.
No modifiques nada. Responde APROBADO o RECHAZADO, con los motivos.
```

`.claude/commands/feature.md`

```markdown
---
description: Desarrolla una funcionalidad con el equipo de agentes
---
Petición: $ARGUMENTS

1. Crea una rama nueva y borra los archivos anteriores de .pipeline/.
2. Usa el agente planner.
3. Muéstrame el plan y espera mi aprobación.
4. Usa el agente coder y después el agente tester.
5. Usa el agente reviewer y guarda su veredicto en .pipeline/review.md.
6. Si es RECHAZADO, repite los pasos 4 y 5, como máximo dos veces.
7. Resume el resultado. No hagas merge.
```

Uso: `/feature añade un límite de peticiones al inicio de sesión`

Documentación: [subagentes](https://code.claude.com/docs/en/sub-agents) y [comandos](https://docs.claude.com/en/docs/claude-code/slash-commands).

### ¿Dónde se ejecutan y dónde «viven» los agentes?

<img width="800" alt="donde-viven" src="https://github.com/user-attachments/assets/d1c9c233-0a87-4dda-b7d6-ab7c8a28823d" />

Los agentes no son programas que estén siempre encendidos. **Cada uno es un archivo de texto** con sus instrucciones. Claude Code lo invoca, trabaja en un contexto propio, devuelve el resultado y termina.

```
mi-proyecto/
├── .claude/
│   ├── agents/      ← los agentes
│   └── commands/    ← el comando /feature
├── .pipeline/       ← lo que se pasan entre ellos
└── (el código)
```

- **Claude Code** corre en tu ordenador: lee y edita archivos y ejecuta comandos.
- **Los modelos** corren en los servidores de Anthropic y reciben las instrucciones y las partes del código que necesitan.
- **Git:** conviene guardar `.claude/` en el repositorio y añadir `.pipeline/` al `.gitignore`.

#### ¿Hace falta un ordenador dedicado?

No. Sirve tu ordenador de siempre. Para tareas largas tiene que seguir encendido, sin suspenderse y con internet, y el agente puede quedarse parado si necesita un permiso.

Si no quieres depender de él, [Claude Code en la web](https://code.claude.com/docs/en/claude-code-on-the-web) trabaja en la nube sobre un repositorio de GitHub. Un equipo dedicado solo interesa si quieres agentes funcionando a menudo con acceso a algo físico, como una placa conectada por USB, o mantenerlos separados de tus archivos personales.
