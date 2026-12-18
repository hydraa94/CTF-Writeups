---
title: TryHackMe Brute It Challenge | Full Walkthrough
tags: [Boot2Root, Linux, TryHackMe, Web Exploitation]

---

# TryHackMe Brute It Challenge | Full Walkthrough

> Description: Learn how to brute, hash cracking and escalate privileges in this box!
> Difficulty: Easy
> Room URL: [TryHackMe Brute It Room](https://tryhackme.com/room/bruteit)

## Task 1: About This Box

> [!Important]
> In this box you will learn about:
>
> * Brute-force
> * Hash cracking
> * Privilege escalation

Connect to the TryHackMe network and deploy the machine.

**No answer needed**

---

## Task 2: Reconnaissance

> [!Important]
> Before attacking, let's gather information about the target.

### Q1: How many ports are open?
Disini kita akan melakukan port scanning untuk melihat port apa saja yang terbuka beserta informasi detail mengenai port yang terbuka.
```bash
nmap -sCV -O -A -T5 <machine_ip> -oN <filename_result>.txt
```
![image](https://hackmd.io/_uploads/S1AsEOimbx.png)

 Kita dapat informasi ada 2 port yang terbuka disini yaitu
 - Port 22 -> SSH
 - Port 80 -> HTTP

#### Answer: 2

### Q2: What version of SSH is running?
Dari hasil nmap pertama kita, kita dapat informasi bahwa SSH yang dijalankan adalah `OpenSSH 7.6p1`.

![image](https://hackmd.io/_uploads/rktQU_oQ-x.png)

#### Answer: OpenSSH 7.6p1

### Q3: What version of Apache is running?
Kita juga dapat informasi untuk pertanyaan ini dari hasil nmap pertama kita.
![image](https://hackmd.io/_uploads/H1ftI_imWe.png)

Kita dapat informasi bahwa versi Apache yang berjalan adalah `2.4.29`.

#### Answer: 2.4.29

### Q4: Which Linux distribution is running?
Kita dapat informasi ini pada hasil nmap pertama kita juga. (Udah intinya command yang diatas itu udah paling lengkap udah infonya.)
![image](https://hackmd.io/_uploads/rJHZw_sQZg.png)

#### Answer: Ubuntu

### Q5: What is the hidden directory?
Untuk temukan directory, kita coba lakukan directory busting. Disini saya akan gunakan tool [feroxbuster](https://github.com/epi052/feroxbuster) untuk melakukannya dengan cepat dan efisien.
```bash!
feroxbuster --url 'http://<machine_ip>' --wordlist <path/to/wordlist> --threads 100
```
![image](https://hackmd.io/_uploads/HkTAvuimZg.png)

Kita dapat informasi bahwa ada beberpa direktori dan file yang ada di website ini, dan salah satu direktori yang tersembunyi adalah `/admin`.

#### Answer: /admin

---

## Task 3: Getting a Shell
>[!Important]
>Find a form to get a shell on SSH.

### Q6: What is the user:password of the admin panel?
Jika kita masuk ke route `/admin` yang kita temukan, kita akan dimasuk pada sebuah login page untuk admin.
![image](https://hackmd.io/_uploads/rk00_usXbl.png)

Jika kita buka pada source codenya, kita akan temukan username adminnya disana.
![image](https://hackmd.io/_uploads/S15fKOsQWx.png)

Kita dapat usernamenya adalah admin. Selanjutnya kita akan brute force passwordnya menggunakan tool hydra.

```bash!
hydra -l admin -P <path/to/wordlist/> <machine_ip> http-post-form "/admin/:user=^USER^&pass=^PASS^:Username or password invalid"
```
![image](https://hackmd.io/_uploads/Hyx3K_j7Ze.png)

Dan kita sudah lengkap dapat username dan passwordnya yaitu `xavier`.

#### Answer: admin:xavier

### Q7: What is John's RSA private key passphrase?
Jika kita coba buka pada route `/admin/panel`
Kita akan dapat 2 hal, yaitu RSA Private Key, dan juga Flag untuk Q9.
![image](https://hackmd.io/_uploads/SyxlcdjQZg.png)
![image](https://hackmd.io/_uploads/By2z9_sXbx.png)

Kita download file itu dahulu, lalu kita extract hash dari private key yang diberikan menggunakan `ssh2john`.
```bash!
ssh2john id_rsa > id_rsa.hash
```
![image](https://hackmd.io/_uploads/rkPh5uoXWg.png)

Setelah itu kita crack hashnya dengan `johntheripper` untuk mendapatkan parafrasenya.
```bash!
john id_rsa.hash --wordlist=<path/to/wordlists>
```

![image](https://hackmd.io/_uploads/B1kfiusm-x.png)

#### Answer: rockinroll

### Q8: What is the user flag?
Kita bisa login ke SSH dengan user `john`. Menggunakan RSA Private key dan Passphrase yang kita dapatkan tadi.
Sebelum itu kita akan ganti permission untuk file `id_rsa`. Agar memenuhi standar permission dari private key SSH.
```bash!
chmod 600 id_rsa
```
![image](https://hackmd.io/_uploads/rJS2suoXbe.png)

Dan kita tinggal masuk ke SSHnya dan masukkan parafrase nya untuk dapat akses SSH.
```bash!
ssh -i id_rsa john@<machine_ip>
```
![image](https://hackmd.io/_uploads/Sy5TodsmZl.png)

Dan kita tinggal ambil flagnya,
![image](https://hackmd.io/_uploads/H1ox3OoXZx.png)

#### Answer: THM{a_password_is_not_a_barrier}

### Q9: What is the web flag?
Untuk flag pada pertanyaan ini sudah kita dapatkan dari route `/admin/panel`. Kita dapatkan ini sebelumnya di Q7.
![image](https://hackmd.io/_uploads/Byu72domWe.png)


#### Answer: THM{brut3_f0rce_is_e4sy}

---

## Task 4: Privilege Escalation
>[!Important]
>Now, we need to escalate our privileges.

### Q10: What is the root password?
Kita akan coba cek terlebih dahulu apakah ada binary yang dapat dijalankan dengan sudo tanpa menggunakan password.
![image](https://hackmd.io/_uploads/ryW8h_omWl.png)

Kita dapat menjalankan `cat`, yaitu command UNIX yang biasa digunakan untuk output isi file.
Kita akan lihat isi dari `/etc/shadow`. Yaitu file tempat dimana kumpulan hash untuk password - password disimpan.
![image](https://hackmd.io/_uploads/rJTo2djQ-e.png)

Kita dapatkan hashnya, kita simpan di local, lalu kita coba crack dengan hashcat dengan mode `sha512crypt`.
```bash!
echo "<root_pass_hash>" > rootpass.txt
hashcat -a 0 -m 1800 rootpass.txt </path/to/wordlist>
```
![image](https://hackmd.io/_uploads/BJjy6uoQWx.png)
![image](https://hackmd.io/_uploads/S1Qg6uj7-x.png)

Setelah menunggu beberapa lama (durasi cracking tergantung spesifikasi hardware) kita dapatkan plaintext dari hashnya yaitu `football`.
![image](https://hackmd.io/_uploads/rJ_STusmWg.png)

#### Answer: football

### Q11: What is the root flag?
Untuk dapatkan flag root, karena tadi di awal kita sudah tahu bahwa `cat`. Dapat di eksekusi dengan sudo tanpa password yang berarti kita bisa dapat root privilege dari cat, kita bisa langsung saja cat flagnya dengan itu.
```bash!
sudo /bin/cat /root/root.txt
```
![image](https://hackmd.io/_uploads/rkZ5ausQWe.png)

#### Answer: THM{pr1v1l3g3_3sc4l4t10n}





