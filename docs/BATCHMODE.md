# Batchmode y render headless en Windows

## Reglas

```powershell
& "C:\Program Files\Unity <ver>\Editor\Unity.exe" -batchmode -projectPath "C:/ruta/proyecto" -executeMethod Clase.Metodo -quit -logFile "C:/ruta/log.txt"
```

- **UN solo `-executeMethod` por invocación.** Para varios pasos, encadenar invocaciones o hacer un método que orqueste.
- El editor GUI abierto **bloquea el proyecto** — batchmode falla hasta cerrarlo (y viceversa).
- Siempre `-logFile` explícito: es la única forma de ver errores.
- El log tarda en flushear; esperar a que el proceso salga antes de leerlo.

## Shell: Git Bash miente

- MSYS corrompe args tipo `/S` (instaladores NSIS) y strings JSON con backslashes.
- Usar `powershell -Command "Start-Process ..."` para lanzar Unity/instaladores, o llamar al `.exe` directo desde `exec` con argumentos simples.
- Paths con forward slashes dentro de JSON/args.

## Render headless a PNG

Sin Game view ni GPU real (WARP software):

```csharp
var rt = new RenderTexture(w, h, 24);
cam.targetTexture = rt;
cam.Render();
RenderTexture.active = rt;
var tex = new Texture2D(w, h, TextureFormat.RGB24, false);
tex.ReadPixels(new Rect(0, 0, w, h), 0, 0);
tex.Apply();
File.WriteAllBytes(path, tex.EncodeToPNG());
RenderTexture.active = null;
cam.targetTexture = null;
```

Sirve para screenshots de validación sin abrir la UI.

## Escenas en build

Convención usada: `0` = menú, `1` = primer nivel, en Build Settings en ese orden. El menú carga `SceneManager.LoadScene(1)`.
