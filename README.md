# D&D Masası

Zindan Efendisi'nin yapay zeka olduğu, Türkçe, metin tabanlı D&D 5e oyunu. Tek başına ya da en çok 4 kişilik ekiple oynanır. Windows 10 ve 11 içindir.

## Kurulum
1. [Son sürümden](../../releases/latest) `DnD-Masasi-Kurulum.exe` dosyasını indir ve çalıştır.
2. Dosya imzasız olduğu için Windows uyarabilir: **Ek bilgi > Yine de çalıştır**.
3. Oyun açılınca **Google ile devam et** de ve tarayıcıda hesabını seç. İstersen e-postayla da ücretsiz hesap açabilirsin; o zaman gelen doğrulama bağlantısına tıklaman gerekir (gelmezse spam klasörüne bak). Hesabını yalnız ilk açılışta girersin.

İlk açılışta oyun kendini anlatır: nasıl oynandığını, yapay zekanın neden gerektiğini ve nasıl bağlandığını gösterir, sonra beş dakikalık alıştırma başlar. Yeni sürümler kendiliğinden iner ve oyun ana menüdeyken kurulur, kayıtların yerinde kalır. Ayarlar'dan kapatabilirsin.

## Ne gerekir
- Bir hesap bir bilgisayarda çalışır. Tarayıcıdan bir odaya katılan misafirden hesap istenmez.
- Tek başına oynayan ya da oda açan kişinin bir yapay zeka erişimi olmalı: Claude Code, Codex ya da Antigravity oturumu veya NVIDIA, Google Gemini, OpenRouter, Groq ya da OpenAI anahtarı. Anahtarı oyunun içinden bağlarsın. Kota yalnız onun hesabından gider.

## Özellikler
- Oyunla gelen altı özgün macera, tek tuşla inen ücretsiz resmî maceralar
- Kendi modülünü PDF olarak ekleme: yapay zeka kişileri, mekanları, karşılaşmaları ve görevleri ayıklayıp DM'e verir
- Yalnız davet bağlantısıyla uzaktan oynama: arkadaşların uygulamadan ya da telefonun tarayıcısından katılır, sanal ağ programı gerekmez
- Hazır saldırı, büyü ve sınıf yeteneği düğmeleri, yaban biçimi, metabüyüler, büyü seçimi, alt sınıflar, konsantrasyon takibi, dükkan, gezi haritası, başarımlar ve PDF karakter kağıdı
- Dokuz renk teması, hepsinin koyusu ve açığı var
- Savaş haritası, yalnız DM'in gördüğü gizli eylemler, birbirini oyunda tanıyan karakterler, sesli sohbet, ortak sandık, görevler, konuşarak oynama ve oturumu hikaye olarak PDF'e dökme

## Gizlilik
Lisans sunucusunda yalnız e-postan, oyuncu adın, bilgisayarının geri çevrilemeyen bir özeti, kullandığın sürüm ve son giriş zamanın durur. Şifreni Firebase Authentication saklar, oyun hiçbir yere yazmaz. Karakterlerin, kayıtların ve modüllerin bilgisayarında kalır. Oyunun ve eklediğin modüllerin metni yalnız seçtiğin yapay zeka hizmetine gider. Sorun bildirirsen yazdığın metin ve gönderirsen gözden geçirdiğin hata günlüğü de sunucuya gider. İnternet odası açarsan oda trafiği Cloudflare'in ücretsiz geçici tünelinden geçer; oda kapanınca adres geçersiz olur. Sesli sohbet oyuncular arasında doğrudan ve şifreli gider; ağ izin vermezse ses ev sahibinin bilgisayarından (internet odasında Cloudflare tünelinden de) geçer, kaydedilmez. Bağladığın yapay zeka anahtarı yalnız bilgisayarında, şifreli durur. Hesabını Ayarlar ekranından silebilirsin. Lisansında kısıtlama varsa lisans kaydı kalır.

Bu depoda yalnız kurulum dosyaları yayınlanır.

## Lisans bildirimleri

This work includes material taken from the System Reference Document 5.1 ("SRD 5.1") by Wizards of the Coast LLC and available at https://dnd.wizards.com/resources/systems-reference-document. The SRD 5.1 is licensed under the Creative Commons Attribution 4.0 International License available at https://creativecommons.org/licenses/by/4.0/legalcode.

- SRD verisinin JSON biçimi: https://github.com/5e-bits/5e-database
- Yazı tipleri: Grenze Gotisch, Alegreya ve Alegreya Sans, SIL Open Font License 1.1.
- İnternet odası, ilk kullanımda Cloudflare'den indirilen cloudflared aracını kullanır (Apache License 2.0): https://github.com/cloudflare/cloudflared

Bu, ticari olmayan bir hayran projesidir. Wizards of the Coast ile bağlantısı yoktur ve onun tarafından onaylanmamıştır.
