<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>إهداء خاص ❤️</title>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700&family=Caveat:wght@600&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Cairo', sans-serif;
      background-color: #fbf7f3;
      color: #3d2c2e;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow-x: hidden;
      position: relative;
    }

    /* خلفية الورود الانتقالية */
    .floral-overlay {
      position: fixed;
      inset: 0;
      background-image: url('https://images.unsplash.com/photo-1518709268805-4e9042af9f23?q=80&w=1000&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.8s ease-in-out;
      z-index: 50;
    }
    .floral-overlay.active { opacity: 1; }

    .container {
      width: 100%;
      max-width: 420px;
      padding: 24px;
      text-align: center;
      z-index: 10;
    }

    /* شاشة الظرف وكلمة السر */
    .envelope-card {
      background: linear-gradient(145deg, #d7b89c, #c4a183);
      border-radius: 12px;
      padding: 25px 20px 35px;
      box-shadow: 0 15px 35px rgba(139, 101, 72, 0.2);
      position: relative;
      margin-bottom: 30px;
      border: 1px solid #c9a788;
    }
    .envelope-label {
      background: #fffdf9;
      padding: 12px 20px;
      border-radius: 4px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
      margin-bottom: 20px;
    }
    .envelope-label span {
      display: block;
      font-size: 10px;
      letter-spacing: 3px;
      color: #9e8a78;
      text-transform: uppercase;
    }
    .envelope-label h2 {
      font-family: 'Caveat', cursive;
      font-size: 28px;
      color: #2b211e;
    }
    .wax-seal {
      width: 68px;
      height: 68px;
      margin: 0 auto;
      border-radius: 50%;
      border: 4px solid #a83228;
      box-shadow: 0 4px 12px rgba(168, 50, 40, 0.4);
      overflow: hidden;
      background: #8c261e;
    }
    .wax-seal img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .lock-section { margin-top: 20px; }
    .lock-icon { font-size: 22px; color: #b59b84; margin-bottom: 8px; }
    .secret-label {
      font-size: 11px;
      letter-spacing: 2px;
      color: #8c7b6b;
      margin-bottom: 12px;
      display: block;
    }
    input[type="text"] {
      width: 100%;
      padding: 14px;
      border-radius: 30px;
      border: 1px solid #e6dcd2;
      background: #fff;
      text-align: center;
      font-size: 16px;
      font-family: 'Cairo', sans-serif;
      outline: none;
      margin-bottom: 14px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.03);
    }
    .btn-unlock {
      width: 75%;
      padding: 12px;
      border-radius: 30px;
      border: none;
      background: linear-gradient(135deg, #c84b31, #a83228);
      color: #fff;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 6px 15px rgba(168, 50, 40, 0.3);
      transition: transform 0.2s;
    }
    .btn-unlock:active { transform: scale(0.96); }
    .error-msg {
      color: #c84b31;
      font-size: 13px;
      margin-top: 10px;
      min-height: 20px;
    }

    /* شاشة الرسالة والمشغل */
    .hidden { display: none !important; }
    .hearts-top { font-size: 32px; margin-bottom: 8px; animation: pulse 1.5s infinite; }
    .date-text {
      font-family: 'Caveat', cursive;
      font-size: 22px;
      color: #6e5a5c;
      margin-bottom: 40px;
    }
    .message-box {
      font-size: 20px;
      line-height: 1.9;
      color: #2b211e;
      min-height: 140px;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 0 10px;
      margin-bottom: 40px;
      transition: opacity 0.4s;
    }
    .btn-next {
      background: #f5e1e4;
      color: #5c3a3e;
      border: 1px solid #e8c7cc;
      padding: 10px 36px;
      border-radius: 25px;
      font-family: 'Caveat', cursive;
      font-size: 22px;
      cursor: pointer;
      margin-bottom: 30px;
      transition: background 0.2s;
    }
    .btn-next:hover { background: #efd0d5; }

    /* شريط مشغل الموسيقى السفلي */
    .music-player {
      background: rgba(255, 255, 255, 0.9);
      backdrop-filter: blur(10px);
      border-radius: 24px;
      padding: 12px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      box-shadow: 0 8px 25px rgba(0,0,0,0.06);
      border: 1px solid #f0e6e6;
      direction: ltr;
    }
    .song-cover {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      object-fit: cover;
    }
    .player-controls {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .play-btn {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      border: none;
      background: #e8c7cc;
      color: #5c3a3e;
      font-size: 14px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .song-info { text-align: right; flex: 1; padding: 0 12px; }
    .song-title { font-size: 13px; font-weight: 700; color: #3d2c2e; }
    .progress-bar {
      width: 100%;
      height: 3px;
      background: #eee;
      border-radius: 2px;
      margin-top: 6px;
      overflow: hidden;
    }
    .progress-fill {
      width: 0%;
      height: 100%;
      background: #d48c96;
      transition: width 0.2s linear;
    }

    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.12); }
    }
  </style>
</head>
<body>

  <!-- طبقة الورود الانتقالية -->
  <div class="floral-overlay" id="floralOverlay"></div>

  <!-- الشاشة الأولى: الظرف والقفل -->
  <div class="container" id="lockScreen">
    <div class="envelope-card">
      <div class="envelope-label">
        <span>LOVE</span>
        <h2>my everything ❤️</h2>
      </div>
      <div class="wax-seal">
        <!-- استبدل الرابط بصورتكم -->
        <img src="https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2?q=80&w=300&auto=format&fit=crop" alt="Us">
      </div>
    </div>

    <div class="lock-section">
      <div class="lock-icon">🔒</div>
      <span class="secret-label">ENTER THE SECRET WORD</span>
      <input type="text" id="secretInput" placeholder="اكتب كلمة السر هنا...">
      <button class="btn-unlock" onclick="checkPassword()">💕 Unlock 💕</button>
      <div class="error-msg" id="errorMsg"></div>
    </div>
  </div>

  <!-- الشاشة الثانية: الرسائل والموسيقى -->
  <div class="container hidden" id="contentScreen">
    <div class="hearts-top">💕</div>
    <div class="date-text" id="dateDisplay">2025-07-21</div>

    <div class="message-box" id="messageText">
      حبيت أعمل هدية جديدة وعايزين نملاه صورنا بقا ❤️
    </div>

    <button class="btn-next" onclick="nextSlide()">next →</button>

    <!-- مشغل الصوت -->
    <div class="music-player">
      <img src="https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2?q=80&w=300&auto=format&fit=crop" class="song-cover" alt="Cover">
      <div class="player-controls">
        <button class="play-btn" id="playPauseBtn" onclick="toggleAudio()">⏸</button>
      </div>
      <div class="song-info">
        <div class="song-title">يا نصيبي</div>
        <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
      </div>
    </div>
  </div>

  <!-- ملف الصوت (ضع رابط MP3 مباشر أو اسم الملف بعد رفعه على GitHub) -->
  <audio id="bgMusic" loop>
    <source src="song.mp3" type="audio/mpeg">
  </audio>

  <script>
    // ====== إعدادات التخصيص ======
    const SECRET_WORD = "love"; // كلمة السر
    const SLIDES = [
      "حبيت أعمل هدية جديدة وعايزين نملاه صورنا بقا ❤️",
      "كل يوم بيعدي وإحنا سوا بيكون أحلى من اللي قبله ✨",
      "وجودك في حياتي هو أجمل صدفة حصلتلي 🥰",
      "بحبك النهاردة وبكرة ولآخر العمر 💕"
    ];
    // =============================

    let currentSlide = 0;
    const audio = document.getElementById('bgMusic');
    const playPauseBtn = document.getElementById('playPauseBtn');
    const progressFill = document.getElementById('progressFill');

    function checkPassword() {
      const input = document.getElementById('secretInput').value.trim().toLowerCase();
      const errorMsg = document.getElementById('errorMsg');

      if (input === SECRET_WORD.toLowerCase()) {
        errorMsg.textContent = "";
        triggerTransition();
      } else {
        errorMsg.textContent = "كلمة السر غير صحيحة، جرب تاني 💔";
      }
    }

    function triggerTransition() {
      const overlay = document.getElementById('floralOverlay');
      overlay.classList.add('active');

      // تشغيل الأغنية تلقائياً عند الفتح
      audio.play().catch(() => {
        playPauseBtn.textContent = "▶";
      });

      setTimeout(() => {
        document.getElementById('lockScreen').classList.add('hidden');
        document.getElementById('contentScreen').classList.remove('hidden');
      }, 700);

      setTimeout(() => {
        overlay.classList.remove('active');
      }, 1500);
    }

    function nextSlide() {
      const msgEl = document.getElementById('messageText');
      msgEl.style.opacity = 0;
      setTimeout(() => {
        currentSlide = (currentSlide + 1) % SLIDES.length;
        msgEl.textContent = SLIDES[currentSlide];
        msgEl.style.opacity = 1;
      }, 300);
    }

    function toggleAudio() {
      if (audio.paused) {
        audio.play();
        playPauseBtn.textContent = "⏸";
      } else {
        audio.pause();
        playPauseBtn.textContent = "▶";
      }
    }

    audio.addEventListener('timeupdate', () => {
      if (audio.duration) {
        const percent = (audio.currentTime / audio.duration) * 100;
        progressFill.style.width = percent + "%";
      }
    });

    // السماح بالفتح عند الضغط على Enter
    document.getElementById('secretInput').addEventListener('keypress', function (e) {
      if (e.key === 'Enter') checkPassword();
    });
  </script>
</body>
</html>
