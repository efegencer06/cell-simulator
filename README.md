# Cell Simulator

Tek bir ilkel hücreden gerçek bir canlıya uzanan, tarayıcıda oynanan bir evrim oyunu.
*An evolution game in the browser: from a single primitive cell to a living creature.*

**Oyna / Play:** https://efegencer06.github.io/cell-simulator/

![Oynanış](gameplay.gif)

| | | |
|---|---|---|
| ![Tek hücre](shot-stage1.jpg) | ![Koloni](shot-colony.jpg) | ![Organ](shot-organ.jpg) |
| ![Dev avcı](shot-boss.jpg) | ![Kış](shot-plant.jpg) | ![Laboratuvar](shot-lab.jpg) |

## Özellikler
- **4 aşama:** tek hücre → koloni → doku → organizma (hayvan: su / kara / hava, ya da bitki)
- **Biyolojiden olaylar:** endosimbiyoz (ilk mitokondri yutulan bir bakteri), faj virüsü enfeksiyonu ve bağışıklık,
  kural dışı (kanser benzeri) hücre, organ kurma bulmacası, bitkide mevsimler ve tozlaşma
- **Modlar:** hikâye, zor, zamana karşı, serbest, **günlük meydan okuma** (herkese aynı dünya)
- **İlerleme:** evrim puanı (EP) ve laboratuvar, 17 başarım, evrim ağacı, ansiklopedi, paylaşılabilir evrim kartı
- **Kontroller:** fare; telefonda kayan joystick (dikey ve yatay); WASD / ok tuşları; gamepad
- **Erişilebilirlik:** büyük yazı, renk körü modu, sakin mod (sarsıntı/flaş yok), düşük grafik ve 30 FPS seçenekleri
- Türkçe / English · çevrimdışı çalışır (PWA) · 3 kayıt yuvası, dışa/içe aktarma

## Teknik
Düz HTML, CSS ve JavaScript (Canvas 2D, Web Audio). `sw.js` çevrimdışı çalışmayı, `manifest.webmanifest` kurulabilir uygulamayı sağlar.

Yapan: Efe Gençer
