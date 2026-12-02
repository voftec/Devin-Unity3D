# Setup de Unity 6 en Windows Server (headless/VM)

Verificado en Windows Server 2022, `C:\Users\Administrator`, sin GPU.

## Instalación silenciosa

Descargar de unity.com/download (o releases.unity3d.com):

- Editor: `UnitySetup64-6000.3.29f1.exe`
- Módulo iOS: `UnitySetup-iOS-Support-for-Editor-6000.3.29f1.exe` (~344 MB)
- Hub: `UnityHubSetup.exe`

**Clave**: lanzar SIEMPRE con PowerShell, nunca desde Git Bash (MSYS corrompe los args `/S`):

```powershell
powershell -Command "Start-Process 'UnitySetup64-6000.3.29f1.exe' -ArgumentList '/S','/D=C:\Program Files\Unity 6000.3.29f1' -Wait"
powershell -Command "Start-Process 'UnityHubSetup.exe' -ArgumentList '/S' -Wait"
powershell -Command "Start-Process 'UnitySetup-iOS-Support-for-Editor-6000.3.29f1.exe' -ArgumentList '/S','/D=C:\Program Files\Unity 6000.3.29f1' -Wait"
```

Validar: `C:\Program Files\Unity 6000.3.29f1\Editor\Unity.exe` existe y `Editor\Data\PlaybackEngines\iOSSupport` presente.

## Licencia

La licencia Personal se activa con el Unity ID del usuario vía Unity Hub GUI (puede pedir código 2FA por email — pedírselo, ingresarlo, marcar "remember this device"). Una vez activada, batchmode funciona sin login.

## Batchmode

```
"C:\Program Files\Unity 6000.3.29f1\Editor\Unity.exe" -batchmode -projectPath C:/ruta/al/proyecto -executeMethod Mi.Clase.Metodo -quit -logFile C:/ruta/log.txt
```

Ver [BATCHMODE.md](BATCHMODE.md) para las reglas.

## Target iOS en el proyecto

- Build Settings → iOS: IL2CPP, Metal, portrait, iOS 15+, bundle id propio.
- El Xcode project se genera desde Unity pero **el build final necesita una Mac con Xcode** — en una VM Windows solo se llega hasta la exportación del proyecto.

## Paquetes mínimos (manifest.json)

- `com.unity.render-pipelines.universal` — URP
- `com.unity.cloud.gltfast` — import GLB/glTF
- `com.unity.ai.assistant` ≥ **2.16.0-pre.1** — MCP sin cap de plan (ver UNITY-MCP.md)
- `com.unity.inputsystem` — Input System (al abrir el editor pide habilitar backends → Yes)
