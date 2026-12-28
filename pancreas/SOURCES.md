# Measurements and sources of the pancreas model

English | [Türkçe](SOURCES.tr.md)

Last checked: December 28, 2026.

The measurements are computed by an automated check. Lengths and angles are measured on the model axes (the center lines of the gland, ducts, vessels and duodenum); the volume and thickness of the gland, the dimensions of the head, and vessel and duct diameters are measured on the finished mesh. The following are not measured on the mesh but read from the design values of the model: the outer diameter, wall and circular folds of the duodenum, the base of the major papilla, the number of side branches of the main duct, and the diameters of the dorsal pancreatic artery and the inferior vena cava. The size of the lobules and the depth of the clefts are outside the scope of the check. Intersections, whether the ducts reach the duodenum, and whether the meshes are closed are also checked on the finished mesh. All 150 rules pass. Three values recorded as known deviations (the length over which the main duct and the bile duct run close together, the ascending part of the duodenum, the length of the gastroduodenal artery) are not counted among these rules. The range rule is mean ± 2 standard deviations; if no deviation is given, the minimum and maximum or the confidence interval in the source is used. Most sources that give only a single value were not made into rules; they stay in the table for information. For two of them we set the range ourselves (tolerance we set): the distance between the two papillae and the origin of the dorsal pancreatic artery along the splenic artery. (A): only the abstract of the source was read.

The diameters of the pancreatic ducts are lumen diameters (the wall thickness is subtracted from the outer diameter measured on the mesh); the diameters of the common bile duct and of the vessels are outer diameters. Because CT and ultrasound diameters are mostly outer or contrast-filled diameters, the value in the model and the value in the source may differ by about one wall thickness (0.3–1 mm).

