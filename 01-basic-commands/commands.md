# Linux Temel Komutları

## 1. pwd

`pwd` komutu, terminalde bulunduğumuz mevcut dizinin tam yolunu gösterir.

### Kullandığım Komut

```bash
pwd
```

### Terminal Çıktısı

![pwd komutu çıktısı](images/pwd.png)

### Açıklama

Bu komutu çalıştırarak Linux dosya sistemi içerisinde hangi dizinde bulunduğumu görüntüledim.

---

## 2. ls

`ls` komutu, bulunduğumuz dizindeki dosya ve klasörleri listeler.

### Kullandığım Komut

```bash
ls
```

### Terminal Çıktısı

![ls komutu çıktısı](images/ls.png)

### Açıklama

Bu komut ile mevcut dizin içerisindeki dosya ve klasörleri görüntüledim.

---

## 3. ls -la

`ls -la` komutu, dizindeki dosyaları ayrıntılı şekilde listeler ve gizli dosyaları da gösterir.

### Kullandığım Komut

```bash
ls -la
```

### Terminal Çıktısı

![ls -la komutu çıktısı](images/ls-la.png)

### Açıklama

`-l` parametresi ayrıntılı listeleme yapar.

`-a` parametresi ise adı `.` ile başlayan gizli dosyaları da gösterir.

Bu çıktı sayesinde dosya izinleri, dosya sahibi, grup bilgisi, boyut ve değiştirilme tarihi gibi bilgileri görebiliriz.

---

## 4. mkdir

`mkdir` komutu yeni bir dizin (directory) oluşturmak için kullanılır.

### Kullandığım Komut

```bash
mkdir linux-practice
```

### Terminal Çıktısı

![mkdir komutu çıktısı](images/mkdir.png)

### Açıklama

Bu komut ile `linux-practice` isimli yeni bir klasör oluşturdum.

`mkdir`, "make directory" ifadesinin kısaltmasıdır.

---

## 5. cd

`cd` komutu Linux dosya sistemi içerisinde farklı bir dizine geçmek için kullanılır.

### Kullandığım Komut

```bash
cd linux-practice
```

### Terminal Çıktısı

![cd komutu çıktısı](images/cd.png)

### Açıklama

Bu komut ile daha önce oluşturduğum `linux-practice` klasörünün içine girdim.

Daha sonra `pwd` komutunu kullanarak bulunduğum dizini kontrol ettim.

---

## 6. touch

`touch` komutu yeni ve boş bir dosya oluşturmak için kullanılabilir.

### Kullandığım Komut

```bash
touch notes.txt
```

### Terminal Çıktısı

![touch komutu çıktısı](images/touch.png)

### Açıklama

Bu komut ile `notes.txt` isimli boş bir dosya oluşturdum.

Daha sonra `ls` komutu ile dosyanın oluşturulduğunu kontrol ettim.

---

## 7. cp

`cp` komutu dosya veya klasörleri kopyalamak için kullanılır.

### Kullandığım Komut

```bash
cp notes.txt notes-copy.txt
```

### Terminal Çıktısı

![cp komutu çıktısı](images/cp.png)

### Açıklama

Bu komut ile `notes.txt` dosyasının bir kopyasını oluşturdum.

Yeni dosyanın adını `notes-copy.txt` olarak belirledim.

---

## 8. mv

`mv` komutu dosya ve klasörleri taşımak veya yeniden adlandırmak için kullanılır.

### Kullandığım Komut

```bash
mv notes-copy.txt backup.txt
```

### Terminal Çıktısı

![mv komutu çıktısı](images/mv.png)

### Açıklama

Bu örnekte `notes-copy.txt` dosyasının adını `backup.txt` olarak değiştirdim.

`mv` komutu farklı dizinler arasında dosya taşımak için de kullanılabilir.