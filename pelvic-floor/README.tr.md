# Pelvis tabanı ve anal sfinkterler: 3B anatomi modeli

[English](README.md) | Türkçe

![Koronal kesit](images/coronal-section.webp)

Alt rektum, anal kanal, sfinkterler, levator ani, iskioanal çukur, mezorektum, rektal damarlar ve pudendal sinir; çevresinde basitleştirilmiş kemik pelvis. Gerçek boyutta, **erkek** anatomisi. Kanalın ve ampullanın ekseni boyunca geçen koronal kesitin önü kaldırılınca bütün katmanlar kesit yüzünde görünür. Kesit bir düzlem değildir: rektumla birlikte öne ve arkaya hafifçe kıvrılır, önden bakınca düz görünür. Bütün parçalar ayrı ve adlandırılmış nesnelerdir. Ölçüler, sapmalar ve tahminler için bkz. [SOURCES.tr.md](SOURCES.tr.md).

**Durum:** hekim incelemesi bekliyor. Model yapay zekâ desteğiyle üretilmiştir; şematiktir, tanı ya da ameliyat planlaması için kullanılmaz.

## Parçalar

Kesit yüzünün geçtiği her yapı üç nesnedir: `<ad>` (yüzün arkası), `<ad> penceresi` (öndeki, kaldırılan parça) ve `<ad> kesiti` (kesit yüzü). Aşağıda yalnız ilk ad yazılıdır.

| Nesne | İçerik |
| --- | --- |
| `Rektum mukozası`, `Anal kanal örtüsü`, `Perianal deri` | Tek kesintisiz iç yüz: üç enine kıvrım, dokuz anal kolon, sinüs ve valvler, dentat çizgi, anoderm, anal kenar, ışınsal deri kıvrımları |
| `Submukoza` | Rektum ve anal kanal submukozası; hemoroidal pleksusun yatağı |
| `Rektum sirküler kası`, `İç anal sfinkter` | Sirküler kas, anorektal bileşkede kalınlaşıp iç sfinkter olur |
| `Rektum longitudinal kası`, `Birleşik longitudinal kas`, `İntersfinkterik plan` | Dış kas tabakası; anal kanalda iki sfinkterin arasında sürer. Subkutan dış sfinkteri delen telleri kesit yüzünde çizilidir |
| `Dış anal sfinkter, derin`, `... yüzeyel`, `... subkutan` | Dış sfinkterin üç parçası |
| `Puborektalis`, `Pubokoksigeus`, `İliokoksigeus`, `Arkus tendineus levator ani` | Levator ani ve obturator fasyaya tutunduğu çizgi |
| `Anokoksigeal rafe` | Sağ ve sol iliokoksigeus ile pubokoksigeus liflerinin orta hatta birleştiği bağ dokusu şeridi; puborektalisin arkasından koksiksin ucuna uzanır |
| `Koksigeus`, `Piriformis`, `Sol / Sağ obturator internus`, `Sol / Sağ obturator internus kirişi` | Pelvis arka ve yan duvarı; obturator internusun kirişi küçük siyatik delikten dışarı çıkar. Piriformisin ve kirişin dış ucu kesiktir |
| `Anokoksigeal bağ`, `Perineal cisim`, `Sakrospinöz bağ`, `Sakrotuberöz bağ` | Orta hat ve yan duvar bağları |
| `Sol / Sağ iskioanal yağ` | İskioanal çukuru dolduran yağ: dışta obturator internusa ve iskiyal tübere, içte levator aniye ve dış sfinktere, altta deriye dayanır. Önde orta hatta yağ yoktur; çukur ürogenital diyaframın arka kenarında biter, yalnız levatorun yanında öne bir çıkmaz uzanır |
| `Mezorektum`, `Mezorektal fasya` | Rektumu saran yağ kılıfı ve dış zarı; levator açıklığına doğru incelip biter |
| `Superior rektal arter / ven ve dalları`, `Orta rektal arterler / venler`, `İnferior rektal arterler / venler`, `İnternal pudendal arterler / venler` | Rektal damarlar ve kaynakları. Superior rektal arter S3 düzeyinde ikiye ayrılır; internal pudendal damarlar iskiopubik kolun iç yüzünde incelerek biter |
| `İç hemoroidal pleksus`, `Dış hemoroidal pleksus` | Dentat çizginin üstünde ve altında ven ağları; iç pleksus saat 3, 7 ve 11 yönünde kabarır |
| `Pudendal sinir ve dalları` | S2–S4 kökleri, gövde, inferior rektal sinir, perineal sinirin başı; gövde iskiopubik kolda incelerek biter |
| `Sakrum`, `Koksiks`, `Sol / Sağ kalça kemiği`, `Pubik simfiz` | Yön için basitleştirilmiş kemikler; kalça kemiğinin yalnız gerçek pelvisi çevreleyen bölümü |

