*This is for everyone. Modder that used PBR materials and Normal map for glTF models, should inform their users to watch this tutorial.*

## Download and Install OptiFine
https://optifine.net/downloads

Double click downloaded OptiFine .jar file to extract OptiFine Mod into `mods` folder.

![optifine extract](https://user-images.githubusercontent.com/39574697/157254300-3703f568-d599-43a3-a5cf-fd888c810141.png)

For Fabric users, please also download and install OptiFabric.

https://www.curseforge.com/minecraft/mc-mods/optifabric

Run Minecraft and close it to make `shaderpacks` folder exist in your Game Dir.

Choose one of the shaderpack list below, and put downloaded shaderpack into `shaderpacks` folder.
* [BSL Shaders](#bsl-shaders)
* [AstraLex Shaders (BSL Edit)](#astralex-shaders-bsl-edit)
* [Complementary Shaders](#complementary-shaders)
* [DrDestens MinecraftShaders](#drdestens-minecraftshaders)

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
In Minecraft `Options`/`Video Settings`/`Shaders`, select the BSL shader pack and then click `Shader Options`.

![Shaders](https://user-images.githubusercontent.com/39574697/157254749-8d719fb9-4e31-495f-b921-df45d7ef805f.png)

In `Shader Options`/`Material`, **turn on** `Advanced Materials` and make sure the `Material Format` match the mod that dependent on MCglTF you used. (In most case **SEUS/Old PBR**)

![Material](https://user-images.githubusercontent.com/39574697/157255588-12a3b4da-a01f-487c-a6e1-d2829c047ee2.png)

Optionally in `Normals & Parallax`, if you don't like Normal Map effect fade out when looking downward in first person, you can **turn off** `Normal Dampening`.

![Normal Dampening](https://user-images.githubusercontent.com/39574697/166855134-6020122f-b24b-4384-93d1-3f2b3e7375be.png)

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
In Minecraft `Options`/`Video Settings`/`Shaders`, select the AstraLex Shaders pack and then click `Shader Options`.

![Shaders](https://user-images.githubusercontent.com/39574697/166855331-bfd8070d-9d34-496a-9dde-d50a56894989.png)

In `Shader Options`/`Advanced Materials`, make sure `Advanced Materials` is **on** and the `Material Format` match the mod that dependent on MCglTF you used. (In most case **Seus PBR (Old PBR)**)

![Material](https://user-images.githubusercontent.com/39574697/166855436-bdb3fe44-0494-4dde-b83f-13fbeee67b91.png)

Then navigate into `Reflections`, **turn on** `Specular Reflection` and `Rough Reflection`.

![Specular Reflections](https://user-images.githubusercontent.com/39574697/166855513-aa72cb76-9b6e-46bb-8a77-f24ccbf2b09e.png)
![Rough Reflections](https://user-images.githubusercontent.com/39574697/166855552-1f99090e-dc7d-48a0-a94f-63a9ce5a0188.png)

Optionally in `Shader Options`/`Advanced Materials`, if you don't like Normal Map effect fade out when looking downward in first person, you can **turn off** `Normal Dampening`.

![Normal Dampening](https://user-images.githubusercontent.com/39574697/166855623-26094db3-933e-46e3-9747-17caa48a9476.png)

Now it is done. Enjoy the 3D models which provided by your Mod author that looked like it was coming from 3A Game.

## Complementary Shaders
https://www.complementary.dev/shaders-v4/

![Preview](https://user-images.githubusercontent.com/39574697/166855706-d6f4d132-2633-4050-98c4-f646af087de7.png)
### Shader Setting
In Minecraft `Options`/`Video Settings`/`Shaders`, select the Complementary Shaders pack and then click `Shader Options`.

![Shaders](https://user-images.githubusercontent.com/39574697/166855758-b5a8df34-04d5-4d07-bb9a-45395cea57be.png)

In `Shader Options`, change `RP Support` to either `labPBR (RP Required)` or `SEUS PBR (RP Required)` based on the mod that dependent on MCglTF you used. (In most case **SEUS PBR (RP Required)**)

![Material](https://user-images.githubusercontent.com/39574697/166855878-f2973207-a5a8-48df-95c1-7feef1f6ee60.png)

Now it is done. Enjoy the 3D models which provided by your Mod author that looked like it was coming from 3A Game.

## DrDestens MinecraftShaders
https://www.curseforge.com/minecraft/customization/drdestens-minecraftshaders

![Preview](https://user-images.githubusercontent.com/39574697/167409046-6931edf3-2a99-4f8d-ab92-5936975be215.png)

This shaderpack dose not take the sky for reflection, so the PBR effect is a little bit off.

### Patch vertex_transform.glsl and vertex_transform_simple.glsl
*This patch is based on **DrDestens MinecraftShaders v1.5.6**, it has been confirm by DrDestens and may be fixed in the future.*

In this section, you need to use the Zip Archiver you familiar to fix `vertex_transform.glsl` and `vertex_transform_simple.glsl`.

`vertex_transform.glsl` and `vertex_transform_simple.glsl` are located at `shaders/lib/` of shaderpack zip file.

Extract `vertex_transform.glsl` and `vertex_transform_simple.glsl` for editing as describe below with the desired text editor you prefered, and then put it back into the shaderpack zip file once finish.

*Replace these line*
```glsl
mat3 getTBN(vec4 tangentAttribute) {
	vec3 normal  = normalize(gl_NormalMatrix * gl_Normal);
	vec3 tangent = normalize(gl_NormalMatrix * (tangentAttribute.xyz / tangentAttribute.w));
	return mat3(tangent, cross(tangent, normal), normal);
}
```
*With these line*
```glsl
mat3 getTBN(vec4 tangentAttribute) {
	vec3 normal  = normalize(gl_NormalMatrix * gl_Normal);
	vec3 tangent = normalize(gl_NormalMatrix * tangentAttribute.xyz);
	vec3 binormal = normalize(gl_NormalMatrix * cross(tangentAttribute.xyz, gl_Normal.xyz) * tangentAttribute.w);
	return mat3(tangent, binormal, normal);
}
```
***
What this patch done is to get a correct lighting result on normal mapped model.

### Shader Setting
In Minecraft `Options`/`Video Settings`/`Shaders`, select the DrDestens MinecraftShaders pack and then click `Shader Options`.

![Shaders](https://user-images.githubusercontent.com/39574697/167409351-cd062550-906a-4e86-9741-8194f2788e23.png)

In `Shader Options`/`Physically Based Rendering`, **turn on** `PBR` and make sure the `PBR Format` match the mod that dependent on MCglTF you used. (In most case **SEUS/Old PBR**)

![PBR](https://user-images.githubusercontent.com/39574697/167409444-487d786d-f056-4901-9ed5-dd49686d3f67.png)
![PBR Format](https://user-images.githubusercontent.com/39574697/167409508-88602703-3535-4bc4-86ce-58b64d84912e.png)

**Turn off** `Normal Mapping Fix`, otherwise you will get weird lighting result of normal mapped Item model in Item Frame.

![Normal Mapping Fix](https://user-images.githubusercontent.com/39574697/167409673-53b980ba-28fb-448c-ba58-373018ed0b1b.png)

Optionally, you can set `PBR Blend` higher to gain more reflection on the surface.

![PBR Blend](https://user-images.githubusercontent.com/39574697/167409569-b19ae522-4771-40b8-b3e9-19a6855c0888.png)

Now it is done. Despite the result is not as perfect as BSL based shader, but you can run PBR Material smoothly on low end computer.