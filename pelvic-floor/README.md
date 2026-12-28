# Pelvic floor and anal sphincters: 3D anatomy model

English | [Türkçe](README.tr.md)

![Coronal section](images/coronal-section.webp)

Lower rectum, anal canal, sphincters, levator ani, ischioanal fossa, mesorectum, rectal vessels and pudendal nerve, surrounded by a simplified bony pelvis. Life size, **male** anatomy. When the part in front of the coronal section, which runs along the axis of the canal and the rectal ampulla, is removed, all layers are visible on the cut surface. The section is not a plane: it curves slightly forward and backward with the rectum and appears flat when viewed from the front. All parts are separate, named objects. For measurements, deviations and estimates see [SOURCES.md](SOURCES.md).

**Status:** awaiting physician review. The model was produced with AI assistance; it is schematic and is not for diagnosis or surgical planning.

## Parts

Object names in the GLB are Turkish. Every structure crossed by the cut surface consists of three objects: `<name>` (the part behind the surface), `<name> penceresi` (window: the part in front, which is removed) and `<name> kesiti` (section: the cut surface). Only the first name is listed below.

| Object | Contents |
| --- | --- |
| `Rektum mukozası` (rectal mucosa), `Anal kanal örtüsü` (anal canal lining), `Perianal deri` (perianal skin) | A single continuous inner surface: three transverse folds, nine anal columns, anal sinuses and valves, dentate line, anoderm, anal verge, radial skin folds |
| `Submukoza` (submucosa) | Submucosa of the rectum and anal canal; bed of the hemorrhoidal plexus |
| `Rektum sirküler kası` (circular muscle of the rectum), `İç anal sfinkter` (internal anal sphincter) | The circular muscle thickens at the anorectal junction and becomes the internal sphincter |
| `Rektum longitudinal kası` (longitudinal muscle of the rectum), `Birleşik longitudinal kas` (conjoined longitudinal muscle), `İntersfinkterik plan` (intersphincteric plane) | Outer muscle layer; in the anal canal it continues between the two sphincters. Its strands that pierce the subcutaneous external sphincter are drawn on the cut surface |
| `Dış anal sfinkter, derin` (external anal sphincter, deep), `... yüzeyel` (superficial), `... subkutan` (subcutaneous) | The three parts of the external sphincter |
| `Puborektalis` (puborectalis), `Pubokoksigeus` (pubococcygeus), `İliokoksigeus` (iliococcygeus), `Arkus tendineus levator ani` (tendinous arch of levator ani) | Levator ani and the line along which it attaches to the obturator fascia |
| `Anokoksigeal rafe` (anococcygeal raphe) | Strip of connective tissue in which the right and left iliococcygeus and pubococcygeus fibers meet in the midline; it extends from behind the puborectalis to the tip of the coccyx |
| `Koksigeus` (coccygeus), `Piriformis` (piriformis), `Sol / Sağ obturator internus` (left / right obturator internus), `Sol / Sağ obturator internus kirişi` (left / right obturator internus tendon) | Posterior and lateral pelvic wall; the tendon of the obturator internus leaves through the lesser sciatic foramen. The lateral ends of the piriformis and of the tendon are cut |
| `Anokoksigeal bağ` (anococcygeal ligament), `Perineal cisim` (perineal body), `Sakrospinöz bağ` (sacrospinous ligament), `Sakrotuberöz bağ` (sacrotuberous ligament) | Fibrous supports of the midline and the lateral wall |
| `Sol / Sağ iskioanal yağ` (left / right ischioanal fat) | Fat filling the ischioanal fossa: it abuts the obturator internus and the ischial tuberosity laterally, the levator ani and the external sphincter medially, and the skin inferiorly. There is no fat in the anterior midline; the fossa ends at the posterior border of the urogenital diaphragm, except for an anterior recess that extends forward beside the levator |
| `Mezorektum` (mesorectum), `Mezorektal fasya` (mesorectal fascia) | Fatty envelope surrounding the rectum, and the membrane that encloses this fat; both taper toward the levator hiatus and end there |
| `Superior rektal arter / ven ve dalları` (superior rectal artery / vein and branches), `Orta rektal arterler / venler` (middle rectal arteries / veins), `İnferior rektal arterler / venler` (inferior rectal arteries / veins), `İnternal pudendal arterler / venler` (internal pudendal arteries / veins) | Rectal vessels and their sources. The superior rectal artery divides into two at the level of S3; the internal pudendal vessels taper off on the inner surface of the ischiopubic ramus |
| `İç hemoroidal pleksus` (internal hemorrhoidal plexus), `Dış hemoroidal pleksus` (external hemorrhoidal plexus) | Venous networks above and below the dentate line; the internal plexus bulges at the 3, 7 and 11 o'clock positions |
| `Pudendal sinir ve dalları` (pudendal nerve and its branches) | S2–S4 roots, trunk, inferior rectal nerve, beginning of the perineal nerve; the trunk tapers off at the ischiopubic ramus |
| `Sakrum` (sacrum), `Koksiks` (coccyx), `Sol / Sağ kalça kemiği` (left / right hip bone), `Pubik simfiz` (pubic symphysis) | Bones simplified for orientation; only the part of the hip bone that surrounds the true pelvis |

