Menggunakan SSH sebagai alternatif autentikasi. Sekali diatur, kamu tidak perlu memasukkan token atau password lagi setiap kali push
* ls ~/.ssh
* ssh-keygen -t rsa -b 4096 -C "email@example.com" (kemudian enter saja sampai selesai)
* cat ~/.ssh/id_rsa.pub
Salin output dari perintah tersebut. Kemudian, tambahkan SSH key ke akun GitHub kamu:
  > Masuk ke akun GitHub.
  > Buka [Settings](https://github.com/settings/profile).
  > Di sidebar, pilih SSH and GPG keys.
  > Klik New SSH key.
  > Paste key yang tadi kamu salin di kotak yang disediakan, lalu klik Add SSH key.

* git remote set-url origin git@github.com:ayekgun/whatsapp_blast.git (sesuikan repository)
* git push origin main (sesuaikan branch)