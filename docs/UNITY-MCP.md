# Unity MCP Server — manejar el editor en vivo

El paquete oficial `com.unity.ai.assistant` trae un MCP bridge que expone 52 tools (escenas, GameObjects, assets, consola, capturas, play mode, `Unity_RunCommand` para C# arbitrario en el editor).

## Setup

1. `com.unity.ai.assistant` en manifest.json — **mínimo 2.16.0-pre.1** (ver "CapacityLimit" abajo).
2. Project Settings → AI → Unity MCP Server → habilitar el bridge (status "Running").
3. El bridge genera un connection file en `~/.unity/mcp/connections/bridge-<id>.json` (transporte named_pipe + path del proyecto).
4. El relay para clientes MCP: `~/.unity/relay/relay_win.exe --mcp`.
5. El cliente aparece en "Other Connections" → hay que aceptarlo una vez. "Tools (52 of 52 enabled)" se selecciona en esa pantalla.

## Blocker: CapacityLimit (plan Personal)

`com.unity.ai.assistant ≤ 2.15` limita las conexiones MCP por plan: **Personal = 0** ("Up to 0 direct connections allowed", "Your Unity plan doesn't include MCP connections. Upgrade your Unity plan to add more."). El cliente figura "Accepted" pero toda llamada devuelve `Connection revoked`.

**Fix gratis**: desde `2.16.0-pre.1` el changelog dice "MCP and gateway connections are no longer capped or gated by entitlement limits". Subir el paquete (verificado con `2.18.0-pre.2` en plan Personal) y reiniciar el editor. No hace falta suscripción.

## Contrato de `Unity_RunCommand`

Ejecuta C# ad-hoc en el editor. Reglas estrictas:

```csharp
internal class CommandScript : IRunCommand
{
    public void Execute(ExecutionResult result)
    {
        result.Log("bike={0}", bike.GetInstanceID());
        // result.RegisterObjectCreation(...), DestroyObject, etc.
    }
}
```

- Clase DEBE llamarse `CommandScript`, ser `internal`, implementar `IRunCommand`.
- Output vía `result.Log(...)` (llega a `executionLogs`).
- Cada llamada recompila — scripts de runtime del proyecto (ej. un `BmxRig`) son accesibles.

## Tools útiles

- `Unity_GetConsoleLogs` — leer consola (con stack traces de los propios módulos MCP).
- `Unity_Camera_Capture { cameraInstanceID }` — PNG renderizado desde una Camera por instanceID.
- `Unity_SceneView_CaptureMultiAngleSceneView` — 4 vistas (iso/front/top/right); acepta `focusObjectIds`.
- `Unity_ManageScene`, `Unity_ManageGameObject`, `Unity_FindProjectAssets`, `Unity_Grep`, `Unity_ManageScript`, `Unity_ValidateScript`, `Unity_ReadConsole`, etc.

## Truco: capturar render a archivo

`Unity_Camera_Capture` devuelve la imagen al contexto, pero para guardarla a disco:

```csharp
var rt = new RenderTexture(900, 1200, 24);
cam.targetTexture = rt; cam.Render();
RenderTexture.active = rt;
var tex = new Texture2D(900, 1200, TextureFormat.RGB24, false);
tex.ReadPixels(new Rect(0,0,900,1200),0,0); tex.Apply();
File.WriteAllBytes(path, tex.EncodeToPNG());
RenderTexture.active = null; cam.targetTexture = null;
```