## Katmanlar

glTF'de katmanlar malzeme adıyla açılıp kapatılır. Her yapının malzemesi kendi adını taşır: `<X> material`, `<X> window material` (öndeki parça), `<X> cut material` (kesit yüzü). Bir yapıyı gizlemek için üçü birlikte gizlenir; kesiti açmak için bütün `... window material` gizlenir.

| Katman | Gizlenecek malzemeler |
| --- | --- |
| Koronal kesit | adı ` window material` ile biten bütün malzemeler (31) |
| Kemikler | `Sacrum material`, `Left hip bone ...`, `Right hip bone ...`, `Pubic symphysis window material` |
| Sol yan duvar (soldan bakış için) | `Left hip bone ...`, `Left obturator internus ...`, `Left ischioanal fat ...`, `Pelvic ligaments material` |
| İskioanal yağ | `Left ischioanal fat ...`, `Right ischioanal fat ...` |
| Levator ani ve koksigeus | `Puborectalis ...`, `Pubococcygeus ...`, `Iliococcygeus ...`, `Tendinous arch ...`, `Coccygeus material`, `Anococcygeal ligament material` |
| Dış anal sfinkter | `Deep external sphincter ...`, `Superficial external sphincter ...`, `Subcutaneous external sphincter ...` |
| İntersfinkterik bölge | `Conjoined longitudinal muscle ...`, `Intersphincteric plane ...` |
| İç anal sfinkter | `Internal anal sphincter ...` |
| Mezorektum | `Mesorectum ...`, `Mesorectal fascia ...` |
| Rektum duvarı | `Rectal longitudinal muscle ...`, `Rectal circular muscle ...`, `Submucosa ...`, `Rectal mucosa ...`, `Anal canal lining ...` |
| Damarlar | `Rectal arteries ...`, `Rectal veins ...`, `Internal haemorrhoidal plexus ...`, `External haemorrhoidal plexus ...` |
| Pudendal sinir | `Pudendal nerve ...` |
| Deri | `Perianal skin ...` |

`Anococcygeal ligament material` hem bağın hem rafenindir; kiriş, obturator internusun malzemesini taşır. Yalnız arkada kalan yapıların (`Sacrum`, `Coccygeus`, `Piriformis`, `Pelvic ligaments`, `Anococcygeal ligament`) penceresi ve kesiti yoktur. Pubik simfiz ve perineal cisim bütünüyle öndedir: yalnız ` window material` taşırlar ve kesitle birlikte kalkarlar. Sakrum, kesit yüzünün önüne taşan üst bölümüyle birlikte kesilmeden bırakılmıştır. İç sfinkter, submukoza ve pleksus gibi içteki yapılar ancak dıştakiler gizlenince ya da kesitte görünür.

`markers.json` 28 yapının işaret konumunu verir (glTF ekseni, metre). `view` kameranın yapıya baktığı taraf (yapıdan kameraya doğru), `normal` işaretin hangi açılardan belirgin görüneceğidir. `durum` alanı, yapının hangi katman gizliyken göründüğünü söyler: `kesit`; `yag` (iskioanal yağ); `kesit+yag`; `yan` (sol yan duvar, bağlar ve yağ); `arka` (yağ ve bağlar); `pelvis` (kemikler ve yağ).

## Bağırsak modeliyle birlikte kullanım

Eksen ve köken [bağırsak modeliyle](../bowel/README.tr.md) aynıdır. Bu modelin rektumu, bağırsak modelindeki rektosigmoid bileşkenin alt ucunda aynı merkez, yön ve yarıçapla başlar; oradan aşağısı kendi eksenini izler, bağırsak modelinin rektumuyla çakışmaz. İki model birlikte yüklenince bağırsak modelinin sahnesinde şu liste uygulanır (makine okur biçimi: `with-bowel.json`):

1. **Gizle** (nesne adıyla): `Rektum`, `Anal kanal`, `Kolon penceresi (rektum)`, `Mezorektum`, `Kolon mukozası`, `Kolon kesiti`. Gizleme malzemeyle yapılamaz; `Rectum material` ve `Mesocolon material` başka parçalarda da vardır. Bu modelde de `Mezorektum` adlı bir nesne vardır: liste yalnız bağırsak modeline uygulanır.
2. **Kırp:** `Arterler` ve `Venler`. Rektal dallar bağırsak modelinde bütün mezenter damarlarıyla aynı nesnededir; gizlenirse hepsi kaybolur. Kırpma düzleminin (three.js `Plane`, glTF ekseni, metre) normali `(0; 0,7071; 0,7071)`, sabiti `0,1079`'dur. Alt mezenterik arter ve ven, bu modelin superior rektal damarlarının başladığı yerde kesilir; gövdeler kesintisiz sürer. Görüntüleyici kırpma düzlemini desteklemiyorsa iki nesne gizlenmelidir; o zaman mezenter damarları da görünmez.
3. **Açma:** `Kolon pencereleri`. İç yüz ve kesit gizlendiğinden çekum ve transvers kolon pencerelerinin arkası boştur.

