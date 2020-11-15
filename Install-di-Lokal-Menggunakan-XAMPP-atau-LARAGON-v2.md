Langkah-langkahnya sama dengan Instalasi di cPanel, **kecuali** : 
1. Tanpa di compress lagi (zip)
2. Tanpa Upload

catatan : 

Wajib menambahkan folder **`storage`** di dalam folder **`public`**, agar tidak muncul error **> simbolic link** di akhir instalasi. Sebenarnya error ini terjadi karena pengecekan folder yang dilakukan ketika di cPanel, sedangkan kita melakukan instalasi di lokal yang struktur foldernya berbeda.
Jadi sebenarnya error di akhir instalasi tersebut bisa diabaikan. Namun agar terlihat lancar, bisa kita tambahkan langkah di atas (pembuatan folder)