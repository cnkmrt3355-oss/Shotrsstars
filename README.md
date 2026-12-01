# 3D Brawl Stars Tarzı Oyun

Three.js + JavaScript ile yapılan, tamamen prosedürel (kodla üretilen) 3D tarayıcı oyunu.
Tüm modeller, haritalar, animasyonlar ve efektler kodla oluşturulur. Harici 3D model, Blender, GLB/GLTF/FBX kullanılmaz.

## Durum
AŞAMA 0-15 yazıldı, AŞAMA 16 kısmen: harita, karakter, animasyon, hareket, nişan, saldırı, hasar, can/mühimmat, bot yapay zekâsı, dokunmatik kontroller, süperler, çalı görünürlüğü, **Showdown modu**, **ana menü + karakter seçimi**, **HUD (can/mühimmat/süper paneli, eleme akışı, mini harita)** ve 4 oynanabilir karakter (Tarçın, Karamel, Nane, Kiraz). Sırada AŞAMA 16'nın kalanı (karaktere özgü modeller/animasyonlar) ve AŞAMA 17 (diğer modlar). Görsel testler henüz tarayıcıda yapılmadı.

## Çalıştırma (AŞAMA 1'den sonra)
`index.html` dosyasını tarayıcıda açmak yeterli (internet gerekir: Three.js CDN'den yüklenir). Ana menüden karakter ve mod seç, OYNA'ya bas (Enter da olur). Menüsüz doğrudan başlatma: `index.html?mode=free` ya da `?mode=showdown`.
Testler (Node.js): `node tests/run-all.js`

## Kontroller
- WASD: hareket
- Fare: nişan
- Sol tık / F: ateş
- E / sağ tık: SÜPER "Dalga" (vurdukça kafa üstündeki mor çubuk dolar, sarı olunca hazır)
- Çalılar (koyu yeşil): içine girince düşmanlar seni 4 birimden uzakta göremez; ateş edersen 1.2 sn görünürsün. Çalı sen girince alçalır.
- Showdown: 3-2-1 geri sayımdan sonra son kalan kazanır. 30 sn sonra yeşil zehir bulutu daralır; dışında kalırsan hasar alırsın (merkeze koş). Elenince sıralaman görünür.
- R: yeni maç (maç bitince ya da elenince). Telefonda panelde "Yeniden oyna" düğmesi.
- Test tuşları: H kendine hasar, K kendini ele
- Serbest mod (hata ayıklama): `index.html?mode=free` (3 bot, Showdown kuralları yok, ölünce yeniden doğar)

### Telefon / tablet (dokunmatik)
- Sol yarı: ekrana dokun ve sürükle = hareket (hafif eğim = yürü, tam = koş)
- Sağ alttaki turuncu düğme: sürükle = nişan al (çizgi görünür), bırak = ateş; kısa dokunuş = en yakın düşmana otomatik ateş
- Mor ★ düğmesi: süper (şarj halkası dolunca parlar; sürükle-bırak = yönlü, dokunuş = otomatik nişan)
- Sağ üstte ⛶: tam ekran. Yatay tutmak önerilir.
- Yavaş telefonda `index.html?q=low` ile düşük kalite; oyun FPS düşerse çözünürlüğü kendiliğinden azaltır (FPS yanında % görünür).

## Klasörler
- `css/` stiller (genel, menü, HUD)
- `js/procedural/` prosedürel geometri, materyal, karakter, harita, animasyon, efekt üreticileri
- `js/characters/` karakter verisi ve oyuncu
- `js/combat/` saldırı, mermi, çarpışma, yetenekler
- `js/world/` haritalar, çevre, engeller
- `js/ai/` bot yapay zekâsı
- `js/systems/` oyun modları (Showdown), arayüz/HUD, ses, kayıt
- `assets/sounds/` sesler (mümkünse kodla üretilecek)

Proje hafızası: `PROJECT_MEMORY.md`
