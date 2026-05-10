# Hindari-penipuan-akun-ig
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulasi Keamanan Akun</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">
        <h2>Skenario Keamanan: DM Instagram</h2>
        <div class="chat-box">
            <div class="message incoming">
                <strong>Admin_Instagram_Official:</strong>
                <p>Halo, sistem kami mendeteksi aktivitas mencurigakan. Akun Anda akan dihapus dalam 10 menit. Masukkan kode OTP yang baru saja dikirim ke SMS Anda untuk verifikasi.</p>
            </div>
        </div>

        <p class="question">Apa yang akan kamu lakukan?</p>

        <div class="options">
            <button onclick="pilih(1)">1. Berikan kodenya agar akun tidak terhapus</button>
            <button onclick="pilih(2)">2. Blokir pengirim & aktifkan 2FA</button>
            <button onclick="pilih(3)">3. Tanya teman dulu lewat chat</button>
        </div>

        <div id="result" class="result-box hidden">
            <h3 id="result-title"></h3>
            <p id="result-text"></p>
            <button onclick="location.reload()" class="retry-btn">Coba Lagi</button>
        </div>
    </div>

    <script>
        function pilih(opsi) {
            const resultBox = document.getElementById('result');
            const title = document.getElementById('result-title');
            const text = document.getElementById('result-text');
            
            resultBox.classList.remove('hidden');

            if (opsi === 1) {
                title.innerText = "🚨 AKUN KAMU TERHACK!";
                title.style.color = "#d9534f";
                text.innerHTML = "Setelah kamu memberi kode, tiba-tiba kamu <strong>log out otomatis</strong>. Penipu mengganti email dan nomor HP-mu. Kamu kehilangan akses selamanya dan akunmu digunakan untuk menipu teman-temanmu.";
            } else if (opsi === 2) {
                title.innerText = "✅ KAMU AMAN!";
                title.style.color = "#5cb85c";
                text.innerHTML = "Langkah cerdas! Dengan memblokir, kamu memutus akses penipu. Dengan <strong>2FA</strong>, akunmu sekarang punya perisai ganda. Meskipun orang tahu kata sandimu, mereka tetap tidak bisa masuk.";
            } else if (opsi === 3) {
                title.innerText = "⚠️ RISIKO TERTUNDA";
                title.style.color = "#f0ad4e";
                text.innerHTML = "Temanmu belum tentu membalas dengan cepat. Selama kamu menunggu, kamu mungkin merasa panik dan akhirnya malah mengirimkan kodenya. Dalam keamanan siber, <strong>kecepatan bertindak mandiri</strong> adalah kunci.";
            }
        }
    </script>
</body>
</html>
