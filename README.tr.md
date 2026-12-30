# Türkiye'yi hedefleyen Java RAT: JanaWare / SoupDealer ile ortak izler

**Türkçe** · [English](README.md)

29 Aralık 2026'da "fiyat teklifi" temalı Türkçe bir oltalama e-postası ve Google Drive bağlantısıyla dağıtılan, üç katmanlı zararlı bir JAR dosyasının statik analizi. İçinden Adwind türevi bir uzaktan erişim truva atı çıkıyor.

> **Bu depoda zararlı yazılım yoktur.** Yalnızca raporlar ve göstergeler bulunur. Zararlı adresler tıklanmaması için `[.]` ile yazılmıştır.

## Raporlar

- [Teknik analiz, Türkçe (PDF)](reports/Teknik_Analiz_TR.pdf)
- [Technical analysis, English (PDF)](reports/Technical_Analysis_EN.pdf)
- [Göstergeler (CSV)](iocs.csv)

## Temel göstergeler

| Tür | Değer |
|---|---|
| 1. katman, gelen JAR (SHA-256) | `39429c1ad3a47d006d363e5b7b71cb2150f1484b196f825736b6b990b731fabc` |
| 2. katman (SHA-256) | `05372cf8d2a7301b03de9040ab7afacab3a554a2bc0ea433fcd1a4fde1c277fd` |
| 3. katman, RAT (SHA-256) | `75fffb385e583c11e85fd86e1e5b2bdeb08a432c5b20f69f84aae765b786fafd` |
| Komuta sunucusu (C2) | `logistics[.]monster`, TCP 46567 ve 46568 |
| C2 IP adresi (30 Aralık 2026 DNS kaydı) | `143.246.192[.]130` |
| Gönderen (sahte veya ele geçirilmiş olabilir) | `vevo[@]vevo[.]fashion` |

## Yayımlanmış araştırmalarla örtüşme

Şu izler, [VMRay Labs](https://www.vmray.com/attacks-on-turkiye-breaking-janaware-and-unmasking-the-soupdealer-developer/) tarafından 4 Aralık 2026'da anlatılanlarla aynı:

- C2 parolası `04d3978c339e5601d4eb7411946b691c746a6438`
- Paketleme parolası `643255381148`
- Koda yazılmış donanım kimliği `FD6FADEAE941B539`
- UTC+7'ye ayarlı derleme bilgisayarı saati
- `veriableGenerate` yazım hatası

Dağıtım yöntemi, Türkiye kısıtlaması ve JAR'ın şişirilmesi de [Acronis TRU'nun JanaWare raporuyla](https://www.acronis.com/en/tru/posts/new-janaware-ransomware-targets-turkey-via-adwind-rat/) örtüşüyor.

**Değerlendirme:** Aynı kod kaynağından gelmesi çok muhtemel. Bu bir çıkarımdır; bir kişiyi işaret etmez. Geliştirici ile gönderen farklı kişiler olabilir.

## Sınırlar

- Yapay zekâ destekli, bağımsız bir statik analizdir. Örnek hiç çalıştırılmadı, komuta sunucusuna bağlanılmadı.
- Bu JAR'da dosya şifreleyen kod bulunmadı. Sunucudan gelen modülleri bellekte çalıştırabiliyor; bu modüller elde edilmedi.
- Örnek, 4 Ocak 2027 saat 20.00'den (TSİ) sonra çalışmıyor.

Düzeltmelerinizi Issues bölümünden iletebilirsiniz. Lütfen zararlı yazılım örneği veya mağdurlara ait kişisel veri eklemeyin.
