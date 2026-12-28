# Mide, abdominal özofagus ve omentumlar: 3B anatomi modeli

[English](README.md) | Türkçe

![Önden görünüm](images/anterior.webp)

Orta derecede dolu mide; abdominal özofagus, duodenumun ilk kısmı, iki kurvaturun damarları, vagus sinirinin mide dalları ve omentumların mideye tutunan bölümleriyle birlikte, gerçek boyutta. Ön duvar kaldırılınca mide kıvrımları, Z çizgisi, pilor sfinkteri ve duvarın katmanları görünür. Bütün parçalar ayrı ve adlandırılmış nesnelerdir. Fundus, korpus ve antrum ile büyük kurvatur, küçük kurvatur ve kısa gastrik damarlar tek tek gizlenebilir. Total, distal ve proksimal gastrektomi ile fundoplikasyon sahnelerine; dalak ve pankreas modelleriyle birlikte splenektomi ve distal pankreatektomi sahnelerine uygundur. **Tüp gastrektomi ve gastrik bypass için midenin zımba hattı boyunca ayrılması bu modelde yoktur:** bölge sınırları enine geçer. Bu ameliyatların yalnız damar ve bağ basamakları (kısa gastrik ve gastroepiploik damarlar, gastrosplenik bağ, büyük omentum) gösterilebilir. Ölçüler ve sınırlılıklar için bkz. [SOURCES.tr.md](SOURCES.tr.md).

Model yapay zekâ desteğiyle, yayımlanmış ölçülere göre kodla üretilmiştir. **Hekim incelemesi bekliyor**; tanı ya da ameliyat planlaması için kullanılmaz.

| Kesit | Damarlar ve sinirler |
| --- | --- |
| ![Ön duvar kaldırılmış](images/section.webp) | ![Omentumlar gizli](images/vessels-and-nerves.webp) |

| Mide, dalak ve pankreas birlikte | Gastrosplenik bağ ve kısa gastrik damarlar |
| --- | --- |
| ![Mide, dalak ve pankreas modelleri aynı sahnede](images/stomach-spleen-pancreas.webp) | ![Gastrosplenik bağ](images/gastrosplenic-ligament.webp) |

| Kardiya ve Z çizgisi | Pilor kesiti |
| --- | --- |
| ![Kardiya, His çentiği ve Z çizgisi](images/cardia-and-z-line.webp) | ![Pilor sfinkteri](images/pylorus-section.webp) |

## Parçalar

Yedi bölgenin (`Özofagus`, `Kardiya`, `Fundus`, `Korpus`, `Antrum`, `Pilor`, `Duodenum`) her biri aynı düzende beş parçadır. Adının sonunda `(ön duvar)` olan nesne kesitle birlikte kalkar.

