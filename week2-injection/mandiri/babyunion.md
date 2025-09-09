# baby union

Link: https://dreamhack.io/wargame/challenges/984

## Step

### 1. Analyze `init.sql`

Menganalisis isi dari `init.sql` yang diberikan dan mencari informasi yang dapat dipakai untuk melakukan injection

### 2. Admin Login Attempt

Karena di `init.sql` ditemukannya 3 akun termasuk admin, dicoba untuk masuk ke akun admin tersebut

### 3. Injection Attempt via unsanitized UID in the Text Field

Mencoba untuk login ke admin tanpa menggunakan password yang benar dengan menggunakan `#`

### 4. Viewing full DB Schema

Injeksi `' union select table_name, null, null, null from information_schema.tables#` untuk melihat schema dari database tersebut dan ditemukannya hal menarik yakni `onlyflag`

### 5. View `onlyflag`'s detail

Injeksi `' union select column_name, null, null, null from information_schema.columns where table_name='onlyflag' #` dan ditemukannya flag

**Flag: DH{57033624d7f142f57f13c386672f0cbb016f5873}**

## Bukti Pengerjaan

![image](../assets/babyunion1.png)
![image](../assets/babyunion2.png)
![image](../assets/babyunion3.png)
![image](../assets/babyunion4.png)
![image](../assets/babyunion5.png)