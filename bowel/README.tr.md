# İnce ve kalın bağırsak: 3B anatomi modeli

[English](README.md) | Türkçe

![Önden görünüm](images/anterior.webp)

İnce ve kalın bağırsak, mezenter, bağırsak damarları ve beş kesit penceresi. Bütün parçalar ayrı ve adlandırılmış nesnelerdir. Ölçüler ve sınırlılıklar için bkz. [SOURCES.tr.md](SOURCES.tr.md).

**Durum:** hekim incelemesi bekliyor. Model yapay zekâ desteğiyle üretilmiştir; şematiktir, tanı ya da ameliyat planlaması için kullanılmaz.

## Parçalar

| Nesne | İçerik |
| --- | --- |
| `Duodenum`, `Jejunum`, `İleum` | İnce bağırsak; tek ve kesintisiz borudur, bölümlere ayrılmıştır |
| `Çekum`, `Çıkan kolon`, `Transvers kolon`, `İnen kolon`, `Sigmoid kolon`, `Rektosigmoid bileşke`, `Rektum`, `Anal kanal`, `Apendiks` | Kalın bağırsağın bölümleri; üç tenya (rektosigmoid bileşkede yayılıp biter), haustralar, rektumun enine kıvrımları |
| `Kolon pencereleri`, `Kolon penceresi (rektum)`, `İnce bağırsak pencereleri` | Gizlenince kesiti açan yüzeyler: çekum, transvers kolon, rektum, jejunum, ileum |
| `Kolon mukozası`, `İnce bağırsak mukozası`, `Kolon kesiti`, `İnce bağırsak kesiti` | İç yüz (ileoçekal kapak, apendiks ağzı, yarımay ve halkasal kıvrımlar) ve duvar katmanları |
| `Mezenter`, `Mezokolon`, `Mezoapendiks`, `Mezorektum`, `Epiploik çıkıntılar` | Bağırsak askıları, rektumu saran yağ kılıfı ve yağ çıkıntıları |
| `Arterler`, `Venler` | Üst ve alt mezenterik damarlar, adlı dallar, marjinal damarlar, damar kemerleri ve düz damarlar |

## Katmanlar

glTF'de katmanlar malzeme adıyla açılıp kapatılır:

| Katman | Gizlenecek malzemeler |
| --- | --- |
| Kesitler | `Small bowel window material`, `Colon window material`, `Rectum window material` |
| İnce bağırsak (jejunum, ileum) | `Small bowel material`, `Small bowel window material`, `Small bowel mucosa material`, `Small bowel cut wall material` |
| Damarlar | `Mesenteric arteries material`, `Mesenteric veins material` |
| Mezenter ve yağ | `Mesentery material`, `Mesocolon material`, `Epiploic fat material` |

`markers.json` 29 yapının işaret konumunu verir (glTF ekseni, metre). `view` kameranın yapıya baktığı taraf (yapıdan kameraya doğru), `normal` işaretin hangi açılardan belirgin görüneceğidir; ikincisi, yapının gerçekten açıkta olduğu yönlerden hesaplanır. `durum` alanı, yapının hangi katman gizliyken göründüğünü söyler: boş (hiçbiri), `kesit` (Kesitler), `ince` (İnce bağırsak), `mezenter` (Mezenter ve yağ).

## Teknik

- Yaklaşık 310 bin köşe, 578 bin üçgen, 5,6 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`
- Eksen: +X hastanın solu, +Y yukarı, +Z ön; birim metre. Köken: orta hat, L4-L5 düzeyi, omurganın önü
