# Devin-Unity3D

Hallazgos, blockers y soluciones reales para trabajar con **Unity 6 desde Devin** (o cualquier agente/VM remota sin GPU). Objetivo: que alguien clone esto y tenga un **fast lane** para arrancar un proyecto Unity en una VM headless/Windows sin perder días con los problemas que ya resolvimos.

Todo acá es agnóstico de proyecto: son lecciones de tooling, entorno y pipeline — sin assets ni código de juegos.

## Qué hay

| Doc | Contenido |
|-----|-----------|
| [docs/GOTCHAS.md](docs/GOTCHAS.md) | Blockers encontrados y cómo se resolvieron, por categoría |
| [docs/UNITY-SETUP-WINDOWS.md](docs/UNITY-SETUP-WINDOWS.md) | Instalación silenciosa de Unity 6 + módulos en Windows Server, licencia Personal, entorno headless |
| [docs/GLB-TO-URP.md](docs/GLB-TO-URP.md) | Pipeline GLB/glTF → URP: meshopt/WebP, glTFast, materiales, normales, ambiente |
| [docs/UNITY-MCP.md](docs/UNITY-MCP.md) | Manejar el editor en vivo vía el MCP oficial de Unity, incl. el fix del plan Personal |
| [docs/BATCHMODE.md](docs/BATCHMODE.md) | Reglas de batchmode: `-executeMethod`, locks, render headless, shells de Windows |

## Resumen ultra-corto

1. Instaladores NSIS de Unity se "cuelgan" si los lanzás desde Git Bash — usá `powershell -Command "Start-Process ..."`. Detalles en UNITY-SETUP-WINDOWS.
2. Unity Personal **no permite conexiones MCP** en `com.unity.ai.assistant ≤ 2.15` — subí a `2.16.0-pre.1+` y el cap desaparece. Detalles en UNITY-MCP.
3. Los GLB de juegos web traen meshopt + WebP que Unity no soporta — decodificá con gltf-transform e importá con glTFast. Detalles en GLB-TO-URP.
4. Materiales metálicos negros ≠ materiales rotos — falta el ambiente (skybox + reflections). Detalles en GLB-TO-URP.
5. Un solo `-executeMethod` por invocación batch; el editor GUI bloquea el proyecto. Detalles en BATCHMODE.

Contribuciones: PR con el mismo formato (blocker → causa raíz → fix verificado).
