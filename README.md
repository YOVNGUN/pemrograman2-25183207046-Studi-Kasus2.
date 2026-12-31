# pemrograman2-25183207046-Studi-Kasus2.
- **Nama:** Yovika Anggun Dharmahita Djatmiko
- **NIM:** 25183207046
- **Kelas:** PTI 3A

# cara menjalankan program
- membuka software NetBeans
- membuat class public interface Pembayaran dengan method: void bayar(int jumlah). 
- membuat class Tunai dan EWallet sebagai imprements Pembayaran dengan method bayar menampilkan pesan pembayaran tunai maupun ewallet beserta jumlahnya.
- membuat MainClass untuk objek Tunai dan EWallet bertipe Pembayaran, lalu memanggil method bayar.

# output
<img width="389" height="131" alt="image" src="https://github.com/user-attachments/assets/99120aff-d2e2-4036-85ee-14f48a889165" />

# menjawab pertanyaan
1. Apa fungsi interface Pembayaran pada program ini?
- Menjadi kontrak atau standar method bayar(int jumlah) yang wajib dipenuhi setiap metode pembayaran. Dengan begitu, kode pemanggil cukup bergantung pada tipe Pembayaran tanpa terikat pada detail implementasi Tunai atau EWallet.

2. Apa yang terjadi jika class Tunai tidak membuat method bayar?
- Akan terjadi compile error karena Tunai mendeklarasikan implements Pembayaran, tetapi tidak memenuhi seluruh kontrak method yang ada di interface tersebut (kecuali jika Tunai sendiri dijadikan abstract class).
