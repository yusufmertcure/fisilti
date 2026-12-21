# Fısıltı — anonim mesaj linki

NGL tarzı, yılbaşı temalı bir site: herkes en fazla **3 link** açabilir, her link ayrı bir gelen kutusudur. Linke girenler **anonim** mesaj bırakır, mesajları sadece link sahibi okur.

**Kullanım:** Giriş yap → "Gelen kutuların" ekranında **+** ile link aç → kutunun sağ üstündeki **…** menüsünden linki kopyala / aç / sil → kutuya tıklayıp mesajları oku (her mesajın da kendi **…** menüsü var).

- Ön yüz: `public/index.html` (HTML + CSS + JavaScript, kurulum gerektirmez) ve `public/img` görselleri
- Arka uç: **Firebase** (Google girişi + Firestore veritabanı) — ücretsiz Spark planı yeter
- Güvenlik: `firestore.rules` (kim neyi okuyup yazabilir, sunucu tarafında kontrol edilir)

## Dosyalar

```
fisilti/
├── public/index.html   ← sitenin kendisi
├── public/img/         ← ayı görselleri
├── firestore.rules     ← veritabanı güvenlik kuralları
├── firebase.json       ← Firebase Hosting ayarı
└── README.md
```

## Arayüz

- Sol üstteki **3 çizgi** menüyü açar: hesap bilgisi (Google adı, e-postası, fotoğrafı), Gelen kutularım, Yeni link oluştur, linklerin, Nasıl çalışır?, Çıkış yap.
- Sağ üstteki sürgülü anahtar **aydınlık** (beyaz + yumuşak sarı) ve **karanlık** (yeşil + kırmızı) mod arasında geçer; seçim tarayıcıda hatırlanır.

> `firebaseConfig` boş bırakılırsa site, sadece tasarımı denemek için tarayıcı içinde çalışan bir önizleme veritabanı kullanır. Gerçek Google girişi için aşağıdaki adımları izle.

## Google ile giriş hakkında

- Giriş Firebase Authentication üzerinden yapılır; şifre siteye hiç gelmez, Google halleder.
- **Dosyayı çift tıklayıp (`file://`) açınca Google girişi çalışmaz.** Denemek için siteyi yayınla ya da proje klasöründe `npx serve public` / `firebase serve` ile `localhost`'tan aç (28 Nisan 2025'ten sonra açılan projelerde `localhost` izinli gelmez: aşağıdaki Authorized domains listesine `localhost`'u da ekle).
- Kendi alan adını (ör. `siten.tech`) **Authentication → Settings → Authorized domains** listesine eklemeyi unutma.
- Açılır pencere engellenirse site izin vermeni ister. Google, Instagram gibi uygulama içi tarayıcılarda girişe izin vermez; link açmak için Safari/Chrome gerekir. Mesaj bırakmak için giriş gerekmediğinden ziyaretçiler etkilenmez.

## 1) Firebase projesini oluştur

1. https://console.firebase.google.com → **Proje ekle** (Google Analytics gerekmez).
2. Sol menü **Build → Authentication → Get started → Sign-in method → Google**'ı etkinleştir.
3. Sol menü **Build → Firestore Database → Create database** → bölge olarak `eur3` (Avrupa) seç → **production mode**.
4. Proje ayarları (⚙️) → **Genel** → aşağıda **Uygulamalarınız → Web (`</>`)** → bir isim ver → çıkan `firebaseConfig` nesnesini kopyala.

## 2) Ayarları koda yapıştır

`public/index.html` içinde şu bloğu bul ve kendi değerlerinle doldur:

```js
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
```

> Bu değerler gizli değildir, tarayıcıda görünmeleri normaldir. Güvenliği `firestore.rules` sağlar.

## 3) Güvenlik kurallarını yükle

Firestore → **Rules** sekmesi → `firestore.rules` dosyasının içeriğini yapıştır → **Publish**.
(Ya da aşağıdaki CLI ile `firebase deploy` bunu otomatik yapar.)

Kurallar şunu garanti eder:
- Herkes giriş yapmadan mesaj bırakabilir, ama sadece `text` (1–500 karakter) ve sunucu saati kaydedilir — yazanın kimliği saklanmaz.
- Mesajları **sadece link sahibi** okuyabilir ve silebilir.
- Her Google hesabının 3 "slotu" var (`slots/{uid}_0..2`); 4. link sunucu tarafından reddedilir. Biri silinince slot boşalır, yeni link açılabilir.
- Silinen bir link kapanır (`active: false`) ve içindeki mesajlar silinir. O kullanıcı adı bir daha alınamaz; böylece kimse eski bir ismi alıp başkasının mesajlarına erişemez.

## 4) Yayınla

**Seçenek A — Firebase Hosting (önerilen):**

```bash
npm install -g firebase-tools
firebase login
cd fisilti
firebase use --add          # projeni seç
firebase deploy             # hem siteyi hem kuralları yükler
```

Site `https://PROJE-ADIN.web.app` adresinde yayına girer. Bu alan adı Google girişi için zaten yetkilidir.

**Seçenek B — GitHub Pages / Netlify / Vercel:** `public` klasörünün **tamamını** (`index.html` + `img`) yükle, sonra Firebase → Authentication → **Settings → Authorized domains**'e sitenin alan adını ekle (yoksa Google girişi çalışmaz).

## Linkler nasıl görünür?

`https://siten.web.app/#u-kullaniciadi`
Kullanıcı adı: 3–20 karakter, küçük harf, rakam ve tire. Türkçe harfler otomatik çevrilir (ş→s, ı→i …).

## Bilinen sınırlar ve sonraki adımlar

- **Spam:** Sayfa iki mesaj arasında 15 sn bekletir ama bu tarayıcı tarafında; kararlı biri aşabilir. Ciddi kullanımda Firebase **App Check** (reCAPTCHA) aç.
- **Küfür/hakaret filtresi** yok. Anonim mesaj siteleri zorbalığa açık olabilir: en azından bir kelime filtresi ve "şikâyet et" düğmesi eklemeyi düşün.
- **Bildirim** yok: yeni mesaj gelince e-posta/push istersen Cloud Functions gerekir (Blaze planı).
- Bir kutu açılınca son 200 mesaj gösterilir.
- Bir hesabın linkleri aynı `uid` ile herkese açık profilde durur: teknik bilgisi olan biri iki linkin aynı kişiye ait olduğunu anlayabilir (kim olduğunu değil). Mesaj yazanlar etkilenmez.

## Kodun yapısı (index.html içindeki script)

1. `firebaseConfig` — ayarlar
2. `previewBackend()` — localStorage ile sahte veritabanı
3. `firebaseBackend()` — aynı fonksiyonların gerçek Firebase sürümü
4. Uygulama — sayfalar adres çubuğundaki `#` kısmına göre açılır:
   - `#u-isim` → mesaj gönderme sayfası (herkese açık)
   - `#kutu-isim` → o linkin mesajları (sadece sahibi)
   - boş → giriş ekranı ya da "Gelen kutuların" (kutular + "+" düğmesi)

Link sayısını değiştirmek istersen: koddaki `MAX` sabitini, `createLink` içindeki `[0, 1, 2]` dizisini ve kurallardaki `slot <= 2` satırını birlikte güncelle.

İki arka uç aynı fonksiyonları (`getProfile`, `sendMessage`, `watchMessages` …) sunduğu için arayüz kodu hangisinin çalıştığını bilmez. İleride Supabase'e ya da kendi Node.js sunucuna geçmek istersen sadece 3. bölümü yeniden yazman yeter.
