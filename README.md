## Experiment 1.2
![alt text](assets/experiment1.2.png)
Penjelasan: Ketika memanggil fungsi spawner.spawn(...), program tidak langsung mengeksekusi isi dari async block tersebut. Yang terjadi adalah program membungkus async block (yang merupakan sebuah Future) ke dalam sebuah struktur Task, lalu mengirimkannya ke dalam channel antrian (message queue) milik executor.

Karena sifatnya yang asynchronous dan non-blocking, main thread tidak akan berhenti untuk menunggu task tersebut selesai. Oleh karena itu, thread utama langsung melompat ke baris kode selanjutnya dan mencetak "Rehema's Komputer: hey hey".

Kedua pesan howdy dan done baru akan diproses dan dicetak ketika memanggil metode executor.run(). Pada saat inilah executor secara aktif mengambil task yang sudah mengantri dari channel dan melakukan polling (menjalankan future) hingga task tersebut benar-benar selesai.