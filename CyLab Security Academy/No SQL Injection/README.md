---
title: picoCTF - No SQL Injection
tags:
  - picoCTF
  - web-exploitation
---

# <center>No SQL Injection</center>

> Platform/Event: picoCTF
> Category: Web Exploitation
> Difficulty: Medium

![image](https://hackmd.io/_uploads/Sk5QPrOQ-g.png)

**Description**

Can you try to get access to this website to get the flag?

You can download the source [here](https://artifacts.picoctf.net/c_atlas/37/app.tar.gz).

**Technical Report**

Saat kita buka webnya, terlihat kita diberi sebuah login page sederhana,

![image](https://hackmd.io/_uploads/SynwwHdQZx.png)

Kita akan mencoba melihat ke dalam source codenya untuk mencari tahu mekanisme dari login page ini,

```javascript=
// server.js

const userSchema = new mongoose.Schema({
  email: { type: String, required: true, unique: true },
  firstName: { type: String, required: true },
  lastName: { type: String, required: true },
  password: { type: String, required: true },
  token: { type: String, required: false, default: "{{Flag}}" },
});

app.post("/login", async (req, res) => {
      const { email, password } = req.body;

      try {
        const user = await User.findOne({
          email:
            email.startsWith("{") && email.endsWith("}")
              ? JSON.parse(email)
              : email,
          password:
            password.startsWith("{") && password.endsWith("}")
              ? JSON.parse(password)
              : password,
        });

        if (user) {
          res.json({
            success: true,
            email: user.email,
            token: user.token,
            firstName: user.firstName,
            lastName: user.lastName,
          });
        } else {
          res.json({ success: false });
        }
      } catch (err) {
        res.status(500).json({ success: false, error: err.message });
      }
    });
```

Dari kode tersebut kita bisa simpulkan bahwa:

- Flag akan diberikan pada token di response body.
- Pada endpoint /login, jika kredensial yang dikirimkan memiliki kurung kurawal ({}), server akan langsung parsing itu menjadi JSON dan tidak memvalidasi nya sama sekali.
- Jika user berhasil login token akan diberikan bersamaan dengan response body

Untuk solve soal ini kita bisa mulai dari membuka dan menangkap aktivitas HTTP request dan response menggunakan Burp Suite,

![image](https://hackmd.io/_uploads/rkZudHO7-l.png)

Setelah itu, kita bisa masukkan payload sederhana pada input email dan passwordnya,

`Payload: {"$ne":null}`

![image](https://hackmd.io/_uploads/Hkxs_B_XZg.png)


Setelah masuk dan mendapat dashboard admin, kita bisa lihat pada HTTP history di Burp Suite untuk mendapatkan flagnya,

![image](https://hackmd.io/_uploads/rkSh_rOXZx.png)

Flagnya dikirim dalam bentuk base64, kita akan decrypt untuk dapatkan plaintext flagnya,

![image](https://hackmd.io/_uploads/HJDpdHOmZe.png)

### Flag: picoCTF{jBhD2y7XoNzPv_1YxS9Ew5qL0uI6pasql_injection_67b1a3c8}