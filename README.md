<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>護腎快問快答</title>
  <!-- 載入 Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- 載入 QRCode.js CDN -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <!-- 載入 Google Fonts (Noto Sans TC) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@500;700;900&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans TC"', 'system-ui', 'sans-serif'],
          },
          animation: {
            'bounce-slow': 'bounce 2.2s infinite',
            'pulse-soft': 'pulseSoft 2s ease-in-out infinite',
            'pop-in': 'popIn 0.32s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards',
            'shake': 'shake 0.4s ease-in-out',
          },
          keyframes: {
            pulseSoft: {
              '0%, 100%': { transform: 'scale(1)' },
              '50%': { transform: 'scale(1.025)' },
            },
            popIn: {
              '0%': { opacity: '0', transform: 'scale(0.92) translateY(10px)' },
              '100%': { opacity: '1', transform: 'scale(1) translateY(0)' },
            },
            shake: {
              '0%, 100%': { transform: 'translateX(0)' },
              '20%, 60%': { transform: 'translateX(-5px)' },
              '40%, 80%': { transform: 'translateX(5px)' },
            }
          }
        }
      }
    };
  </script>

  <style>
    /* 三種版本的主題配色變數 */
    :root, body[data-theme="adult"] {
      --bg-grad: linear-gradient(180deg, #e6f7f5 0%, #f8fafc 45%, #f0fdfa 100%);
      --primary: #0d9488;
      --primary-dark: #0f766e;
      --primary-darker: #115e59;
      --primary-soft: #ccfbf1;
      --accent-bg: #fef7ec;
      --accent-border: #fcd34d;
      --accent-text: #78350f;
      --badge-grad: linear-gradient(135deg, #0d9488 0%, #0f766e 100%);
      --badge-shadow: rgba(13, 148, 136, 0.35);
      --brand-border: #0d9488;
      --brand-text: #115e59;
    }

    body[data-theme="kids"] {
      --bg-grad: linear-gradient(180deg, #fef9c3 0%, #fffdf0 45%, #dcfce7 100%);
      --primary: #16a34a;
      --primary-dark: #15803d;
      --primary-darker: #166534;
      --primary-soft: #dcfce7;
      --accent-bg: #fef9c3;
      --accent-border: #facc15;
      --accent-text: #854d0e;
      --badge-grad: linear-gradient(135deg, #22c55e 0%, #eab308 100%);
      --badge-shadow: rgba(22, 163, 74, 0.35);
      --brand-border: #16a34a;
      --brand-text: #166534;
    }

    body[data-theme="teen"] {
      --bg-grad: linear-gradient(180deg, #e0e7ff 0%, #f5f3ff 45%, #ede9fe 100%);
      --primary: #4f46e5;
      --primary-dark: #4338ca;
      --primary-darker: #3730a3;
      --primary-soft: #e0e7ff;
      --accent-bg: #f3e8ff;
      --accent-border: #c084fc;
      --accent-text: #581c87;
      --badge-grad: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%);
      --badge-shadow: rgba(79, 70, 229, 0.35);
      --brand-border: #4f46e5;
      --brand-text: #3730a3;
    }

    body {
      font-family: 'Noto Sans TC', system-ui, -apple-system, sans-serif;
      background: var(--bg-grad);
      -webkit-tap-highlight-color: transparent;
      min-height: 100dvh;
      transition: background 0.35s ease;
    }

    /* =====================================================================
       幼兒版注音標準排版：注音符號直排顯示於「國字右側」而非正上方
       使用 inline-flex + writing-mode: vertical-rl，跨瀏覽器（iOS/Android/桌面）最穩定
    ===================================================================== */
    ruby {
      display: inline-flex;
      flex-direction: row;
      align-items: center;
      vertical-align: middle;
      margin: 0 0.14em 0.2em 0.04em;
      line-height: 1.1;
    }
    ruby > rt {
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-size: 0.42em;
      font-weight: 700;
      color: #475569;
      line-height: 1.05;
      margin-left: 0.14em;
      user-select: none;
    }
    /* 直排注音符號主體（含二聲ˊ、三聲ˇ、四聲ˋ） */
    ruby > rt .bopo-body {
      display: inline-block;
      writing-mode: vertical-rl;
      -webkit-writing-mode: vertical-rl;
      text-orientation: upright;
      letter-spacing: -0.06em;
      line-height: 1;
    }
    /* 台灣標準輕聲符號（˙）：強制置於注音符號「正上方」置中 */
    ruby > rt .tone-dot {
      display: block;
      font-size: 1.15em;
      line-height: 0.55;
      margin-bottom: 0.08em;
      text-align: center;
      font-weight: 900;
    }
    /* 跨手機穩定版：右側直排注音（不依賴瀏覽器原生 ruby 排版） */
.zy-wrap {
  display: inline-flex;
  align-items: center;
  vertical-align: middle;
  line-height: 1;
  margin: 0 1px;
}

.zy-char {
  display: inline-block;
  font-size: 1em;
}

.zy-rt {
  display: inline-flex;
  flex-direction: column;   /* 強制由上往下排 */
  align-items: center;      /* 水平置中 */
  justify-content: center;
  font-size: 0.34em;        /* 注音大小，可視需要微調 0.32em ~ 0.38em */
  line-height: 1.05;
  margin-left: 2px;
  font-family: "Bopomofo", "Noto Sans TC", "PingFang TC", sans-serif;
  writing-mode: horizontal-tb !important; /* 關閉直排避免 iOS 跑位 */
}

.zy-dot {
  display: block;
  font-size: 1.2em;
  line-height: 0.6;
  margin-bottom: 1px;
}

.zy-sym {
  display: block;
}

.zy-tone {
  /* 二、三、四聲放在注音右側或下方 */
  position: relative;
}

.nowrap-tail {
  white-space: nowrap;
}
    .kids-ruby-q {
      line-height: 2.15 !important;
      letter-spacing: 0.03em;
      text-wrap: pretty;
    }
    .kids-ruby-opt {
      line-height: 1.9 !important;
    }
    /* 防止題目最後一個字與問號/句號被拆開，絕不讓標點單獨掉到下一行 */
    .nowrap-tail {
      display: inline-block;
      white-space: nowrap;
    }
    #quiz-question {
      text-wrap: pretty;
    }

    /* 作答按鈕的統一中性樣式與回饋狀態樣式 */
    .option-btn {
      background-color: #ffffff;
      border-color: #cbd5e1;
      color: #1e293b;
      transition: all 0.2s ease;
    }
    .option-btn:hover:not(:disabled) {
      background-color: #f8fafc;
      border-color: #94a3b8;
    }
    .option-btn.state-correct {
      background-color: #ecfdf5 !important;
      border-color: #10b981 !important;
      color: #065f46 !important;
      box-shadow: 0 4px 14px -2px rgba(16, 185, 129, 0.28) !important;
    }
    .option-btn.state-correct ruby > rt {
      color: #047857 !important;
    }
    .option-btn.state-wrong {
      background-color: #fff1f2 !important;
      border-color: #f43f5e !important;
      color: #9f1239 !important;
      box-shadow: 0 4px 14px -2px rgba(244, 63, 94, 0.28) !important;
    }
    .option-btn.state-wrong ruby > rt {
      color: #be123c !important;
    }
    .option-btn.state-dimmed {
      opacity: 0.55;
    }

    .theme-primary-bg {
      background-color: var(--primary);
      border-bottom-color: var(--primary-darker);
    }
    .theme-primary-bg:hover { background-color: var(--primary-dark); }
    .theme-primary-text { color: var(--primary-dark); }
    .theme-primary-soft-bg {
      background-color: var(--primary-soft);
      color: var(--primary-darker);
    }
    .theme-accent-box {
      background-color: var(--accent-bg);
      border-color: var(--accent-border);
      color: var(--accent-text);
    }
    .theme-brand-pill {
      border-color: var(--brand-border);
      color: var(--brand-text);
    }
    .theme-badge-card {
      background: var(--badge-grad);
      box-shadow: 0 0 0 4px rgba(255,255,255,0.65), 0 12px 28px -6px var(--badge-shadow);
    }

    .btn-press:active { transform: scale(0.97); }

    .mode-tab { transition: all 0.2s ease; }
    .mode-tab[data-active="true"] {
      background-color: var(--primary);
      color: #ffffff;
      box-shadow: 0 4px 10px -2px var(--badge-shadow);
      transform: translateY(-1px);
    }

    #qrcode-canvas-wrap img, #qrcode-canvas-wrap canvas {
      margin: 0 auto;
      border-radius: 0.5rem;
    }
  </style>
</head>
<body data-theme="adult" class="text-slate-800 antialiased flex flex-col items-center justify-between px-4 py-5 sm:py-7">

  <!-- 頂部品牌標籤 -->
  <header class="w-full max-w-md flex flex-col items-center gap-2 mb-3">
    <div class="theme-brand-pill inline-flex items-center gap-2 bg-white/95 border-2 px-4 py-1.5 rounded-full shadow-sm">
      <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
        <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
      </svg>
      <span class="font-black text-sm sm:text-base tracking-wide">臺大醫院愛腎園遊會</span>
    </div>
  </header>

  <!-- 主要遊戲容器 -->
  <main class="w-full max-w-md flex-1 flex flex-col justify-center">

    <!-- ==================== 1. 歡迎頁 ==================== -->
    <section id="view-welcome" class="bg-white rounded-3xl shadow-xl border-2 border-white/80 p-5 sm:p-7 text-center animate-pop-in">
      <!-- 版本切換頁籤 -->
      <div class="bg-slate-100 p-1.5 rounded-2xl grid grid-cols-3 gap-1.5 mb-5" role="tablist" aria-label="選擇遊戲版本">
        <button type="button" data-mode="kids" class="mode-tab btn-press py-2.5 px-1 rounded-xl font-black text-sm text-slate-600 cursor-pointer flex flex-col items-center leading-tight" role="tab">
          <span class="text-lg mb-0.5">🐣</span>
          <span>幼兒版</span>
        </button>
        <button type="button" data-mode="teen" class="mode-tab btn-press py-2.5 px-1 rounded-xl font-black text-sm text-slate-600 cursor-pointer flex flex-col items-center leading-tight" role="tab">
          <span class="text-lg mb-0.5">⚡</span>
          <span>青少年版</span>
        </button>
        <button type="button" data-mode="adult" class="mode-tab btn-press py-2.5 px-1 rounded-xl font-black text-sm text-slate-600 cursor-pointer flex flex-col items-center leading-tight" role="tab">
          <span class="text-lg mb-0.5">🩺</span>
          <span>成人版</span>
        </button>
      </div>

      <!-- 主視覺圖示 -->
      <div class="theme-primary-soft-bg mx-auto w-24 h-24 rounded-full flex items-center justify-center mb-3 shadow-inner transition-colors">
        <span id="welcome-emoji" class="text-6xl" role="img" aria-label="主題圖示">🩺</span>
      </div>

      <div id="welcome-version-pill" class="theme-primary-soft-bg inline-block font-black text-xs sm:text-sm px-3.5 py-1 rounded-full mb-2">
        成人版｜護腎健康達人
      </div>

      <h1 id="welcome-title" class="text-3xl sm:text-4xl font-black text-slate-900 leading-tight mb-3">
        護腎健康達人<br />
        <span class="theme-primary-text">快問快答</span>
      </h1>

      <div id="welcome-desc" class="theme-accent-box text-sm sm:text-base font-bold leading-relaxed mb-6 border-2 rounded-2xl p-4">
        <p class="mb-1">🎯 目標：答對 <span class="font-black text-xl mx-0.5">5</span> 題即可領取好禮！</p>
        <p>❤️ 機會：共有 <span class="font-black text-xl mx-0.5">3</span> 顆愛心（錯 3 題須重玩）</p>
      </div>

      <button
        id="btn-start"
        type="button"
        class="theme-primary-bg btn-press w-full py-5 px-6 rounded-2xl text-white text-2xl font-black tracking-wider shadow-lg border-b-4 transition-all cursor-pointer"
      >
        開始闖關 ▶
      </button>

      <!-- 工作人員工具按鈕 -->
      <div class="mt-5 pt-4 border-t border-slate-100">
        <button
          id="btn-staff-qr"
          type="button"
          class="btn-press inline-flex items-center gap-2 text-slate-600 hover:text-slate-900 font-bold text-sm px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 transition-colors cursor-pointer"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h6v6H3V3zm12 0h6v6h-6V3zM3 15h6v6H3v-6zm13 0h2v2h-2v-2zm3 3h2v3h-3v-3zm-3 3h2v-2h-2v2zm-3-3h2v2h-2v-2zm3-3h2v-2h-2v2z" />
          </svg>
          工作人員工具：顯示分享 QR Code
        </button>
      </div>
    </section>

    <!-- ==================== 2. 答題頁 ==================== -->
    <section id="view-quiz" class="hidden flex-col gap-3.5 animate-pop-in">
      <!-- 狀態列：已答對星星 + 剩餘生命愛心 -->
      <div class="bg-white rounded-2xl px-4 py-3.5 shadow-md border border-slate-100 flex items-center justify-between gap-2">
        <div class="flex flex-col">
          <span class="text-[11px] font-black text-slate-500 mb-0.5">過關進度（答對 5 題）</span>
          <div id="quiz-stars" class="text-xl tracking-widest leading-none" aria-label="答對進度">☆☆☆☆☆</div>
        </div>
        <div class="flex flex-col items-end">
          <span class="text-[11px] font-black text-slate-500 mb-0.5">剩餘機會（錯 3 題重玩）</span>
          <div id="quiz-hearts" class="text-xl tracking-widest leading-none" aria-label="剩餘生命">❤️❤️❤️</div>
        </div>
      </div>

      <!-- 題目卡片 -->
      <div class="bg-white rounded-3xl shadow-xl border-2 border-white p-5 sm:p-6">
        <div class="flex items-center justify-between gap-2 mb-3">
          <span id="quiz-mode-chip" class="theme-primary-soft-bg text-xs font-black px-3 py-1 rounded-full">成人版</span>
          <span id="quiz-type-badge" class="theme-accent-box border font-black text-xs px-3 py-1 rounded-full">
            是非題
          </span>
          <button id="btn-back-home" type="button" class="text-xs font-bold text-slate-400 hover:text-slate-700 px-2 py-1 cursor-pointer">
            回首頁
          </button>
        </div>

        <!-- 題目圖示 -->
        <div id="quiz-visual" class="text-center text-6xl mb-3 select-none">💧</div>

        <!-- 題目文字（幼兒版套用右側直排注音） -->
        <h2 id="quiz-question" class="text-2xl sm:text-[26px] font-black text-slate-900 leading-snug mb-6 min-h-[76px] text-center">
          題目載入中...
        </h2>

        <!-- 動態作答按鈕區（作答前顏色統一為中性白底，答後原地變綠/紅） -->
        <div id="answer-buttons" class="grid grid-cols-2 gap-3.5"></div>

        <!-- 即時解析回饋區 -->
        <div id="feedback-box" class="hidden mt-4 rounded-2xl p-5 border-2 animate-pop-in">
          <div class="flex items-center gap-2.5 mb-2">
            <span id="feedback-icon" class="text-3xl leading-none"></span>
            <h3 id="feedback-title" class="text-2xl font-black"></h3>
          </div>
          <p id="feedback-correct-answer" class="text-base font-black mb-1.5"></p>
          <p id="feedback-explanation" class="text-base sm:text-lg font-bold leading-relaxed text-slate-800 mb-5"></p>

          <button
            id="btn-next"
            type="button"
            class="theme-primary-bg btn-press w-full py-4 rounded-2xl text-white text-xl font-black shadow-md border-b-4 transition-all cursor-pointer"
          >
            下一題 →
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== 3. 恭喜過關畫面 ==================== -->
    <section id="view-win" class="hidden bg-white rounded-3xl shadow-xl border-2 border-white p-6 sm:p-7 text-center animate-pop-in">
      <div id="win-confetti" class="text-6xl mb-2 animate-bounce-slow" role="img" aria-label="慶祝">🎉</div>
      <h2 id="win-headline" class="text-3xl sm:text-4xl font-black text-slate-900 mb-1.5">恭喜過關！</h2>
      <p id="win-stats" class="text-base font-black text-slate-600 mb-5">
        達成 <span class="theme-primary-text text-xl">5</span> 題全對目標！
      </p>

      <!-- 動態防偽過關徽章（含版本名稱與目前日期時間戳記） -->
      <div class="theme-badge-card animate-pulse-soft text-white rounded-3xl p-5 mb-6 border-2 border-white">
        <div class="inline-flex items-center gap-1.5 bg-white/25 backdrop-blur-sm px-3.5 py-1 rounded-full text-sm font-black mb-2">
          <span id="badge-version-label">✓ 成人版｜過關認證</span>
        </div>
        <p class="text-2xl sm:text-[25px] font-black leading-snug tracking-wide mb-2">
          請出示此畫面給工作人員<br />領取過關好禮！
        </p>
        <div id="badge-timestamp" class="inline-block bg-black/20 rounded-xl px-3 py-1 text-xs sm:text-sm font-bold tracking-wider">
          YYYY/MM/DD HH:MM:SS
        </div>
      </div>

      <!-- 護腎五字訣小提醒卡片 -->
      <div class="theme-accent-box border-2 rounded-2xl p-4 text-left mb-6">
        <h3 class="text-center text-base font-black mb-3">💡 護腎五字訣小提醒</h3>
        <div class="grid grid-cols-5 gap-1.5 text-center">
          <div class="bg-white rounded-xl py-2 px-1 shadow-sm border border-black/5">
            <div class="theme-primary-text text-2xl font-black">泡</div>
            <div class="text-[11px] font-bold text-slate-700 mt-0.5">泡泡尿</div>
          </div>
          <div class="bg-white rounded-xl py-2 px-1 shadow-sm border border-black/5">
            <div class="theme-primary-text text-2xl font-black">水</div>
            <div class="text-[11px] font-bold text-slate-700 mt-0.5">水腫</div>
          </div>
          <div class="bg-white rounded-xl py-2 px-1 shadow-sm border border-black/5">
            <div class="theme-primary-text text-2xl font-black">高</div>
            <div class="text-[11px] font-bold text-slate-700 mt-0.5">高血壓</div>
          </div>
          <div class="bg-white rounded-xl py-2 px-1 shadow-sm border border-black/5">
            <div class="theme-primary-text text-2xl font-black">貧</div>
            <div class="text-[11px] font-bold text-slate-700 mt-0.5">貧血</div>
          </div>
          <div class="bg-white rounded-xl py-2 px-1 shadow-sm border border-black/5">
            <div class="theme-primary-text text-2xl font-black">倦</div>
            <div class="text-[11px] font-bold text-slate-700 mt-0.5">疲倦</div>
          </div>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-3">
        <button id="btn-win-home" type="button" class="btn-press py-4 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-base font-black transition-all cursor-pointer">
          換其他版本
        </button>
        <button id="btn-win-restart" type="button" class="btn-press py-4 rounded-2xl bg-slate-800 hover:bg-slate-900 text-white text-base font-black shadow-md transition-all cursor-pointer">
          ↻ 再玩一次
        </button>
      </div>
    </section>

    <!-- ==================== 4. 挑戰失敗畫面 ==================== -->
    <section id="view-lose" class="hidden bg-white rounded-3xl shadow-xl border-2 border-white p-6 sm:p-7 text-center animate-pop-in">
      <div class="text-6xl mb-3" role="img" aria-label="加油">💪</div>
      <h2 class="text-3xl font-black text-rose-600 mb-2">差一點點就過關囉！</h2>
      <p id="lose-stats" class="text-base sm:text-lg font-bold text-slate-700 mb-6">
        累計答錯 3 題，重新挑戰一次<br />就能把護腎好禮帶回家！
      </p>

      <div class="bg-rose-50 border-2 border-rose-200 rounded-2xl p-4 mb-6 text-rose-900 font-bold text-sm sm:text-base">
        💡 沒關係！剛剛學到的護腎小知識記起來，<br />再玩一輪一定能輕鬆答對 5 題！
      </div>

      <div class="grid grid-cols-2 gap-3">
        <button id="btn-lose-home" type="button" class="btn-press py-4 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-base font-black transition-all cursor-pointer">
          回首頁切換
        </button>
        <button id="btn-lose-restart" type="button" class="theme-primary-bg btn-press py-4 rounded-2xl text-white text-lg font-black shadow-md border-b-4 transition-all cursor-pointer">
          ↻ 重新挑戰
        </button>
      </div>
    </section>

  </main>

  <!-- 頁尾 -->
  <footer class="w-full max-w-md text-center mt-5 text-xs font-bold text-slate-500">
    臺大醫院愛腎園遊會｜衛生教育互動遊戲（3 版本 × 30 題）
  </footer>

  <!-- 工作人員工具：分享 QR Code 彈窗 -->
  <div id="qr-modal" class="hidden fixed inset-0 z-50 bg-slate-900/70 backdrop-blur-sm flex items-center justify-center p-4" role="dialog" aria-modal="true" aria-labelledby="qr-modal-title">
    <div class="bg-white w-full max-w-sm rounded-3xl p-6 text-center shadow-2xl animate-pop-in">
      <div class="flex items-center justify-between mb-3">
        <h3 id="qr-modal-title" class="text-xl font-black text-slate-900">工作人員分享 QR Code</h3>
        <button id="btn-close-qr" type="button" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 font-black text-lg cursor-pointer" aria-label="關閉彈窗">✕</button>
      </div>

      <p class="text-xs font-bold text-slate-600 mb-3 text-left">
        選擇要產生的 QR Code 版本（自動帶入網址參數 <code class="bg-slate-100 px-1 rounded">?mode=...</code>），讓現場民眾掃碼直達：
      </p>

      <div class="grid grid-cols-4 gap-1.5 bg-slate-100 p-1 rounded-xl mb-4">
        <button type="button" data-qr-mode="all" class="qr-mode-btn py-1.5 rounded-lg text-xs font-black bg-white text-slate-900 shadow-sm cursor-pointer">全部選單</button>
        <button type="button" data-qr-mode="kids" class="qr-mode-btn py-1.5 rounded-lg text-xs font-black text-slate-600 cursor-pointer">幼兒版</button>
        <button type="button" data-qr-mode="teen" class="qr-mode-btn py-1.5 rounded-lg text-xs font-black text-slate-600 cursor-pointer">青少年</button>
        <button type="button" data-qr-mode="adult" class="qr-mode-btn py-1.5 rounded-lg text-xs font-black text-slate-600 cursor-pointer">成人版</button>
      </div>

      <div class="bg-slate-50 border-2 border-dashed border-slate-300 rounded-2xl p-4 mb-3 flex flex-col items-center justify-center min-h-[205px]">
        <div id="qrcode-canvas-wrap" class="bg-white p-2 rounded-xl border border-slate-200 shadow-sm"></div>
        <p id="qr-target-label" class="mt-2.5 text-xs font-black text-slate-700"></p>
      </div>

      <button id="btn-copy-url" type="button" class="theme-primary-bg btn-press w-full py-3 rounded-xl text-white font-black text-base mb-2 border-b-4 cursor-pointer">
        複製此版本連結
      </button>
      <p id="copy-toast" class="text-xs font-black text-emerald-700 h-4"></p>
    </div>
  </div>

  <script>
    // =========================================================================
    // 完整 90 題題庫（幼兒版 30 題 + 青少年版 30 題 + 成人版 30 題）
    // 幼兒版每題與選項皆使用 HTML <ruby>字<rt>注音</rt></ruby>，並透過 CSS 直排於國字右側
    // =========================================================================
    const MODES = {
      kids: {
        key: 'kids',
        name: '幼兒版',
        pill: '幼兒版｜小小護腎超人 🐣',
        emoji: '🦸',
        titleHtml: '小小護腎超人<br /><span class="theme-primary-text">一起來挑戰！</span>',
        descHtml: '<p class="mb-1">⭐ 答對 <span class="font-black text-xl mx-0.5">5</span> 題拿小超人禮物！</p><p>❤️ 共有 <span class="font-black text-xl mx-0.5">3</span> 顆愛心（錯 3 題重玩）</p>',
        confetti: '🌟',
        headline: '太棒了！小超人過關！',
        badgeText: '幼兒版｜小小護腎超人',
        questions: [
          { type: 'OX', visual: '💧', q: '<ruby>多<rt>ㄉㄨㄛ</rt></ruby><ruby>喝<rt>ㄏㄜ</rt></ruby><ruby>白<rt>ㄅㄞˊ</rt></ruby><ruby>開<rt>ㄎㄞ</rt></ruby><ruby>水<rt>ㄕㄨㄟˇ</rt></ruby>，<ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'O', explain: '對喔！白開水幫身體洗乾淨，最棒了！' },
          { type: 'OX', visual: '🚽', q: '<ruby>想<rt>ㄒㄧㄤˇ</rt></ruby><ruby>尿<rt>ㄋㄧㄠˋ</rt></ruby><ruby>尿<rt>ㄋㄧㄠˋ</rt></ruby>，<ruby>可<rt>ㄎㄜˇ</rt></ruby><ruby>以<rt>ㄧˇ</rt></ruby><ruby>憋<rt>ㄅㄧㄝ</rt></ruby><ruby>住<rt>ㄓㄨˋ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'X', explain: '不行喔！想尿尿要馬上說，才不會生病！' },
          { type: 'OX', visual: '🧋', q: '<ruby>天<rt>ㄊㄧㄢ</rt></ruby><ruby>天<rt>ㄊㄧㄢ</rt></ruby><ruby>喝<rt>ㄏㄜ</rt></ruby><ruby>甜<rt>ㄊㄧㄢˊ</rt></ruby><ruby>飲<rt>ㄧㄣˇ</rt></ruby><ruby>料<rt>ㄌㄧㄠˋ</rt></ruby>，<ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'X', explain: '甜飲料要少喝，喝白開水最健康！' },
          { type: 'OX', visual: '🧂', q: '<ruby>吃<rt>ㄔ</rt></ruby><ruby>太<rt>ㄊㄞˋ</rt></ruby><ruby>鹹<rt>ㄒㄧㄢˊ</rt></ruby>，<ruby>腎<rt>ㄕㄣˋ</rt></ruby><ruby>臟<rt>ㄗㄤˋ</rt></ruby><ruby>會<rt>ㄏㄨㄟˋ</rt></ruby><ruby>累<rt>ㄌㄟˋ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'O', explain: '對喔！吃太鹹，小腎臟會很辛苦！' },
          { type: 'OX', visual: '😴', q: '<ruby>早<rt>ㄗㄠˇ</rt></ruby><ruby>睡<rt>ㄕㄨㄟˋ</rt></ruby><ruby>早<rt>ㄗㄠˇ</rt></ruby><ruby>起<rt>ㄑㄧˇ</rt></ruby>，<ruby>身<rt>ㄕㄣ</rt></ruby><ruby>體<rt>ㄊㄧˇ</rt></ruby><ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'O', explain: '沒錯！睡飽飽，小身體才會長高高！' },
          { type: 'OX', visual: '🏃', q: '<ruby>天<rt>ㄊㄧㄢ</rt></ruby><ruby>天<rt>ㄊㄧㄢ</rt></ruby><ruby>運<rt>ㄩㄣˋ</rt></ruby><ruby>動<rt>ㄉㄨㄥˋ</rt></ruby>，<ruby>健<rt>ㄐㄧㄢˋ</rt></ruby><ruby>康<rt>ㄎㄤ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'O', explain: '棒棒！跑跑跳跳，身體更有活力！' },
          { type: 'OX', visual: '🥦', q: '<ruby>多<rt>ㄉㄨㄛ</rt></ruby><ruby>吃<rt>ㄔ</rt></ruby><ruby>蔬<rt>ㄕㄨ</rt></ruby><ruby>菜<rt>ㄘㄞˋ</rt></ruby>，<ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'O', explain: '對喔！蔬菜水果是身體的好朋友！' },
          { type: 'OX', visual: '💊', q: '<ruby>可<rt>ㄎㄜˇ</rt></ruby><ruby>以<rt>ㄧˇ</rt></ruby><ruby>亂<rt>ㄌㄨㄢˋ</rt></ruby><ruby>吃<rt>ㄔ</rt></ruby><ruby>藥<rt>ㄧㄠˋ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'X', explain: '不行喔！藥不是糖果，不能亂吃！' },
          { type: 'OX', visual: '👨‍⚕️', q: '<ruby>生<rt>ㄕㄥ</rt></ruby><ruby>病<rt>ㄅㄧㄥˋ</rt></ruby><ruby>要<rt>ㄧㄠˋ</rt></ruby><ruby>看<rt>ㄎㄢˋ</rt></ruby><ruby>醫<rt>ㄧ</rt></ruby><ruby>生<rt>ㄕㄥ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'O', explain: '對！生病找醫生，聽大人的話！' },
          { type: 'OX', visual: '🧼', q: '<ruby>尿<rt>ㄋㄧㄠˋ</rt></ruby><ruby>尿<rt>ㄋㄧㄠˋ</rt></ruby><ruby>後<rt>ㄏㄡˋ</rt></ruby><ruby>要<rt>ㄧㄠˋ</rt></ruby><ruby>洗<rt>ㄒㄧˇ</rt></ruby><ruby>手<rt>ㄕㄡˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'O', explain: '對喔！洗乾淨才不會把細菌吃下肚！' },
          { type: 'OX', visual: '🍜', q: '<ruby>泡<rt>ㄆㄠˋ</rt></ruby><ruby>麵<rt>ㄇㄧㄢˋ</rt></ruby><ruby>湯<rt>ㄊㄤ</rt></ruby><ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>鹹<rt>ㄒㄧㄢˊ</rt></ruby>，<ruby>要<rt>ㄧㄠˋ</rt></ruby><ruby>喝<rt>ㄏㄜ</rt></ruby><ruby>光<rt>ㄍㄨㄤ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'X', explain: '不行喔！湯太鹹了，喝光會口渴喔！' },
          { type: 'OX', visual: '🍬', q: '<ruby>糖<rt>ㄊㄤˊ</rt></ruby><ruby>果<rt>ㄍㄨㄛˇ</rt></ruby><ruby>吃<rt>ㄔ</rt></ruby><ruby>很<rt>ㄏㄣˇ</rt></ruby><ruby>多<rt>ㄉㄨㄛ</rt></ruby>，<ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'X', explain: '糖果要少吃，才不會蛀牙又變胖！' },
          { type: 'OX', visual: '🍟', q: '<ruby>薯<rt>ㄕㄨˇ</rt></ruby><ruby>條<rt>ㄊㄧㄠˊ</rt></ruby><ruby>天<rt>ㄊㄧㄢ</rt></ruby><ruby>天<rt>ㄊㄧㄢ</rt></ruby><ruby>吃<rt>ㄔ</rt></ruby>，<ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'X', explain: '薯條又油又鹹，少吃油炸食物、多選清蒸水煮更健康！' },
          { type: 'OX', visual: '🪥', q: '<ruby>早<rt>ㄗㄠˇ</rt></ruby><ruby>晚<rt>ㄨㄢˇ</rt></ruby><ruby>要<rt>ㄧㄠˋ</rt></ruby><ruby>刷<rt>ㄕㄨㄚ</rt></ruby><ruby>牙<rt>ㄧㄚˊ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'O', explain: '對喔！牙齒乾淨，吃東西才香噴噴！' },
          { type: 'OX', visual: '🍎', q: '<ruby>吃<rt>ㄔ</rt></ruby><ruby>水<rt>ㄕㄨㄟˇ</rt></ruby><ruby>果<rt>ㄍㄨㄛˇ</rt></ruby><ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'O', explain: '水果營養多多，讓人頭好壯壯！' },
          { type: 'OX', visual: '🥤', q: '<ruby>汽<rt>ㄑㄧˋ</rt></ruby><ruby>水<rt>ㄕㄨㄟˇ</rt></ruby><ruby>當<rt>ㄉㄤ</rt></ruby><ruby>開<rt>ㄎㄞ</rt></ruby><ruby>水<rt>ㄕㄨㄟˇ</rt></ruby><ruby>喝<rt>ㄏㄜ</rt></ruby>，<ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'X', explain: '不行喔！口渴要喝白開水！' },
          { type: 'OX', visual: '🌙', q: '<ruby>熬<rt>ㄠˊ</rt></ruby><ruby>夜<rt>ㄧㄝˋ</rt></ruby><ruby>不<rt>ㄅㄨˋ</rt></ruby><ruby>睡<rt>ㄕㄨㄟˋ</rt></ruby><ruby>覺<rt>ㄐㄧㄠˋ</rt></ruby>，<ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'X', explain: '早點睡覺，小腎臟才能休息喔！' },
          { type: 'OX', visual: '❤️', q: '<ruby>要<rt>ㄧㄠˋ</rt></ruby><ruby>愛<rt>ㄞˋ</rt></ruby><ruby>護<rt>ㄏㄨˋ</rt></ruby><ruby>小<rt>ㄒㄧㄠˇ</rt></ruby><ruby>身<rt>ㄕㄣ</rt></ruby><ruby>體<rt>ㄊㄧˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？', answer: 'O', explain: '對！愛護小身體，你就是護腎小超人！' },
          {
            type: 'CHOICE', visual: '😋',
            q: '<ruby>口<rt>ㄎㄡˇ</rt></ruby><ruby>渴<rt>ㄎㄜˇ</rt></ruby><ruby>喝<rt>ㄏㄜ</rt></ruby><ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>一<rt>ㄧˋ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>白<rt>ㄅㄞˊ</rt></ruby><ruby>開<rt>ㄎㄞ</rt></ruby><ruby>水<rt>ㄕㄨㄟˇ</rt></ruby>', emoji: '💧' },
              { id: 'B', label: '<ruby>甜<rt>ㄊㄧㄢˊ</rt></ruby><ruby>飲<rt>ㄧㄣˇ</rt></ruby><ruby>料<rt>ㄌㄧㄠˋ</rt></ruby>', emoji: '🧋' }
            ],
            answer: 'A', explain: '答對了！白開水最解渴又健康！'
          },
          {
            type: 'CHOICE', visual: '🚽',
            q: '<ruby>想<rt>ㄒㄧㄤˇ</rt></ruby><ruby>尿<rt>ㄋㄧㄠˋ</rt></ruby><ruby>尿<rt>ㄋㄧㄠˋ</rt></ruby><ruby>怎<rt>ㄗㄣˇ</rt></ruby><ruby>麼<rt>ㄇㄜ˙</rt></ruby><ruby>辦<rt>ㄅㄢˋ</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>去<rt>ㄑㄩˋ</rt></ruby><ruby>廁<rt>ㄘㄜˋ</rt></ruby><ruby>所<rt>ㄙㄨㄛˇ</rt></ruby>', emoji: '🚽' },
              { id: 'B', label: '<ruby>憋<rt>ㄅㄧㄝ</rt></ruby><ruby>住<rt>ㄓㄨˋ</rt></ruby><ruby>它<rt>ㄊㄚ</rt></ruby>', emoji: '😣' }
            ],
            answer: 'A', explain: '答對囉！想尿尿馬上去廁所！'
          },
          {
            type: 'CHOICE', visual: '🍽️',
            q: '<ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>比<rt>ㄅㄧˇ</rt></ruby><ruby>較<rt>ㄐㄧㄠˋ</rt></ruby><ruby>健<rt>ㄐㄧㄢˋ</rt></ruby><ruby>康<rt>ㄎㄤ</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>蔬<rt>ㄕㄨ</rt></ruby><ruby>菜<rt>ㄘㄞˋ</rt></ruby>', emoji: '🥦' },
              { id: 'B', label: '<ruby>洋<rt>ㄧㄤˊ</rt></ruby><ruby>芋<rt>ㄩˋ</rt></ruby><ruby>片<rt>ㄆㄧㄢˋ</rt></ruby>', emoji: '🍟' }
            ],
            answer: 'A', explain: '真棒！蔬菜多多最健康！'
          },
          {
            type: 'CHOICE', visual: '🤒',
            q: '<ruby>生<rt>ㄕㄥ</rt></ruby><ruby>病<rt>ㄅㄧㄥˋ</rt></ruby><ruby>了<rt>ㄌㄜ˙</rt></ruby><ruby>要<rt>ㄧㄠˋ</rt></ruby><ruby>找<rt>ㄓㄠˇ</rt></ruby><ruby>誰<rt>ㄕㄟˊ</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>醫<rt>ㄧ</rt></ruby><ruby>生<rt>ㄕㄥ</rt></ruby>', emoji: '👨‍⚕️' },
              { id: 'B', label: '<ruby>自<rt>ㄗˋ</rt></ruby><ruby>己<rt>ㄐㄧˇ</rt></ruby><ruby>吃<rt>ㄔ</rt></ruby><ruby>藥<rt>ㄧㄠˋ</rt></ruby>', emoji: '💊' }
            ],
            answer: 'A', explain: '答對了！生病要給醫生檢查！'
          },
          {
            type: 'CHOICE', visual: '⏰',
            q: '<ruby>晚<rt>ㄨㄢˇ</rt></ruby><ruby>上<rt>ㄕㄤˋ</rt></ruby><ruby>要<rt>ㄧㄠˋ</rt></ruby><ruby>怎<rt>ㄗㄣˇ</rt></ruby><ruby>麼<rt>ㄇㄜ˙</rt></ruby><ruby>睡<rt>ㄕㄨㄟˋ</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>早<rt>ㄗㄠˇ</rt></ruby><ruby>點<rt>ㄉㄧㄢˇ</rt></ruby><ruby>睡<rt>ㄕㄨㄟˋ</rt></ruby>', emoji: '😴' },
              { id: 'B', label: '<ruby>玩<rt>ㄨㄢˊ</rt></ruby><ruby>整<rt>ㄓㄥˇ</rt></ruby><ruby>夜<rt>ㄧㄝˋ</rt></ruby>', emoji: '📱' }
            ],
            answer: 'A', explain: '很棒喔！早睡早起精神好！'
          },
          {
            type: 'CHOICE', visual: '🍎',
            q: '<ruby>點<rt>ㄉㄧㄢˇ</rt></ruby><ruby>心<rt>ㄒㄧㄣ</rt></ruby><ruby>吃<rt>ㄔ</rt></ruby><ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>一<rt>ㄧˋ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>水<rt>ㄕㄨㄟˇ</rt></ruby><ruby>果<rt>ㄍㄨㄛˇ</rt></ruby>', emoji: '🍎' },
              { id: 'B', label: '<ruby>糖<rt>ㄊㄤˊ</rt></ruby><ruby>果<rt>ㄍㄨㄛˇ</rt></ruby>', emoji: '🍬' }
            ],
            answer: 'A', explain: '水果甜甜又營養，最棒了！'
          },
          {
            type: 'CHOICE', visual: '🙌',
            q: '<ruby>手<rt>ㄕㄡˇ</rt></ruby><ruby>髒<rt>ㄗㄤ</rt></ruby><ruby>髒<rt>ㄗㄤ</rt></ruby><ruby>怎<rt>ㄗㄣˇ</rt></ruby><ruby>麼<rt>ㄇㄜ˙</rt></ruby><ruby>辦<rt>ㄅㄢˋ</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>洗<rt>ㄒㄧˇ</rt></ruby><ruby>洗<rt>ㄒㄧˇ</rt></ruby><ruby>手<rt>ㄕㄡˇ</rt></ruby>', emoji: '🧼' },
              { id: 'B', label: '<ruby>抓<rt>ㄓㄨㄚ</rt></ruby><ruby>食<rt>ㄕˊ</rt></ruby><ruby>物<rt>ㄨˋ</rt></ruby>', emoji: '🍔' }
            ],
            answer: 'A', explain: '對喔！吃飯前要記得洗手！'
          },
          {
            type: 'CHOICE', visual: '☀️',
            q: '<ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>習<rt>ㄒㄧˊ</rt></ruby><ruby>慣<rt>ㄍㄨㄢˋ</rt></ruby><ruby>最<rt>ㄗㄨㄟˋ</rt></ruby><ruby>棒<rt>ㄅㄤˋ</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>去<rt>ㄑㄩˋ</rt></ruby><ruby>運<rt>ㄩㄣˋ</rt></ruby><ruby>動<rt>ㄉㄨㄥˋ</rt></ruby>', emoji: '🏃' },
              { id: 'B', label: '<ruby>一<rt>ㄧˋ</rt></ruby><ruby>直<rt>ㄓˊ</rt></ruby><ruby>躺<rt>ㄊㄤˇ</rt></ruby>', emoji: '🛋️' }
            ],
            answer: 'A', explain: '天天動一動，身體最健康！'
          },
          {
            type: 'CHOICE', visual: '🧂',
            q: '<ruby>菜<rt>ㄘㄞˋ</rt></ruby><ruby>要<rt>ㄧㄠˋ</rt></ruby><ruby>怎<rt>ㄗㄣˇ</rt></ruby><ruby>麼<rt>ㄇㄜ˙</rt></ruby><ruby>吃<rt>ㄔ</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>少<rt>ㄕㄠˇ</rt></ruby><ruby>加<rt>ㄐㄧㄚ</rt></ruby><ruby>鹽<rt>ㄧㄢˊ</rt></ruby>', emoji: '🥗' },
              { id: 'B', label: '<ruby>很<rt>ㄏㄣˇ</rt></ruby><ruby>鹹<rt>ㄒㄧㄢˊ</rt></ruby><ruby>鹹<rt>ㄒㄧㄢˊ</rt></ruby>', emoji: '🧂' }
            ],
            answer: 'A', explain: '對喔！少鹽最保護小腎臟！'
          },
          {
            type: 'CHOICE', visual: '💊',
            q: '<ruby>藥<rt>ㄧㄠˋ</rt></ruby><ruby>藥<rt>ㄧㄠˋ</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby><ruby>糖<rt>ㄊㄤˊ</rt></ruby><ruby>果<rt>ㄍㄨㄛˇ</rt></ruby><ruby>嗎<rt>ㄇㄚ˙</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>不<rt>ㄅㄨˊ</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby><ruby>喔<rt>ㄛ</rt></ruby>', emoji: '🚫' },
              { id: 'B', label: '<ruby>是<rt>ㄕˋ</rt></ruby><ruby>糖<rt>ㄊㄤˊ</rt></ruby><ruby>果<rt>ㄍㄨㄛˇ</rt></ruby>', emoji: '🍬' }
            ],
            answer: 'A', explain: '答對！藥不能當糖果吃喔！'
          },
          {
            type: 'CHOICE', visual: '💧',
            q: '<ruby>小<rt>ㄒㄧㄠˇ</rt></ruby><ruby>腎<rt>ㄕㄣˋ</rt></ruby><ruby>臟<rt>ㄗㄤˋ</rt></ruby><ruby>喜<rt>ㄒㄧˇ</rt></ruby><ruby>歡<rt>ㄏㄨㄢ</rt></ruby><ruby>誰<rt>ㄕㄟˊ</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>白<rt>ㄅㄞˊ</rt></ruby><ruby>開<rt>ㄎㄞ</rt></ruby><ruby>水<rt>ㄕㄨㄟˇ</rt></ruby>', emoji: '💧' },
              { id: 'B', label: '<ruby>汽<rt>ㄑㄧˋ</rt></ruby><ruby>水<rt>ㄕㄨㄟˇ</rt></ruby>', emoji: '🥤' }
            ],
            answer: 'A', explain: '沒錯！小腎臟最喜歡白開水！'
          },
          {
            type: 'CHOICE', visual: '❤️',
            q: '<ruby>當<rt>ㄉㄤ</rt></ruby><ruby>護<rt>ㄏㄨˋ</rt></ruby><ruby>腎<rt>ㄕㄣˋ</rt></ruby><ruby>超<rt>ㄔㄠ</rt></ruby><ruby>人<rt>ㄖㄣˊ</rt></ruby><ruby>要<rt>ㄧㄠˋ</rt></ruby>？',
            options: [
              { id: 'A', label: '<ruby>喝<rt>ㄏㄜ</rt></ruby><ruby>水<rt>ㄕㄨㄟˇ</rt></ruby><ruby>運<rt>ㄩㄣˋ</rt></ruby><ruby>動<rt>ㄉㄨㄥˋ</rt></ruby>', emoji: '🦸' },
              { id: 'B', label: '<ruby>憋<rt>ㄅㄧㄝ</rt></ruby><ruby>尿<rt>ㄋㄧㄠˋ</rt></ruby><ruby>吃<rt>ㄔ</rt></ruby><ruby>糖<rt>ㄊㄤˊ</rt></ruby>', emoji: '🙅' }
            ],
            answer: 'A', explain: '太棒了！你就是小小護腎超人！'
          }
        ]
      },

      teen: {
        key: 'teen',
        name: '青少年版',
        pill: '青少年版｜護腎挑戰賽 ⚡',
        emoji: '⚡',
        titleHtml: '護腎挑戰賽<br /><span class="theme-primary-text">迷思大破解</span>',
        descHtml: '<p class="mb-1">🎯 答對 <span class="font-black text-xl mx-0.5">5</span> 題破關領取好禮！</p><p>❤️ 共有 <span class="font-black text-xl mx-0.5">3</span> 顆愛心（錯 3 題須重玩）</p>',
        confetti: '🔥',
        headline: 'Respect！挑戰成功！',
        badgeText: '青少年版｜護腎挑戰賽達人',
        questions: [
          { type: 'OX', visual: '🧋', q: '每天一杯全糖手搖飲當水喝，只要年輕就不會傷腎？', answer: 'X', explain: '高糖飲料會增加肥胖與糖尿病風險，是未來慢性腎病的大魔王。' },
          { type: 'OX', visual: '🍜', q: '熬夜配泡麵把湯喝光光，對腎臟負擔很大？', answer: 'O', explain: '沒錯！一碗泡麵的鈉含量常超過整天建議上限。' },
          { type: 'OX', visual: '🎮', q: '打電動排位賽正關鍵，憋尿 2 小時沒關係？', answer: 'X', explain: '憋尿易造成泌尿道感染，細菌往上跑甚至傷到腎臟！' },
          { type: 'OX', visual: '⚡', q: '用能量飲料完全取代白開水，對腎臟更好？', answer: 'X', explain: '日常補水還是白開水最好，能量飲糖分與咖啡因過高。' },
          { type: 'OX', visual: '💊', q: '頭痛或運動痠痛時，自己連續吃止痛藥對腎臟無害？', answer: 'X', explain: '長期亂吃止痛藥（尤其消炎止痛藥）可能導致急性腎損傷。' },
          { type: 'OX', visual: '🚬', q: '抽電子煙或紙菸，都不會影響腎臟健康？', answer: 'X', explain: '尼古丁會收縮血管、減少腎臟血流，加速腎功能退化！' },
          { type: 'OX', visual: '💧', q: '運動大量流汗後，適量補充白開水有助保護腎臟？', answer: 'O', explain: '對！流汗不補水會讓尿液濃縮，增加腎結石與感染風險。' },
          { type: 'OX', visual: '🍟', q: '洋芋片、鹽酥雞等高鈉零食吃太多，會增加腎臟負擔？', answer: 'O', explain: '高鈉會導致血壓升高、身體水腫，讓腎臟過勞。' },
          { type: 'OX', visual: '😴', q: '長期熬夜睡不飽，身體與腎臟都無法好好修復？', answer: 'O', explain: '充足睡眠能穩定血壓與代謝，保護腎臟健康。' },
          { type: 'OX', visual: '⚖️', q: '維持健康體重（正常 BMI），也能降低未來腎臟病風險？', answer: 'O', explain: '沒錯！肥胖容易引起三高，進而傷害腎臟。' },
          { type: 'OX', visual: '🥤', q: '運動飲料很健康，不運動時也可以天天當水喝？', answer: 'X', explain: '運動飲料含糖與電解質，沒大量流汗喝太多反而傷身。' },
          { type: 'OX', visual: '🧂', q: '吃火鍋多沾沙茶醬與醬油，對腎臟沒有影響？', answer: 'X', explain: '沾醬是隱形鈉炸彈，少沾醬最護腎！' },
          { type: 'OX', visual: '🥦', q: '飲食均衡、多吃天然蔬果，少吃加工食品最護腎？', answer: 'O', explain: '天然原型食物少添加物、少鈉，腎臟最輕鬆！' },
          { type: 'OX', visual: '🚽', q: '每天觀察尿液顏色，太深黃代表可能水喝太少？', answer: 'O', explain: '淡黃色最理想，顏色太深記得趕快補水！' },
          { type: 'OX', visual: '💪', q: '為了練肌肉亂吃來路不明的補劑，可能害腎臟受傷？', answer: 'O', explain: '不明來源的補充品或過量高蛋白粉可能加重腎臟代謝負擔。' },
          { type: 'OX', visual: '🏃', q: '規律運動可以幫助控制血壓與血糖，間接保護腎臟？', answer: 'O', explain: '每週規律運動好處多多，對心血管與腎臟都有幫助！' },
          { type: 'OX', visual: '🍵', q: '喝「無糖茶」雖然好，但不能完全取代白開水？', answer: 'O', explain: '適度無糖茶可以，但白開水仍是最無負擔的補水首選。' },
          { type: 'OX', visual: '🩺', q: '年輕人完全不可能得腎臟病，所以不用在意？', answer: 'X', explain: '壞習慣從年輕累積，現在保養才是一輩子的本錢！' },
          { type: 'OX', visual: '🍺', q: '未成年喝酒除了違法，還會傷肝傷腎影響發育？', answer: 'O', explain: '絕對要遠離酒精，保護正在發育的身體！' },
          { type: 'OX', visual: '🧼', q: '保持良好衛生習慣、不憋尿，能預防泌尿道發炎？', answer: 'O', explain: '預防感染就是保護腎臟的第一步。' },
          { type: 'CHOICE', visual: '🧋', q: '口渴想買飲料，哪個選擇最不傷腎？', options: [{ id: 'A', label: '無糖茶/白開水', emoji: '💧' }, { id: 'B', label: '全糖珍奶', emoji: '🧋' }], answer: 'A', explain: '減糖少負擔，白開水更是零熱量首選！' },
          { type: 'CHOICE', visual: '🍜', q: '宵夜吃泡麵時，怎麼做比較護腎？', options: [{ id: 'A', label: '醬料放一半不喝湯', emoji: '✅' }, { id: 'B', label: '全放把湯喝光', emoji: '🍜' }], answer: 'A', explain: '減少鈉攝取，能大幅減輕腎臟工作量。' },
          { type: 'CHOICE', visual: '💊', q: '生理痛或運動拉傷，止痛藥怎麼吃最安全？', options: [{ id: 'A', label: '痛就自己多吞兩顆', emoji: '⚠️' }, { id: 'B', label: '諮詢醫師或藥師', emoji: '🩺' }], answer: 'B', explain: '正確用藥才能止痛又不傷腎！' },
          { type: 'CHOICE', visual: '😴', q: '哪個習慣最容易讓腎臟提早「過勞」？', options: [{ id: 'A', label: '睡飽喝足有運動', emoji: '💪' }, { id: 'B', label: '熬夜炸物加手搖', emoji: '🍟' }], answer: 'B', explain: '熬夜＋高油高鹽高糖是最傷腎的組合技！' },
          { type: 'CHOICE', visual: '💧', q: '一般狀況下，哪種尿液顏色代表水分充足？', options: [{ id: 'A', label: '清澈淡黃色', emoji: '✨' }, { id: 'B', label: '深茶褐色', emoji: '🟤' }], answer: 'A', explain: '淡黃色代表水分剛剛好，深色代表要喝水囉！' },
          { type: 'CHOICE', visual: '🚬', q: '同學遞給你電子煙，怎麼做最保護自己？', options: [{ id: 'A', label: '勇敢說不拒絕', emoji: '🙅' }, { id: 'B', label: '試一口沒差', emoji: '💨' }], answer: 'A', explain: '遠離菸品與電子煙，血管與腎臟更健康！' },
          { type: 'CHOICE', visual: '🎮', q: '追劇打電動正精彩卻想尿尿，該怎麼辦？', options: [{ id: 'A', label: '暫停先去上廁所', emoji: '🚽' }, { id: 'B', label: '憋到結束再去', emoji: '😣' }], answer: 'A', explain: '憋尿容易發炎感染，千萬不要忍！' },
          { type: 'CHOICE', visual: '🥗', q: '買便當想吃得更健康護腎，可以？', options: [{ id: 'A', label: '多選青菜少炸物', emoji: '🥦' }, { id: 'B', label: '白飯淋滿滿肉燥', emoji: '🍛' }], answer: 'A', explain: '少油少鹽多蔬果，吃起來清爽沒負擔！' },
          { type: 'CHOICE', visual: '🏃', q: '大太陽下打球流很多汗，中場休息喝什麼？', options: [{ id: 'A', label: '白開水適量補充', emoji: '💧' }, { id: 'B', label: '冰可樂灌一整罐', emoji: '🥤' }], answer: 'A', explain: '補充水分最解渴，身體恢復更快！' },
          { type: 'CHOICE', visual: '🏥', q: '如果想確認自己的腎臟健不健康，最準確的方法是？', options: [{ id: 'A', label: '抽血與驗尿檢查', emoji: '🧪' }, { id: 'B', label: '自己捏捏看腰', emoji: '🤷' }], answer: 'A', explain: '早期腎臟病通常沒症狀，抽血驗尿最準確！' }
        ]
      },

      adult: {
        key: 'adult',
        name: '成人版',
        pill: '成人版｜護腎健康達人 🩺',
        emoji: '🩺',
        titleHtml: '護腎健康達人<br /><span class="theme-primary-text">快問快答</span>',
        descHtml: '<p class="mb-1">🎯 答對 <span class="font-black text-xl mx-0.5">5</span> 題領取過關好禮！</p><p>❤️ 共有 <span class="font-black text-xl mx-0.5">3</span> 顆愛心（錯 3 題須重玩）</p>',
        confetti: '🎉',
        headline: '恭喜過關！',
        badgeText: '成人版｜護腎健康達人',
        questions: [
          { type: 'OX', visual: '🩻', q: '只要覺得「腰痠背痛」，就一定是腎臟壞掉了嗎？', answer: 'X', explain: '腰痠多半是肌肉或脊椎問題，早期腎臟病通常沒有感覺，抽血驗尿最準！' },
          { type: 'OX', visual: '🫧', q: '小便出現「泡泡久久不散」，是腎臟求救的警訊之一？', answer: 'O', explain: '護腎五字訣「泡、水、高、貧、倦」：泡泡尿、水腫、高血壓、貧血、疲倦。' },
          { type: 'OX', visual: '🦵', q: '下肢水腫（按下去凹陷沒彈性）可能與腎功能有關？', answer: 'O', explain: '腎臟無法順利排出水分與鈉離子，或蛋白流失時，常出現水腫症狀。' },
          { type: 'OX', visual: '🩸', q: '高血壓控制不好，會加重腎臟微血管的損害？', answer: 'O', explain: '高血壓與腎臟病互為因果，穩定血壓是最重要的護腎方法之一。' },
          { type: 'OX', visual: '💉', q: '台灣洗腎人口中，最常見的原因是「糖尿病」病變？', answer: 'O', explain: '長期高血糖會損害腎絲球，糖友務必按時控糖並定期驗尿。' },
          { type: 'OX', visual: '💊', q: '關節痛時自己買 NSAIDs 消炎止痛藥長期吃，對腎臟安全？', answer: 'X', explain: 'NSAIDs 類止痛藥長期或過量使用容易傷腎，應依醫囑服用。' },
          { type: 'OX', visual: '🌿', q: '來路不明的偏方、草藥「純天然」，吃了不會傷腎？', answer: 'X', explain: '部分草藥含腎毒性成分（如馬兜鈴酸），切勿購買服用不明偏方。' },
          { type: 'OX', visual: '🍞', q: '吃起來「不會鹹」的食物（如白吐司、麵線），鈉含量一定很低？', answer: 'X', explain: '許多加工食品藏有「隱形鈉」，建議多看營養標示。' },
          { type: 'OX', visual: '🧪', q: '早期慢性腎臟病大多沒症狀，需靠抽血（eGFR）與驗尿（蛋白尿）發現？', answer: 'O', explain: '沒錯！定期健檢才能早期揪出「沉默的殺手」。' },
          { type: 'OX', visual: '🏥', q: '做電腦斷層打「顯影劑」前，腎功能較差的人應告知醫師評估？', answer: 'O', explain: '醫師會依據腎功能評估是否補充水分或替代檢查，保護腎臟。' },
          { type: 'OX', visual: '🚬', q: '戒菸可以減緩慢性腎臟病惡化的速度？', answer: 'O', explain: '吸菸會造成血管收縮與動脈硬化，戒菸對心腎都有極大好處。' },
          { type: 'OX', visual: '💧', q: '已經進入「嚴重腎衰竭或洗腎」限水的腎友，也要拼命多喝水？', answer: 'X', explain: '一般人需多喝水，但需限水的腎友應依醫師指示控制飲水量。' },
          { type: 'OX', visual: '🥩', q: '慢性腎臟病患為了護腎，不需要依分期控制蛋白質攝取？', answer: 'X', explain: '中重度慢性腎病患者通常需適當低蛋白飲食，請與營養師討論。' },
          { type: 'OX', visual: '🍌', q: '腎功能不良且血鉀偏高的人，要小心高鉀水果（如香蕉、楊桃）？', answer: 'O', explain: '楊桃更是腎友絕對禁忌，含神經毒素無法正常代謝。' },
          { type: 'OX', visual: '🧀', q: '內臟、加工肉品、全穀類含「磷」較高，腎友需適量控制？', answer: 'O', explain: '高血磷可能引發血管鈣化與皮膚搔癢，需配合飲食控制。' },
          { type: 'OX', visual: '🧂', q: '市售「低鈉鹽」用鉀取代鈉，所有腎臟病患都可以放心吃？', answer: 'X', explain: '低鈉鹽鉀含量高，容易導致腎友高血鉀，危險性極高！' },
          { type: 'OX', visual: '🏃', q: '規律且適度的有氧運動，有助於控制三高並保護腎臟？', answer: 'O', explain: '建議每週累積 150 分鐘中等強度運動。' },
          { type: 'OX', visual: '😴', q: '長期莫名其妙容易疲倦、貧血，也可能是腎臟發出的警訊？', answer: 'O', explain: '腎臟會分泌紅血球生成素，功能退化時易造成貧血與疲倦。' },
          { type: 'OX', visual: '🩺', q: '發現蛋白尿或腎功能下降，只要沒不舒服就不用回診追蹤？', answer: 'X', explain: '早期介入治療與生活調整，能有效延緩甚至避免洗腎！' },
          { type: 'OX', visual: '❤️', q: '高血脂（膽固醇過高）也會增加腎臟血管硬化的風險？', answer: 'O', explain: '控制好血壓、血糖、血脂「三高」，就是最穩固的護腎防線。' },
          { type: 'CHOICE', visual: '💡', q: '護腎五字訣「泡、水、高、貧、倦」的「泡」是指？', options: [{ id: 'A', label: '泡泡尿久久不散', emoji: '🫧' }, { id: 'B', label: '天天去泡溫泉', emoji: '♨️' }], answer: 'A', explain: '小便出現綿密不易散去的泡泡，應盡快驗尿檢查蛋白尿。' },
          { type: 'CHOICE', visual: '🧪', q: '政府成人健檢中，哪兩項檢查最能早期發現腎臟病？', options: [{ id: 'A', label: '抽血＋驗尿', emoji: '✅' }, { id: 'B', label: '量身高＋視力', emoji: '📏' }], answer: 'A', explain: '透過抽血看肌酸酐/eGFR 與驗尿看蛋白尿，最為準確！' },
          { type: 'CHOICE', visual: '🧂', q: '腎臟病患想替菜色提味，哪一種調味料應「避免」使用？', options: [{ id: 'A', label: '天然蔥薑蒜', emoji: '🧄' }, { id: 'B', label: '高鉀低鈉鹽', emoji: '⚠️' }], answer: 'B', explain: '低鈉鹽含鉀量高，限鉀腎友食用恐引發心律不整風險。' },
          { type: 'CHOICE', visual: '🌿', q: '親友熱心推薦「顧腎神奇草藥粉」，您應該？', options: [{ id: 'A', label: '婉拒並諮詢醫師', emoji: '👨‍⚕️' }, { id: 'B', label: '先吃一個月試試', emoji: '🚫' }], answer: 'A', explain: '遵循「不聽、不信、不買、不吃、不推薦」五不原則最安心！' },
          { type: 'CHOICE', visual: '⭐', q: '哪一種水果是所有慢性腎臟病患都應該「絕對禁吃」的？', options: [{ id: 'A', label: '楊桃', emoji: '⭐' }, { id: 'B', label: '蘋果', emoji: '🍎' }], answer: 'A', explain: '楊桃含有腎友無法代謝的神經毒素，嚴重可能危及生命。' },
          { type: 'CHOICE', visual: '💊', q: '慢性病藥物（如降血壓藥）覺得最近沒症狀，可以？', options: [{ id: 'A', label: '依醫囑持續按時吃', emoji: '✅' }, { id: 'B', label: '自行停藥省麻煩', emoji: '❌' }], answer: 'A', explain: '擅自停藥會讓血壓血糖飆升，反而更快傷害腎臟！' },
          { type: 'CHOICE', visual: '🍜', q: '外食族想減少「鈉」攝取，哪個做法最有效？', options: [{ id: 'A', label: '少喝湯、少沾醬', emoji: '🥗' }, { id: 'B', label: '多淋滷汁才夠味', emoji: '🍛' }], answer: 'A', explain: '湯頭與醬汁往往是整餐鈉含量最高的地方。' },
          { type: 'CHOICE', visual: '📊', q: '抽血報告上的「eGFR」數值代表什麼意義？', options: [{ id: 'A', label: '腎臟過濾功能指標', emoji: '🩺' }, { id: 'B', label: '骨質疏鬆指數', emoji: '🦴' }], answer: 'A', explain: 'eGFR 腎絲球過濾率越低，代表腎功能越弱，需定期追蹤。' },
          { type: 'CHOICE', visual: '❤️', q: '哪一個族群屬於慢性腎臟病的「高風險族群」？', options: [{ id: 'A', label: '三高與腎病家族史者', emoji: '⚠️' }, { id: 'B', label: '規律健檢的運動族', emoji: '🏃' }], answer: 'A', explain: '糖尿病、高血壓、高血脂及家族史族群應每年定期篩檢。' },
          { type: 'CHOICE', visual: '🏥', q: '做健康檢查或就醫看診時，哪個觀念最正確？', options: [{ id: 'A', label: '主動告知目前用藥史', emoji: '📋' }, { id: 'B', label: '隱瞞自己吃過成藥', emoji: '🙊' }], answer: 'A', explain: '讓醫師完整了解用藥與保健品，才能避免藥物交互作用與傷腎！' }
        ]
      }
    };

    const TARGET_CORRECT = 5;
    const MAX_WRONG = 3;

    let currentModeKey = 'adult';
    let shuffledPool = [];
    let poolIndex = 0;
    let correctCount = 0;
    let wrongCount = 0;
    let isAnswered = false;
    let currentQrMode = 'all';

    // DOM 元素
    const modeTabs = document.querySelectorAll('.mode-tab');
    const viewWelcome = document.getElementById('view-welcome');
    const viewQuiz = document.getElementById('view-quiz');
    const viewWin = document.getElementById('view-win');
    const viewLose = document.getElementById('view-lose');

    const welcomeEmoji = document.getElementById('welcome-emoji');
    const welcomeVersionPill = document.getElementById('welcome-version-pill');
    const welcomeTitle = document.getElementById('welcome-title');
    const welcomeDesc = document.getElementById('welcome-desc');

    const btnStart = document.getElementById('btn-start');
    const btnBackHome = document.getElementById('btn-back-home');
    const btnNext = document.getElementById('btn-next');
    const btnWinHome = document.getElementById('btn-win-home');
    const btnWinRestart = document.getElementById('btn-win-restart');
    const btnLoseHome = document.getElementById('btn-lose-home');
    const btnLoseRestart = document.getElementById('btn-lose-restart');

    const quizStars = document.getElementById('quiz-stars');
    const quizHearts = document.getElementById('quiz-hearts');
    const quizModeChip = document.getElementById('quiz-mode-chip');
    const quizTypeBadge = document.getElementById('quiz-type-badge');
    const quizVisual = document.getElementById('quiz-visual');
    const questionEl = document.getElementById('quiz-question');
    const answerButtonsContainer = document.getElementById('answer-buttons');

    const feedbackBox = document.getElementById('feedback-box');
    const feedbackIcon = document.getElementById('feedback-icon');
    const feedbackTitle = document.getElementById('feedback-title');
    const feedbackCorrectAnswer = document.getElementById('feedback-correct-answer');
    const feedbackExplanation = document.getElementById('feedback-explanation');

    const winConfetti = document.getElementById('win-confetti');
    const winHeadline = document.getElementById('win-headline');
    const winStats = document.getElementById('win-stats');
    const badgeVersionLabel = document.getElementById('badge-version-label');
    const badgeTimestamp = document.getElementById('badge-timestamp');
    const loseStats = document.getElementById('lose-stats');

    // QR 彈窗
    const qrModal = document.getElementById('qr-modal');
    const btnStaffQr = document.getElementById('btn-staff-qr');
    const btnCloseQr = document.getElementById('btn-close-qr');
    const btnCopyUrl = document.getElementById('btn-copy-url');
    const copyToast = document.getElementById('copy-toast');
    const qrCanvasWrap = document.getElementById('qrcode-canvas-wrap');
    const qrTargetLabel = document.getElementById('qr-target-label');
    const qrModeButtons = document.querySelectorAll('.qr-mode-btn');

    function applyMode(modeKey) {
      if (!MODES[modeKey]) modeKey = 'adult';
      currentModeKey = modeKey;
      const mode = MODES[modeKey];
      document.body.setAttribute('data-theme', modeKey);

      modeTabs.forEach((tab) => {
        tab.setAttribute('data-active', tab.getAttribute('data-mode') === modeKey ? 'true' : 'false');
      });

      welcomeEmoji.textContent = mode.emoji;
      welcomeVersionPill.textContent = mode.pill;
      welcomeTitle.innerHTML = mode.titleHtml;
      welcomeDesc.innerHTML = mode.descHtml;
      quizModeChip.textContent = mode.name;
    }

    function shuffle(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function showView(name) {
      viewWelcome.classList.add('hidden');
      viewQuiz.classList.add('hidden');
      viewWin.classList.add('hidden');
      viewLose.classList.add('hidden');
      if (name === 'welcome') viewWelcome.classList.remove('hidden');
      if (name === 'quiz') viewQuiz.classList.remove('hidden');
      if (name === 'win') viewWin.classList.remove('hidden');
      if (name === 'lose') viewLose.classList.remove('hidden');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function updateStatusBar() {
      quizStars.textContent = '⭐'.repeat(correctCount) + '☆'.repeat(Math.max(0, TARGET_CORRECT - correctCount));
      const remain = Math.max(0, MAX_WRONG - wrongCount);
      quizHearts.textContent = '❤️'.repeat(remain) + '🖤'.repeat(wrongCount);
    }

    /**
     * 將幼兒版 <rt> 內的輕聲符號（˙）自動抽離並置於注音符號「正上方」
     * 例如：<rt>ㄇㄚ˙</rt> 或 <rt>˙ㄇㄚ</rt>
     * 轉換為：<rt><span class="tone-dot">˙</span><span class="bopo-body">ㄇㄚ</span></rt>
     * 並將最後一個 <ruby> 字與緊接的標點符號（？ / ? / 。）包在 .nowrap-tail 內，避免標點單獨換行
     */
    function formatBopomofo(html) {
      if (!html) return '';
      const formatted = html.replace(/<rt>(.*?)<\/rt>/g, (match, raw) => {
        const text = raw.trim();
        const isLightTone = text.includes('˙');
        if (isLightTone) {
          const clean = text.replace(/˙/g, '');
          return `<rt><span class="tone-dot">˙</span><span class="bopo-body">${clean}</span></rt>`;
        }
        return `<rt><span class="bopo-body">${text}</span></rt>`;
      });
      // 將緊接在問號或句號前的最後一個字與標點綁定在同一行
      return formatted.replace(/(<ruby>[\s\S]*?<\/ruby>)\s*([？?。！!])/g, '<span class="nowrap-tail" style="white-space: nowrap;">$1$2</span>');
    }

    function startGame() {
      const mode = MODES[currentModeKey];
      shuffledPool = shuffle(mode.questions);
      poolIndex = 0;
      correctCount = 0;
      wrongCount = 0;
      isAnswered = false;
      updateStatusBar();
      renderQuestion();
      showView('quiz');
    }

    function renderQuestion() {
      if (poolIndex >= shuffledPool.length) {
        shuffledPool = shuffle(MODES[currentModeKey].questions);
        poolIndex = 0;
      }
      const q = shuffledPool[poolIndex];
      isAnswered = false;

      quizVisual.textContent = q.visual || '💧';
      if (currentModeKey === 'kids') {
        questionEl.className = 'kids-ruby-q text-2xl sm:text-[26px] font-black text-slate-900 mb-6 min-h-[82px] text-center';
        questionEl.innerHTML = formatBopomofo(q.q);
      } else {
        questionEl.className = 'text-2xl sm:text-[25px] font-black text-slate-900 leading-snug mb-6 min-h-[82px] text-center';
        questionEl.innerHTML = q.q.replace(/([^\s])([？?。！!]+)$/g, '<span class="nowrap-tail" style="white-space: nowrap;">$1$2</span>');
      }

      // 所有選項作答前皆為統一的中性白底細邊框樣式
      answerButtonsContainer.innerHTML = '';
      if (q.type === 'OX') {
        quizTypeBadge.textContent = currentModeKey === 'kids' ? '是非題 O / X' : '是非題：對按 O、錯按 X';
        const oxButtons = currentModeKey === 'kids'
          ? [
              { id: 'O', big: 'O', labelHtml: formatBopomofo('<ruby>對<rt>ㄉㄨㄟˋ</rt></ruby>') },
              { id: 'X', big: 'X', labelHtml: formatBopomofo('<ruby>錯<rt>ㄘㄨㄛˋ</rt></ruby>') }
            ]
          : [
              { id: 'O', big: 'O', labelHtml: '正確' },
              { id: 'X', big: 'X', labelHtml: '錯誤' }
            ];

        oxButtons.forEach((b) => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.dataset.choice = b.id;
          btn.className = 'option-btn btn-press flex flex-col items-center justify-center py-5 rounded-2xl border-2 border-b-4 shadow-sm cursor-pointer';
          btn.innerHTML = `<span class="text-6xl font-black leading-none mb-1">${b.big}</span><span class="text-2xl font-black">${b.labelHtml}</span>`;
          btn.addEventListener('click', () => handleAnswer(b.id));
          answerButtonsContainer.appendChild(btn);
        });
      } else {
        quizTypeBadge.textContent = currentModeKey === 'kids' ? '二選一' : '選擇題：點選答案';
        q.options.forEach((opt) => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.dataset.choice = opt.id;
          btn.className = 'option-btn btn-press flex flex-col items-center justify-center py-5 px-2 rounded-2xl border-2 border-b-4 shadow-sm cursor-pointer';
          const labelCls = currentModeKey === 'kids' ? 'kids-ruby-opt text-xl sm:text-2xl font-black' : 'text-lg sm:text-xl font-black leading-tight';
          const labelContent = currentModeKey === 'kids' ? formatBopomofo(opt.label) : opt.label;
          btn.innerHTML = `<span class="text-5xl mb-2">${opt.emoji}</span><span class="${labelCls}">${labelContent}</span>`;
          btn.addEventListener('click', () => handleAnswer(opt.id));
          answerButtonsContainer.appendChild(btn);
        });
      }

      answerButtonsContainer.classList.remove('hidden');
      feedbackBox.classList.add('hidden');
      feedbackBox.classList.remove('bg-emerald-50', 'border-emerald-400', 'bg-rose-50', 'border-rose-400', 'animate-shake');
    }

    function handleAnswer(choice) {
      if (isAnswered) return;
      isAnswered = true;

      const q = shuffledPool[poolIndex];
      const isCorrect = choice === q.answer;

      // 原地標示按鈕顏色：選對變綠；選錯變紅，並同時把正確答案標示為綠色
      const allBtns = answerButtonsContainer.querySelectorAll('.option-btn');
      allBtns.forEach((btn) => {
        btn.disabled = true;
        btn.classList.remove('cursor-pointer', 'btn-press');
        const btnChoice = btn.dataset.choice;
        if (btnChoice === q.answer) {
          btn.classList.add('state-correct');
        } else if (btnChoice === choice && !isCorrect) {
          btn.classList.add('state-wrong');
        } else {
          btn.classList.add('state-dimmed');
        }
      });

      if (isCorrect) {
        correctCount += 1;
        feedbackBox.classList.add('bg-emerald-50', 'border-emerald-400');
        feedbackIcon.textContent = currentModeKey === 'kids' ? '🌟' : '🎊';
        feedbackTitle.textContent = currentModeKey === 'kids' ? '答對囉！好厲害！' : '答對了！';
        feedbackTitle.className = 'text-2xl font-black text-emerald-800';
      } else {
        wrongCount += 1;
        feedbackBox.classList.add('bg-rose-50', 'border-rose-400', 'animate-shake');
        feedbackIcon.textContent = '💡';
        feedbackTitle.textContent = currentModeKey === 'kids' ? '答錯囉！加油！' : '答錯了，少一顆愛心！';
        feedbackTitle.className = 'text-2xl font-black text-rose-700';
      }

      updateStatusBar();

      let ansText = '';
      if (q.type === 'OX') {
        ansText = q.answer === 'O' ? 'O（對）' : 'X（錯）';
      } else {
        const opt = q.options.find((o) => o.id === q.answer);
        if (opt) {
          const plain = opt.label.replace(/<rt>.*?<\/rt>/g, '').replace(/<\/?ruby>/g, '');
          ansText = `${opt.emoji} ${plain}`;
        }
      }

      feedbackCorrectAnswer.textContent = `正確答案：${ansText}`;
      feedbackCorrectAnswer.className = 'text-base font-black text-emerald-800 mb-1.5';
      feedbackExplanation.textContent = q.explain;

      if (correctCount >= TARGET_CORRECT) {
        btnNext.textContent = '領取過關徽章 🎉';
      } else if (wrongCount >= MAX_WRONG) {
        btnNext.textContent = '查看挑戰結果';
      } else {
        btnNext.textContent = '下一題 →';
      }

      feedbackBox.classList.remove('hidden');
    }

    function formatDateTime(d) {
      const p = (n) => String(n).padStart(2, '0');
      return `${d.getFullYear()}/${p(d.getMonth() + 1)}/${p(d.getDate())} ${p(d.getHours())}:${p(d.getMinutes())}:${p(d.getSeconds())}`;
    }

    function goNext() {
      if (correctCount >= TARGET_CORRECT) {
        const mode = MODES[currentModeKey];
        winConfetti.textContent = mode.confetti;
        winHeadline.textContent = mode.headline;
        winStats.innerHTML = `成功答對 <span class="theme-primary-text text-xl">${correctCount}</span> 題（答錯 ${wrongCount} 題）`;
        badgeVersionLabel.textContent = `✓ ${mode.badgeText}`;
        badgeTimestamp.textContent = formatDateTime(new Date());
        showView('win');
      } else if (wrongCount >= MAX_WRONG) {
        loseStats.innerHTML = `本次答對 <span class="font-black">${correctCount}</span> 題、累計答錯 <span class="text-rose-600 font-black">3</span> 題，<br />再挑戰一次就能把好禮帶回家！`;
        showView('lose');
      } else {
        poolIndex += 1;
        renderQuestion();
      }
    }

    function buildShareUrl(qrMode) {
      try {
        const url = new URL(window.location.href);
        if (qrMode === 'all') url.searchParams.delete('mode');
        else url.searchParams.set('mode', qrMode);
        return url.toString();
      } catch (e) {
        return window.location.href;
      }
    }

    function updateQrDisplay(qrMode) {
      currentQrMode = qrMode;
      copyToast.textContent = '';

      qrModeButtons.forEach((btn) => {
        const active = btn.getAttribute('data-qr-mode') === qrMode;
        btn.className = active
          ? 'qr-mode-btn py-1.5 rounded-lg text-xs font-black bg-white text-slate-900 shadow-sm cursor-pointer'
          : 'qr-mode-btn py-1.5 rounded-lg text-xs font-black text-slate-600 cursor-pointer';
      });

      const targetUrl = buildShareUrl(qrMode);
      const labelMap = {
        all: '掃描後可自由切換全部版本',
        kids: '掃描後直達【幼兒版】',
        teen: '掃描後直達【青少年版】',
        adult: '掃描後直達【成人版】'
      };
      qrTargetLabel.textContent = labelMap[qrMode] || '';

      qrCanvasWrap.innerHTML = '';
      try {
        if (typeof QRCode !== 'undefined') {
          new QRCode(qrCanvasWrap, {
            text: targetUrl,
            width: 170,
            height: 170,
            colorDark: '#0f172a',
            colorLight: '#ffffff',
            correctLevel: QRCode.CorrectLevel.M
          });
        } else {
          qrCanvasWrap.innerHTML = '<div class="text-xs font-bold text-slate-500 p-4">發布後自動產生 QR Code</div>';
        }
      } catch (e) {
        qrCanvasWrap.innerHTML = '<div class="text-xs font-bold text-slate-500 p-4">請直接複製下方連結分享</div>';
      }
    }

    function copyShareUrl() {
      const targetUrl = buildShareUrl(currentQrMode);
      try {
        const tempInput = document.createElement('input');
        tempInput.value = targetUrl;
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand('copy');
        document.body.removeChild(tempInput);
        copyToast.textContent = '✓ 已複製此版本分享連結！';
      } catch (err) {
        copyToast.textContent = '請直接從瀏覽器網址列複製喔！';
      }
    }

    // 綁定事件
    modeTabs.forEach((tab) => tab.addEventListener('click', () => applyMode(tab.getAttribute('data-mode'))));
    btnStart.addEventListener('click', startGame);
    btnNext.addEventListener('click', goNext);
    btnBackHome.addEventListener('click', () => showView('welcome'));
    btnWinHome.addEventListener('click', () => showView('welcome'));
    btnWinRestart.addEventListener('click', startGame);
    btnLoseHome.addEventListener('click', () => showView('welcome'));
    btnLoseRestart.addEventListener('click', startGame);

    btnStaffQr.addEventListener('click', () => {
      updateQrDisplay(currentModeKey);
      qrModal.classList.remove('hidden');
    });
    btnCloseQr.addEventListener('click', () => qrModal.classList.add('hidden'));
    btnCopyUrl.addEventListener('click', copyShareUrl);
    qrModeButtons.forEach((btn) => btn.addEventListener('click', () => updateQrDisplay(btn.getAttribute('data-qr-mode'))));
    qrModal.addEventListener('click', (e) => { if (e.target === qrModal) qrModal.classList.add('hidden'); });

    // 初始化讀取網址參數
    (function init() {
      try {
        const params = new URLSearchParams(window.location.search);
        const initialMode = params.get('mode');
        applyMode(initialMode && MODES[initialMode] ? initialMode : 'adult');
      } catch (e) {
        applyMode('adult');
      }
    })();
  </script>
</body>
</html>