| Nesne | İçerik |
| --- | --- |
| `<Bölge>`, `<Bölge> (ön duvar)` | Dış yüz. İki yarı, özofagusun, midenin ve pilorun ekseninden geçen eğri bir yüzeyle ayrılır; kapalıyken ek yeri görünmez |
| `<Bölge> mukozası`, `<Bölge> mukozası (ön duvar)` | Gerçek iç yüz: fundusta ağ gibi, korpusta dolambaçlı ve boyuna, küçük kurvatur boyunca düz (mide yolu) kıvrımlar; areae gastricae; dişli Z çizgisi; kıvrımsız bulbus |
| `<Bölge> duvar kesiti` | Kesit yüzünde katmanlar: seroza, boyuna, dairesel ve (kardiya, fundus ve korpusta) oblik kas, submukoza, muskularis mukoza, mukoza. Kıvrımların içini submukoza doldurur; pilorda dairesel kas sfinkteri yapar |
| `Özofagusun kesik ucu`, `Duodenumun kesik ucu` | Açık uçların duvar halkaları |
| `Sınır kesiti, ...` (dört sınır), `Antrum duvar kesiti, pilor sınırı` | Bölge sınırlarında duvarın içinde duran halkalar; komşu bölge gizlenince duvar kalınlığını gösterir. Her sınırın kendi malzemesi vardır |
| `Çölyak trunkus`, `Ana hepatik arter`, `Hepatik arter (propria)`, `Gastroduodenal arter`, `Splenik arter` | Mide arterlerinin çıktığı gövdeler; eksenleri pankreas modelinden okunur. Trunkus aorttan ayrıldığı yerde kesiktir. Gastroduodenal arterin öbür uç dalı, `Ön üst pankreatikoduodenal arter (kesik)`, kısa bir güdüktür |
| `Splenik arterin kapı dalları`, `Splenik venin kapı dalları` | Dalak kapısındaki dallar; eksenleri dalak modeliyle ortaktır. Kısa gastrik ve sol gastroepiploik damarlar buradan çıkar |
| `Sol gastrik arter`, `Sağ gastrik arter`, `Küçük kurvatur arter dalları, ön / arka` | Küçük kurvaturu izleyen, hafif kıvrımlı kemer; özofagus dalı; iki yüze nöbetleşe dallar. Kemer insisura angularisi geniş bir yayla döner |
| `Sağ gastroepiploik arter`, `Sol gastroepiploik arter, kurvatur kemeri`, `Büyük kurvatur arter dalları, ön / arka` | Büyük kurvatur kemeri ve mide dalları |
| `Sol gastroepiploik arter`, `Sol gastroepiploik ven` | Damarların gastrosplenik bağın alt bölümündeki parçası; kemer kolu ucundan sürer. Dalak modeliyle ortaktır |
| `Kısa gastrik arterler`, `Kısa gastrik venler`, `... dalları, ön / arka` | Splenik damarların kapı dallarından fundusa ve korpusun üst bölümüne giden beş arter, dört ven (dalak modeliyle ortak) ve mide yüzündeki dalları (yalnız bu modelde) |
| `Sol gastrik ven`, `Sağ gastrik ven`, `Sağ gastroepiploik ven`, `Sol gastroepiploik ven, kurvatur kemeri`, `Küçük / Büyük kurvatur ven dalları, ön / arka` | Arterlere eşlik eden venler. Sol gastrik (koroner) ven portal vene, sağ gastroepiploik ven gastrokolik gövdeye açılır |
| `Portal ven`, `Superior mezenterik ven`, `Splenik ven`, `Gastrokolik gövde (Henle)` | Venlerin açıldığı gövdeler; eksenleri pankreas modelinden okunur, uçları kesiktir |
| `Ön / Arka vagal trunkus`, `Ön / Arka Latarjet siniri`, `Latarjet sinirinin mide dalları, ön / arka`, `Vagusun hepatik dalı`, `Vagusun çölyak dalı` | Vagus trunkusları, antrumda karga ayağıyla biten Latarjet sinirleri |
| `Küçük omentum, hepatogastrik bölüm`, `Küçük omentum, hepatoduodenal bölüm` | Yarı saydam yaprak; karaciğere tutunan kenarı kesiktir. Hepatoduodenal bölüm hepatik arteri, portal veni ve pankreas modelindeki ana safra kanalını sarar, sağ kenarı serbesttir |
| `Büyük omentum (kesik)`, `Omental arterler`, `Omental venler` | Büyük kurvaturdan inen bölümün (gastrokolik ligament) ilk 4-5 santimetresi |
| `Gastrosplenik bağ` | Fundus ve korpusun üst bölümü ile dalak kapısı arasında, kısa gastrik ve sol gastroepiploik damarları taşıyan iki yapraklı zar; dalak modeliyle ortaktır |

## Katmanlar

glTF'de katmanlar malzeme adıyla açılıp kapatılır:

