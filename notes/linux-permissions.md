# Linux dosya izinleri ve yetki yükseltme temelleri

## WSL kurulumu (Windows'ta gerçek Linux)
```powershell
wsl --install -d Ubuntu      # PowerShell'de çalıştır, sonra bilgisayarı yeniden başlat
```
- Pencere açılıp hemen kapanıyorsa WSL kurulmuş ama **dağıtım (Ubuntu) yüklenmemiş** demektir. Bu komutu tekrar çalıştırınca düzelir.
- Ubuntu'yu Başlat menüsünden "Ubuntu" yazarak aç.
- Şifre yazılırken ekranda görünmez; bu normal.
- "platform metrics" sorusu anonim kullanım verisi ister. Güvenlik alışkanlığı olarak `n` cevabını ver.
- Windows dosyaların WSL'de `/mnt/c/` altında görünür.

```bash
whoami && pwd      # ensar  /home/ensar → kurulum çalışıyor
```

---

## İzinleri okumak: `ls -l`
```
-rw-r--r-- 1 ensar ensar 12 Dec 21 10:37 sifre.txt
```
İlk karakter dosya türünü gösterir:

| Karakter | Tür | Örnek |
|---|---|---|
| `-` | Normal dosya | `sifre.txt` |
| `d` | Klasör (directory) | `/home/ensar` |
| `l` | Kısayol (symlink), `->` ile hedefini gösterir | `sudo.service -> /dev/null` |
| `s` | Socket: programların birbiriyle konuştuğu kapı | `/tmp/.X11-unix/X0` |
| `c` | Karakter aygıtı (character device) | `/dev/null` |

Kalan 9 karakter **3'erli** okunur:

```
rw-   r--   r--
 👤    👥    🌍
sahip grup  diğerleri (herkes)
```

| Harf | Anlamı | Sayı |
|---|---|---|
| `r` | read: okuma | 4 |
| `w` | write: yazma | 2 |
| `x` | execute: çalıştırma | 1 |
| `-` | izin yok | 0 |

Her grup için sayıları **topla**: `rw-` = 4+2 = 6, `rwx` = 7, `r-x` = 5, `---` = 0.

## İzinleri değiştirmek: `chmod`
```bash
chmod 600 top_secret.txt    # rw- --- ---  → sadece ben (SSH anahtarları böyle saklanır)
chmod 755 program           # rwx r-x r-x  → herkes çalıştırır, sadece ben değiştiririm
chmod 777 dosya             # rwx rwx rwx  → ⚠️ HERKES değiştirebilir, tehlikeli!
chmod +x script.sh          # sadece çalıştırma izni ekle
```

### 777 neden tehlikeli?
Root'un otomatik çalıştırdığı bir script `777` izinliyse, sıradan bir kullanıcı içine kendi komutunu ekleyebilir. Script çalışınca bu komut **root yetkisiyle** çalışır.

---

## İzne göre dosya aramak: `find -perm`
```bash
echo "echo merhaba" > tehlikeli.sh
chmod 777 tehlikeli.sh

find . -type f -perm -o+w                     # burada, herkesin yazabildiği dosyalar
find / -xdev -type f -perm -o+w 2>/dev/null   # tüm sistemde, gürültüsüz
```

| Parça | Anlamı |
|---|---|
| `.` / `/` | Burada ara / tüm sistemde ara |
| `-type f` | Sadece dosyalar (klasörler hariç) |
| `-perm -o+w` | 🌍 diğerlerinin yazma izni var |
| `-xdev` | Sadece Linux'un kendi diskinde kal (`/mnt/c`, `/proc`, `/sys`'e girme) |
| `2>/dev/null` | Hata mesajlarını ("Permission denied") çöpe at |

`2>` hata çıktısını yönlendirir. `/dev/null` Linux'un "kara deliği"dir: içine yazılan her şey kaybolur.

### Dikkat: `-perm` senin yetkine bakmaz
`-perm -o+w` dosyanın **etiketine** bakar. Admin olsan da olmasan da sonuç aynıdır. Çıkan dosyalara sistemdeki **en yetkisiz kullanıcı bile** yazabilir.

### Gürültü
WSL'de `/mnt/c` altındaki Windows dosyaları `777` gibi görünür, `-xdev` olmadan binlerce sonuç çıkar. Tarama araçlarında asıl iş gürültüyü ayıklayıp gerçek bulguyu bulmaktır.

Akıp giden çıktıyı durdurmak için: **Ctrl+C**

---

## Saldırı zinciri ❗ (mülakat sorusu)
| Aşama | Ne olur | Örnek |
|---|---|---|
| 1. **Initial access** (ilk erişim) | Sisteme düşük yetkili bir kullanıcı olarak girilir | Zayıf şifre, web açığı |
| 2. **Privilege escalation** (yetki yükseltme) | İçeride yanlış ayar aranır, root olunur | 🌍 yazılabilir root script'i |

`find -perm` 2. aşamanın aracıdır. Pentester'lar sisteme girdikten sonra ilk iş olarak bu taramayı yapar.

---

## Sıradaki
- Bu `find` taramasını **Python** ile yazmak: Linux Güvenlik Denetçisi projesinin ilk özelliği
- SUID dosyaları, `/etc/passwd`, SSH ayarları
