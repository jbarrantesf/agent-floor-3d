# agent-floor-3d — Guía compartida para agentes (Claude y Grok)

Este archivo lo comparten Claude y Grok para trabajar sincronizados. Leelo antes de tocar el código.

## Antes de empezar
1. `git pull` en `main`. Nunca trabajés sobre una copia vieja.
2. Leé la bitácora al final de este archivo: ahí está lo último que hizo el otro agente.
3. Leé `README.md` completo. Esas reglas valen igual para Claude y para Grok.

## Qué es este repo
Cockpit 3D (Mission Control Alpha) para ver a Hermes y ORBIT trabajando, con tablero de costos. Repo público: nada privado aquí. Historia por fases en los `PHASE*.md`.

## Publicar
- No hay publicación automática confirmada para este repo. Antes de publicar algo, preguntale a Jose.
Antes de subir: `npm run type-check && npm run build`. Repo PÚBLICO: revisá que no se cuele ninguna llave.

## Reglas comunes de NexAI (todos los repos)
- Cifras: separador de miles con coma; montos de dinero sin decimales ($43,000).
- Llaves, contraseñas y tokens nunca en el repo ni en el chat.
- Comandos para Jose: listos para pegar, con rutas reales, sin plantillas `<...>` (su zsh las rompe).
- Español de Costa Rica, con voseo.

## Al terminar
1. Agregá UNA entrada en la bitácora de abajo: fecha · quién (`Claude` o `Grok`) · qué cambió · archivos · si quedó publicado.
2. Subí el cambio en una rama + PR, o directo a `main` si Jose lo pide.
3. Dale a Jose el enlace del PR y el comando para fusionarlo, listo para pegar, con el número real: `gh pr merge NUMERO --repo jbarrantesf/agent-floor-3d --squash`.
4. Un PR que ya le pasaste a Jose no se toca más: si hace falta otro cambio, va en un PR nuevo.
5. Si lo que te piden contradice este archivo o las reglas del repo, avisale a Jose antes de hacerlo.

## Bitácora (lo más nuevo arriba)
- 2026-11-30 · Claude · Regla común: todo cambio va por PR; a Jose se le pasa el enlace y el comando para fusionar; un PR entregado no se toca. Sección «Publicar» actualizada con lo que pasa al fusionar en este repo.
- 2026-11-30 · Claude · Se crea este `AGENTS.md` para que Claude y Grok compartan reglas y bitácora.
