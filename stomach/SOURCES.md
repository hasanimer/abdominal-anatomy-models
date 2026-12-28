# Measurements and sources of the stomach model

English | [Türkçe](SOURCES.tr.md)

Last checked: December 28, 2026.

The model was compared automatically with the published values; 229 of 229 checks pass. The curvatures, the volume, the angle of His, the circumference of the esophagogastric junction, the wall thickness of the regions, the pyloric opening and the fold width were measured on the finished mesh. The length and diameter of the vessels and the length of the abdominal esophagus were taken from the centerlines of the model; the muscle share and the thickness of the sphincter, of the antrum close to the pylorus and of the esophageal wall were taken from the wall definition from which the model was built. The height of the gastrosplenic ligament was taken from the definition of the ligament, and the size of the areae gastricae from the surface texture of the mucosa. The points where vessels join each other were checked on the centerlines and radii. Whether the mesh is closed, and that no artery-vein, artery-nerve or vein-nerve pair intersects, was checked triangle by triangle on the finished mesh.

The accepted range is the mean ± 2 standard deviations; if no deviation is given, the smallest and largest values in the source are used. The definitions of three checks were changed after the first results, but their limits were not: how closely the surface branches lie on the stomach is measured from the point where the branch first touches the surface; whether a branch stays on its own surface is tested on its distal half, because the upper arcade lies behind the curvature and the branch turns anteriorly from there; edges that lie on top of each other with a gap of less than 0.02 mm count as closed. Sources that give only a single value or that contradict themselves were not made into checks; they are listed in the tables for information. (A): only the abstract of the source was read.

Vessel diameters in the model are outer diameters; CT diameters are those of the contrast-filled lumen, so the two may differ by about one wall thickness.

