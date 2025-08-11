
# Dokumentasi JSON Web Token (JWT)

## Apa itu JWT?
JSON Web Token (JWT) adalah standar untuk mengirimkan data secara aman dalam format JSON yang terenkode dan ditandatangani secara digital. 
JWT biasanya digunakan untuk proses autentikasi dan otorisasi, terutama di sistem **API**, **mobile app**, atau **microservices**.

---

## Struktur JWT
JWT terdiri dari tiga bagian yang dipisahkan oleh titik (`.`):

1. **Header** - berisi tipe token dan algoritma signing, misalnya:
    ```json
    {
      "alg": "HS256",
      "typ": "JWT"
    }
    ```
2. **Payload** - berisi data (claims) yang ingin dikirimkan, misalnya:
    ```json
    {
      "user_id": 123,
      "role": "guru",
      "exp": 1699999999
    }
    ```
3. **Signature** - hasil signing dari `Header + Payload` menggunakan secret key.

Contoh JWT:
```
xxxxx.yyyyy.zzzzz
```

---

## Cara Kerja JWT dalam Login
1. User mengirim username dan password ke server.
2. Server memverifikasi kredensial, lalu membuat JWT berisi data user dan tanggal kedaluwarsa.
3. JWT dikirim ke client (browser/mobile app) dan disimpan (biasanya di **localStorage** atau **cookie**).
4. Setiap request berikutnya, client mengirimkan JWT di **Authorization Header**:
    ```
    Authorization: Bearer <token>
    ```
5. Server memverifikasi tanda tangan JWT untuk memastikan keaslian dan validitasnya.

---

## Kelebihan JWT
- **Stateless**: Tidak perlu menyimpan data sesi di server.
- **Skalabilitas**: Mudah digunakan di banyak server tanpa sinkronisasi sesi.
- **Cepat**: Verifikasi hanya memerlukan pengecekan tanda tangan, tidak query ke database (opsional).

## Kekurangan JWT
- **Tidak bisa dibatalkan secara langsung**: Jika token sudah terbit, tetap valid sampai expired kecuali dibuat sistem revoke.
- **Ukuran besar**: Token cenderung lebih besar dibandingkan session ID biasa.
- **Keamanan ekstra diperlukan**: Harus disimpan dengan aman di client untuk mencegah pencurian token.

---

## Perbandingan JWT vs Session Biasa

| Aspek | Session Biasa | JWT |
|-------|--------------|-----|
| Cara Simpan Sesi | Server simpan data sesi, client simpan `sessionId`. | Semua data sesi ada di token, disimpan di client. |
| Kecepatan Verifikasi | Perlu query data sesi dari server. | Verifikasi tanda tangan langsung. |
| Penyimpanan Data | Aman di server. | Bisa dibaca client (base64), tapi tidak bisa diubah tanpa kunci. |
| Pembatalan Sesi | Mudah (hapus data di server). | Sulit tanpa sistem revoke. |
| Skalabilitas | Perlu sinkronisasi antar server. | Tidak perlu sinkronisasi. |
| Ukuran Data | Kecil. | Lebih besar. |
| Kompleksitas | Mudah. | Lebih rumit. |
| Cocok untuk | Website sederhana, 1 server. | API, mobile app, microservices. |

---

## Contoh Kasus di Sistem Rapor Sekolah

- **Session Biasa** cocok jika:
  - Hanya 1 server dan 1 portal web.
  - Tidak ada aplikasi mobile.

- **JWT** cocok jika:
  - Ada portal web guru & siswa terpisah.
  - Ada aplikasi mobile.
  - Sistem dirancang untuk scaling ke banyak server.

---

## Contoh Implementasi Singkat (Node.js + Express)

```javascript
const jwt = require('jsonwebtoken');
const express = require('express');
const app = express();

app.use(express.json());

const SECRET_KEY = 'rahasia-super-aman';

// Login endpoint
app.post('/login', (req, res) => {
    const { username, password } = req.body;
    
    // Verifikasi user (contoh hardcode)
    if (username === 'guru' && password === '1234') {
        const token = jwt.sign({ username, role: 'guru' }, SECRET_KEY, { expiresIn: '1h' });
        res.json({ token });
    } else {
        res.status(401).json({ message: 'Login gagal' });
    }
});

// Middleware verifikasi token
function authenticateToken(req, res, next) {
    const authHeader = req.headers['authorization'];
    const token = authHeader && authHeader.split(' ')[1];
    
    if (!token) return res.sendStatus(401);
    
    jwt.verify(token, SECRET_KEY, (err, user) => {
        if (err) return res.sendStatus(403);
        req.user = user;
        next();
    });
}

// Protected route
app.get('/rapor', authenticateToken, (req, res) => {
    res.json({ message: 'Data rapor rahasia', user: req.user });
});

app.listen(3000, () => console.log('Server berjalan di port 3000'));
```

---

## Catatan Keamanan
- Selalu gunakan **HTTPS** untuk mencegah pencurian token.
- Gunakan **refresh token** untuk memperpanjang sesi dengan aman.
- Simpan token di **HTTP-only cookie** jika memungkinkan untuk mengurangi risiko XSS.
