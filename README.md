# Halı Saha Rezervasyon Uygulaması

Boş halı sahaları listeleyen ve uygun saate rezervasyon yapmayı sağlayan mobil uygulama. Arayüzü **Flutter**, sunucusu **Node.js + Express** ile yazıldı.

## Özellikler

- E-posta, kullanıcı adı veya telefonla giriş
- Konum, fiyat, kapasite ve haftalık uygunluk bilgisiyle saha listesi
- Gün ve saat seçerek rezervasyon
- "Rezervasyonlarım" ekranı ve profil düzenleme

## Çalıştırma

Sunucu:

```bash
cd halisaha_project/halisaha_backend
npm install
node server.js
```

Uygulama (Android emülatörü sunucuya `10.0.2.2:3000` üzerinden bağlanır):

```bash
cd halisaha_project/halisaha
flutter pub get
flutter run
```

## Not

Bu bir öğrenme projesidir. Veriler JSON dosyalarında tutulur ve şifreler hash'lenmez, bu yüzden gerçek kullanıcı bilgisiyle kullanılmamalıdır. Repodaki kullanıcı ve rezervasyon dosyaları boştur, kayıt oldukça dolar.
