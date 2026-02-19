# Sudoku Çözdür 🧩

Sudoku fotoğrafı yükleyerek otomatik tanıma ve çözme uygulaması.

## Özellikler

- 📷 Sudoku görselini yükle (drag & drop destekli)
- 🔍 Tesseract.js OCR ile hücrelerdeki sayıları otomatik tanı
- ✏️ Tanınan sayıları düzenle veya elle giriş yap
- 🧠 Backtracking algoritması ile çöz
- 📱 Mobil uyumlu tasarım

## Kurulum & Çalıştırma

### Lokal Çalıştırma

`public/index.html` dosyasını tarayıcıda açmanız yeterlidir.

### Firebase ile Deploy

1. Firebase CLI'ı yükleyin:

   ```bash
   npm install -g firebase-tools
   ```

2. Firebase'e giriş yapın:

   ```bash
   firebase login
   ```

3. Firebase projenizi bağlayın:

   ```bash
   firebase use --add
   ```

   (Firebase Console'dan oluşturduğunuz proje ID'sini seçin)

4. Deploy edin:
   ```bash
   firebase deploy
   ```

## Kullanım

1. Sudoku bulmacasının net bir fotoğrafını çekin
2. Görseli uygulamaya sürükleyin veya dosya seçin
3. "Görseli Analiz Et" butonuna tıklayın
4. OCR sonucunu kontrol edin, gerekirse düzeltin
5. "Çöz!" butonuna tıklayın

## Teknolojiler

- **Tesseract.js** - Tarayıcıda çalışan OCR motoru
- **Canvas API** - Görsel ön işleme (grayscale, threshold)
- **Backtracking** - Sudoku çözme algoritması
- **Firebase Hosting** - Deployment
