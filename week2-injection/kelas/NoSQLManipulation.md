# No SQL DoS

Link: https://juice-shop.herokuapp.com/#/score-board?categories=Injection&showDisabledChallenges=false 

## Step

### 1. Find Vulnerable NoSQLMan API

Mencoba intercept menggunakan Burpsuite dan mendapatkan bagian yang vulnerable di review

### 2. Injeksi Payload di Burp

Menggunakan `$ne: null` yang berarti not equal null di bagian ID agar memilih semua ID yang tidak kosong dan mengganti message tersebut dengan yang kita inginkan 

```json
{
  "id": {"$ne": null},
  "message": "purplederg<3"
}
```

## Bukti Pengerjaan

![image](../assets/NoSQLMan1.png)
![image](../assets/NoSQLMan2.png)
![image](../assets/NoSQLMan3.png)
![image](../assets/NoSQLMan4.png)