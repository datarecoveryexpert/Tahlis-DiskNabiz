# Tahlis™ DiskNabız

**Disk sağlığınızın nabzını tutar.** Sabit disk ve SSD'lerinizin S.M.A.R.T.
verilerini okuyup, teknik tablolar yerine **düz Türkçe** bir risk raporu sunan
ücretsiz Windows uygulaması. **Yalnızca teşhis yapar** (diske hiçbir şey
yazmaz) ve **telemetri toplamaz.**

## ⬇️ İndir

### **[➡️ DiskNabız'ı İndir (Windows 10/11, 64-bit)](https://github.com/datarecoveryexpert/Tahlis-DiskNabiz/releases/latest/download/DiskNabiz-Setup.exe)**

Son sürüm: **1.0.1** (23 Aralık 2026). Ücretsizdir; kayıt ya da lisans anahtarı
istemez. Tüm sürümler [Releases](https://github.com/datarecoveryexpert/Tahlis-DiskNabiz/releases) sayfasındadır.

> Bu depo yalnızca **kurulum dosyalarını** barındırır. Uygulama kaynak kodu
> özeldir ve burada yer almaz.

## 📢 1.0.1 güncellemesi yayında

1.0.0 kullanıyorsanız güncellemenizi öneririz: bazı disklerde yanlış "KRİTİK"
uyarısı veren ya da sorunu gizleyen hatalar giderildi.

- **Herkese ücretsiz:** lisans anahtarı ve etkinleştirme kaldırıldı.
- **Yeni Genel Bakış:** sıcaklık, çalışma süresi, yıpranma ve yazılan veri tek
  ekranda; 90 günlük sağlık grafiği ve ipuçlarıyla.
- **Disk Adam:** diskinizin durumunu yüzünden okuyabileceğiniz maskot.
- **Daha doğru sonuç:** S.M.A.R.T. değerleri artık diskin markasına göre
  yorumlanıyor. Okunamayan disk "iyi" değil, "OKUNAMADI" görünüyor.
- **Her açılışta izin sorusu yok:** yönetici izni kurulumda bir kez alınır.
- **SMS bildirimi kaldırıldı.** E-posta uyarıları sürüyor.

**Nasıl güncellenir?** Yeni kurulum dosyasını indirip çalıştırın; eskisini
kaldırmanız gerekmez, ayarlarınız ve disk geçmişiniz korunur.

Tüm değişiklikler: [1.0.1 sürüm notları](https://github.com/datarecoveryexpert/Tahlis-DiskNabiz/releases/tag/v1.0.1)

## 📸 Ekran Görüntüleri

Görüntüler demo modundandır; diskler örnektir.

### Genel Bakış: diskiniz iyi mi, kötü mü?
Yüzde sağlık skoru ve beş durum etiketi: ÇOK İYİ, İYİ, DİKKAT, RİSKLİ, KRİTİK.

![Sağlıklı diskte Genel Bakış](screenshots/genel-bakis.png)

### Sorun çıkarsa: ne olduğu ve ne yapmanız gerektiği

![Kritik diskte Genel Bakış](screenshots/kritik-disk.png)

### Disklerim: ham S.M.A.R.T. verisi, Türkçe açıklamalı
Merak edenler için ham değerler; Türkçe adlarla ve her satırda "ne anlama
geliyor?" açıklamasıyla.

![Disklerim](screenshots/disklerim.png)

### Ayarlar: e-posta uyarıları
Disk sağlığı kötüleşince kendi e-posta hesabınızdan (SMTP) uyarı alın.
Parolanız Windows DPAPI ile şifreli saklanır.

![Ayarlar](screenshots/ayarlar.png)

## ✨ Öne çıkanlar

- **Düz Türkçe risk raporu** ve yüzde sağlık skoru
- **Geçmiş takibi:** değerlerin zamanla nasıl değiştiğine de bakar
- **Desteklenen diskler:** SATA HDD/SSD, NVMe ve S.M.A.R.T. verisini ileten USB
  harici diskler
- **31 disk markasını tanır**
- **Sessiz arka plan izleme:** sistem tepsisinde çalışır, durum kötüleşince
  bildirim gösterir
- **Rapor:** panoya kopyalayın ya da HTML dosyası olarak kaydedin

## ⚠️ İlk açılışta bir uyarı görebilirsiniz

Kurulum dosyası henüz dijital olarak imzalı olmadığı için Windows ilk
çalıştırmada **"Windows bilgisayarınızı korudu"** uyarısını gösterebilir.
Dosyayı bu sayfadan indirdiyseniz: **Daha fazla bilgi → Yine de çalıştır.**
Dosyanın değişmediğini doğrulamak isterseniz SHA-256 özeti sürüm notlarındadır.

![İlk açılış uyarısı](screenshots/ilk-acilis-uyarisi.png)

## 🔒 Gizlilik

- **Telemetri yok:** disk seri numaraları ve S.M.A.R.T. değerleri bize ya da
  başka bir sunucuya gönderilmez. Tek istisna, siz açarsanız kendi e-posta
  hesabınızdan seçtiğiniz alıcıya giden uyarılardır.
- **Yalnızca okuma:** uygulama diskinize yazma ya da onarım işlemi yapmaz.

## 💬 Geri bildirim

Hata ve önerileriniz için [issue açabilirsiniz](https://github.com/datarecoveryexpert/Tahlis-DiskNabiz/issues).
Paylaştığınız ekran görüntüsünde disk seri numarasını kapatmanızı öneririz.

## İletişim

Web: <https://tahlis.com.tr> · GOLD DATA Teknoloji
Detaylı Bilgi: https://www.goldverikurtarma.com/disk-nabiz

S.M.A.R.T. okuma için [smartmontools](https://www.smartmontools.org/) 7.5
(GPL-2.0-or-later) kullanılır.

© 2026 GOLD DATA Teknoloji — Tüm hakları saklıdır.
