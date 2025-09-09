# SQLiLite

Link: https://play.picoctf.org/practice/challenge/304?category=1&page=1&search=sql

## Step

### 1. Testing the Inputs

Karena tidak diberikan source code maka dicoba langsung untuk input random dan didapatkan sebuah SQL query `SELECT * FROM users WHERE name='' AND password=''`

### 2. Injection Attempt

Mencoba menggunakan `'--` dan ternyata kita dapat masuk ke dalam welcome page

### 3. Inspect

Dari hint yang diberi langsung dicoba untuk menggunakan Inspect Element dan ditemukan sebuah hidden text yang berisi flag tersebut

**Flag: picoCTF{L00k5_l1k3_y0u_solv3d_it_ec8a64c7}**

## Bukti Pengerjaan

![image](../assets/SQLiLite1.png)
![image](../assets/SQLiLite2.png)
![image](../assets/SQLiLite3.png)
![image](../assets/SQLiLite4.png)