| Katman | Gizlenecek malzemeler |
| --- | --- |
| Kesit (ön duvar) | adında `window` geçen bütün malzemeler |
| Fundus | `Gastric fundus material`, `Gastric fundus mucosa material`, `Gastric fundus cut wall material` ve ilk ikisinin `... window material` eşleri |
| Korpus (kardiyayla) | `Gastric body material`, `Gastric body mucosa material`, `Gastric body cut wall material` ve `window` eşleri |
| Antrum (pilorla) | `Gastric antrum material`, `Gastric antrum mucosa material`, `Gastric antrum cut wall material` ve `window` eşleri |
| Abdominal özofagus | `Oesophagus material`, `Oesophagus mucosa material`, `Oesophagus cut wall material`, `Oesophagus cut end material` ve `window` eşleri |
| Duodenum | `Duodenal bulb material`, `Duodenal bulb mucosa material`, `Duodenal bulb cut wall material`, `Duodenal bulb cut end material` ve `window` eşleri |
| Sınır halkaları | `Gastric wall section at cardia material`, `... at fundus material`, `... at antrum material`, `... at duodenum material` ve `window` eşleri |
| Bütün mide | yukarıdakilerin hepsi |
| Küçük kurvatur damarları | `Lesser curvature arteries material`, `Lesser curvature veins material` ve `window` eşleri |
| Büyük kurvatur damarları | `Greater curvature arteries material`, `Greater curvature veins material` ve `window` eşleri |
| Kısa gastrik damarlar | `Short gastric arteries material`, `Short gastric veins material` ve `window` eşleri |
| Sol gastroepiploik damarların bağdaki bölümü | `Left gastroepiploic artery material`, `Left gastroepiploic vein material` |
| Kaynak gövdeler | `Coeliac branches material`, `Portal system veins material` |
| Dalak kapısındaki dallar | `Splenic hilar arteries material`, `Splenic hilar veins material` |
| Vagus | `Vagus nerve material`, `Anterior vagus nerve window material` |
| Küçük omentum | `Lesser omentum material` |
| Büyük omentum | `Greater omentum material`, `Omental arteries material`, `Omental veins material` |
| Gastrosplenik bağ | `Gastrosplenic ligament material` |

- Midenin ön yüzünde uzanan damar dalları ve ön vagus trunkusu ön duvarla birlikte kalkar; yoksa kesitte boşlukta kalırlardı. Kurvaturların ana kemerleri yerinde kalır.
- Bir bölge gizlenince üzerindeki yüzey dalları kendiliğinden gizlenmez. Bölgeyi çıkaran sahnede o kurvaturun damar katmanı da kapatılmalıdır.
- Bir sınırın iki yanındaki bölgeler birlikte gizlenince ortadaki halka da kendi malzemesiyle gizlenir (fundus ile korpus gizliyse `... at fundus material` ve `window` eşi).
- Omentumlar ve gastrosplenik bağ yarı saydamdır (glTF `BLEND`).

`markers.json` 28 yapının işaret konumunu verir (glTF ekseni, metre). `view` kameranın yapıya hangi yönden bakacağı (yapıdan kameraya doğru vektör), `normal` işaretin hangi açılardan belirgin görüneceğidir. `durum` alanı `kesit` ise işaret yalnız ön duvar kalkınca görünür. `kesitte_gizle` alanı bulunan iki işaret (`anterior_vagus`, `latarjet`) kesit açılınca gizlenmelidir. İşaretler, yarı saydam omentumlar örtücü sayılmadan yerleştirildi; omentum açıkken bazıları onun arkasında kalır.

## Öbür modellerle birlikte

Koordinat çerçevesi pankreas, dalak ve böbrek modelleriyle ortaktır: köken orta hat, L2 gövdesinin ön yüzü ve yarı yüksekliği. GLB'ler aynı sahneye dönüştürme yapılmadan yüklenir.

