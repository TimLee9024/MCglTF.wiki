*This is for everyone. Modder that used PBR materials and Normal map for glTF models, should inform their users to watch this tutorial.*

## Download and Install Iris Shaders with Sodium
https://irisshaders.net/

https://www.curseforge.com/minecraft/mc-mods/sodium

Run Minecraft and close it to make `shaderpacks` folder exist in your Game Dir.

Choose one of the shaderpack list below, and put downloaded shaderpack into `shaderpacks` folder.
* [BSL Shaders](#bsl-shaders)
* [AstraLex Shaders (BSL Edit)](#astralex-shaders-bsl-edit)
* [Complementary Shaders](#complementary-shaders)

## BSL Shaders
https://bitslablab.com/bslshaders/

![Preview](https://user-images.githubusercontent.com/39574697/157256594-25b17d30-5061-4429-923a-a04331bf34b8.png)

Most BSL based shaderpack will work properly with MCglTF.

https://bitslablab.com/bslshaders/#extras

### Patch entity.properties
In this section, you need to use the Zip Archiver you familiar to fix `entity.properties`.

`entity.properties` is located at `shaders` of shaderpack zip file.

Extract `entity.properties` for editing as describe below with the desired text editor you prefered, and then put it back into the shaderpack zip file once finish.

*Find this line*
```properties
entity.10100=minecraft:item_frame minecraft:painting minecraft:glow_item_frame
```

*Remove `minecraft:item_frame` and `minecraft:glow_item_frame`*
```properties
entity.10100=minecraft:painting
```

What this patch done is preventing normal mapped model in the Item Frame have weird lighting result after Minecraft version 1.12.2.
### ~~Patch materialGbuffers.glsl~~
<details>
<summary>This issue had been fix since BSL v8.2. You don't need to apply this patch anymore.</summary>

In this section, you need to use the Zip Archiver you familiar to fix `materialGbuffers.glsl`.

`materialGbuffers.glsl` is located at `shaders/lib/surface/` of shaderpack zip file.

Extract `materialGbuffers.glsl` for editing as describe below with the desired text editor you prefered, and then put it back into the shaderpack zip file once finish.

*Replace this line*
```glsl
vec4 specularMap = texture2DGradARB(specular, newCoord, dcdx, dcdy);
```

*With these line*
```glsl
#ifdef PARALLAX
vec4 specularMap = texture2DGradARB(specular, newCoord, dcdx, dcdy);
#else
vec4 specularMap = texture2D(specular, texCoord);
#endif
```
***
*Replace this line*
```glsl
normalMap = texture2DGradARB(normals, newCoord, dcdx, dcdy).xyz * 2.0 - 1.0;
```
*With these line*
```glsl
#ifdef PARALLAX
normalMap = texture2DGradARB(normals, newCoord, dcdx, dcdy).xyz * 2.0 - 1.0;
#else
normalMap = texture2D(normals, texCoord).xyz * 2.0 - 1.0;
#endif
```
***
*Replace these line*
```glsl
ao = texture2DGradARB(normals, newCoord, dcdx, dcdy).z;

normalMap = vec3(texture2DGradARB(normals, newCoord, dcdx, dcdy).xy, 0.0) * 2.0 - 1.0;
```
*With these line*
```glsl
#ifdef PARALLAX
ao = texture2DGradARB(normals, newCoord, dcdx, dcdy).z;

normalMap = vec3(texture2DGradARB(normals, newCoord, dcdx, dcdy).xy, 0.0) * 2.0 - 1.0;
#else
ao = texture2D(normals, texCoord).z;

normalMap = vec3(texture2D(normals, texCoord).xy, 0.0) * 2.0 - 1.0;
#endif
```
***
What this patch done is preventing Normal Map and Specular Map got shifted and stretched even when `Parallax Occlusion Mapping` is **turn off**.
</details>

### Shader Setting
In Minecraft `Options`/`Video Settings`/`Shaders Packs…`, select the BSL shader pack and then click `Shaders Pack Settings…`.

![Shaders](https://user-images.githubusercontent.com/39574697/202835147-481329b1-bd86-4323-b934-3de118656e37.png)

In `Shaders Pack Configure`/`Material`, **turn on** `Advanced Materials` and make sure the `Material Format` match the mod that dependent on MCglTF you used. (In most case **SEUS/Old PBR**)

![Material](https://user-images.githubusercontent.com/39574697/202835277-ea02588c-56ef-4ae7-b031-18ccfdb8afa8.png)

Optionally in `Normals & Parallax`, if you don't like Normal Map effect fade out when looking downward in first person, you can **turn off** `Normal Dampening`.

![Normal Dampening](https://user-images.githubusercontent.com/39574697/202835307-a07a4923-c3c7-42ca-8518-ed41639fdc75.png)

Now it is done. Enjoy the 3D models which provided by your Mod author that looked like it was coming from 3A Game.

## AstraLex Shaders (BSL Edit)
https://lextermina7.wixsite.com/astralex

![Preview](https://user-images.githubusercontent.com/39574697/166855257-b14e24a6-f6a7-4522-9502-3a86a16f78e7.png)
### Patch gbuffers_entities.glsl
*This patch is applied to the AstraLex Shaders v51.0 and above, [similar to the issue that had been described above](#patch-entityproperties).*

In this section, you need to use the Zip Archiver you familiar to fix `gbuffers_entities.glsl`.

`gbuffers_entities.glsl` is located at `shaders/program/` of shaderpack zip file.

Extract `gbuffers_entities.glsl` for editing as describe below with the desired text editor you prefered, and then put it back into the shaderpack zip file once finish.

*Find this line*
```glsl
float skipAdvMat  =float(entityId == 10100 || entityId == 10002 || entityId == 10312 || entityId == 10315);
```

*Remove `|| entityId == 10312 `*
```glsl
float skipAdvMat  =float(entityId == 10100 || entityId == 10002 || entityId == 10315);
```

What this patch done is preventing normal mapped model in the Item Frame have weird lighting result after Minecraft version 1.12.2.
### Shader Setting
In Minecraft `Options`/`Video Settings`/`Shaders Packs…`, select the AstraLex Shaders pack and then click `Shaders Pack Settings…`.

![Shaders](https://user-images.githubusercontent.com/39574697/202835330-7596bfa3-ab03-4092-a983-022e1aae60d4.png)

In `Shaders Pack Configure`/`Advanced Materials`, make sure `Advanced Materials` is **on** and the `Material Format` match the mod that dependent on MCglTF you used. (In most case **Seus PBR (Old PBR)**)

![Material](https://user-images.githubusercontent.com/39574697/202835370-e5bb30f8-5587-4472-a67c-9c85667a8dbd.png)

Then navigate into `Reflections`, **turn on** `Specular Reflection` and `Rough Reflection`.

![Specular Reflections](https://user-images.githubusercontent.com/39574697/202835387-17ea26c0-3185-4bcb-a677-7289681abfea.png)
![Rough Reflections](https://user-images.githubusercontent.com/39574697/202835401-40c155b2-375b-4889-8480-80ce0fc55e71.png)

Optionally in `Shaders Pack Configure`/`Advanced Materials`, if you don't like Normal Map effect fade out when looking downward in first person, you can **turn off** `Normal Dampening`.

![Normal Dampening](https://user-images.githubusercontent.com/39574697/202835414-b849b1b7-e282-48e9-a18b-933b82933a16.png)

Now it is done. Enjoy the 3D models which provided by your Mod author that looked like it was coming from 3A Game.

## Complementary Shaders
https://www.complementary.dev/shaders-v4/

![Preview](https://user-images.githubusercontent.com/39574697/166855706-d6f4d132-2633-4050-98c4-f646af087de7.png)
### Shader Setting
In Minecraft `Options`/`Video Settings`/`Shaders Packs…`, select the Complementary Shaders pack and then click `Shaders Pack Settings…`.

![Shaders](https://user-images.githubusercontent.com/39574697/202835428-e6be8da4-6bec-416e-99f4-d23dfaee24c3.png)

In `Shaders Pack Configure`, change `RP Support` to either `labPBR (RP Required)` or `SEUS PBR (RP Required)` based on the mod that dependent on MCglTF you used. (In most case **SEUS PBR (RP Required)**)

![Material](https://user-images.githubusercontent.com/39574697/202835440-15be203c-b65c-42fb-a7e2-4b20bdc3c9fd.png)

Now it is done. Enjoy the 3D models which provided by your Mod author that looked like it was coming from 3A Game.