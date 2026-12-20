# AltayX

Windows 11 için koyu cam görünümlü bir masaüstü: Dock, menü çubuğu, başlatıcı, pencere öğeleri ve daha fazlası, normal Windows'unuzun üzerinde.

**Yalnızca Windows 11.** Windows 10 desteklenmez.

**Sonsuza kadar ücretsiz. Reklam yok. Hesap yok. Telemetri yok.**

[**AltayX-Setup.exe'yi indir**](https://github.com/berkaihub/AltayX/raw/main/AltayX-Setup.exe) · [English](README.md) · [Deutsch](README.de.md)

![AltayX masaüstü](screenshots/hero.png)

> [!WARNING]
> **Kullanım sorumluluğu size aittir.** AltayX erken bir sürümdür. Masaüstünüzün görünümünü ve davranışını değiştirir (örneğin görev çubuğunu gizleyebilir). Sisteminizden ve verilerinizden siz sorumlusunuz. Denemeden önce yedek alın. Hiçbir garanti ve destek taahhüdü yoktur. Kurmadan önce lütfen [Acil çıkışlar](#acil-çıkışlar) bölümünü okuyun.

## Gereksinimler

- **Yalnızca Windows 11**, 64 bit. Windows 10 desteklenmez.
- Yönetici hakkı gerekmez

## Kurulum

1. `AltayX-Setup.exe` dosyasını [bu bağlantıdan](https://github.com/berkaihub/AltayX/raw/main/AltayX-Setup.exe) indirin.
2. Çift tıklayın.
3. Dosya **imzalı olmadığı** için Windows "Windows kişisel bilgisayarınızı korudu" uyarısını gösterebilir. Yalnızca dosyayı bu sayfadan indirdiyseniz **Ek bilgi**, ardından **Yine de çalıştır** seçeneğine tıklayın.
4. Dili seçin (English, Deutsch, Türkçe veya Windows ile aynı) ve **Install** düğmesine tıklayın.
5. AltayX'i Başlat menüsünden açın.

![Kurulum penceresi](screenshots/setup.png)

AltayX yalnızca kullanıcı hesabınıza, `%LOCALAPPDATA%\Programs\AltayX` klasörüne kurulur. Ayarlardan açmadığınız sürece otomatik başlatma kapalı kalır. Kurulum, Windows kabuğunu değiştirmez. Kurulumdan önce görev çubuğu, otomatik başlatma ve giriş ayarlarınız `%LOCALAPPDATA%\AltayX-Sicherung` klasörüne yedeklenir.

## Acil çıkışlar

Yukarıdan aşağıya doğru deneyin.

| Durum | Ne yapmalı |
|---|---|
| AltayX'i normal şekilde kapatmak | Menü çubuğunun en solundaki menüyü açın, **AltayX'ten çık** seçin |
| Dock engel oluyor | `Ctrl` + `Alt` + `Shift` + `D` Dock'u gizler veya gösterir |
| AltayX yanıt vermiyor | `Ctrl` + `Shift` + `Esc` ile Görev Yöneticisi'ni açın, **AltayX**'i seçip **Görevi sonlandır** deyin |
| Görev çubuğu, ses düzeyleri veya küçültme animasyonu değişik kaldı | `Win` + `R` tuşlarına basıp aşağıdaki **geri yükleme** komutunu çalıştırın |
| AltayX açılıyor ama bozuk | Kapatın, ardından aşağıdaki **sıfırlama** komutunu çalıştırın |
| Hiçbiri işe yaramıyor | `Ctrl` + `Alt` + `Del`, **Oturumu kapat**. Sonra programı kaldırın |

Geri yükleme (arayüzü açmadan Windows ayarlarını geri getirir ve çıkar):

```
"%LOCALAPPDATA%\Programs\AltayX\AltayX.exe" --restore
```

Sıfırlama (AltayX ayarlarını ve otomatik başlatma kaydını siler, temiz başlar):

```
"%LOCALAPPDATA%\Programs\AltayX\AltayX.exe" --reset
```

Komutla kapatma:

```
"%LOCALAPPDATA%\Programs\AltayX\AltayX.exe" --quit
```

## Kaldırma

Windows **Ayarlar → Uygulamalar → Yüklü uygulamalar → AltayX → Kaldır**. AltayX kapatılır, Windows ayarları geri yüklenir, program klasörü ve kısayol silinir. AltayX ayarlarınız `%LOCALAPPDATA%\AltayX` içinde kalır; hiçbir şey kalmasın istiyorsanız bu klasörü silin.

## Özellikler

Aralarından seçebileceğiniz **39 pencere öğesi**, örneğin takvim, saat, sistem yükü, odak zamanlayıcısı, not defteri, görevler, depolama, ağ hızı, dünya saati, hesap makinesi, renk seçici, alışkanlıklar, mola hatırlatıcısı ve bir ses görselleştirici. Yalnızca istediklerinizi açarsınız ve masaüstünde serbestçe yerleştirirsiniz.

![AltayX pencere öğelerinden bir seçki](screenshots/promo.png)

- Büyütme efektli, birkaç stilli, otomatik gizlenen, açık programları, dosyaları, indirilenleri ve geri dönüşüm kutusunu gösteren **Dock**
- Ekranın üstünde medya denetimi ve ses görselleştiricisi olan **çentik**
- Ses, ağ, pil, bildirimler, takvim ve arama içeren **menü çubuğu**
- Arama ve kategorilerle programlarınız için **başlatıcı**
- Hesap makinesi olan **arama**
- Duvar kağıtları, renk şemaları, koyu ve açık mod ile derin siyah ve net renkler sunan bir **OLED modu** içeren **masaüstü**
- Kendi etkinlik ve hatırlatıcılarınızla **takvim** (yerel olarak saklanır; Outlook veya telefonla eşitlenmez; hatırlatıcılar yalnızca AltayX çalışırken gelir)
- Windows bildirimleri için **bildirim merkezi**
- **Pencere görünümü** ve pencere yerleştirme
- Üzerinde çalıştığınız işin dışındaki her şeyi karartan **odak modu**
- Önizleme ve toplu yeniden adlandırma içeren **dosya penceresi**
- Ekranda seçilen alandan **metin tanıma** (OCR)
- **Diller:** Türkçe, İngilizce, Almanca



Her şey bilgisayarınızda çalışır. Bazı isteğe bağlı pencere öğeleri (hava durumu, haberler, hisse, kripto, döviz kuru, futbol, elektrik fiyatı) internetteki herkese açık hizmetlerden veri alır. Siz açana kadar kapalıdırlar. İsteğe bağlı yapay zeka düğmeleri, sizin kurduğunuz ilgili programları gerektirir.

### Hareket halinde

![Dock büyütme efekti](screenshots/dock.gif)

Dock, farenin altındaki simgeyi büyütür ve adını gösterir.

![Medya denetimli çentik](screenshots/notch-open.png)

Ekranın üstündeki çentik, o anda çalanı gösterir. Oynatma tuşları, ses düzeyi ve bir ses görselleştiricisiyle açılır.

![Normal ve OLED modu yan yana](screenshots/oled-split.png)

**OLED modu**, siyaha yakın renkleri saf siyah yapar ve renkleri biraz daha canlı gösterir. Ayarlarda "Renk profili" altında bulursunuz. Ekran görüntüsü bu ekran filtresini yakalayamaz; bu yüzden sağ yarı, aynı görüntüyü profilin gerçek renk matrisiyle gösterir.

### Medya denetimi

AltayX, medya tuşlarıyla aynı komutları gönderir. Tarayıcı artık hiçbir oynatma bildirmiyorsa oynat düğmesi YouTube penceresini öne getirir, orada oynatma tuşuna basar ve pencereyi yeniden küçültür. YouTube sekmesi görünen sekme olmalıdır.

## Klavye kısayolları

| Tuşlar | İşlev |
|---|---|
| `Win` | Başlatıcı (kapatılabilir) |
| `Alt` + `Boşluk` | Arama |
| `Ctrl` + `Alt` + `D` | Dock'u klavyeyle kullanma |
| `Ctrl` + `Alt` + `Shift` + `D` | Dock'u aç veya kapat |
| `Ctrl` + `Alt` + `↑` | Pencere görünümü |
| `Ctrl` + `Alt` + `←` / `→` | Pencereyi sol / sağ yarıya al |
| `Ctrl` + `Alt` + `↓` / `Enter` | Ortala / doldur |
| `Ctrl` + `Alt` + `U` `I` `J` `K` | Pencereyi çeyreğe al |
| `Ctrl` + `Alt` + `Shift` + `3` / `4` / `5` | Ekran görüntüsü: tümü / alan / pencere |
| `Ctrl` + `Alt` + `Shift` + `F` | Odak modu |

Bir kısayolu başka bir program kullanıyorsa hiçbir şey olmaz.

## Ekran görüntüleri

| Takvim | Görünüm |
|---|---|
| ![Takvim](screenshots/calendar.png) | ![Görünüm ayarları](screenshots/settings-appearance.png) |

| Pencere öğeleri | Dock ayarları |
|---|---|
| ![Pencere öğesi ayarları](screenshots/settings-widgets.png) | ![Dock ayarları](screenshots/settings-dock.png) |

![Dock](screenshots/dock-closeup.png)

## Fiyat ve koşullar

AltayX ücretsizdir ve ücretsiz kalacaktır. Reklam, ücretli sürüm veya satın alma yoktur. Bkz. [LICENSE.txt](LICENSE.txt) ve [üçüncü taraf bildirimleri](THIRD-PARTY.md).

AltayX bağımsız bir projedir; Microsoft, Apple veya başka bir şirketle bağlantısı yoktur. Ekran görüntülerindeki diğer programların adları ve simgeleri sahiplerine aittir.