**Dalak.** Mide ile dalak arasındaki yapılar bir kez kuruldu ve iki modelde de kullanıldı: `Gastrosplenik bağ`, `Kısa gastrik arterler`, `Kısa gastrik venler`, `Sol gastroepiploik arter` ve `Sol gastroepiploik ven` iki GLB'de aynı adı ve aynı köşeleri taşır (en büyük fark 0,01 mm'nin altında). Malzemeleri ayrı adlıdır: bu modelde `... material`, dalakta `... spleen copy material`. **İkisi birlikte yüklenince dalak modelindeki `spleen copy` malzemeleri gizlenir**, çünkü damarların mide yüzündeki dalları yalnız bu modeldedir. Bu modelde de `Splenic hilar arteries material` ve `Splenic hilar veins material` gizlenir; aynı eksendeki dalak dalları dalağın içine kadar sürer. İki organın arası 22 mm'dir, bağ bu aralığı kapatır.

**Pankreas.** Çölyak trunkusun ve dallarının, splenik damarların, portal sistemin, pilorun ve duodenumun eksenleri pankreas modelinden alınmıştır.

| Birlikte yüklenen | Bu modelde gizlenir | Öbüründe gizlenir |
| --- | --- | --- |
| Dalak | `Splenic hilar arteries / veins material` | beş `... spleen copy material`; `Splenic artery trunk material`, `Splenic vein trunk material`; pankreas da yüklüyse `Pancreatic tail outline material` |
| Pankreas | `Coeliac branches material`, `Portal system veins material`, duodenum katmanı ve `Gastric wall section at duodenum material` | `Stomach outlet material`, `Front veins material` (sağ gastroepiploik venin kısa kolu burada başka yoldan geçer); dalak da yüklüyse `Spleen material`, `Spleen cut surface material` |
| Özofagus ve diyafram | abdominal özofagus katmanı, `Vagus nerve material`, `Anterior vagus nerve window material` | ön duvar kaldırılınca `Esophagus ... material` ve `Gastric mucosa material`: kesik kardiya midenin içinde kalır |

Mide, dalak ve pankreas birlikte yüklenince dalak ve pankreas satırları birlikte uygulanır. Tam liste şudur:

| Model | Üçü birlikteyken gizlenecek malzemeler |
| --- | --- |
| Mide | `Coeliac branches material`, `Portal system veins material`, `Splenic hilar arteries material`, `Splenic hilar veins material`, `Duodenal bulb material`, `Duodenal bulb mucosa material`, `Duodenal bulb cut wall material`, `Duodenal bulb cut end material`, `Duodenal bulb window material`, `Duodenal bulb mucosa window material`, `Duodenal bulb cut end window material`, `Gastric wall section at duodenum material`, `Gastric wall section at duodenum window material` |
| Dalak | `Splenic artery trunk material`, `Splenic vein trunk material`, `Pancreatic tail outline material`, `Gastrosplenic ligament spleen copy material`, `Short gastric arteries spleen copy material`, `Short gastric veins spleen copy material`, `Left gastroepiploic artery spleen copy material`, `Left gastroepiploic vein spleen copy material` |
| Pankreas | `Spleen material`, `Spleen cut surface material`, `Stomach outlet material`, `Front veins material` |

Gizlenen damarların lümen yüzeyleri için [dalak sayfasına](../spleen/README.tr.md#öbür-modellerle-birlikte) bakın.

Abdominal özofagusun ekseni özofagus ve diyafram modelindekinden 4-7 mm ayrıdır; ikisi aynı anda gösterilmez. Özofagusun geçtiği hiatus dışında mide o modelin diyaframına değmez (en yakın yer 1 mm). Karaciğer ve bağırsak modelleri kendi çerçevelerindedir.

Bitmiş ağlar üzerinde yapılan otomatik denetim bu uyumu sınar: pankreas, dalak, sol böbrek, böbrek üstü bezi, aort, jejunum başı ve diyaframla kesişme; ortak ağların eşitliği; ana safra kanalının bağın içinde kalması.

## Teknik

- Yaklaşık 297 bin köşe, 511 bin üçgen, 5,3 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`
- Eksen: +X hastanın solu, +Y yukarı, +Z ön; birim metre. Köken: orta hat, L2 gövdesinin ön yüzü ve yarı yüksekliği

Öbür görüntü: [arkadan, büyük omentum gizli](images/posterior.webp).
