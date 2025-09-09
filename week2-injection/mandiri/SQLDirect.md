# SQL Direct

Link: https://play.picoctf.org/practice/challenge/303?category=1&page=1&search=sql

## Step

### 1. Conencting to postgres server

Diberikan sebuah prompt dan juga password untuk masuk ke postgres server, saat masuk keluarlah tampilan seperti terminal biasa

### 2. Help Option

Menggunakan `help` lalu `/?` untuk melihat command-command yang dapat dilakukan lalu ditemukan bahwa `/d` dapat dipakai untuk mencari atau mendeskripsikan sebuah table 

### 3. Select the Flag

Ditemukan table flags lalu menggunakan query `select * from flags` untuk menunjukan flag yang asli

**Flag: picoCTF{L3arN_S0m3_5qL_t0d4Y_21c94904}**

## Bukti Pengerjaan

![image](../assets/SQLDirect1.png)
![image](../assets/SQLDirect2.png)
![image](../assets/SQLDirect3.png)