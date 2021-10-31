# Content version history
|Time|Ver|Author|Changes|
|:----------|:----------|:----------|:----------|
|12 - 09 -2021|V0.0|Sawitri FK.|Initial Document Core Gameplay|
|03 - 10 -2021|V0.1|Sawitri FK.|Penambahan fitur: save/load user progress (local)|
|03 - 10 -2021|V0.1|Sawitri FK.|Penambahan fitur: save/load user progress (cloud) & setup firebase analytics|


# 1. Introduction
Incremental Game merupakan sebuah permainan dimanan pemain bertujuan untuk melakukan upgrade setiap resource yang ada untuk selalu memajukan progressnya. Permainan ini dilakukan dengan cara melakukan tap layar pada koin untuk menghasilkan gold untuk memperkaya pemain.

## 1.1. Purpose & Objective
Incremental Game ditargetkan untuk pemain casual yang memiliki waktu yang singkat untuk bermain dan hanya untuk kesenangan sesaat. Targer utama dari permainan ini ialah mengumpulkan gold sebanyak mungkin.

## 1.2. Project Scope
Pada permainan ini memiliki beberapa fitur sebagai berikut:
* Auto Collect Resources
* Tap Collect Resouces
* Unlock dan Upgrade Resouce.
* Achievment saat unlock Resources
* Save local data
* Save cloud data

# 2. Technical Overview

## 2.1. Target System Requirements
* Platform/OS: Android 4.1 API level 16
* RAM: 512MB

## 2.2. Tools Used
|Users|Tool|Use|
|:----------|:----------|:----------|
|Programmer|Java SDK|Jdk_v1.80 and jre_v1.80|
|Programmer|Unity|Ver 2018.3.6f1|
|Programmer|Firebase|Ver 8.30|

## 2.3. Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine.

## 2.4. File Format
|Users|Tool|Use|
|:----------|:----------|:----------|
|Assets|.png|Image used in game|
|Audio|.mp3|Audio and music used in game|
|Code Scripts|.cs|Game script|

## 2.5. Technical Code
|Users|Tool|
|:----------|:----------|
|Platform|Android Mobile|
|Programming language|C#|

# 3. Technical Feature

## 3.1. Auto Colect Automatis
Pemain akan mendapatkan gold secara otomatis saat permainana berlangsung tanpa perlu melakukan tap layar. Pemain akan mendapatkan sejumlah gold dalam setiap detik.

### 3.1.1. Solution 1
Membuat script fungsi ColectPerSecond didalam class Game Manager. Dimana gold akan bertambah setiap detik selama permainan berlangsung.

### 3.1.2. Selected Implementation
Solution 1 dipakai karena lebih memudahkan developer dalam mengatur waktu serta jumlah gold yang akan ditambahkan.

## 3.2. Tap to Collect Gold
Pemain akan mendapatkan sejumlah gold dengan melakukan tap pada layar bergambar koin. Dimana gold yang didapat pemain dengan melakukan tap lebih besar (sesuai resources) disbanding collect automatis

### 3.2.1. Solution 1  
Membuat script fungsi CollectByTap pada Game Manager. Gold akan bertambah apabila pemain melakukan tap pada wilayah yang ditentukan dan Gold yang akan didapatkan sesuai dengan resources yang aktif atau yang telah dibuka.

### 3.2.2. Selected Implementation
Solution 1 dipakai karena developer dapat mengatur dengan bebas gold yang didapat dari melakukan pengecekan terhadap resources yang aktif. Juga dengan script ini kita dapat memanggil fungsi untuk menampilkan text yang berisi jumlah gold yang didapat saat melakukan tap.

## 3.3. Upgrade Level dan Unlock Resouces
Pemain akan dapat melakukan upgrade resource dengan syarat gold yang dimiliki pemain telah mencukupi resource tersebut.

### 3.3.1. Solution 1  
Membuat script ResourcesController dimana pada fungsi tersebut mengatur Resource yang akan dibuka dan bayaran untuk melakukan upgrade.

### 3.3.2. Selected Implementation
Solution 1 dipakai karena developer menggunakan banyak fungsi yang saling membutuhkan dan saling memanggil satu sama lain.

## 3.4. Achievment
Memunculkan pop-up pada saat pemain membuka resources baru dapa permainan

### 3.4.1. Solution 1  
Membuat UI untuk menampilkan pop-up saat dilakukannya upgrade. Dimana fungsi untuk memunculkan pop-up tersebut diatur dalam script AchievmentController.

### 3.4.2. Selected Implementation
Solution 1 dipakai karena developer akan memanggil script AchievmentController pada script ResourceController pada saat unlock resources

## 3.5. Save data local
Menyimpan data pada device local.

### 3.5.1. Solution 1  
Menggunakan PlayerPrefs yang merupakan class dari unity yang digunakan untuk menyimpan data, seperti menyimpan highscore, ataupun game session untuk berpindah dari 1 scene ke scene lainnya

### 3.5.2. Selected Implementation
Solution 1 dipakai karena pengerjaannya lebih mudah karena menggunakan class yang disediakan unity.

## 3.6. Save data cloud
Menyimpan data pada cloud.

### 3.6.1. Solution 1  
Menggunakan Firebase dimana akan mendapatkan file JSON yang kemudian data yang didapat dikonversikan  agar mendapatkan session sebelumnya.

### 3.6.2. Selected Implementation
Solution 1 dipakai karena firebase merupakan layanan yang mudah digunakan oleh pemula dan dapat diakses secara gratis.


# 2. Technical Design

## 2.1. Class Diagram
![Class Diagram drawio](https://user-images.githubusercontent.com/49214794/139586859-923f6b0f-a201-4e81-941e-65df3d6ee9ad.png)

## 2.2. Activity Diagram
![activity diagram-Page-1 drawio (1)](https://user-images.githubusercontent.com/49214794/139586801-6538082a-d828-4d3d-b341-812d18ee03c7.png)


# 4. Administrative Data

## 4.1. Cloud Storage
|Item|Value|Note|
|:----------|:----------|:----------|
|Cloud Save|Firebase||
|Project Name|DILo - Incremental Game||
|Project ID|dilo---incremental-game-60a23||
|Project Number|282341826474||
|Email|sawitrifinak@gmail.com||


# 5. Reusable Codes

## 5.1. Data Manager

### 5.1.1. Description
Modul ini digunakan untuk mengimplementasikan penyimpanan berbasis clouddan . Dalam modul ini di terdiri fungsi untuk menentukan penyimpanan dilakukan secara local atau disimpan melalui firebase.
Modul ini terdiri dari class bernama UserDataManager.cs

### 5.1.2. How to Use
Saat dilakuakn penyimpanan dari session pemain ke cloud ataupun local, dapat dipanggil modul tersebut. Terutama pada fungsi save(), bila fungsi tersebut bernilai true maka akan disimpan melalui cloud

