---
title: picoCTF - findme
tags:
  - picoCTF
  - web-exploitation
---

# findme
> Category : Web Exploitation
> Difficulty : Medium
> Hints : 
> 1. any redirections?

![image](https://hackmd.io/_uploads/Skj7Upjtbx.png)

## Description
Help us test the form by submiting the username as `test` and password as `test!`
Additional details will be available after launching your challenge instance.

## Solving Steps
Jadi disini saat kita launch instance nya, kita akan diberi sebuah web dengan tampilan awal sebuah login form,

![image](https://hackmd.io/_uploads/HkUFw6itWe.png)

Kita bisa masukkan `test` sebagai username dan `test!` sebagai password untuk login, seperti yang dikatakan di deskripsi challenge.

Setelah login kita akan diberi tampilan search box seperti ini,

![image](https://hackmd.io/_uploads/rykB_aoF-x.png)

Pada page ini sebenarnya tidak ada hubungannya dan tidak ada fungsinya sama sekali.

Untuk dapatkan flagnya, pertama kita bisa buka webnya di burp suite browser dulu dan login seperti biasa. Lalu setelah login, kita bisa cek pada tab Proxy > HTTP History.

![image](https://hackmd.io/_uploads/r1Niu6iFZe.png)

Disini terlihat bahwa kita sudah 2 kali di redirect saat login.

Jika kita cek pada masing - masing URL redirect nya, kita akan mendapati bahwa id pagenya di encode dengan base64.

![image](https://hackmd.io/_uploads/HJgetpst-l.png)

![image](https://hackmd.io/_uploads/B1ilYTiF-g.png)

Kita tinggal Decode kedua id pada URL itu untuk dapatkan flagnya.
![image](https://hackmd.io/_uploads/B1M7Fajt-g.png)

### FLAG : picoCTF{proxies_all_the_way_3d9e3697}