# Database Schema

Link: https://juice-shop.herokuapp.com/#/score-board?categories=Injection&showDisabledChallenges=false 

## Step

### 1. Find Vulnerable API

Menggunakan 3rd party app seperti burpsuite untuk mencari API yang mungkin vulnerable terhadap attack dan ditemukannya di bagian search tepatnya `localhost:3000/rest/products/search?q=` dimana `q` merupakan query

### 2. Injeksi Payload UNION

Menggunakan UNION payload yang menunjukan schema dari database tersebut `asds')) UNION SELECT 1, 2, 3, 4, 5, 6, 7, 8, sql FROM sqlite_schema--`

## Bukti Pengerjaan

![image](../assets/DBSchema1.png)
![image](../assets/DBSchema2.png)
![image](../assets/DBSchema3.png)