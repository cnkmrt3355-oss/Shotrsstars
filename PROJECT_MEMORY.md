# PROJECT_MEMORY.md
Yeni bir oturumda ilk önce bu dosyayı oku. Her aşama sonunda güncelle.

## 1. Proje Özeti
Brawl Stars mekaniklerini, kamera açısını, arayüzünü ve atmosferini referans alan GERÇEK 3D tarayıcı oyunu (2D değil).
Three.js + JavaScript. Tüm modeller/haritalar/animasyonlar/efektler prosedürel (kodla). Orijinal Brawl Stars karakter/varlıkları kopyalanmaz; özgün karakterler yapılır.
Kullanıcı kod bilmiyor: tüm teknik kararlar Claude'a ait. Online multiplayer ŞİMDİLİK YOK.

## 2. Yasaklar
Blender, harici 3D model, GLB, GLTF, FBX, hazır karakter modeli, harici animasyon dosyası YOK.
Karakter tek küre/kutu olmayacak: kafa, gövde, boyun, kollar, eller, bacaklar, ayaklar, gözler, kaşlar, ağız, saç/şapka, kıyafet, silah, aksesuar ayrı parçalar.

## 3. Teknik Kararlar
- Perspektif kamera, yukarıdan eğimli, yumuşak takip, sınırlar.
- Toon/cel shading, outline, canlı renkler, yumuşak gölge. Ağır efektlerden kaçın.
- Hedef 60 FPS: requestAnimationFrame + deltaTime, geometri/materyal paylaşımı, InstancedMesh, object pooling, frustum culling.
- Animasyonlar: idle, yürü, koş, ateş, hasar, ölüm, respawn, süper; deltaTime'a bağlı; uzuvlar bağımsız.
- Harita: çimen, toprak, kum, taş, duvar, çalı, su, ağaç, kutu, varil; çalı = görünmezlik, duvar mermi engeller, kırılabilir nesneler parçalanır.
- Kontroller: WASD, fare nişan, sol tık saldırı, sağ tık/E süper, diğerleri atanabilir.
- Modüler yapı, veri koddan yönetilir (characterData.js vb.).
- Three.js r152 (0.152.2), CDN: cdnjs, yedek jsdelivr. Sebep: CapsuleGeometry r139+ gerekir; r152'de build/three.min.js (klasik script) hâlâ var. Yerel kopya indirilemedi (sandbox'ta internet yok).
- ES module KULLANILMIYOR: index.html'e çift tıklayınca (file://) çalışsın diye klasik <script> + tek global ad alanı `Game` (Game.Renderer, Game.Scene, Game.Camera, Game.Input, Game.Game, Game.Config).
- index.html içindeki yükleyici betik dosyaları sırayla yükler. YENİ JS DOSYASI EKLENİNCE `FILES` listesine eklenmeli (sıra önemli).
- Kamera: FOV 40, eğim 58°, mesafe 24, yumuşatma exp(-6*dt), sınırlar arena yarısı - (12, 8). Arena şimdilik 60x40 (Game.Config.arena).
- Toon: MeshToonMaterial + 3 kademe gradientMap; outline = BackSide siyah kopya (Game.Scene.addOutline).
- AŞAMA 2 kütüphaneleri: `Game.Geo` (js/procedural/geometry.js): box, sphere, cylinder, cone, capsule, torus, lathe, extrude, star, roundedBox, tint, gradientY (vertex renk), merge (çok parçayı tek geometri+vertex renk), outline (ortalama normalle itilmiş çatlaksız outline geometrisi), mesh(geo, mat, {pos,rot,scale,outline,cast,receive}). Dönen geometriler PAYLAŞIMLI/önbellekli: değiştirme. merge() sonucu önbelleksiz.
- `Game.Mat` (js/procedural/materials.js): palette, gradient, texture(name,rx,rz) [grass,sand,dirt,stone,wood; 128px canvas, tohumlu rastgele], toon(color,{vc,tex,rx,rz,emissive,opacity}), vertex(), outline(), basic(), glow() (additive), water() (ShaderMaterial, sRGB doğrudan yazar, r152'de colorspace chunk adı riskli olduğu için include kullanılmadı), tick(sec) her karede çağrılır.
- Karakter yapımında önerilen yol: parçaları Geo.mesh + Mat.toon ile ayrı Mesh/Group yap (animasyon için), statik dekorları Geo.merge ile tek mesh yap.
- AŞAMA 3 karakter sistemi: veri `Game.CharacterData` (js/characters/characterData.js: renkler, scale, stats yer tutucu). Üretici `Game.CharacterBuilder.build(id)` -> {id, data, root, bones, height}. Karakter +z'ye bakar, ayakları y=0'da, boyu ~3 birim.
- Kemik hiyerarşisi (hepsi THREE.Group): root > hips(y=.62) > torso > head(y=.92 torso'da) > eyeL,eyeR,browL,browR,mouth; torso > armL/armR (omuz pivotu x=±.58,y=.7) > handL/handR > (handR > weapon); hips > legL/legR (x=±.22). Her kemikte `userData.base` = {px,py,pz,rx,ry,rz} başlangıç dönüşümü (AŞAMA 4 animasyonu buna göre göreceli çalışacak).
- Statik parçalar kemik başına TEK birleşik mesh (Geo.merge + vertex renk + outline); geometri karakter id'sine göre `bakedCache`'te paylaşılır (aynı karakterden çok bot = bellek tasarrufu). Sağ/sol kol ve bacak aynı geometriyi paylaşır. Gözler/kaşlar/ağız ayrı mesh (ifade/göz kırpma için).
- Dinlenme pozu: armR.rotation.x=-1.35 (silah öne), armL z=.12. Silah: su tüfeği, namlu weapon-yerel +z; weapon.rotation.x=PI/2 ile el çerçevesine oturur.
- Test: `node tests/mock-smoke.js` (proje kökünden) sahte THREE ile tüm modülleri çalıştırır; sadece yazım/akış hatası yakalar, görüntüyü DOĞRULAMAZ.
- AŞAMA 4 animasyon motoru: `Game.AnimationBuilder.create(hero, Game.CharacterAnimations.humanoid)` -> anim. API: update(dt, hız), fire(), hurt(), die(), respawn(), superAttack(), canAct(), state ('alive'|'super'|'dying'|'dead'|'respawning'), onEvent('superRelease'). Her karede kemikler userData.base'e döner, klipler ctx.add(kemik,{rx,ry,rz,px,py,pz,sx,sy,sz},ağırlık) ile FARK ekler. Kök (root) konum/yön oyuna aittir, animasyon sadece root ÖLÇEĞİNE (respawn) dokunur.
- Yürüme/koşma: hız 0.3-1.5 arası idle->walk, 6.5-8.5 arası walk->run yumuşak geçiş (smoothstep); faz hıza bağlı (adım uzunluğu 3.0->4.2). Test hızları: yürü 5, Shift koş 9.5 (gerçek hızlar AŞAMA 6'da stats.speed'den gelecek; eşikler buna göre ayarlanmalı).
- Ateş: silah weapon.py +0.16 geri tepme (eksen: el çerçevesi), kol/gövde tepkisi, exp(-16t). Hasar: gövde/kafa sarsıntısı + yüz buruşması + 0.08sn beyaz parlama (flash materyali = Mat.basic(beyaz), mesh.material değiştirilir). Ölüm 0.9sn: hips arkaya yatar, son pozda 'dead' kalır. Respawn 0.65sn: ölçek 0->1 easeOutBack + zıplama + tur. Süper 0.95sn: kollar tepede (0-0.4), vurma (0.4-0.6), 0.42'de 'superRelease' olayı.
- Girdi: Input.wasPressed(kod) (karedeki ilk basış), Input.mouse.rightPressed, Input.endFrame() her karenin sonunda çağrılmalı.
- Testler: `node tests/anim-test.js` (24 sayısal kontrol, sahte kemiklerle: bacak salınımı, dönüşümlü yürüyüş, geri tepme, ölüm/respawn durum makinesi, NaN yok), `node tests/mock-smoke.js`.
- Bellek temizleme (dispose) yardımcısı henüz YOK; AŞAMA 20'de eklenecek. Önbellekli paylaşımlı geometri/materyal dispose edilmemeli.
- Gölge: tek DirectionalLight, 2048 map, PCFSoft, ışık hedefi takip eder.

- AŞAMA 5 HARİTA: `Game.Maps.get(id)` (js/world/maps.js) çeyrek ASCII'yi aynalayıp 32x32 simetrik harita üretir (tile=2 birim, merkez (0,0), x sağ, z aşağı/güney). Semboller: . çimen , toprak : kum W duvar R kaya C sandık V varil B çalı T ağaç ~ su P doğuş. 8 doğuş noktası. Harita: 'showdown1' (Çayır Vadisi).
- `Game.World.create(map)` (js/world/obstacles.js, saf JS): toI/toJ/cx/cz, at, blocksMove (WRCVT~), blocksBullet (WRCV; ağaç ve su mermiyi DURDURMAZ), isBushAt, spawnPoint(n), resolveCircle(pos,r) (kayarak itme), segmentHit(ax,az,bx,bz) (DDA ışın), damage(i,j,hasar) (C=2400, V=1600 can; kırılınca grid '.' olur, onBreak(i,j,tip)), hpAt.
- Görsel: `Game.MapBuilder.build(world)` zemin dokusunu canvas'a karo karo çizer (kıyı şeridi, nesne altı gölge), su = birleşik geometri + Mat.water(), nesneler tip başına InstancedMesh (+ outline eşi). `Game.Environment.build(world)`: çimen/çiçek/çakıl dekoru, harita dışı ağaç halkası, uzak zemin. `Game.Effects` (effectsBuilder.js): kırılma parçacık havuzu (debris), hasar sayısı sprite havuzu (damageNumber), nişan çizgisi (createAimLine). Kırılan nesne: instance ölçeği 0 yapılır + parçacık.
- Çalı (B) şimdilik sadece görsel; saklanma mantığı AŞAMA 12'de (world.isBushAt hazır).
- AŞAMA 6: `Game.Player.create(world, hero, anim, {team, isPlayer, x, z, facing})` = savaşçı varlığı (oyuncu VE botlar). update(dt, cmd) cmd={mx,mz,ax,az,fire,superPressed}; hızlanma exp, çarpışma resolveCircle (yarıçap .6), ölçülen hız animasyona gider. Kamera: Camera.follow (yumuşak, kare hızından bağımsız), Camera.snap, hafif ileri bakış (game.js'te vx*0.18). Gerçek hız 6.5 birim/sn; koşu animasyonu eşiği smoothstep(4.0,5.5).
- AŞAMA 7: Camera.screenToGround(cam,sx,sy,vw,vh,out) fare->zemin; Input.getCommand(); mouse.active; nişan çizgisi; `Game.Projectiles.create(scene,N)` mermi havuzu (core+glow InstancedMesh, collide kancası); `Game.Combat.create(world,scene,fx)`: register(e), tryFire(e,ax,az), update(dt), onHit, onWallHit. Saldırı verisi data.attack (damage 1000, range 9.5, speed 26, radius .28, cooldown .35, ammo 3, reload 1.4, reloadDelay .5, pellets/spread destekli).
- AŞAMA 8: Combat.collide: mermi adımı boyunca duvar (segmentHit) ve düşman (Game.Collision.segmentCircle, tünel açmaz) denenir; en yakın olan işlenir; bir mermi = bir hedef. Takım arkadaşı ve atan vurulmaz. Namlu duvarın ötesindeyse mermi merkezden çıkar. Hasar sayısı: beyaz, öldürme sarı, oyuncuya hasar kırmızı. `CharacterData.derive(baseId,newId,overrides)` türetilmiş karakter (test hedefi 'hedef').
- AŞAMA 9: Player: hp/maxHp, ammo/maxAmmo, takeDamage(n,src)->{dealt,killed}, isAlive(), tickStats (hasardan 3 sn sonra %13/sn can; ateşten 0.5 sn sonra 1.4 sn'de 1 mermi), respawn(x,z) (can/mühimmat dolu, 1.5 sn dokunulmaz), deadTime. `Game.UI.createUnitBar(scene,renderColor)` kafa üstü can+mühimmat çubuğu (js/systems/ui.js). game.js'te GEÇİCİ: ölünce 3 sn sonra kendi doğuş noktasında yeniden doğma (AŞAMA 13'te oyun moduna bağlanacak), 3 kırmızı hareketsiz test hedefi.
- game.js GEÇİCİ test tuşları: H kendine 500 hasar, K öl, R hemen doğ, E süper animasyonu. G.Game.debug = {me,world,combat,dummies,camera,scene} testler içindir.

- AŞAMA 10 BOT: `Game.Nav` (js/ai/navigation.js): findPath(world,sx,sz,tx,tz) 8 yönlü A* (köşe kesme yok, duvar kenarına +0.8 ceza, ~0.3 ms), clearLine(world,ax,az,bx,bz,r) (3 ışınla gövde yarıçaplı geçiş), nearestFree. `Game.EnemyAI.create(entity, world, {skill 0-1, rng})` (js/ai/enemyAI.js): think(dt, tümSavaşçılar) -> cmd (yeniden kullanılan nesne). Durumlar: roam, engage (yaklaş/geri çekil/yan yürü), retreat (can<%35), kite (mühimmat<1), hunt (son görülen yer, 3 sn hafıza), unstuck (1 sn'de <0.5 birim ilerlediyse rastgele kaçış). Algı her ~0.15 sn, ama görüş hattı ATEŞ ANINDA tekrar denetlenir; hedef ölünce hemen bırakılır. Tepki süresi/nişan hatası/ileri nişan skill'e bağlı. Botlar duvar arkasını GÖRMEZ (hile yok). Her bot kendi takımı (herkes herkese).
- MOBİL UYUM: `Game.Quality` (js/systems/quality.js): profiller low/mid/high (pixelRatio sınırı, gölge boyutu/tipi, dekor yoğunluğu, halka outline); detect(): ?q= ile elle, masaüstü=high, telefon=mid, zayıf telefon (RAM<=3 ya da <=4 çekirdek)=low; nextScale(scale, avgFps): 2 sn ortalaması <42 -> -0.12 (alt sınır 0.6), >57 -> +0.06; Renderer.setScale. `Game.Touch` (js/systems/touch.js): sol yarı = yüzen hareket çubuğu (analog; hafif eğim = yürüme), sağ altta SALDIRI düğmesi (sürükle = nişan + çizgi, bırak = ateş, kısa dokunuş <300 ms = otomatik nişan Combat.autoAim) ve SÜPER düğmesi (şimdilik sadece animasyon), tam ekran düğmesi, dikeyde "telefonu yatay tut" uyarısı, kaydırma/yakınlaştırma/çift dokunma engeli, wakeLock. Pointer Events; coarse pointer varsa otomatik açılır, karma cihazda ilk dokunuşta. Mantık sınıfları saf: stickVector, MoveControl, AimControl. Input.getCommand dokunmatik komutu birleştirir (cmd.aiming, cmd.autoAim). Camera mesafesi ekran oranına göre (dikey ekranda 1.7 kata kadar uzak). css/hud.css dokunmatik stilleri (--u birimi), safe-area, 100dvh. G.Config artık G.Config = G.Config || {} ile korunuyor.

- AŞAMA 11 SÜPER: data.super = {name:'Dalga', damage 1500, breakDamage 3000, length 9, halfWidth 1.8, knockback 4 (mesafe), charge 4000 (gereken verilen hasar), color}. Player: superCharge/superNeed, addCharge(n), superReady(), impulse(dx,dz,hız) (itme ayrı adımda, kendi çarpışmasıyla, hız/6 mesafe, exp(-6t) sönüm; ESKİ HATA: itme kendi hız ölçümüne karışıp 3 kat büyüyordu, düzeltildi), respawn şarjı sıfırlar. Combat.collide verilen hasarı (dealt) owner.addCharge ile şarja ekler (süperin kendi hasarı şarj etmez). `Game.Abilities.create(world, combat, fx)` (js/combat/abilities.js): register(e) (anim.onEvent'e bağlar), tryUse(e,ax,az) (hazır + anim.state==='alive' + beklemede değil: şarjı tüketir, süper animasyonunu başlatır, yönü kilitler), release(e) ('superRelease' olayında: dikdörtgen alan, ilk mermi-engelleyici karoda kısalır (kırılabilirse breakDamage ile kırar ve orada biter), arada duvar olan hedef vurulmaz, hasar + itme + hasar sayısı + Effects.wave), ölen karakterin süperi iptal olur. Bot: şarjlıysa ve hedef length*0.9 içinde + görüş hattı açıksa cmd.superPressed. UI: kafa üstü bar'da mor süper şarj çubuğu (hazırsa sarı). Dokunmatik: süper düğmesi şarj halkası (conic-gradient --charge), hazırken parlar/atar; sürükle-bırak = yönlü süper, kısa dokunuş = otomatik nişan (cmd.sax/saz, cmd.superAuto). game.js: süper yönü = dokunmatik sürükleme > autoAim > fare/nişan yönü > bakılan yön.

- AŞAMA 12 ÇALI/GÖRÜŞ: `Game.Vision.canSee(gözlemci, hedef)` (js/world/vision.js): aynı takım/kendisi/çalıda değil -> görünür; çalıdaysa görünmez, AMA gözlemci REVEAL_DIST=4 birimden yakınsa ya da hedefin revealT>0 ise görünür. revealT: Combat.tryFire ve Abilities.tryUse REVEAL_TIME=1.2 sn atar (Player.update azaltır). Player: inBush, revealT, bushEvent ('enter'|'exit'|null, o karede). Mermi ve süper alan hasarı çalıdan etkilenmez (çalı mermiyi durdurmaz). Combat.autoAim ve EnemyAI.sense (+ ateş anı) görünmeyeni seçmez; hedef gizlenince bot "hunt"a geçer. Görsel (game.js): görünmeyen düşmanın root.visible=false ve bar gizli; çalıya giriş/çıkışta yaprak parçacığı (sadece görünür birimler için); yerel oyuncunun 2.6 birim yakınındaki çalılar yarıya alçalır (MapBuilder view.lowerBushes(x,z,r); sadece değişen örnekler yazılır; saf fonksiyon MapBuilder.bushLowerSet). instanced api'ye setScaled eklendi.
- BİLİNEN SINIRLAR (görsel doğrulama bekliyor): ağaçlar/duvarlar kameranın önündeyken (güneyde) karakteri örtebilir (çalı gibi alçaltma yalnızca çalıda var); çalı sallanma animasyonu yok; oyuncu çalıdayken karakter tam opak (çalı alçaldığı için görünür); çalıdaki düşmanın hasar sayısı konumunu ele verebilir.

- AŞAMA 13 SHOWDOWN: `Game.GameModes.createShowdown({fighters, world, rng, config})` (js/systems/gameModes.js, SAF mantık). Durumlar: 'countdown' (3 sn, kimse hareket/ateş edemez; game.js cmd'yi sıfırlar, botlar IDLE) -> 'playing' -> 'ended'. reset(): doğuş noktaları karıştırılıp dağıtılır (12 nokta, 10 savaşçı), herkes respawn() + merkeze bakar; oyun başlayınca invuln=0. API: update(dt), frozen(), aliveCount(), aliveList(), placeOf(e) (ölünceye kadar null), stats(e) {dead,place,kills,deathT,killer,byPoison}, zone {cx,cz,r,startR,minR,shrinking}, radiusAt(t), tickDamage(), isOutside(e,margin), timeToShrink(), result {winner,draw,ranking[{e,place,kills,deathT}],matchT}; kancalar onStart/onEliminate(e,{place,killer,byPoison})/onEnd(result).
  Kurallar: herkes herkese; ölen yeniden doğmaz; sıra = ölürken hayattaki sayısı + 1 (aynı karede ölenler aynı sırayı paylaşır); öldüren = e.lastAttacker (takeDamage kaynağı; zehirde null -> byPoison, eleme yazılmaz); kendini öldüren eleme kazanmaz; kalan <=1 -> bitiş (hepsi aynı anda ölürse draw). Tek savaşçıyla (test kurulumu) maç bitmez.
  Zehir: DEFAULTS = countdown 3, zoneDelay 30 sn sabit, shrinkTime 90 sn (R0 -> minRadius 3; R0 = harita yarı köşegeni + 2 ≈ 47), sonra collapseTime 40 sn'de 0'a çöker (ani ölüm: maç MUTLAKA biter). Dışarıdakiler her tickEvery=1 sn'de hasar alır: 500 + 20*(küçülme sn) tavan 1500 (can 3600). Merkez (0,0).
  Bot: EnemyAI.create(e, world, {skill, zone: () => mode.zone}); dairenin dışına çıkınca ya da kıyısında (r-1.5) 'zone' durumu: yarıçapın yarısındaki güvenli noktaya koşar, savaşırken ateşe devam eder; roam hedefleri güvenli dairenin içinden seçilir.
  Görsel: Effects.createZone(scene) (dışı yeşil shader sis + kenarda silindir duvar; update(cx,cz,r,timeSec)). HUD: UI.createHud(onRestart) DOM: #sd-top (kalan + zehir sayacı), #sd-msg (geri sayım/BAŞLA), #sd-warn (zehirdesin), #sd-result (elenince 'Elendin' paneli, maç bitince sıralama tablosu + Yeniden oyna düğmesi; css/hud.css). R = yeni maç (bitince ya da elenince). Elenen izleyici kamerası hayattaki ilk savaşçıyı izler, hepsi görünür; ceset 2.5 sn sonra gizlenir.
  game.js: 9 bot (PALETTES/SKILLS), serbest mod `?mode=free` (ya da G.Config.freePlay=true, testler için): 3 bot + geçici 3 sn yeniden doğma, Showdown yok. G.Game.debug = {me, world, combat, abilities, dummies, camera, scene, mode, hud, restart, free}.
  Harita: showdown1 çeyreğine bir 'P' eklendi (satır 9, sütun 3) -> 12 doğuş noktası.

- AŞAMA 14 MENÜ: `Game.Menu` (js/systems/menu.js): MODES (showdown, free hazır; gemgrab/brawlball/heist/bounty/hotzone 'Yakında' kilitli), characters() (yalnızca data.selectable===true; derive() ile türetilenler varsayılan selectable:false), statBars(data) (Can/Hız/Hasar/Menzil 0-1), sanitize(seçim) (bozuk kayıt -> showdown+tarcin), show(onPlay) DOM menü (karakter kartları, mod kartları, OYNA; Enter/Boşluk da başlatır; dokunmada touchend+click çift tetik korumalı). `Game.Storage` (js/systems/storage.js): get/set/remove, 'arena3d.' önekli localStorage, kapalıysa bellek yedeği, asla hata fırlatmaz; son seçim 'menuChoice' anahtarında. main.js: URL'de ?mode= varsa menüsüz doğrudan başlar (test/hata ayıklama), yoksa menü -> G.Game.start({mode, heroId}). game.js start(opts): opts.mode ('free'|'showdown') ve opts.heroId (selectable değilse 'tarcin'); argümansız eski davranış. Oyun içi '☰ Menü' düğmesi (UI.createMenuButton) ve sonuç panelinde 'Ana menü' düğmesi: location.assign(location.pathname) ile sayfayı menüyle yeniden açar. Botlar hâlâ 'tarcin'den türetilir. css/menu.css. Yeni karakter eklemek = characterData.js'e selectable:true kayıt.

- AŞAMA 15 HUD (js/systems/ui.js): `UI.createPlayerHud()` altta ortada can (düşükse kırmızı), mühimmat kutucukları (kısmi dolum), süper çubuğu (hazırsa sarı; telefonda gizli, süper düğmesi var); update(e) değişmeyen durumda DOM'a dokunmaz. `UI.createFeed()` sağ üstte eleme akışı: push(text, mine), en çok 4 satır, 4 sn ömür, update(dt), clear(); game.js mode.onEliminate ile bağlı ('A → B elendi' / 'B zehirden elendi'; kendi elemen/elenmen turuncu), yeni maçta temizlenir. `UI.createMinimap(world,size)` 120px canvas (telefonda 96px, CSS): sabit karo katmanı (UI.TILE_COLORS; markDirty), zehir dairesi (evenodd yeşil örtü + kenar), oyuncu (beyaz+sarı halka), yalnızca GÖRÜNEN canlı düşmanlar (çalıdakiler görünmez; ölünce hepsi), ~10 Hz; world.onBreak zincirlenip kırılan nesnede kirletilir. Saf: UI.toMini, UI.clamp01. Üst sayaç artık 'Kalan: x/10 | Eleme: n | Zehir...'. css/hud.css sonunda #pl-hud, #minimap, #feed.

- AŞAMA 16 KARAKTERLER (js/characters/characterData.js): `CharacterData.selectableIds()`. Tarçın (Maceracı, 3600 can, tek mermi 1000, menzil 9.5), **Karamel** (Yakın Dövüşçü, ölçek 1.0, 4200 can, hız 6.9, 5 saçmalı atış 540 x5 yayılım 0.5 menzil 7, süper 'Patlama' kısa/geniş itme 5), **Nane** (Tank, ölçek 1.12, 5400 can, hız 5.8, mermi 950 menzil 8 yarıçap .4 cooldown .55, süper 'Sarsıntı' 7 uzunluk 2.8 yarım genişlik), **Kiraz** (Nişancı, ölçek .94, 2800 can, hız 6.9, mermi 1500 menzil 13 hız 36 cooldown .9, süper 'Delici' 13 uzunluk 1.1 yarım genişlik). Hepsi derive('tarcin', ...) ile, selectable:true. Botlar game.js'te BASES = selectableIds() ile sırayla (k % 4) farklı karakter tabanlarından türetilir (silah/can/süper onlarınki, renk paleti botun kendi). Menü çubuk normalizasyonu: hasar/3000, menzil/14. Denge raporu: `node tests/balance-report.js [maç]` (test paketi değil; 10 savaşçılı bot maçları; 36 maçta ort. sıra Tarçın 5.40 / Karamel 5.46 / Nane 5.40 / Kiraz 5.82; galibiyet oranı Tarçın ~13%, Kiraz ~14%, Karamel ~6%, Nane ~4% -> yakın dövüş/tank botlarda biraz zayıf; gerçek oyuncuyla farklı olabilir, görsel/oynanış testi sonrası ayarla).

## 4. Dosya Yapısı
game/
  index.html, PROJECT_MEMORY.md, README.md
  css/ style.css, menu.css, hud.css
  js/ main.js, game.js, scene.js, camera.js, renderer.js, input.js
  js/procedural/ geometry.js, materials.js, characterBuilder.js, mapBuilder.js, animationBuilder.js, effectsBuilder.js
  js/characters/ player.js, characterData.js, characterAnimations.js
  js/combat/ combat.js, projectiles.js, collision.js, abilities.js
  js/world/ maps.js, environment.js, obstacles.js
  js/ai/ enemyAI.js
  js/systems/ gameModes.js, ui.js, menu.js, audio.js, storage.js
  assets/sounds/
  tests/ world-test, anim-test, player-test, combat-test, hit-test, stats-test, super-test, vision-test, ai-test, mobile-test, mock-smoke, game-smoke (serbest mod), showdown-test (mod kuralları), showdown-smoke (gerçek game.js Showdown), menu-test (menü mantığı + sahte DOM), menu-smoke (menü seçimi game.js'e aktarımı), hud-test (HUD parçaları, sahte DOM/canvas), hud-smoke (HUD'un gerçek game.js'e bağlantısı), character-test (karakter verisi/denge sınırları), balance-report (bilgi amaçlı), run-all (node tests/run-all.js)
  NOT: index.html FILES listesinde olmayan js dosyaları henüz yer tutucudur (şu an yalnızca systems/audio.js).

## 5. Aşamalar
- [x] 0: Proje klasörü ve hafıza sistemi
- [x] 1: Three.js altyapısı, renderer, kamera, ışık (kod yazıldı, sözdizimi kontrol edildi; tarayıcıda görsel test kullanıcıdan bekleniyor)
- [x] 2: Prosedürel geometri ve materyal kütüphanesi (kod yazıldı, sözdizimi kontrol edildi; tarayıcı testi kullanıcıdan bekleniyor)
- [x] 3: İlk prosedürel 3D karakter 'Tarçın' (kod yazıldı, sahte-Three smoke testi geçti; gerçek görsel test kullanıcıdan bekleniyor)
- [x] 4: Karakter animasyonları (kod yazıldı, sayısal testler geçti; gerçek görsel test kullanıcıdan bekleniyor)
- [x] 5: Prosedürel arena/harita (kod yazıldı, otomatik testler geçti; GÖRSEL/tarayıcı testi kullanıcıdan bekleniyor)
- [x] 6: Hareket ve kamera takibi (kod yazıldı, otomatik testler geçti; GÖRSEL/tarayıcı testi kullanıcıdan bekleniyor)
- [x] 7: Nişan ve saldırı sistemi (kod yazıldı, otomatik testler geçti; GÖRSEL/tarayıcı testi kullanıcıdan bekleniyor)
- [x] 8: Mermi, çarpışma, hasar (kod yazıldı, otomatik testler geçti; GÖRSEL/tarayıcı testi kullanıcıdan bekleniyor)
- [x] 9: Can ve mühimmat (kod yazıldı, otomatik testler geçti; GÖRSEL/tarayıcı testi kullanıcıdan bekleniyor)
- [x] 10: Bot yapay zekâsı (kod yazıldı, otomatik testler geçti; GÖRSEL test bekleniyor)
- [x] 11: Süper yetenekler (kod yazıldı, otomatik testler geçti; GÖRSEL test bekleniyor)
- [x] 12: Çalı, duvar, harita etkileşimleri (kod yazıldı, otomatik testler geçti; GÖRSEL test bekleniyor)
- [x] 13: İlk oyun modu (Showdown) (kod yazıldı, otomatik testler geçti; GÖRSEL test bekleniyor)
- [x] 14: Ana menü ve karakter seçimi (kod yazıldı, otomatik testler geçti; GÖRSEL test bekleniyor)
- [x] 15: HUD (kod yazıldı, otomatik testler geçti; GÖRSEL test bekleniyor)
- [~] 16: Yeni karakterler (KISMEN: 3 yeni karakter VERİ olarak eklendi, aynı prosedürel model + farklı renk/ölçek/silah/süper; YENİ MODEL ya da YENİ ANİMASYON YAPILMADI; GÖRSEL test bekleniyor)
- [ ] 17: Diğer modlar (Gem Grab, Brawl Ball, Heist, Bounty, Hot Zone)
- [ ] 18: Ses ve görsel efektler
- [ ] 19: Kayıt ve ilerleme
- [ ] 20: Optimizasyon ve genel testler
- [ ] 21: İlk tam oynanabilir sürüm

## 6. Çalışma Kuralları
- Her seferinde tek ana özellik; her aşamayı test et; çalışan özellikleri bozma; dosyaları gereksiz baştan yazma.
- Test edilmemiş özelliği tamamlandı gösterme; eksikleri saklama.
- Kod açıklamaları kısa; sonraki aşamadan önce kısa rapor; sonra kullanıcıdan onay bekle.
- Her aşama sonunda bu dosyayı güncelle.

## 7. Context Yönetimi
Model context sınırı 32.768 token. Hedefler: %50'de hafızayı kontrol et, %60'ta görev sonunda özetle, %75'te yeni büyük göreve başlama.
Not: Bu sohbet ortamında /compact komutu ve otomatik özetleme DESTEKLENMİYOR (doğrulandı: araç yok). Context yüzdesi tam ölçülemez; yaklaşık tahmin edilir. Çözüm: bu dosya + yeni sohbette devam.

## 8. Son Çalışma Noktası
AŞAMA 14 (ana menü + karakter seçimi + Storage), AŞAMA 15 (HUD: oyuncu paneli, eleme akışı, mini harita) ve AŞAMA 16'nın veri kısmı (Karamel/Nane/Kiraz + çeşitli botlar) yazıldı. `node tests/run-all.js` 20 paket yeşil. HİÇBİR AŞAMA TARAYICIDA/TELEFONDA GÖRSEL OLARAK DOĞRULANMADI (sandbox'ta Three.js ve internet yok; sahte THREE/DOM ile mantık sınandı). Yeni karakterler için yeni 3D model/animasyon yok (aynı model, renk/ölçek farkı).

## 9. Hatalar
- (DÜZELTİLDİ) tests/game-smoke.js 78. satırda `tt.ai = ...` ataması önceki satır yorumunun içinde kalıp hiç çalışmıyordu; ayrı satıra alındı.
- Kod incelemesi: kullanılan tüm THREE API'leri r152'de mevcut (CapsuleGeometry, SRGBColorSpace, outputColorSpace, DataTexture+RedFormat vb.). Görsel hata bilinmiyor ama doğrulanmadı.
- Gözlem (ayar, hata değil): botlar sahte-THREE testlerinde 9 elemeyi 26-49 sn'de bitiriyor (zehir 30. sn'de başlıyor); gerçek oynanışta çok hızlı hissederse zoneDelay'i uzat / bot skill'ini ya da hasarı düşür (DEFAULTS ve SKILLS).

## 10. Test Sonuçları
AŞAMA 13: showdown-test (45): doğuş/geri sayım, zehir dairesi (doğrusal küçülme, çöküş, hasar artışı), sıralama, eleme sayısı, aynı kare ölümü, berabere, reset, sadece zehirle ve ani ölümle maç bitişi. showdown-smoke (28): gerçek game.js Showdown modunda tam maç (10 savaşçı, gerçek AI), geri sayımda donma, R ile yeni maç, silahsız botlarla zehirden kaçış (%1 dışarıda), K ile elenme/izleme/sonuç paneli. Eski aşamaların sonuçları için run-all çıktısına bak. GÖRSEL TEST YOK: zehir shader'ı, HUD yerleşimi, sonuç paneli, kamera izleme görünümü doğrulanmadı.
(Eski aşama notları) AŞAMA 4: anim-test 24/24; AŞAMA 3-1: sahte-Three smoke ve sözdizimi testleri geçti, görsel doğrulama yok.

## 11. Sonraki Görev
1) Kullanıcıdan tarayıcı/telefon test sonucunu al (görsel test hâlâ hiç yapılmadı). Kontrol listesi: menü açılıyor mu, kartlar/OYNA düzgün mü (telefonda yatay), karakter seçimi + Serbest/Showdown, oyun içi alt can paneli, mini harita (zehir dairesi, düşman noktaları), eleme akışı, '☰ Menü' ve 'Ana menü' düğmeleri, 4 karakterin görünümü (renk/ölçek ayırt ediliyor mu), Karamel saçma yayılımı, Kiraz uzun menzil, FPS. Önceki listedeki öğeler (zehir sisi, çalı alçalması, ağaç/duvar örtmesi).
2) Bildirilen görsel hataları düzelt. Sonra AŞAMA 16'nın kalanı (karakterlere özgü model parçaları: farklı şapka/silah şekli, yeni animasyon klipleri), sonra AŞAMA 17 diğer modlar (Gem Grab, Brawl Ball, Heist, Bounty, Hot Zone: menüde 'Yakında' kilitli; MODES'ta ready:true yapılınca açılır), 18 ses/efekt, 19 kayıt (Storage hazır), 20 optimizasyon, 21 ilk tam sürüm.
Test kuralı: yeni özellik = yeni test paketi + `node tests/run-all.js` yeşil; rastgeleli testlerde tohum; zamanlamaya bağlı varsayımlardan kaçın; testlerde canlı bot yapay zekâsı sonucu belirsiz kılar -> gerekirse ai'yı sustur.
