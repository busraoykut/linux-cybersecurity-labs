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

---

## 9. cat

`cat` komutu bir dosyanın içeriğini terminal üzerinde görüntülemek için kullanılabilir.

### Kullandığım Komut

```bash
cat notes.txt
```

### Terminal Çıktısı

![cat komutu çıktısı](images/cat.png)

### Açıklama

Bu örnekte `notes.txt` dosyasının içeriğini terminal üzerinde görüntüledim.

`cat`, özellikle küçük metin dosyalarının içeriğini hızlı şekilde incelemek için kullanılabilir.

---

## 10. head

`head` komutu bir dosyanın başlangıç kısmını görüntülemek için kullanılır.

### Kullandığım Komut

```bash
head -n 3 notes.txt
```

### Terminal Çıktısı

![head komutu çıktısı](images/head.png)

### Açıklama

Bu komut ile `notes.txt` dosyasının ilk 3 satırını görüntüledim.

`-n 3` parametresi kaç satır görmek istediğimizi belirtir.

---

## 11. tail

`tail` komutu bir dosyanın son kısmını görüntülemek için kullanılır.

### Kullandığım Komut

```bash
tail -n 3 notes.txt
```

### Terminal Çıktısı

![tail komutu çıktısı](images/tail.png)

### Açıklama

Bu komut ile dosyanın son 3 satırını görüntüledim.

`tail` komutu özellikle sürekli güncellenen log dosyalarının son kayıtlarını incelemek için kullanışlıdır.

---

## 12. grep

`grep` komutu bir dosya veya metin içerisinde belirli bir kelime ya da deseni aramak için kullanılır.

### Kullandığım Komut

```bash
grep "ls" notes.txt
```

### Terminal Çıktısı

![grep komutu çıktısı](images/grep.png)

### Açıklama

Bu örnekte `notes.txt` dosyası içerisinde `ls` ifadesinin geçtiği satırı aradım.

`grep`, Linux üzerinde log analizi ve metin filtreleme işlemlerinde sık kullanılan araçlardan biridir.

### Siber Güvenlikte Kullanımı

`grep`, büyük log dosyaları içerisinden belirli olayları veya hata mesajlarını bulmak için kullanılabilir.

Örneğin:

```bash
grep "Failed" logfile.txt
```

komutu içerisinde `Failed` geçen satırları görüntüler.

---

## 13. rm

`rm` komutu dosyaları silmek için kullanılır.

### Kullandığım Komut

```bash
rm delete-me.txt
```

### Terminal Çıktısı

![rm komutu çıktısı](images/rm.png)

### Açıklama

Önce `delete-me.txt` isimli geçici bir dosya oluşturdum.

Daha sonra `rm` komutu ile bu dosyayı sildim ve `ls` komutu ile dosyanın artık bulunmadığını kontrol ettim.

`rm` komutu dosyaları kalıcı olarak silebildiği için dikkatli kullanılmalıdır.

## echo

`echo` komutu terminal ekranına metin yazdırmak veya bir çıktıyı dosyaya yönlendirmek için kullanılır.

### Kullandığım Komut

```bash
echo "Linux ogreniyorum."
```

### Terminal Çıktısı

![echo komutu çıktısı](images/echo-command.png)

### Açıklama

Bu örnekte `echo` komutunu kullanarak terminal ekranına bir metin yazdırdım.

`echo`, komut çıktılarının veya belirli metinlerin ekrana yazdırılmasında kullanılabilir. Ayrıca çıktı yönlendirme operatörleriyle birlikte kullanılarak dosyalara veri yazmak için de kullanılabilir.

### `>` ile Dosyaya Yazma

```bash
echo "Yeni satir" > echo-test.txt
```

`>` operatörü komutun çıktısını belirtilen dosyaya yönlendirir. Eğer dosya daha önce içerik barındırıyorsa mevcut içeriğin üzerine yazılır.

Örneğin:

```bash
cat echo-test.txt
```

çıktısı:

```text
Yeni satir
```

olur.

### `>>` ile Dosyanın Sonuna Ekleme

```bash
echo "Ikinci satir" >> echo-test.txt
echo "Ucuncu satir" >> echo-test.txt
```

`>>` operatörü mevcut dosya içeriğini silmeden yeni çıktıyı dosyanın sonuna ekler.

Dosyayı kontrol etmek için:

```bash
cat echo-test.txt
```

kullandım.

### Terminal Çıktısı

![echo yönlendirme örneği](images/echo-redirection.png)

### `>` ve `>>` Arasındaki Fark

- `>` mevcut dosya içeriğinin üzerine yazar.
- `>>` mevcut içeriği korur ve yeni veriyi dosyanın sonuna ekler.

Bu yönlendirme operatörleri Linux'ta komut çıktılarını dosyalara kaydetmek ve log benzeri metin dosyaları oluşturmak için sıkça kullanılabilir.