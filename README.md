# Bilişim Kulübü Sunucusu

Ad: Azra Yılmaz
Port: 8034

## Adım 1: Makineyi tanıma
free, df, nproc ve ip komutlarıyla makineyi inceledim. 15 GB belleği, 16 çekirdeği olduğunu, kök diskin %1 dolu olduğunu ve eth0 arayüzünün IP adresinin 172.30.245.34 olduğunu gördüm.

## Adım 2: Kulüp klasörü
kulup grubunu oluşturup kendimi ekledim, /srv/kulup klasörünü açtım. Sahibini ve grubunu chown ile, izinlerini chmod 775 ile ayarladım. Böylece ben ve grup yazabiliyor, diğerleri sadece okuyabiliyor.

## Adım 3: Web sunucusu
Nginx'i kurdum, ayar dosyasında portu 8034, kök klasörü /srv/kulup yaptım. nginx -t ile denetleyip servisi yeniden başlattım ve açılışta otomatik başlayacak şekilde ayarladım.

## Adım 4: Duyuru betiği
duyurular.txt dosyasındaki duyuruları okuyup /srv/kulup/index.html sayfasını üreten bir betik yazdım. Duyuru sayısını cat ve wc -l ile, zamanı date ile aldım. Betiği cron ile her 5 dakikada bir çalışacak şekilde ayarladım.

## Adım 5: Ağdan kontrol
ss ve grep ile 8034 portunun dinlendiğini gördüm. curl ile istek atınca 200 OK yanıtı aldım, tarayıcıda da sayfa açıldı.

## Adım 6: Günlükler
journalctl ile nginx servisinin günlüğüne, access.log dosyasına da tail ile baktım. Erişim günlüğünde isteği kimin, ne zaman, hangi sayfa için yaptığını ve yanıt kodunu okudum.

## Adım 7: Yedek
/srv/kulup klasörünü tar ile sıkıştırıp tarihli bir arşive yedekledim. Arşivin içini açmadan tar -tzf ile listeledim.

## Yapay zekâ kullanımı
Ödevi Claude ile adım adım yaptım. Komutların ne işe yaradığını açıklattım, hata aldığımda (SSH anahtarı, boş satır yüzünden yanlış duyuru sayısı, cron gecikmesi) çözüm için destek aldım. Komutları kendim yazıp çalıştırdım, çıktıları kendim okudum.
