[English](README.md) · **Español**

# DXVK para WoW 3.3.5a, con los parches de transparencias de TRPB

[DXVK](https://github.com/doitsujin/dxvk) v3.2.1 con los parches de transparencias del
[fork de TRPB](https://github.com/TRPB/dxvk) (v3.1.1.1), más ajustes de `dxvk.conf` para
World of Warcraft 3.3.5a (32 bits, Direct3D 9).

**Qué hace:** con estos ajustes y el MSAA activado, el mundo se sombrea por muestra (bordes más
suaves en la hierba y las hojas), mientras que el fuego, los brillos, los efectos de hechizos, el
humo y el polvo se ahorran ese coste extra.

## Puesta en marcha

1. Descarga `x32/d3d9.dll` de la página de [Releases](../../releases), o compílalo como se explica
   en las [instrucciones de compilación](README.md#build-instructions), y cópialo junto a `Wow.exe`.
   Usa la DLL de 32 bits: WoW 3.3.5a es un juego de 32 bits, así que la de 64 no sirve.
2. En la misma carpeta, crea un fichero llamado `dxvk.conf` con estas líneas:

```
# TRPB settings for WoW 3.3.5a
d3d9.forceSampleRateShading = true
dxvk.transparentSkipSampleShading = true
dxvk.transparentMipBias = 0
dxvk.particleSkipSampleShading = true
dxvk.particleSkipAlphaTested = false
```

3. **Activa el MSAA** en las opciones de vídeo de WoW (*Multisampling*). Sin MSAA, estos ajustes no
   hacen nada.

## Qué hace cada línea

| Línea | Efecto |
|---|---|
| `d3d9.forceSampleRateShading` | Sombrea cada muestra del MSAA, no solo cada píxel. Bordes más suaves en hierba, hojas y vallas, a cambio de un coste alto de GPU. |
| `dxvk.transparentSkipSampleShading` | Se salta eso en los efectos aditivos y multiplicativos: fuego, brillos, hechizos. |
| `dxvk.transparentMipBias` | No añade desenfoque extra de texturas a esos efectos. |
| `dxvk.particleSkipSampleShading` | Se lo salta también en las partículas suaves, como el humo y el polvo. |
| `dxvk.particleSkipAlphaTested` | Deja la hierba y otras texturas con prueba alfa fuera de la regla de partículas, para que sus bordes sigan suaves. |

## Notas

- Hace falta una tarjeta gráfica y un controlador compatibles con Vulkan.
- También puedes forzar el MSAA con `d3d9.forceSwapchainMSAA` en lugar de la opción del juego.
- El sombreado de tasa variable (`dxvk.transparentShadingRate`, `dxvk.particleShadingRate`) se queda
  en el valor por defecto, `1x1`, así que los efectos se siguen sombreando a resolución completa.
  Además necesita `VK_KHR_fragment_shading_rate`; sin él, esas opciones se ignoran.
- Todas las opciones están descritas en [`dxvk.conf`](dxvk.conf).
- En Windows, el registro (`Wow_d3d9.log`, con el nombre del ejecutable) va a la carpeta `Logs` del
  juego, junto a los registros del propio cliente, si esa carpeta existe. Si no, se escribe en el
  directorio de trabajo del juego, como hace el DXVK original. `DXVK_LOG_PATH` sigue teniendo
  prioridad.
- Servidores en línea: lee [el aviso sobre juegos multijugador](README.md#online-multi-player-games).
  **Úsalo bajo tu propia responsabilidad.** Modificar las bibliotecas de Direct3D en juegos
  multijugador puede considerarse hacer trampas y hacer que **bloqueen** tu cuenta.

## Qué cambia respecto a DXVK v3.2.1

- El sombreado por muestra se puede omitir, y el de tasa variable aplicar, en las pasadas
  transparentes y las partículas, con las opciones `dxvk.transparent*` y `dxvk.particle*`.
- Vuelve `d3d9.forceSwapchainMSAA`. El DXVK original la quitó.
- En Windows, sin `DXVK_LOG_PATH`, los registros van a una carpeta `Logs` junto al ejecutable, si
  la hay.
- Un arreglo en dxbc-spirv para las entradas de sombreador sin modo de interpolación, que se puede
  alcanzar al forzar el sombreado por muestra. Está en
  [zxxdev/dxbc-spirv](https://github.com/zxxdev/dxbc-spirv/tree/trpb-v3.2.1) (un solo commit, sobre
  [TRPB/dxbc-spirv@bbe1e797](https://github.com/TRPB/dxbc-spirv/commit/bbe1e797fd7b358484597589a603d679af01cd45)).

Sin `dxvk.conf`, los juegos de Direct3D 9 se ven igual que con el DXVK v3.2.1 original.

## Créditos

- DXVK: Philip Rebohle y colaboradores, [doitsujin/dxvk](https://github.com/doitsujin/dxvk).
- Los parches de transparencias: Tom Butler, [TRPB/dxvk](https://github.com/TRPB/dxvk). Cada commit
  portado nombra el original.

DXVK se publica bajo la licencia zlib; ver [LICENSE](LICENSE).

El README original de DXVK (instalación en Wine, HUD, variables de entorno y compilación) no está
traducido: se puede leer, en inglés, en la segunda parte de [README.md](README.md#dxvk).
