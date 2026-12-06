# Klasik Görüntü İşleme ile Mikroskobik Görüntülerde Hücre Sayımı

Görüntü İşleme dersi, yüksek lisans ara sınav projesi.
Hakan Kızılhan (254329039), Yapay Zeka Mühendisliği (Tezsiz).

Floresan mikroskop görüntülerindeki hücre çekirdekleri **yalnızca klasik görüntü işleme yöntemleriyle** (derin öğrenme olmadan) bölütlenip sayılır. Yoğunluk dönüşümü, filtreleme, segmentasyon ve morfolojik işlem seçenekleri kontrollü deneylerle karşılaştırılır; nihai pipeline doğrulama kümesinde seçilir ve bağımsız test kümesinde bir kez değerlendirilir.

## Veri seti

- **Veri seti:** Cell Tracking Challenge — Fluo-N2DH-GOWT1 (eğitim arşivi), https://celltrackingchallenge.net/2d-datasets/
- **İndirme:** https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- Arşiv bu klasöre `Fluo-N2DH-GOWT1/` adıyla açılmalıdır (`Fluo-N2DH-GOWT1/01`, `Fluo-N2DH-GOWT1/01_GT/TRA`, …).
- Veri setine ait görüntüler ve referans maskeler repoya yüklenmez (`.gitignore`).

## Kurulum ve çalıştırma

```bash
pip install -r requirements.txt
jupyter lab main.ipynb
```

`main.ipynb` yukarıdan aşağıya sırayla çalıştırılır (*Run → Run All Cells*, yaklaşık 1 dakika). Başka bir manuel ayar gerekmez. Python 3.13 ile test edilmiştir.

GitHub'daki notebook'un çıktıları, veri setine ait görüntüleri içermemesi için temizlenmiştir; çalıştırıldığında tüm tablo ve şekiller yeniden üretilir.

## Veri bölünmesi

**Seed:** `31065` (öğrenci numarasının son 5 hanesi 29039 + 2026). Seçim algoritma geliştirilmeden önce yapılmış ve `selected_frames.csv` dosyasına kaydedilmiştir.

| Küme | Sekans | Kareler |
|---|---|---|
| Geliştirme (10) | 01 | 25, 28, 33, 34, 57, 60, 62, 66, 68, 74 |
| Doğrulama (5) | 01 | 7, 17, 48, 81, 83 |
| Test (3 blok × 5) | 02 | 16–20, 39–43, 60–64 |

Geliştirme ile doğrulama kareleri arasında ve test blokları arasında en az 5 kare boşluk vardır. Referans hücre sayısı, `TRA` etiket görüntüsündeki sıfır dışı farklı kimliklerin sayısıdır.

## Notebook bölümleri

| Bölüm | İçerik |
|---|---|
| 0 | Kurulum, ayarlar, yardımcı fonksiyonlar |
| 1 | Veri setinin ön incelemesi |
| 2 – 3 | Kare seçimi, referans hücre sayıları |
| 4 | Baseline (Otsu + bağlı bileşen + minimum alan) |
| 5 – 8 | Deneyler: yoğunluk dönüşümleri, filtreler, segmentasyon, morfoloji ve watershed (E01–E22) |
| 9 – 10 | Deney tablosu, 3 aday pipeline, doğrulama ve nihai seçim |
| 11 | Nihai pipeline'ın kilitlenmesi ve test tahminleri |
| 12 – 13 | Test performansı, zamansal analiz, hata analizi |
| 14 | Nihai pipeline'ın akış diyagramı ve adım adım çıktıları |

## Nihai pipeline

**B (E11):** kontrast germe (0–99,8. yüzdelik → 0–255) → adaptif eşik (yerel ortalama, blok 101×101, C = −5) → bağlı bileşen analizi (8-bağlantı) → minimum alan ≥ 500 piksel → sayım.

**Baseline (E01):** Otsu eşikleme → bağlı bileşen analizi (8-bağlantı) → minimum alan ≥ 50 piksel → sayım.

Doğrulama sonuçları (MAE): A (E10, sabit eşik) 1,4 · **B (E11, adaptif eşik) 1,0** · C (E22, tam zincir + watershed) 1,2 · Baseline 7,6.

## Test sonuçları (15 kare, Sekans 02)

| Yöntem | MAE | RMSE | Bias | Tam doğru sayım | Ortalama süre |
|---|---|---|---|---|---|
| Baseline | 6,67 | 7,22 | −2,27 | %6,7 | ≈ 0,02 s |
| Nihai pipeline | 2,07 | 2,52 | −2,07 | %20,0 | ≈ 0,05 s |

İşlem süreleri bilgisayara göre değişebilir.

## Test kilidi

Nihai pipeline ve test tahminleri, test referansları okunmadan ayrı bir commit ile kaydedilmiştir:

1. `75dc718`: **KİLİT** — `final_pipeline.json` ve `test_predictions_locked.csv`
2. `b011713`: test referanslarıyla değerlendirme (`test_results.csv`, `test_summary.csv`)

Notebook yeniden çalıştırıldığında kilitli dosyaların üzerine yazılmaz; yeniden hesaplanan tahminlerin kilitli tahminlerle aynı olduğu kontrol edilir.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `main.ipynb` | Tüm uygulama (Jupyter Notebook) |
| `requirements.txt` | Python kütüphaneleri ve sürümleri |
| `selected_frames.csv` | Seçilen kareler, veri grupları, test blokları ve seed |
| `experiments.csv` | 22 deneyin yöntemleri, parametreleri, geliştirme MAE ve bias değerleri |
| `validation_results.csv` | Aday pipeline'ların ve baseline'ın doğrulama MAE, RMSE ve süreleri |
| `final_pipeline.json` | Nihai pipeline ve baseline yapılandırması |
| `test_predictions_locked.csv` | Test referansları okunmadan kaydedilen tahminler ve süreler |
| `test_results.csv` | 15 test karesinin gerçek sayıları, tahminleri ve mutlak hataları |
| `test_summary.csv` | Test özet metrikleri (MAE, RMSE, Bias, tam doğru sayım oranı, süre) |
| `figures/` | Veri pikseli içermeyen grafikler: histogramlar (`fig02`), hücre özellikleri (`fig03`), zamansal sayım grafiği (`fig12`), akış diyagramı (`fig14`) |

Veri seti görüntüsü içeren şekiller notebook çalıştırıldığında `figures/private/` klasörüne kaydedilir; bu klasör repoya yüklenmez ve yalnızca raporda kullanılır.
