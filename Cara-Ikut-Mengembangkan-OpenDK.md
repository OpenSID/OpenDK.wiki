## Siapa yang dapat membantu?

Siapa saja boleh membantu mengembangkan OpenDK.

Pemahaman teknologi yang anda perlukan tergantung dari tugas yang akan anda kerjakan. Teknologi yang digunakan di OpenDK mencakup:

* PHP menggunakan framework Laravel
* HTML
* CSS
* Database Mysql
* Javascript

Source code OpenSID dikelola di Github (https://github.com/OpenSID/OpenSID). Karena itu, untuk membuat kontribusi pada OpenDK, anda perlu juga menguasai:

* git
* Github

## Bagaimana caranya untuk ikut kontribusi?

Sebelum membuat kontribusi pelajari dulu aplikasinya. Install OpenSID dan pelajari pengoperasiannya. Pelajari source codenya dan pahami garis besar arsitekturnya.

Bergabung pada forum teknis OpenDK di https://opensid.slack.com. Anda dapat bergabung di forum itu melalui tautan ini: http://bit.ly/slack-opensid. Perkenalkan diri anda di forum itu dan ceritakan kontribusi apa yang akan anda lakukan. 

Siapkan tempat anda akan lakukan perubahan OpenSID:

* Buat _fork_ dari repo https://github.com/OpenSID/OpenDK
* _Clone fork_ anda di instalasi OpenDK lokal anda
* Siapkan editor yang akan anda gunakan untuk mengubah source code
* Siapkan _debugger_ untuk melacak terjadinya error

## Apa yang bisa anda kerjakan?

Daftar kutu/bugs dan usulan perbaikan OpenSID ada di https://github.com/OpenSID/OpenDK/issues. Daftar ini mencakup bukan hanya tugas-tugas fungsional yang berasal dari pengguna (seperti penambahan fitur baru), tetapi juga tugas-tugas teknis (seperti upgrade Laravel).

Issue fungsional diprioritaskan oleh Komunitas Open Desa. Issue yang diprioritaskan terdaftar di https://github.com/OpenSID/OpenDK/projects/1.

Programmer yang akan kontribusi dihimbau untuk mengerjakan dulu issue yang diprioritaskan. Tetapi tidak harus selalu begitu. Programmer boleh saja mengambil issue lain sesuai minat dan kemampuannya, untuk dikerjakan. 

Kalau programmer mempunyai usul perbaikan yang ingin mereka kerjakan, dan belum ada di daftar issue, silakan buat issuenya dulu.

Sebelum mengerjakan issue, yakinkan issue pilihan anda belum dikerjakan programmer lain. Lihat di comment di issue yang bersangkutan. Juga cek _pull request_ di https://github.com/OpenSID/OpenSID/pulls. Yakinkan belum ada _pull request_ untuk issue tersebut.

Biasanya, satu issue dikerjakan oleh satu programmer saja, supaya pengaturannya tidak menjadi rumit.

Setelah anda memilih issue untuk dikerjakan, beritahu bahwa anda akan mengerjakan suatu issue dengan cara berikut:

* tambahkan comment di issue yang bersangkutan
* beritahu forum teknis https://opensid.slack.com, di channel #general.  

## Bagaimana mengerjakan suatu issue?

Periksa issue yang akan dikerjakan. Yakinkan informasi yang dibutuhkan sudah lengkap. Kalau diperlukan informasi tambahan, anda perlu membuka dialog dengan pembuat issue dan juga dengan anggota POKJA Analisis Kebutuhan:
 
* Muat pertanyaan anda di comment di issue yang bersangkutan, dengan menambahkan mention pada pembuat issue. 
* Juga buat posting di https://www.facebook.com/groups/OpenDK/, meminta semua pengguna yang berkepentingan dengan issue itu untuk menjawab pertanyaan di issue.

Issue yang berdampak pada semua pengguna, misalnya mengubah informasi yang ditampilkan pada suatu menu atau laporan, biasanya perlu disepakati dulu oleh Komunitas OpenDesa sebelum dikerjakan.

Yakinkan git anda sudah mengambil dari _branch_ _master_ yang terkini. Buat git _branch_ baru sebelum mengerjakan issuenya.

Ikuti praktik terbaik dalam koding anda. 

Turuti aturan penulisan script yang diuraikan di [[Aturan Penulisan Script]].

Kalau issue yang dikerjakan memerlukan perubahan database, buatkan migrasi database seperti dijelaskan di [[Menambah Migrasi Database]].

Lakukan testing secara saksama sebelum koding anda bisa dianggap selesai.

## Bagaimana mengirimkan script ke OpenDK?

Setelah pengerjaan issue sudah rampung, _branch_ anda bisa dikirimkan ke repository OpensID di github sebagai _pull request_.

Cara membuat _pull request_ dijelaskan di [[Panduan-mengirimkan-perubahan-repo-OpenDK]].

## Bagaimana kalau anda pemula?

Sebagai pemula, anda dapat memilih issue yang mempunyai label 'bug' atau 'bagus sbg issue pemula' -- karena biasanya issue tersebut lebih mudah.

### Daftar Bacaan

* [Mengenal Git](http://bit.ly/2rErXRt), oleh Anggie Bratadinata
* [Bagaimana berkontribusi pada proyek open source](https://bertzzie.com/post/16/bagaimana-berkontribusi-pada-proyek-open-source)
* [Tutorial Git dan Github](https://codesaya.com/git/)

