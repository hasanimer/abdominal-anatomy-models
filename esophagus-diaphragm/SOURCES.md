# Measurements and sources of the esophagus and diaphragm model

English | [Türkçe](SOURCES.tr.md)

Last checked: December 29, 2026.

An automated check, run on the finished model, compared its measurements with the published values. The thickness of the esophageal wall, diaphragm muscle, tendon and crura, the coronal diameter, the hiatus, the diameters of the aorta, the diameter of the azygos vein where it opens into the superior vena cava, the width of the trachea, the intersections between parts and whether the meshes are closed are read from the finished mesh. Lengths, angles and most of the levels, as well as the diameter or cross-sectional area of the main bronchi, the beginning of the azygos vein, the superior vena cava and the phrenic nerves, are computed from the axes of the model and the radii set along them; the wall thickness and the number of rings of the trachea are values given to the model. The surface area of the diaphragm and the share of the tendon are computed from the surface before thickness was added to the sheet.

The model passes all 353 rules. The range rule is mean ± 2 standard deviations; if no deviation is given, the smallest and largest values in the source or the confidence interval are used. If the source gives only a single value or a description without numbers, we set the limit ourselves; these limits are called "tolerances we set", and they are listed in the section [Tolerances we set](#tolerances-we-set). The numerical ranges were written before the results were seen, and none was widened; one (between the median arcuate ligament and the celiac trunk) was removed as a rule because it measured a different length from the one in the source. After the first run, the way two checks measured was corrected (the margin of the hiatus was being read incompletely; the place where the phrenic vein crosses the artery was excluded from the rule that these vessels lie against the surface of the diaphragm), and several rules on anatomical relations were added.

Two things are recorded separately from the rules:

- *The five known deviations recorded by the check:* the length of the abdominal esophagus; the ratio of the abdominal to the thoracic part of the lower esophageal sphincter; the abdominal esophagus entering the left lobe of the liver model; the upper end of the aorta in the pancreas model entering the crura; the falciform ligament in the liver model intersecting the right 7th cartilage. Details of these, and the other deviations, are in the section [Known deviations](#known-deviations).
- *Values that are measured but are not rules:* the width of the hiatus (20.7 mm); the distance from the center of the median arcuate ligament to the celiac trunk; the distance from the right renal artery in the pancreas and kidney models to the crura; how far the stomach, greater omentum, spleen, kidneys and adrenal glands pass beyond the abdominal surface of the diaphragm.

In the text, x, y and z are the axes of the model (mm): +x is the patient's left, +y is posterior, +z is up. The origin is in the midline, on the anterior surface of the L2 body at half its height. In the GLB file, +z corresponds to +Y and +y to −Z.

**Second review.** A second AI agent, which had not made the model, compared it with the sources. All the cited abstracts and open full texts were opened again; the numbers quoted from them were found to be correct. However, the model passed the left phrenic nerve through the tendon, which contradicted its own source, and a different value that one source gives for the area of the hiatus was missing from this document. For each defect found, a new rule measured on the finished mesh was written; the measurements concerning the spine, the distance of the tendon from the edge, the tear at the edge, the tissue pierced by the nerve, the difference between the crura, the leaflets of the tendon, the continuity of the vagus nerves with the vagal trunks and the ends of the arcuate ligaments (which were up to 18 mm away from bone) did not meet these rules in the old model. The old numerical ranges were not touched. Two old checks changed: the expected width of the GLB became 0.30–0.34 m because the ribs were added; the rule for the arcuate ligaments looked only at the nearest point of the ligament (3 mm) and passed without testing anything, and it now looks for each of the four ends separately (3.5 mm). In a few of the new rules, the way of measuring was corrected after the first run (the ends of the crura were being mixed with the samples of the costal slips; the width of the lumbocostal triangle was being measured along the wrong axis; two nerve rules did not detect the defect).

**Third review.** Another AI agent, which had not made the model, examined the delivered GLB; all the defects found were confirmed by measurement. For each of them, a rule measured on the finished mesh was written; the model before correction fails 14 of the new rules.

- *The inferior phrenic arteries pierced the median arcuate ligament* (166 triangles; about 4 mm of the length of the arterial axis lay inside the ligament). They now pass forward beneath the lower edge of the ligament and diverge on the anterior surface of the crura; the smallest distance is 0.2 mm to the ligament and 0.7 mm to the celiac trunk. The old check could not see this because it allowed the artery to touch the diaphragm; the new rules do not depend on that allowance.
- *The costal margin entered the omentum and the gastroepiploic vessels of the stomach model*; the sentence "it does not touch any of them" was wrong. The rule now reads the GLB files of the neighboring models.
- *Detached pieces:* the piece of the left lumbar fibers that lay below the medial arcuate ligament was assigned to the left crus; each part of the diaphragm is a single piece (the triangles are one piece each on the right and left). The band of the median arcuate ligament no longer hangs backward from the lateral surface of the crus.
- *The distance between the median arcuate ligament and the celiac trunk* is measured as defined in the source and is recorded as information.
- *The edge of the cartilages was jagged* (deviation from the average taken over 8 mm of the edge 0.06–0.07 mm; now 0.025 mm; the limit of 0.035 mm is a tolerance we set). *The broken line on the abdominal esophagus* was 370 triangles of zero area left in a mesh that had been divided twice at the same place.

These reviews do not replace review by a physician; the model is awaiting physician review.

(A): only the abstract of the source was read.

Gray 1918: Henry Gray, *Anatomy of the Human Body*, 20th edition; it is in the public domain, and the links lead to an online copy of the text.

## Esophagus

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Length: from the lower border of the cricoid to the esophagogastric junction | 249.5 mm | 23–25 cm | [Gray 1918](https://theodora.com/anatomy/the_esophagus.html) |
| From the cricoid to the upper end of the lower sphincter | 217 mm | from the lower end of the upper sphincter to the upper end of the lower sphincter 22.06 ± 1.52 cm (30 healthy volunteers, high-resolution manometry) | [PMC10577459](https://europepmc.org/article/PMC/PMC10577459) |
| Length of the lower esophageal sphincter | 31 mm | 2.9 ± 0.5 cm (solid-state), 2.9 ± 0.6 cm (water-perfused) | [PMC12344881](https://europepmc.org/article/PMC/PMC12344881) |
| Wall thickness, contracted: cervical / thoracic / retrocardiac / intra-abdominal | 4.7 / 4.7 / 4.2 / 5.5 mm | 4.67 (4.36–4.86) / 4.56 (4.31–4.87) / 4.05 (3.71–4.21) / 5.68 (5.28–6.09) mm; distended wall 1.9–2.7 mm (CT, n = 110) | [18929453 (A)](https://europepmc.org/article/MED/18929453) |
| Share of the layers | muscle 45–55%, mucosa and submucosa 39–51% | in the cervical part, muscle 1.01, mucosa and submucosa 1.31 mm (ultrasound, n = 374); no separate thickness was found for the mucosa, submucosa, circular muscle and longitudinal muscle | [PMC13736226](https://europepmc.org/article/PMC/PMC13736226) |
| Anteroposterior diameter of the thoracic part | at most 15.1 mm | up to 16 mm (MRI and cadaver) | [8776769 (A)](https://europepmc.org/article/MED/8776769) |
| Width, behind the heart | 20 mm | width of contact with the left atrium 18.9 ± 4.4 mm (CT; not made a rule, because what is measured is different) | [16360083 (A)](https://europepmc.org/article/MED/16360083) |
| Curves, constrictions, course from C6 to T11 | to the left in the neck, in the midline at T5, then to the left and forward; the narrowest places are the beginning, the aortic arch, the left main bronchus and the hiatus | same description | [Gray 1918](https://theodora.com/anatomy/the_esophagus.html) |
| Muscle of the lower sphincter | the circular muscle thickens from 1.05 mm to 1.95 mm | not a ring, but sling fibers on the greater curvature side and clasp fibers on the lesser curvature side; the thickening is asymmetric | [7778032 (A)](https://europepmc.org/article/MED/7778032) |

## Diaphragm

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Coronal diameter, along the surface | 470 mm | median 48.5 cm (41.0–51.1; 10 cadavers, in situ) | [43200374 (A)](https://europepmc.org/article/MED/43200374) |
| Surface area | 1081 cm² | median 1134 cm²; the range is not in the abstract | [43200374 (A)](https://europepmc.org/article/MED/43200374) |
| Leaflets of the central tendon: right / middle / left | 168 / 78 / 68 cm² | the right is the largest, the middle leaflet, facing the xiphoid, is second, the left is the smallest; no measurements given | [Gray 1918](https://theodora.com/anatomy/the_muscles_of_the_thorax.html) |
| Share of the central tendon | 28% | 39.3% (single value; tolerance we set ±12 percentage points) | [43200374 (A)](https://europepmc.org/article/MED/43200374) |
| Muscle / tendon thickness | 2.4 / 0.85 mm | median 1.91 (1.51–2.66) / 0.86 mm (0.83–0.90); muscle 2.9–3.0 mm where the nerve enters | [43200374 (A)](https://europepmc.org/article/MED/43200374), [15055848 (A)](https://europepmc.org/article/MED/15055848) |
| Crus thickness at the level of the celiac trunk: right / left | 4.1 / 3.4 mm | 3.6 ± 1.3 / 3.0 ± 1.4 mm (CT) | [28549021 (A)](https://europepmc.org/article/MED/28549021) |
| Crus thickness at the level of L1: right / left | 4.4 / 3.8 mm | 4.4 ± 1.6 / 3.6 ± 1.7 mm (CT) | [28549021 (A)](https://europepmc.org/article/MED/28549021) |
| Distance of the domes from the top of T1: right / left | 8.2 / 8.7 vertebral levels | 9.7 ± 0.8 / 10.2 ± 0.8 (chest radiograph, standing, in deep inspiration) | [12796184 (A)](https://europepmc.org/article/MED/12796184) |
| Area of the esophageal hiatus | 3.95 cm² | 5.84 cm² at autopsy (3.62–9.56); 2.88 ± 0.74 cm² on CT in men; for healthy people, the abstract of another CT series gives 10.4 cm² and its full text 8.1 cm², and the diameters it gives (18 × 10 mm) fit neither; for this reason it was not made into a rule | [19826867 (A)](https://europepmc.org/article/MED/19826867), [35608656 (A)](https://europepmc.org/article/MED/35608656), [PMC6955188](https://europepmc.org/article/PMC/PMC6955188) |
| Long axis of the hiatus | 38 mm | length of the crura along the hiatus 3.6 cm (2.7–4.6) | [19826867 (A)](https://europepmc.org/article/MED/19826867) |
| Fibers forming the hiatus | the entire margin is the right crus; the left crus does not reach the margin | on CT, the right crus in all normal subjects; in dissection, mainly the right crus in 62%, with the left crus only at the posterior margin | [PMC6955188](https://europepmc.org/article/PMC/PMC6955188), [2268060 (A)](https://europepmc.org/article/MED/2268060) |
| Height of the median arcuate ligament | 7.7 mm | "thickness" 7.79 ± 2.58 mm (CT; the direction of measurement is not stated in the abstract) | [38494467 (A)](https://europepmc.org/article/MED/38494467) |
| Distance between the **center** of the median arcuate ligament and the celiac trunk (information, not a rule) | 4.3 mm to the upper wall of the trunk, 8.0 mm to its axis; the lower edge of the ligament is 0.5 mm above the upper wall | 1.32 ± 2.04 mm between the trunk and the center of the ligament (250 CT scans); the abstract does not say from which point of the trunk this was measured. The value measured from the upper wall is within the mean ± 2 standard deviations, the value measured from the axis is outside it | [38494467 (A)](https://europepmc.org/article/MED/38494467) |
| Level of the openings: vena cava / esophagus / aorta | T9–T10 / T10 / T12 | Gray: T8–T9 disc / T10 / T12; CT in the living: T10 / T11 (no level for the aorta in the abstract); in adolescents T9–T10 / T10 / T11 | [Gray 1918](https://theodora.com/anatomy/the_muscles_of_the_thorax.html), [26032163 (A)](https://europepmc.org/article/MED/26032163), [30758865 (A)](https://europepmc.org/article/MED/30758865) |
| Sternocostal and lumbocostal triangles | 64–65 and 191–203 mm², closed by a membrane 0.53 mm thick | the muscle fibers are deficient and are replaced by loose connective tissue; no measurement was found (tolerance we set 60–220 and 60–320 mm²). In none of 40 bodies does the superior epigastric artery pass through this gap; it descends in front of the diaphragm; the artery was not modeled | [Gray 1918](https://theodora.com/anatomy/the_muscles_of_the_thorax.html), [PMC13179270](https://europepmc.org/article/PMC/PMC13179270) |
| Origins of the muscle | two slips from the back of the xiphoid, six slips on each side from the inner surface of ribs 7 to 12; the lower ends of the crura are tendinous | same description | [Gray 1918](https://theodora.com/anatomy/the_muscles_of_the_thorax.html) |
| Parts, arches, ends of the crura (right L3, left L2) | same arrangement | description without numbers | [Gray 1918](https://theodora.com/anatomy/the_muscles_of_the_thorax.html) |
| Phrenoesophageal ligament | prominent upper leaf, short lower leaf; it enters the esophageal wall | prominent upper leaf, ill-defined lower leaf; it enters the esophageal wall; no length or thickness given | [10340456 (A)](https://europepmc.org/article/MED/10340456) |

## Airway, vessels and nerves

Vessel diameters are outer diameters; airway diameters are those of the lumen.

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Trachea: length / lumen width / wall / rings | 102 / 18.1 / 1.83 mm / 18 | 103.8 ± 8.5 / 17.31 ± 2.57 / 1.83 ± 0.36 mm / 19 ± 3 (10 cadavers) | [PMC5771073](https://europepmc.org/article/PMC/PMC5771073) |
| Main bronchus lumen: right / left | 14.9 / 12.9 mm | in men 14.25 ± 1.96 / 13.15 ± 1.66 mm (CT; a table in the same paper gives 15.1 ± 1.4 for the right) | [PMC12787267](https://europepmc.org/article/PMC/PMC12787267) |
| Main bronchus length: right / left | 22 / 46 mm | about 25 / 50 mm | [Gray 1918](https://theodora.com/anatomy/the_trachea_and_bronchi.html) |
| Subcarinal angle | 69° | 58.3 ± 10.6° (chest radiograph; preprint, not peer reviewed) | [10.21203/rs.3.rs-9952437 (A)](https://doi.org/10.21203/rs.3.rs-9952437/v1) |
| Aorta: ascending / arch / descending (T7) / at the hiatus | 29.5 / 25.9 / 23.8 / 22.6 mm | in men 29.8 ± 3.8 / 25.7 ± 3.2 / 22.6 ± 3.5 mm; 22.4 ± 3.8 mm above L1 | [PMC13065947](https://europepmc.org/article/PMC/PMC13065947), [PMC8917002](https://europepmc.org/article/PMC/PMC8917002) |
| Azygos vein: beginning / where it opens into the superior vena cava | 4.2 / 8.4 mm | 4.05 (2.0–7.5) / 8.56 mm (5.0–12.2; 48 cadavers) | [PMC12109007](https://europepmc.org/article/PMC/PMC12109007) |
| Level of the azygos arch | T4–T5 | T5 55%, T4 40%, T6 5% (200 CT scans) | [PMC12109007](https://europepmc.org/article/PMC/PMC12109007) |
| Cross-sectional area of the superior vena cava | 296 mm² | median 297 mm² (tolerance we set ±20%) | [37338506 (A)](https://europepmc.org/article/MED/37338506) |
| Origin of the inferior phrenic arteries | both separately from the aorta, just above the celiac trunk | separate aortic origin 55.6% (18 cadavers); 29% in another series; on CT, common trunk 29.5%, most of the separate origins from the celiac trunk | [43197100 (A)](https://europepmc.org/article/MED/43197100), [32710792 (A)](https://europepmc.org/article/MED/32710792), [PMC5313521](https://europepmc.org/article/PMC/PMC5313521) |
| Course of the inferior phrenic vessels | the arteries arise on either side of the celiac trunk, pass forward beneath the median arcuate ligament and diverge on the anterior surface of the crura; the right artery passes behind and to the right of the vena cava, the left artery behind the esophagus and to the left of the hiatus; the veins drain into the vena cava | the arteries arise from the front of the aorta, just above the celiac trunk, and diverge as they pass in front of the crura; the other relations are the same. The passage beneath the ligament was inferred from this origin and from the border of the aortic hiatus; no measurement given | [Gray 1918](https://theodora.com/anatomy/the_abdominal_aorta.html), [43197100 (A)](https://europepmc.org/article/MED/43197100) |
| Vagal trunks at the hiatus | one anterior, one posterior | single anterior trunk 65.7%, single posterior trunk 85.1% (67 autopsies) | [33388862 (A)](https://europepmc.org/article/MED/33388862) |
| Position and thickness of the vagal trunks | the anterior trunk is 29°, 33° and 52° to the right of the anterior midline (from top to bottom), 2.6 mm; the posterior trunk is on the right posterior wall, 3.0 mm | the left vagus passes to the front and the right vagus to the back; the anterior trunk adheres to the wall and descends from upper left to lower right; the posterior trunk is thicker and lies in the loose tissue outside the right posterior wall (cadaver; no angle or diameter given) | [Gray 1918](https://theodora.com/anatomy/the_vagus_nerve.html), [PMC8502372](https://europepmc.org/article/PMC/PMC8502372) |
| Diameter of the phrenic nerve above the diaphragm: right / left | 2.1 / 1.9 mm | 2.1 (1–2.9) / 1.9 mm (1.2–2.7) | [PMC10532453](https://europepmc.org/article/PMC/PMC10532453) |
| Length of the phrenic nerve, from the clavicle: right / left | 191 / 234 mm | 23 (18–27) / 26 cm (23–39) | [PMC10532453](https://europepmc.org/article/PMC/PMC10532453) |
| Where the left phrenic nerve pierces the diaphragm | costal muscle, in front of the central tendon | costal muscle in 99.5% of specimens (400 specimens) | [31513915 (A)](https://europepmc.org/article/MED/31513915) |
| Distance from the entry point of the left phrenic nerve to the left margin of the hiatus | 70 mm | 5.8 ± 2.2 cm (400 specimens) | [31513915 (A)](https://europepmc.org/article/MED/31513915) |
| Branches of the phrenic nerve | three each on the right and left | 3 main branches on the right, 2–5 on the left | [35077891 (A)](https://europepmc.org/article/MED/35077891) |
| Course of the vagus, recurrent nerves, thoracic duct and azygos system | – | description without numbers | Gray 1918: [vagus](https://theodora.com/anatomy/the_vagus_nerve.html), [veins of the thorax](https://theodora.com/anatomy/the_veins_of_the_upper_extremity_and_thorax.html), [descending aorta](https://theodora.com/anatomy/the_descending_aorta.html), [thoracic duct](https://theodora.com/anatomy/the_thoractic_duct.html) |

## Skeleton

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Width of the L1 body | 40.2 mm | 46 ± 5.69 mm at the upper border (CT, n = 557) | [PMC8917002](https://europepmc.org/article/PMC/PMC8917002) |
| Change in vertebral body width: T1 / T4 / T8 / T12 / L3 | 27.7 / 25.4 / 27.4 / 38.4 / 43.5 mm | narrows from T1 to T4, then widens toward L4–L5 (240 skeletons; no numbers in the abstract) | [17729333 (A)](https://europepmc.org/article/MED/17729333) |
| Height of the thoracic discs | mean 5.9 mm | 4.5–7.2 mm (30 bodies) | [21615399 (A)](https://europepmc.org/article/MED/21615399) |
| Costal margin, lower ribs, xiphoid, vertebral processes | the 7th cartilage attaches to the sternum, the 8th to 10th each to the one above, the tips of the 11th and 12th ribs are free; the processes of T11 and T12 are short | description without numbers | Gray 1918: [cartilages](https://theodora.com/anatomy/the_costal_cartilages.html), [ribs](https://theodora.com/anatomy/the_ribs.html), [sternum](https://theodora.com/anatomy/the_sternum.html), [thoracic vertebrae](https://theodora.com/anatomy/the_thoracic_vertebrae.html) |

## Placement

The levels from L3 to T12 were taken from the kidney model. Above that, the vertebrae were arranged so that the total length of the thoracic spine is 28 cm ([Gray 1918](https://theodora.com/anatomy/the_vertebral_column_as_a_whole.html); 28.1 cm in the model) and the thoracic kyphosis is 30.0 ± 9.7° ([PMC12499943](https://europepmc.org/article/PMC/PMC12499943); 23° in the model); the heights of the individual vertebrae are estimates. The abdominal part of the esophagus runs 3.5–10.8 mm away from the axis in the stomach model; the esophagogastric junctions of the two models are 6.5 mm apart (with the stomach model of December 28, 2026).

**Shift relative to the liver model.** The origin of the liver is the upper border of L1 and the center of the vertebral body; in the common frame this point is (0, +16, +46) mm. z = 46 is the upper border of L1 in the pancreas model; 16 mm was taken as half the depth of the L1 body (estimate). Test: the vena cava of the shifted liver is on average 1.5 mm away from the one in this model and 8.3 mm away from the one in the pancreas model. The inner surface of the diaphragm does not enter the liver dome (z > 125 mm, 816 points) anywhere; the gap is 3.5 mm at the median and 0.5 mm at the least.

## Known deviations

- **The abdominal esophagus** is 25 mm long from the plane of the hiatus; Gray gives about 12.5 mm. It was kept long to come closer to the junction in the stomach model.
- **The lower esophageal sphincter:** its abdominal part is 3.4 times as long as its thoracic part; in manometry this ratio is 1.04–1.29 ([10770366 (A)](https://europepmc.org/article/MED/10770366)). The cause is the deviation above.
- **The total share of the central tendon** (28%) is 11 percentage points below the only published value (39%). The tendon ends at the shoulder of the domes (z = 95 mm); increasing its share would have left short muscle fibers on the lateral wall.
- **With the liver model:** the abdominal esophagus enters the left lobe from behind by at most 12.4 mm; the esophageal groove on the liver is 10–15 mm farther back. In a shared scene, one of the two must be shifted or one of them hidden.
- **The caudate region of the liver** enters the right crus by at most 8.7 mm (z 58–119 mm): at this level the posterior surface of the liver model lies even behind the anterior wall of the aorta. This cannot be corrected from this model.
- **With the kidney model:** the adrenal glands pass beyond the abdominal surface of the diaphragm by at most 3.9 mm and the kidneys by 2.1 mm. The stomach and spleen models (GLB files of December 29, 2026) do not; 0.8 and 0.2 mm remain at the closest points.
- **The costal margin and the xiphoid** do not touch any part of the stomach, spleen, kidney and pancreas models. In the liver model, only the cut anterior edge of the falciform ligament, which runs to the abdominal wall, intersects the right 7th cartilage (236 triangles; x −30 to −21, z 100–125 mm). At this level the ligament passes 16 mm beyond the abdominal surface of the diaphragm; moving the cartilage does not solve this.
- **The left anterolateral chest wall** was moved outward by at most 9.3 mm around x = 104, z = 36 mm, to make room for the greater omentum and the left gastroepiploic vessels of the stomach model (estimate; based on the neighboring model, not on a source). Because the muscular slips moved together with the cartilages, the attachment distance did not change (median 1.2–2.3 mm in the left 8th to 10th slips). There is no such widening on the right.
- **The inferior phrenic vessels** stand out 1–3 mm from the abdominal surface of the diaphragm; because the surfaces of the neighboring models were not hollowed out for them, they enter the gastric fundus by 0.3 mm and the medial side of the inferior vena cava in the pancreas and kidney models by 0.8 mm. The part of the right artery behind the vena cava, together with the crus, lies inside the caudate region of the liver (the same mismatch as above).
- **The cervical end of the thoracic duct** is cut at z 330 mm. In reality it arches to the left, passes in front of the phrenic nerve and opens into the angle where the left internal jugular vein and the left subclavian vein join (Gray). The venous angle and the veins of the neck are not in the model; a venous stump alone was not added, because this would have required repositioning the upper part of the left phrenic nerve and of the neck vessels.
- **With the pancreas and kidney models:** the aortas of the two models are 8 mm apart at the level of T12; the aorta of this model passes between them (at most 5.9 and 4.0 mm away). The upper end of the aorta in the pancreas model enters the crura by at most 5.4 mm. The renal arteries overlap the right crus by 2–3 mm. The fat bed in the kidney model extends into the region left empty for the psoas.
- **The left lateral wall** is 164 mm from the midline, the right 137 mm. Because the splenic hilum is at x = 121 mm in the pancreas model, the wall was extended to the left to leave room for the spleen.
- **The domes** are about two standard deviations higher than the radiographic mean: the radiograph is taken standing in deep inspiration, while the model shows the supine position after expiration; the height comes from the liver model.
- **The median arcuate ligament** is a separate, distinct band in the model; in reality it is a tendinous arch whose border is often indistinct (Gray).
- **The anterior vagal trunk** is 33° to the right of the midline at the hiatus. In the midline it would have lain over the esophageal window and disappeared when the cutaway was opened; the source gives no angle.
- **Ribs.** Ribs 7 to 10 are cut just beyond the costochondral junction, and there are no ribs on T10 and the vertebrae above it. The lateral wall, where the diaphragm rests on these ribs, therefore appears open.
- **The sternocostal triangle** lies behind the 7th cartilage in the anterior view; to see all of it, the costal margin must be hidden.
- **Not shown:** the heart and pericardium, lungs, pleura, peritoneum, the rest of the chest wall and ribs 1 to 6, the psoas and quadratus lumborum (their places were left empty in the shape of the diaphragm), transversus abdominis, superior epigastric vessels, larynx, thyroid, lymph nodes, bronchial arteries, pulmonary trunk and pulmonary arteries and veins, ligamentum arteriosum (the landmark where the left recurrent nerve turns beneath the aortic arch), right and left brachiocephalic veins, subclavian and jugular veins and the left venous angle, intercostal vessels, accessory hemiazygos vein, splanchnic nerves, sympathetic trunk, superior phrenic and musculophrenic vessels, and the fat pad at the hiatus. Because the heart is not shown, the phrenic nerves run through empty space along the line of the lateral surface of the pericardium.

## Tolerances we set

Where no published range was found, we set the limit ourselves:

| Measurement | Published basis | Tolerance we set | In the model |
| --- | --- | --- | --- |
| Anteroposterior diameter of the thoracic esophagus, lower limit | the source gives only the upper limit (16 mm) | at least 8 mm | 15.1 mm |
| Surface area of the diaphragm | median 1134 cm² | ±15% (964–1304 cm²) | 1081 cm² |
| Share of the central tendon | 39.3% | ±12 percentage points (27.3–51.3%) | 28% |
| Main bronchus length: right / left | about 25 / 50 mm | ±6 / ±8 mm | 22 / 46 mm |
| Cross-sectional area of the superior vena cava | median 297 mm² | ±20% (238–356 mm²) | 296 mm² |
| Length of the thoracic spine | 28 cm | ±5% (266–294 mm) | 281 mm |
| Area of the sternocostal triangle, each side | no measurement found | 60–220 mm² | 64 / 65 mm² (right / left) |
| Area of the lumbocostal triangle, each side | no measurement found | 60–320 mm² | 191 / 203 mm² (right / left) |
| Height of the lower edge of the median arcuate ligament above the upper wall of the celiac trunk | – | 0–5 mm | 0.5 mm |
| Depth to which the root of the inferior phrenic artery is embedded in the crus (z < 78 mm) | – | less than 1 mm | within the limit |
| Distance from the entry point of the right phrenic nerve to the wall of the vena cava | – | 0–15 mm | 5.8 mm |
| Change in direction of the phrenic nerve trunks over an 8 mm step | – | less than 40° | within the limit |
| Distance of the central tendon from the free costal edge | – | more than 5 mm | within the limit |
| Change in direction of the costal edge over a 3 mm step (so that there is no sharp tear) | – | less than 110° | within the limit |
| Roughness of the cartilage edge | – | less than 0.035 mm | 0.025 mm |
| Places where the parts of the esophagus join | – | shared vertices; color difference at most 0.12 (on a scale of 0–1); at most 4 triangles of zero area | within the limit |
| Distance of the aortic axis from that of the pancreas / kidney model, maximum | – | the radius of the aorta (11.3 mm) | 5.9 / 4.0 mm |
| Distance of the inferior vena cava from that of the shifted liver model, mean | – | at most 5 mm | 1.5 mm |
| Distance of the vena cava of the shifted liver from that of the pancreas model, mean | – | at most 9 mm | 8.3 mm |

The distances and angles in the rules on contact, position and shape are also mostly our own choice. Examples: the ends of the arcuate ligaments must be within 3.5 mm of bone, and the muscular slips must be within 3 mm of the rib to which they attach at the closest point and within 6 mm at the median; the median gap between the liver dome and the diaphragm must be 0.5–5 mm.

## Based on estimates

The three-dimensional position points of the structures (the sources give diameter, length, level and relations, not coordinates); the anteroposterior component of the liver shift; the individual heights of the vertebrae (T11 and above), the width and depth of the bodies (except L1), the curve of their anterior surface and the shape of their processes; the heights of the costal edge, the width of the muscular slips and the clefts between them; the shape and length of the costal margin, the xiphoid (36 mm) and the 11th and 12th ribs, and the flat, blunt-edged cross-section of the cartilage (5.6 × 12.2 mm); the widening of the left chest wall; the size of the triangles; the shape of the border of the tendon and the line separating its leaflets; the course of the individual crural fibers and the border between the right and left crus; the width of the crura; the thickness of the arcuate ligaments; the space between the hiatus and the esophagus; the length and thickness of the phrenoesophageal leaves; the thickness of the adventitia and of the individual layers; the number and shape of the mucosal folds; the serrations of the Z line; the shape of the cardia; the measurements of the cricoid and the cricopharyngeus muscle; the diameters of the vagus (3–3.5 mm), vagal trunks (2.6–3 mm), plexus and recurrent nerves; the branching of the plexus; the diameters and branching of the thoracic duct (2.6–3.4 mm), hemiazygos vein, inferior phrenic arteries (about 3 mm, at the root) and veins, and the curvature with which the arteries turn forward beneath the ligament (for the inferior phrenic arteries, only a lumen of 1.7–2.0 mm in case reports was found: [22949218 (A)](https://europepmc.org/article/MED/22949218)); the number and position of the esophageal arteries; the diameter of the vena cava (from the liver and pancreas models); all colors.

**Colors and surface.** The muscle is dark red, the tendon pearly white; this is an estimate based on descriptions in the literature. No photograph and no third-party texture or mesh was used in the model. Red arteries, blue veins and yellow nerves serve teaching. The textures and shapes were produced with code written with AI assistance; they are awaiting physician review.