Bitmiş iki GLB dosyası üzerinde yapılan otomatik denetim bu listeyi uygular ve kalan bağırsak parçalarından hiçbirinin bu modelin hiçbir nesnesine girmediğini sınar. Tek temas iki rektumun birleştiği halkadadır (en çok 0,5 mm). Listenin tamamı uygulanmazsa sonuç temiz değildir: rektal damarlar iki kez çizilir, koronal kesitte iki duvar üst üste görünür.

Bağırsak modeli dosyaları değiştirilmedi. Rektal dallar orada ayrı nesne yapılırsa kırpmaya gerek kalmaz.

## Teknik

- Yaklaşık 308 bin köşe, 563 bin üçgen, 5,0 MB; 113 nesne, 94 malzeme
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`
- Eksen: +X hastanın solu, +Y yukarı, +Z ön; birim metre. Köken: orta hat, L4-L5 düzeyi, omurganın önü

## Görüntüler

![Sfinkter kesiti](images/sphincter-section.webp)

![Önden](images/anterior.webp)

![Arkadan, iskioanal yağ gizli](images/posterior.webp)

![Pelvis tabanı soldan, sol yan duvar gizli](images/left-lateral.webp)

![Levator ani, koksigeus ve anokoksigeal rafe, önden ve yukarıdan; rektum ve dış sfinkter gizli](images/levator-plate.webp)

![Damarlar ve sinirler, arkadan](images/vessels-and-nerves.webp)

## Sınırlılıklar

- **Rektumun başlangıcı S3'ün değil, S4 ile S5'in önündedir:** üst uç S3'ün alt sınırının 16 mm altındadır. Rektum, bağırsak modelindeki rektosigmoid bileşkenin bittiği yerden başlamak zorundadır; o bileşke S3'ün önünde başlar. İki model birlikte açıkken geçiş bölgesi bütünüyle S3–S5 önündedir.
- **Pelvis, bağırsak modelinin omurga düzeyine göre alçaktadır:** promontoryum, L4-L5 düzeyindeki kökenin 77 mm altındadır; beklenen yaklaşık 40 mm'dir (tahmin). Rektum, anorektal bileşke ve anüs kemiklere göre doğru yere gelsin diye bu seçildi. Bel omurları gösterilmediğinden iki modelde de görünmez; bu modele omurga eklenecekse hesaba katılmalıdır.
- Anorektal açı 120°'dir: kabul edilen aralığın (79–121°; sağlıklı kadınların verisinden hesaplanan ortalama ± 2 standart sapma) üst ucundadır. Anorektal bileşke, anal kenar ve perine düzeyi için erkeklerde ölçüm bulunamadı, karşılaştırma kadın verisiyle yapıldı. Bu model, açı ya da perineal iniş değeri öğretmek için kullanılmamalıdır.
- Mezorektum, yayımlanmış ortancaya göre incedir (iskiyal diken düzeyinde yağ alanı 17 cm², ortanca 44 cm²).
- Mesane, prostat, seminal veziküller, üretra, Denonvilliers fasyası, ürogenital diyafram ve pelvik otonom sinirler gösterilmez; puborektalisin iki kolu arasındaki ürogenital açıklık bu yüzden boştur. Kadın anatomisinde dış sfinkterin önü daha kısadır; model kadına uyarlanmamıştır.
- İnternal pudendal damarların ve pudendal sinirin öne giden devamı (penisin dorsal ve derin dalları, perineal dallar) gösterilmez; gövdeler iskiopubik kolun iç yüzünde bilerek inceltilip bitirilmiştir. Obturator internusun kirişi büyük trokantere varmadan kesilmiştir.
- Dış sfinkterin üç ayrı halka, intersfinkterik planın düzgün bir tabaka oluşu öğretim amaçlı sadeleştirmedir. Longitudinal kasın subkutan sfinkteri delen telleri yalnız kesit yüzünde çizilidir, ayrı ağ değildir.
- Sakrumun arka delikleri sığ çukurlardır, sakral kanala açılmaz; sinir kökleri ön deliklerin dibinde, kemiğin içinde başlar.
- Lenf düğümleri, gluteus maximus, obturator membran ve fasyalar (mezorektal fasya dışında) ayrı nesne değildir. Alcock kanalının fasyası çizilmez; damarlar ve sinir obturator internusa yaslı, iskioanal yağın içinde gider.
- Kemikler yön içindir: iliak kanatlar, omurga ve femur gösterilmez.
