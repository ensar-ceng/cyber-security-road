# Sayı Sistemleri

| Sistem | Taban | Rakamlar | Ön ek |
|---|---|---|---|
| Ondalık (decimal) | 10 | 0-9 | yok |
| Hex (hexadecimal) | 16 | 0-9, A-F | `0x` |
| Binary | 2 | 0, 1 | `0b` |

## Hex → Ondalık
Hex harfleri: A=10, B=11, C=12, D=13, E=14, F=15

Soldaki basamak × 16 + sağdaki basamak
```
0x21 = 2×16 + 1  = 33
0xFF = 15×16 + 15 = 255
```

## Ondalık → Binary
2'nin kuvvetleri tablosu, en büyükten başla, sığanı çıkar:
```
 32 16  8  4  2  1
13 = 8 + 4 + 1  →  0  0  1  1  0  1  →  1101
```

## Terminalde kontrol
```bash
echo $((0x3D))                 # hex → ondalık
python3 -c "print(bin(13))"    # ondalık → binary (0b1101)
python3 -c "print(hex(255))"   # ondalık → hex (0xff)
python3 -c "print(int('1101', 2))"  # binary → ondalık
```

## Neden önemli?
Malware analizinde her yerde hex var: bellek adresleri, dosya imzaları (`MZ` = `0x4D5A`), PE başlıklarındaki değerler (`0x8664` = x64).
