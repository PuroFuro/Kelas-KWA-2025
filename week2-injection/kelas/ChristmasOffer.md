# Christmas Offer

Link: https://juice-shop.herokuapp.com/#/score-board?categories=Injection&showDisabledChallenges=false 

## Step

### 1. Find Vulnerable API

Mencoba intercept menggunakan Burpsuite di bagian login untuk melihat dan menganalisis request dan cara untuk attack

### 2. Injeksi Payload UNION

Menggunakan UNION payload yang menunjukan items yang telah didelete dari database tersebut `asds')) UNION SELECT * FROM PRODUCTS WHERE deletedAt IS NOT NULL--`

### 3. Manipulasi Cart menggunakan Burpsuite

Kita dapat menggunakan Intercept disaat kita menekan opsi `add to cart` oleh Burp dan mengganti request yakni ID diubah menjadi `10` yakni ID Christmas item tersebut

## Bukti Pengerjaan

![image](../assets/Christmas1.png)
![image](../assets/Christmas2.png)
![image](../assets/Christmas3.png)