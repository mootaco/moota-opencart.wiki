#### Minimum Requirements

- PHP version: `5.6.0`
- Opencart version: `1.7.*`

#### Instalasi

Plugin Moota untuk Opencart `1.7.*`.

1. Unduh versi terbaru file `mootapay.ocmod.zip`
  [disini](https://github.com/mootaco/moota-opencart/releases/latest)

2. Masuk ke admin Opencart anda, lalu masuk ke menu:  
    `Extensions > Installer`  
    lalu klik `Upload`

    ![Extensions > Installer](https://i.imgur.com/krR63gx.png)

3. Pilih file `mootapay.ocmod.zip` yang baru anda unduh, lalu tunggu sebentar

    ![Unggah mootapay.ocmod.zip](https://i.imgur.com/i4gORKo.png)

4. Instalasi seharusnya berjalan dengan lancar, ketika selesai,  
   tampilan ini seharusnya muncul

   ![Instal selesai](https://i.imgur.com/20jVX0Q.png)
   
    Plugin ini akan memunculkan dua `extension` pada halaman admin,  
    dengan tipe:
      - Payment
      - Order Totals

5. Buka menu `Extensions > Extensions` melalui sidebar

    ![Extensions > Extensions](https://i.imgur.com/5TG8ip1.png)

6. Pilih tipe extension: `Payment`

  ![Extensions > Extensions](https://i.imgur.com/jFFI76R.png)

7. Temukan ekstensi Moota Pay, dengan mencari kata kunci: `moota`,  
   lalu tekan tombol `Install`

    ![Instal selesai](https://i.imgur.com/Jj9FzS3.png)

8. Pilih tipe extension: `Order Totals`

  ![Extensions > Extensions](https://i.imgur.com/L2HjWb2.png)

9. Temukan ekstensi `Moota Pay: Kode Unik`, dengan mencari kata kunci: `moota`,  
   lalu tekan tombol `Install`

    ![Instal selesai](https://i.imgur.com/oDsNqSQ.png)

#### Konfigurasi

1. Buka menu `Extensions > Extensions` melalui sidebar

    ![Extensions > Extensions](https://i.imgur.com/5TG8ip1.png)

2. Pilih tipe extension: `Payment`

    ![Extensions > Extensions](https://i.imgur.com/jFFI76R.png)

3. Temukan ekstensi Moota Pay, dengan mencari kata kunci: `moota`,  
   lalu tekan tombol `Edit`

    ![Edit](https://i.imgur.com/iCbZzkB.png)

4. Anda hanya perlu merubah setting `*API Key`, dan API Key ini dapat anda  
   temukan di: https://app.moota.co/settings?tab=api,  
   setelah anda selesai, tekan tombol `Save` pada pojok kanan atas

    ![API Key](https://i.imgur.com/1pHAeGP.png)

---

#### Penjelasan
Saat ini Plugin Moota Opencart hanya dapat meng-handle ketika ada transaksi  
keuangan baru pada sistem Moota (Push Notification), tetapi untuk kedepannya  
akan ada penambahan berbagai fitur lainnya.
