# Böbrekler, böbrek üstü bezleri ve üreterler: 3B anatomi modeli

[English](README.md) | Türkçe

![Kesit açık görünüm](images/section.webp)

İki böbrek, toplayıcı sistem, üreterler, mesane tabanı, böbrek üstü bezleri ve büyük damarlar; gerçek boyutta. Bütün parçalar ayrı ve adlandırılmış nesnelerdir. Ölçüler ve sınırlılıklar için bkz. [SOURCES.tr.md](SOURCES.tr.md).

**Durum:** hekim incelemesi bekliyor. Model yapay zekâ desteğiyle üretilmiştir; şematiktir, tanı ya da ameliyat planlaması için kullanılmaz.

## Parçalar

| Nesne | İçerik |
| --- | --- |
| `Sağ böbrek`, `Sol böbrek`, `Sol böbrek ön yarısı` | Kapsül yüzü, hilum dudakları, sinüs duvarı; yıldızsı venler, belirsiz fetal lobülasyon |
| `Sol kesit, korteks`, `Sol kesit, piramitler`, `Sol kesit, kaliks duvarı`, `Sol piramit yatakları` | Sol böbreğin orta (koronal) düzlemindeki kesit yüzü; arkadaki katıların kendi kenar çizgilerinden üçgenlenir. Yataklar, piramitler gizlenince görünen korteks iç yüzüdür |
| `Sağ piramitler`, `Sol piramitler`, `Sol piramitler (ön)` | Medulla piramitleri (sağda 12, solda 13) ve papillaları |
| `Sağ toplayıcı sistem`, `Sol toplayıcı sistem`, `Sol toplayıcı sistem (ön)` | Küçük kaliksler (7 ve 8), büyük kaliksler, pelvis; duvar kalınlığı ve boş lümen |
| `Sağ böbrek içi arterleri`, `Sol böbrek içi arterleri`, `... (ön)` | Segmental, interlober, arkuat ve interlobüler (kortikal ışınsal) arterler |
| `Sağ böbrek içi venleri`, `Sol böbrek içi venleri`, `... (ön)` | Arterlere eşlik eden venler |
| `Sağ sinüs yağı`, `Sol sinüs yağı`, `Sol sinüs yağı (ön)` | Hilumdan görünen ve kesitte kalikslerin arasını dolduran yağ |
| `Aort ve dalları` | Karın aortu, çölyak gövde, üst ve alt mezenterik arterlerin başı, böbrek arterleri ve ön/arka dalları, iliyak arterler |
| `Alt ana toplardamar ve kolları` | Ana toplardamar, iliyak venler, böbrek venleri, gonadal, böbrek üstü ve sol alt frenik venler |
| `Sağ üreter`, `Sol üreter`, `Mesane tabanı` | Üç darlığıyla üreterler; trigonu, üreter ağızlarını ve üretra ağzını gösteren kesik mesane tabanı |
| `Sağ böbrek üstü bezi`, `Sol böbrek üstü bezi`, `Sol böbrek üstü bezi (ön)`, `Sol böbrek üstü bezi kesiti` | Bezler; solda kesit açılınca korteks ve öz (medulla) görünür |
| `Böbrek çevresi yağı` | Sağ böbreği ve sağ böbrek üstü bezini arkadan, dış yandan ve üstten saran yağ yatağı; ön yarısı kesilip açılmıştır. Dışındaki böbrek fasyası (Gerota) ayrı bir nesne değildir: dış yüzde renkle, kesik kenarda açık renkli ince çizgiyle gösterilir |

## Katmanlar

glTF'de katmanlar malzeme adıyla açılıp kapatılır. Bir malzeme iki katmanda birden geçebilir.

| Katman | Gizlenecek malzemeler |
| --- | --- |
| Kesit | `Kidney window material`, `Renal pyramids window material`, `Collecting system window material`, `Renal sinus fat window material`, `Renal arteries window material`, `Renal veins window material`, `Adrenal window material` |
| Korteks | `Kidney surface material`, `Kidney window material`, `Renal cortex material`, `Renal cortex bed material`, `Renal sinus fat material`, `Renal sinus fat window material` |
| Piramitler | `Renal pyramids material`, `Renal pyramids window material`, `Renal pyramids section material` |
| Damarlar | `Aorta material`, `Vena cava material`, `Renal arteries material`, `Renal arteries window material`, `Renal veins material`, `Renal veins window material` |
| Yağ ve böbrek üstü bezleri | `Perirenal fat material`, `Adrenal material`, `Adrenal window material`, `Adrenal section material` |

Hiçbir katmanda gizlenmeyenler: `Collecting system material`, `Calyx wall section material`, `Ureter material`, `Bladder material`. Korteks ve piramitler birlikte gizlenince iki böbrekte yalnız toplayıcı sistem ve damar ağacı kalır.

`markers.json` 33 yapının işaret konumunu verir (glTF ekseni, metre). `view` kameranın yapıya baktığı taraf (yapıdan kameraya doğru), `normal` işaretin hangi açılardan belirgin görüneceğidir. `durum` alanı, yapının hangi katman gizliyken göründüğünü söyler (`kesit`, `korteks`).

## Teknik

- Yaklaşık 338 bin köşe, 529 bin üçgen, 5,9 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`, `KHR_texture_transform`
- Eksen: +X hastanın solu, +Y yukarı, +Z ön; birim metre. Köken: orta hat, L2 cisminin ortası, omurganın ön yüzü
