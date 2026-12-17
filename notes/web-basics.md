# Web Temelleri

## robots.txt
Sitenin kök dizinindeki dosya; arama motorlarına "bu sayfaları dizine ekleme" der.
```
http://site.com/robots.txt
```
```
User-agent: *
Disallow: /gizli-sayfa/
```
- Güvenlik sağlamaz: herkes okuyabilir
- Saldırgan için "buraya bak" listesidir → pentest'te keşif aşamasının ilk kontrollerinden biri
- Raporda bulgu olarak: "robots.txt hassas dizinleri ifşa ediyor"

## Banner grabbing
Bir porta bağlanıp servisin kendini tanıttığı ilk satırı okumak:
```bash
nc sunucu 22
# SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19  → servis ve sürüm belli oldu
```
Sürümü bilinen servis için bilinen zafiyetler (CVE) aranabilir. `async-cve-scanner` aracım bunu yapıyor.
