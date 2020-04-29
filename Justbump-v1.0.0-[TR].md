Justbump aracı, gönderdiğiniz anlamsal commit (semantic commit) mesajlarını analiz ederek otomatik versiyon numarası oluşturur veya arttırır. Oluşturduğu versiyon bilgisini repository içinde VERSION dosyasına commit eder.

### Kurulum

https://github.com/apps/justbump adresinden "Install" butonuna basmanız yeterli.

### Konfigürasyon

Justbump herhangi bir konfigürasyon içermez.

### Kullanım

Justbump'ı kullanmak için Semantic Commit veya Conventional Commits denilen belirli kurallar çerçevesinde hareket etmeniz yeterlidir. Justbump bu kurallara göre projenizin versiyonunu hesaplar ve ilerletir.

##### Semantic Commit Mesaj

Semantic Commit mesajlarını kullanmayı alışkanlık haline getirmek sizi daha iyi bir programcı yapar. Günümüzde bu basit ve etkili sistematik neredeyse Continuous Integration'ın başını temsil eder.

#### örnek

```
feat: yeni acayip özellik eklendi
^--^  ^------------^
|     |
|     +-> Mesajın özeti
|
+-------> Mesajın tipi: chore, docs, feat, fix, refactor, style, test, ci, build
```

- `fix`: tipi uygulamada bir hata düzeltmeye işaret etmelidir. Bu semantic versionlamada **PATCH**'e tekabul eder.
- `feat`: tipi uygulamaya yeni bir özellik eklendiğine işaret etmelidir. Bu semantic versionlamada **MINOR** alanına tekabul eder.
- `BREAKING CHANGE`: Uygulamada büyük bir değişimin olduğuna işaret etmelidir. Commit mesajın içinde geçmesi yeterlidir, herhangi bir tipe bağlı değildir. Bu semantic versiyonlamada **MAJOR** alanına tekabul eder.

Örnekler:

Breaking change;

```
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

Kapsam ile birlikte yeni özellik;

```
feat(lang): add polish language
```

Referanslar:

- https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716
- https://www.conventionalcommits.org/
- https://seesparkbox.com/foundry/semantic_commit_messages
- http://karma-runner.github.io/1.0/dev/git-commit-msg.html

### Semantic Versiyonlama

Justbump, otomatik oluşturduğu versiyon numarasını gravatar'ın ve github'ın kurucularından [Tom Preston-Werner](https://tom.preston-werner.com/)'in yazdığı Semantic Versioning ([semver.org](https://semver.org/)) dokümantasyonuna göre hesaplar.

Buna göre versiyon arttırımı aşağıdaki biçimde ilerlemektedir;

```
major.minor.patch-prerelease+build
```

Örnek:

- 0.1.10-beta.1
- 1.10.1
- 2.5.18-RC.2+big-feature

### İletişim

Oğuzhan YILMAZ - aspsrc@gmail.com