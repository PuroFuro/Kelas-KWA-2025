# No Sql Injection

Link: https://play.picoctf.org/practice/challenge/443?category=1&page=1&search=sql

## Step

### 1. Analyze `server.js`

Hal yang paling menarik disini merupaka login page yang mengecek apakah email ataupun password berawal dengan `{` atau berakhir dengan `}` yang dapat kita exploit dengan `{"$ne": null}`

### 2. Login Attempt

Setelah injeksi tadi, kita berhasil masuk ke admin page tetapi tidak ada hal atau isi yang menarik

### 3. Burpsuite to check server response

Di `server.js` tadi terlihat bahwa dari code, server nanti akan mengembalikan response dan salah satu response tersebut merupakan `token` dan kita dapat menggunakan burpsuite untuk mengecek token tersebut

### 4. Decrypting the Token

Token tersebut berisi sebuah tulisan yang tidak jelas tetapi berakhiran dengan `==` yang mungkin menandakan bahwa itu merupakan text `base64` dan saat didecrypt keluarlah flagnya

**Flag: picoCTF{jBhD2y7XoNzPv_1YxS9Ew5qL0uI6pasql_injection_25ba4de1}**

## Bukti Pengerjaan

![image](../assets/NoSQLInjection1.png)
![image](../assets/NoSQLInjection2.png)
![image](../assets/NoSQLInjection3.png)
![image](../assets/NoSQLInjection4.png)
![image](../assets/NoSQLInjection5.png)