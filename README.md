# Ali Doğukan Doğu – Profil ve Projeler

Yozgat Bozok Üniversitesi Bilgisayar Mühendisliği 3. sınıf öğrencisiyim. Aksaray Üniversitesi Bilgisayar Programcılığı ön lisans mezunuyum ve 3 yıl bilgisayar sektöründe çalıştım. Bu sayfada üzerinde çalıştığım projelerin kısa özetleri var.

## Eğitim
- **Yozgat Bozok Üniversitesi, Bilgisayar Mühendisliği:** 3. sınıf, devam ediyor
- **Şırnak Üniversitesi, Bilgisayar Mühendisliği:** 1. sınıf (yatay geçişle Yozgat'a geçtim)
- **ODTÜ Kuzey Kıbrıs Kampüsü, Bilgisayar Mühendisliği:** DGS ile giriş, İngilizce hazırlık yılı
- **Düzce Üniversitesi:** iki aylık yaz okulu
- **Aksaray Üniversitesi, Bilgisayar Programcılığı:** ön lisans, mezun
- **Lise:** bir yıl Güzel Sanatlar Lisesi'nin resim bölümünde okudum; liseyi zamanında bitirdim

## Projeler

### MESA – Borsa İstanbul için Al/Sat/Bekle karar destek sistemi
Yazılım Analizi ve Tasarımı dersi için 4 kişilik ekiple geliştirdiğimiz projenin fikir sahibi ve ekip lideriyim.
- 26 aday değişkenin her biri sinyale girmeden önce 7 istatistiksel testten geçer (bilgi katsayısı, FDR düzeltmeli permütasyon, istikrar, rejim, walk-forward katkı vb.). Kanıt yoksa sistem sinyal vermez.
- 20 BIST hissesi ve 8 piyasa serisi, 2014–2026 günlük veri; ayrı tutulan bir yıllık test dönemi.
- Python, SQLite, Typer komut satırı, Streamlit arayüzü, 81 otomatik test, ruff ve iki GitHub Actions iş akışı (her push'ta test, her iş günü veri ve sinyal hattı).
- Benim payım: sistem mimarisi, karar ve sinyal motoru, yayın hattı, ekip pull request'lerinin entegrasyonu.
- MESA yatırım tavsiyesi vermez; eğitim amaçlı bir araçtır.

### Akıllı Tahliye Koridoru
Kavşaktaki mikrofonlarla ambulans, itfaiye ve polis sirenini tanıyıp o girişte tahliye koridoru açan düşük maliyetli bir sistem.
- UrbanSound8K verisi, FFT ve MFCC özellikleri, Random Forest sınıflandırıcı.
- Sonuçlar SQLite'a yazılır; FastAPI ve Leaflet ile şehir haritasında canlı gösterilir.

### AI-Merkez – çok modelli yapay zekâ çalışma ortamı
Yerel bir dil modeliyle (Qwen, LM Studio) bulut modellerini tek yerden kullanmak için kurduğum kişisel sistem.
- Bir klasöre bırakılan dosyayı düzenli aralıklarla işleyip en uygun modele yönlendiren arka plan izleyicisi.
- Modelleri tek tek, yan yana, zincir halinde ya da "konsey" olarak çalıştıran tarayıcı tabanlı editör.
- Onlarca aracı tek bir MCP sunucusunun arkasında toplayan, her çağrıyı numaralayıp kaydeden "kapı" katmanı.
- Kişisel veri içeren dosyaları yalnızca yerel modele gönderen gizlilik kuralı ve yalıtılmış bir Linux (WSL) deneme alanı.
- Python.

### Dağıtık yerel dil modeli kümesi
AI-Merkez'in parçası olarak üç bilgisayarı tek bir ağda birleştirdim.
- llama.cpp RPC ile 35B parametreli bir modeli iki makineye bölerek çalıştırma.
- 9B ve 35B modeller için hız ve doğruluk ölçümleri.
- Uzun işleri yalıtılmış bir kapsayıcıda (podman) arka planda çalıştırma.

### Ortak AI Hafıza Paketi
ChatGPT, Claude, Gemini ve DeepSeek sohbetlerini tek bir yerel arayüzde birleştiren Docker Compose kurulumu.
- LibreChat, MongoDB ve Qdrant vektör veritabanı; MCP ile ortak hafıza.
- Sohbetleri Obsidian notlarına aktaran Python betiği.

### Full-stack saat uygulaması (Web Programlama dersi)
Kullanıcıya özel saat, kronometre ve zamanlayıcı.
- Frontend Netlify'da; Node.js ve Express ile REST API Render'da; PostgreSQL (Supabase) veritabanı.
- Depo: [web-programlama-projem](https://github.com/AliDogukanDogu/web-programlama-projem)

### Ders çalışma planlayıcı
Ders ekleyip haftalık tekrar, konu çalışması ve soru çözümü görevleri üreten küçük bir Node.js/Express uygulaması.

### Waypoint Live Trophies (fork)
theHunter: Call of the Wild için açık kaynak (MIT) bir harita aracının fork'u.
- Oyun belleğini salt okunur tarayarak madalyalı hayvanları ve oyuncunun konumunu haritada canlı gösteren katman.
- Python arka uç, sade JavaScript arayüzü, PyInstaller ile Windows paketi.

### Ders çalışmaları
- Nesneye Dayalı Programlama (C#, .NET 10): haftalık uygulamalar ve "Kampüs Kafeteryası" ödevi.
- Elektronik ve Arduino: sensörler ve bileşenlerle kişisel donanım denemeleri.

## Üzerinde çalıştığım konular
- Araç kullanan yapay zekâ ajanları: yerel ve hibrit mimarilerin karşılaştırılması.
- Yerel dil modelleri: hız, bağlam ve sıkıştırma (GGUF) ölçümleri.
- MCP sunucuları ve araç güvenliği (onay gerektiren ve gerektirmeyen araçlar).
- Nicel finans ve istatistik: bilgi katsayısı, yanlış keşif oranı, walk-forward geri test.
- Oyun belleği ve kayıt dosyası formatlarını çözümleme.
- Elektronik: diyotlar ve op-amp'ler.
- Figma ve React ile web arayüzü tasarımı.
- Ses işleme ve makine öğrenmesi: FFT, MFCC, ses sınıflandırma.
- Android'de gerçek zamanlı insan sesini öne çıkaran uygulama fikri.

## İlgi alanları
- **Sanat:** lisede bir yıl Güzel Sanatlar Lisesi'nin resim bölümünde okudum, sanata ilgim sürüyor.

## İletişim
- Web: alidogukandogu.com
