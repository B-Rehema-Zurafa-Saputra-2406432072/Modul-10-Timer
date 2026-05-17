## Experiment 1.2
![alt text](assets/experiment1.2.png)
Penjelasan: Ketika memanggil fungsi spawner.spawn(...), program tidak langsung mengeksekusi isi dari async block tersebut. Yang terjadi adalah program membungkus async block (yang merupakan sebuah Future) ke dalam sebuah struktur Task, lalu mengirimkannya ke dalam channel antrian (message queue) milik executor.

Karena sifatnya yang asynchronous dan non-blocking, main thread tidak akan berhenti untuk menunggu task tersebut selesai. Oleh karena itu, thread utama langsung melompat ke baris kode selanjutnya dan mencetak "Rehema's Komputer: hey hey".

Kedua pesan howdy dan done baru akan diproses dan dicetak ketika memanggil metode executor.run(). Pada saat inilah executor secara aktif mengambil task yang sudah mengantri dari channel dan melakukan polling (menjalankan future) hingga task tersebut benar-benar selesai.

## Experiment 1.3
### Multiple Spawn
![alt text](assets/experiment1.3-1.png)
Penjelasan: Ketika kita melakukan multiple spawn (mendaftarkan beberapa task sekaligus), kita memasukkan beberapa future ke dalam antrian eksekusi. Karena menggunakan pendekatan asynchronous dan arsitektur non-blocking, task-task ini dijalankan secara konkuren.

Saat sebuah task sedang menunggu (awaiting TimerFuture selama 2 detik), executor tidak menghentikan (memblokir) thread sepenuhnya. Executor akan beralih (context switch) untuk mengeksekusi task "howdy" lainnya yang ada di dalam antrean. Hasilnya, total waktu tunggu untuk menyelesaikan ketiga task tersebut secara bersamaan tetap sekitar 2 detik, bukan 6 detik (jika berjalan sinkron/berurutan).
### Removing Drop
Infinite Loop:
![alt text](assets/experiment1.3-2.png)
Force Stop (Ctrl+C)
![alt text](assets/experiment1.3-3.png)
Penjelasan: Jika kita menghapus atau melakukan comment pada baris drop(spawner), program tidak akan berhenti setelah mencetak semua pesan "done!".

Fungsi executor.run() menggunakan loop while let Ok(task) = self.ready_queue.recv(). Metode recv() pada channel ini bersifat blocking; ia akan terus menunggu sampai ada pesan/task baru yang masuk, atau sampai channel pengirimnya ditutup. Melakukan drop pada spawner berfungsi untuk memberi tahu executor bahwa proses telah selesai dan tidak akan ada lagi task baru yang masuk.  

Tanpa drop(spawner), fungsi main akan terus memegang koneksi ke Sender (spawner). Akibatnya, channel penerima (receiver) di dalam executor mengira masih akan ada task yang dikirimkan, sehingga executor.run() terus menunggu tanpa batas waktu (infinite wait).