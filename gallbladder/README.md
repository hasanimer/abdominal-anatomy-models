# Gallbladder and bile ducts: 3D anatomy model

English | [Türkçe](README.tr.md)

![View with the section open](images/section.webp)

All parts are separate, named objects. The model is in the classic atlas pose: the liver is lifted aside; in situ, it covers the body and neck of the gallbladder anteriorly. For measurements and limitations see [SOURCES.md](SOURCES.md).

**Status:** awaiting physician review. The model was produced with AI assistance; it is schematic and is not for diagnosis or surgical planning.

## Parts

| Object | Contents |
| --- | --- |
| `Gallbladder`, `Gallbladder window`, `Gallbladder cut edge` | Outer surface of the gallbladder and cystic duct, front window that can be opened, cut surface (serosa, subserosa, muscularis, mucosa) |
| `Mucosa`, `Mucosa window` | Mucosal folds and spiral folds (valves of Heister) |
| `Bile duct` | Right and left hepatic ducts, common hepatic duct, common bile duct, terminal part of the pancreatic duct |
| `Hepatic artery`, `Cystic artery`, `Cystic artery superficial branch`, `Bile duct artery` | Hepatic arteries, gastroduodenal artery, cystic artery and its branches, arteries of the bile duct wall |
| `Portal vein`, `Cystic vein` | Portal vein and its branches; short veins passing from the gallbladder into the liver bed |
| `Cystic lymph node`, `Liver bed`, `Duodenal papilla` | Cystic lymph node, liver bed, major duodenal papilla |

## Layers

In glTF, layers are switched on and off by material name:

| Layer | Materials to hide |
| --- | --- |
| Section | `Gallbladder window material`, `Mucosa window material`, `Cystic artery window material` |
| Vessels | `Hepatic artery material`, `Cystic artery material`, `Cystic artery window material`, `Cystic vein material`, `Portal vein material`, `Bile duct artery material`, `Cystic lymph node material` |
| Main bile ducts | `Bile duct material`, `Bile duct artery material`, `Duodenal papilla material` |
| Liver bed | `Liver bed material` |

`markers.json` gives the marker position and viewing direction of 19 structures (glTF axes, meters).

## Technical details

- About 325,000 vertices, 630,000 triangles, 4.9 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `EXT_texture_webp`, `KHR_materials_clearcoat`
- Axes: +X patient's left, +Y up, +Z anterior; units in meters. Origin: junction of the cystic duct and the common hepatic duct
