# No SQL DoS

Link: https://juice-shop.herokuapp.com/#/score-board?categories=Injection&showDisabledChallenges=false 

## Step

### 1. Find Vulnerable NoSQL API

Mencoba intercept menggunakan Burpsuite dan mendapatkan bagian yang vulnerable di review

### 2. Injeksi Payload di API

Memodifikasi dengan mengganti angka di API dengan `sleep()`

### 3. Unresponsive for specified duration

Server menjadi Unresponsive karena di-`sleep()` selama durasi yang diletakan

## Bukti Pengerjaan

![image](../assets/NoSQLDoS1.png)
![image](../assets/NoSQLDoS2.png)