## Pancreas and ducts

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Length (along the axis) | 185 mm | 150–200 mm; 140–180 mm in another review | [PMC11591934](https://europepmc.org/article/PMC/PMC11591934), [PMC4589993](https://europepmc.org/article/PMC/PMC4589993) |
| Volume | 92 cm³ | 88.3 ± 23.9 cm³ (under 60 years of age, MRI) | [PMC8711217](https://europepmc.org/article/PMC/PMC8711217) |
| Anteroposterior thickness: head / body / tail | 33 (thickest point) / 19 / 20 mm | 26.1 ± 4.4 / 22.3 ± 4.4 / 22.1 ± 4.5 mm | [PMC8711217](https://europepmc.org/article/PMC/PMC8711217) |
| Thickness perpendicular to the surface in the neck and body | 15.2 mm | 14.6 ± 3.9 mm (at the transection site) | [PMC5008536](https://europepmc.org/article/PMC/PMC5008536) |
| Height / width of the head | 55 / 42 mm (61 mm with the uncinate process) | 49 ± 10 / 34 ± 8 mm (ultrasound); transverse diameter with the uncinate process on CT 46.5 ± 7.2 mm (29.5–74.6 in 318 people) | [PMC11475099](https://europepmc.org/article/PMC/PMC11475099), [PMC7522846](https://europepmc.org/article/PMC/PMC7522846) |
| Transverse diameter and type of the uncinate process | 21 mm, type III | 15.9 ± 4.8 mm; type III is the most common (56%): it reaches behind the superior mesenteric artery but does not pass its left border | [PMC7522846](https://europepmc.org/article/PMC/PMC7522846) |
| Distance from the anterior surface of the gland to the aorta | 47 mm | median 35.5–35.8 mm (12.3–59.8) | [PMC7539397](https://europepmc.org/article/PMC/PMC7539397) |
| Tip of the tail to the splenic hilum | 26 mm | 34.2 ± 15.4 mm | [17939420 (A)](https://europepmc.org/article/MED/17939420) |
| Lobules | mostly 3–6 mm, in clusters of 10–12 mm; cleft depth mostly 0.7–1.7 mm | 1–10 mm, incompletely separated; a cleft deeper than 2 mm counts as lobulation | [PMC4589993](https://europepmc.org/article/PMC/PMC4589993), [1503017 (A)](https://europepmc.org/article/MED/1503017) |
| Length of the main duct | 184 mm | 175 ± 28 mm (ERCP); 165 mm in a meta-analysis | [PMC4534962](https://europepmc.org/article/PMC/PMC4534962), [PMC10968189](https://europepmc.org/article/PMC/PMC10968189) |
| Lumen of the main duct: head / body / tail | 3.2 / 2.4 / 1.6 mm | 3.3 ± 0.8 / 2.4 ± 0.5 / 1.5 ± 0.5 mm (ERCP). Narrower on ultrasound (upper limit 3 / 2 / 1 mm) | [PMC4534962](https://europepmc.org/article/PMC/PMC4534962), [PMC10237600](https://europepmc.org/article/PMC/PMC10237600) |
| Side branches of the main duct | 26 | 15–30, alternating on both sides | [PMC4534962](https://europepmc.org/article/PMC/PMC4534962) |
| Accessory duct: length / lumen | 35 / 1.7 mm | 33.6 mm (confidence interval 26.2–40.9) / 1.69 mm (1.60–1.77); present in 41% of specimens, and when present, 81% end at the minor papilla | [PMC10968189](https://europepmc.org/article/PMC/PMC10968189) |
| Common bile duct: length / diameter | 87 / 7.3 mm | 76.7 ± 5.8 / 7.27 ± 0.77 mm; lumen on CT 6.7 ± 2.4 mm | [15695944 (A)](https://europepmc.org/article/MED/15695944), [PMC2852735](https://europepmc.org/article/PMC/PMC2852735) |
| Common channel (ampulla) | 4.4 mm | 1–5 mm in 60–70% | [PMC11591934](https://europepmc.org/article/PMC/PMC11591934) |

## Duodenum

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Total length | 249 mm | 200–300 mm | [Gray 1918](https://theodora.com/anatomy/the_small_intestine.html) and reviews |
| Superior / descending / horizontal / ascending part | 55 / 77 / 75 / 43 mm | about 50 / 70–100 / 50–75 / 25 mm | [Gray 1918](https://theodora.com/anatomy/the_small_intestine.html) |
| Outer diameter / wall | 25 / 2 mm | 24.8 ± 4.5 mm / up to 2 mm | [PMC12129437](https://europepmc.org/article/PMC/PMC12129437) |
| Distance of the major papilla from the pylorus | 106 mm | 97.6 ± 8.8 mm; about 80 mm (50–140) in the endoscopy literature | [15695944 (A)](https://europepmc.org/article/MED/15695944), [PMC4534962](https://europepmc.org/article/PMC/PMC4534962) |
| Base of the major papilla | about 8 × 7 mm | 4.4 × 4.0 mm (specimens, A); about 10 mm at endoscopy | [15695944 (A)](https://europepmc.org/article/MED/15695944), [PMC4534962](https://europepmc.org/article/PMC/PMC4534962) |
| Distance between the two papillae | 26 mm; minor papilla above and anterior | about 20 mm; in another study, mean 23.5 mm (tolerance we set: 16–30 mm) | [20551659 (A)](https://europepmc.org/article/MED/20551659), [25954609 (A)](https://europepmc.org/article/MED/25954609) |
| Beginning / greatest height of the circular folds | 26 mm from the pylorus / 6.3 mm | 25–50 mm / about 8 mm | [Gray 1918](https://theodora.com/anatomy/the_small_intestine.html) |
| Aorta and superior mesenteric artery: angle / gap through which the horizontal part passes | 51° / 25 mm | 45–60° / 10–28 mm | [PMC7315055](https://europepmc.org/article/PMC/PMC7315055) |

## Vessels

| Measurement (outer diameter unless stated otherwise) | In the model | Published value | Source |
| --- | --- | --- | --- |
| Superior mesenteric vein / artery | 10.4 / 7.0 mm | 10.55 ± 1.32 / 7.10 ± 0.97 mm | [PMC7045652](https://europepmc.org/article/PMC/PMC7045652) |
| Portal vein: diameter / length | 12.9 / 58 mm | 12.6 ± 1.7 mm; 15.5 ± 1.9 mm on CT in healthy donors (A) / 50–80 mm | [PMC4062237](https://europepmc.org/article/PMC/PMC4062237), [27251734 (A)](https://europepmc.org/article/MED/27251734), [32969382 (A)](https://europepmc.org/article/MED/32969382) |
| Splenic vein (20 mm from the confluence) | 8.1 mm | 5–10 mm | [PMC4579749](https://europepmc.org/article/PMC/PMC4579749) |
| Inferior mesenteric vein; where it drains | 4.6 mm; splenic vein | 4.7 mm (A); 53% splenic vein, 31% superior mesenteric vein (A) | [28696522 (A)](https://europepmc.org/article/MED/28696522), [17033735 (A)](https://europepmc.org/article/MED/17033735) |
| Gastrocolic trunk (Henle) | 4.2 mm | 4.2 mm (A) | [30133829 (A)](https://europepmc.org/article/MED/30133829) |
| Distance of the gastrocolic trunk and the first jejunal vein from the confluence | 20 and 30 mm below | 10–50 mm | [PMC4062237](https://europepmc.org/article/PMC/PMC4062237) |
| Celiac trunk: diameter / length | 7.2 / 23 mm | 7.3 mm (4.6–9.4) / 28 ± 8 mm (A) | [PMC8298081](https://europepmc.org/article/PMC/PMC8298081), [22886953 (A)](https://europepmc.org/article/MED/22886953) |
| Celiac trunk to superior mesenteric artery (center to center) | 10 mm | 8.6 mm (2.5–35) | [PMC8298081](https://europepmc.org/article/PMC/PMC8298081) |
| Common hepatic artery | 4.2 mm | 4.1 mm (2.4–5.8) | [PMC8298081](https://europepmc.org/article/PMC/PMC8298081) |
| Splenic artery: origin, and at 25%, 50%, 75% of its length | 5.9 / 5.2 / 4.7 / 4.3 mm | origin 5.9 ± 1.2 mm; then 4.2–6.0 / 4.0–6.0 / 3.5–5.5 mm | [PMC10578835](https://europepmc.org/article/PMC/PMC10578835), [PMC7897610](https://europepmc.org/article/PMC/PMC7897610) |
| Splenic artery: length / straight-line distance | 162 / 129 mm | median 189 (129–211) / 113 mm (96–135) | [PMC7984037](https://europepmc.org/article/PMC/PMC7984037) |
| Splenic artery loops: height / width | 13 and 13 / 24 and 23 mm | 12 (10–17) / 20 mm (15–25) | [PMC7984037](https://europepmc.org/article/PMC/PMC7984037) |
| Gastroduodenal artery | 3.8 mm | 5.7 ± 2.6 in men, 3.2 ± 0.7 mm in women (A) | [PMC13684894 (A)](https://europepmc.org/article/PMC/PMC13684894) |
| Dorsal pancreatic artery: diameter / origin along the splenic artery | 2.2 mm / at 19 mm | 2.05 mm (1.0–4.8; A) / at about 20 mm (tolerance we set: 10–30 mm) | [37638995 (A)](https://europepmc.org/article/MED/37638995), [PMC12386335](https://europepmc.org/article/PMC/PMC12386335) |
| Aorta: upper border of L1 / L1–L2 / L2–L3 | 22.4 / 19.8 / 18.5 mm | 22.4 ± 3.8 / 19.5–20.2 ± 3.6 / 18.4 ± 3.3 mm | [PMC8917002](https://europepmc.org/article/PMC/PMC8917002) |
| Inferior vena cava (mean diameter) | 23 mm | means of the age groups 22.4–24.8 mm | [PMC9639577](https://europepmc.org/article/PMC/PMC9639577) |

## Arrangement

The most common arrangement is followed. The spinal levels were calculated from CT measurements in living people ([PMC8917002](https://europepmc.org/article/PMC/PMC8917002)). The gland curves forward in front of the aorta and the spine; the head and tail lie farther back, and the tail is higher than the head. The head fills the curve of the duodenum and rests against the wall of the descending part ([Gray 1918](https://theodora.com/anatomy/the_pancreas.html)); the distance between them is at most 0.3 mm from 18 mm below to 21 mm above the origin of the model. The accessory duct passes through the duodenal wall and ends 0.5 mm short of the tip of the minor papilla. The neck lies in front of the portal confluence, and the uncinate process lies behind the superior mesenteric vein and artery. The superior mesenteric vein is to the right of the artery. The splenic vein runs fairly straight on the posterior surface of the gland and passes in front of the superior mesenteric artery; the splenic artery is tortuous and follows the superior border (76% of cases, [PMC10578835](https://europepmc.org/article/PMC/PMC10578835)). The left renal vein passes between the superior mesenteric artery and the aorta. The first jejunal vein passes behind the superior mesenteric artery (64%; [17033735 (A)](https://europepmc.org/article/MED/17033735)). The common bile duct passes behind the superior part of the duodenum, then through the groove on the posterior surface of the head and the tunnel within the gland ([30422507](https://europepmc.org/article/MED/30422507)). The anterior pancreaticoduodenal arcade begins in front of the head and turns posteriorly 13 mm below the papilla (about 15 mm in the source; [7726671 (A)](https://europepmc.org/article/MED/7726671)); the posterior arcade winds from in front of the bile duct to its right and then behind it ([PMC12386335](https://europepmc.org/article/PMC/PMC12386335)). Of the two branches of the uncinate region, the one that opens into the main duct is posterior and the one that opens into the accessory duct is anterior ([10026752 (A)](https://europepmc.org/article/MED/10026752)).

## Known deviations

- **The ascending part of the duodenum** is 43 mm; the 1918 edition of Gray gives about 25 mm. This length is needed to reach the upper border of L2 from the crossing at L3.
- **The main duct and the bile duct** are closer than 5 mm to each other over 21 mm; in an autopsy series this length averages 39 mm in 68% of cases ([6859784 (A)](https://europepmc.org/article/MED/6859784)).
- **The gastroduodenal artery** is 32 mm long and crosses the duodenum about 20 mm from the pylorus; in a cadaver series the length is 12 mm and the distance 27 mm ([17708276 (A)](https://europepmc.org/article/MED/17708276)). In the model, the whole trunk from the common hepatic artery to the anterior surface of the head was counted.
- **The accessory duct** is shown opening into the minor papilla; in reality it is not present in everyone, and when present it may not be patent (patency 43–52.5%; [25954609 (A)](https://europepmc.org/article/MED/25954609)).
- **The anteroposterior thickness of the head** at its thickest point is about 1.7 standard deviations above the mean. **The width of the head** (61 mm with the uncinate process) is about 2 standard deviations above the CT mean (46.5 ± 7.2 mm): the head was kept wide so that it fills the curve of the duodenum. The values measured in the same study range from 29.5 to 74.6 mm ([PMC7522846](https://europepmc.org/article/PMC/PMC7522846)); the model is within this range, but at the limit of the mean ± 2 standard deviations rule of this document.
- **At the lower right corner of the head** (20–27 mm below the origin of the model), where the anterior arcade turns posteriorly, there is a gap of at most 3 mm between the head and the duodenum; the arcade and its small branches pass through it. In reality this space is filled by fat and connective tissue that are not shown. Where the bile and pancreatic ducts enter the wall, a thin strip with a total area of 21 mm² is also not covered by the gland.
- **The circular folds inside the jejunal end** (the last 36 mm) are about 3–4 mm high; in reality they reach 8 mm. They were kept low so that the inside of the lumen can be seen when looking into the cut opening.
- **Not shown:** the rest of the stomach, the liver, gallbladder, kidneys, colon and mesocolon, spine, peritoneum, fatty tissue, lymph nodes, nerve plexuses, small pancreatic veins, left gastric vein and inferior mesenteric artery. The islets of Langerhans were not drawn because they are not visible to the naked eye.

## Based on estimates

The three-dimensional position points of the structures (the sources give diameter, length, level and neighboring structures, not coordinates); the position of each side branch and the second-order branching; the depth of the main duct in the body; the diameters of the arcades and of the inferior pancreaticoduodenal, transverse and great pancreatic arteries (about 1–2.5 mm); the passage of the dorsal pancreatic artery behind the splenic vein; the path of the transverse pancreatic artery along the inferior border of the body, in front of the inferior mesenteric vein; the small branches of the arcades (their number, direction and length); the shape of each lobule; the position and shape of each circular fold; the size of the minor papilla; the thickness of each wall layer; the shape of the piece of spleen; all colors.

**Colors and surface.** No measured color of the living pancreas was found; the salmon-pink tone and the light yellow fat between the lobules are an estimate based on written descriptions. No photographs or third-party textures were used in the model. Red arteries, blue veins, a green bile duct and ivory pancreatic ducts are teaching colors.
