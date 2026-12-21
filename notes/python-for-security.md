# Güvenlik araçları için Python

Bu notlar [linux-auditor](https://github.com/ensar-ceng/linux-auditor) projesini yazarken öğrendiklerim. Kodu WSL'den çalıştırıyorum:
```bash
cd /mnt/c/Users/ensar/projeler/linux-auditor
python3 auditor.py              # tüm sistem
python3 auditor.py -f /home/ensar
```
VS Code'daki ▶ butonu Windows'un Python'unu kullanır; Windows'ta `/home/...` yolu yoktur, bu yüzden `FileNotFoundError` verir.

---

## İzinleri Python'da okumak
```python
import os, stat

mode = os.lstat("/home/ensar/tehlikeli.sh").st_mode
print(oct(mode))                 # 0o100777 → sondaki 777 izinler
bool(mode & stat.S_IWOTH)        # True → herkes yazabilir
```

| Sabit / fonksiyon | Anlamı | Terminal karşılığı |
|---|---|---|
| `stat.S_IWOTH` | 🌍 others write (`0o002`) | `-perm -o+w` |
| `stat.S_IROTH` | 🌍 others read (`0o004`) | `-perm -o+r` |
| `stat.S_ISREG(mode)` | Normal dosya mı? | `-type f` |
| `&` | "Bu bit açık mı?" | |

### `os.stat` ve `os.lstat` farkı
| | Kısayolu (symlink) takip eder mi? |
|---|---|
| `os.stat` | ✅ Hedefe bakar. Hedef yoksa `FileNotFoundError` verir (kırık link) |
| `os.lstat` | ❌ Kısayolun kendisine bakar |

Ubuntu kapatılmış servisleri `/dev/null`'a kısayol yaparak işaretler. `/dev/null` herkese yazılabilir (`crw-rw-rw-`), bu yüzden `os.stat` bu kısayolları yanlışlıkla "tehlikeli" gösterir.

---

## Klasör dolaşmak: `os.walk`
```python
SKIP_DIRS = {"/proc", "/sys", "/dev", "/run", "/mnt"}

for root, dirs, files in os.walk(folder):
    dirs[:] = [d for d in dirs if os.path.join(root, d) not in SKIP_DIRS]
    for file in files:
        path = os.path.join(root, file)
```
- `os.walk` her adımda **her zaman 3 değer** verir. 2 değişken yazarsan `ValueError: too many values to unpack` hatası alırsın.
- `files` sadece dosya adlarını verir; tam yol için `os.path.join(root, file)` gerekir.
- `dirs[:] = ...` listeyi **yerinde** değiştirir, böylece `os.walk` atlanan klasörlere hiç girmez. `dirs = ...` yazarsan sadece yeni bir değişken oluşur, `os.walk` bundan habersiz kalır.
- `/tmp` atlanmaz: herkesin yazabildiği bir yer olduğu için saldırganlar araçlarını ilk oraya bırakır.

---

## Hata yakalama: `try/except`
```python
def is_world_writable(file_path):
    try:
        mode = os.lstat(file_path).st_mode
    except (FileNotFoundError, PermissionError):
        return False                # okunamayan dosyayı atla
    if stat.S_ISREG(mode):
        return bool(mode & stat.S_IWOTH)
    return False
```
- `try` bloğuna sadece **hata verebilecek satırı** koy (güvenlik ağı, cambazın yürüdüğü yerin altına gerilir).
- `def` satırını `try` içine almak işe yaramaz: `def` fonksiyonu sadece **oluşturur**, hata fonksiyon **çağrıldığında** çıkar.
- `except` içine yakaladığın hataları açıkça yaz. Boş `except:` gerçek bug'ları da saklar.
- `except` bloğu sadece hata çıkınca çalışır; normal akışın kontrollerini oraya koyma.
- Bu, terminaldeki `2>/dev/null`'un Python karşılığı.

---

## `return` ile `print` farkı
```python
return print(x)     # ❌ ekrana yazar ama None döndürür
return x            # ✅ cevabı döndürür
```
Kural: fonksiyon bulur ve **döndürür**; ekrana basmayı onu çağıran (`__main__`) yapar.

## `for` ve `if` ayrı satırlarda
```python
for file in files:
    if is_world_writable(path):
        findings.append(path)
```
`for file in files if ... else []` yazınca Python önce koşulu hesaplamaya çalışır; o sırada `file` henüz yoktur, `NameError` verir.

---

## Komut satırı argümanları: `argparse`
```python
parser = argparse.ArgumentParser(description="Find world-writable files.")
parser.add_argument("-f", "--folder", default="/", help="Taranacak klasör")
args = parser.parse_args()
```

| Tip | Yazımı | Kullanımı |
|---|---|---|
| Positional (zorunlu) | `"folder"` | `python3 auditor.py /home` |
| Optional (seçenek) | `"-f", "--folder"` | `python3 auditor.py -f /home` |

İkisi tek `add_argument` içinde karıştırılamaz. `default` vermezsen değer `None` olur.

---

## Güvenlik aracı yazarken ❗ (mülakat soruları)
- **False positive (yanlış alarm):** ilk taramada 9 bulgunun 8'i yanlıştı (kısayollar ve socket). Gürültü yapan araçta gerçek bulgu kaybolur.
- **Sessiz hata (silent failure):** `default` olmadan `os.walk(None)` hiçbir şey taramadan "temiz" diyordu. Taramadığı halde "temiz" diyen araç yanlış güven verir; en tehlikeli bug türüdür.
- **Python adlandırma:** değişkenler küçük harfle (`findings`), sabitler büyük harfle ve dosyanın en üstünde (`SKIP_DIRS`), sınıflar büyük harfle başlar.
