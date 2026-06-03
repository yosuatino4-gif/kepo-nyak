<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ada pesan buat kamu... 💕</title>
    <style>
        * {
            box-sizing: border-box;
        }
        body {
            margin: 0;
            padding: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ffe5ec, #ffb3c1);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
        }
        .card {
            background: white;
            padding: 40px 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
            text-align: center;
            max-width: 400px;
            width: 90%;
            position: relative;
            z-index: 10;
            transition: all 0.3s ease;
        }
        .gif-container img {
            width: 150px;
            margin-bottom: 20px;
        }
        h1 {
            color: #ff4d6d;
            font-size: 24px;
            margin-bottom: 10px;
        }
        p {
            color: #590d22;
            font-size: 16px;
            margin-bottom: 30px;
            line-height: 1.5;
        }
        .btn-group {
            display: flex;
            justify-content: center;
            gap: 20px;
            position: relative;
            height: 50px;
        }
        button {
            padding: 12px 30px;
            font-size: 16px;
            font-weight: bold;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            transition: transform 0.2s;
        }
        #btn-mau {
            background-color: #ff4d6d;
            color: white;
            box-shadow: 0 4px 15px rgba(255, 77, 109, 0.4);
        }
        #btn-mau:active {
            transform: scale(0.95);
        }
        #btn-nggak {
            background-color: #6c757d;
            color: white;
            position: absolute;
            right: 50px; /* posisi awal */
        }
        /* Hati berjatuhan setelah klik Mau */
        .hati {
            position: absolute;
            color: #ff4d6d;
            animation: jatuh linear forwards;
            user-select: none;
            z-index: 1;
        }
        @keyframes jatuh {
            0% { transform: translateY(-10vh) rotate(0deg); opacity: 1; }
            100% { transform: translateY(110vh) rotate(360deg); opacity: 0; }
        }
    </style>
</head>
<body>

    <div class="card" id="main-card">
        <div class="gif-container">
            <!-- Gambar default (emoji/lambang cinta) -->
            <span style="font-size: 80px;">🥺👉👈</span>
        </div>
        <h1 id="judul">Hai Kamu...</h1>
        <p id="pesan">Aku mau ngomong sesuatu... Kamu Boleh kirimin aku pap cantik mu itu ga?🥺👉👈</p>
        
        <div class="btn-group" id="tombol-wadah">
            <button id="btn-mau" onclick="diterima()">Mau!</button>
            <button id="btn-nggak" onmouseover="hindari()" onclick="hindari()">Nggak</button>
        </div>
    </div>

    <script>
        const btnNggak = document.getElementById('btn-nggak');
        const btnMau = document.getElementById('btn-mau');
        const judul = document.getElementById('judul');
        const pesan = document.getElementById('pesan');
        const wadahTombol = document.getElementById('tombol-wadah');
        const card = document.getElementById('main-card');

        // Fungsi membuat tombol "Nggak" kabur saat didekati/ditekan
        function hindari() {
            // Mengacak posisi baru di dalam area layar browser
            const x = Math.random() * (window.innerWidth - btnNggak.offsetWidth - 40);
            const y = Math.random() * (window.innerHeight - btnNggak.offsetHeight - 40);
            
            // Mengubah posisi tombol menjadi absolut agar bebas bergerak di layar
            btnNggak.style.position = 'fixed';
            btnNggak.style.left = x + 'px';
            btnNggak.style.top = y + 'px';
        }

        // Fungsi yang berjalan ketika tombol "Mau!" ditekan
        function diterima() {
            // Mengubah teks dalam kartu
            judul.innerHTML = "Yeayyy! ❤️";
            pesan.innerHTML ="Makasihh ya jangan lupaa kirimmm 🥺😡 ,jangann sampe lupaaaa okeee! byeeee *Virtual Hug*☺️";
            
            // Menghilangkan tombol "Nggak" dan membesarkan tombol "Mau" sebagai tanda sukses
            btnNggak.style.display = 'none';
            btnMau.innerHTML = "Babaiiii! 😘";
            btnMau.style.position = 'static';
            btnMau.style.width = '100%';
            
            // Menjalankan efek hujan hati
            setInterval(buatHati, 150);
        }

        // Fungsi efek animasi hujan hati
        function buatHati() {
            const hati = document.createElement('div');
            hati.classList.add('hati');
            hati.innerHTML = '❤️';
            
            hati.style.left = Math.random() * 100 + "vw";
            hati.style.animationDuration = Math.random() * 2 + 2 + "s"; // 2-4 detik jatuh
            hati.style.fontSize = Math.random() * 20 + 15 + "px";
            
            document.body.appendChild(hati);
            
            setTimeout(() => {
                hati.remove();
            }, 4000);
        }
    </script>
</body>
</html>
