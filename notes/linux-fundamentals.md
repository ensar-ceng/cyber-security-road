# Linux temelleri

## Hızlı bakış
| Kategori | Komutlar |
|---|---|
| Kim / nerede | `whoami`, `pwd` |
| Gezinme ve listeleme | `ls`, `ls -lh`, `cd` |
| Dosya okuma ve inceleme | `cat`, `file`, `strings` |
| Arama | `find`, `grep` |
| Dosya işlemleri | `rm`, `chmod +x`, `./` |
| Yönlendirme ve zincirleme | `>`, `>>`, `\|`, `&`, `&&` |
| Ağ | `wget`, `curl`, `nc`, `ssh` |
| Yardım ve kurtarma | `man`, `Ctrl + C`, `reset` |

İzinler (`rwx`, `chmod 600`) ve `find -perm` için: [linux-permissions.md](linux-permissions.md)

---

## whoami
Güncel olarak konsola erişen oturumun kim olduğunu söyler
```bash
whoami            # -> tryhackme
```

## echo
Kendisinden sonra yazılan metni çıktı olarak verir
```bash
echo "Merhaba"    # -> Merhaba
```

## ls
Güncel klasörün içindeki bileşenleri listeler
```bash
ls                # içeriği listeler
ls -la            # gizli dosyalar (. ile başlayanlar) ve izinler dahil ayrıntılı liste
```

## cd
Klasörler arası geçişi sağlar
```bash
cd Documents      # Documents klasörüne gir
cd ..             # bir üst klasöre çık
cd ~              # ev klasörüne dön
```

## pwd
Güncel olarak bulunulan klasörü söyler
```bash
pwd               # -> /home/tryhackme
```

## cat
Bir dosyanın içeriğini gösterir
```bash
cat notlar.txt
```

## find
Dosyaları adlarına göre arar
```bash
find / -name "flag.txt" 2>/dev/null   # tüm sistemde flag.txt ara, hata mesajlarını gizle
find . -name "*.txt"                  # bulunduğum klasörde tüm .txt dosyaları
```

## grep
Metin içinde istenilen spesifik kelime ve kelime gruplarını arar
```bash
grep "password" config.txt      # dosyada "password" geçen satırlar
grep -i "admin" access.log      # -i: büyük/küçük harf fark etmez
```

## &
Ana komutu çalıştırırken başka bir komut çalıştırmak için ana komutun bitmesini beklemez
```bash
sleep 30 &        # 30 saniye bekler ama terminal hemen geri gelir
```

## &&
İki komutu da çalıştırır ama komutları sıraya sokarak birinin başlayabilmesi için diğerinin başarılı bir şekilde bitmesini bekler
```bash
mkdir test && cd test     # klasör oluşturulamazsa cd hiç çalışmaz
```

## >
Çıktıyı yönlendirmek için kullanılır, içerideki tüm textleri silerek kendi çıktısını yapıştırır
```bash
echo "ilk satır" > not.txt      # not.txt'nin içinde artık sadece "ilk satır" var
```

## >>
Bu da çıktıyı yönlendirmek için kullanılır ama üzerine yazmak yerine sonuna ekler
```bash
echo "ikinci satır" >> not.txt  # önceki satır korunur, bu sona eklenir
```

---
# picoCTF webshell'de öğrenilenler

## wget
İnternetten dosya indirir (dosya bilgisayara değil, terminalin çalıştığı sunucuya iner)
```bash
wget https://ornek.com/dosya.txt      # dosya.txt'yi bulunduğun klasöre indirir
```

## chmod +x
Bir dosyaya çalıştırma izni verir
```bash
chmod +x program      # artık ./program ile çalıştırılabilir
ls -l program         # izinlerde x harfini görürsün: -rwxr-xr-x
```

## ./
Bulunduğun klasördeki bir programı çalıştırır
```bash
./program             # "./" = "bu klasördeki", yoksa Linux programı PATH'te arar
```

## nc (netcat)
Uzaktaki bir sunucunun portuna bağlanır, gelen yazıyı gösterir ve senin yazdığını gönderir
```bash
nc sunucu.adresi 12345    # CTF'te uzak görevlere bağlanmanın en yaygın yolu
```

## man
Bir komutun kılavuzunu (manual) açar; çıkmak için q
```bash
man grep              # grep'in tüm seçeneklerini gösterir
```

## Ctrl + C
Çalışan programı durdurur (komut değil, klavye kısayolu)
```bash
ping google.com       # sürekli çalışır...
# Ctrl + C ile durdur
```

## | (pipe)
Bir komutun çıktısını bir sonraki komuta girdi olarak verir
```bash
ls | grep flag                      # ls çıktısında sadece "flag" geçen satırlar
strings program | grep picoCTF      # binlerce satırın içinden flag'i süz
```

## file
Bir dosyanın gerçekte ne tür olduğunu söyler (uzantıya değil, içeriğe bakar)
```bash
file strings          # -> ELF 64-bit LSB executable ... (program, metin değil!)
file notlar.txt       # -> ASCII text
```

## strings
Bir dosyanın içindeki okunabilir metinleri (en az 4 karakter) çıkarır; programı çalıştırmadan içine bakmanın yolu
```bash
strings program                 # tüm okunabilir metinler
strings program | grep http     # içindeki URL'ler (malware analizinde ilk bakılan şey)
```
⚠️ Binary dosyaya `cat` yapma: ekrana çöp basar ve terminali bozabilir. Önce `file` ile bak.

## reset
Terminal bozulup garip karakterler göstermeye başlarsa düzeltir
```bash
reset                 # harfler görünmese bile yaz ve Enter'a bas
```

## ssh
Uzaktaki bir bilgisayara şifreli bağlantıyla girer
```bash
ssh -p 2222 kullanici@sunucu.com   # -p: port (varsayılan 22)
```
- İlk bağlantıda "Are you sure...?" sorusuna `yes` denir (sunucunun parmak izi kaydedilir)
- Şifre yazarken ekranda hiçbir şey görünmez, bu normal
- `nc` ile SSH sunucusuna bağlanınca sadece banner görünür (`SSH-2.0-OpenSSH_9.6p1`); konuşmak için `ssh` gerekir

## curl
Bir web adresinin içeriğini terminale yazdırır
```bash
curl http://site.com/robots.txt
```

## rm
Dosya siler. **Çöp kutusu yok, geri gelmez!**
```bash
rm dosya.txt              # tek dosya
rm -i dosya.txt           # silmeden önce "emin misin?" diye sorar
rm -r klasor              # klasörü içindekilerle birlikte siler
```
⚠️ `rm -rf *` = bulunduğun klasördeki her şeyi sormadan siler. Silerken dosya adlarını tek tek yaz.

## ls -lh
Ayrıntılı liste, boyutlar okunabilir (KB, MB)
```bash
ls -lh
```

## Webshell kuralları
- Sadece `~/saved_files` kalıcı, gerisi oturum kapanınca silinir
- Oturum en fazla 6 saat sürer
- Her şey kayıt altında: gerçek şifre ve kişisel bilgi yazma
