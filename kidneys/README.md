# Kidneys, adrenal glands and ureters: 3D anatomy model

English | [Türkçe](README.tr.md)

![View with the section open](images/section.webp)

The two kidneys, the collecting system, the ureters, the bladder base, the adrenal glands and the great vessels, at life size. All parts are separate, named objects. For measurements and limitations see [SOURCES.md](SOURCES.md).

**Status:** awaiting physician review. The model was produced with AI assistance; it is schematic and is not for diagnosis or surgical planning.

## Parts

| Object | Contents |
| --- | --- |
| `Sağ böbrek` (right kidney), `Sol böbrek` (left kidney), `Sol böbrek ön yarısı` (anterior half of the left kidney) | Capsular surface, hilar lips, sinus wall; stellate veins, faint fetal lobulation |
| `Sol kesit, korteks` (left section, cortex), `Sol kesit, piramitler` (left section, pyramids), `Sol kesit, kaliks duvarı` (left section, calyx wall), `Sol piramit yatakları` (left pyramid beds) | The cut surface of the left kidney in its midcoronal plane; it is triangulated from the edge lines of the solid parts behind it. The beds are the inner surface of the cortex, visible when the pyramids are hidden |
| `Sağ piramitler` (right pyramids), `Sol piramitler` (left pyramids), `Sol piramitler (ön)` (left pyramids, anterior) | The medullary pyramids (12 on the right, 13 on the left) and their papillae |
| `Sağ toplayıcı sistem` (right collecting system), `Sol toplayıcı sistem` (left collecting system), `Sol toplayıcı sistem (ön)` (left collecting system, anterior) | Minor calyces (7 and 8, respectively), major calyces, renal pelvis; wall thickness and a hollow lumen |
| `Sağ böbrek içi arterleri` (right intrarenal arteries), `Sol böbrek içi arterleri` (left intrarenal arteries), `... (ön)` (anterior) | Segmental, interlobar, arcuate and interlobular (cortical radiate) arteries |
| `Sağ böbrek içi venleri` (right intrarenal veins), `Sol böbrek içi venleri` (left intrarenal veins), `... (ön)` (anterior) | Veins that accompany the arteries |
| `Sağ sinüs yağı` (right sinus fat), `Sol sinüs yağı` (left sinus fat), `Sol sinüs yağı (ön)` (left sinus fat, anterior) | The fat that is visible at the hilum and fills the spaces between the calyces on the section |
| `Aort ve dalları` (aorta and its branches) | Abdominal aorta, celiac trunk, the proximal parts of the superior and inferior mesenteric arteries, the renal arteries and their anterior/posterior branches, the iliac arteries |
| `Alt ana toplardamar ve kolları` (inferior vena cava and its tributaries) | Inferior vena cava, iliac veins, renal veins, gonadal, adrenal and left inferior phrenic veins |
| `Sağ üreter` (right ureter), `Sol üreter` (left ureter), `Mesane tabanı` (bladder base) | The ureters with their three constrictions; a cut bladder base showing the trigone, the ureteric orifices and the internal urethral orifice |
| `Sağ böbrek üstü bezi` (right adrenal gland), `Sol böbrek üstü bezi` (left adrenal gland), `Sol böbrek üstü bezi (ön)` (left adrenal gland, anterior), `Sol böbrek üstü bezi kesiti` (section of the left adrenal gland) | The glands; on the left, the cortex and medulla are visible when the section is open |
| `Böbrek çevresi yağı` (perirenal fat) | The bed of fat that surrounds the right kidney and the right adrenal gland posteriorly, laterally and superiorly; its anterior half has been cut away. The renal (Gerota) fascia outside it is not a separate object: it is shown by color on the outer surface and by a thin, light-colored line on the cut edge |

## Layers

In glTF, layers are switched on and off by material name. A material can belong to two layers at once.

| Layer | Materials to hide |
| --- | --- |
| Section | `Kidney window material`, `Renal pyramids window material`, `Collecting system window material`, `Renal sinus fat window material`, `Renal arteries window material`, `Renal veins window material`, `Adrenal window material` |
| Cortex | `Kidney surface material`, `Kidney window material`, `Renal cortex material`, `Renal cortex bed material`, `Renal sinus fat material`, `Renal sinus fat window material` |
| Pyramids | `Renal pyramids material`, `Renal pyramids window material`, `Renal pyramids section material` |
| Vessels | `Aorta material`, `Vena cava material`, `Renal arteries material`, `Renal arteries window material`, `Renal veins material`, `Renal veins window material` |
| Fat and adrenal glands | `Perirenal fat material`, `Adrenal material`, `Adrenal window material`, `Adrenal section material` |

Not hidden by any layer: `Collecting system material`, `Calyx wall section material`, `Ureter material`, `Bladder material`. When the cortex and pyramids are hidden together, only the collecting system and the vascular tree remain in both kidneys.

`markers.json` gives the marker positions of 33 structures (glTF axes, meters). `view` is the direction from which the camera views the structure; `normal` defines the angles from which the marker appears prominent. The `durum` (state) field tells which layer must be hidden for the structure to be visible (`kesit` = section, `korteks` = cortex).

## Technical details

- About 338,000 vertices, 529,000 triangles, 5.9 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`, `KHR_texture_transform`
- Axes: +X patient's left, +Y up, +Z anterior; units in meters. Origin: midline, middle of the L2 vertebral body, anterior surface of the spine
