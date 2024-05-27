##  Perintah Dasar
Disarankan untuk membiasakan diri menggunakan CLI untuk lebih menghapal command dan biasanya CLI membuat operasi lebih cepat. Untuk latihan perintah dasar silahkan mempelajari beberapa resource berikut:

* [try.github.io](https://try.github.io/)
* [Getting git right](https://www.atlassian.com/git)
* [Learning git branching](https://learngitbranching.js.org/)
* [Dokumentasi resmi](https://git-scm.com/doc)
* [Gitlab University](https://docs.gitlab.com/ee/university/README.html)

### Jika memang GUI lebih mudah, maka disarankan untuk memakai Git Client yang sudah umum seperti berikut:

* [SourceTree](https://www.sourcetreeapp.com/)
* [Gitkraken](https://www.gitkraken.com/)
* [dan banyak lagi](https://git-scm.com/downloads/guis)


### Beberapa aturan umum yang diberlakukan untuk penggunaan dan pengelolaan repository di setiap project adalah sebagai berikut:

Setiap project minimal memiliki 1 repository dan boleh terdiri dari banyak repository jika dibutuhkan
Gunakan commit message yang mudah dimengerti dan relevan dengan apa yang di commit. Usahakan commit file sesuai dengan konteks commit.

`>>> bad
`
`$ git commit -m "fix"
`

`>>> good
`
`$ git commit -m "fix failed upload file in resource post"`


## Aturan Branching & Merge Request

* Branch master: untuk production
* Branch staging: untuk kebutuhan staging / client demo (jika dibutuhkan)
* Branch develop: untuk daily development & testing QA
* Branch feature/[feature-name]: untuk development fitur
* Branch fix/[fix-what]: untuk bug fix fitur tertentu di branch develop atau staging
* Branch: hotfix/[hotfix-what]: untuk hotfix bug di branch master atau production
* Branch refactor/[refactor-what]: branch support untuk refactor code
* Branch enhancement/[enhancement-what]: untuk enhancement minor pada suatu fitur.

### Selalu gunakan Merge Request untuk proses merge antar branch.

Manfaatkan branch secara spesifik untuk satu topik, hindari mengerjakan sesuatu di luar konteks branch aktif yang sedang dikerjakan.
Selalu delete branch (terutama branch support) yang sudah di merge atau sudah tidak digunakan. Baik di local atau di repository Gitlab.


