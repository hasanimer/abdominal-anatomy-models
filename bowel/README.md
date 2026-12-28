# Small and large bowel: 3D anatomy model

English | [Türkçe](README.tr.md)

![Anterior view](images/anterior.webp)

The small and large bowel, the mesentery, the bowel vessels and five cutaway windows. All parts are separate, named objects. For measurements and limitations see [SOURCES.md](SOURCES.md).

**Status:** awaiting physician review. The model was produced with AI assistance; it is schematic and is not for diagnosis or surgical planning.

## Parts

| Object | Contents |
| --- | --- |
| `Duodenum` (duodenum), `Jejunum` (jejunum), `İleum` (ileum) | Small bowel; a single continuous tube divided into its parts |
| `Çekum` (cecum), `Çıkan kolon` (ascending colon), `Transvers kolon` (transverse colon), `İnen kolon` (descending colon), `Sigmoid kolon` (sigmoid colon), `Rektosigmoid bileşke` (rectosigmoid junction), `Rektum` (rectum), `Anal kanal` (anal canal), `Apendiks` (appendix) | Parts of the large bowel; three taeniae coli (which spread out and end at the rectosigmoid junction), haustra, transverse folds of the rectum |
| `Kolon pencereleri` (colon windows), `Kolon penceresi (rektum)` (colon window, rectum), `İnce bağırsak pencereleri` (small bowel windows) | Surfaces that open the section when hidden: cecum, transverse colon, rectum, jejunum, ileum |
| `Kolon mukozası` (colon mucosa), `İnce bağırsak mukozası` (small bowel mucosa), `Kolon kesiti` (colon section), `İnce bağırsak kesiti` (small bowel section) | Inner surface (ileocecal valve, appendiceal orifice, semilunar and circular folds) and wall layers |
| `Mezenter` (mesentery), `Mezokolon` (mesocolon), `Mezoapendiks` (mesoappendix), `Mezorektum` (mesorectum), `Epiploik çıkıntılar` (epiploic appendages) | The mesenteries that suspend the bowel, the fatty sheath around the rectum and the fatty appendages |
| `Arterler` (arteries), `Venler` (veins) | Superior and inferior mesenteric vessels, named branches, marginal vessels, vascular arcades and vasa recta |

## Layers

In glTF, layers are switched on and off by material name:

| Layer | Materials to hide |
| --- | --- |
| Sections | `Small bowel window material`, `Colon window material`, `Rectum window material` |
| Small bowel (jejunum, ileum) | `Small bowel material`, `Small bowel window material`, `Small bowel mucosa material`, `Small bowel cut wall material` |
| Vessels | `Mesenteric arteries material`, `Mesenteric veins material` |
| Mesentery and fat | `Mesentery material`, `Mesocolon material`, `Epiploic fat material` |

`markers.json` gives the marker positions of 29 structures (glTF axes, meters). `view` is the direction from which the camera views the structure; `normal` defines the angles from which the marker appears prominent, and is computed from the directions in which the structure is actually exposed. The `durum` (state) field tells which layer must be hidden for the structure to be visible: empty (none), `kesit` (Sections), `ince` (Small bowel), `mezenter` (Mesentery and fat).

## Technical details

- About 310,000 vertices, 578,000 triangles, 5.6 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`
- Axes: +X patient's left, +Y up, +Z anterior; units in meters. Origin: midline, L4-L5 level, in front of the spine
