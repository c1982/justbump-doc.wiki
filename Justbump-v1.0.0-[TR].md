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

- `feat`: (uygulama ile ilgili bir özellik geldiği zaman kullanılır)
- `fix`: (uygulamada bir hatayı düzelttiğiniz zaman kullanılır)
- `docs`: (dokümantasyon ile ilgili bir şeyler olduğu zaman)
- `style`: (kod ile alakalı format, stil veya imla hatalarını kapsar)
- `refactor`: (uygulamadaki kod iyileştirmelerinde kullanılır)
- `test`: (test eklendiğinde, silindiğinde veya değiştirildiğinde kullanılır)
- `chore`: (ıvır zıvır işlerle alakalı değişilikleri kapsar)

Referanslar:
- https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716
- https://www.conventionalcommits.org/
- https://seesparkbox.com/foundry/semantic_commit_messages
- http://karma-runner.github.io/1.0/dev/git-commit-msg.html

### Semantic Versionlama

Jusbump, otomatik oluşturduğu version numarasını gravatar'ın ve github'ın kurucularından Tom Preston-Werner'in  yazdığı Semantic Versioning (semver.org) dokümantasyonuna göre hesaplar.

Buna göre version arttırımı şuna göre gitmektedir.

```
major.minor.patch-prerelease+build
```

Örnek:

- 0.1.10-beta.1
- 1.10.1
- 2.5.18-RC.2+big-feature