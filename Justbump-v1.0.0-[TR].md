Justbump aracı gönderdiğiniz anlamsal commit (semantic commit) mesajlarını analiz ederek otomatik bir version numarası çıkartır ve repository'nin içindeki VERSION dosyasına yazar.

### Kurulum

https://github.com/apps/justbump adresinden "Install" butonuna basmanız yeterli.

### Konfigurasyon

Justbump herhangi bir konfigürasyon içermez.

### Kullanım

Justbump'ı github hesabınıza eklediğinizde justbump izin verilen repository'lerinizi izler. Kullanmaya başlamak için sadece semantic commit atmanız yeterlidir.

##### Semantic Commit Mesaj

Semantic commit mesajlarını kullanmayı alışkanlık haline getirmek sizi daha iyi bir programcı yapar. Bu basit ve etkili sistematik ile Justbump'ı kullanmaya başlayabilirsiniz.

#### örnek

```
feat: yeni acayip özellik eklendi
^--^  ^------------^
|     |
|     +-> Mesajın özeti
|
+-------> Mesajın tipi: chore, docs, feat, fix, refactor, style, test, ci, build
```

Örnekler:

- `fix`: tipi uygulamada bir hata düzeltmeye işaret etmelidir. Bu semantic versionlamada **PATCH**'e tekabul eder.
- `feat`: tipi uygulamaya yeni bir özellik eklendiğine işaret etmelidir. Bu semantic versionlamada **MINOR** alanına tekabul eder.
- `BREAKING CHANGE`: Uygulamada büyük bir değişimin olduğuna işaret etmelidir. Commit mesajın içinde geçmesi yeterlidir, herhangi bir tipe bağlı değildir. Bu semantic versionlamada **MAJOR** alanına tekbul eder.

Referanslar:
- https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716
- https://www.conventionalcommits.org/
- https://seesparkbox.com/foundry/semantic_commit_messages
- http://karma-runner.github.io/1.0/dev/git-commit-msg.html

### Semantic Versionlama

Jusbump, otomatik oluşturduğu version numarasını gravatar'ın ve github'ın kurucularından [Tom Preston-Werner](https://tom.preston-werner.com/)'in yazdığı Semantic Versioning ([semver.org](https://semver.org/)) dokümantasyonuna göre hesaplar.

Buna göre version arttırımı aşağıdaki formatta ilerlemektedir;

```
major.minor.patch-prerelease+build
```

Örnek:

- 0.1.10-beta.1
- 1.10.1
- 2.5.18-RC.2+big-feature

### İletişim

Oğuzhan YILMAZ - aspsrc@gmail.com