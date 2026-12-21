# Fısıltı

Anonim mesaj linki sitesi. Google ile giriş yapan kişi en fazla 3 link açar, linke girenler giriş yapmadan ona anonim mesaj bırakır.

**Canlı site:** https://yusufmertcure.github.io/fisilti/

## Özellikler

- Her linkin kendi sorusu ve gelen kutusu var, mesajlar sayfa yenilenmeden düşer.
- Mesaj, link ve hesap site üzerinden silinebilir.
- Şikâyet ve öneri formu, gizlilik metni.
- Aydınlık ve karanlık mod, telefona uyan tasarım.

## Nasıl çalışıyor?

- **Ön yüz:** `index.html` (HTML, CSS, JavaScript). Derleme adımı yok, GitHub Pages'te yayınlanıyor.
- **Giriş:** Firebase Authentication (Google).
- **Veritabanı:** Cloud Firestore.
- **Güvenlik:** `firestore.rules`. Kurallar Google'ın sunucusunda çalışır, tarayıcıda kodu değiştirmek bu sınırları aşmaz.

`index.html` içindeki `firebaseConfig` gizli bir bilgi değildir; veriyi güvenlik kuralları korur.

## Dosyalar

| Dosya | Görevi |
| --- | --- |
| `index.html` | Sitenin kendisi |
| `img/` | Ayı çizimleri |
| `firestore.rules` | Firestore güvenlik kuralları |

## Veritabanı

| Koleksiyon | İçeriği |
| --- | --- |
| `usernames/{isim}` | Link: sahibi, sorusu, açık olup olmadığı |
| `usernames/{isim}/messages` | Gelen mesajlar: yalnızca metin ve zaman |
| `slots/{hesap}_{0,1,2}` | Kişi başı 3 link hakkı |
| `feedback` | Şikâyet ve öneriler |

## Gizlilik

Mesaj yazanın adı, hesabı ya da e-postası kaydedilmez. Mesajları linkin sahibi görür, diğer kullanıcılar göremez. Veritabanını yöneten kişi teknik olarak erişebilir. Ayrıntılar sitedeki Gizlilik bölümünde.

## Bilinen sınırlar

- İki mesaj arasındaki 15 saniyelik bekleme tarayıcıda çalışır, tam bir spam koruması değildir.
- Küfür filtresi ve yeni mesaj bildirimi yok.
- Bir hesabın linkleri aynı hesap numarasını taşır; teknik bilgisi olan biri iki linkin aynı kişiye ait olduğunu anlayabilir, kim olduğunu göremez.
