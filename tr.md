---
title: Odak Adası Gizlilik Politikası
lang: tr
---

[English](./)

# Odak Adası (Focus Isle) Gizlilik Politikası

Son güncelleme: 16 Kasım 2026

Odak Adası (Focus Isle), odaklanma seansı ve hedef takibi uygulamasıdır. Geliştirici: Baturhan Çağatay.
İletişim: evcagatays@gmail.com

## Toplanan veri
Uygulama hiçbir kişisel veri toplamaz, paylaşmaz ve cihaz dışına göndermez. Uygulamanın internet izni
yoktur; hesap, reklam, analitik veya üçüncü taraf izleme kitaplığı içermez.

## Cihazda saklanan veri
Girdiğin hedefler, günlük kayıtlar, odak seansları, evcil hayvan ilerlemesi, izin listeleri, ayarların
(isteğe bağlı karşılama adın dahil) ve seans sırasında açmayı denediğin engelli uygulamaların paket adları
(her denemenin zamanıyla birlikte) yalnızca telefonundaki uygulama depolamasında tutulur.

## Yedekler ve dışa aktarma
Uygulama her gün şifresiz bir JSON yedeği alır ve uygulama klasörüne yazar (son 14 gün ve her ayın kalıcı
ay sonu kopyası). Sen bir klasör seçersen aynı yedekler oraya da yazılır. Yedek, hedeflerini, kayıtlarını,
seanslarını, hayvan ilerlemeni, izin listelerini ve engelli uygulama denemelerini içerir (karşılama adın
yedeğe yazılmaz). Bulutla eşitlenen bir klasör (ör. Drive, OneDrive) seçersen yedekler o hizmete de
kopyalanır; bu senin seçimindir, uygulama kendisi hiçbir hizmete bağlanmaz.

İstersen verini elle JSON olarak ya da ay raporunu Excel (.xlsx) olarak dışa aktarabilirsin; dosya senin
dosya seçicide gösterdiğin yere kaydedilir. Ayın özet görselini paylaşmak istersen uygulama görseli
telefonda çizer ve yalnızca paylaş menüsünden seçtiğin uygulamaya verir.

Arkadaşla seans için oluşturduğun kod yalnızca süreyi ve başlama saatini taşır; uygulama kodu ve seanstan sonraki "Arkadaşına bildir" mesajını (bitirdim, kaçıncı dakikada bıraktım ya da iptal ettim) yalnızca paylaş menüsünden seçtiğin uygulamaya verir. Eşleşme için internet kullanılmaz, iki telefon birbirine bağlanmaz.

Android'in bulut yedeklemesi kapalıdır: uygulama verisi Google hesabına yedeklenmez. Android 12 ve üstünde, yeni telefona
geçerken Android'in cihazdan cihaza aktarımına (kabloyla ya da yakındaki telefona, buluttan geçmeden)
izin verilir; Android 11'de bu aktarım da kapalıdır.

## Engelleyici izinleri
Odak Adası, seans sırasında izin listende olmayan uygulamaları engellemek için iki izin kullanır.
"Kullanım erişimi" ile yalnızca seans sürerken öne gelen uygulamanın paket adını görür; ekran içeriğini,
yazdıklarını veya şifrelerini göremez ve seans yokken hiçbir sorgu yapmaz. "Diğer uygulamaların üzerinde
göster" izni engel ekranını yasaklı uygulamanın üstünde göstermek içindir. Bu bilgiler cihazdan çıkmaz.
İzinleri istediğin zaman telefon Ayarlar'ından kapatabilirsin. Uygulama erişilebilirlik servisi kullanmaz.

## Bildirimler
Bildirim izni (Android 13 ve üstünde sorulur) seans sayacını, seans sonucunu, mola uyarılarını ve hedef
hatırlatmalarını göstermek içindir. Bildirimler telefonda üretilir; hiçbir sunucudan gelmez. İzni vermesen
de uygulama çalışır, yalnızca bu bildirimleri göremezsin. Android 16 ve üstünde seans sayacı durum çubuğunda canlı bildirim (süre çipi) olarak öne çıkarılır; bunun için ayrıca izin sorulmaz.

## Diğer izinler
Titreşim (seans bitişinde ve mola uyarılarında kısa titreşim), uyanık tutma (ekran kapalıyken çanın ve mola
uyarılarının zamanında çalması; her zaman süreli, en çok birkaç dakika), kesin alarm (seansın dakikasında
bitmesi ve arkadaşla seansın saatinde başlaması; arkadaşla saatli seans için gereklidir; Android 12 ve üstünde senin açtığın isteğe bağlı bir izindir, kapalıysa seans yaklaşık alarmla
biter; hedef hatırlatmaları bu izni kullanmaz ve birkaç dakika kayabilir), ön plan servisi (seans süresince
çalışma), açılışta başlama (yarım kalan seansı toparlama, hatırlatıcıları yeniden kurma), uygulama listesi
(izin listesi seçiminde telefondaki uygulamaları göstermek).

## Hata kaydı
Uygulamada bir hata olursa telefonunda küçük bir kayıt tutulur (en çok 20 kayıt): hatanın zamanı, uygulama ve Android sürümü, telefon modeli ve hatanın koddaki yeri. Hedeflerin, kayıtların ve uygulama listen bu kayda yazılmaz. Kayıt kendiliğinden hiçbir yere gönderilmez; yalnızca sen Ayarlar > Sorun bildir üzerinden paylaşırsan, seçtiğin uygulamaya verilir. Aynı yerden silebilirsin.

## Verilerin silinmesi
Verilerin yalnızca telefonunda olduğu için silme senin elindedir: uygulamayı kaldırdığında ya da telefon
Ayarlar'ından uygulamanın verilerini temizlediğinde telefondaki tüm veriler (uygulama klasöründeki otomatik
yedekler dahil) silinir. Kendi seçtiğin klasördeki yedekler ve dışa aktardığın dosyalar sende kalır;
onları dosya yöneticisinden silebilirsin. Geliştiricinin elinde silinecek bir verin yoktur.

## Çocuklar
Odak Adası 13 yaşından küçük çocuklara yönelik değildir. Uygulama hiçbir kullanıcıdan, çocuklar dahil,
veri toplamaz.

## Değişiklikler
Bu politika değişirse bu sayfa ve uygulama içindeki metin güncellenir; üstteki tarih değişir.
