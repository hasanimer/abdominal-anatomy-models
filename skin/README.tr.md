# Deri ve karın duvarı: 3B anatomi modeli

[English](README.md) | Türkçe

![Önden görünüm](images/anterior.webp)

Karın ön duvarından kesilmiş bir blok: deri yüzeyinden karın zarına (periton) kadar bütün katmanlar, deri ekleri, damarlar, lenf damarları ve sinirler. Bütün parçalar ayrı ve adlandırılmış nesnelerdir; yalnız kesit yüzünde resim olarak değil, bloğun içinde üç boyutlu olarak da bulunurlar. **Ölçek düzgün değildir** (aşağıda). Ölçüler ve sınırlılıklar için bkz. [SOURCES.tr.md](SOURCES.tr.md).

**Durum:** hekim incelemesi bekliyor. Model yapay zekâ desteğiyle üretilmiştir; şematiktir, tanı ya da ameliyat planlaması için kullanılmaz.

Blok, göbeğin altında ve arkuat çizginin üstünde, orta hattın birkaç santimetre solunda düşünülmüştür: rektus kılıfının arka yaprağı burada vardır. Deri yukarı bakar. Ön kesit yüzü ayaktan bakılan enine kesittir (BT'deki gibi hastanın solu sağdadır); kas lifleri ön ve arka yüzde enine, yanlarda boyuna kesilmiştir.

## Ölçek

Gerçek oranla çizilse üst deri görünmezdi. Büyütme katmana göre değişir; sıra ve dermis içindeki göreli derinlikler korunur.

| Bölüm | Büyütme | Gerçek kalınlık | Modelde |
| --- | --- | --- | --- |
| Üst deri (epidermis) ve dermis papillaları | 84 kat | boynuzsu tabaka 0,012 mm, canlı epidermis 0,068 mm, çıkıntılar 0,083 mm | 14 mm |
| Dermis ve deri ekleri | 28 kat | derinin toplam kalınlığı 2,5 mm | 79 mm (üst deriyle) |
| Yüzeyel / derin deri altı yağı | 2,7 / 2,3 kat | 11 / 7 mm | 30 / 16 mm |
| Scarpa fasyası | 4,4 kat | 0,5 mm | 2,2 mm |
| Rektus kılıfı ön / arka yaprağı | 4,7 / 4,8 kat | 0,6 / 0,5 mm | 2,8 / 2,4 mm |
| Düz karın kası (rektus) | 2,5 kat | 9,5 mm | 24 mm |
| Transversalis fasyası | 7,3 kat | 0,15 mm | 1,1 mm |
| Periton öncesi yağ | 2,7 kat | 3 mm | 8 mm |
| Karın zarı (periton) | 14 kat | 0,08 mm | 1,1 mm |

## Parçalar

| Nesne | İçerik |
| --- | --- |
| `Boynuzsu tabaka`, `Boynuzsu tabaka kesiti` | Deri yüzeyi (birincil ve ikincil çizgiler, kıl ağızları, ter gözenekleri) ve 13 katlı kesiti; arka sağ köşede soyulmuştur |
| `Epidermis`, `Bazal tabaka`, `Merkel hücreleri` | Granüler ve dikensi tabaka; pigmentli bazal hücreler ve seyrek melanositler; kılın yanında üç Merkel hücresi |
| `Dermis`, `Dermis papillaları` | Kolajen demetleri görünen kesit yüzleri; üstte papillalar |
| `Kıl folikülleri`, `Folikül epiteli kesiti`, `Kıl gövdeleri` | Bir uç (terminal) kıl ve iki ayva tüyü; uç kıl ön yüzde, bir ayva tüyü arka yüzde boyuna kesilmiştir: bağ dokusu kılıfı, dış ve iç kök kını, matriks, papilla |
| `Yağ bezleri`, `Kıl dikleştirici kaslar` | Her folikülde kesecikli yağ bezi ve geniş açılı yanda düz kas |
| `Ter bezleri`, `Ter kanalları` | Dört ekrin bez: dermis-yağ sınırında yumak (biri sağ yüzde kesik), düz kanal, epidermiste sarmal |
| `Atardamarlar`, `Toplardamarlar` | Derin inferior epigastrik damarlar, kas-deri perforanı, yüzeyel epigastrik damarlar, derin ve yüzeyel ağ, çıkan arteriyol ve inen venüller, papilla halkaları, ter bezi ve kıl papillası damarları |
| `Lenf damarları`, `Sinirler` | Kör uçlu lenf kılcalları ve toplayıcı, Scarpa üzerinde bir lenf damarı; ön deri siniri, derin ve yüzeyel sinir ağı, serbest uçlar, yüzeyel ağa bağlı folikül çevresi sinir ağı |
| `Yüzeyel yağ`, `Scarpa fasyası`, `Derin yağ` | Deri altı dokusu |
| `Rektus kılıfı ön yaprağı`, `Düz karın kası`, `Düz karın kası (enine kesit)`, `Rektus kılıfı arka yaprağı`, `Transversalis fasyası` | Karın duvarının kas ve aponevroz katmanları |
| `Periton öncesi yağ`, `Karın zarı` | En derin iki katman |

Meissner ve Pacini cisimcikleri ile apokrin bez bilerek yoktur: karın derisinin olağan yapıları değildir.

## Katmanlar

glTF'de katmanlar malzeme adıyla açılıp kapatılır:

| Katman | Gizlenecek malzemeler |
| --- | --- |
| Üst deri (epidermis) | `Stratum corneum material`, `Stratum corneum edge material`, `Epidermis material`, `Basal layer material`, `Merkel cells material` |
| Dermis | `Dermis material`, `Dermal papillae material` |
| Yağ dokusu | `Superficial fat material`, `Deep fat material`, `Preperitoneal fat material` |
| Kas | `Rectus muscle material`, `Rectus muscle cut material` |
| Damarlar, lenf damarları, sinirler | `Arteries material`, `Veins material`, `Lymphatics material`, `Nerves material` |

Öbür malzemeler hep görünür: `Hair shaft`, `Hair follicle`, `Hair follicle epithelium`, `Sebaceous gland`, `Arrector pili`, `Sweat gland`, `Sweat duct`, `Scarpa fascia`, `Anterior rectus sheath`, `Posterior rectus sheath`, `Transversalis fascia`, `Peritoneum` (hepsi `... material`).

`markers.json` 31 yapının işaret konumunu verir (glTF ekseni, metre). `view` kameranın yapıya hangi yönden bakacağı (yapıdan kameraya doğru vektör), `normal` işaretin hangi açılardan belirgin görüneceğidir. `durum`, yapının hangi katman gizliyken göründüğünü söyler (`dermis`, `yag`).

![Dermis gizliyken](images/dermis-hidden.webp)

Öbür görünümler: [üst deri kaldırılmış](images/epidermis-removed.webp), [folikül kesiti](images/follicle-section.webp), [yağ gizli](images/fat-hidden.webp), [arkadan](images/posterior.webp).

## Teknik

- Yaklaşık 314 bin köşe, 591 bin üçgen, 5,7 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`
- glTF ekseni: +Y vücudun dışına (deri yüzeyi üstte), birim metre. Blok, ilk bakışta iki yüzü görünsün diye dikey eksende 24° döndürülmüştür: hastanın solu +X'in 24° önüne, baş −Z'nin 24° sağına bakar. Köken: deri yüzeyi düzeyi, bloğun ortasına yakın