## Layers

In glTF, layers are switched on and off by material name. The materials of each structure carry its name: `<X> material`, `<X> window material` (the part in front), `<X> cut material` (cut surface). To hide a structure, hide all three; to open the section, hide every `... window material`.

| Layer | Materials to hide |
| --- | --- |
| Coronal section | all materials whose names end in ` window material` (31) |
| Bones | `Sacrum material`, `Left hip bone ...`, `Right hip bone ...`, `Pubic symphysis window material` |
| Left lateral wall (for the view from the left) | `Left hip bone ...`, `Left obturator internus ...`, `Left ischioanal fat ...`, `Pelvic ligaments material` |
| Ischioanal fat | `Left ischioanal fat ...`, `Right ischioanal fat ...` |
| Levator ani and coccygeus | `Puborectalis ...`, `Pubococcygeus ...`, `Iliococcygeus ...`, `Tendinous arch ...`, `Coccygeus material`, `Anococcygeal ligament material` |
| External anal sphincter | `Deep external sphincter ...`, `Superficial external sphincter ...`, `Subcutaneous external sphincter ...` |
| Intersphincteric region | `Conjoined longitudinal muscle ...`, `Intersphincteric plane ...` |
| Internal anal sphincter | `Internal anal sphincter ...` |
| Mesorectum | `Mesorectum ...`, `Mesorectal fascia ...` |
| Rectal wall | `Rectal longitudinal muscle ...`, `Rectal circular muscle ...`, `Submucosa ...`, `Rectal mucosa ...`, `Anal canal lining ...` |
| Vessels | `Rectal arteries ...`, `Rectal veins ...`, `Internal haemorrhoidal plexus ...`, `External haemorrhoidal plexus ...` |
| Pudendal nerve | `Pudendal nerve ...` |
| Skin | `Perianal skin ...` |

`Anococcygeal ligament material` belongs to both the ligament and the raphe; the tendon carries the material of the obturator internus. Structures that lie entirely behind the section (`Sacrum`, `Coccygeus`, `Piriformis`, `Pelvic ligaments`, `Anococcygeal ligament`) have no window and no cut surface. The pubic symphysis and the perineal body lie entirely in front: they carry only ` window material` and are removed when the section is opened. The sacrum is left uncut, together with its upper part that projects in front of the cut surface. Inner structures such as the internal sphincter, submucosa and plexus are visible only when the outer ones are hidden or in the section.

`markers.json` gives the marker positions of 28 structures (glTF axes, meters). `view` is the direction from which the camera looks at the structure; `normal` determines the angles from which the marker appears prominent. The `durum` (state) field tells which layer must be hidden for the structure to be visible: `kesit` (coronal section); `yag` (ischioanal fat); `kesit+yag` (section and fat); `yan` (left lateral wall, ligaments and fat); `arka` (fat and ligaments); `pelvis` (bones and fat).

## Use with the bowel model

The axes and origin are the same as in the [bowel model](../bowel/README.md). The rectum of this model starts at the lower end of the rectosigmoid junction of the bowel model with the same center, direction and radius; below that point it follows its own axis and does not coincide with the rectum of the bowel model. When the two models are loaded together, the following list is applied to the scene of the bowel model (machine-readable form: `with-bowel.json`):

