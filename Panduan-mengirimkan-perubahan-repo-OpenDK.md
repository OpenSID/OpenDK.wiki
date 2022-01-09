Siapa saja dapat mengirimkan perubahan script ke repository OpenDK di Github sebagai `pull request`.

Beberapa catatan:
* anda perlu mendaftar/registrasi di Github
* anda perlu mengerti dan memakai Git
* anda perlu membuat fork dari repository OpenSID
* anda perlu mengirimkan perubahan script melalui pull request di Github
* supaya mudah direview, batasi setiap pull request hanya untuk satu masalah atau issue (baca juga https://github.com/OpenSID/OpenDK/wiki/Cara-Ikut-Mengembangkan-OpenDK)

Materi di tautan berikut menjelaskan cara membuat fork and pull request:

* [Fork A Repo](https://help.github.com/articles/fork-a-repo/),
* [About pull requests](https://help.github.com/articles/using-pull-requests/)

Berikut ini adalah ringkasan langkah-langkah untuk membuat pull request, yang diambil dari kedua sumber di atas: 

1. Di Github, buat fork dari https://github.com/OpenSID/OpenSID (lihat contoh di langkah _Fork an example repository_ di https://help.github.com/articles/fork-a-repo/
1. Di komputer anda, install Git (lihat _Step 1_ di https://help.github.com/articles/fork-a-repo/)
1. Di komputer anda, buat clone dari fork yang telah anda buat (lihat _Step 2_ di https://help.github.com/articles/fork-a-repo/)
1. Atur supaya clone anda bisa di-sinkron-kan dengan https://github.com/OpenSID/OpenSID (lihat _Step 3_ di di https://help.github.com/articles/fork-a-repo/)
1. Di komputer anda, memakai Git, buat branch dari _master_, khusus untuk perubahan yang akan dilakukan
1. Lakukan perubahan di branch baru itu. Sesudah selesai, commit dan push ke repo fork anda di Github
1. Di Github, pergi ke repo fork anda, pilih branch baru anda dan klik _New pull request_ (lihat langkah _Initiating the pull request_ di https://help.github.com/articles/using-pull-requests/)
1. Periksa perubahan yang telah anda lakukan di branch baru itu (lihat langkah _Reviewing the pull request_ di https://help.github.com/articles/using-pull-requests/)
1. Setelah siap untuk dikirim, klik tombol _Create pull request_ (lihat langkah _Sending the pull request_ di https://help.github.com/articles/using-pull-requests/)

## Daftar Bacaan

1. Apa itu github? : https://youtu.be/cM-zpc8LUk0
2. Belajar GIT - version control system: https://youtu.be/R4BCPryXw80
3. Tutorial belajar git: https://www.petanikode.com/tutorial/git
1. https://git-scm.com/book/id/v1, Belajar Git berbahasa Indonesia
2. https://codesaya.com/git/, Tutorial Git dan Github berbahasa Indonesia
1. https://www.petanikode.com/github-workflow/, Github Workflow: Cara Berkontribusi di Proyek Open Source