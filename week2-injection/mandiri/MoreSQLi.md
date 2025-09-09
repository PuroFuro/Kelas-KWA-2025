# More SQLi

Link: https://play.picoctf.org/practice/challenge/358?category=1&page=1&search=sql

## Step

### 1. Testing the Inputs

Karena tidak diberikan source code maka dicoba langsung untuk input random dan didapatkan sebuah SQL query ` SELECT id FROM users WHERE password = '' AND username = ''`

### 2. Injection Attempt

Menggunakan `' OR 1=1; - //` untuk injeksi karena `1=1` selalu True dan kita dapat masuk ke dalam welcome page

### 3. Burpsuite to check server response

Karena tidak ada hal yang menarik maka kita cek response server menggunakan burpsuite dan didapatkannya sebuah flag 

**Flag: picoCTF{G3tting_5QL_1nJ3c7I0N_l1k3_y0u_sh0ulD_62aa7500}**

## Bukti Pengerjaan

![image](../assets/MoreSQLi1.png)
![image](../assets/MoreSQLi2.png)
![image](../assets/MoreSQLi3.png)
![image](../assets/MoreSQLi4.png)
![image](../assets/MoreSQLi5.png)