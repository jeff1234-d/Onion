<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>平板網頁程式碼分析與 AI 修改器（正式版）</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100dvh;
      overflow: hidden;
      background-color: #0f172a;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans TC", sans-serif;
      -webkit-tap-highlight-color: transparent;
    }
    /* 隱藏橫向捲軸但保留觸控滑動 */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    /* 聊天室細緻捲軸 */
    .chat-scroll::-webkit-scrollbar { width: 5px; }
    .chat-scroll::-webkit-scrollbar-track { background: transparent; }
    .chat-scroll::-webkit-scrollbar-thumb { background: #334155; border-radius: 9999px; }
  </style>
</head>
<body class="flex flex-col text-slate-100 select-none">

  <!-- 1. 頂部工具列 -->
  <header class="h-14 shrink-0 bg-slate-900 border-b border-slate-800 px-3 flex items-center gap-2 z-20">
    <div class="flex items-center gap-1.5 shrink-0">
      <span class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>
      <span class="font-bold text-sm tracking-wide text-slate-100 hidden sm:inline">網頁AI修改器</span>
    </div>

    <!-- 網址輸入框 -->
    <div class="flex-1 min-w-0 flex items-center bg-slate-800 border border-slate-700 rounded-lg px-2.5 h-9 focus-within:border-sky-500">
      <input
        id="urlInput"
        type="url"
        placeholder="貼上老師的網頁網址（GitHub / 一般網站皆可）..."
        class="w-full bg-transparent text-xs sm:text-sm text-slate-100 placeholder-slate-400 focus:outline-none select-text"
      />
      <button onclick="document.getElementById('urlInput').value=''" class="text-slate-400 hover:text-slate-200 px-1 text-xs" title="清除">✕</button>
    </div>

    <!-- 兩個核心按鈕 + 輔助功能 -->
    <button
      id="openUrlBtn"
      onclick="loadFromUrl()"
      class="shrink-0 h-9 px-3 bg-sky-600 hover:bg-sky-500 active:scale-95 text-white text-xs sm:text-sm font-medium rounded-lg transition cursor-pointer"
    >
      開啟連結
    </button>

    <button
      onclick="downloadCleanHtml()"
      class="shrink-0 h-9 px-3 bg-emerald-600 hover:bg-emerald-500 active:scale-95 text-white text-xs sm:text-sm font-medium rounded-lg transition cursor-pointer"
    >
      下載原始代碼
    </button>

    <button
      onclick="openPasteModal()"
      class="shrink-0 h-9 px-2.5 bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 text-xs rounded-lg transition cursor-pointer"
      title="手動貼上 HTML 原始碼"
    >
      貼上源碼
    </button>

    <button
      id="undoBtn"
      onclick="undoChange()"
      disabled
      class="shrink-0 h-9 px-2.5 bg-slate-800 disabled:opacity-40 hover:bg-slate-700 border border-slate-700 text-slate-200 text-xs rounded-lg transition cursor-pointer"
    >
      復原
    </button>
  </header>

  <!-- 主工作區：嚴格 4:1（左側 80% / 右側 20%） -->
  <main class="flex-1 min-h-0 flex w-full overflow-hidden">

    <!-- 2. 左側 80%：純淨網頁預覽與原始碼檢視 -->
    <section class="w-[80%] h-full flex flex-col border-r border-slate-800 bg-slate-950 min-w-0">
      <!-- 預覽子工具列 -->
      <div class="h-9 shrink-0 bg-slate-900/80 border-b border-slate-800 px-3 flex items-center justify-between text-xs">
        <div class="flex items-center gap-1.5">
          <button
            id="tabPreviewBtn"
            onclick="switchLeftTab('preview')"
            class="px-2.5 py-1 rounded bg-sky-600/20 text-sky-300 border border-sky-500/40 font-medium cursor-pointer"
          >
            網頁畫面預覽
          </button>
          <button
            id="tabCodeBtn"
            onclick="switchLeftTab('code')"
            class="px-2.5 py-1 rounded text-slate-400 hover:text-slate-200 cursor-pointer"
          >
            HTML 原始碼
          </button>
        </div>
        <span id="statusIndicator" class="text-slate-400 truncate max-w-[55%]">已載入範例網頁，可隨時貼上網址或修改</span>
      </div>

      <!-- 預覽與原始碼容器 -->
      <div class="flex-1 min-h-0 relative bg-white">
        <iframe
          id="previewFrame"
          class="w-full h-full border-0 block bg-white"
          sandbox="allow-scripts allow-same-origin allow-forms"
        ></iframe>

        <textarea
          id="codeViewer"
          spellcheck="false"
          onchange="applyManualCodeEdit()"
          class="hidden w-full h-full bg-slate-950 text-emerald-300 font-mono text-xs p-4 resize-none focus:outline-none select-text leading-relaxed"
        ></textarea>
      </div>
    </section>

    <!-- 3 & 4. 右側 20%：單一整合聊天室（區塊分析 + 指令對話 + 輸入框） -->
    <aside class="w-[20%] h-full flex flex-col bg-slate-900 min-w-0">
      <!-- 聊天室標題列 -->
      <div class="h-9 shrink-0 px-2.5 border-b border-slate-800 flex items-center justify-between bg-slate-900">
        <span class="text-xs font-bold text-amber-400 truncate">AI 區塊分析與指令</span>
        <span id="blockCountBadge" class="text-[10px] px-1.5 py-0.5 rounded bg-slate-800 text-slate-300 shrink-0">0 區塊</span>
      </div>

      <!-- 聊天室訊息捲動區（上方為自動分析的區塊清單，下方為修改對話紀錄） -->
      <div id="chatContainer" class="flex-1 min-h-0 overflow-y-auto chat-scroll p-2 space-y-2.5 select-text">
        <!-- 動態生成分析卡片與對話紀錄 -->
      </div>

      <!-- 快捷指令膠囊（可左右滑動） -->
      <div class="shrink-0 px-2 pt-1.5 pb-1 border-t border-slate-800/80 bg-slate-900">
        <div class="flex gap-1 overflow-x-auto no-scrollbar text-[11px]">
          <button onclick="fillExample('改成「我的網頁」')" class="shrink-0 px-2 py-0.5 rounded-full bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 cursor-pointer">改文字</button>
          <button onclick="fillExample('背景改淺藍 圓角 置中')" class="shrink-0 px-2 py-0.5 rounded-full bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 cursor-pointer">改樣式</button>
          <button onclick="fillExample('字體變大 顏色改深紅')" class="shrink-0 px-2 py-0.5 rounded-full bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 cursor-pointer">改字體</button>
          <button onclick="fillExample('下方新增按鈕「點我查看」')" class="shrink-0 px-2 py-0.5 rounded-full bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 cursor-pointer">加按鈕</button>
          <button onclick="fillExample('隱藏這個區塊')" class="shrink-0 px-2 py-0.5 rounded-full bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 cursor-pointer">隱藏</button>
        </div>
      </div>

      <!-- 4. 下方指令輸入區 -->
      <div class="shrink-0 p-2 bg-slate-950 border-t border-slate-800">
        <div class="flex flex-col gap-1.5">
          <textarea
            id="commandInput"
            rows="2"
            placeholder="點上方編號或輸入如：&#10;0A1 改成「新標題」 置中"
            onkeydown="handleCommandKey(event)"
            class="w-full bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-lg p-2 text-xs text-slate-100 placeholder-slate-400 resize-none focus:outline-none select-text leading-snug"
          ></textarea>
          <button
            onclick="executeAiCommand()"
            class="w-full h-8 bg-amber-500 hover:bg-amber-400 active:scale-95 text-slate-950 font-bold text-xs rounded-lg transition cursor-pointer"
          >
            執行 AI 修改指令
          </button>
        </div>
      </div>
    </aside>

  </main>

  <!-- 手動貼上原始碼彈窗 -->
  <div id="pasteModal" class="hidden fixed inset-0 bg-black/75 z-50 flex items-center justify-center p-4">
    <div class="bg-slate-900 border border-slate-700 rounded-xl w-full max-w-2xl flex flex-col max-h-[85dvh] shadow-2xl">
      <div class="px-4 py-3 border-b border-slate-800 flex items-center justify-between">
        <h3 class="font-bold text-sm text-slate-100">貼上網頁 HTML 原始碼</h3>
        <button onclick="closePasteModal()" class="text-slate-400 hover:text-white text-sm">✕</button>
      </div>
      <div class="p-4 flex-1 min-h-0 flex flex-col">
        <textarea
          id="pasteTextarea"
          placeholder="請在此貼上完整的 <!DOCTYPE html> ... 原始碼"
          class="w-full h-64 bg-slate-950 border border-slate-700 rounded-lg p-3 font-mono text-xs text-emerald-300 focus:outline-none select-text"
        ></textarea>
      </div>
      <div class="px-4 py-3 border-t border-slate-800 flex justify-end gap-2">
        <button onclick="closePasteModal()" class="px-3 py-1.5 rounded-lg bg-slate-800 text-slate-300 text-xs">取消</button>
        <button onclick="confirmPasteHtml()" class="px-4 py-1.5 rounded-lg bg-sky-600 hover:bg-sky-500 text-white font-medium text-xs">載入並分析程式碼</button>
      </div>
    </div>
  </div>

  <script>
    // ==========================================
    // 1. 狀態管理與預設範例網頁
    // ==========================================
    const DEFAULT_HTML = `<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <title>資訊科技課堂練習網頁</title>
  <style>
    body { font-family: sans-serif; margin: 0; background: #f8fafc; color: #1e293b; }
    header { background: #1e3a8a; color: white; padding: 20px 32px; display: flex; justify-content: space-between; align-items: center; }
    nav a { color: #dbeafe; text-decoration: none; margin-left: 18px; font-size: 15px; }
    .hero { max-width: 820px; margin: 36px auto; background: white; padding: 32px; border-radius: 14px; box-shadow: 0 4px 14px rgba(0,0,0,0.06); }
    .hero h1 { margin-top: 0; color: #0f172a; font-size: 28px; }
    .hero p { line-height: 1.7; color: #475569; }
    .btn { display: inline-block; background: #2563eb; color: white; padding: 10px 22px; border-radius: 8px; text-decoration: none; border: none; font-size: 15px; cursor: pointer; margin-top: 10px; }
    .cards { max-width: 820px; margin: 0 auto 40px; display: grid; grid-template-columns: repeat(2, 1fr); gap: 18px; }
    .card { background: white; padding: 20px; border-radius: 12px; border: 1px solid #e2e8f0; }
    footer { text-align: center; padding: 20px; color: #64748b; font-size: 13px; border-top: 1px solid #e2e8f0; }
  </style>
</head>
<body>
  <header>
    <strong>資訊科技課程作業</strong>
    <nav>
      <a href="#intro">課程簡介</a>
      <a href="#works">學生作品</a>
      <a href="#contact">聯絡老師</a>
    </nav>
  </header>

  <section class="hero">
    <h1>歡迎來到網頁設計實作課</h1>
    <p>這是一份由老師建立的基礎 HTML 範例頁面。你可以透過右側聊天室中的區塊編號，直接用中文指令修改文字、顏色、排版或新增互動元件。</p>
    <button class="btn" onclick="alert('你點擊了範例按鈕！')">開始探索課程</button>
  </section>

  <section class="cards">
    <div class="card">
      <h3>單元一：HTML 結構認識</h3>
      <p>學習標題、段落、超連結與區塊容器的基本標籤用法。</p>
    </div>
    <div class="card">
      <h3>單元二：CSS 樣式設計</h3>
      <p>透過色彩、圓角、間距與對齊，讓網頁在平板與電腦上都美觀。</p>
    </div>
  </section>

  <footer>
    © 2026 資訊科技教學網 · 版權所有
  </footer>
</body>
</html>`;

    let currentHtml = DEFAULT_HTML;
    let historyStack = [];
    let detectedBlocks = []; // 儲存解析後的區塊資訊與 DOM 選擇器對應
    let chatMessages = [];   // 聊天室對話紀錄

    // 52 個英文字母序列：A-Z (0..25), a-z (26..51)
    const LETTERS = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";

    // ==========================================
    // 2. 嚴格進位編號產生器：(0~10)(A~Z, a~z)(0~10)
    // 規則：0A0 -> ... -> 0A10 -> 0a0 -> ... -> 0a10 -> 0B0 -> ... -> 0z10 -> 1A0
    // ==========================================
    function generateBlockCode(index) {
      // 每個字母搭配 0~10 共 11 個數字
      const numPerLetter = 11;
      // 觀察進位順序：0A0..0A10 -> 0a0..0a10 -> 0B0..0B10 -> 0b0..0b10 ... -> 0Z0..0Z10 -> 0z0..0z10 -> 1A0
      // 順序為：A(0), a(1), B(2), b(3), ..., Z(50), z(51) 共 52 個字母槽位
      const totalLetterSlots = 52;
      const itemsPerPrefix = totalLetterSlots * numPerLetter; // 52 * 11 = 572

      const prefixNum = Math.floor(index / itemsPerPrefix);
      if (prefixNum > 10) return `10z10+`; // 超出上限保護

      const remAfterPrefix = index % itemsPerPrefix;
      const letterSlot = Math.floor(remAfterPrefix / numPerLetter);
      const suffixNum = remAfterPrefix % numPerLetter;

      const pairIndex = Math.floor(letterSlot / 2); // 0..25 (A..Z)
      const isLower = (letterSlot % 2) === 1;
      const baseChar = String.fromCharCode(65 + pairIndex);
      const letterChar = isLower ? baseChar.toLowerCase() : baseChar;

      return `${prefixNum}${letterChar}${suffixNum}`;
    }

    // ==========================================
    // 3. 網頁解析、智慧用途推論與純淨預覽渲染
    // ==========================================
    function inferElementPurpose(el) {
      const tag = el.tagName.toLowerCase();
      const cls = (el.className && typeof el.className === 'string') ? el.className.toLowerCase() : '';
      const id = (el.id || '').toLowerCase();
      const text = (el.innerText || el.textContent || '').trim().replace(/\s+/g, ' ');
      const shortText = text.length > 16 ? text.slice(0, 16) + '…' : text;

      if (tag === 'header' || cls.includes('header') || id.includes('header')) {
        return `頁首導覽區${shortText ? `（「${shortText}」）` : ''}`;
      }
      if (tag === 'nav' || cls.includes('nav')) {
        return `導覽選單列（包含 ${el.querySelectorAll('a').length} 個連結）`;
      }
      if (tag === 'footer' || cls.includes('footer')) {
        return `頁尾版權與資訊區${shortText ? `（「${shortText}」）` : ''}`;
      }
      if (/^h[1-6]$/.test(tag)) {
        const level = tag[1];
        return `第 ${level} 層標題「${shortText || '無文字'}」`;
      }
      if (tag === 'p') {
        return `內文段落「${shortText || '空白段落'}」`;
      }
      if (tag === 'button' || (tag === 'a' && (cls.includes('btn') || cls.includes('button'))) || (tag === 'input' && ['button', 'submit'].includes(el.type))) {
        return `互動按鈕「${shortText || el.value || '按鈕'}」`;
      }
      if (tag === 'a') {
        return `超連結「${shortText || el.getAttribute('href') || '連結'}」`;
      }
      if (tag === 'img') {
        const alt = el.getAttribute('alt') || '未命名圖片';
        return `圖片元件（${alt}）`;
      }
      if (tag === 'input' || tag === 'textarea' || tag === 'select') {
        const ph = el.getAttribute('placeholder') || el.name || '表單欄位';
        return `表單輸入框（${ph}）`;
      }
      if (tag === 'form') {
        return `互動表單區塊`;
      }
      if (tag === 'ul' || tag === 'ol') {
        return `項目清單（共 ${el.children.length} 項）`;
      }
      if (tag === 'table') {
        return `資料表格（共 ${el.querySelectorAll('tr').length} 列）`;
      }
      if (tag === 'section' || tag === 'article' || tag === 'main' || tag === 'div') {
        if (cls.includes('hero') || cls.includes('banner')) return `主視覺橫幅區塊`;
        if (cls.includes('card')) return `資訊卡片區塊${shortText ? `（「${shortText}」）` : ''}`;
        return `內容容器區塊${shortText ? `（「${shortText}」）` : ''}`;
      }
      return `網頁元件 <${tag}>${shortText ? `（「${shortText}」）` : ''}`;
    }

    function analyzeAndRender(pushChatNotice = false, noticeText = '') {
      const parser = new DOMParser();
      const doc = parser.parseFromString(currentHtml, 'text/html');

      // 篩選有意義的視覺與互動區塊，避免無意義的空包裝層過度碎片化
      const candidateSelector = 'header, nav, main, section, article, footer, h1, h2, h3, h4, h5, h6, p, button, a, img, form, input, textarea, select, ul, ol, table, div.card, div.hero, div.container, div[id], div[class]';
      const rawNodes = Array.from(doc.body.querySelectorAll(candidateSelector));

      const filteredNodes = rawNodes.filter(el => {
        const tag = el.tagName.toLowerCase();
        if (['script', 'style', 'noscript', 'meta', 'link'].includes(tag)) return false;
        // 過濾掉純粹只包一層且沒有直接文字/特殊語意的通用 div
        if (tag === 'div') {
          const hasDirectText = Array.from(el.childNodes).some(n => n.nodeType === 3 && n.textContent.trim().length > 0);
          const cls = (el.className || '').toLowerCase();
          const isSemanticDiv = cls.includes('hero') || cls.includes('card') || cls.includes('banner') || cls.includes('box') || cls.includes('item') || el.id;
          if (!hasDirectText && !isSemanticDiv && el.children.length === 1) return false;
        }
        return true;
      });

      detectedBlocks = [];
      filteredNodes.forEach((el, idx) => {
        const code = generateBlockCode(idx);
        // 在內部記憶體 DOM 標記 data-ai-id 以便精準回寫，但預覽與下載時保持純淨
        el.setAttribute('data-ai-block', code);
        detectedBlocks.push({
          code,
          tag: el.tagName.toLowerCase(),
          purpose: inferElementPurpose(el),
          previewText: (el.innerText || el.textContent || el.getAttribute('alt') || '').trim().replace(/\s+/g, ' ').slice(0, 32)
        });
      });

      // 將帶有 data-ai-block 的結構存回內部追蹤（預覽 iframe 完全不顯示任何視覺浮標）
      const internalSerialized = '<!DOCTYPE html>\n' + doc.documentElement.outerHTML;
      currentHtml = internalSerialized;

      // 渲染左側純淨預覽（不加任何視覺編號浮標）
      const frame = document.getElementById('previewFrame');
      frame.srcdoc = getCleanHtmlString(currentHtml);

      // 更新原始碼檢視區（顯示純淨無污染的 HTML）
      document.getElementById('codeViewer').value = getCleanHtmlString(currentHtml);
      document.getElementById('blockCountBadge').textContent = `${detectedBlocks.length} 區塊`;
      document.getElementById('undoBtn').disabled = historyStack.length === 0;

      if (pushChatNotice && noticeText) {
        chatMessages.push({ role: 'ai', text: noticeText, time: getNowTime() });
      }
      renderChatPanel();
    }

    function getCleanHtmlString(rawHtml) {
      const parser = new DOMParser();
      const doc = parser.parseFromString(rawHtml, 'text/html');
      doc.querySelectorAll('[data-ai-block]').forEach(el => el.removeAttribute('data-ai-block'));
      return '<!DOCTYPE html>\n' + doc.documentElement.outerHTML;
    }

    // ==========================================
    // 4. 右側單一整合聊天室渲染
    // ==========================================
    function renderChatPanel() {
      const container = document.getElementById('chatContainer');
      let html = '';

      // 系統自動掃描的區塊清單氣泡
      html += `
        <div class="bg-slate-800/90 border border-slate-700 rounded-xl p-2 space-y-1.5">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-bold text-sky-400">📋 偵測到的網頁區塊（點擊帶入編號）</span>
          </div>
          <div class="space-y-1 max-h-56 overflow-y-auto chat-scroll pr-0.5">
            ${detectedBlocks.length === 0
              ? `<div class="text-[11px] text-slate-400 py-2 text-center">尚未偵測到可編輯區塊</div>`
              : detectedBlocks.map(b => `
                <button
                  onclick="selectBlockCode('${b.code}')"
                  class="w-full text-left p-1.5 rounded-lg bg-slate-900/90 hover:bg-slate-800 border border-slate-700/80 hover:border-amber-400/70 transition flex items-start gap-1.5 group cursor-pointer"
                >
                  <span class="shrink-0 px-1.5 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-500/40 font-mono text-[10px] font-bold group-hover:bg-amber-400 group-hover:text-slate-950">
                    ${b.code}
                  </span>
                  <span class="text-[11px] text-slate-200 leading-tight break-all">
                    ${escapeHtml(b.purpose)}
                  </span>
                </button>
              `).join('')
            }
          </div>
        </div>
      `;

      // 對話與修改紀錄氣泡
      chatMessages.forEach(msg => {
        if (msg.role === 'user') {
          html += `
            <div class="flex flex-col items-end">
              <div class="bg-sky-600 text-white text-[11px] rounded-xl rounded-tr-sm px-2.5 py-1.5 max-w-[92%] break-words leading-snug shadow">
                ${escapeHtml(msg.text)}
              </div>
              <span class="text-[9px] text-slate-500 mt-0.5">${msg.time}</span>
            </div>
          `;
        } else {
          html += `
            <div class="flex flex-col items-start">
              <div class="bg-slate-800 border border-slate-700 text-slate-200 text-[11px] rounded-xl rounded-tl-sm px-2.5 py-1.5 max-w-[95%] break-words leading-snug">
                ${msg.html ? msg.html : escapeHtml(msg.text)}
              </div>
              <span class="text-[9px] text-slate-500 mt-0.5">${msg.time}</span>
            </div>
          `;
        }
      });

      container.innerHTML = html;
      container.scrollTop = container.scrollHeight;
    }

    function selectBlockCode(code) {
      const input = document.getElementById('commandInput');
      const currentVal = input.value.trim();
      // 若已有其他編號開頭則替換，否則加在最前面
      const cleaned = currentVal.replace(/^(10|[0-9])[A-Za-z](10|[0-9])\s*/i, '');
      input.value = `${code} ${cleaned}`;
      input.focus();
    }

    function fillExample(sampleCmd) {
      const input = document.getElementById('commandInput');
      const match = input.value.trim().match(/^((10|[0-9])[A-Za-z](10|[0-9]))/);
      const targetCode = match ? match[1] : (detectedBlocks[0] ? detectedBlocks[0].code : '0A0');
      input.value = `${targetCode} ${sampleCmd}`;
      input.focus();
    }

    function handleCommandKey(e) {
      if (e.key === 'Enter' && !e.shiftKey) {
        e.preventDefault();
        executeAiCommand();
      }
    }

    // ==========================================
    // 5. 升級版 AI 語意判斷與程式碼修改引擎
    // ==========================================
    const COLOR_MAP = {
      '紅色': '#ef4444', '紅': '#ef4444', '深紅': '#991b1b', '粉紅': '#f472b6', '粉色': '#fbcfe8',
      '藍色': '#3b82f6', '藍': '#3b82f6', '深藍': '#1e3a8a', '淺藍': '#dbeafe', '天藍': '#0ea5e9',
      '綠色': '#22c55e', '綠': '#22c55e', '深綠': '#166534', '淺綠': '#dcfce7', '薄荷綠': '#34d399',
      '黃色': '#eab308', '黃': '#eab308', '淺黃': '#fef9c3', '金色': '#f59e0b', '橘色': '#f97316', '橙色': '#f97316',
      '紫色': '#a855f7', '紫': '#a855f7', '淺紫': '#f3e8ff', '靛藍': '#4f46e5',
      '黑色': '#0f172a', '黑': '#0f172a', '白色': '#ffffff', '白': '#ffffff',
      '灰色': '#64748b', '灰': '#64748b', '淺灰': '#f1f5f9', '深灰': '#334155'
    };

    function extractColor(text) {
      const hexMatch = text.match(/#[0-9a-fA-F]{3,6}/);
      if (hexMatch) return hexMatch[0];
      // 優先比對較長的顏色詞（例如先比對「淺藍」再比對「藍」）
      const sortedKeys = Object.keys(COLOR_MAP).sort((a, b) => b.length - a.length);
      for (const k of sortedKeys) {
        if (text.includes(k)) return COLOR_MAP[k];
      }
      return null;
    }

    function executeAiCommand() {
      const input = document.getElementById('commandInput');
      const rawCmd = input.value.trim();
      if (!rawCmd) return;

      chatMessages.push({ role: 'user', text: rawCmd, time: getNowTime() });
      input.value = '';

      const parser = new DOMParser();
      const doc = parser.parseFromString(currentHtml, 'text/html');

      // 1. 偵測指令中的區塊編號（注意大小寫區分：0A0 與 0a0 是不同區塊！）
      const codeMatch = rawCmd.match(/\b((?:10|[0-9])[A-Za-z](?:10|[0-9]))\b/);
      let targetEl = null;
      let targetCode = null;
      let instructionBody = rawCmd;

      if (codeMatch) {
        targetCode = codeMatch[1];
        targetEl = doc.querySelector(`[data-ai-block="${targetCode}"]`);
        instructionBody = rawCmd.replace(codeMatch[0], '').trim();
      }

      // 儲存復原點
      historyStack.push(currentHtml);
      if (historyStack.length > 25) historyStack.shift();

      const actionsDone = [];

      // 2. 全域或指定目標執行智慧修改
      if (!targetEl && codeMatch) {
        historyStack.pop();
        chatMessages.push({
          role: 'ai',
          text: `找不到編號「${targetCode}」，請確認大小寫（例如 0A0 與 0a0 不同）或直接點擊上方區塊卡片。`,
          time: getNowTime()
        });
        renderChatPanel();
        return;
      }

      // 若未指定編號，嘗試全域語意指令（如：把「舊字」改成「新字」、深色模式）
      if (!targetEl) {
        const globalReplace = rawCmd.match(/把[「"'](.+?)[」"'](?:改成|改為|替換成)[「"'](.*?)[」"']/);
        if (globalReplace) {
          const [, oldStr, newStr] = globalReplace;
          let count = 0;
          const walker = doc.createTreeWalker(doc.body, NodeFilter.SHOW_TEXT);
          let node;
          while ((node = walker.nextNode())) {
            if (node.nodeValue.includes(oldStr)) {
              node.nodeValue = node.nodeValue.split(oldStr).join(newStr);
              count++;
            }
          }
          if (count > 0) actionsDone.push(`已將全頁 ${count} 處「${oldStr}」替換為「${newStr}」`);
        } else if (rawCmd.includes('深色模式') || rawCmd.includes('暗黑模式')) {
          doc.body.style.backgroundColor = '#0f172a';
          doc.body.style.color = '#f8fafc';
          actionsDone.push('已將全頁切換為深色背景模式');
        } else {
          // 預設套用到第一個主要標題或容器
          targetEl = doc.querySelector('[data-ai-block="0A1"]') || doc.querySelector('[data-ai-block="0A0"]');
          targetCode = targetEl ? targetEl.getAttribute('data-ai-block') : '全頁';
        }
      }

      if (targetEl) {
        const cmd = instructionBody;

        // (A) 隱藏 / 顯示 / 刪除
        if (/刪除|移除/.test(cmd) && !/文字/.test(cmd)) {
          targetEl.remove();
          actionsDone.push(`已刪除區塊 ${targetCode}`);
        } else {
          if (/隱藏|不顯示/.test(cmd)) {
            targetEl.style.display = 'none';
            actionsDone.push(`已隱藏區塊 ${targetCode}`);
          }
          if (/顯示出來|取消隱藏/.test(cmd)) {
            targetEl.style.display = '';
            actionsDone.push(`已重新顯示區塊 ${targetCode}`);
          }

          // (B) 文字與連結網址修改
          const textMatch = cmd.match(/(?:改成|改為|修改成|文字改|內容改|標題改)[：:\s]*[「"'](.*?)[」"']/) ||
                            cmd.match(/[「"'](.+?)[」"']/);
          if (textMatch && !/新增/.test(cmd)) {
            const newText = textMatch[1];
            if (targetEl.tagName.toLowerCase() === 'input' || targetEl.tagName.toLowerCase() === 'textarea') {
              targetEl.placeholder = newText;
            } else if (targetEl.tagName.toLowerCase() === 'img') {
              targetEl.alt = newText;
            } else {
              // 若內部有純文字子元素（例如 header 裡的 strong），優先更新標題層，避免清掉導覽列
              const headingChild = targetEl.querySelector('h1, h2, h3, h4, strong, span');
              if (headingChild && targetEl.children.length > 1 && ['header', 'section', 'div', 'article'].includes(targetEl.tagName.toLowerCase())) {
                headingChild.textContent = newText;
              } else {
                targetEl.textContent = newText;
              }
            }
            actionsDone.push(`文字已更新為「${newText}」`);
          }

          const hrefMatch = cmd.match(/(?:連結|網址|href)(?:改成|改為|設為)?[：:\s]*([^\s」"']+)/i);
          if (hrefMatch && targetEl.tagName.toLowerCase() === 'a') {
            targetEl.setAttribute('href', hrefMatch[1]);
            actionsDone.push(`超連結網址已改為 ${hrefMatch[1]}`);
          }

          // (C) 背景顏色與文字顏色智慧判斷
          const bgSegment = cmd.match(/(?:背景|底色)[^，,。\s]*/);
          if (bgSegment) {
            const bgColor = extractColor(bgSegment[0]);
            if (bgColor) {
              targetEl.style.backgroundColor = bgColor;
              // 自動對比度保護：深色背景自動搭配白字
              if (['#0f172a', '#1e3a8a', '#991b1b', '#166534', '#334155', '#4f46e5'].includes(bgColor)) {
                targetEl.style.color = '#ffffff';
              }
              actionsDone.push(`背景色改為 ${bgColor}`);
            }
          }

          const textColorSegment = cmd.match(/(?:字體顏色|文字顏色|字色|顏色)[^，,。\s]*/);
          if (textColorSegment && !bgSegment) {
            const fgColor = extractColor(textColorSegment[0]);
            if (fgColor) {
              targetEl.style.color = fgColor;
              actionsDone.push(`文字顏色改為 ${fgColor}`);
            }
          } else if (!bgSegment) {
            // 若指令只寫「改紅色」或「變藍色」，依元件類型自動決定改背景或字色
            const singleColor = extractColor(cmd);
            if (singleColor && /(?:改|變|換)/.test(cmd)) {
              const isBox = ['button', 'header', 'footer', 'section', 'div', 'nav'].includes(targetEl.tagName.toLowerCase());
              if (isBox) {
                targetEl.style.backgroundColor = singleColor;
                actionsDone.push(`區塊底色改為 ${singleColor}`);
              } else {
                targetEl.style.color = singleColor;
                actionsDone.push(`文字顏色改為 ${singleColor}`);
              }
            }
          }

          // (D) 字體大小與粗細
          const pxMatch = cmd.match(/(\d+)\s*px/i);
          if (pxMatch) {
            targetEl.style.fontSize = `${pxMatch[1]}px`;
            actionsDone.push(`字體大小設為 ${pxMatch[1]}px`);
          } else if (/字體變大|字變大|放大文字|大一點/.test(cmd)) {
            targetEl.style.fontSize = '1.35em';
            actionsDone.push('字體已放大');
          } else if (/字體變小|字變小|縮小文字|小一點/.test(cmd)) {
            targetEl.style.fontSize = '0.85em';
            actionsDone.push('字體已縮小');
          }
          if (/粗體|加粗/.test(cmd)) {
            targetEl.style.fontWeight = 'bold';
            actionsDone.push('套用粗體');
          }

          // (E) 對齊、圓角、陰影、美化
          if (/置中|居中/.test(cmd)) {
            targetEl.style.textAlign = 'center';
            if (getComputedStyle(targetEl).display === 'flex') targetEl.style.justifyContent = 'center';
            actionsDone.push('已設為置中對齊');
          } else if (/靠左/.test(cmd)) {
            targetEl.style.textAlign = 'left';
            actionsDone.push('已設為靠左對齊');
          } else if (/靠右/.test(cmd)) {
            targetEl.style.textAlign = 'right';
            actionsDone.push('已設為靠右對齊');
          }

          if (/圓角/.test(cmd)) {
            targetEl.style.borderRadius = '16px';
            actionsDone.push('套用圓角邊框');
          }
          if (/陰影/.test(cmd)) {
            targetEl.style.boxShadow = '0 10px 25px -5px rgba(0, 0, 0, 0.15)';
            actionsDone.push('套用立體陰影');
          }
          if (/變漂亮|美化|顯眼/.test(cmd)) {
            targetEl.style.borderRadius = '14px';
            targetEl.style.padding = '18px 24px';
            targetEl.style.boxShadow = '0 8px 20px rgba(37, 99, 235, 0.18)';
            targetEl.style.transition = 'all 0.2s ease';
            actionsDone.push('已自動套用圓角、內距與質感陰影美化');
          }

          // (F) 新增子元件（按鈕、段落、標題）
          if (/新增/.test(cmd)) {
            const labelMatch = cmd.match(/[「"'](.+?)[」"']/);
            const label = labelMatch ? labelMatch[1] : '新按鈕';
            if (/按鈕/.test(cmd)) {
              const newBtn = doc.createElement('button');
              newBtn.textContent = label;
              newBtn.style.cssText = 'background:#10b981;color:#fff;border:none;padding:10px 18px;border-radius:8px;font-size:14px;cursor:pointer;margin:8px 4px 0 0;';
              newBtn.setAttribute('onclick', `alert('已點擊：${label}')`);
              targetEl.appendChild(newBtn);
              actionsDone.push(`已新增按鈕「${label}」`);
            } else if (/段落|文字/.test(cmd)) {
              const newP = doc.createElement('p');
              newP.textContent = label;
              newP.style.marginTop = '8px';
              targetEl.appendChild(newP);
              actionsDone.push(`已新增文字段落「${label}」`);
            }
          }
        }
      }

      if (actionsDone.length === 0) {
        historyStack.pop();
        chatMessages.push({
          role: 'ai',
          text: `我收到「${rawCmd}」，但還不確定具體改法。建議加上引號或樣式關鍵字，例如：${targetCode || '0A1'} 改成「新標題」 背景改淺藍 置中`,
          time: getNowTime()
        });
        renderChatPanel();
        return;
      }

      currentHtml = '<!DOCTYPE html>\n' + doc.documentElement.outerHTML;
      const summary = `✅ 已針對 [${targetCode || '全頁'}] 完成修改：${actionsDone.join('、')}。`;
      document.getElementById('statusIndicator').textContent = summary;
      analyzeAndRender(true, summary);
    }

    // ==========================================
    // 6. 載入外部網址（GitHub Raw 自動轉換 + 多通道抓取）
    // ==========================================
    function normalizeTargetUrl(rawUrl) {
      let url = rawUrl.trim();
      if (!/^https?:\/\//i.test(url)) url = 'https://' + url;
      // 自動將 GitHub 檢視頁面轉換為 raw.githubusercontent.com
      if (url.includes('github.com/') && url.includes('/blob/')) {
        url = url.replace('https://github.com/', 'https://raw.githubusercontent.com/').replace('/blob/', '/');
      }
      return url;
    }

    async function loadFromUrl() {
      const urlInput = document.getElementById('urlInput');
      const rawUrl = urlInput.value.trim();
      if (!rawUrl) {
        alert('請先在上方輸入老師的網頁網址！');
        return;
      }

      const targetUrl = normalizeTargetUrl(rawUrl);
      const btn = document.getElementById('openUrlBtn');
      const status = document.getElementById('statusIndicator');
      btn.disabled = true;
      btn.textContent = '載入中...';
      status.textContent = `正在抓取：${targetUrl}`;

      const proxies = [
        targetUrl,
        `https://api.allorigins.win/raw?url=${encodeURIComponent(targetUrl)}`,
        `https://corsproxy.io/?${encodeURIComponent(targetUrl)}`
      ];

      let fetchedHtml = null;
      for (const endpoint of proxies) {
        try {
          const res = await fetch(endpoint);
          if (res.ok) {
            const text = await res.text();
            if (text && text.trim().length > 0) {
              fetchedHtml = text;
              break;
            }
          }
        } catch (err) {
          // 繼續嘗試下一個備援通道
        }
      }

      btn.disabled = false;
      btn.textContent = '開啟連結';

      if (!fetchedHtml) {
        status.textContent = '無法直接讀取該網址（可能需登入或網站阻擋跨域），請改用「貼上源碼」';
        chatMessages.push({
          role: 'ai',
          text: '⚠️ 這個網址受到網站安全限制無法直接讀取（例如需要登入帳號）。請點擊上方「貼上源碼」把網頁原始碼貼進來即可開始修改！',
          time: getNowTime()
        });
        renderChatPanel();
        return;
      }

      // 自動補上 <base> 標籤讓外部網站的相對路徑圖片與 CSS 正常顯示
      const parser = new DOMParser();
      const doc = parser.parseFromString(fetchedHtml, 'text/html');
      if (!doc.querySelector('base')) {
        const baseEl = doc.createElement('base');
        baseEl.href = targetUrl;
        doc.head.prepend(baseEl);
      }

      historyStack.push(currentHtml);
      currentHtml = '<!DOCTYPE html>\n' + doc.documentElement.outerHTML;
      status.textContent = `已成功載入：${targetUrl}`;
      analyzeAndRender(true, `🎉 已成功載入網頁並重新編排區塊編號！請點擊上方區塊開始修改。`);
    }

    // ==========================================
    // 7. 下載純淨原始代碼、復原、貼上源碼與分頁切換
    // ==========================================
    function downloadCleanHtml() {
      const cleanCode = getCleanHtmlString(currentHtml);
      const blob = new Blob([cleanCode], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'modified_webpage.html';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      document.getElementById('statusIndicator').textContent = '已匯出純淨 HTML 檔案（modified_webpage.html）';
    }

    function undoChange() {
      if (historyStack.length === 0) return;
      currentHtml = historyStack.pop();
      analyzeAndRender(true, '↩️ 已復原至上一步修改狀態。');
    }

    function switchLeftTab(tab) {
      const previewFrame = document.getElementById('previewFrame');
      const codeViewer = document.getElementById('codeViewer');
      const tabPreviewBtn = document.getElementById('tabPreviewBtn');
      const tabCodeBtn = document.getElementById('tabCodeBtn');

      if (tab === 'preview') {
        previewFrame.classList.remove('hidden');
        codeViewer.classList.add('hidden');
        tabPreviewBtn.className = 'px-2.5 py-1 rounded bg-sky-600/20 text-sky-300 border border-sky-500/40 font-medium cursor-pointer';
        tabCodeBtn.className = 'px-2.5 py-1 rounded text-slate-400 hover:text-slate-200 cursor-pointer';
      } else {
        codeViewer.value = getCleanHtmlString(currentHtml);
        previewFrame.classList.add('hidden');
        codeViewer.classList.remove('hidden');
        tabCodeBtn.className = 'px-2.5 py-1 rounded bg-sky-600/20 text-sky-300 border border-sky-500/40 font-medium cursor-pointer';
        tabPreviewBtn.className = 'px-2.5 py-1 rounded text-slate-400 hover:text-slate-200 cursor-pointer';
      }
    }

    function applyManualCodeEdit() {
      historyStack.push(currentHtml);
      currentHtml = document.getElementById('codeViewer').value;
      analyzeAndRender(true, '📝 已同步手動編輯的 HTML 原始碼並更新區塊分析。');
    }

    function openPasteModal() {
      document.getElementById('pasteModal').classList.remove('hidden');
      document.getElementById('pasteTextarea').focus();
    }

    function closePasteModal() {
      document.getElementById('pasteModal').classList.add('hidden');
    }

    function confirmPasteHtml() {
      const val = document.getElementById('pasteTextarea').value.trim();
      if (!val) return;
      historyStack.push(currentHtml);
      currentHtml = val;
      closePasteModal();
      analyzeAndRender(true, '📥 已載入手動貼上的網頁原始碼並完成區塊編號！');
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function getNowTime() {
      const now = new Date();
      return `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
    }

    // 頁面載入後自動執行初次解析
    window.addEventListener('DOMContentLoaded', () => {
      chatMessages.push({
        role: 'ai',
        text: '你好！左側是純淨網頁預覽（佔 80% 寬度），上方已自動列出所有偵測到的區塊編號（0A0 起算）。點一下編號就能直接輸入指令修改！',
        time: getNowTime()
      });
      analyzeAndRender(false);
    });
  </script>
</body>
</html>
