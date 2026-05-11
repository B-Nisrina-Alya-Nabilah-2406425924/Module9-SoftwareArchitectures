# Tutorial Modul 9 - Software Architectures

```
Nama : Nisrina Alya Nabilah
NPM : 2406425924
Kelas : AdvProg B
```

## Question Commit 1
**a. What is AMQP?**

AMQP adalah singkatan dari Advanced Message Queuing Protocol, yaitu protokol komunikasi yang digunakan oleh aplikasi untuk mengirim dan menerima pesan melalui message broker seperti RabbitMQ. Dalam tutorial ini, AMQP digunakan agar publisher dapat mengirim event ke RabbitMQ, lalu subscriber dapat mengambil dan memproses event tersebut.

**b. What does it mean? guest:guest@localhost:5672 , what is the first guest, and what
is the second guest, and what is localhost:5672 is for?**

guest:guest@localhost:5672 adalah bagian dari URL koneksi RabbitMQ. guest pertama adalah username, guest kedua adalah password, localhost berarti RabbitMQ berjalan di komputer lokal kita sendiri, dan 5672 adalah port AMQP yang digunakan RabbitMQ untuk komunikasi antarprogram.