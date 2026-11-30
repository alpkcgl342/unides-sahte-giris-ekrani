# Modül 1: Sahte Giriş Ekranı (Clone Phishing)

> **İGÜ Genç Yazılımcılar Kulübü • ÜNİDES Projesi** — “Güvenli Dijital Gelecek: Gençler İçin Siber Güvenlik ve Yapay Zekâ Okuryazarlığı Atölyesi” 2. hafta uygulamalı atölye (8–12 Şubat 2027) için eğitim simülasyonu.

⚠️ **Bu bir eğitim simülasyonudur.** Hiçbir gerçek kurumu taklit etmez, hiçbir veri toplamaz veya kaydetmez.

| | |
|---|---|
| **Tür** | Web Arayüz Simülasyonu |
| **Süre** | 5–7 dakika |
| **Zorluk** | Orta |
| **Hedeflenen kazanım** | Typosquatting (harf oyunuyla alan adı taklidi), sahte HTTPS kilidi yanılgısı ve kimlik avı formlarını tanıma. |
| **Sorumlu** | _(doldurulacak)_ |
| **Son teslim** | 15 Ocak 2027 |

Detaylı görev tanımı: [docs/gorev-tanimi.pdf](docs/gorev-tanimi.pdf)

## Amaç
Katılımcının, gerçeğine çok benzeyen sahte bir giriş sayfasını yalnızca görünüşe bakarak değil; adres çubuğu, sertifika ikonu ve sayfadaki baskı dili gibi ipuçlarından tanıyabilmesi hedeflenir.

Modülün vermesi gereken ana mesaj: “Kilit ikonu ve tanıdık tasarım, sitenin güvenilir olduğu anlamına gelmez. Önce alan adına bak.”

## Kullanıcı akışı (3 adım)
1. **Senaryo Ekranı:** Sahte giriş sayfası, sanal adres çubuğuyla birlikte tam ekran gösterilir.
2. **Karar / Etkileşim:** Kullanıcı önce “Güvenli” veya “Oltalama” seçimini yapar, ardından sayfa üzerinde şüpheli bulduğu 3 alana dokunarak işaretler. Kullanıcı formu doldurup “Giriş Yap”a basarsa veri anında silinir ve “Oltaya geldin” ekranı açılır.
3. **Anında Geri Bildirim:** Doğru işaretlenen alanlar yeşil, kaçırılanlar kırmızı gösterilir; her birinin altında kısa açıklama ve “Ne yapmalıydın?” bölümü yer alır.

## Tuzak noktaları
| Tuzak | Nasıl fark edilir? |
|---|---|
| Adres çubuğu (URL) | Alan adı kurumun resmi adresi değil, araya kelime eklenmiş (obs-giris-dogrulama.com). Alan adının uzantısına (.edu.tr) ve sondan bir önceki kısmına bakılmalı; tire ve fazladan kelimeler şüphelidir. |
| Sertifika / kilit ikonu | Kilit yalnızca bağlantının şifreli olduğunu gösterir, sitenin kime ait olduğunu değil. Saldırganlar da ücretsiz HTTPS sertifikası alabilir: kilit ≠ güven. |
| Aciliyet uyarısı | “24 saat içinde hesabınız kapanacak” gibi baskı cümleleri panik yaratıp düşünmeden işlem yaptırmak içindir. Kurumlar şifre doğrulamasını link üzerinden acil olarak istemez. |
| (Bonus) Fazla bilgi isteyen form | Normal giriş sayfası yalnızca kullanıcı adı ve şifre ister. Aynı anda T.C. kimlik no, telefon veya kart bilgisi isteyen form şüphelidir. |

## Teknoloji
- **HTML + CSS + JavaScript**

## Klasör yapısı
```
index.html
css/style.css
js/script.js
assets/        → görseller, ses dosyaları, logolar
docs/          → görev tanımı PDF
```

## KVKK kuralları (zorunlu)
- ❌ Hiçbir veri bir yere gönderilmez veya kaydedilmez (isim, numara, e-posta, şifre, IP…).
- ❌ Harici bağlantı yok: analitik, Google Fonts, CDN.
- ❌ Gerçek kurum/banka/marka logosu veya tasarımı kopyalanmaz; kurgusal isimler kullanılır.
- ❌ Gerçek tarayıcı izinleri (konum, kamera, rehber) istenmez.
- ✅ Her ekranın altında: “Bu ekran İGÜ Genç Yazılımcılar Kulübü ÜNİDES Projesi kapsamında eğitim simülasyonu amacıyla hazırlanmıştır. Hiçbir veriniz kaydedilmemektedir.”
- ✅ Teslimden önce DevTools → **Network** sekmesinde dışarı giden istek olmadığı kontrol edilir.

## Kontrol noktaları
| Tarih | Beklenen |
|---|---|
| 7 Aralık 2026 | Geliştirmeye başlama |
| 18 Aralık 2026 | 1. kontrol: 3 adımlı akış çalışıyor |
| 8 Ocak 2027 | 2. kontrol: içerik ve tasarım tamam |
| 15 Ocak 2027 | Son teslim + KVKK denetimi |
| 29 Ocak 2027 | 100 telefonla saha testi |

## Teslim kriterleri
- [ ] 3 adımlı akış uçtan uca çalışıyor
- [ ] Tüm tuzak noktaları geri bildirim ekranında doğru gösteriliyor
- [ ] Android + iOS telefonda ve 1 dizüstünde test edildi
- [ ] Network sekmesinde dışarı giden istek yok (ekran görüntüsü)
- [ ] KVKK alt bilgisi tüm ekranlarda görünüyor
