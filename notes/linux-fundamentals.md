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
