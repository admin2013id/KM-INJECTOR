<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KM INJECTOR • Elite Edition</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #0a0a0a, #1a1a1a, #2c1a1a);
            color: #e5d5b8;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .container {
            background: rgba(20, 20, 20, 0.95);
            backdrop-filter: blur(15px);
            border: 2px solid #d4af37;
            border-radius: 25px;
            padding: 50px 40px;
            width: 100%;
            max-width: 460px;
            box-shadow: 0 25px 50px rgba(212, 175, 55, 0.2);
            text-align: center;
        }
        
        .logo {
            width: 130px;
            height: 130px;
            background: linear-gradient(145deg, #d4af37, #f0d080, #d4af37);
            border: 5px solid #1a1a1a;
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 52px;
            font-weight: bold;
            color: #0a0a0a;
            box-shadow: 0 0 40px rgba(212, 175, 55, 0.7);
        }
        
        h1 {
            font-family: 'Playfair Display', serif;
            font-size: 34px;
            color: #d4af37;
            letter-spacing: 2px;
        }
        
        .subtitle { color: #c9a96e; margin-bottom: 25px; }
        
        .app-info {
            background: rgba(0,0,0,0.5);
            border: 1px solid #d4af37;
            padding: 18px;
            border-radius: 15px;
            margin: 25px 0;
        }
        
        input {
            width: 100%;
            padding: 16px;
            background: rgba(0,0,0,0.7);
            border: 1px solid #d4af37;
            border-radius: 12px;
            color: white;
            text-align: center;
            font-size: 16px;
            margin-bottom: 20px;
        }
        
        button {
            width: 100%;
            padding: 16px;
            border: none;
            border-radius: 12px;
            font-size: 17px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.4s;
        }
        
        .btn-verify {
            background: linear-gradient(90deg, #d4af37, #f0d080);
            color: #0a0a0a;
        }
        
        .btn-download {
            background: linear-gradient(90deg, #8b0000, #c8102e);
            color: white;
            font-size: 19px;
            padding: 20px;
            margin-top: 15px;
        }
        
        .btn-download:hover {
            transform: scale(1.05);
            background: linear-gradient(90deg, #c8102e, #ff0000);
        }
        
        .status {
            margin: 15px 0;
            font-size: 15px;
            font-weight: 500;
        }
        
        .success { color: #00ff88; }
    </style>
</head>
<body>
    <div class="container">
        <div class="logo">KM</div>
        <h1>KM INJECTOR</h1>
        <p class="subtitle">ELITE EDITION • V10</p>
        
        <div class="app-info">
            <strong>Version:</strong> V10 Premium<br>
            <strong>Features:</strong> Fake Lag + Freeze + Ghost<br>
            <strong>By:</strong> AZFER.ID
        </div>
        
        <div id="loginSection">
            <input type="text" id="accessCode" placeholder="Masukkan Code Akses" maxlength="20">
            <button class="btn-verify" onclick="verifyCode()">VERIFIKASI CODE AKSES</button>
            
            <p style="margin-top: 20px; font-size: 14px; color: #c9a96e;">
                Belum punya code? 
                <span onclick="goToWhatsApp()" style="color:#25D366; cursor:pointer;">Ambil di WhatsApp Channel →</span>
            </p>
        </div>
        
        <div id="status" class="status"></div>
        
        <!-- Tombol Download Now -->
        <div id="downloadSection" style="display: none;">
            <button class="btn-download" onclick="downloadApp()">
                ⬇️ DOWNLOAD NOW
            </button>
            <p style="margin-top: 12px; color: #c9a96e; font-size: 13.5px;">
                FAKE_LAG_V10_FREEZE_GHOST_BY_AZFER.apk
            </p>
        </div>
    </div>

    <script>
        const correctCode = "AZFER.ID";
        
        function verifyCode() {
            const input = document.getElementById('accessCode').value.trim();
            const status = document.getElementById('status');
            
            if (input === "") {
                status.innerHTML = "❌ Masukkan code akses terlebih dahulu";
                status.className = "status";
                return;
            }
            
            if (input.toUpperCase() === correctCode) {
                // Berhasil
                status.innerHTML = "✅ Code Akses Benar • Akses Diberikan";
                status.className = "status success";
                
                document.getElementById('loginSection').style.display = 'none';
                document.getElementById('downloadSection').style.display = 'block';
            } else {
                status.innerHTML = "❌ Code Akses Salah!";
                status.className = "status";
                document.getElementById('accessCode').value = "";
            }
        }
        
        function downloadApp() {
            window.location.href = "https://www.mediafire.com/file/82u9fzkljsct84u/FAKE_LAG_V10_FREEZE_%252B_GHOST_%252B_BY_AZFER.apk/file";
        }
        
        function goToWhatsApp() {
            window.open("https://whatsapp.com/channel/0029VbDBArY9MF8uLpmviF1S", "_blank");
        }
        
        // Enter key
        document.getElementById('accessCode').addEventListener('keypress', (e) => {
            if (e.key === 'Enter') verifyCode();
        });
    </script>
</body>
</html>