1. **Hide** (by object name): `Rektum` (rectum), `Anal kanal` (anal canal), `Kolon penceresi (rektum)` (colon window, rectum), `Mezorektum` (mesorectum), `Kolon mukozası` (colon mucosa), `Kolon kesiti` (colon section). This cannot be done by material; `Rectum material` and `Mesocolon material` are also used on other parts. This model also has an object named `Mezorektum`: the list applies only to the bowel model.
2. **Clip:** `Arterler` (arteries) and `Venler` (veins). In the bowel model the rectal branches are in the same object as all the mesenteric vessels; if that object is hidden, all of them disappear. The clipping plane (three.js `Plane`, glTF axes, meters) has the normal `(0, 0.7071, 0.7071)` and the constant `0.1079`. The inferior mesenteric artery and vein are cut where the superior rectal vessels of this model begin, so the trunks continue without interruption. If the viewer does not support clipping planes, the two objects must be hidden; the mesenteric vessels are then not visible either.
3. **Do not open:** `Kolon pencereleri` (colon windows). Because the inner surface and the section are hidden, there is nothing behind the windows of the cecum and transverse colon.

An automated check on the two finished GLB files applies this list and tests that none of the remaining bowel parts enters any object of this model. The only contact is at the ring where the rectums of the two models join (at most 0.5 mm). If the list is not applied in full, the result is not clean: the rectal vessels are drawn twice, and two walls overlap in the coronal section.

The files of the bowel model were not changed. If the rectal branches are made a separate object there, clipping will no longer be needed.

## Technical details

- About 308,000 vertices, 563,000 triangles, 5.0 MB; 113 objects, 94 materials
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`
- Axes: +X patient's left, +Y up, +Z anterior; unit meter. Origin: midline, L4-L5 level, in front of the spine

## Images

![Sphincter section](images/sphincter-section.webp)

![Anterior view](images/anterior.webp)

![Posterior view, ischioanal fat hidden](images/posterior.webp)

![Pelvic floor from the left, left lateral wall hidden](images/left-lateral.webp)

![Levator ani, coccygeus and anococcygeal raphe, from the front and above; rectum and external sphincter hidden](images/levator-plate.webp)

![Vessels and nerves, posterior view](images/vessels-and-nerves.webp)

## Limitations

- **The rectum begins in front of S4 and S5, not in front of S3:** its upper end is 16 mm below the lower border of S3. The rectum has to start where the rectosigmoid junction of the bowel model ends; that junction begins in front of S3. When both models are shown together, the transition zone lies entirely in front of S3–S5.
- **The pelvis is low relative to the spinal level of the bowel model:** the sacral promontory is 77 mm below the origin at the L4-L5 level; about 40 mm would be expected (estimate). This was chosen so that the rectum, anorectal junction and anus lie in the correct position relative to the bones. Because the lumbar vertebrae are not shown, the discrepancy is not visible in either model; it must be taken into account if a spine is added to this model.
- The anorectal angle is 120°: at the upper end of the accepted range (79–121°; mean ± 2 standard deviations, calculated from data on healthy women). No measurements in men were found for the levels of the anorectal junction, anal verge and perineum; the comparison was made with data from women. This model must not be used to teach values for the angle or for perineal descent.
- The mesorectum is thin compared with the published median (fat area at the level of the ischial spine 17 cm², median 44 cm²).
- The bladder, prostate, seminal vesicles, urethra, Denonvilliers' fascia, urogenital diaphragm and pelvic autonomic nerves are not shown; the urogenital hiatus between the two limbs of the puborectalis is therefore empty. In female anatomy the external sphincter is shorter anteriorly; the model has not been adapted to female anatomy.
- The forward continuation of the internal pudendal vessels and the pudendal nerve (the dorsal and deep branches to the penis, and the perineal branches) is not shown; the trunks are deliberately tapered and ended on the inner surface of the ischiopubic ramus. The tendon of the obturator internus is cut before it reaches the greater trochanter.
- Showing the external sphincter as three separate rings and the intersphincteric plane as a smooth sheet is a simplification for teaching. The strands of the longitudinal muscle that pierce the subcutaneous sphincter are drawn only on the cut surface; they are not a separate mesh.
- The posterior sacral foramina are shallow pits and do not open into the sacral canal; the nerve roots begin inside the bone, at the bottom of the anterior foramina.
- The lymph nodes, gluteus maximus, obturator membrane and fasciae (except the mesorectal fascia) are not separate objects. The fascia of Alcock's canal is not drawn; the vessels and nerve run against the obturator internus, within the ischioanal fat.
- The bones are for orientation: the iliac wings, spine and femur are not shown.
