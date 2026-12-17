# Gerçek Zamanlı Parmak Sayma (Finger Counter)

Bu proje, webcam üzerinden alınan gerçek zamanlı görüntüyü **OpenCV** ve güncel **MediaPipe Tasks API (`HandLandmarker`)** kullanarak işleyen ve ekrandaki elin **açık parmak sayısını** anlık olarak tespit eden bir Python uygulamasıdır.

## Özellikler

- Webcam üzerinden gerçek zamanlı görüntü işleme
- MediaPipe Tasks (`HandLandmarker`) ile 21 el eklem noktasının tespiti
- El eklemlerinin ve bağlantı çizgilerinin (iskelet) ekrana çizilmesi
- Parmak uçlarının koordinat kıyaslamasına dayalı açık/kapalı parmak analizi
- Toplam açık parmak sayısının ekranda anlık gösterimi

## Kullanılan Teknolojiler

- **Python**
- **OpenCV (`cv2`)** — Kamera akışı, görüntü dönüşümleri, çizim ve metin ekleme
- **MediaPipe (`mediapipe.tasks.vision`)** — El tespiti ve eklem noktası çıkarımı

## Kurulum

1. Depoyu bilgisayarınıza klonlayın:
   ```bash
   git clone https://github.com/MustafaEmirKaya/parmak_sayma.git
   cd parmak_sayma
   ```

2. Gerekli kütüphaneleri kurun:
   ```bash
   pip install opencv-python mediapipe
   ```

3. `hand_landmarker.task` model dosyasını proje ana dizinine yerleştirin.

## Kullanım

Uygulamayı başlatmak için proje dizininde şu komutu çalıştırın:

```bash
python main.py
```

- Kameraya elinizi göstererek açık parmak sayısını sol üst köşede görebilirsiniz.
- Uygulamadan çıkmak için klavyeden **`q`** tuşuna basın.

## Nasıl Çalışır?

Görüntü koordinat sisteminde `(0, 0)` noktası **sol üst köşedir**; `x` değeri soldan sağa, `y` değeri yukarıdan aşağıya doğru artar.

MediaPipe her el için `0` ile `20` arasında 21 eklem noktası döndürür. Parmak uçlarının numaraları `[4, 8, 12, 16, 20]` şeklindedir:

1. **Baş Parmak (`4`):** Yatay eksende (`x`) hareket ettiği için uç noktanın (`4`) `x` koordinatı bir önceki boğumun (`3`) `x` koordinatı ile karşılaştırılır.
2. **Diğer 4 Parmak (`8, 12, 16, 20`):** Dikey eksende (`y`) hareket ettikleri için her parmağın uç noktasının `y` koordinatı, iki altındaki orta boğumun (`6, 10, 14, 18`) `y` koordinatından küçükse (yani ekranda daha yukarıdaysa) parmak **açık** kabul edilir.

## Notlar

- Baş parmak kontrolü yatay (`x`) kıyaslama yaptığı için varsayılan haliyle tek el yönüne göre doğru çalışır.
- Çalıştırmadan önce `hand_landmarker.task` dosyasının `MODEL_PATH` ile eşleştiğinden emin olun.

