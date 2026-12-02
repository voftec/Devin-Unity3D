# Gotchas y blockers — Unity 6 en VM Windows headless

Cada entrada: blocker → causa raíz → fix verificado.

## Instalación / entorno

### Instaladores NSIS de Unity "colgados" en Git Bash
- **Síntoma**: `UnitySetup64.exe /S` y el instalador del módulo iOS corren minutos sin crear archivos; parecen colgados.
- **Causa**: Git Bash (MSYS) corrompe argumentos tipo `/S` (los convierte en paths) — el instalador abre en modo interactivo esperando input que nunca llega. Lo mismo con strings JSON que pierden backslashes.
- **Fix**: lanzar con `powershell -Command "Start-Process '<exe>' -ArgumentList '/S','/D=C:\path'"`. Entra en minutos. Usar forward slashes en paths dentro de JSON.

### Licencia Personal pide 2FA
- **Síntoma**: `Unity Hub login` o primer launch pide código por email.
- **Causa**: Unity ID exige verificación en dispositivo nuevo.
- **Fix**: pedir el código al usuario, ingresarlo en Hub (marcar "remember this device"). La licencia Personal gratis queda activada después.

### Sin GPU: render por software
- **Síntoma**: VM Windows Server sin driver GPU → Unity usa d3d12 WARP.
- **Efecto**: render funciona pero lento; sirve para headless, no para editor fluido.
- **Fix**: ninguno necesario — funciona. Para editor interactivo, una VM con GPU ayuda.

## Editor / MCP

### "Connection revoked" / CapacityLimit en Unity MCP
- **Síntoma**: el bridge corre, el cliente aparece aceptado, pero toda llamada devuelve `Connection revoked` y "Up to 0 direct connections allowed".
- **Causa**: `com.unity.ai.assistant ≤ 2.15` limita conexiones MCP según el plan: **Personal = 0**. No es un bug de conexión ni de aprobación.
- **Fix**: subir el paquete a **2.16.0-pre.1+** (changelog: "MCP and gateway connections are no longer capped or gated by entitlement limits"). Verificado con 2.18.0-pre.2 — funciona en plan Personal gratis. Detalles en [UNITY-MCP.md](UNITY-MCP.md).

### `Unity_RunCommand` no compila
- **Causa**: contrato estricto.
- **Fix**: la clase debe ser `internal class CommandScript : IRunCommand` con `public void Execute(ExecutionResult result)`; usar `result.Log(...)`.

## Assets / render

### GLB no importa
- **Causa**: extensiones **requeridas** `EXT_meshopt_compression` y `EXT_texture_webp` no soportadas por glTFast/Unity.
- **Fix**: `gltf-transform meshopt` + conversión WebP→PNG; importar con `com.unity.cloud.gltfast`. Ver [GLB-TO-URP.md](GLB-TO-URP.md).

### Rider/mesh renderiza negro o sin luz difusa
- **Causa**: normales hacia adentro — three.js lo oculta con `doubleSided`; el juego web incluso llama `computeVertexNormals()` al cargar.
- **Fix**: clonar mesh, negar `mesh.normals`, `RecalculateTangents()`, persistir `.asset`, asignar a `smr.sharedMesh`. NO invertir winding (rompe la geometría).

### Textura embebida del GLB renderiza negro en URP
- **Fix**: extraer el atlas a PNG externo (`Assets/Art/*_basecolor.png`), bindear a `_BaseMap`. Para look flat tipo web, `URP/Unlit`.

### Metales/materiales "sin color"
- **Causa**: no son los materiales — three.js refleja un cielo brillante que en Unity no existe.
- **Fix**: `Skybox/Procedural` + `RenderSettings.ambientMode=Skybox` + `defaultReflectionMode=Skybox` + `DynamicGI.UpdateEnvironment()`. Antes de tocar colores, grep el código web: si el juego no recolorea, los materiales authored son correctos.

### glTF doubleSided → faces invisibles
- **Fix**: `_Cull = 0` en los materiales URP convertidos.

## Batchmode

- Un solo `-executeMethod` por invocación de `Unity.exe`.
- No corre mientras el editor GUI tenga el project lock.
- Render headless: `RenderTexture` → `cam.Render()` → `tex.ReadPixels` → `EncodeToPNG` → `File.WriteAllBytes`.
- Más en [BATCHMODE.md](BATCHMODE.md).
