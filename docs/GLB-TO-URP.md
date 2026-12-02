# Pipeline GLB/glTF (juegos web) → Unity URP

Verificado portando un juego web de three.js con GLB comprimido.

## 1. Decode

GLBs de la web suelen traer extensiones **requeridas** que Unity no soporta: `EXT_meshopt_compression`, `EXT_texture_webp`. glTFast rechaza el archivo.

Decodificar con [gltf-transform](https://gltf-transform.dev/):

```bash
npm i -D @gltf-transform/cli @gltf-transform/core @gltf-transform/extensions @gltf-transform/functions
npx gltf-transform meshopt in.glb out.glb
# y convertir WebP → PNG para los slots de textura necesarios
```

Verificar con `gltf-transform inspect in.glb`: nodos de control (CTRL_*), skin, materiales, clips.

## 2. Import

`com.unity.cloud.gltfast` en manifest.json → arrastrar el GLB decodificado a `Assets/Art/`. Trae malla, materiales, rig y jerarquía completos.

## 3. Materiales glTF → URP

glTFast genera materiales con shader glTF que en URP conviene convertir a `.mat` persistidos `Universal Render Pipeline/Lit`:

- baseColorFactor → `_BaseColor`
- metallicFactor → `_Metallic`
- 1 − roughnessFactor → `_Smoothness`
- `_Cull = 0` (glTF es doubleSided)
- Texturas embebidas que rendericen negro: extraer a PNG externo y bindear a `_BaseMap`.

## 4. Normales invertidas (skinned meshes)

Síntoma: el personaje renderiza negro/cromado — recibe specular de ambiente pero nada de difusa.

Causa: normales hacia adentro; three.js lo oculta con `doubleSided` y a veces el juego corre `computeVertexNormals()` al cargar.

Fix (editor script): clonar el mesh, negar `mesh.normals`, `RecalculateTangents()`, persistir `Assets/Art/<name>_nfix.asset`, asignar a `smr.sharedMesh`. **No** invertir winding ni flipear triángulos: rompe la geometría.

## 5. Ambiente: por qué los metales se ven negros

Three.js típicamente tiene un environment brillante (cielo) que los metales reflejan. En Unity sin skybox/reflections, un metal con smoothness alto se ve negro. No es un bug de material — antes de tocar nada, grep el código web para ver si el juego recolorea (`material.color`, `envMapIntensity`, `metalness`). Si no hay override, los colores authored son correctos y lo que falta es:

```csharp
RenderSettings.skybox = skyMat;          // Skybox/Procedural
RenderSettings.ambientMode = AmbientMode.Skybox;
RenderSettings.defaultReflectionMode = DefaultReflectionMode.Skybox;
DynamicGI.UpdateEnvironment();
```

Para el look flat del web, el personaje puede ir con `URP/Unlit` + la textura extraída.

## 6. Rig procedural (sin clips bakeados)

Los juegos web arcade suelen animar por código, no con clips. El port correcto no es traducir TypeScript sino reimplementar el rig en C#: localizar nodos CTRL_* / huesos por nombre, IK de brazos a puntos de agarre, IK de piernas, poses. Gate de aceptación: manos exactas en los grips y pies plantados tras ~60 iteraciones de la pose.
