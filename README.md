# second_brain

Scripts y configuración de un «segundo cerebro» en Linux con notas en Markdown: captura rápida, búsqueda, tareas y calendario sincronizados por CalDAV, y publicación con Hugo.

> Está hecho a medida de un equipo concreto (Arch, awesomeWM, Doom Emacs). Tómalo como punto de partida.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/second_brain_planificator/)

## Instalación

```bash
git clone https://github.com/volteret4/second_brain_planificator.git && cd second_brain_planificator
```

Sigue [INSTALL.md](INSTALL.md): dependencias, secretos cifrados con SOPS y configuración de cada programa. Revisa las rutas antes de ejecutar nada, porque muchas son propias del equipo original.

## Uso

La [guía de uso](GUIA.md) reúne los atajos de teclado y el flujo de tareas, notas, búsqueda y sincronización. Los más usados:

| Tecla | Acción |
|---|---|
| `Super+Shift+t` | Tarea rápida |
| `Super+Ctrl+t` | Tarea con Emacs |
| `Super+Ctrl+e` | Evento con fecha |
| `Super+Shift+e` | Evento rápido |

Más contexto en [DOC.md](DOC.md) y [PLAN.md](PLAN.md).
