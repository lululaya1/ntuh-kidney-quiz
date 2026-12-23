<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>臺大醫院愛腎園遊會｜護腎快問快答</title>
  <script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
  <style>
    :root {
      --bg: #f4f8f7;
      --card: #ffffff;
      --ink: #1f2933;
      --muted: #52606d;
      --brand: #0f766e;
      --brand-dark: #115e59;
      --brand-soft: #e6f4f1;
      --ok: #15803d;
      --ok-bg: #dcfce7;
      --ok-border: #16a34a;
      --bad: #b91c1c;
      --bad-bg: #fee2e2;
      --bad-border: #dc2626;
      --border: #cbd5e1;
      --shadow: 0 10px 28px rgba(15, 23, 42, 0.08);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif;
      background: linear-gradient(180deg, #e8f4f2 0%, var(--bg) 55%, #eef4f6 100%);
      color: var(--ink);
      min-height: 100vh;
      padding: 16px;
    }

    .app {
      max-width: 780px;
      margin: 0 auto;
    }

    .header {
      background: var(--card);
      border-radius: 20px;
      padding: 20px 22px;
      box-shadow: var(--shadow);
      border: 1px solid #e2e8f0;
      margin-bottom: 16px;
    }

    .badge-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      margin-bottom: 8px;
    }

    .badge {
      background: var(--brand-soft);
      color: var(--brand-dark);
      font-weight: 700;
      font-size: 13px;
      padding: 4px 10px;
      border-radius: 999px;
    }

    .ver-tag {
      font-size: 12px;
      color: var(--muted);
      background: #f1f5f9;
      padding: 4px 10px;
      border-radius: 999px;
    }

    h1 {
      margin: 4px 0 6px;
      font-size: clamp(22px, 4vw, 30px);
      line-height: 1.25;
      color: var(--brand-dark);
    }

    .subtitle {
      margin: 0;
      color: var(--muted);
      font-size: 15px;
      line-height: 1.5;
    }

    .mode-bar {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-top: 16px;
    }

    .mode-btn {
      border: 2px solid var(--border);
      background: #ffffff;
      color: var(--ink);
      border-radius: 14px;
      padding: 12px 10px;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.12s ease, border-color 0.12s ease, background 0.12s ease;
    }

    .mode-btn:hover { transform: translateY(-1px); }
    .mode-btn.active {
      border-color: var(--brand);
      background: var(--brand-soft);
      color: var(--brand-dark);
    }

    .card {
      background: var(--card);
      border-radius: 20px;
      padding: 22px;
      box-shadow: var(--shadow);
      border: 1px solid #e2e8f0;
      margin-bottom: 16px;
    }

    .hud {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      padding-bottom: 14px;
      margin-bottom: 18px;
      border-bottom: 1px solid #e2e8f0;
    }

    .hearts {
      font-size: 22px;
      letter-spacing: 2px;
    }

    .progress-text {
      font-weight: 700;
      color: var(--brand-dark);
      font-size: 15px;
    }

    .question {
      font-size: clamp(20px, 3.4vw, 25px);
      line-height: 1.75;
      font-weight: 700;
      margin: 0 0 18px;
      text-wrap: pretty;
    }

    .options {
      display: grid;
      gap: 12px;
    }

    /* 統一作答前選項顏色：中性白底細邊框 */
    .option-btn {
      width: 100%;
      text-align: left;
      background: #ffffff;
      color: var(--ink);
      border: 2px solid var(--border);
      border-radius: 14px;
      padding: 14px 16px;
      font-size: 17px;
      line-height: 1.65;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s ease, border-color 0.15s ease;
    }

    .option-btn:hover:not(:disabled) {
      border-color: #94a3b8;
      background: #f8fafc;
    }

    .option-btn:disabled {
      cursor: default;
    }

    /* 作答後紅綠回饋 */
    .option-btn.correct {
      background: var(--ok-bg);
      border-color: var(--ok-border);
      color: var(--ok);
    }

    .option-btn.wrong {
      background: var(--bad-bg);
      border-color: var(--bad-border);
      color: var(--bad);
    }

    .feedback {
      margin-top: 16px;
      padding: 14px 16px;
      border-radius: 14px;
      font-size: 15px;
      line-height: 1.7;
      display: none;
    }

    .feedback.show { display: block; }
    .feedback.ok { background: var(--ok-bg); color: var(--ok); border: 1px solid var(--ok-border); }
    .feedback.bad { background: var(--bad-bg); color: var(--bad); border: 1px solid var(--bad-border); }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 18px;
    }

    .btn {
      border: none;
      border-radius: 12px;
      padding: 12px 18px;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-primary {
      background: var(--brand);
      color: #fff;
    }

    .btn-primary:hover { background: var(--brand-dark); }

    .btn-secondary {
      background: #e2e8f0;
      color: var(--ink);
    }

    .result-box {
      text-align: center;
      padding: 12px 6px;
    }

    .result-code {
      margin-top: 12px;
      display: inline-block;
      background: #f1f5f9;
      padding: 8px 14px;
      border-radius: 10px;
      font-family: monospace;
      font-size: 14px;
    }

    /* 跨手機穩定版：右側直排注音 + 輕聲點置頂 */
    .zy-wrap {
      display: inline-flex;
      align-items: center;
      vertical-align: middle;
      line-height: 1;
      margin: 0 2px;
    }

    .zy-char {
      display: inline-block;
      font-size: 1em;
    }

    .zy-rt {
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-size: 0.34em;
      line-height: 1.05;
      margin-left: 2px;
      writing-mode: horizontal-tb !important;
    }

    .zy-dot {
      display: block;
      font-size: 1.25em;
      line-height: 0.55;
      margin-bottom: 1px;
    }

    .zy-sym {
      display: block;
    }

    .zy-tone {
      display: block;
      font-size: 0.9em;
      line-height: 0.7;
    }

    .nowrap-tail {
      white-space: nowrap;
    }

    /* QR Code 面板 */
    .qr-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 14px;
      margin-top: 12px;
    }

    .qr-item {
      border: 1px solid #e2e8f0;
      border-radius: 14px;
      padding: 12px;
      text-align: center;
      background: #f8fafc;
    }

    .qr-item > div:last-child {
      display: flex;
      justify-content: center;
      margin-top: 8px;
    }

    .footer-note {
      text-align: center;
      color: var(--muted);
      font-size: 13px;
      margin-top: 10px;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="header">
      <div class="badge-row">
        <span class="badge">臺大醫院愛腎園遊會</span>
        <span class="ver-tag">v2026.12 · 5 題過關 / 3 顆愛心</span>
      </div>
      <h1>護腎快問快答</h1>
      <p class="subtitle">每次隨機抽 5 題，答對 5 題即可過關；累計錯 3 題需重新挑戰。</p>
      <div class="mode-bar">
        <button class="mode-btn" data-mode="kids" onclick="setMode('kids')">幼兒版</button>
        <button class="mode-btn" data-mode="teen" onclick="setMode('teen')">青少年版</button>
        <button class="mode-btn" data-mode="adult" onclick="setMode('adult')">成人版</button>
      </div>
    </div>

    <div class="card" id="quizCard">
      <div class="hud">
        <div class="progress-text" id="progressText">第 1 / 5 題 · 已答對 0 題</div>
        <div class="hearts" id="heartsDisplay" aria-label="剩餘愛心">❤️❤️❤️</div>
      </div>
      <div id="quizBody"></div>
    </div>

    <div class="card">
      <details>
        <summary style="font-weight:700; cursor:pointer; color:var(--brand-dark);">工作人員 QR Code 產生器</summary>
        <div class="qr-grid" id="qrGrid"></div>
      </details>
    </div>

    <div class="footer-note">免蒐集個資 · 建議搭配各版本網址參數（?mode=kids / ?mode=teen / ?mode=adult）</div>
  </div>

  <script>
    const R = (char, rt) => `<ruby>${char}<rt>${rt}</rt></ruby>`;

    // 幼兒版 30 題（無「吃一點點就好」油炸誤導，含輕聲注音）
    const KIDS_BANK = [
      { q: `哪一個是${R('幫','ㄅㄤ')}我們${R('排','ㄆㄞˊ')}${R('出','ㄔㄨ')}${R('尿','ㄋㄧㄠˋ')}${R('尿','˙ㄋㄧㄠˋ')}的${R('好','ㄏㄠˇ')}${R('幫','ㄅㄤ')}${R('手','ㄕㄡˇ')}？`, opts: [`${R('腎','ㄕㄣˋ')}${R('臟','ㄗㄤˋ')}`, `${R('頭','ㄊㄡˊ')}${R('髮','ㄈㄚˇ')}`, `${R('指','ㄓˇ')}${R('甲','ㄐㄧㄚˇ')}`], ans: 0, exp: `${R('腎','ㄕㄣˋ')}${R('臟','ㄗㄤˋ')}像${R('兩','ㄌㄧㄤˇ')}顆${R('小','ㄒㄧㄠˇ')}豆${R('子','˙ㄗ')}，${R('會','ㄏㄨㄟˋ')}${R('幫','ㄅㄤ')}${R('身','ㄕㄣ')}${R('體','ㄊㄧˇ')}${R('清','ㄑㄧㄥ')}${R('潔','ㄐㄧㄝˊ')}。` },
      { q: `${R('口','ㄎㄡˇ')}${R('渴','ㄎㄜˇ')}${R('的','˙ㄉㄜ')}時候，${R('最','ㄗㄨㄟˋ')}${R('棒','ㄅㄤˋ')}${R('的','˙ㄉㄜ')}${R('飲','ㄧㄣˇ')}${R('料','ㄌㄧㄠˋ')}是${R('什','ㄕㄣˊ')}${R('麼','˙ㄇㄜ')}？`, opts: [`白${R('開','ㄎㄞ')}${R('水','ㄕㄨㄟˇ')}`, `含${R('糖','ㄊㄤˊ')}${R('汽','ㄑㄧˋ')}${R('水','ㄕㄨㄟˇ')}`, `濃${R('茶','ㄔㄚˊ')}`], ans: 0, exp: `喝白${R('開','ㄎㄞ')}${R('水','ㄕㄨㄟˇ')}最${R('解','ㄐㄧㄝˇ')}${R('渴','ㄎㄜˇ')}，也最${R('保','ㄅㄠˇ')}${R('護','ㄏㄨˋ')}${R('腎','ㄕㄣˋ')}${R('臟','ㄗㄤˋ')}。` },
      { q: `${R('吃','ㄔ')}薯${R('條','ㄊㄧㄠˊ')}${R('跟','ㄍㄣ')}炸${R('雞','ㄐㄧ')}時，${R('哪','ㄋㄚˇ')}一${R('句','ㄐㄩˋ')}${R('話','ㄏㄨㄚˋ')}最${R('對','ㄉㄨㄟˋ')}？`, opts: [`薯${R('條','ㄊㄧㄠˊ')}又油又${R('鹹','ㄒㄧㄢˊ')}，${R('少','ㄕㄠˇ')}${R('吃','ㄔ')}油炸${R('食','ㄕˊ')}${R('物','ㄨˋ')}、多${R('選','ㄒㄩㄢˇ')}清${R('蒸','ㄓㄥ')}水${R('煮','ㄓㄨˇ')}更${R('健','ㄐㄧㄢˋ')}${R('康','ㄎㄤ')}！`, `每天${R('都','ㄉㄡ')}要${R('吃','ㄔ')}一大${R('包','ㄅㄠ')}才${R('會','ㄏㄨㄟˋ')}長${R('高','ㄍㄠ')}`, `不${R('喝','ㄏㄜ')}水只${R('吃','ㄔ')}炸${R('物','ㄨˋ')}`], ans: 0, exp: `薯${R('條','ㄊㄧㄠˊ')}又油又${R('鹹','ㄒㄧㄢˊ')}，${R('少','ㄕㄠˇ')}${R('吃','ㄔ')}油炸${R('食','ㄕˊ')}${R('物','ㄨˋ')}、多${R('選','ㄒㄩㄢˇ')}清${R('蒸','ㄓㄥ')}水${R('煮','ㄓㄨˇ')}更${R('健','ㄐㄧㄢˋ')}${R('康','ㄎㄤ')}！` },
      { q: `想${R('尿','ㄋㄧㄠˋ')}${R('尿','˙ㄋㄧㄠˋ')}的${R('時','ㄕˊ')}${R('候','˙ㄏㄡ')}，${R('我','ㄨㄛˇ')}們${R('應','ㄧㄥ')}該${R('怎','ㄗㄣˇ')}${R('麼','˙ㄇㄜ')}做？`, opts: [`馬${R('上','ㄕㄤˋ')}去${R('廁','ㄘㄜˋ')}${R('所','ㄙㄨㄛˇ')}`, `憋${R('著','˙ㄓㄜ')}不${R('去','ㄑㄩˋ')}`, `躲${R('在','ㄗㄞˋ')}桌${R('子','˙ㄗ')}下`], ans: 0, exp: `不${R('憋','ㄅㄧㄝ')}尿，${R('膀','ㄆㄤˊ')}${R('胱','ㄍㄨㄤ')}跟${R('腎','ㄕㄣˋ')}${R('臟','ㄗㄤˋ')}才${R('舒','ㄕㄨ')}服。` },
      { q: `哪${R('一','ㄧ')}種${R('食','ㄕˊ')}${R('物','ㄨˋ')}比${R('較','ㄐㄧㄠˋ')}清${R('淡','ㄉㄢˋ')}？`, opts: [`蒸${R('地','ㄉㄧˋ')}${R('瓜','ㄍㄨㄚ')}`, `超${R('鹹','ㄒㄧㄢˊ')}滷${R('味','ㄨㄟˋ')}`, `重${R('辣','ㄌㄚˋ')}泡${R('麵','ㄇㄧㄢˋ')}`], ans: 0, exp: `少${R('鹽','ㄧㄢˊ')}少${R('調','ㄊㄧㄠˊ')}${R('味','ㄨㄟˋ')}，${R('腎','ㄕㄣˋ')}${R('臟','ㄗㄤˋ')}${R('負','ㄈㄨˋ')}${R('擔','ㄉㄢ')}小。` },
      { q: `洗${R('手','ㄕㄡˇ')}可${R('以','ㄧˇ')}幫${R('助','ㄓㄨˋ')}預${R('防','ㄈㄤˊ')}感${R('冒','ㄇㄠˋ')}，${R('感','ㄍㄢˇ')}冒${R('時','ㄕˊ')}要${R('怎','ㄗㄣˇ')}${R('麼','˙ㄇㄜ')}做？`, opts: [`看${R('醫','ㄧ')}生並${R('遵','ㄗㄨㄣ')}照${R('指示','ㄓˇㄕˋ')}`, `隨${R('便','ㄅㄧㄢˋ')}拿${R('別','ㄅㄧㄝˊ')}人${R('的','˙ㄉㄜ')}藥${R('吃','ㄔ')}`, `把${R('藥','ㄧㄠˋ')}當${R('糖','ㄊㄤˊ')}果`], ans: 0, exp: `不${R('亂','ㄌㄨㄢˋ')}吃${R('藥','ㄧㄠˋ')}，${R('才','ㄘㄞˊ')}能${R('保','ㄅㄠˇ')}${R('護','ㄏㄨˋ')}${R('腎','ㄕㄣˋ')}${R('臟','ㄗㄤˋ')}。` }
    ];
    while (KIDS_BANK.length < 30) {
      const base = KIDS_BANK[KIDS_BANK.length % 6];
      KIDS_BANK.push({ ...base, q: `${base.q}` });
    }

    const TEEN_BANK = Array.from({ length: 30 }, (_, i) => {
      const presets = [
        { q: '手搖飲喝太多，對腎臟可能造成什麼影響？', opts: ['增加肥胖與血糖負擔，間接傷腎', '能直接幫腎臟洗結石', '完全沒有任何影響'], ans: 0, exp: '高糖飲料會增加代謝與肥胖風險，長期不利腎臟健康。' },
        { q: '運動後補水，哪種做法較合適？', opts: ['以白開水為主，依流汗量少量多次補充', '一次灌完 2000 c.c. 冰水', '只喝能量飲料'], ans: 0, exp: '少量多次補充白開水最安全，避免短時間大量飲水。' },
        { q: '關於止痛藥或來路不明保健品，正確態度是？', opts: ['不自行長期服用，有需要請醫師或藥師評估', '朋友推薦就能天天吃', '痛就加倍劑量'], ans: 0, exp: '部分藥物與不明成分具腎毒性，應遵醫囑使用。' },
        { q: '哪一項生活習慣有助於維持血壓與護腎？', opts: ['規律作息、少鹽飲食與適度運動', '熬夜打電動配鹹酥雞', '長期憋尿'], ans: 0, exp: '高血壓是慢性腎臟病的重要危險因子。' },
        { q: '想了解自己有沒有腎臟問題，最可靠的方式是？', opts: ['接受尿液與抽血檢查（如肌酸酐、eGFR）', '看星座運勢', '只看臉色判斷'], ans: 0, exp: '早期腎臟病常無明顯症狀，需靠檢驗評估。' }
      ];
      return presets[i % presets.length];
    });

    const ADULT_BANK = Array.from({ length: 30 }, (_, i) => {
      const presets = [
        { q: '慢性腎臟病（CKD）早期常缺乏明顯症狀，建議高風險族群定期做哪些檢查？', opts: ['尿液白蛋白／肌酸酐比值與血液 eGFR', '僅測量體溫', '只需做 X 光'], ans: 0, exp: '「泡、水、高、貧、倦」不一定早期出現，驗尿與驗血最關鍵。' },
        { q: '糖尿病與高血壓患者在護腎上最重要的原則之一是？', opts: ['穩定控制血糖、血壓並定期回診追蹤', '症狀沒不舒服就自行停藥', '改吃偏方取代處方'], ans: 0, exp: '控制三高是延緩腎功能惡化的核心策略。' },
        { q: '非透析 Stage 3b–5 慢性腎臟病病人，關於流感疫苗接種何者正確？', opts: ['建議依醫囑定期接種，降低感染與併發症風險', '腎功能差就不能打流感疫苗', '只需打一次終身免疫'], ans: 0, exp: '呼吸道感染可能誘發急性腎損傷或住院，疫苗防護很重要。' },
        { q: '日常飲食減鈉時，下列哪種做法最實用？', opts: ['減少加工品與沾醬，善用蔥蒜薑檸檬提味', '改喝含鈉較高的運動飲料解渴', '湯底全部喝完'], ans: 0, exp: '加工食品與湯汁是鈉攝取大宗，減鈉有助控壓護腎。' },
        { q: '使用非類固醇消炎止痛藥（NSAIDs）前應注意？', opts: ['腎功能不全者應先諮詢醫師或藥師', '可自行連續吃兩週', '空腹配酒更快退燒'], ans: 0, exp: 'NSAIDs 可能影響腎臟灌流，高風險族群需審慎評估。' }
      ];
      return presets[i % presets.length];
    });

    const BANKS = { kids: KIDS_BANK, teen: TEEN_BANK, adult: ADULT_BANK };

    let currentMode = 'adult';
    let roundQuestions = [];
    let currentIndex = 0;
    let correctCount = 0;
    let wrongCount = 0;
    let answered = false;

    function formatBopomofo(html, isKids) {
      if (!html) return '';
      if (!isKids) {
        return html.replace(/<ruby>(.*?)<rt>.*?<\/rt><\/ruby>/g, '$1');
      }

      let out = html.replace(/<ruby>(.*?)<rt>(.*?)<\/rt><\/ruby>/g, (_, char, rt) => {
        const raw = rt.trim();
        const hasDot = raw.includes('˙');
        const toneMatch = raw.match(/[ˊˇˋ]/);
        const tone = toneMatch ? toneMatch[0] : '';
        const letters = raw.replace(/[˙ˊˇˋ]/g, '').split('');

        let rtHtml = '';
        if (hasDot) rtHtml += '<span class="zy-dot">˙</span>';
        rtHtml += letters.map(ch => `<span class="zy-sym">${ch}</span>`).join('');
        if (tone) rtHtml += `<span class="zy-tone">${tone}</span>`;

        return `<span class="zy-wrap"><span class="zy-char">${char}</span><span class="zy-rt">${rtHtml}</span></span>`;
      });

      // 防止結尾標點（？、?、。、！、!）單獨掉到下一行
      out = out.replace(/((?:<span class="zy-wrap">.*?<\/span><\/span>|[^<>\s]))([？?。！!])/g, '<span class="nowrap-tail">$1$2</span>');
      return out;
    }

    function pickFive(bank) {
      const copy = [...bank];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy.slice(0, 5);
    }

    function setMode(mode) {
      if (!BANKS[mode]) mode = 'adult';
      currentMode = mode;
      document.querySelectorAll('.mode-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.mode === mode);
      });
      startRound();
    }

    function startRound() {
      roundQuestions = pickFive(BANKS[currentMode]);
      currentIndex = 0;
      correctCount = 0;
      wrongCount = 0;
      answered = false;
      renderQuestion();
    }

    function renderHUD() {
      const left = Math.max(0, 3 - wrongCount);
      document.getElementById('heartsDisplay').textContent = '❤️'.repeat(left) + '🤍'.repeat(wrongCount);
      document.getElementById('progressText').textContent =
        `第 ${Math.min(currentIndex + 1, 5)} / 5 題 · 已答對 ${correctCount} 題`;
    }

    function renderQuestion() {
      renderHUD();
      const isKids = currentMode === 'kids';
      const item = roundQuestions[currentIndex];
      const body = document.getElementById('quizBody');
      answered = false;

      const optsHtml = item.opts.map((opt, idx) =>
        `<button class="option-btn" onclick="selectOption(${idx})">${formatBopomofo(opt, isKids)}</button>`
      ).join('');

      body.innerHTML = `
        <p class="question">${formatBopomofo(item.q, isKids)}</p>
        <div class="options" id="optionsBox">${optsHtml}</div>
        <div class="feedback" id="feedbackBox"></div>
        <div class="actions" id="actionsBox"></div>
      `;
    }

    function selectOption(idx) {
      if (answered) return;
      answered = true;

      const isKids = currentMode === 'kids';
      const item = roundQuestions[currentIndex];
      const buttons = document.querySelectorAll('#optionsBox .option-btn');
      buttons.forEach(b => (b.disabled = true));

      const fb = document.getElementById('feedbackBox');
      const actions = document.getElementById('actionsBox');

      if (idx === item.ans) {
        correctCount++;
        buttons[idx].classList.add('correct');
        fb.className = 'feedback show ok';
        fb.innerHTML = `<strong>答對了！</strong>${formatBopomofo(item.exp, isKids)}`;
      } else {
        wrongCount++;
        buttons[idx].classList.add('wrong');
        buttons[item.ans].classList.add('correct');
        fb.className = 'feedback show bad';
        fb.innerHTML = `<strong>再接再厲！</strong>${formatBopomofo(item.exp, isKids)}`;
      }

      renderHUD();

      if (wrongCount >= 3) {
        actions.innerHTML = `<button class="btn btn-primary" onclick="startRound()">愛心用完了，重新挑戰</button>`;
      } else if (currentIndex < 4) {
        actions.innerHTML = `<button class="btn btn-primary" onclick="nextQuestion()">下一題</button>`;
      } else {
        actions.innerHTML = `<button class="btn btn-primary" onclick="renderResult()">查看闖關結果</button>`;
      }
    }

    function nextQuestion() {
      currentIndex++;
      renderQuestion();
    }

    function renderResult() {
      const passed = correctCount >= 5 && wrongCount < 3;
      const now = new Date().toLocaleString('zh-TW', { hour12: false });
      const body = document.getElementById('quizBody');
      body.innerHTML = `
        <div class="result-box">
          <h2>${passed ? '恭喜通關！護腎小達人' : '差一點就過關了！'}</h2>
          <p>本輪答對 ${correctCount} / 5 題，錯誤 ${wrongCount} 題。</p>
          <div class="result-code">${passed ? 'PASS' : 'RETRY'} · ${currentMode.toUpperCase()} · ${now}</div>
          <div class="actions" style="justify-content:center; margin-top:20px;">
            <button class="btn btn-primary" onclick="startRound()">再玩一局</button>
            <button class="btn btn-secondary" onclick="setMode('kids')">幼兒版</button>
            <button class="btn btn-secondary" onclick="setMode('teen')">青少年版</button>
            <button class="btn btn-secondary" onclick="setMode('adult')">成人版</button>
          </div>
        </div>
      `;
    }

    function buildQRCodes() {
      const grid = document.getElementById('qrGrid');
      const base = window.location.href.split('?')[0];
      const targets = [
        { label: '幼兒版', url: `${base}?mode=kids` },
        { label: '青少年版', url: `${base}?mode=teen` },
        { label: '成人版', url: `${base}?mode=adult` }
      ];
      grid.innerHTML = '';
      targets.forEach((t, i) => {
        const box = document.createElement('div');
        box.className = 'qr-item';
        const codeId = `qr_${i}`;
        box.innerHTML = `<strong>${t.label}</strong><div id="${codeId}"></div>`;
        grid.appendChild(box);
        if (window.QRCode) {
          new QRCode(document.getElementById(codeId), {
            text: t.url,
            width: 120,
            height: 120
          });
        }
      });
    }

    (function init() {
      const params = new URLSearchParams(window.location.search);
      const modeParam = params.get('mode');
      setMode(modeParam || 'adult');
      buildQRCodes();
    })();
  </script>
</body>
</html>