## Stomach and abdominal esophagus

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Lesser curvature | 139 mm | 151 ± 16.1 mm (control group); 163 ± 26 mm in total gastrectomy specimens fixed in formalin | [PMC5206315](https://europepmc.org/article/PMC/PMC5206315) |
| Greater curvature (from the cardiac notch to the pylorus) | 398 mm | 374 ± 34.8 mm (control group); 222 ± 31 mm in formalin | [PMC5206315](https://europepmc.org/article/PMC/PMC5206315) |
| Luminal volume | 458 ml | 540 ± 115 ml: after a meal, including gas (MRI). 290 ± 69 ml in cadavers | [27067418 (A)](https://europepmc.org/article/MED/27067418), [PMC9515405](https://europepmc.org/article/PMC/PMC9515405) |
| Angle of His (anterior projection) | 58° | 74.1 ± 10.9° (fluoroscopy, controls); 65.2 ± 19.6° (CT, gastroesophageal flap valve grade I); about 63.5° in cadavers | [9448165 (A)](https://europepmc.org/article/MED/9448165), [PMC5840588](https://europepmc.org/article/PMC/PMC5840588), [PMC9515405](https://europepmc.org/article/PMC/PMC9515405) |
| Length of the abdominal esophagus | 33 mm | 34.6 ± 5.8 mm (CT); 30.6 mm on ultrasound; Gray gives 12.5 mm | [PMC5840588](https://europepmc.org/article/PMC/PMC5840588), [PMC8059267](https://europepmc.org/article/PMC/PMC8059267), [Gray 1918](https://theodora.com/anatomy/the_esophagus.html) |
| Outer circumference of the esophagogastric junction | 67 mm | 71 mm (60–85), at rest | [40518967 (A)](https://europepmc.org/article/MED/40518967) |
| Esophageal wall | 3.6 mm | 3.49 mm (ultrasound) | [PMC8059267](https://europepmc.org/article/PMC/PMC8059267) |
| Wall, full thickness: fundus / body / antrum (median, including the folds) | 2.6 / 3.3 / 4.2 mm | 2.3 ± 0.6 / 2.6 ± 0.6 / 2.9 ± 0.7 mm (histology) | [PMC11906570](https://europepmc.org/article/PMC/PMC11906570) |
| Antral wall over the 46 mm next to the pylorus | 4.0 mm | 5.1 ± 1.6 mm (CT); the thickening extends over 46 mm on average | [14500212 (A)](https://europepmc.org/article/MED/14500212) |
| Share of muscle in the wall: fundus / body / antrum | 40% / 40% / 50% | 36 ± 8% / 38 ± 9% / 41 ± 10% | [PMC11906570](https://europepmc.org/article/PMC/PMC11906570) |
| Pyloric sphincter, muscle thickness | 5.0 mm | 4.5 mm in women, 5.2 mm in men (5.5 in the text) | [PMC9515405](https://europepmc.org/article/PMC/PMC9515405) |
| Diameter of the pyloric opening | 7.2 mm | 7.7 ± 0.23 mm in men, 6.8 ± 0.40 mm in women (cadavers); 13.0 ± 2.5 mm when distended with a 40 ml balloon | [PMC9515405](https://europepmc.org/article/PMC/PMC9515405), [PMC9529766 (A)](https://europepmc.org/article/PMC/PMC9529766) |
| Fold width (body, median) | 4.2 mm | upper limit of normal 4–5 mm | [1200210 (A)](https://europepmc.org/article/MED/1200210) |
| Areae gastricae | mean 1.8 mm | 1–3 mm | [155625 (A)](https://europepmc.org/article/MED/155625), [6604420 (A)](https://europepmc.org/article/MED/6604420) |
| Distance of the sulcus intermedius from the pylorus | 27 mm | about 25 mm | [Gray 1918](https://theodora.com/anatomy/the_stomach.html) |

## Vessels and nerves

| Measurement (outer diameter) | In the model | Published value | Source |
| --- | --- | --- | --- |
| Left gastric artery: diameter / length to its first branch | 3.1 / 45 mm | 2.7 ± 0.3 / 30.3 ± 9.3 mm (CT, 385 people) | [PMC13440139 (A)](https://europepmc.org/article/PMC/PMC13440139) |
| Right gastric artery: diameter / origin | 1.6 mm / proper hepatic artery | 1.6 ± 0.2 mm / proper hepatic artery in 72.9%; lesser curvature arcade in 81.3% | [PMC13440139 (A)](https://europepmc.org/article/PMC/PMC13440139) |
| Right gastroepiploic artery: diameter at the level of the pylorus / length | 2.4 / 189 mm | 2.2 ± 0.68 / 236 ± 37 mm; length 193 mm in another series | [37850889 (A)](https://europepmc.org/article/MED/37850889), [12638292 (A)](https://europepmc.org/article/MED/12638292) |
| Gastric branches of the right gastroepiploic artery / omental branches of the arcade | 9 / 9 | 16.2 ± 4.8 / 8.6 ± 2.6 | [37850889 (A)](https://europepmc.org/article/MED/37850889) |
| Left gastroepiploic artery: diameter / length (segment in the ligament 69 mm, arcade segment 65 mm) | 1.9 / 134 mm | 1.5–2.0 / 100–180 mm | [12638292 (A)](https://europepmc.org/article/MED/12638292) |
| Distance of the gastroepiploic arcade from the curvature | 8–14 mm | "a finger's breadth" | [Gray 1918](https://theodora.com/anatomy/the_abdominal_aorta.html) |
| Number of short gastric arteries / veins | 5 / 4 | 5–7 / 4–5 | Gray 1918: [arteries](https://theodora.com/anatomy/the_abdominal_aorta.html), [veins](https://theodora.com/anatomy/the_portal_system_of_veins.html) |
| Left gastric vein, diameter close to its opening | 4.5 mm | 4.74 ± 0.84 mm (healthy adults, CT) | [27336836 (A)](https://europepmc.org/article/MED/27336836) |
| Length of the short gastric vessels, from their root on the splenic branch to the stomach wall | 44–56 mm | no published measurement was found; the greatest height of the ligament (78 mm) was taken as the upper limit | row below |
| Height of the gastrosplenic ligament: at the superior end / at the hilum / at the inferior end | 31 / 50 / 67 mm | 26.5 (8–45) / 36.2 (12–60) / 46.5 mm (14–78); means in the other age groups of the same study 30–35 / 41–49 / 50–62 mm | [Belic 2015](https://repository.usmf.md/bitstream/20.500.12710/8668/1/Morphology_of_the_spleen_and_its_ligamentous_apparatus.pdf) |
| Left gastric vein, from the middle of the lesser curvature to the portal vein | 121 mm (**deviation**) | 40.3 ± 7.4 mm (cadavers), 48.4 ± 11.9 mm (CT) | [42503985 (A)](https://europepmc.org/article/MED/42503985) |
| Left gastric vein: distance from the portal vein to the point where it reaches the curvature / distance of its opening from the portal confluence | 68 / 18 mm | – / 13.1 ± 8.2 mm (CT) | same |
| Distance of the crow's foot from the pylorus | 66 mm | 60–70 mm | [2745585 (A)](https://europepmc.org/article/MED/2745585) |

The measurements of the celiac trunk, the hepatic, gastroduodenal and splenic arteries, the portal and splenic veins, the superior mesenteric vein and the gastrocolic trunk are read from the pancreas model; their sources are on the [sources page of the pancreas model](../pancreas/SOURCES.md).

## Position and arrangement

The most common arrangement is followed. The stomach is J-shaped: 58% of cases in cadavers ([PMC9515405](https://europepmc.org/article/PMC/PMC9515405)). The pylorus lies to the right of the midline at the level of L1 (transpyloric plane, 76%, same source); the esophagogastric junction lies to the left of the midline at the level of T11 ([Gray 1918](https://theodora.com/anatomy/the_esophagus.html)). The fundus is posterior and superior, the antrum is anterior; the posterior surface passes in front of the pancreas, the splenic artery and the left adrenal gland ([Gray 1918](https://theodora.com/anatomy/the_stomach.html)). The fundus is delimited by the horizontal plane through the cardia, the antrum by the plane that runs from the incisura angularis to the opposite curvature (Gray). The Z line is a serrated border within 0–5 mm of the junction; it has been reported to lie where the lower and middle thirds of the vestibule meet ([40518967 (A)](https://europepmc.org/article/MED/40518967)).

Oblique muscle was drawn only in the cardia, fundus and body; at the pylorus the circular muscle forms a ring, and part of the longitudinal fibers continue into the duodenum (Gray). The folds are mostly longitudinal and disappear when the stomach is distended (Gray); because the model is moderately filled, they are low.

The left gastric artery ascends to the cardia, gives a branch to the esophagus and descends along the lesser curvature to join the right gastric artery. The left gastric vein runs upward along the lesser curvature, then downward behind the common hepatic artery, and opens into the portal vein; opening into the portal vein is the most common arrangement (46–54%), opening into the splenic vein accounts for 31–41% ([27336836 (A)](https://europepmc.org/article/MED/27336836), [42503985 (A)](https://europepmc.org/article/MED/42503985)). The right gastroepiploic vein descends in a single curve in front of the head of the pancreas to the gastrocolic trunk; the left gastroepiploic vein and the short gastric veins open into the splenic vein. The short gastric vessels arise from the end of the splenic artery and from its terminal branches and run between the layers of the gastrosplenic ligament to the greater curvature ([Gray 1918](https://theodora.com/anatomy/the_abdominal_aorta.html), [PMC12651528](https://europepmc.org/article/PMC/PMC12651528)).

At the level of the hiatus the anterior vagus is a single trunk in 65.7% and the posterior vagus in 85.1% ([33388862 (A)](https://europepmc.org/article/MED/33388862)); in the model both are single trunks. In another series this classic form of the crow's foot was seen in 20% anteriorly and 32% posteriorly ([7810979 (A)](https://europepmc.org/article/MED/7810979)): in most people the real branching is more diffuse.

The lesser omentum runs from the lesser curvature and the beginning of the duodenum to the porta hepatis and the fissure for the ligamentum venosum; its free right edge contains the hepatic artery, the portal vein and the common bile duct. The greater omentum descends from the greater curvature and continues to the left with the gastrosplenic ligament ([Gray 1918](https://theodora.com/anatomy/the_abdomen.html)).

## Known deviations and conflicting sources

- **Pylorus:** it lies 21 mm to the right of the midline; in the cadaver series the distance is 12 mm ([PMC9515405](https://europepmc.org/article/PMC/PMC9515405)). Its position comes from the pancreas model and was not changed, so that the two models fit.
- **Lesser curvature:** the same cadaver series gives 270 ± 53 mm; because this is not compatible with the other two series or with the greater curvature value of that series (336 mm), it was not made into a check.
- **Angle of His:** it was found to be 108° on ultrasound ([PMC8059267](https://europepmc.org/article/PMC/PMC8059267)). The fluoroscopy and CT values were followed; the angle varies greatly with the method of measurement.
- **Wall thicknesses:** the published values come from bariatric surgery specimens, and the model lies in the upper half of the range: in the model the folds are included in the measurement.
- **Total length of the gastroepiploic arteries:** 323 mm. One source gives 450 ± 50 mm for the arcade, while the sum of the two arteries in the same source is 293–373 mm ([12638292 (A)](https://europepmc.org/article/MED/12638292)).
- **Left gastric vein:** it is more than twice as long as in the source; this is a known deviation. The source starts the vein at the middle of the lesser curvature; by this definition it is 121 mm in the model. The position of the portal confluence comes from the pancreas model (Z 13 mm), and the cardia is at T11; even in a straight line there are about 70 mm between them.
- **Gastrosplenic ligament:** it is within the range of the source at every level, but 5–20 mm higher than the means. In the fundus and upper body the ligament attaches to the stomach not at the edge of the curvature seen from the front, but on the surface up to 20 mm behind it; the gap between the two organs is 22 mm.
- **Uppermost short gastric artery and vein:** because they arise from the superior polar branch inside the spleen, they are not shorter than the lower ones when measured from their root (54 and 56 mm); the path they take within the ligament is the shortest (31–33 mm).
- **Pyloric opening:** the abstract of the source gives the standard deviation as 0.23 **cm**, its table and text as 0.23 **mm**. The value in the table was used; the check uses the narrow range (6.0–8.2 mm).
- **Lower boundary of the fundus:** it is about 3 mm above the cardiac notch; inside the notch the walls of the esophagus and fundus merge, so the region cannot be separated cleanly there.
- **Difference from neighboring models in the upper part:** the left gastric artery is about 0.5 mm thinner than in the pancreas model (the short stump there is 3.3–3.8 mm).

## Not shown

The posterior gastric artery (present in 48% of cadavers; [1940694 (A)](https://europepmc.org/article/MED/1940694)), the small infrapyloric and suprapyloric vessels, the anterior superior pancreaticoduodenal artery beyond its stump, the left inferior phrenic artery, an aberrant left hepatic artery, the lymph nodes, the sympathetic nerves and the celiac ganglion, the common bile duct (it is in the pancreas model), the liver, the spleen (it has its own model), the diaphragm and crura, the transverse colon, and the phrenoesophageal ligament. The muscle layers exist only on the cut surface; the fiber directions cannot be peeled off as separate layers.

## Based on estimates

The three-dimensional position points of the structures (the sources give lengths, diameters, levels and relations, not coordinates); the height of T11 (extrapolated from the interval between L1 and T12); the width, depth and anteroposterior tilt of the stomach; the thickness of the submucosa, the mucosa and the individual muscle layers; the height, number and individual shape of the folds; the serrations of the Z line; the branches of the vessels beyond the curvature, and the position, length and diameter of these branches; the diameters of the right gastric vein, the right and left gastroepiploic veins and the short gastric veins; the diameter of the short gastric arteries; the tortuosity of the curvature arcades and the course of the vein behind the artery; the diameter of the vagal trunks (about 2 mm) and of their branches, and the number and course of the branches; the cut edge, thickness and undulation of the omenta; the bulge and thickness of the gastrosplenic ligament and the exact position of its attachment line on the stomach; the impression of the splenic artery on the posterior wall; all colors.

**Colors and surface.** Gray describes the mucosa as pinkish close to the pylorus and red or reddish brown elsewhere; the model follows this distinction. The colors of the serosa, the omentum and the esophageal epithelium are estimates based on descriptions in the text. No photograph, third-party mesh or texture was used in the model. Red arteries, blue veins and yellow nerves are for teaching.
