[index.html.html](https://github.com/user-attachments/files/35594778/index.html.html)<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>鼠鼠拼豆工房 — 日系黑貓拼豆轉換與 A4 排版工作站</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- jsPDF for 300 DPI A4 PDF Export -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <!-- Google Fonts: Zen Maru Gothic & Noto Sans TC for Japanese Zakka Aesthetic -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700&family=Zen+Maru+Gothic:wght@500;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --kuro-ink: #231F1D;
      --kuro-ink-soft: #3B3532;
      --kuro-rose-bg: #C09D9B;
      --kuro-rose-deep: #AA7E7E;
      --kuro-rose-dark: #936868;
      --kuro-card: #FAF5F4;
      --kuro-tint: #F3E9E8;
      --kuro-border: #DFCDCB;
      --kuro-gold: #F7D16C;
      --kuro-paw-pink: #E99BB0;
    }

    body {
      font-family: 'Zen Maru Gothic', 'Noto Sans TC', system-ui, -apple-system, sans-serif;
      background-color: var(--kuro-rose-bg);
      background-image: radial-gradient(rgba(170, 126, 126, 0.22) 1px, transparent 1px);
      background-size: 20px 20px;
      color: var(--kuro-ink);
    }

    /* Soft rose-tinted checkerboard for transparent canvas preview */
    .checker-bg {
      background-color: #F6EFEF;
      background-image:
        linear-gradient(45deg, #E5D4D3 25%, transparent 25%),
        linear-gradient(-45deg, #E5D4D3 25%, transparent 25%),
        linear-gradient(45deg, transparent 75%, #E5D4D3 75%),
        linear-gradient(-45deg, transparent 75%, #E5D4D3 75%);
      background-size: 16px 16px;
      background-position: 0 0, 0 8px, 8px -8px, -8px 0px;
    }

    /* Cat-ear step number badge */
    .cat-step-badge {
      position: relative;
      width: 26px;
      height: 24px;
      border-radius: 9999px;
      background: var(--kuro-ink);
      color: #F7D16C;
      font-size: 12px;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(35, 31, 29, 0.18);
    }
    .cat-step-badge::before,
    .cat-step-badge::after {
      content: '';
      position: absolute;
      top: -4px;
      width: 8px;
      height: 8px;
      background: var(--kuro-ink);
      border-radius: 2px 6px 2px 2px;
      z-index: 0;
    }
    .cat-step-badge::before {
      left: 2px;
      transform: rotate(-16deg);
    }
    .cat-step-badge::after {
      right: 2px;
      transform: rotate(16deg) scaleX(-1);
    }
    .cat-step-badge > span {
      position: relative;
      z-index: 1;
    }

    /* Japanese Kuroneko Zakka card feel */
    .kuro-card {
      background-color: var(--kuro-card) !important;
      border-color: rgba(170, 126, 126, 0.36) !important;
      box-shadow: 0 6px 18px -6px rgba(68, 39, 39, 0.16), 0 1px 3px rgba(68, 39, 39, 0.07) !important;
    }

    /* Cohesive Dusty Rose (#C09D9B / #AA7E7E) + Black Cat Theme Remapping */
    .kuroneko-theme .bg-indigo-600 {
      background-color: #AA7E7E !important;
      color: #FFFDFC !important;
    }
    .kuroneko-theme .hover\:bg-indigo-700:hover {
      background-color: #966A6A !important;
    }
    .kuroneko-theme .border-indigo-600 {
      border-color: #AA7E7E !important;
    }
    .kuroneko-theme .border-indigo-200,
    .kuroneko-theme .border-indigo-200\/80,
    .kuroneko-theme .border-indigo-200\/70 {
      border-color: #DFCDCB !important;
    }
    .kuroneko-theme .bg-indigo-50,
    .kuroneko-theme .bg-indigo-50\/60,
    .kuroneko-theme .bg-indigo-50\/70,
    .kuroneko-theme .bg-indigo-50\/80,
    .kuroneko-theme .bg-indigo-100 {
      background-color: #F3E9E8 !important;
    }
    .kuroneko-theme .hover\:bg-indigo-100:hover {
      background-color: #E8D8D7 !important;
    }
    .kuroneko-theme .text-indigo-600,
    .kuroneko-theme .text-indigo-700 {
      color: #916464 !important;
    }
    .kuroneko-theme .text-indigo-900,
    .kuroneko-theme .text-indigo-950 {
      color: #231F1D !important;
    }
    .kuroneko-theme .ring-indigo-500,
    .kuroneko-theme .focus\:ring-indigo-500:focus {
      --tw-ring-color: #AA7E7E !important;
    }
    .kuroneko-theme .bg-slate-50 {
      background-color: #F2E8E7 !important;
    }
    .kuroneko-theme .border-slate-200,
    .kuroneko-theme .border-slate-200\/80 {
      border-color: #DFCDCB !important;
    }
    .kuroneko-theme .border-slate-100 {
      border-color: #EBDDDC !important;
    }

    /* Clean custom range sliders in soft dusty cocoa-rose */
    input[type="range"] {
      accent-color: #AA7E7E;
    }
    input[type="checkbox"] {
      accent-color: #AA7E7E;
    }

    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: #AA7E7E;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #936868;
    }
  </style>
</head>
<body class="kuroneko-theme min-h-screen flex flex-col">

  <!-- Top Navigation Header (#AA7E7E Soft Dusty Cocoa Rose + Black Cat Accent) -->
  <header class="bg-[#AA7E7E]/95 backdrop-blur-md border-b border-[#966A6A] sticky top-0 z-30 shadow-sm">
    <div class="max-w-[1600px] mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <!-- Minimalist Japanese Black Cat Logo -->
        <div class="w-11 h-11 rounded-2xl bg-[#231F1D] flex items-center justify-center shadow-sm border border-[#F7D16C]/50 relative overflow-hidden">
          <svg class="w-8 h-8" viewBox="0 0 36 36" fill="none" aria-hidden="true">
            <!-- Cat Ears -->
            <path d="M8 16L9.5 6.5L16.5 12Z" fill="#231F1D" stroke="#F7D16C" stroke-width="1.3" stroke-linejoin="round"/>
            <path d="M28 16L26.5 6.5L19.5 12Z" fill="#231F1D" stroke="#F7D16C" stroke-width="1.3" stroke-linejoin="round"/>
            <!-- Cat Head -->
            <ellipse cx="18" cy="20.5" rx="11" ry="9.5" fill="#171413" stroke="#F7D16C" stroke-width="1.2"/>
            <!-- Golden Cat Eyes -->
            <ellipse cx="13.8" cy="19.8" rx="2" ry="2.2" fill="#F7C948"/>
            <ellipse cx="22.2" cy="19.8" rx="2" ry="2.2" fill="#F7C948"/>
            <ellipse cx="13.8" cy="19.8" rx="0.65" ry="1.6" fill="#171413"/>
            <ellipse cx="22.2" cy="19.8" rx="0.65" ry="1.6" fill="#171413"/>
            <!-- Tiny Sakura Pink Nose -->
            <path d="M16.8 22.8L19.2 22.8L18 24.2Z" fill="#F29EB4"/>
            <!-- Whiskers -->
            <path d="M6.5 21.5L10.2 22M6.8 24L10.3 23.8M29.5 21.5L25.8 22M29.2 24L25.7 23.8" stroke="#E5DBCB" stroke-width="1" stroke-linecap="round"/>
          </svg>
        </div>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="text-base sm:text-lg font-bold text-[#FFFDFC] tracking-wide leading-tight">鼠鼠拼豆工房</h1>
            <span class="hidden sm:inline-block text-[10px] font-bold px-2 py-0.5 rounded-full bg-[#231F1D] text-[#F7D16C] tracking-wider">SHUSHU STUDIO</span>
          </div>
          <p class="text-xs text-[#F3E4E3]">日系黑貓手作拼豆轉換 × 真實比例 A4 排版工作站</p>
        </div>
      </div>

      <!-- Export Actions -->
      <div class="flex flex-wrap items-center gap-2">
        <button id="btnExportPNG" type="button"
          class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-[#FAF5F4] hover:bg-[#F0E4E3] text-[#231F1D] border border-[#DFCDCB] text-xs sm:text-sm font-bold transition shadow-xs cursor-pointer">
          <svg class="w-4 h-4 text-[#AA7E7E]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
            <polyline points="7 10 12 15 17 10"/>
            <line x1="12" y1="15" x2="12" y2="3"/>
          </svg>
          <span>匯出 A4 PNG (300 DPI)</span>
        </button>
        <button id="btnExportPDF" type="button"
          class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-[#231F1D] hover:bg-[#3A3330] text-[#FFFDFC] text-xs sm:text-sm font-bold transition shadow-sm cursor-pointer">
          <svg class="w-4 h-4 text-[#F7C948]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
            <polyline points="14 2 14 8 20 8"/>
            <line x1="12" y1="18" x2="12" y2="12"/>
            <polyline points="9 15 12 18 15 15"/>
          </svg>
          <span>匯出 A4 PDF (300 DPI)</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <main class="flex-1 max-w-[1600px] w-full mx-auto p-4 sm:p-5 grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

    <!-- LEFT COLUMN: Workflow Steps 1 -> 2 -> 3 -->
    <section class="lg:col-span-5 xl:col-span-5 space-y-4">

      <!-- STEP 1: Image Upload & Smart Background Removal -->
      <div class="kuro-card bg-white rounded-2xl border border-slate-200 shadow-sm p-4 space-y-3.5">
        <div class="flex items-center justify-between flex-wrap gap-2">
          <div class="flex items-center gap-2.5">
            <span class="cat-step-badge"><span>1</span></span>
            <h2 class="text-sm font-bold text-[#231F1D]">圖片匯入與智慧去背</h2>
          </div>
          <div class="flex items-center gap-1.5">
            <button id="btnCropImage" type="button"
              class="px-2.5 py-1 rounded-lg bg-[#F3E9E8] hover:bg-[#E8D8D7] text-[#7A4E4E] border border-[#DFCDCB] text-xs font-semibold transition cursor-pointer">
              剪裁圖片
            </button>
            <button id="btnSampleShiba" type="button"
              class="px-2.5 py-1 rounded-lg bg-[#F8EFEA] hover:bg-[#EFE0D8] text-[#7D5333] border border-[#E6CFC2] text-xs font-medium transition cursor-pointer">
              範例：柴犬
            </button>
            <button id="btnSampleHeart" type="button"
              class="px-2.5 py-1 rounded-lg bg-[#F7E8EA] hover:bg-[#EED6D9] text-[#966A6A] border border-[#DFC4C7] text-xs font-medium transition cursor-pointer">
              範例：粉紅愛心
            </button>
          </div>
        </div>

        <!-- Upload Dropzone with Peeking Black Cat -->
        <div id="dropZone"
          class="border-2 border-dashed border-[#C09D9B] hover:border-[#AA7E7E] hover:bg-[#F3E9E8] rounded-2xl p-4 text-center transition cursor-pointer bg-[#FCF8F8]">
          <input id="fileInput" type="file" accept="image/*" class="hidden" />
          <div class="flex flex-col items-center gap-1.5">
            <!-- Cute Peeking Black Cat Silhouette -->
            <svg class="w-11 h-8" viewBox="0 0 56 36" fill="none" aria-hidden="true">
              <path d="M14 19L16 5L24 14H32L40 5L42 19C45 22 46 27 46 33H10C10 27 11 22 14 19Z" fill="#231F1D"/>
              <circle cx="22.5" cy="22" r="2.3" fill="#F7C948"/>
              <circle cx="33.5" cy="22" r="2.3" fill="#F7C948"/>
              <ellipse cx="22.5" cy="22" rx="0.7" ry="1.7" fill="#231F1D"/>
              <ellipse cx="33.5" cy="22" rx="0.7" ry="1.7" fill="#231F1D"/>
              <path d="M26.8 25.3H29.2L28 26.8Z" fill="#F29EB4"/>
              <path d="M6 25L13 24.2M6.5 28L13.2 26.8M50 25L43 24.2M49.5 28L42.8 26.8" stroke="#7A6F64" stroke-width="1.3" stroke-linecap="round"/>
            </svg>
            <p class="text-xs sm:text-sm font-bold text-[#231F1D]">點擊上傳或拖曳圖片至此</p>
            <p class="text-[11px] text-[#8A6D6B]">支援 PNG / JPG / WebP，黒猫將為你自動轉為拼豆圖紙</p>
          </div>
        </div>
        <!-- Local Photo-to-Illustration Filter (100% Offline, Zero AI Quota) -->
        <div class="bg-[#F3E9E8] rounded-2xl p-3 border border-[#DFCDCB] space-y-2.5">
          <div class="flex items-center justify-between gap-2">
            <div class="flex items-center gap-1.5">
              <span class="text-xs font-bold text-[#231F1D]">🐾 照片轉插畫濾鏡</span>
              <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-[#AA7E7E] text-[#FFFDFC]">免 AI・免費即時</span>
            </div>
            <button id="btnRevertIllustration" type="button"
              class="hidden px-2 py-0.5 rounded-lg bg-[#FFFDFC] hover:bg-[#E8D8D7] text-[#7A4E4E] border border-[#DFCDCB] text-[11px] font-medium transition cursor-pointer">
              還原真實原圖
            </button>
          </div>
          <p class="text-[11px] text-[#6E5655] leading-relaxed">
            純本機演算法（平滑去雜訊＋智慧色塊簡化＋卡通描邊），完全不消耗 AI 額度，先將照片轉成清晰插畫再生成拼豆圖紙。
          </p>
          <div class="grid grid-cols-3 gap-1.5">
            <button type="button" data-illust-style="chibi"
              class="illust-style-btn px-2 py-1.5 rounded-lg text-[11px] font-semibold border border-indigo-600 bg-indigo-600 text-white transition cursor-pointer">
              賽璐璐插畫
            </button>
            <button type="button" data-illust-style="sticker"
              class="illust-style-btn px-2 py-1.5 rounded-lg text-[11px] font-medium border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition cursor-pointer">
              扁平貼紙風
            </button>
            <button type="button" data-illust-style="pixel"
              class="illust-style-btn px-2 py-1.5 rounded-lg text-[11px] font-medium border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition cursor-pointer">
              像素插畫風
            </button>
          </div>
          <button id="btnConvertToIllustration" type="button"
            class="w-full py-2 px-3 rounded-xl bg-[#231F1D] hover:bg-[#3A3330] disabled:opacity-60 disabled:cursor-wait text-[#F7D16C] text-xs font-bold shadow-sm transition flex items-center justify-center gap-2 cursor-pointer">
            <svg id="illustSpinner" class="hidden animate-spin w-4 h-4 text-[#F7D16C]" viewBox="0 0 24 24" fill="none">
              <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
              <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z"></path>
            </svg>
            <span id="btnIllustLabel">🐾 套用插畫濾鏡並轉拼豆圖紙</span>
          </button>
        </div>

        <!-- Smart Background Removal Controls -->
        <div class="bg-slate-50 rounded-xl p-3 border border-slate-200/80 space-y-2.5">
          <div class="flex items-center justify-between">
            <label class="inline-flex items-center gap-2 text-xs font-semibold text-slate-700 cursor-pointer">
              <input id="toggleBgRemove" type="checkbox" checked class="w-4 h-4 rounded text-indigo-600 focus:ring-indigo-500" />
              <span>啟用自動去背</span>
            </label>
            <div class="flex items-center gap-2">
              <span class="text-[11px] text-slate-500">背景色</span>
              <span id="bgColorSwatch" class="w-5 h-5 rounded-md border border-slate-300 shadow-sm inline-block bg-white" title="目前偵測的背景色"></span>
              <button id="btnResetBgColor" type="button"
                class="text-[11px] text-indigo-600 hover:text-indigo-800 font-medium cursor-pointer">
                自動偵測
              </button>
            </div>
          </div>

          <div id="bgControlsPanel" class="space-y-2 transition-opacity">
            <div class="grid grid-cols-2 gap-2">
              <button id="btnBgModeFlood" type="button"
                class="px-2.5 py-1.5 rounded-lg text-xs font-medium border transition cursor-pointer bg-indigo-600 text-white border-indigo-600">
                邊緣智慧去背
              </button>
              <button id="btnBgModeGlobal" type="button"
                class="px-2.5 py-1.5 rounded-lg text-xs font-medium border transition cursor-pointer bg-white text-slate-600 border-slate-200 hover:bg-slate-100">
                全圖同色去背
              </button>
            </div>
            <div>
              <div class="flex justify-between text-[11px] text-slate-600 mb-1">
                <span>去背容許度</span>
                <span id="bgToleranceVal" class="font-semibold text-indigo-600">32</span>
              </div>
              <input id="bgTolerance" type="range" min="0" max="120" value="32" class="w-full h-1.5 bg-slate-200 rounded-lg cursor-pointer" />
            </div>
            <div class="flex items-center justify-between gap-2 pt-0.5">
              <p class="text-[11px] text-slate-400">可切換至「去背原圖」取色或手動擦除／還原</p>
              <button id="btnOpenManualBg" type="button"
                class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-[11px] font-semibold transition cursor-pointer whitespace-nowrap">
                手動精修去背
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- STEP 2: Pegboard Size, Bead Spec, Resolution, Difficulty & Transform -->
      <div class="kuro-card bg-white rounded-2xl border border-slate-200 shadow-sm p-4 space-y-4">
        <div class="flex items-center gap-2.5">
          <span class="cat-step-badge"><span>2</span></span>
          <h2 class="text-sm font-bold text-[#231F1D]">拼豆規格、尺寸與難度參數</h2>
        </div>

        <!-- Pegboard Size Settings -->
        <div class="bg-slate-50 rounded-xl p-3 border border-slate-200/80 space-y-2.5">
          <div class="flex items-center justify-between flex-wrap gap-1">
            <span class="text-xs font-semibold text-slate-700">拼豆板大小 (cm)</span>
            <span id="boardCapacityBadge" class="text-[11px] font-medium px-2 py-0.5 rounded-full bg-indigo-100 text-indigo-700">
              最大容納 53 × 53 顆
            </span>
          </div>
          <div class="grid grid-cols-4 gap-1.5">
            <button type="button" data-board="7.5" class="board-preset-btn px-2 py-1.5 rounded-lg text-[11px] font-medium border border-slate-200 bg-white text-slate-600 hover:bg-slate-100 transition cursor-pointer">7.5×7.5</button>
            <button type="button" data-board="14" class="board-preset-btn px-2 py-1.5 rounded-lg text-[11px] font-medium border border-indigo-600 bg-indigo-600 text-white transition cursor-pointer">14×14</button>
            <button type="button" data-board="14.5" class="board-preset-btn px-2 py-1.5 rounded-lg text-[11px] font-medium border border-slate-200 bg-white text-slate-600 hover:bg-slate-100 transition cursor-pointer">14.5×14.5</button>
            <button type="button" data-board="20" class="board-preset-btn px-2 py-1.5 rounded-lg text-[11px] font-medium border border-slate-200 bg-white text-slate-600 hover:bg-slate-100 transition cursor-pointer">20×20</button>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <label class="flex items-center justify-between bg-white rounded-lg border border-slate-200 px-2.5 py-1.5 text-xs">
              <span class="text-slate-500">寬 (cm)</span>
              <input id="boardWidthInput" type="number" min="4" max="30" step="0.5" value="14"
                class="w-16 text-right font-semibold text-slate-800 focus:outline-none" />
            </label>
            <label class="flex items-center justify-between bg-white rounded-lg border border-slate-200 px-2.5 py-1.5 text-xs">
              <span class="text-slate-500">高 (cm)</span>
              <input id="boardHeightInput" type="number" min="4" max="30" step="0.5" value="14"
                class="w-16 text-right font-semibold text-slate-800 focus:outline-none" />
            </label>
          </div>
        </div>

        <!-- Bead Size Spec (2.6mm vs 5mm) -->
        <div class="space-y-1.5">
          <label class="text-xs font-semibold text-slate-700">拼豆規格</label>
          <div class="grid grid-cols-2 gap-2">
            <button id="btnBead26" type="button"
              class="px-3 py-2 rounded-xl text-xs font-semibold border transition cursor-pointer bg-indigo-600 text-white border-indigo-600 shadow-sm">
              2.6mm 迷你豆
            </button>
            <button id="btnBead50" type="button"
              class="px-3 py-2 rounded-xl text-xs font-semibold border transition cursor-pointer bg-white text-slate-700 border-slate-200 hover:bg-slate-50">
              5.0mm 標準豆
            </button>
          </div>
        </div>

        <!-- Grid Resolution -->
        <div class="space-y-2">
          <div class="flex items-center justify-between">
            <label class="text-xs font-semibold text-slate-700">網格寬度顆數（解析度）</label>
            <span id="gridWidthVal" class="text-xs font-bold text-indigo-600">29 × 29 顆</span>
          </div>
          <div class="grid grid-cols-4 gap-1.5">
            <button type="button" data-grid="15" class="grid-preset-btn px-2 py-1.5 rounded-lg text-xs font-medium border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition cursor-pointer">15 顆</button>
            <button type="button" data-grid="29" class="grid-preset-btn px-2 py-1.5 rounded-lg text-xs font-medium border border-indigo-600 bg-indigo-50 text-indigo-700 transition cursor-pointer">29 顆</button>
            <button type="button" data-grid="52" class="grid-preset-btn px-2 py-1.5 rounded-lg text-xs font-medium border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition cursor-pointer">52 顆</button>
            <button id="btnGridMax" type="button" class="px-2 py-1.5 rounded-lg text-xs font-medium border border-emerald-200 bg-emerald-50 text-emerald-700 hover:bg-emerald-100 transition cursor-pointer">滿板</button>
          </div>
          <input id="gridWidthSlider" type="range" min="5" max="53" value="29" class="w-full h-1.5 bg-slate-200 rounded-lg cursor-pointer" />
          <!-- Custom Width x Height Bead Count -->
          <div class="flex flex-wrap items-center justify-between gap-2 bg-slate-50 rounded-xl px-2.5 py-2 border border-slate-200/80">
            <div class="flex items-center gap-1.5 text-xs">
              <span class="text-slate-600 font-medium">自訂顆數</span>
              <input id="customGridW" type="number" min="5" max="53" step="1" value="29" title="自訂寬度顆數"
                class="w-14 text-center font-semibold text-slate-800 bg-white border border-slate-200 rounded-lg py-1 focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              <span class="text-slate-400 font-bold">×</span>
              <input id="customGridH" type="number" min="5" max="53" step="1" value="29" title="自訂高度顆數"
                class="w-14 text-center font-semibold text-slate-800 bg-white border border-slate-200 rounded-lg py-1 focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              <span class="text-[11px] text-slate-500">顆</span>
            </div>
            <label class="inline-flex items-center gap-1.5 text-[11px] font-medium text-slate-600 cursor-pointer">
              <input id="toggleLockAspect" type="checkbox" checked class="w-3.5 h-3.5 rounded text-indigo-600" />
              <span>鎖定比例</span>
            </label>
          </div>
        </div>

        <!-- Difficulty Selector (Based on Total Bead Count) -->
        <div class="space-y-1.5">
          <div class="flex items-center justify-between">
            <label class="text-xs font-semibold text-slate-700">難易程度（依總豆數）</label>
            <span id="difficultyHint" class="text-[11px] font-semibold text-indigo-600">目前：中等 (0 顆)</span>
          </div>
          <div class="grid grid-cols-3 gap-1.5">
            <button type="button" data-diff="easy" class="diff-btn px-2 py-1.5 rounded-xl text-xs font-medium border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition cursor-pointer">
              簡單 <span class="block text-[10px] opacity-75">≤250 顆</span>
            </button>
            <button type="button" data-diff="medium" class="diff-btn px-2 py-1.5 rounded-xl text-xs font-medium border border-indigo-600 bg-indigo-600 text-white transition cursor-pointer">
              中等 <span class="block text-[10px] opacity-80">251-700 顆</span>
            </button>
            <button type="button" data-diff="hard" class="diff-btn px-2 py-1.5 rounded-xl text-xs font-medium border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition cursor-pointer">
              困難精細 <span class="block text-[10px] opacity-75">700+ 顆</span>
            </button>
          </div>
        </div>

        <!-- Photo Fidelity & Detail Enhancement Controls -->
        <div class="bg-indigo-50/60 rounded-xl p-3 border border-indigo-200/70 space-y-2.5">
          <div class="flex items-center justify-between gap-2">
            <span class="text-xs font-semibold text-indigo-950">真實圖片擬真強化</span>
            <div class="inline-flex rounded-lg bg-white p-0.5 border border-indigo-200">
              <button id="btnModePhoto" type="button"
                class="px-2 py-1 rounded-md text-[11px] font-semibold bg-indigo-600 text-white transition cursor-pointer">
                真實照片
              </button>
              <button id="btnModeCartoon" type="button"
                class="px-2 py-1 rounded-md text-[11px] font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer">
                插畫清晰
              </button>
            </div>
          </div>
          <div class="grid grid-cols-3 gap-2">
            <div>
              <div class="flex justify-between text-[10px] text-slate-600 mb-0.5">
                <span>光影混色</span>
                <span id="ditherVal" class="font-semibold text-indigo-600">45%</span>
              </div>
              <input id="ditherSlider" type="range" min="0" max="100" value="45" class="w-full h-1.5 bg-slate-200 rounded-lg cursor-pointer" />
            </div>
            <div>
              <div class="flex justify-between text-[10px] text-slate-600 mb-0.5">
                <span>對比清晰</span>
                <span id="contrastVal" class="font-semibold text-indigo-600">+12%</span>
              </div>
              <input id="contrastSlider" type="range" min="-20" max="50" value="12" class="w-full h-1.5 bg-slate-200 rounded-lg cursor-pointer" />
            </div>
            <div>
              <div class="flex justify-between text-[10px] text-slate-600 mb-0.5">
                <span>色彩鮮豔</span>
                <span id="saturationVal" class="font-semibold text-indigo-600">+10%</span>
              </div>
              <input id="saturationSlider" type="range" min="-20" max="50" value="10" class="w-full h-1.5 bg-slate-200 rounded-lg cursor-pointer" />
            </div>
          </div>
        </div>

        <!-- Pattern Scale & Position inside Grid -->
        <div class="bg-slate-50 rounded-xl p-3 border border-slate-200/80 space-y-2.5">
          <div class="flex items-center justify-between">
            <span class="text-xs font-semibold text-slate-700">圖案在網格內縮放與位移</span>
            <button id="btnResetTransform" type="button" class="text-[11px] text-indigo-600 hover:text-indigo-800 font-medium cursor-pointer">重設位置</button>
          </div>
          <div>
            <div class="flex justify-between text-[11px] text-slate-600 mb-0.5">
              <span>圖案縮放（改變細緻佔比）</span>
              <span id="patternZoomVal" class="font-semibold text-indigo-600">100%</span>
            </div>
            <input id="patternZoom" type="range" min="40" max="200" value="100" class="w-full h-1.5 bg-slate-200 rounded-lg cursor-pointer" />
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <div class="flex justify-between text-[11px] text-slate-600 mb-0.5">
                <span>水平位移</span>
                <span id="patternOffsetXVal" class="font-medium">0%</span>
              </div>
              <input id="patternOffsetX" type="range" min="-50" max="50" value="0" class="w-full h-1.5 bg-slate-200 rounded-lg cursor-pointer" />
            </div>
            <div>
              <div class="flex justify-between text-[11px] text-slate-600 mb-0.5">
                <span>垂直位移</span>
                <span id="patternOffsetYVal" class="font-medium">0%</span>
              </div>
              <input id="patternOffsetY" type="range" min="-50" max="50" value="0" class="w-full h-1.5 bg-slate-200 rounded-lg cursor-pointer" />
            </div>
          </div>
        </div>
      </div>

      <!-- STEP 3: Live Preview, Manual Fine-Tuning & Add to A4 -->
      <div class="kuro-card bg-white rounded-2xl border border-slate-200 shadow-sm p-4 space-y-3">
        <div class="flex items-center justify-between flex-wrap gap-2">
          <div class="flex items-center gap-2.5">
            <span class="cat-step-badge"><span>3</span></span>
            <h2 class="text-sm font-bold text-[#231F1D]">即時轉換預覽與手動微調</h2>
          </div>
          <!-- View Tabs -->
          <div class="inline-flex rounded-xl bg-[#EFE4E3] p-0.5 border border-[#DFCDCB]">
            <button id="tabBeadPreview" type="button"
              class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-white text-indigo-600 shadow-sm transition cursor-pointer">
              拼豆預覽
            </button>
            <button id="tabSourcePreview" type="button"
              class="px-2.5 py-1 rounded-lg text-xs font-semibold text-slate-500 hover:text-slate-700 transition cursor-pointer">
              去背原圖
            </button>
          </div>
        </div>

        <!-- Preview Canvas Container -->
        <div id="previewCanvasBox" class="relative w-full h-[360px] mx-auto rounded-xl border border-slate-200 overflow-hidden checker-bg flex items-center justify-center select-none transition-all">
          <canvas id="beadPreviewCanvas" class="w-full h-full block cursor-crosshair touch-none"></canvas>
          <canvas id="sourcePreviewCanvas" class="w-full h-full block hidden cursor-crosshair touch-none"></canvas>

          <!-- Floating Zoom Controls (for Bead Preview) -->
          <div id="previewZoomControls" class="absolute bottom-2.5 right-2.5 flex items-center gap-1 bg-white/95 backdrop-blur-sm border border-slate-200 rounded-xl px-1.5 py-1 shadow-sm">
            <button id="btnPreviewZoomOut" type="button" title="縮小"
              class="w-6 h-6 rounded-lg hover:bg-slate-100 text-slate-700 font-bold text-xs flex items-center justify-center cursor-pointer">−</button>
            <span id="previewZoomLabel" class="text-[11px] font-semibold text-slate-700 min-w-[38px] text-center">100%</span>
            <button id="btnPreviewZoomIn" type="button" title="放大"
              class="w-6 h-6 rounded-lg hover:bg-slate-100 text-slate-700 font-bold text-xs flex items-center justify-center cursor-pointer">+</button>
            <div class="w-px h-3.5 bg-slate-200 mx-0.5"></div>
            <button id="btnPreviewZoomReset" type="button"
              class="px-1.5 h-6 rounded-lg hover:bg-slate-100 text-slate-600 text-[11px] font-medium cursor-pointer">復位</button>
            <button id="btnToggleExpandPreview" type="button"
              class="px-1.5 h-6 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-[11px] font-medium cursor-pointer">大視窗</button>
          </div>
        </div>

        <!-- Stats & Pegboard Frame Toggle -->
        <div class="flex flex-wrap items-center justify-between gap-2 bg-slate-50 rounded-xl px-3 py-2 border border-slate-200/80 text-xs">
          <div class="flex flex-wrap items-center gap-x-3 gap-y-1 text-slate-600">
            <span>網格：<strong id="statGridDim" class="text-slate-900">29×29</strong></span>
            <span>成品：<strong id="statPhysicalDim" class="text-indigo-700">7.5×7.5 cm</strong></span>
            <span>豆數：<strong id="statTotalBeads" class="text-slate-900">0 顆</strong></span>
          </div>
          <label class="inline-flex items-center gap-1.5 text-[11px] font-medium text-slate-600 cursor-pointer">
            <input id="toggleBoardFrame" type="checkbox" checked class="w-3.5 h-3.5 rounded text-indigo-600" />
            <span>顯示豆板框</span>
          </label>
        </div>

        <!-- Manual Fine-Tuning Toolbar with Popover Cat-Paw Palette & Replace Panel -->
        <div id="beadEditToolbarWrap" class="relative">
          <div class="flex flex-wrap items-center justify-between gap-1.5 bg-slate-50 rounded-xl p-2 border border-slate-200/80">
            <div class="flex flex-wrap items-center gap-1">
              <!-- Brush -->
              <button id="btnToolBrush" type="button"
                class="tool-btn inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-indigo-600 text-white shadow-sm transition cursor-pointer">
                <span>畫筆</span>
              </button>
              <!-- Current Color Paw Indicator (Opens Compact Palette) -->
              <button id="btnCurrentColorTrigger" type="button" title="點擊開啟拼豆色盤"
                class="inline-flex items-center gap-1 px-2 py-1 rounded-lg bg-white border border-slate-200 hover:border-indigo-400 transition cursor-pointer">
                <span id="currentColorPaw" class="w-4 h-4 inline-flex items-center justify-center"></span>
                <span id="currentColorCode" class="text-[11px] font-bold text-slate-700">P03</span>
              </button>
              <!-- Eraser -->
              <button id="btnToolEraser" type="button"
                class="tool-btn inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 transition cursor-pointer">
                <span>橡皮擦</span>
              </button>
              <!-- Eyedropper -->
              <button id="btnToolEyedropper" type="button"
                class="tool-btn inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 transition cursor-pointer">
                <span>吸管</span>
              </button>
              <!-- Global Color Replace -->
              <button id="btnToolReplace" type="button"
                class="tool-btn inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 transition cursor-pointer">
                <span>換色</span>
              </button>
              <!-- Pan -->
              <button id="btnToolPan" type="button"
                class="tool-btn inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 transition cursor-pointer">
                <span>移動</span>
              </button>
            </div>
            <button id="btnUndoEdit" type="button" disabled
              class="px-2.5 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-600 border border-slate-200 hover:bg-slate-100 disabled:opacity-40 disabled:cursor-not-allowed transition cursor-pointer">
              復原
            </button>
          </div>

          <!-- Compact Popover Brush Palette (Cat Paw Swatches) -->
          <div id="palettePopover"
            class="hidden absolute left-0 bottom-full mb-2 z-30 w-[312px] bg-white rounded-2xl border border-slate-200 shadow-xl p-2.5 space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-[11px] font-bold text-slate-700">72 色寫實拼豆色庫</span>
              <span id="paletteHoverLabel" class="text-[11px] text-indigo-600 font-medium">P03 甜心粉</span>
            </div>
            <div id="paletteGrid" class="grid grid-cols-12 gap-1"></div>
          </div>

          <!-- Compact Popover One-Click Color Replace Panel -->
          <div id="replacePopover"
            class="hidden absolute left-0 bottom-full mb-2 z-30 w-[312px] bg-white rounded-2xl border border-slate-200 shadow-xl p-3 space-y-2.5">
            <div class="flex items-center justify-between">
              <span class="text-xs font-bold text-slate-800">一鍵轉換指定顏色</span>
              <button id="btnCloseReplace" type="button" class="text-xs text-slate-400 hover:text-slate-700 cursor-pointer">✕</button>
            </div>
            <div class="space-y-1">
              <div class="text-[11px] font-medium text-slate-500">1. 選擇圖紙中要替換的顏色：</div>
              <div id="replaceSourceList" class="flex flex-wrap gap-1 max-h-24 overflow-y-auto p-1 bg-slate-50 rounded-xl border border-slate-200"></div>
            </div>
            <div class="space-y-1">
              <div class="flex items-center justify-between text-[11px] text-slate-500">
                <span>2. 選擇目標顏色：</span>
                <span id="replaceTargetLabel" class="font-semibold text-indigo-600">P03 甜心粉</span>
              </div>
              <div id="replaceTargetGrid" class="grid grid-cols-12 gap-1"></div>
            </div>
            <button id="btnApplyColorReplace" type="button"
              class="w-full py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition shadow-sm cursor-pointer">
              一鍵轉換顏色
            </button>
            <div id="colorMapStatusRow" class="hidden items-center justify-between gap-2 bg-indigo-50/80 border border-indigo-200/80 rounded-lg px-2 py-1 text-[10px]">
              <span id="colorMapStatusText" class="text-indigo-700 font-medium">已保留 0 項換色規則（縮放不遺失）</span>
              <button id="btnResetColorMap" type="button" class="text-rose-600 hover:text-rose-800 font-semibold cursor-pointer whitespace-nowrap">重設規則</button>
            </div>
            <p class="text-[10px] text-slate-400">提示：直接點擊圖上豆珠可將全圖同色換成目前畫筆色；按住 <strong>Shift</strong> 點擊可單獨更換一粒。</p>
          </div>
        </div>

        <!-- Manual Background Removal Toolbar (Shown on "去背原圖" Tab) -->
        <div id="bgEditToolbarWrap" class="hidden bg-slate-50 rounded-xl p-2.5 border border-slate-200/80 space-y-2">
          <div class="flex flex-wrap items-center justify-between gap-1.5">
            <div class="flex flex-wrap items-center gap-1">
              <button id="btnBgToolPick" type="button"
                class="px-2.5 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 transition cursor-pointer">
                取色去背
              </button>
              <button id="btnBgToolErase" type="button"
                class="px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-indigo-600 text-white shadow-sm transition cursor-pointer">
                去背橡皮擦
              </button>
              <button id="btnBgToolRestore" type="button"
                class="px-2.5 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 transition cursor-pointer">
                還原筆刷
              </button>
              <button id="btnBgToolPan" type="button"
                class="px-2.5 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 transition cursor-pointer">
                移動
              </button>
            </div>
            <button id="btnResetManualBg" type="button"
              class="px-2.5 py-1.5 rounded-lg text-xs font-medium bg-white text-rose-600 border border-rose-200 hover:bg-rose-50 transition cursor-pointer">
              重設手動修改
            </button>
          </div>
          <div id="bgBrushSizeRow" class="flex items-center gap-2.5 text-[11px] text-slate-600">
            <span class="font-medium whitespace-nowrap">筆刷大小</span>
            <input id="bgBrushSize" type="range" min="4" max="60" value="18" class="flex-1 h-1.5 bg-slate-200 rounded-lg cursor-pointer" />
            <span id="bgBrushSizeVal" class="font-semibold text-indigo-600 min-w-[34px] text-right">18px</span>
          </div>
        </div>

        <!-- Add to A4 Sheet Button -->
        <div class="flex gap-2 pt-1">
          <input id="patternNameInput" type="text" value="柴犬拼豆" placeholder="輸入圖案名稱"
            class="flex-1 min-w-0 px-3 py-2 rounded-xl border border-[#DFCDCB] bg-[#FFFDFC] text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-[#AA7E7E]" />
          <button id="btnAddToA4" type="button"
            class="inline-flex items-center justify-center gap-1.5 px-4 py-2 rounded-xl bg-[#AA7E7E] hover:bg-[#966A6A] text-[#FFFDFC] text-xs sm:text-sm font-bold shadow-sm transition cursor-pointer whitespace-nowrap">
            <span>🐾 加入 A4 畫布</span>
          </button>
        </div>
      </div>
    </section>

    <!-- RIGHT COLUMN: Real-Scale A4 Sheet Composer (210mm x 297mm) -->
    <section class="lg:col-span-7 xl:col-span-7 kuro-card bg-white rounded-2xl border border-slate-200 shadow-sm p-4 flex flex-col gap-3">
      <!-- A4 Composer Header & Global Actions -->
      <div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-[#EBDDDC]">
        <div>
          <h2 class="text-sm sm:text-base font-bold text-[#231F1D] flex items-center gap-2">
            <span>A4 多圖排版畫布</span>
            <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#F3E9E8] text-[#7A4E4E] border border-[#DFCDCB]">210 × 297 mm</span>
          </h2>
          <p class="text-[11px] text-[#7D6362]">可加入多張圖案自由拖拉排版，含 5×5 輔助格線與 5cm 實體校準比例尺</p>
        </div>
        <div class="flex flex-wrap items-center gap-1.5">
          <button id="btnTrimAllA4" type="button"
            class="px-2.5 py-1.5 rounded-xl bg-[#F3E9E8] hover:bg-[#E8D8D7] text-[#5B4140] border border-[#DFCDCB] text-xs font-semibold transition cursor-pointer">
            一鍵截空白
          </button>
          <button id="btnAutoArrangeA4" type="button"
            class="px-2.5 py-1.5 rounded-xl bg-[#AA7E7E] hover:bg-[#966A6A] text-[#FFFDFC] border border-[#AA7E7E] text-xs font-semibold transition cursor-pointer">
            一鍵整理
          </button>
          <button id="btnClearA4" type="button"
            class="px-2.5 py-1.5 rounded-xl bg-[#FAF0F1] hover:bg-[#F2DFE1] text-[#9E4555] border border-[#E8C8CE] text-xs font-semibold transition cursor-pointer">
            清空畫布
          </button>
        </div>
      </div>

      <!-- Selected Item Inspector Bar -->
      <div id="a4InspectorBar" class="hidden flex-wrap items-center justify-between gap-2 bg-indigo-50/70 border border-indigo-200/80 rounded-xl px-3 py-2 text-xs">
        <div class="flex flex-wrap items-center gap-2">
          <span id="selectedItemTitle" class="font-bold text-indigo-900">圖案 (7.5×7.5cm)</span>
          <!-- 1:1 vs Enlarged Mode -->
          <div class="inline-flex rounded-lg bg-white p-0.5 border border-indigo-200">
            <button id="btnMode1to1" type="button"
              class="px-2 py-1 rounded-md text-[11px] font-semibold bg-indigo-600 text-white transition cursor-pointer">
              1:1 實際大小
            </button>
            <button id="btnModeEnlarge" type="button"
              class="px-2 py-1 rounded-md text-[11px] font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer">
              放大檢視
            </button>
          </div>
          <!-- Enlarge Scale & Color Codes -->
          <div id="enlargeScaleBox" class="hidden items-center gap-2">
            <input id="itemScaleSlider" type="range" min="120" max="300" step="10" value="160" class="w-20 h-1.5 cursor-pointer" />
            <span id="itemScaleVal" class="text-[11px] font-bold text-indigo-700 min-w-[30px]">1.6×</span>
            <label class="inline-flex items-center gap-1 text-[11px] text-slate-700 cursor-pointer">
              <input id="toggleShowCodes" type="checkbox" checked class="w-3.5 h-3.5 rounded text-indigo-600" />
              <span>顯示色號</span>
            </label>
          </div>
          <!-- Trim Empty Cells Toggle -->
          <label class="inline-flex items-center gap-1 text-[11px] font-medium text-slate-700 bg-white px-2 py-1 rounded-lg border border-slate-200 cursor-pointer">
            <input id="toggleTrimEmpty" type="checkbox" class="w-3.5 h-3.5 rounded text-emerald-600" />
            <span>截去空白格</span>
          </label>
        </div>

        <div class="flex items-center gap-1.5">
          <button id="btnDuplicateItem" type="button"
            class="px-2.5 py-1 rounded-lg bg-white hover:bg-slate-100 text-slate-700 border border-slate-200 text-[11px] font-semibold cursor-pointer">
            複製
          </button>
          <button id="btnDeleteItem" type="button"
            class="px-2.5 py-1 rounded-lg bg-rose-600 hover:bg-rose-700 text-white text-[11px] font-semibold cursor-pointer">
            刪除
          </button>
        </div>
      </div>

      <!-- Empty State Hint -->
      <div id="a4EmptyHint" class="text-center py-2.5 text-xs text-[#7D6362] bg-[#F7EFEF] rounded-xl border border-dashed border-[#C09D9B]">
        🐾 點擊左側「加入 A4 畫布」，可連續放進多張不同拼豆圖案並自由拖拉排版。
      </div>

      <!-- True Aspect Ratio A4 Canvas Wrapper (210 / 297) -->
      <div class="w-full bg-[#AA7E7E] rounded-2xl p-3 sm:p-5 flex justify-center items-start overflow-hidden border border-[#966A6A]">
        <div id="a4CanvasWrapper" class="relative w-full max-w-[680px] aspect-[210/297] bg-white shadow-lg rounded-sm overflow-hidden">
          <canvas id="a4Canvas" class="w-full h-full block touch-none cursor-grab active:cursor-grabbing"></canvas>
        </div>
      </div>
    </section>
  </main>

  <!-- Image Cropper Modal -->
  <div id="cropModal" class="hidden fixed inset-0 z-50 bg-slate-900/65 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-2xl border border-slate-200 shadow-2xl w-full max-w-2xl flex flex-col overflow-hidden max-h-[92vh]">
      <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between">
        <div>
          <h3 class="text-sm sm:text-base font-bold text-slate-900">剪裁圖片</h3>
          <p class="text-[11px] text-slate-500">拖拉四角縮放選取框，或拖曳框內移動剪裁範圍</p>
        </div>
        <span id="cropDimBadge" class="text-[11px] font-semibold px-2.5 py-1 rounded-full bg-indigo-50 text-indigo-700">400 × 400 px</span>
      </div>

      <!-- Aspect Ratio Presets -->
      <div class="px-4 py-2.5 bg-slate-50 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2">
        <div class="flex flex-wrap items-center gap-1.5">
          <span class="text-[11px] font-semibold text-slate-500 mr-1">比例：</span>
          <button type="button" data-crop-aspect="free" class="crop-aspect-btn px-2.5 py-1 rounded-lg text-xs font-semibold border border-indigo-600 bg-indigo-600 text-white transition cursor-pointer">自由</button>
          <button type="button" data-crop-aspect="1" class="crop-aspect-btn px-2.5 py-1 rounded-lg text-xs font-medium border border-slate-200 bg-white text-slate-700 hover:bg-slate-100 transition cursor-pointer">1:1 正方形</button>
          <button type="button" data-crop-aspect="1.3333" class="crop-aspect-btn px-2.5 py-1 rounded-lg text-xs font-medium border border-slate-200 bg-white text-slate-700 hover:bg-slate-100 transition cursor-pointer">4:3</button>
          <button type="button" data-crop-aspect="0.75" class="crop-aspect-btn px-2.5 py-1 rounded-lg text-xs font-medium border border-slate-200 bg-white text-slate-700 hover:bg-slate-100 transition cursor-pointer">3:4</button>
        </div>
        <button id="btnCropReset" type="button" class="text-xs font-medium text-indigo-600 hover:text-indigo-800 cursor-pointer">重設全圖</button>
      </div>

      <!-- Cropper Canvas Stage -->
      <div id="cropStage" class="relative w-full h-[320px] sm:h-[400px] checker-bg flex items-center justify-center overflow-hidden select-none">
        <canvas id="cropCanvas" class="w-full h-full block touch-none"></canvas>
      </div>

      <!-- Modal Footer Actions -->
      <div class="px-4 py-3 border-t border-slate-100 bg-white flex flex-wrap items-center justify-end gap-2">
        <button id="btnCropUseOriginal" type="button"
          class="px-3.5 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs sm:text-sm font-medium transition cursor-pointer">
          使用原圖
        </button>
        <button id="btnCropApply" type="button"
          class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-semibold shadow-sm transition cursor-pointer">
          套用剪裁並轉換
        </button>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 pointer-events-none opacity-0 translate-y-2 transition-all duration-200">
    <div id="toastInner" class="bg-[#231F1D] text-[#FFFDF9] border border-[#F7C948]/50 text-xs sm:text-sm font-medium px-4 py-2.5 rounded-xl shadow-lg flex items-center gap-2">
      <span class="text-[#F7C948]">🐾</span>
      <span id="toastText"></span>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. CONSTANTS & 72-COLOR REALISTIC BEAD PALETTE (WITH CIELAB METRICS)
    // =========================================================================
    const A4_W_MM = 210;
    const A4_H_MM = 297;
    const A4_MARGIN_MM = 12;
    const CALIBRATION_RESERVE_MM = 20;

    function hexToRgb(hex) {
      const clean = hex.replace('#', '');
      return {
        r: parseInt(clean.slice(0, 2), 16),
        g: parseInt(clean.slice(2, 4), 16),
        b: parseInt(clean.slice(4, 6), 16)
      };
    }

    function rgbToLab(r, g, b) {
      let sr = r / 255;
      let sg = g / 255;
      let sb = b / 255;

      sr = sr > 0.04045 ? Math.pow((sr + 0.055) / 1.055, 2.4) : sr / 12.92;
      sg = sg > 0.04045 ? Math.pow((sg + 0.055) / 1.055, 2.4) : sg / 12.92;
      sb = sb > 0.04045 ? Math.pow((sb + 0.055) / 1.055, 2.4) : sb / 12.92;

      const x = (sr * 0.4124564 + sg * 0.3575761 + sb * 0.1804375) / 0.95047;
      const y = (sr * 0.2126729 + sg * 0.7151522 + sb * 0.0721750) / 1.00000;
      const z = (sr * 0.0193339 + sg * 0.1191920 + sb * 0.9503041) / 1.08883;

      const f = (t) => (t > 0.008856 ? Math.cbrt(t) : (7.787 * t) + 16 / 116);
      const fx = f(x), fy = f(y), fz = f(z);

      return {
        L: (116 * fy) - 16,
        a: 500 * (fx - fy),
        b: 200 * (fy - fz)
      };
    }

    const RAW_BEAD_PALETTE = [
      // Whites, Grays & Blacks (10)
      ['W01', '純白', '#FFFFFF'], ['W02', '奶白', '#F8F4EC'], ['G01', '極淺灰', '#E5E7EB'],
      ['G02', '淺暖灰', '#D6D3CD'], ['G03', '淺冷灰', '#CBD5E1'], ['G04', '中灰', '#9CA3AF'],
      ['G05', '深灰', '#6B7280'], ['G06', '炭灰', '#374151'], ['K01', '黑炭', '#1F2937'],
      ['K02', '純黑', '#111111'],
      // Pinks & Roses (12)
      ['P01', '淡櫻粉', '#FFE4EC'], ['P02', '淺粉紅', '#FFC2D6'], ['P03', '甜心粉', '#FF99BC'],
      ['P04', '蜜桃粉', '#FFA6B8'], ['P05', '芭比粉', '#F472B6'], ['P06', '亮桃紅', '#EC4899'],
      ['P07', '玫瑰粉', '#E86A92'], ['P08', '乾燥玫瑰', '#C87D87'], ['P09', '莓果粉', '#DB2777'],
      ['P10', '洋紅', '#BE185D'], ['P11', '草莓紅', '#F43F5E'], ['P12', '珊瑚粉', '#FB7185'],
      // Reds & Oranges (10)
      ['R01', '正紅', '#EF4444'], ['R02', '深紅', '#DC2626'], ['R03', '酒紅', '#881337'],
      ['R04', '磚紅', '#B4533C'], ['O01', '淺橘', '#FDBA74'], ['O02', '亮橘', '#FB923C'],
      ['O03', '鮮橙', '#F97316'], ['O04', '焦糖橘', '#EA580C'], ['O05', '南瓜橘', '#D97706'],
      ['O06', '鮭魚橘', '#F88379'],
      // Skin Tones & Browns (12)
      ['S01', '淺米膚', '#FDE8D7'], ['S02', '白皙膚', '#FAD4B8'], ['S03', '自然膚', '#F1BA92'],
      ['S04', '小麥膚', '#D99B6C'], ['S05', '焦糖膚', '#C68642'], ['B01', '燕麥棕', '#D2B48C'],
      ['B02', '奶茶棕', '#C19A6B'], ['B03', '淺棕', '#A67B5B'], ['B04', '栗子棕', '#8B5A2B'],
      ['B05', '咖啡棕', '#6F4E37'], ['B06', '深可可', '#4A2E1B'], ['B07', '柴犬金棕', '#D9822B'],
      // Yellows (6)
      ['Y01', '奶油黃', '#FEF3C7'], ['Y02', '淺檸檬黃', '#FDE68A'], ['Y03', '亮黃', '#FACC15'],
      ['Y04', '金黃', '#EAB308'], ['Y05', '芥末黃', '#CA8A04'], ['Y06', '向日葵黃', '#F59E0B'],
      // Greens (9)
      ['N01', '薄荷綠', '#D1FAE5'], ['N02', '淺草綠', '#A7F3D0'], ['N03', '蘋果綠', '#86EFAC'],
      ['N04', '嫩綠', '#4ADE80'], ['N05', '鮮綠', '#22C55E'], ['N06', '森林綠', '#15803D'],
      ['N07', '灰豆綠', '#84A98C'], ['N08', '橄欖綠', '#6B8E23'], ['N09', '湖水綠', '#14B8A6'],
      // Blues (8)
      ['U01', '冰晶藍', '#E0F2FE'], ['U02', '粉天藍', '#93C5FD'], ['U03', '霧霾藍', '#7DA1C4'],
      ['U04', '天藍', '#38BDF8'], ['U05', '寶藍', '#3B82F6'], ['U06', '鈷藍', '#2563EB'],
      ['U07', '海軍藍', '#1E3A8A'], ['U08', '青綠藍', '#0284C7'],
      // Purples (5)
      ['V01', '淡薰衣草', '#EDE9FE'], ['V02', '粉紫', '#D8B4FE'], ['V03', '亮紫', '#A855F7'],
      ['V04', '葡萄紫', '#7E22CE'], ['V05', '深靛紫', '#4C1D95']
    ];

    const BEAD_PALETTE = RAW_BEAD_PALETTE.map(([code, name, hex]) => {
      const { r, g, b } = hexToRgb(hex);
      const lab = rgbToLab(r, g, b);
      return { code, name, hex, r, g, b, lab };
    });

    const PALETTE_BY_CODE = Object.fromEntries(BEAD_PALETTE.map((c) => [c.code, c]));

    /**
     * Perceptual CIELAB nearest-color matcher with hue-preservation weighting
     * so pinks, skin tones, and grays stay distinct and accurate.
     */
    function findNearestBeadColor(r, g, b) {
      const target = rgbToLab(r, g, b);
      const targetChroma = Math.hypot(target.a, target.b);
      let best = BEAD_PALETTE[0];
      let bestDist = Infinity;

      for (let i = 0; i < BEAD_PALETTE.length; i++) {
        const c = BEAD_PALETTE[i];
        const dL = target.L - c.lab.L;
        const da = target.a - c.lab.a;
        const db = target.b - c.lab.b;

        // Slightly emphasize chromatic axes (a, b) when source has noticeable color saturation
        const chromaWeight = targetChroma > 12 ? 1.32 : 1.0;
        const dE = dL * dL + (da * da + db * db) * chromaWeight;

        if (dE < bestDist) {
          bestDist = dE;
          best = c;
        }
      }
      return best;
    }

    // =========================================================================
    // 2. APPLICATION STATE & DOM REFERENCES
    // =========================================================================
    const state = {
      rawSourceImage: null,
      sourceImage: null,
      preIllustSourceImage: null,
      bgRemovedCanvas: null,
      currentPattern: null,
      activeTab: 'bead',
      editTool: 'brush',
      selectedBeadColor: PALETTE_BY_CODE['P03'] || BEAD_PALETTE[0],
      replaceSourceCode: null,
      replaceTargetColor: PALETTE_BY_CODE['P03'] || BEAD_PALETTE[0],
      colorMap: {},
      undoStack: [],
      isPainting: false,
      strokeChanged: false,
      strokeSingleReplace: false,
      strokeSnapshot: null,
      isPanningPreview: false,
      panStart: null,
      illustration: {
        style: 'chibi',
        loading: false,
        applied: false
      },
      crop: {
        open: false,
        isNewUpload: false,
        pendingName: null,
        aspect: null,
        rect: { x: 0, y: 0, w: 0, h: 0 },
        view: null,
        dragMode: null,
        startPt: null,
        startRect: null
      },
      bgRemove: {
        enabled: true,
        mode: 'flood',
        tolerance: 32,
        customColor: null,
        detectedColor: { r: 255, g: 255, b: 255 },
        tool: 'erase',
        brushSize: 18,
        isDrawing: false,
        lastImgPt: null,
        hoverCanvasPt: null,
        manualMask: null,
        autoAlpha: null,
        origImageData: null,
        workW: 0,
        workH: 0
      },
      params: {
        boardWidthCm: 14,
        boardHeightCm: 14,
        beadSizeMm: 2.6,
        gridWidth: 29,
        gridHeight: 29,
        lockGridAspect: true,
        zoom: 100,
        offsetX: 0,
        offsetY: 0,
        showBoardFrame: true,
        renderMode: 'photo',
        dither: 45,
        contrast: 12,
        saturation: 10
      },
      previewView: {
        zoom: 1,
        panX: 0,
        panY: 0,
        expanded: false,
        layout: null
      },
      sourceView: {
        zoom: 1,
        panX: 0,
        panY: 0,
        isPanning: false,
        panStart: null
      },
      a4: {
        items: [],
        selectedId: null,
        nextId: 1,
        draggingId: null,
        dragOffsetMm: { x: 0, y: 0 }
      }
    };

    const $ = (id) => document.getElementById(id);
    const dom = {
      btnExportPNG: $('btnExportPNG'),
      btnExportPDF: $('btnExportPDF'),
      btnCropImage: $('btnCropImage'),
      btnSampleShiba: $('btnSampleShiba'),
      btnSampleHeart: $('btnSampleHeart'),
      dropZone: $('dropZone'),
      fileInput: $('fileInput'),
      illustStyleBtns: document.querySelectorAll('.illust-style-btn'),
      btnRevertIllustration: $('btnRevertIllustration'),
      btnConvertToIllustration: $('btnConvertToIllustration'),
      illustSpinner: $('illustSpinner'),
      btnIllustLabel: $('btnIllustLabel'),
      toggleBgRemove: $('toggleBgRemove'),
      bgColorSwatch: $('bgColorSwatch'),
      btnResetBgColor: $('btnResetBgColor'),
      bgControlsPanel: $('bgControlsPanel'),
      btnBgModeFlood: $('btnBgModeFlood'),
      btnBgModeGlobal: $('btnBgModeGlobal'),
      bgTolerance: $('bgTolerance'),
      bgToleranceVal: $('bgToleranceVal'),
      btnOpenManualBg: $('btnOpenManualBg'),
      boardCapacityBadge: $('boardCapacityBadge'),
      boardPresetBtns: document.querySelectorAll('.board-preset-btn'),
      boardWidthInput: $('boardWidthInput'),
      boardHeightInput: $('boardHeightInput'),
      btnBead26: $('btnBead26'),
      btnBead50: $('btnBead50'),
      gridWidthVal: $('gridWidthVal'),
      gridPresetBtns: document.querySelectorAll('.grid-preset-btn'),
      btnGridMax: $('btnGridMax'),
      gridWidthSlider: $('gridWidthSlider'),
      customGridW: $('customGridW'),
      customGridH: $('customGridH'),
      toggleLockAspect: $('toggleLockAspect'),
      difficultyHint: $('difficultyHint'),
      diffBtns: document.querySelectorAll('.diff-btn'),
      btnModePhoto: $('btnModePhoto'),
      btnModeCartoon: $('btnModeCartoon'),
      ditherSlider: $('ditherSlider'),
      ditherVal: $('ditherVal'),
      contrastSlider: $('contrastSlider'),
      contrastVal: $('contrastVal'),
      saturationSlider: $('saturationSlider'),
      saturationVal: $('saturationVal'),
      btnResetTransform: $('btnResetTransform'),
      patternZoom: $('patternZoom'),
      patternZoomVal: $('patternZoomVal'),
      patternOffsetX: $('patternOffsetX'),
      patternOffsetXVal: $('patternOffsetXVal'),
      patternOffsetY: $('patternOffsetY'),
      patternOffsetYVal: $('patternOffsetYVal'),
      tabBeadPreview: $('tabBeadPreview'),
      tabSourcePreview: $('tabSourcePreview'),
      previewCanvasBox: $('previewCanvasBox'),
      beadPreviewCanvas: $('beadPreviewCanvas'),
      sourcePreviewCanvas: $('sourcePreviewCanvas'),
      previewZoomControls: $('previewZoomControls'),
      btnPreviewZoomOut: $('btnPreviewZoomOut'),
      previewZoomLabel: $('previewZoomLabel'),
      btnPreviewZoomIn: $('btnPreviewZoomIn'),
      btnPreviewZoomReset: $('btnPreviewZoomReset'),
      btnToggleExpandPreview: $('btnToggleExpandPreview'),
      statGridDim: $('statGridDim'),
      statPhysicalDim: $('statPhysicalDim'),
      statTotalBeads: $('statTotalBeads'),
      toggleBoardFrame: $('toggleBoardFrame'),
      beadEditToolbarWrap: $('beadEditToolbarWrap'),
      btnToolBrush: $('btnToolBrush'),
      btnCurrentColorTrigger: $('btnCurrentColorTrigger'),
      currentColorPaw: $('currentColorPaw'),
      currentColorCode: $('currentColorCode'),
      btnToolEraser: $('btnToolEraser'),
      btnToolEyedropper: $('btnToolEyedropper'),
      btnToolReplace: $('btnToolReplace'),
      btnToolPan: $('btnToolPan'),
      btnUndoEdit: $('btnUndoEdit'),
      palettePopover: $('palettePopover'),
      paletteHoverLabel: $('paletteHoverLabel'),
      paletteGrid: $('paletteGrid'),
      replacePopover: $('replacePopover'),
      btnCloseReplace: $('btnCloseReplace'),
      replaceSourceList: $('replaceSourceList'),
      replaceTargetLabel: $('replaceTargetLabel'),
      replaceTargetGrid: $('replaceTargetGrid'),
      btnApplyColorReplace: $('btnApplyColorReplace'),
      colorMapStatusRow: $('colorMapStatusRow'),
      colorMapStatusText: $('colorMapStatusText'),
      btnResetColorMap: $('btnResetColorMap'),
      bgEditToolbarWrap: $('bgEditToolbarWrap'),
      btnBgToolPick: $('btnBgToolPick'),
      btnBgToolErase: $('btnBgToolErase'),
      btnBgToolRestore: $('btnBgToolRestore'),
      btnBgToolPan: $('btnBgToolPan'),
      btnResetManualBg: $('btnResetManualBg'),
      bgBrushSizeRow: $('bgBrushSizeRow'),
      bgBrushSize: $('bgBrushSize'),
      bgBrushSizeVal: $('bgBrushSizeVal'),
      patternNameInput: $('patternNameInput'),
      btnAddToA4: $('btnAddToA4'),
      btnTrimAllA4: $('btnTrimAllA4'),
      btnAutoArrangeA4: $('btnAutoArrangeA4'),
      btnClearA4: $('btnClearA4'),
      a4InspectorBar: $('a4InspectorBar'),
      selectedItemTitle: $('selectedItemTitle'),
      btnMode1to1: $('btnMode1to1'),
      btnModeEnlarge: $('btnModeEnlarge'),
      enlargeScaleBox: $('enlargeScaleBox'),
      itemScaleSlider: $('itemScaleSlider'),
      itemScaleVal: $('itemScaleVal'),
      toggleShowCodes: $('toggleShowCodes'),
      toggleTrimEmpty: $('toggleTrimEmpty'),
      btnDuplicateItem: $('btnDuplicateItem'),
      btnDeleteItem: $('btnDeleteItem'),
      a4EmptyHint: $('a4EmptyHint'),
      a4CanvasWrapper: $('a4CanvasWrapper'),
      a4Canvas: $('a4Canvas'),
      cropModal: $('cropModal'),
      cropDimBadge: $('cropDimBadge'),
      cropAspectBtns: document.querySelectorAll('.crop-aspect-btn'),
      btnCropReset: $('btnCropReset'),
      cropStage: $('cropStage'),
      cropCanvas: $('cropCanvas'),
      btnCropUseOriginal: $('btnCropUseOriginal'),
      btnCropApply: $('btnCropApply'),
      toast: $('toast'),
      toastInner: $('toastInner'),
      toastText: $('toastText')
    };

    // =========================================================================
    // 3. UTILITY HELPERS & BUILT-IN SAMPLE GENERATORS
    // =========================================================================
    let toastTimer = null;
    function showToast(message) {
      if (!dom.toast || !dom.toastText) return;
      dom.toastText.textContent = message;
      dom.toast.classList.remove('opacity-0', 'translate-y-2');
      dom.toast.classList.add('opacity-100', 'translate-y-0');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        dom.toast.classList.add('opacity-0', 'translate-y-2');
        dom.toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2800);
    }

    function createCatPawSvg(fillHex, size = 18) {
      return `<svg width="${size}" height="${size}" viewBox="0 0 24 24" aria-hidden="true">
        <g fill="${fillHex}" stroke="rgba(15,23,42,0.35)" stroke-width="1.2">
          <ellipse cx="6.2" cy="9.2" rx="2.1" ry="2.7" transform="rotate(-18 6.2 9.2)"/>
          <ellipse cx="10.1" cy="6.2" rx="2.1" ry="2.8" transform="rotate(-6 10.1 6.2)"/>
          <ellipse cx="14.1" cy="6.2" rx="2.1" ry="2.8" transform="rotate(6 14.1 6.2)"/>
          <ellipse cx="17.9" cy="9.2" rx="2.1" ry="2.7" transform="rotate(18 17.9 9.2)"/>
          <path d="M12 11.2c-3.1 0-5.4 2.3-5.4 4.9 0 1.8 1.3 2.9 2.9 2.9 1.1 0 1.8-.4 2.5-.4s1.4.4 2.5.4c1.6 0 2.9-1.1 2.9-2.9 0-2.6-2.3-4.9-5.4-4.9z"/>
        </g>
      </svg>`;
    }

    function cloneGrid(grid) {
      return grid.map((row) => row.slice());
    }

    function countBeadsInGrid(grid) {
      let count = 0;
      for (let r = 0; r < grid.length; r++) {
        const row = grid[r];
        for (let c = 0; c < row.length; c++) {
          if (row[c]) count++;
        }
      }
      return count;
    }

    function getContrastTextColor(hex) {
      const { r, g, b } = hexToRgb(hex);
      const yiq = (r * 299 + g * 587 + b * 114) / 1000;
      return yiq >= 148 ? '#0f172a' : '#ffffff';
    }

    function getPointerClientCoords(e) {
      if (e.touches && e.touches.length > 0) {
        return { x: e.touches[0].clientX, y: e.touches[0].clientY };
      }
      if (e.changedTouches && e.changedTouches.length > 0) {
        return { x: e.changedTouches[0].clientX, y: e.changedTouches[0].clientY };
      }
      return { x: e.clientX, y: e.clientY };
    }

    function generateSampleImage(type) {
      const c = document.createElement('canvas');
      c.width = 400;
      c.height = 400;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#FFFFFF';
      ctx.fillRect(0, 0, 400, 400);

      if (type === 'heart') {
        // Cute layered pink heart illustration
        ctx.save();
        ctx.translate(200, 205);
        ctx.beginPath();
        ctx.moveTo(0, 125);
        ctx.bezierCurveTo(-150, 35, -170, -110, -75, -125);
        ctx.bezierCurveTo(-25, -135, 0, -90, 0, -70);
        ctx.bezierCurveTo(0, -90, 25, -135, 75, -125);
        ctx.bezierCurveTo(170, -110, 150, 35, 0, 125);
        ctx.closePath();
        const grad = ctx.createLinearGradient(-120, -120, 120, 120);
        grad.addColorStop(0, '#FF99BC');
        grad.addColorStop(0.55, '#F472B6');
        grad.addColorStop(1, '#EC4899');
        ctx.fillStyle = grad;
        ctx.fill();
        ctx.lineWidth = 10;
        ctx.strokeStyle = '#BE185D';
        ctx.stroke();

        // Glossy highlight
        ctx.fillStyle = '#FFE4EC';
        ctx.beginPath();
        ctx.ellipse(-68, -68, 22, 12, -0.6, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();

        dom.patternNameInput.value = '粉紅愛心';
      } else {
        // Cute Shiba Inu face sample
        ctx.save();
        // Ears
        ctx.fillStyle = '#D9822B';
        ctx.beginPath();
        ctx.moveTo(82, 165); ctx.lineTo(100, 58); ctx.lineTo(165, 118); ctx.closePath(); ctx.fill();
        ctx.beginPath();
        ctx.moveTo(318, 165); ctx.lineTo(300, 58); ctx.lineTo(235, 118); ctx.closePath(); ctx.fill();
        // Inner ears
        ctx.fillStyle = '#FDE8D7';
        ctx.beginPath();
        ctx.moveTo(100, 150); ctx.lineTo(108, 86); ctx.lineTo(148, 126); ctx.closePath(); ctx.fill();
        ctx.beginPath();
        ctx.moveTo(300, 150); ctx.lineTo(292, 86); ctx.lineTo(252, 126); ctx.closePath(); ctx.fill();

        // Head base
        ctx.fillStyle = '#D9822B';
        ctx.beginPath();
        ctx.ellipse(200, 215, 132, 112, 0, 0, Math.PI * 2);
        ctx.fill();

        // Cream cheeks & lower face
        ctx.fillStyle = '#FFF8F0';
        ctx.beginPath();
        ctx.ellipse(200, 250, 108, 72, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.beginPath();
        ctx.ellipse(145, 220, 48, 38, 0, 0, Math.PI * 2);
        ctx.ellipse(255, 220, 48, 38, 0, 0, Math.PI * 2);
        ctx.fill();

        // Eyebrows
        ctx.fillStyle = '#FFF8F0';
        ctx.beginPath();
        ctx.ellipse(158, 162, 14, 9, -0.2, 0, Math.PI * 2);
        ctx.ellipse(242, 162, 14, 9, 0.2, 0, Math.PI * 2);
        ctx.fill();

        // Eyes
        ctx.fillStyle = '#1F2937';
        ctx.beginPath();
        ctx.arc(154, 198, 13, 0, Math.PI * 2);
        ctx.arc(246, 198, 13, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = '#FFFFFF';
        ctx.beginPath();
        ctx.arc(150, 194, 4, 0, Math.PI * 2);
        ctx.arc(242, 194, 4, 0, Math.PI * 2);
        ctx.fill();

        // Pink blush
        ctx.fillStyle = '#FF99BC';
        ctx.beginPath();
        ctx.ellipse(115, 232, 20, 12, 0, 0, Math.PI * 2);
        ctx.ellipse(285, 232, 20, 12, 0, 0, Math.PI * 2);
        ctx.fill();

        // Nose & smile
        ctx.fillStyle = '#1F2937';
        ctx.beginPath();
        ctx.ellipse(200, 226, 16, 11, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.strokeStyle = '#1F2937';
        ctx.lineWidth = 6;
        ctx.lineCap = 'round';
        ctx.beginPath();
        ctx.moveTo(200, 236); ctx.lineTo(200, 250);
        ctx.moveTo(176, 252); ctx.quadraticCurveTo(188, 265, 200, 250);
        ctx.quadraticCurveTo(212, 265, 224, 252);
        ctx.stroke();
        ctx.restore();

        dom.patternNameInput.value = '柴犬拼豆';
      }

      const img = new Image();
      img.onload = () => {
        state.rawSourceImage = img;
        state.sourceImage = img;
        state.preIllustSourceImage = null;
        state.illustration.applied = false;
        updateIllustrationUI();
        state.bgRemove.customColor = null;
        state.bgRemove.manualMask = null;
        state.colorMap = {};
        updateColorMapUI();
        processBackgroundRemoval();
      };
      img.src = c.toDataURL('image/png');
    }

    // =========================================================================
    // 4A. LOCAL PHOTO-TO-ILLUSTRATION ENGINE (100% OFFLINE, ZERO AI QUOTA)
    // =========================================================================
    function updateIllustrationUI() {
      dom.illustStyleBtns.forEach((btn) => {
        const active = btn.dataset.illustStyle === state.illustration.style;
        btn.classList.toggle('border-indigo-600', active);
        btn.classList.toggle('bg-indigo-600', active);
        btn.classList.toggle('text-white', active);
        btn.classList.toggle('font-semibold', active);
        btn.classList.toggle('border-slate-200', !active);
        btn.classList.toggle('bg-white', !active);
        btn.classList.toggle('text-slate-700', !active);
        btn.classList.toggle('font-medium', !active);
      });
      dom.btnRevertIllustration.classList.toggle('hidden', !state.illustration.applied || !state.preIllustSourceImage);
      dom.btnConvertToIllustration.disabled = state.illustration.loading;
      dom.illustSpinner.classList.toggle('hidden', !state.illustration.loading);
      dom.btnIllustLabel.textContent = state.illustration.loading
        ? '本機運算插畫濾鏡中...'
        : '🐾 套用插畫濾鏡並轉拼豆圖紙';
    }

    /**
     * Fast edge-preserving bilateral filter pass:
     * Smooths photographic textures & noise into flat painterly zones while keeping crisp edges.
     */
    function applyBilateralPass(src, dst, w, h, radius, sigmaColor) {
      const twoSigmaC2 = 2 * sigmaColor * sigmaColor;
      const twoSigmaS2 = 2 * (radius * 0.75) * (radius * 0.75);

      for (let y = 0; y < h; y++) {
        for (let x = 0; x < w; x++) {
          const idx = (y * w + x) * 4;
          const a0 = src[idx + 3];
          if (a0 < 20) {
            dst[idx] = src[idx];
            dst[idx + 1] = src[idx + 1];
            dst[idx + 2] = src[idx + 2];
            dst[idx + 3] = a0;
            continue;
          }
          const r0 = src[idx], g0 = src[idx + 1], b0 = src[idx + 2];
          let rSum = 0, gSum = 0, bSum = 0, wSum = 0;

          const yMin = Math.max(0, y - radius);
          const yMax = Math.min(h - 1, y + radius);
          const xMin = Math.max(0, x - radius);
          const xMax = Math.min(w - 1, x + radius);

          for (let ny = yMin; ny <= yMax; ny++) {
            const dy = ny - y;
            const rowOff = ny * w;
            for (let nx = xMin; nx <= xMax; nx++) {
              const nIdx = (rowOff + nx) * 4;
              if (src[nIdx + 3] < 20) continue;
              const dx = nx - x;
              const dr = src[nIdx] - r0;
              const dg = src[nIdx + 1] - g0;
              const db = src[nIdx + 2] - b0;
              const colorDist2 = dr * dr + dg * dg + db * db;
              const spatialDist2 = dx * dx + dy * dy;
              const weight = Math.exp(-colorDist2 / twoSigmaC2 - spatialDist2 / twoSigmaS2);
              rSum += src[nIdx] * weight;
              gSum += src[nIdx + 1] * weight;
              bSum += src[nIdx + 2] * weight;
              wSum += weight;
            }
          }

          dst[idx] = wSum > 0 ? Math.round(rSum / wSum) : r0;
          dst[idx + 1] = wSum > 0 ? Math.round(gSum / wSum) : g0;
          dst[idx + 2] = wSum > 0 ? Math.round(bSum / wSum) : b0;
          dst[idx + 3] = a0;
        }
      }
    }

    /**
     * Fast K-Means color clustering to turn photographic gradients into clean cel-shaded color blocks.
     */
    function quantizeImageKMeans(data, kCount, iterations = 8) {
      const totalPx = data.length / 4;
      const samples = [];
      const stride = Math.max(1, Math.floor(totalPx / 2400));
      for (let p = 0; p < totalPx; p += stride) {
        const idx = p * 4;
        if (data[idx + 3] > 20) {
          samples.push([data[idx], data[idx + 1], data[idx + 2]]);
        }
      }
      if (samples.length < kCount) return;

      // K-Means++ deterministic-spread initialization for balanced dominant colors
      const centroids = [samples[Math.floor(samples.length / 2)].slice()];
      while (centroids.length < kCount) {
        let bestSample = samples[0];
        let bestDist = -1;
        for (let i = 0; i < samples.length; i++) {
          const s = samples[i];
          let minD = Infinity;
          for (let c = 0; c < centroids.length; c++) {
            const dr = s[0] - centroids[c][0];
            const dg = s[1] - centroids[c][1];
            const db = s[2] - centroids[c][2];
            const d = dr * dr + dg * dg + db * db;
            if (d < minD) minD = d;
          }
          if (minD > bestDist) {
            bestDist = minD;
            bestSample = s;
          }
        }
        centroids.push(bestSample.slice());
      }

      // Iterate cluster assignments
      for (let it = 0; it < iterations; it++) {
        const sums = Array.from({ length: kCount }, () => [0, 0, 0, 0]);
        for (let i = 0; i < samples.length; i++) {
          const s = samples[i];
          let bestC = 0, bestD = Infinity;
          for (let c = 0; c < kCount; c++) {
            const dr = s[0] - centroids[c][0];
            const dg = s[1] - centroids[c][1];
            const db = s[2] - centroids[c][2];
            const d = dr * dr + dg * dg + db * db;
            if (d < bestD) {
              bestD = d;
              bestC = c;
            }
          }
          sums[bestC][0] += s[0];
          sums[bestC][1] += s[1];
          sums[bestC][2] += s[2];
          sums[bestC][3] += 1;
        }
        for (let c = 0; c < kCount; c++) {
          if (sums[c][3] > 0) {
            centroids[c][0] = sums[c][0] / sums[c][3];
            centroids[c][1] = sums[c][1] / sums[c][3];
            centroids[c][2] = sums[c][2] / sums[c][3];
          }
        }
      }

      // Map every opaque pixel to its nearest cluster centroid
      for (let i = 0; i < data.length; i += 4) {
        if (data[i + 3] < 20) continue;
        const r = data[i], g = data[i + 1], b = data[i + 2];
        let bestC = 0, bestD = Infinity;
        for (let c = 0; c < kCount; c++) {
          const dr = r - centroids[c][0];
          const dg = g - centroids[c][1];
          const db = b - centroids[c][2];
          const d = dr * dr + dg * dg + db * db;
          if (d < bestD) {
            bestD = d;
            bestC = c;
          }
        }
        data[i] = Math.round(centroids[bestC][0]);
        data[i + 1] = Math.round(centroids[bestC][1]);
        data[i + 2] = Math.round(centroids[bestC][2]);
      }
    }

    /**
     * Pure local browser Photo-to-Illustration filter:
     * Bilateral smoothing -> vibrant tone boost -> K-Means cel-shading -> Sobel ink outlines.
     */
    function buildLocalIllustrationDataUrl(img, style) {
      const presets = {
        chibi:   { maxDim: 340, passes: 2, radius: 3, sigmaC: 42, kColors: 14, sat: 1.28, contrast: 1.12, edgeThresh: 62, edgeStrength: 0.72, pixelate: 1 },
        sticker: { maxDim: 320, passes: 3, radius: 4, sigmaC: 55, kColors: 9,  sat: 1.35, contrast: 1.18, edgeThresh: 52, edgeStrength: 0.85, pixelate: 1 },
        pixel:   { maxDim: 300, passes: 1, radius: 2, sigmaC: 35, kColors: 12, sat: 1.25, contrast: 1.15, edgeThresh: 78, edgeStrength: 0.45, pixelate: 4 }
      };
      const cfg = presets[style] || presets.chibi;

      const scale = Math.min(1, cfg.maxDim / Math.max(img.width, img.height));
      const w = Math.max(24, Math.round(img.width * scale));
      const h = Math.max(24, Math.round(img.height * scale));

      const canvas = document.createElement('canvas');
      canvas.width = w;
      canvas.height = h;
      const ctx = canvas.getContext('2d', { willReadFrequently: true });

      if (cfg.pixelate > 1) {
        // Crisp retro pixel-art downscale & nearest-neighbor upscale
        const pw = Math.max(16, Math.round(w / cfg.pixelate));
        const ph = Math.max(16, Math.round(h / cfg.pixelate));
        const tiny = document.createElement('canvas');
        tiny.width = pw;
        tiny.height = ph;
        const tCtx = tiny.getContext('2d');
        tCtx.imageSmoothingEnabled = true;
        tCtx.imageSmoothingQuality = 'high';
        tCtx.drawImage(img, 0, 0, pw, ph);
        ctx.imageSmoothingEnabled = false;
        ctx.drawImage(tiny, 0, 0, w, h);
      } else {
        ctx.drawImage(img, 0, 0, w, h);
      }

      const imgData = ctx.getImageData(0, 0, w, h);
      let bufA = new Uint8ClampedArray(imgData.data);
      let bufB = new Uint8ClampedArray(imgData.data.length);

      // 1) Edge-preserving Bilateral Smoothing
      for (let p = 0; p < cfg.passes; p++) {
        applyBilateralPass(bufA, bufB, w, h, cfg.radius, cfg.sigmaC);
        const tmp = bufA;
        bufA = bufB;
        bufB = tmp;
      }

      // 2) Compute Sobel Edge Map from smoothed luminance BEFORE color quantization
      const lum = new Float32Array(w * h);
      for (let p = 0; p < w * h; p++) {
        const idx = p * 4;
        lum[p] = 0.2126 * bufA[idx] + 0.7152 * bufA[idx + 1] + 0.0722 * bufA[idx + 2];
      }
      const edgeMag = new Float32Array(w * h);
      for (let y = 1; y < h - 1; y++) {
        for (let x = 1; x < w - 1; x++) {
          const p = y * w + x;
          const gx =
            -lum[p - w - 1] + lum[p - w + 1]
            - 2 * lum[p - 1] + 2 * lum[p + 1]
            - lum[p + w - 1] + lum[p + w + 1];
          const gy =
            -lum[p - w - 1] - 2 * lum[p - w] - lum[p - w + 1]
            + lum[p + w - 1] + 2 * lum[p + w] + lum[p + w + 1];
          edgeMag[p] = Math.hypot(gx, gy);
        }
      }

      // 3) Illustration Saturation & Contrast Boost
      for (let i = 0; i < bufA.length; i += 4) {
        if (bufA[i + 3] < 20) continue;
        let r = (bufA[i] - 128) * cfg.contrast + 128;
        let g = (bufA[i + 1] - 128) * cfg.contrast + 128;
        let b = (bufA[i + 2] - 128) * cfg.contrast + 128;
        const l = 0.2126 * r + 0.7152 * g + 0.0722 * b;
        r = l + (r - l) * cfg.sat;
        g = l + (g - l) * cfg.sat;
        b = l + (b - l) * cfg.sat;
        bufA[i] = Math.max(0, Math.min(255, r));
        bufA[i + 1] = Math.max(0, Math.min(255, g));
        bufA[i + 2] = Math.max(0, Math.min(255, b));
      }

      // 4) K-Means Dominant Color Block Quantization (Cel-shading)
      quantizeImageKMeans(bufA, cfg.kColors, 8);

      // 5) Composite Dark Cartoon Ink Outlines on Strong Edges
      for (let p = 0; p < w * h; p++) {
        const idx = p * 4;
        if (bufA[idx + 3] < 20) continue;
        const mag = edgeMag[p];
        if (mag > cfg.edgeThresh) {
          const t = Math.min(1, (mag - cfg.edgeThresh) / 85) * cfg.edgeStrength;
          // Deep charcoal ink (#242429) for clean cartoon contour
          bufA[idx] = Math.round(bufA[idx] * (1 - t) + 36 * t);
          bufA[idx + 1] = Math.round(bufA[idx + 1] * (1 - t) + 36 * t);
          bufA[idx + 2] = Math.round(bufA[idx + 2] * (1 - t) + 41 * t);
        }
      }

      imgData.data.set(bufA);
      ctx.putImageData(imgData, 0, 0);
      return canvas.toDataURL('image/png');
    }

    function convertPhotoToIllustrationThenBeads() {
      if (state.illustration.loading) return;
      const baseImg = state.preIllustSourceImage || state.sourceImage;
      if (!baseImg) {
        showToast('請先上傳一張真實圖片');
        return;
      }

      if (!state.preIllustSourceImage) {
        state.preIllustSourceImage = state.sourceImage;
      }

      state.illustration.loading = true;
      updateIllustrationUI();

      // Yield a frame so the button spinner renders before running the local pixel filter
      requestAnimationFrame(() => {
        setTimeout(() => {
          try {
            const dataUrl = buildLocalIllustrationDataUrl(baseImg, state.illustration.style);
            const illusImg = new Image();
            illusImg.onload = () => {
              state.sourceImage = illusImg;
              state.illustration.applied = true;
              state.illustration.loading = false;
              updateIllustrationUI();

              // Switch to crisp flat-color cartoon mode for clean bead blocks
              state.bgRemove.manualMask = null;
              state.params.renderMode = 'cartoon';
              state.params.dither = 0;
              state.params.contrast = 4;
              state.params.saturation = 6;
              syncFidelityControlsUI();

              processBackgroundRemoval();
              const styleNames = { chibi: '賽璐璐插畫', sticker: '扁平貼紙風', pixel: '像素插畫風' };
              showToast(`已於本機套用「${styleNames[state.illustration.style]}」濾鏡並轉為拼豆圖紙（零 AI 額度）`);
            };
            illusImg.onerror = () => {
              state.illustration.loading = false;
              updateIllustrationUI();
              showToast('插畫濾鏡載入失敗，請重試');
            };
            illusImg.src = dataUrl;
          } catch (err) {
            state.illustration.loading = false;
            updateIllustrationUI();
            showToast('本機插畫運算發生錯誤，請重試');
          }
        }, 20);
      });
    }

    function revertFromIllustration() {
      if (!state.preIllustSourceImage) return;
      state.sourceImage = state.preIllustSourceImage;
      state.illustration.applied = false;
      state.bgRemove.customColor = null;
      state.bgRemove.manualMask = null;
      state.params.renderMode = 'photo';
      state.params.dither = 45;
      state.params.contrast = 12;
      state.params.saturation = 10;
      syncFidelityControlsUI();
      updateIllustrationUI();
      processBackgroundRemoval();
      showToast('已還原為真實原圖並重新轉換');
    }

    // =========================================================================
    // 4B. INTERACTIVE IMAGE CROPPER MODAL
    // =========================================================================
    function updateCropAspectButtons() {
      dom.cropAspectBtns.forEach((btn) => {
        const val = btn.dataset.cropAspect;
        const active = (val === 'free' && state.crop.aspect === null)
          || (val !== 'free' && state.crop.aspect !== null && Math.abs(parseFloat(val) - state.crop.aspect) < 0.01);
        btn.classList.toggle('border-indigo-600', active);
        btn.classList.toggle('bg-indigo-600', active);
        btn.classList.toggle('text-white', active);
        btn.classList.toggle('border-slate-200', !active);
        btn.classList.toggle('bg-white', !active);
        btn.classList.toggle('text-slate-700', !active);
      });
    }

    function resetCropRectToAspect(aspect) {
      const img = state.rawSourceImage;
      if (!img) return;
      state.crop.aspect = aspect;
      if (!aspect) {
        state.crop.rect = { x: 0, y: 0, w: img.width, h: img.height };
      } else {
        let w = img.width;
        let h = w / aspect;
        if (h > img.height) {
          h = img.height;
          w = h * aspect;
        }
        state.crop.rect = {
          x: (img.width - w) / 2,
          y: (img.height - h) / 2,
          w,
          h
        };
      }
      updateCropAspectButtons();
      renderCropCanvas();
    }

    function openCropModal(img, isNewUpload = false, pendingName = null) {
      if (!img) return;
      state.rawSourceImage = img;
      state.crop.open = true;
      state.crop.isNewUpload = isNewUpload;
      state.crop.pendingName = pendingName;
      state.crop.dragMode = null;
      dom.btnCropUseOriginal.textContent = isNewUpload ? '使用原圖（不剪裁）' : '取消';
      dom.cropModal.classList.remove('hidden');
      resetCropRectToAspect(null);
      requestAnimationFrame(() => renderCropCanvas());
    }

    function closeCropModal() {
      state.crop.open = false;
      state.crop.dragMode = null;
      dom.cropModal.classList.add('hidden');
    }

    function renderCropCanvas() {
      if (!state.crop.open || !state.rawSourceImage) return;
      const img = state.rawSourceImage;
      const canvas = dom.cropCanvas;
      const rect = dom.cropStage.getBoundingClientRect();
      const cssW = Math.max(220, Math.round(rect.width || 560));
      const cssH = Math.max(220, Math.round(rect.height || 360));
      const dpr = window.devicePixelRatio || 1;
      canvas.width = Math.round(cssW * dpr);
      canvas.height = Math.round(cssH * dpr);

      const ctx = canvas.getContext('2d');
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      ctx.clearRect(0, 0, cssW, cssH);

      const pad = 20;
      const scale = Math.min((cssW - pad * 2) / img.width, (cssH - pad * 2) / img.height);
      const dw = img.width * scale;
      const dh = img.height * scale;
      const dx = (cssW - dw) / 2;
      const dy = (cssH - dh) / 2;
      state.crop.view = { dx, dy, dw, dh, scale, cssW, cssH };

      // Draw full image
      ctx.drawImage(img, dx, dy, dw, dh);

      const r = state.crop.rect;
      const sx = dx + r.x * scale;
      const sy = dy + r.y * scale;
      const sw = r.w * scale;
      const sh = r.h * scale;

      // Darken outer region
      ctx.save();
      ctx.fillStyle = 'rgba(15, 23, 42, 0.55)';
      ctx.beginPath();
      ctx.rect(dx, dy, dw, dh);
      ctx.rect(sx, sy, sw, sh);
      ctx.fill('evenodd');

      // Rule-of-thirds guides inside crop box
      ctx.strokeStyle = 'rgba(255, 255, 255, 0.55)';
      ctx.lineWidth = 1;
      ctx.setLineDash([4, 4]);
      for (let i = 1; i <= 2; i++) {
        ctx.beginPath();
        ctx.moveTo(sx + (sw * i) / 3, sy);
        ctx.lineTo(sx + (sw * i) / 3, sy + sh);
        ctx.stroke();
        ctx.beginPath();
        ctx.moveTo(sx, sy + (sh * i) / 3);
        ctx.lineTo(sx + sw, sy + (sh * i) / 3);
        ctx.stroke();
      }
      ctx.setLineDash([]);

      // Crop box border
      ctx.strokeStyle = '#6366f1';
      ctx.lineWidth = 2;
      ctx.strokeRect(sx, sy, sw, sh);

      // 4 Corner handles
      const handleSize = 10;
      const corners = [
        [sx, sy],
        [sx + sw, sy],
        [sx, sy + sh],
        [sx + sw, sy + sh]
      ];
      corners.forEach(([cx, cy]) => {
        ctx.fillStyle = '#ffffff';
        ctx.strokeStyle = '#4f46e5';
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.rect(cx - handleSize / 2, cy - handleSize / 2, handleSize, handleSize);
        ctx.fill();
        ctx.stroke();
      });
      ctx.restore();

      dom.cropDimBadge.textContent = `${Math.max(1, Math.round(r.w))} × ${Math.max(1, Math.round(r.h))} px`;
    }

    function getCropPointerImgCoords(e) {
      const view = state.crop.view;
      if (!view) return null;
      const rect = dom.cropCanvas.getBoundingClientRect();
      const pt = getPointerClientCoords(e);
      const cx = ((pt.x - rect.left) / Math.max(1, rect.width)) * view.cssW;
      const cy = ((pt.y - rect.top) / Math.max(1, rect.height)) * view.cssH;
      return {
        cx,
        cy,
        ix: (cx - view.dx) / view.scale,
        iy: (cy - view.dy) / view.scale
      };
    }

    function hitTestCropHandle(cx, cy) {
      const view = state.crop.view;
      if (!view) return null;
      const r = state.crop.rect;
      const sx = view.dx + r.x * view.scale;
      const sy = view.dy + r.y * view.scale;
      const sw = r.w * view.scale;
      const sh = r.h * view.scale;
      const hitR = 16;

      if (Math.hypot(cx - sx, cy - sy) <= hitR) return 'nw';
      if (Math.hypot(cx - (sx + sw), cy - sy) <= hitR) return 'ne';
      if (Math.hypot(cx - sx, cy - (sy + sh)) <= hitR) return 'sw';
      if (Math.hypot(cx - (sx + sw), cy - (sy + sh)) <= hitR) return 'se';
      if (cx >= sx && cx <= sx + sw && cy >= sy && cy <= sy + sh) return 'move';
      return null;
    }

    function onCropPointerDown(e) {
      if (!state.crop.open || !state.crop.view) return;
      const pos = getCropPointerImgCoords(e);
      if (!pos) return;
      const mode = hitTestCropHandle(pos.cx, pos.cy);
      if (!mode) return;
      if (e.cancelable) e.preventDefault();
      state.crop.dragMode = mode;
      state.crop.startPt = { ix: pos.ix, iy: pos.iy };
      state.crop.startRect = { ...state.crop.rect };
    }

    function onCropPointerMove(e) {
      if (!state.crop.open || !state.crop.view) return;
      const pos = getCropPointerImgCoords(e);
      if (!pos) return;

      if (!state.crop.dragMode) {
        const hover = hitTestCropHandle(pos.cx, pos.cy);
        const cursorMap = { nw: 'nwse-resize', se: 'nwse-resize', ne: 'nesw-resize', sw: 'nesw-resize', move: 'move' };
        dom.cropCanvas.style.cursor = cursorMap[hover] || 'default';
        return;
      }

      if (e.cancelable) e.preventDefault();
      const img = state.rawSourceImage;
      const sr = state.crop.startRect;
      const dx = pos.ix - state.crop.startPt.ix;
      const dy = pos.iy - state.crop.startPt.iy;
      const minSize = Math.min(24, img.width, img.height);
      const aspect = state.crop.aspect;

      if (state.crop.dragMode === 'move') {
        const nx = Math.max(0, Math.min(img.width - sr.w, sr.x + dx));
        const ny = Math.max(0, Math.min(img.height - sr.h, sr.y + dy));
        state.crop.rect = { x: nx, y: ny, w: sr.w, h: sr.h };
      } else {
        // Anchor opposite corner
        const anchorX = (state.crop.dragMode === 'nw' || state.crop.dragMode === 'sw') ? sr.x + sr.w : sr.x;
        const anchorY = (state.crop.dragMode === 'nw' || state.crop.dragMode === 'ne') ? sr.y + sr.h : sr.y;
        const moveLeft = (state.crop.dragMode === 'nw' || state.crop.dragMode === 'sw');
        const moveTop = (state.crop.dragMode === 'nw' || state.crop.dragMode === 'ne');

        let rawW = moveLeft ? anchorX - Math.max(0, Math.min(anchorX - minSize, sr.x + dx))
                            : Math.min(img.width, Math.max(anchorX + minSize, sr.x + sr.w + dx)) - anchorX;
        let rawH = moveTop ? anchorY - Math.max(0, Math.min(anchorY - minSize, sr.y + dy))
                           : Math.min(img.height, Math.max(anchorY + minSize, sr.y + sr.h + dy)) - anchorY;

        if (aspect) {
          const maxW = moveLeft ? anchorX : img.width - anchorX;
          const maxH = moveTop ? anchorY : img.height - anchorY;
          if (rawW / rawH > aspect) {
            rawH = rawW / aspect;
          } else {
            rawW = rawH * aspect;
          }
          if (rawW > maxW) {
            rawW = maxW;
            rawH = rawW / aspect;
          }
          if (rawH > maxH) {
            rawH = maxH;
            rawW = rawH * aspect;
          }
        }

        const nx = moveLeft ? anchorX - rawW : anchorX;
        const ny = moveTop ? anchorY - rawH : anchorY;
        state.crop.rect = {
          x: Math.max(0, nx),
          y: Math.max(0, ny),
          w: Math.max(minSize, Math.min(img.width - nx, rawW)),
          h: Math.max(minSize, Math.min(img.height - ny, rawH))
        };
      }
      renderCropCanvas();
    }

    function onCropPointerUp() {
      state.crop.dragMode = null;
    }

    function applyCropAndConvert() {
      const img = state.rawSourceImage;
      if (!img) return;
      const r = state.crop.rect;
      const cw = Math.max(1, Math.round(r.w));
      const ch = Math.max(1, Math.round(r.h));
      const cx = Math.max(0, Math.min(img.width - cw, Math.round(r.x)));
      const cy = Math.max(0, Math.min(img.height - ch, Math.round(r.y)));

      const off = document.createElement('canvas');
      off.width = cw;
      off.height = ch;
      const ctx = off.getContext('2d');
      ctx.drawImage(img, cx, cy, cw, ch, 0, 0, cw, ch);

      const croppedImg = new Image();
      const pendingName = state.crop.pendingName;
      const isNewUpload = state.crop.isNewUpload;
      croppedImg.onload = () => {
        state.sourceImage = croppedImg;
        state.preIllustSourceImage = null;
        state.illustration.applied = false;
        updateIllustrationUI();
        state.bgRemove.customColor = null;
        state.bgRemove.manualMask = null;
        if (isNewUpload) {
          state.colorMap = {};
          updateColorMapUI();
        }
        if (pendingName) dom.patternNameInput.value = pendingName;
        closeCropModal();
        processBackgroundRemoval();
        showToast(`已完成圖片剪裁 (${cw}×${ch}px) 並轉換為拼豆圖紙`);
      };
      croppedImg.src = off.toDataURL('image/png');
    }

    // =========================================================================
    // 5. BACKGROUND REMOVAL ENGINE (FLOOD-FILL, GLOBAL KEY & MANUAL BRUSH/ERASER)
    // =========================================================================
    function rebuildBgRemovedCanvasFromMask() {
      const bg = state.bgRemove;
      if (!bg.origImageData || !bg.autoAlpha || !bg.workW || !bg.workH) return;

      const w = bg.workW;
      const h = bg.workH;
      const canvas = state.bgRemovedCanvas || document.createElement('canvas');
      canvas.width = w;
      canvas.height = h;
      const ctx = canvas.getContext('2d', { willReadFrequently: true });
      const out = ctx.createImageData(w, h);
      const src = bg.origImageData.data;
      const dst = out.data;
      const autoA = bg.autoAlpha;
      const mask = bg.manualMask;

      for (let p = 0; p < w * h; p++) {
        const idx = p * 4;
        dst[idx] = src[idx];
        dst[idx + 1] = src[idx + 1];
        dst[idx + 2] = src[idx + 2];

        const m = mask ? mask[p] : 0;
        if (m === -1) {
          dst[idx + 3] = 0; // Manually erased
        } else if (m === 1) {
          dst[idx + 3] = src[idx + 3]; // Manually restored from original
        } else {
          dst[idx + 3] = autoA[p]; // Follow auto background removal
        }
      }

      ctx.putImageData(out, 0, 0);
      state.bgRemovedCanvas = canvas;
    }

    function processBackgroundRemoval() {
      if (!state.sourceImage) return;

      // Limit internal working resolution for fast, responsive processing
      const maxDim = 520;
      const scale = Math.min(1, maxDim / Math.max(state.sourceImage.width, state.sourceImage.height));
      const w = Math.max(1, Math.round(state.sourceImage.width * scale));
      const h = Math.max(1, Math.round(state.sourceImage.height * scale));

      const canvas = document.createElement('canvas');
      canvas.width = w;
      canvas.height = h;
      const ctx = canvas.getContext('2d', { willReadFrequently: true });
      ctx.drawImage(state.sourceImage, 0, 0, w, h);

      const origData = ctx.getImageData(0, 0, w, h);
      const data = new Uint8ClampedArray(origData.data);

      // Reset manual mask only if working dimensions changed or not initialized
      if (!state.bgRemove.manualMask || state.bgRemove.workW !== w || state.bgRemove.workH !== h) {
        state.bgRemove.manualMask = new Int8Array(w * h);
      }
      state.bgRemove.workW = w;
      state.bgRemove.workH = h;
      state.bgRemove.origImageData = origData;

      // Auto-detect corner background color if no custom color was picked
      let targetBg = state.bgRemove.customColor;
      if (!targetBg) {
        const corners = [
          0,
          (w - 1) * 4,
          ((h - 1) * w) * 4,
          ((h - 1) * w + (w - 1)) * 4
        ];
        let rS = 0, gS = 0, bS = 0, valid = 0;
        for (const idx of corners) {
          if (data[idx + 3] > 20) {
            rS += data[idx]; gS += data[idx + 1]; bS += data[idx + 2]; valid++;
          }
        }
        targetBg = valid > 0
          ? { r: Math.round(rS / valid), g: Math.round(gS / valid), b: Math.round(bS / valid) }
          : { r: 255, g: 255, b: 255 };
      }

      state.bgRemove.detectedColor = targetBg;
      dom.bgColorSwatch.style.backgroundColor = `rgb(${targetBg.r}, ${targetBg.g}, ${targetBg.b})`;

      if (state.bgRemove.enabled) {
        const tol = state.bgRemove.tolerance;
        const tolSq = tol * tol * 3;
        const isMatch = (idx) => {
          if (data[idx + 3] < 20) return true;
          const dr = data[idx] - targetBg.r;
          const dg = data[idx + 1] - targetBg.g;
          const db = data[idx + 2] - targetBg.b;
          return (dr * dr + dg * dg + db * db) <= tolSq;
        };

        if (state.bgRemove.mode === 'global') {
          for (let i = 0; i < data.length; i += 4) {
            if (isMatch(i)) data[i + 3] = 0;
          }
        } else {
          // Edge-connected flood fill from all border pixels
          const visited = new Uint8Array(w * h);
          const queue = new Int32Array(w * h);
          let head = 0, tail = 0;

          const enqueue = (x, y) => {
            const p = y * w + x;
            if (visited[p]) return;
            if (isMatch(p * 4)) {
              visited[p] = 1;
              queue[tail++] = p;
            }
          };

          for (let x = 0; x < w; x++) {
            enqueue(x, 0);
            enqueue(x, h - 1);
          }
          for (let y = 0; y < h; y++) {
            enqueue(0, y);
            enqueue(w - 1, y);
          }

          while (head < tail) {
            const p = queue[head++];
            data[p * 4 + 3] = 0;
            const x = p % w;
            const y = (p - x) / w;
            if (x > 0) enqueue(x - 1, y);
            if (x < w - 1) enqueue(x + 1, y);
            if (y > 0) enqueue(x, y - 1);
            if (y < h - 1) enqueue(x, y + 1);
          }
        }
      }

      // Store auto-computed alpha channel and composite with manual mask
      const autoAlpha = new Uint8ClampedArray(w * h);
      for (let p = 0; p < w * h; p++) {
        autoAlpha[p] = data[p * 4 + 3];
      }
      state.bgRemove.autoAlpha = autoAlpha;
      state.bgRemovedCanvas = canvas;
      rebuildBgRemovedCanvasFromMask();

      renderSourcePreview();
      convertToBeadPattern();
    }

    function setBgTool(tool) {
      state.bgRemove.tool = tool;
      const map = {
        pick: dom.btnBgToolPick,
        erase: dom.btnBgToolErase,
        restore: dom.btnBgToolRestore,
        pan: dom.btnBgToolPan
      };
      Object.entries(map).forEach(([key, el]) => {
        const active = key === tool;
        el.classList.toggle('bg-indigo-600', active);
        el.classList.toggle('text-white', active);
        el.classList.toggle('shadow-sm', active);
        el.classList.toggle('font-semibold', active);
        el.classList.toggle('bg-white', !active);
        el.classList.toggle('text-slate-700', !active);
        el.classList.toggle('border', !active);
        el.classList.toggle('border-slate-200', !active);
        el.classList.toggle('font-medium', !active);
      });
      const hideBrush = tool === 'pick' || tool === 'pan';
      dom.bgBrushSizeRow.classList.toggle('opacity-40', hideBrush);
      dom.bgBrushSizeRow.classList.toggle('pointer-events-none', hideBrush);
      dom.sourcePreviewCanvas.style.cursor = tool === 'pan' ? 'grab' : 'crosshair';
      renderSourcePreview();
    }

    function paintManualBgMask(x0, y0, x1, y1, mode) {
      const bg = state.bgRemove;
      if (!bg.manualMask || !bg.workW || !bg.workH) return;
      const w = bg.workW;
      const h = bg.workH;
      const mask = bg.manualMask;
      const val = mode === 'erase' ? -1 : 1;
      const radius = Math.max(1, bg.brushSize / 2);
      const rSq = radius * radius;

      const dist = Math.hypot(x1 - x0, y1 - y0);
      const steps = Math.max(1, Math.ceil(dist / Math.max(1, radius * 0.35)));
      for (let s = 0; s <= steps; s++) {
        const t = s / steps;
        const cx = x0 + (x1 - x0) * t;
        const cy = y0 + (y1 - y0) * t;
        const minX = Math.max(0, Math.floor(cx - radius));
        const maxX = Math.min(w - 1, Math.ceil(cx + radius));
        const minY = Math.max(0, Math.floor(cy - radius));
        const maxY = Math.min(h - 1, Math.ceil(cy + radius));
        for (let py = minY; py <= maxY; py++) {
          const dy = py - cy;
          const rowOff = py * w;
          for (let px = minX; px <= maxX; px++) {
            const dx = px - cx;
            if (dx * dx + dy * dy <= rSq) {
              mask[rowOff + px] = val;
            }
          }
        }
      }
      rebuildBgRemovedCanvasFromMask();
      renderSourcePreview();
    }

    function getSourceCanvasImgCoords(e) {
      const dr = dom.sourcePreviewCanvas._drawRect;
      if (!dr || !state.bgRemove.workW || !state.bgRemove.workH) return null;
      const rect = dom.sourcePreviewCanvas.getBoundingClientRect();
      const pt = getPointerClientCoords(e);
      const cx = ((pt.x - rect.left) / Math.max(1, rect.width)) * dr.cssW;
      const cy = ((pt.y - rect.top) / Math.max(1, rect.height)) * dr.cssH;
      const { zoom, panX, panY } = state.sourceView;
      const worldX = (cx - dr.cssW / 2 - panX) / zoom + dr.cssW / 2;
      const worldY = (cy - dr.cssH / 2 - panY) / zoom + dr.cssH / 2;
      const ix = ((worldX - dr.dx) / dr.dw) * state.bgRemove.workW;
      const iy = ((worldY - dr.dy) / dr.dh) * state.bgRemove.workH;
      const inside = worldX >= dr.dx && worldX <= dr.dx + dr.dw && worldY >= dr.dy && worldY <= dr.dy + dr.dh;
      return { cx, cy, ix, iy, inside, scale: (dr.dw / state.bgRemove.workW) * zoom };
    }

    function renderSourcePreview() {
      if (!state.bgRemovedCanvas) return;
      const canvas = dom.sourcePreviewCanvas;
      const rect = dom.previewCanvasBox.getBoundingClientRect();
      const cssW = Math.max(200, Math.round(rect.width || 360));
      const cssH = Math.max(200, Math.round(rect.height || 360));
      const dpr = window.devicePixelRatio || 1;
      canvas.width = Math.round(cssW * dpr);
      canvas.height = Math.round(cssH * dpr);
      const ctx = canvas.getContext('2d');
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      ctx.clearRect(0, 0, cssW, cssH);

      const src = state.bgRemovedCanvas;
      const pad = 16;
      const scale = Math.min((cssW - pad * 2) / src.width, (cssH - pad * 2) / src.height);
      const dw = src.width * scale;
      const dh = src.height * scale;
      const dx = (cssW - dw) / 2;
      const dy = (cssH - dh) / 2;

      const { zoom, panX, panY } = state.sourceView;
      ctx.save();
      ctx.translate(cssW / 2 + panX, cssH / 2 + panY);
      ctx.scale(zoom, zoom);
      ctx.translate(-cssW / 2, -cssH / 2);
      ctx.imageSmoothingEnabled = zoom < 2.5;
      ctx.drawImage(src, dx, dy, dw, dh);
      ctx.restore();

      canvas._drawRect = { dx, dy, dw, dh, cssW, cssH };

      // Draw live brush cursor preview for manual erase / restore tools
      if ((state.bgRemove.tool === 'erase' || state.bgRemove.tool === 'restore') && state.bgRemove.hoverCanvasPt) {
        const { cx, cy } = state.bgRemove.hoverCanvasPt;
        const rPx = Math.max(3, (state.bgRemove.brushSize / 2) * scale * zoom);
        ctx.save();
        ctx.beginPath();
        ctx.arc(cx, cy, rPx, 0, Math.PI * 2);
        ctx.strokeStyle = state.bgRemove.tool === 'erase' ? '#e11d48' : '#10b981';
        ctx.lineWidth = 1.6;
        ctx.stroke();
        ctx.fillStyle = state.bgRemove.tool === 'erase' ? 'rgba(225, 29, 72, 0.14)' : 'rgba(16, 185, 129, 0.16)';
        ctx.fill();
        ctx.restore();
      }
    }

    // =========================================================================
    // 6. PEGBOARD CAPACITY, BEAD CONVERSION & DIFFICULTY BY BEAD COUNT
    // =========================================================================
    function getBoardCapacity() {
      const maxCols = Math.max(5, Math.floor((state.params.boardWidthCm * 10) / state.params.beadSizeMm));
      const maxRows = Math.max(5, Math.floor((state.params.boardHeightCm * 10) / state.params.beadSizeMm));
      return { maxCols, maxRows };
    }

    function syncBoardConstraints() {
      const { maxCols, maxRows } = getBoardCapacity();
      dom.boardCapacityBadge.textContent = `最大容納 ${maxCols} × ${maxRows} 顆`;
      dom.gridWidthSlider.max = String(maxCols);
      dom.customGridW.max = String(maxCols);
      dom.customGridH.max = String(maxRows);

      if (state.params.gridWidth > maxCols) {
        state.params.gridWidth = maxCols;
      }
      if (state.params.gridWidth < 5) {
        state.params.gridWidth = 5;
      }
      if (state.params.gridHeight > maxRows) {
        state.params.gridHeight = maxRows;
      }
      if (state.params.gridHeight < 5) {
        state.params.gridHeight = 5;
      }
      dom.gridWidthSlider.value = String(state.params.gridWidth);
      dom.customGridW.value = String(state.params.gridWidth);

      dom.gridPresetBtns.forEach((btn) => {
        const val = parseInt(btn.dataset.grid, 10);
        const disabled = val > maxCols;
        btn.disabled = disabled;
        btn.classList.toggle('opacity-40', disabled);
        btn.classList.toggle('cursor-not-allowed', disabled);
        const active = val === state.params.gridWidth && !disabled;
        btn.classList.toggle('border-indigo-600', active);
        btn.classList.toggle('bg-indigo-50', active);
        btn.classList.toggle('text-indigo-700', active);
        btn.classList.toggle('border-slate-200', !active);
        btn.classList.toggle('bg-white', !active);
        btn.classList.toggle('text-slate-700', !active);
      });
    }

    function convertToBeadPattern() {
      if (!state.bgRemovedCanvas) return;
      syncBoardConstraints();
      const { maxRows } = getBoardCapacity();

      const srcW = state.bgRemovedCanvas.width;
      const srcH = state.bgRemovedCanvas.height;
      const cols = state.params.gridWidth;
      const aspect = srcH / srcW;
      const rows = state.params.lockGridAspect
        ? Math.max(5, Math.min(maxRows, Math.round(cols * aspect)))
        : Math.max(5, Math.min(maxRows, state.params.gridHeight || cols));

      state.params.gridHeight = rows;
      dom.customGridW.value = String(cols);
      dom.customGridH.value = String(rows);
      dom.gridWidthVal.textContent = `${cols} × ${rows} 顆`;

      // Oversample onto an offscreen canvas so Zoom & Pan produce crisp downsampled beads
      const oversample = 6;
      const sampleW = cols * oversample;
      const sampleH = rows * oversample;
      const sampleCanvas = document.createElement('canvas');
      sampleCanvas.width = sampleW;
      sampleCanvas.height = sampleH;
      const ctx = sampleCanvas.getContext('2d', { willReadFrequently: true });
      ctx.clearRect(0, 0, sampleW, sampleH);

      const zoomFactor = state.params.zoom / 100;
      const fitScale = Math.min(sampleW / srcW, sampleH / srcH);
      const drawW = srcW * fitScale;
      const drawH = srcH * fitScale;
      const offsetPxX = (state.params.offsetX / 100) * sampleW;
      const offsetPxY = (state.params.offsetY / 100) * sampleH;

      ctx.save();
      ctx.translate(sampleW / 2 + offsetPxX, sampleH / 2 + offsetPxY);
      ctx.scale(zoomFactor, zoomFactor);
      ctx.imageSmoothingEnabled = true;
      ctx.imageSmoothingQuality = 'high';
      ctx.drawImage(state.bgRemovedCanvas, -drawW / 2, -drawH / 2, drawW, drawH);
      ctx.restore();

      const pixels = ctx.getImageData(0, 0, sampleW, sampleH).data;
      const cellW = sampleW / cols;
      const cellH = sampleH / rows;

      // Step A: Center-weighted detail-preserving cell sampling into floating-point RGB buffer
      const validMask = Array.from({ length: rows }, () => new Uint8Array(cols));
      const rgbBuf = Array.from({ length: rows }, () => Array(cols).fill(null));
      const isPhotoMode = state.params.renderMode === 'photo';

      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          const x0 = Math.floor(c * cellW);
          const y0 = Math.floor(r * cellH);
          const x1 = Math.max(x0 + 1, Math.floor((c + 1) * cellW));
          const y1 = Math.max(y0 + 1, Math.floor((r + 1) * cellH));
          const cx = (x0 + x1 - 1) / 2;
          const cy = (y0 + y1 - 1) / 2;
          const maxRad = Math.max(1, Math.hypot((x1 - x0) / 2, (y1 - y0) / 2));

          let rSum = 0, gSum = 0, bSum = 0, wSum = 0, opaquePx = 0, totalPx = 0;
          for (let py = y0; py < y1; py++) {
            for (let px = x0; px < x1; px++) {
              const idx = (py * sampleW + px) * 4;
              const a = pixels[idx + 3];
              totalPx++;
              if (a > 90) {
                // Center-weighted Gaussian-like weight preserves fine facial features & crisp edges
                const distNorm = Math.hypot(px - cx, py - cy) / maxRad;
                const weight = isPhotoMode ? (1.45 - 0.65 * distNorm) : (1.7 - 0.9 * distNorm);
                rSum += pixels[idx] * weight;
                gSum += pixels[idx + 1] * weight;
                bSum += pixels[idx + 2] * weight;
                wSum += weight;
                opaquePx++;
              }
            }
          }

          if (opaquePx > 0 && opaquePx / Math.max(1, totalPx) >= 0.35 && wSum > 0) {
            validMask[r][c] = 1;
            rgbBuf[r][c] = [rSum / wSum, gSum / wSum, bSum / wSum];
          }
        }
      }

      // Step B: Subtle feature-preserving Unsharp Mask (enhances eyes, outlines & photo details)
      const sharpStrength = isPhotoMode ? 0.28 : 0.14;
      const sharpBuf = Array.from({ length: rows }, () => Array(cols).fill(null));
      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          if (!validMask[r][c]) continue;
          const cur = rgbBuf[r][c];
          let nr = 0, ng = 0, nb = 0, nCnt = 0;
          const dirs = [[-1, 0], [1, 0], [0, -1], [0, 1]];
          for (const [dr, dc] of dirs) {
            const rr = r + dr, cc = c + dc;
            if (rr >= 0 && rr < rows && cc >= 0 && cc < cols && validMask[rr][cc]) {
              nr += rgbBuf[rr][cc][0];
              ng += rgbBuf[rr][cc][1];
              nb += rgbBuf[rr][cc][2];
              nCnt++;
            }
          }
          if (nCnt > 0) {
            const avgR = nr / nCnt, avgG = ng / nCnt, avgB = nb / nCnt;
            sharpBuf[r][c] = [
              Math.max(0, Math.min(255, cur[0] + (cur[0] - avgR) * sharpStrength)),
              Math.max(0, Math.min(255, cur[1] + (cur[1] - avgG) * sharpStrength)),
              Math.max(0, Math.min(255, cur[2] + (cur[2] - avgB) * sharpStrength))
            ];
          } else {
            sharpBuf[r][c] = [cur[0], cur[1], cur[2]];
          }
        }
      }

      // Step C: Apply Contrast & Saturation adjustments for lifelike tone separation
      const contrastFactor = 1 + (state.params.contrast / 100);
      const satFactor = 1 + (state.params.saturation / 100);
      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          const px = sharpBuf[r][c];
          if (!px) continue;
          // Contrast around perceptual midpoint 128
          let cr = (px[0] - 128) * contrastFactor + 128;
          let cg = (px[1] - 128) * contrastFactor + 128;
          let cb = (px[2] - 128) * contrastFactor + 128;
          // Saturation around Rec.709 luminance
          const lum = 0.2126 * cr + 0.7152 * cg + 0.0722 * cb;
          cr = lum + (cr - lum) * satFactor;
          cg = lum + (cg - lum) * satFactor;
          cb = lum + (cb - lum) * satFactor;
          px[0] = Math.max(0, Math.min(255, cr));
          px[1] = Math.max(0, Math.min(255, cg));
          px[2] = Math.max(0, Math.min(255, cb));
        }
      }

      // Step D: Alpha-Aware Floyd-Steinberg Dithering + CIELAB Quantization
      const ditherFactor = Math.max(0, Math.min(1, state.params.dither / 100));
      const grid = Array.from({ length: rows }, () => Array(cols).fill(null));

      const distributeError = (rr, cc, er, eg, eb, weight) => {
        if (rr < 0 || rr >= rows || cc < 0 || cc >= cols || !validMask[rr][cc]) return;
        const target = sharpBuf[rr][cc];
        target[0] = Math.max(0, Math.min(255, target[0] + er * weight));
        target[1] = Math.max(0, Math.min(255, target[1] + eg * weight));
        target[2] = Math.max(0, Math.min(255, target[2] + eb * weight));
      };

      for (let r = 0; r < rows; r++) {
        // Serpentine scanning prevents directional dithering streaks in photos
        const leftToRight = (r % 2 === 0);
        const cStart = leftToRight ? 0 : cols - 1;
        const cEnd = leftToRight ? cols : -1;
        const cStep = leftToRight ? 1 : -1;

        for (let c = cStart; c !== cEnd; c += cStep) {
          if (!validMask[r][c]) continue;
          const px = sharpBuf[r][c];
          const baseColor = findNearestBeadColor(Math.round(px[0]), Math.round(px[1]), Math.round(px[2]));

          // Diffuse clamped quantization error to opaque neighbors only
          if (ditherFactor > 0) {
            const clampErr = (v) => Math.max(-68, Math.min(68, v));
            const er = clampErr(px[0] - baseColor.r) * ditherFactor;
            const eg = clampErr(px[1] - baseColor.g) * ditherFactor;
            const eb = clampErr(px[2] - baseColor.b) * ditherFactor;
            const dir = leftToRight ? 1 : -1;

            distributeError(r, c + dir, er, eg, eb, 7 / 16);
            distributeError(r + 1, c - dir, er, eg, eb, 3 / 16);
            distributeError(r + 1, c, er, eg, eb, 5 / 16);
            distributeError(r + 1, c + dir, er, eg, eb, 1 / 16);
          }

          // Apply persistent user color replacements after base quantization
          const mappedCode = state.colorMap[baseColor.code];
          grid[r][c] = (mappedCode && PALETTE_BY_CODE[mappedCode]) ? PALETTE_BY_CODE[mappedCode] : baseColor;
        }
      }

      state.currentPattern = {
        width: cols,
        height: rows,
        beadSizeMm: state.params.beadSizeMm,
        grid
      };
      state.undoStack = [];
      updateUndoButton();
      updatePatternStats();
      renderBeadPreview();
      if (!dom.replacePopover.classList.contains('hidden')) {
        renderReplaceSourceList();
      }
    }

    function updatePatternStats() {
      const pat = state.currentPattern;
      if (!pat) return;

      const totalBeads = countBeadsInGrid(pat.grid);
      const physW = (pat.width * pat.beadSizeMm) / 10;
      const physH = (pat.height * pat.beadSizeMm) / 10;
      const pctW = Math.round((physW / state.params.boardWidthCm) * 100);
      const pctH = Math.round((physH / state.params.boardHeightCm) * 100);

      dom.statGridDim.textContent = `${pat.width}×${pat.height}`;
      dom.statPhysicalDim.textContent = `${physW.toFixed(1)}×${physH.toFixed(1)} cm (${Math.max(pctW, pctH)}%)`;
      dom.statTotalBeads.textContent = `${totalBeads} 顆`;

      // Sync difficulty badge based on total bead count
      let activeDiff = 'medium';
      let diffLabel = '中等';
      if (totalBeads <= 250) {
        activeDiff = 'easy';
        diffLabel = '簡單';
      } else if (totalBeads > 700) {
        activeDiff = 'hard';
        diffLabel = '困難精細';
      }
      dom.difficultyHint.textContent = `目前：${diffLabel} (${totalBeads} 顆)`;

      dom.diffBtns.forEach((btn) => {
        const isActive = btn.dataset.diff === activeDiff;
        btn.classList.toggle('border-indigo-600', isActive);
        btn.classList.toggle('bg-indigo-600', isActive);
        btn.classList.toggle('text-white', isActive);
        btn.classList.toggle('border-slate-200', !isActive);
        btn.classList.toggle('bg-white', !isActive);
        btn.classList.toggle('text-slate-700', !isActive);
      });
    }

    function applyDifficultyPreset(level) {
      if (!state.currentPattern) return;
      const { maxCols, maxRows } = getBoardCapacity();
      const pat = state.currentPattern;
      const currentTotal = Math.max(1, countBeadsInGrid(pat.grid));
      const fillRatio = Math.max(0.18, Math.min(0.95, currentTotal / (pat.width * pat.height)));
      const aspect = pat.height / Math.max(1, pat.width);

      const targetBeads = level === 'easy' ? 180 : level === 'medium' ? 480 : 1150;
      let idealWidth = Math.round(Math.sqrt(targetBeads / (fillRatio * Math.max(0.4, aspect))));
      const maxWidthByHeight = Math.floor(maxRows / Math.max(0.25, aspect));
      idealWidth = Math.max(5, Math.min(maxCols, maxWidthByHeight, idealWidth));

      state.params.lockGridAspect = true;
      dom.toggleLockAspect.checked = true;
      state.params.gridWidth = idealWidth;
      convertToBeadPattern();

      const names = { easy: '簡單', medium: '中等', hard: '困難精細' };
      showToast(`已切換為「${names[level]}」模式（寬度 ${idealWidth} 顆，豆板大小維持不變）`);
    }

    // =========================================================================
    // 7. BEAD PREVIEW RENDERING, ZOOM/PAN & MANUAL FINE-TUNING TOOLS
    // =========================================================================
    function renderBeadPreview() {
      const pat = state.currentPattern;
      if (!pat) return;

      const canvas = dom.beadPreviewCanvas;
      const rect = dom.previewCanvasBox.getBoundingClientRect();
      const cssW = Math.max(200, Math.round(rect.width || 360));
      const cssH = Math.max(200, Math.round(rect.height || 360));
      const dpr = window.devicePixelRatio || 1;
      canvas.width = Math.round(cssW * dpr);
      canvas.height = Math.round(cssH * dpr);

      const ctx = canvas.getContext('2d');
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      ctx.clearRect(0, 0, cssW, cssH);

      // Anchor scale to pegboard physical size so switching difficulty doesn't make the board frame jump
      const boardMmW = state.params.boardWidthCm * 10;
      const boardMmH = state.params.boardHeightCm * 10;
      const patMmW = pat.width * pat.beadSizeMm;
      const patMmH = pat.height * pat.beadSizeMm;

      const refW = state.params.showBoardFrame ? Math.max(boardMmW, patMmW, 1) : Math.max(patMmW, 1);
      const refH = state.params.showBoardFrame ? Math.max(boardMmH, patMmH, 1) : Math.max(patMmH, 1);

      const pad = 20;
      const pxPerMm = Math.min((cssW - pad * 2) / refW, (cssH - pad * 2) / refH);
      const cellPx = pat.beadSizeMm * pxPerMm;
      const patPxW = pat.width * cellPx;
      const patPxH = pat.height * cellPx;
      const patX = (cssW - patPxW) / 2;
      const patY = (cssH - patPxH) / 2;

      state.previewView.layout = {
        cssW,
        cssH,
        cellPx,
        patX,
        patY,
        cols: pat.width,
        rows: pat.height
      };

      const { zoom, panX, panY } = state.previewView;

      ctx.save();
      ctx.translate(cssW / 2 + panX, cssH / 2 + panY);
      ctx.scale(zoom, zoom);
      ctx.translate(-cssW / 2, -cssH / 2);

      // 1) Pegboard Outline Frame (Real Ratio)
      if (state.params.showBoardFrame) {
        const bW = boardMmW * pxPerMm;
        const bH = boardMmH * pxPerMm;
        const bX = (cssW - bW) / 2;
        const bY = (cssH - bH) / 2;

        ctx.fillStyle = 'rgba(255, 255, 255, 0.85)';
        ctx.strokeStyle = '#94a3b8';
        ctx.lineWidth = 1.5 / zoom;
        ctx.beginPath();
        ctx.roundRect(bX, bY, bW, bH, 6 / zoom);
        ctx.fill();
        ctx.stroke();

        // Corner pegboard indicator label
        ctx.fillStyle = '#64748b';
        ctx.font = `600 ${10 / zoom}px Inter, sans-serif`;
        ctx.textAlign = 'left';
        ctx.textBaseline = 'top';
        ctx.fillText(`豆板 ${state.params.boardWidthCm}×${state.params.boardHeightCm} cm`, bX + 5 / zoom, bY + 4 / zoom);
      }

      // 2) Pattern Background Grid
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(patX, patY, patPxW, patPxH);

      // Draw Beads (always clean beads without color code text even at max zoom)
      for (let r = 0; r < pat.height; r++) {
        for (let c = 0; c < pat.width; c++) {
          const bead = pat.grid[r][c];
          const x = patX + c * cellPx;
          const y = patY + r * cellPx;

          if (bead) {
            const cx = x + cellPx / 2;
            const cy = y + cellPx / 2;
            const radius = cellPx * 0.45;

            ctx.fillStyle = bead.hex;
            ctx.beginPath();
            ctx.arc(cx, cy, radius, 0, Math.PI * 2);
            ctx.fill();

            // Subtle bead outline
            ctx.strokeStyle = 'rgba(15,23,42,0.18)';
            ctx.lineWidth = 0.6 / zoom;
            ctx.stroke();

            // Subtle bead center hole
            if (cellPx * zoom >= 8) {
              ctx.fillStyle = 'rgba(255,255,255,0.45)';
              ctx.beginPath();
              ctx.arc(cx, cy, radius * 0.24, 0, Math.PI * 2);
              ctx.fill();
            }
          }
        }
      }

      // Fine Grid & 5x5 Helper Lines
      for (let c = 0; c <= pat.width; c++) {
        const x = patX + c * cellPx;
        ctx.beginPath();
        ctx.moveTo(x, patY);
        ctx.lineTo(x, patY + patPxH);
        const isMajor = c % 5 === 0 || c === pat.width;
        ctx.strokeStyle = isMajor ? 'rgba(143, 93, 20, 0.45)' : 'rgba(148, 136, 122, 0.25)';
        ctx.lineWidth = (isMajor ? 1.1 : 0.5) / zoom;
        ctx.stroke();
      }
      for (let r = 0; r <= pat.height; r++) {
        const y = patY + r * cellPx;
        ctx.beginPath();
        ctx.moveTo(patX, y);
        ctx.lineTo(patX + patPxW, y);
        const isMajor = r % 5 === 0 || r === pat.height;
        ctx.strokeStyle = isMajor ? 'rgba(143, 93, 20, 0.45)' : 'rgba(148, 136, 122, 0.25)';
        ctx.lineWidth = (isMajor ? 1.1 : 0.5) / zoom;
        ctx.stroke();
      }

      ctx.restore();
    }

    function updatePreviewZoomUI() {
      const activeZoom = state.activeTab === 'source' ? state.sourceView.zoom : state.previewView.zoom;
      dom.previewZoomLabel.textContent = `${Math.round(activeZoom * 100)}%`;
    }

    function setPreviewZoom(nextZoom, anchorX = null, anchorY = null) {
      const isSource = state.activeTab === 'source';
      const view = isSource ? state.sourceView : state.previewView;
      const maxZoom = isSource ? 5 : 4;
      const clamped = Math.max(1, Math.min(maxZoom, Number(nextZoom.toFixed(2))));
      const prevZoom = view.zoom;
      if (clamped === prevZoom) return;

      if (clamped === 1) {
        view.zoom = 1;
        view.panX = 0;
        view.panY = 0;
      } else {
        const dr = dom.sourcePreviewCanvas._drawRect;
        const lay = state.previewView.layout;
        const cssW = isSource ? (dr ? dr.cssW : 360) : (lay ? lay.cssW : 360);
        const cssH = isSource ? (dr ? dr.cssH : 360) : (lay ? lay.cssH : 360);
        const ax = anchorX !== null ? anchorX : cssW / 2;
        const ay = anchorY !== null ? anchorY : cssH / 2;
        const ratio = clamped / prevZoom;
        view.panX = (ax - cssW / 2) - ratio * ((ax - cssW / 2) - view.panX);
        view.panY = (ay - cssH / 2) - ratio * ((ay - cssH / 2) - view.panY);
        view.zoom = clamped;
      }

      updatePreviewZoomUI();
      if (isSource) renderSourcePreview();
      else renderBeadPreview();
    }

    function getPreviewCellAtClientPos(clientX, clientY) {
      try {
        const lay = state.previewView.layout;
        if (!lay || !state.currentPattern) return null;

        const rect = dom.beadPreviewCanvas.getBoundingClientRect();
        if (!rect.width || !rect.height) return null;

        const { cssW, cssH } = lay;
        if (!Number.isFinite(cssW) || !Number.isFinite(cssH) || !Number.isFinite(lay.cellPx) || lay.cellPx <= 0) return null;

        const canvasX = ((clientX - rect.left) / rect.width) * cssW;
        const canvasY = ((clientY - rect.top) / rect.height) * cssH;

        const { zoom, panX, panY } = state.previewView;
        if (!Number.isFinite(zoom) || zoom <= 0) return null;

        const worldX = (canvasX - cssW / 2 - panX) / zoom + cssW / 2;
        const worldY = (canvasY - cssH / 2 - panY) / zoom + cssH / 2;

        const col = Math.floor((worldX - lay.patX) / lay.cellPx);
        const row = Math.floor((worldY - lay.patY) / lay.cellPx);

        if (!Number.isInteger(col) || !Number.isInteger(row)) return null;
        if (col < 0 || col >= lay.cols || row < 0 || row >= lay.rows) return null;
        return { col, row };
      } catch (err) {
        return null;
      }
    }

    function pushUndoSnapshot(snapshot) {
      state.undoStack.push(snapshot);
      if (state.undoStack.length > 30) state.undoStack.shift();
      updateUndoButton();
    }

    function updateUndoButton() {
      dom.btnUndoEdit.disabled = state.undoStack.length === 0;
    }

    function updateColorMapUI() {
      const count = Object.keys(state.colorMap).length;
      dom.colorMapStatusRow.classList.toggle('hidden', count === 0);
      dom.colorMapStatusRow.classList.toggle('flex', count > 0);
      dom.colorMapStatusText.textContent = `已保留 ${count} 項換色規則（縮放不遺失）`;
    }

    function applyToolAtCell(col, row, options = {}) {
      try {
        const pat = state.currentPattern;
        if (!pat || !Number.isInteger(col) || !Number.isInteger(row)) return false;
        if (row < 0 || row >= pat.height || col < 0 || col >= pat.width) return false;
        const rowArr = pat.grid[row];
        if (!rowArr) return false;

        const currentBead = rowArr[col];

        if (state.editTool === 'brush') {
          if (currentBead && currentBead.code === state.selectedBeadColor.code) return false;
          rowArr[col] = state.selectedBeadColor;
          return true;
        }

        if (state.editTool === 'eraser') {
          if (!currentBead) return false;
          rowArr[col] = null;
          return true;
        }

        if (state.editTool === 'eyedropper') {
          if (currentBead) {
            selectBeadColor(currentBead);
            setEditTool('brush');
            showToast(`已吸取顏色：${currentBead.code} ${currentBead.name}`);
          }
          return false;
        }

        if (state.editTool === 'replace') {
          if (!currentBead) return false;
          // Hold Shift to replace only this single bead instead of all beads of the same color
          if (options.singleBead) {
            if (currentBead.code === state.selectedBeadColor.code) return false;
            rowArr[col] = state.selectedBeadColor;
            return true;
          }
          replaceColorInCurrentPattern(currentBead.code, state.selectedBeadColor);
          return false;
        }
        return false;
      } catch (err) {
        return false;
      }
    }

    function replaceColorInCurrentPattern(fromCode, targetColor) {
      const pat = state.currentPattern;
      if (!pat || !fromCode || !targetColor) return;
      if (fromCode === targetColor.code) {
        showToast('來源色與目標色相同');
        return;
      }
      const snapshot = {
        grid: cloneGrid(pat.grid),
        colorMap: { ...state.colorMap }
      };
      let count = 0;
      for (let r = 0; r < pat.height; r++) {
        for (let c = 0; c < pat.width; c++) {
          if (pat.grid[r][c] && pat.grid[r][c].code === fromCode) {
            pat.grid[r][c] = targetColor;
            count++;
          }
        }
      }
      if (count > 0) {
        // Persist & chain color replacement rule so scaling/zooming retains the change
        Object.keys(state.colorMap).forEach((origCode) => {
          if (state.colorMap[origCode] === fromCode) {
            if (origCode === targetColor.code) {
              delete state.colorMap[origCode];
            } else {
              state.colorMap[origCode] = targetColor.code;
            }
          }
        });
        state.colorMap[fromCode] = targetColor.code;

        pushUndoSnapshot(snapshot);
        updateColorMapUI();
        updatePatternStats();
        renderBeadPreview();
        renderReplaceSourceList();
        showToast(`已將 ${count} 顆 ${fromCode} 轉換為 ${targetColor.code} ${targetColor.name}（縮放將自動保留）`);
      }
    }

    function onBeadCanvasPointerDown(e) {
      if (!state.currentPattern || state.activeTab !== 'bead') return;
      setPaletteOpen(false);
      setReplaceOpen(false);

      const pt = getPointerClientCoords(e);

      // Right/Middle mouse button or Pan tool -> pan preview
      if (e.button === 1 || e.button === 2 || state.editTool === 'pan') {
        if (e.cancelable) e.preventDefault();
        state.isPanningPreview = true;
        state.panStart = {
          x: pt.x,
          y: pt.y,
          panX: state.previewView.panX,
          panY: state.previewView.panY
        };
        return;
      }

      const cell = getPreviewCellAtClientPos(pt.x, pt.y);
      if (!cell) return;
      if (e.cancelable) e.preventDefault();

      const isSingleReplace = state.editTool === 'replace' && Boolean(e.shiftKey);
      if (state.editTool === 'eyedropper' || (state.editTool === 'replace' && !isSingleReplace)) {
        applyToolAtCell(cell.col, cell.row, { singleBead: false });
        return;
      }

      state.isPainting = true;
      state.strokeChanged = false;
      state.strokeSingleReplace = isSingleReplace;
      state.strokeSnapshot = {
        grid: cloneGrid(state.currentPattern.grid),
        colorMap: { ...state.colorMap }
      };

      if (applyToolAtCell(cell.col, cell.row, { singleBead: isSingleReplace })) {
        state.strokeChanged = true;
        updatePatternStats();
        renderBeadPreview();
      }
    }

    function onBeadCanvasPointerMove(e) {
      if (state.isPanningPreview) {
        if (e.cancelable) e.preventDefault();
        const pt = getPointerClientCoords(e);
        state.previewView.panX = state.panStart.panX + (pt.x - state.panStart.x);
        state.previewView.panY = state.panStart.panY + (pt.y - state.panStart.y);
        renderBeadPreview();
        return;
      }
      if (!state.isPainting) return;
      if (e.cancelable) e.preventDefault();
      const pt = getPointerClientCoords(e);
      const cell = getPreviewCellAtClientPos(pt.x, pt.y);
      if (!cell) return;

      if (applyToolAtCell(cell.col, cell.row, { singleBead: state.strokeSingleReplace })) {
        state.strokeChanged = true;
        updatePatternStats();
        renderBeadPreview();
      }
    }

    function onBeadCanvasPointerUp() {
      if (state.isPanningPreview) {
        state.isPanningPreview = false;
      }
      if (state.isPainting) {
        if (state.strokeChanged && state.strokeSnapshot) {
          pushUndoSnapshot(state.strokeSnapshot);
          if (!dom.replacePopover.classList.contains('hidden')) {
            renderReplaceSourceList();
          }
        }
        state.isPainting = false;
        state.strokeChanged = false;
        state.strokeSingleReplace = false;
        state.strokeSnapshot = null;
      }
    }

    // =========================================================================
    // 8. COMPACT CAT-PAW PALETTE & ONE-CLICK REPLACE UI
    // =========================================================================
    function setPaletteOpen(open) {
      dom.palettePopover.classList.toggle('hidden', !open);
      if (open) dom.replacePopover.classList.add('hidden');
    }

    function setReplaceOpen(open) {
      dom.replacePopover.classList.toggle('hidden', !open);
      if (open) {
        dom.palettePopover.classList.add('hidden');
        renderReplaceSourceList();
      }
    }

    function selectBeadColor(color) {
      state.selectedBeadColor = color;
      dom.currentColorPaw.innerHTML = createCatPawSvg(color.hex, 16);
      dom.currentColorCode.textContent = color.code;
      dom.paletteHoverLabel.textContent = `${color.code} ${color.name}`;

      dom.paletteGrid.querySelectorAll('button').forEach((btn) => {
        const active = btn.dataset.code === color.code;
        btn.classList.toggle('ring-2', active);
        btn.classList.toggle('ring-indigo-500', active);
        btn.classList.toggle('bg-indigo-50', active);
      });
    }

    function renderPaletteGrid() {
      dom.paletteGrid.innerHTML = '';
      dom.replaceTargetGrid.innerHTML = '';

      BEAD_PALETTE.forEach((c) => {
        // 1) Brush Popover Swatch (Cat Paw)
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.dataset.code = c.code;
        btn.title = `${c.code} ${c.name}`;
        btn.className = 'w-6 h-6 rounded-md flex items-center justify-center hover:scale-110 transition cursor-pointer';
        btn.innerHTML = createCatPawSvg(c.hex, 18);
        btn.addEventListener('mouseenter', () => {
          dom.paletteHoverLabel.textContent = `${c.code} ${c.name}`;
        });
        btn.addEventListener('click', () => {
          selectBeadColor(c);
          setEditTool('brush');
          setPaletteOpen(false);
        });
        dom.paletteGrid.appendChild(btn);

        // 2) Replace Target Swatch (Cat Paw)
        const rBtn = document.createElement('button');
        rBtn.type = 'button';
        rBtn.dataset.code = c.code;
        rBtn.title = `${c.code} ${c.name}`;
        rBtn.className = 'w-6 h-6 rounded-md flex items-center justify-center hover:scale-110 transition cursor-pointer';
        rBtn.innerHTML = createCatPawSvg(c.hex, 18);
        rBtn.addEventListener('click', (e) => {
          e.stopPropagation();
          selectReplaceTargetColor(c);
        });
        dom.replaceTargetGrid.appendChild(rBtn);
      });

      selectReplaceTargetColor(state.replaceTargetColor);
    }

    function selectReplaceTargetColor(color) {
      state.replaceTargetColor = color;
      dom.replaceTargetLabel.textContent = `${color.code} ${color.name}`;
      dom.replaceTargetGrid.querySelectorAll('button').forEach((b) => {
        const active = b.dataset.code === color.code;
        b.classList.toggle('ring-2', active);
        b.classList.toggle('ring-indigo-500', active);
        b.classList.toggle('bg-indigo-50', active);
      });
    }

    function renderReplaceSourceList() {
      dom.replaceSourceList.innerHTML = '';
      const pat = state.currentPattern;
      if (!pat) return;

      const counts = new Map();
      for (let r = 0; r < pat.height; r++) {
        for (let c = 0; c < pat.width; c++) {
          const b = pat.grid[r][c];
          if (b) counts.set(b.code, (counts.get(b.code) || 0) + 1);
        }
      }

      const sorted = Array.from(counts.entries()).sort((a, b) => b[1] - a[1]);
      if (sorted.length === 0) {
        dom.replaceSourceList.innerHTML = '<span class="text-[11px] text-slate-400 px-1">目前圖紙沒有豆珠</span>';
        state.replaceSourceCode = null;
        return;
      }

      if (!state.replaceSourceCode || !counts.has(state.replaceSourceCode)) {
        const targetCode = state.replaceTargetColor ? state.replaceTargetColor.code : null;
        const diffEntry = sorted.find(([code]) => code !== targetCode);
        state.replaceSourceCode = diffEntry ? diffEntry[0] : sorted[0][0];
      }

      sorted.forEach(([code, cnt]) => {
        const col = PALETTE_BY_CODE[code];
        if (!col) return;
        const btn = document.createElement('button');
        btn.type = 'button';
        const active = state.replaceSourceCode === code;
        btn.className = `inline-flex items-center gap-1 px-1.5 py-0.5 rounded-lg text-[10px] font-semibold border transition cursor-pointer ${
          active ? 'border-indigo-600 bg-indigo-50 text-indigo-800' : 'border-slate-200 bg-white text-slate-700 hover:bg-slate-100'
        }`;
        btn.innerHTML = `${createCatPawSvg(col.hex, 13)}<span>${code}</span><span class="text-slate-400">(${cnt})</span>`;
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          state.replaceSourceCode = code;
          renderReplaceSourceList();
        });
        dom.replaceSourceList.appendChild(btn);
      });
    }

    function setEditTool(tool) {
      state.editTool = tool;
      const map = {
        brush: dom.btnToolBrush,
        eraser: dom.btnToolEraser,
        eyedropper: dom.btnToolEyedropper,
        replace: dom.btnToolReplace,
        pan: dom.btnToolPan
      };
      Object.entries(map).forEach(([key, el]) => {
        const active = key === tool;
        el.classList.toggle('bg-indigo-600', active);
        el.classList.toggle('text-white', active);
        el.classList.toggle('shadow-sm', active);
        el.classList.toggle('bg-white', !active);
        el.classList.toggle('text-slate-700', !active);
        el.classList.toggle('border', !active);
        el.classList.toggle('border-slate-200', !active);
      });
      dom.beadPreviewCanvas.style.cursor = tool === 'pan' ? 'grab' : 'crosshair';
    }

    // =========================================================================
    // 9. A4 SHEET COMPOSER (210mm x 297mm) — TRIM, ARRANGE, DRAG & RENDER
    // =========================================================================
    function trimGridWithPadding(fullGrid, pad = 1) {
      const rows = fullGrid.length;
      const cols = fullGrid[0] ? fullGrid[0].length : 0;
      let minR = rows, maxR = -1, minC = cols, maxC = -1;

      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          if (fullGrid[r][c]) {
            if (r < minR) minR = r;
            if (r > maxR) maxR = r;
            if (c < minC) minC = c;
            if (c > maxC) maxC = c;
          }
        }
      }

      if (maxR < minR || maxC < minC) {
        return { grid: cloneGrid(fullGrid), width: cols, height: rows };
      }

      // Preserve 1-cell margin around content without exceeding original grid bounds
      const r0 = Math.max(0, minR - pad);
      const r1 = Math.min(rows - 1, maxR + pad);
      const c0 = Math.max(0, minC - pad);
      const c1 = Math.min(cols - 1, maxC + pad);

      const trimmed = [];
      for (let r = r0; r <= r1; r++) {
        trimmed.push(fullGrid[r].slice(c0, c1 + 1));
      }
      return {
        grid: trimmed,
        width: c1 - c0 + 1,
        height: r1 - r0 + 1
      };
    }

    function applyItemTrimState(item, trimEnabled) {
      item.trimEmpty = Boolean(trimEnabled);
      if (item.trimEmpty) {
        const res = trimGridWithPadding(item.fullGrid, 1);
        item.grid = res.grid;
        item.width = res.width;
        item.height = res.height;
      } else {
        item.grid = cloneGrid(item.fullGrid);
        item.width = item.fullWidth;
        item.height = item.fullHeight;
      }
    }

    function getItemCellMm(item) {
      return item.mode === 'enlarge' ? item.beadSizeMm * item.enlargeScale : item.beadSizeMm;
    }

    function getItemBoundsMm(item) {
      const cellMm = getItemCellMm(item);
      const headerMm = 6;
      const w = item.width * cellMm;
      const h = item.height * cellMm + headerMm;
      return { x: item.xMm, y: item.yMm, w, h, gridY: item.yMm + headerMm, gridH: item.height * cellMm, cellMm };
    }

    function addCurrentPatternToA4() {
      if (!state.currentPattern) return;
      const pat = state.currentPattern;
      const title = (dom.patternNameInput.value || '').trim() || `圖案 #${state.a4.nextId}`;

      const item = {
        id: state.a4.nextId++,
        title,
        beadSizeMm: pat.beadSizeMm,
        fullWidth: pat.width,
        fullHeight: pat.height,
        fullGrid: cloneGrid(pat.grid),
        width: pat.width,
        height: pat.height,
        grid: cloneGrid(pat.grid),
        trimEmpty: false,
        mode: '1:1', // '1:1' | 'enlarge'
        enlargeScale: 1.6,
        showCodes: true,
        xMm: A4_MARGIN_MM,
        yMm: A4_MARGIN_MM
      };

      // Smart initial offset so stacked additions remain visible
      const count = state.a4.items.length;
      const b = getItemBoundsMm(item);
      item.xMm = Math.min(A4_W_MM - A4_MARGIN_MM - b.w, A4_MARGIN_MM + (count % 3) * 14);
      item.yMm = Math.min(A4_H_MM - CALIBRATION_RESERVE_MM - b.h, A4_MARGIN_MM + Math.floor(count / 3) * 18 + (count % 3) * 10);
      item.xMm = Math.max(A4_MARGIN_MM, item.xMm);
      item.yMm = Math.max(A4_MARGIN_MM, item.yMm);

      state.a4.items.push(item);
      state.a4.selectedId = item.id;
      updateInspectorUI();
      renderA4Canvas();
      showToast(`已將「${title}」加入 A4 畫布`);
    }

    function autoArrangeA4Items() {
      const items = state.a4.items;
      if (items.length === 0) {
        showToast('A4 畫布上目前沒有圖案');
        return;
      }

      const usableW = A4_W_MM - A4_MARGIN_MM * 2;
      const minGapX = 6;
      const gapY = 8;

      // Shelf / row packing starting from top-left
      const rows = [];
      let currentRow = [];
      let rowW = 0;
      let rowH = 0;

      items.forEach((item) => {
        const b = getItemBoundsMm(item);
        const neededW = currentRow.length === 0 ? b.w : rowW + minGapX + b.w;
        if (currentRow.length > 0 && neededW > usableW) {
          rows.push({ items: currentRow, totalW: rowW, maxH: rowH });
          currentRow = [];
          rowW = 0;
          rowH = 0;
        }
        currentRow.push({ item, w: b.w, h: b.h });
        rowW = currentRow.length === 1 ? b.w : rowW + minGapX + b.w;
        rowH = Math.max(rowH, b.h);
      });
      if (currentRow.length > 0) {
        rows.push({ items: currentRow, totalW: rowW, maxH: rowH });
      }

      // Position rows starting from top-left (y = A4_MARGIN_MM), distributing horizontal space evenly
      let cursorY = A4_MARGIN_MM;
      rows.forEach((row) => {
        const sumItemW = row.items.reduce((acc, entry) => acc + entry.w, 0);
        const freeW = Math.max(0, usableW - sumItemW);
        const evenGapX = row.items.length > 1
          ? Math.max(minGapX, Math.min(24, freeW / (row.items.length - 1)))
          : 0;

        let cursorX = A4_MARGIN_MM;
        row.items.forEach((entry) => {
          entry.item.xMm = Math.max(A4_MARGIN_MM, Math.min(A4_W_MM - A4_MARGIN_MM - entry.w, cursorX));
          entry.item.yMm = Math.max(A4_MARGIN_MM, Math.min(A4_H_MM - CALIBRATION_RESERVE_MM - entry.h, cursorY));
          cursorX += entry.w + evenGapX;
        });
        cursorY += row.maxH + gapY;
      });

      renderA4Canvas();
      showToast('已從左上角開始平均整理所有圖案');
    }

    function updateInspectorUI() {
      const hasItems = state.a4.items.length > 0;
      dom.a4EmptyHint.classList.toggle('hidden', hasItems);

      const item = state.a4.items.find((it) => it.id === state.a4.selectedId);
      if (!item) {
        dom.a4InspectorBar.classList.add('hidden');
        dom.a4InspectorBar.classList.remove('flex');
        return;
      }

      dom.a4InspectorBar.classList.remove('hidden');
      dom.a4InspectorBar.classList.add('flex');

      const cellMm = getItemCellMm(item);
      const wCm = ((item.width * cellMm) / 10).toFixed(1);
      const hCm = ((item.height * cellMm) / 10).toFixed(1);
      dom.selectedItemTitle.textContent = `${item.title} (${wCm}×${hCm}cm)`;

      const is1to1 = item.mode === '1:1';
      dom.btnMode1to1.classList.toggle('bg-indigo-600', is1to1);
      dom.btnMode1to1.classList.toggle('text-white', is1to1);
      dom.btnMode1to1.classList.toggle('text-slate-600', !is1to1);

      dom.btnModeEnlarge.classList.toggle('bg-indigo-600', !is1to1);
      dom.btnModeEnlarge.classList.toggle('text-white', !is1to1);
      dom.btnModeEnlarge.classList.toggle('text-slate-600', is1to1);

      dom.enlargeScaleBox.classList.toggle('hidden', is1to1);
      dom.enlargeScaleBox.classList.toggle('flex', !is1to1);

      dom.itemScaleSlider.value = String(Math.round(item.enlargeScale * 100));
      dom.itemScaleVal.textContent = `${item.enlargeScale.toFixed(1)}×`;
      dom.toggleShowCodes.checked = item.showCodes;
      dom.toggleTrimEmpty.checked = item.trimEmpty;
    }

    /**
     * Unified A4 renderer used for both live preview canvas and 300 DPI PNG/PDF export.
     */
    function drawA4SheetToContext(ctx, widthPx, heightPx, isExport = false) {
      const pxPerMm = widthPx / A4_W_MM;

      // Pure white A4 paper background
      ctx.fillStyle = '#FFFFFF';
      ctx.fillRect(0, 0, widthPx, heightPx);

      // Subtle printable margin guide (preview only)
      if (!isExport) {
        ctx.save();
        ctx.strokeStyle = 'rgba(148, 163, 184, 0.35)';
        ctx.setLineDash([4, 4]);
        ctx.lineWidth = 1;
        ctx.strokeRect(
          A4_MARGIN_MM * pxPerMm,
          A4_MARGIN_MM * pxPerMm,
          (A4_W_MM - A4_MARGIN_MM * 2) * pxPerMm,
          (A4_H_MM - A4_MARGIN_MM - CALIBRATION_RESERVE_MM) * pxPerMm
        );
        ctx.restore();
      }

      // Draw each pattern item
      state.a4.items.forEach((item) => {
        const b = getItemBoundsMm(item);
        const xPx = b.x * pxPerMm;
        const yPx = b.y * pxPerMm;
        const gridYPx = b.gridY * pxPerMm;
        const cellPx = b.cellMm * pxPerMm;
        const gridWPx = item.width * cellPx;
        const gridHPx = item.height * cellPx;

        // Header label above pattern
        const wCm = ((item.width * b.cellMm) / 10).toFixed(1);
        const hCm = ((item.height * b.cellMm) / 10).toFixed(1);
        const modeTag = item.mode === '1:1' ? '1:1 實際尺寸' : `放大 ${item.enlargeScale.toFixed(1)}×`;
        ctx.fillStyle = '#334155';
        ctx.font = `600 ${Math.max(8, 3.1 * pxPerMm)}px Inter, "Noto Sans TC", sans-serif`;
        ctx.textAlign = 'left';
        ctx.textBaseline = 'bottom';
        ctx.fillText(
          `${item.title} · ${item.width}×${item.height}格 · ${wCm}×${hCm}cm (${item.beadSizeMm}mm / ${modeTag})`,
          xPx,
          gridYPx - 1.1 * pxPerMm
        );

        // Pattern Grid Background
        ctx.fillStyle = '#FFFFFF';
        ctx.fillRect(xPx, gridYPx, gridWPx, gridHPx);

        // Draw Beads
        const showCodes = item.mode === 'enlarge' && item.showCodes && cellPx >= 11;
        for (let r = 0; r < item.height; r++) {
          for (let c = 0; c < item.width; c++) {
            const bead = item.grid[r][c];
            if (!bead) continue;
            const cx = xPx + (c + 0.5) * cellPx;
            const cy = gridYPx + (r + 0.5) * cellPx;
            const rad = cellPx * 0.44;

            ctx.fillStyle = bead.hex;
            ctx.beginPath();
            ctx.arc(cx, cy, rad, 0, Math.PI * 2);
            ctx.fill();

            ctx.strokeStyle = 'rgba(15,23,42,0.22)';
            ctx.lineWidth = Math.max(0.4, 0.12 * pxPerMm);
            ctx.stroke();

            if (!showCodes) {
              ctx.fillStyle = 'rgba(255,255,255,0.45)';
              ctx.beginPath();
              ctx.arc(cx, cy, rad * 0.22, 0, Math.PI * 2);
              ctx.fill();
            } else {
              ctx.fillStyle = getContrastTextColor(bead.hex);
              ctx.font = `700 ${Math.max(6, cellPx * 0.34)}px Inter, sans-serif`;
              ctx.textAlign = 'center';
              ctx.textBaseline = 'middle';
              ctx.fillText(bead.code, cx, cy + 0.2);
            }
          }
        }

        // 1x1 Subtle Grid & 5x5 Helper Grid Lines
        for (let c = 0; c <= item.width; c++) {
          const lx = xPx + c * cellPx;
          const isMajor = c % 5 === 0 || c === item.width;
          ctx.beginPath();
          ctx.moveTo(lx, gridYPx);
          ctx.lineTo(lx, gridYPx + gridHPx);
          ctx.strokeStyle = isMajor ? 'rgba(51, 65, 85, 0.65)' : 'rgba(148, 163, 184, 0.32)';
          ctx.lineWidth = isMajor ? Math.max(0.9, 0.26 * pxPerMm) : Math.max(0.4, 0.1 * pxPerMm);
          ctx.stroke();
        }
        for (let r = 0; r <= item.height; r++) {
          const ly = gridYPx + r * cellPx;
          const isMajor = r % 5 === 0 || r === item.height;
          ctx.beginPath();
          ctx.moveTo(xPx, ly);
          ctx.lineTo(xPx + gridWPx, ly);
          ctx.strokeStyle = isMajor ? 'rgba(51, 65, 85, 0.65)' : 'rgba(148, 163, 184, 0.32)';
          ctx.lineWidth = isMajor ? Math.max(0.9, 0.26 * pxPerMm) : Math.max(0.4, 0.1 * pxPerMm);
          ctx.stroke();
        }

        // Selection Highlight Border (preview only)
        if (!isExport && item.id === state.a4.selectedId) {
          ctx.save();
          ctx.strokeStyle = '#231F1D';
          ctx.lineWidth = 2;
          ctx.setLineDash([5, 3]);
          ctx.strokeRect(xPx - 3, yPx - 2, gridWPx + 6, b.h * pxPerMm + 4);
          ctx.restore();
        }
      });

      // Bottom 5cm Physical Calibration Ruler (Always drawn in exact mm)
      const rulerX = A4_MARGIN_MM * pxPerMm;
      const rulerY = (A4_H_MM - 11.5) * pxPerMm;
      const rulerLen = 50 * pxPerMm; // Exact 50mm = 5cm

      ctx.save();
      ctx.strokeStyle = '#0f172a';
      ctx.fillStyle = '#0f172a';
      ctx.lineWidth = Math.max(1, 0.35 * pxPerMm);

      // Baseline
      ctx.beginPath();
      ctx.moveTo(rulerX, rulerY);
      ctx.lineTo(rulerX + rulerLen, rulerY);
      ctx.stroke();

      // 0..5cm ticks (every 5mm)
      ctx.font = `600 ${Math.max(8, 2.8 * pxPerMm)}px Inter, sans-serif`;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'top';
      for (let mm = 0; mm <= 50; mm += 5) {
        const tx = rulerX + mm * pxPerMm;
        const isCm = mm % 10 === 0;
        const tickH = (isCm ? 3.2 : 1.8) * pxPerMm;
        ctx.beginPath();
        ctx.moveTo(tx, rulerY - tickH);
        ctx.lineTo(tx, rulerY);
        ctx.stroke();
        if (isCm) {
          ctx.fillText(`${mm / 10}`, tx, rulerY + 1.2 * pxPerMm);
        }
      }

      // Calibration Instruction Text
      ctx.textAlign = 'left';
      ctx.textBaseline = 'middle';
      ctx.font = `600 ${Math.max(8, 2.8 * pxPerMm)}px Inter, "Noto Sans TC", sans-serif`;
      ctx.fillText('5cm 實體比例尺校準線（列印請選「100% 實際大小 / 不縮放」）', rulerX + rulerLen + 4 * pxPerMm, rulerY - 0.5 * pxPerMm);

      ctx.textAlign = 'right';
      ctx.fillStyle = '#64748b';
      ctx.font = `500 ${Math.max(7.5, 2.5 * pxPerMm)}px Inter, sans-serif`;
      ctx.fillText('鼠鼠拼豆工房 · A4 (210×297mm)', (A4_W_MM - A4_MARGIN_MM) * pxPerMm, rulerY - 0.5 * pxPerMm);
      ctx.restore();
    }

    function renderA4Canvas() {
      const canvas = dom.a4Canvas;
      const rect = dom.a4CanvasWrapper.getBoundingClientRect();
      if (!rect.width || !rect.height) return;
      const dpr = window.devicePixelRatio || 1;
      canvas.width = Math.round(rect.width * dpr);
      canvas.height = Math.round(rect.height * dpr);
      const ctx = canvas.getContext('2d');
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      drawA4SheetToContext(ctx, rect.width, rect.height, false);
    }

    function getA4MmCoords(e) {
      const rect = dom.a4Canvas.getBoundingClientRect();
      const pt = getPointerClientCoords(e);
      return {
        xMm: ((pt.x - rect.left) / Math.max(1, rect.width)) * A4_W_MM,
        yMm: ((pt.y - rect.top) / Math.max(1, rect.height)) * A4_H_MM
      };
    }

    function onA4PointerDown(e) {
      const { xMm, yMm } = getA4MmCoords(e);
      // Hit-test topmost item first
      let hit = null;
      for (let i = state.a4.items.length - 1; i >= 0; i--) {
        const it = state.a4.items[i];
        const b = getItemBoundsMm(it);
        if (xMm >= b.x && xMm <= b.x + b.w && yMm >= b.y && yMm <= b.y + b.h) {
          hit = it;
          break;
        }
      }

      if (hit) {
        if (e.cancelable) e.preventDefault();
        state.a4.selectedId = hit.id;
        state.a4.draggingId = hit.id;
        state.a4.dragOffsetMm = { x: xMm - hit.xMm, y: yMm - hit.yMm };
        // Bring selected item to front
        const idx = state.a4.items.indexOf(hit);
        if (idx >= 0) {
          state.a4.items.splice(idx, 1);
          state.a4.items.push(hit);
        }
      } else {
        state.a4.selectedId = null;
      }
      updateInspectorUI();
      renderA4Canvas();
    }

    function onA4PointerMove(e) {
      if (!state.a4.draggingId) return;
      if (e.cancelable) e.preventDefault();
      const item = state.a4.items.find((it) => it.id === state.a4.draggingId);
      if (!item) return;

      const { xMm, yMm } = getA4MmCoords(e);
      const b = getItemBoundsMm(item);
      const nextX = xMm - state.a4.dragOffsetMm.x;
      const nextY = yMm - state.a4.dragOffsetMm.y;

      item.xMm = Math.max(4, Math.min(A4_W_MM - 4 - b.w, nextX));
      item.yMm = Math.max(4, Math.min(A4_H_MM - CALIBRATION_RESERVE_MM - b.h, nextY));
      renderA4Canvas();
    }

    function onA4PointerUp() {
      state.a4.draggingId = null;
    }

    // =========================================================================
    // 10. 300 DPI HIGH-RESOLUTION PNG & PDF EXPORT
    // =========================================================================
    function render300DpiA4Canvas() {
      // Exact 300 DPI A4 dimensions: 2480 x 3508 px
      const exportCanvas = document.createElement('canvas');
      exportCanvas.width = 2480;
      exportCanvas.height = 3508;
      const ctx = exportCanvas.getContext('2d');
      drawA4SheetToContext(ctx, 2480, 3508, true);
      return exportCanvas;
    }

    function exportA4PNG() {
      if (state.a4.items.length === 0) {
        showToast('請先將至少一張拼豆圖紙加入 A4 畫布');
        return;
      }
      try {
        const canvas = render300DpiA4Canvas();
        const link = document.createElement('a');
        link.download = `ShushuBead_A4_300DPI_${Date.now()}.png`;
        link.href = canvas.toDataURL('image/png');
        link.click();
        showToast('已匯出 300 DPI A4 PNG 圖檔！');
      } catch (err) {
        showToast('匯出 PNG 失敗，請重試');
      }
    }

    function exportA4PDF() {
      if (state.a4.items.length === 0) {
        showToast('請先將至少一張拼豆圖紙加入 A4 畫布');
        return;
      }
      try {
        if (!window.jspdf || !window.jspdf.jsPDF) {
          showToast('PDF 模組載入中，請改用 PNG 匯出或稍後重試');
          return;
        }
        const canvas = render300DpiA4Canvas();
        const imgData = canvas.toDataURL('image/png');
        const { jsPDF } = window.jspdf;
        const pdf = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'a4' });
        pdf.addImage(imgData, 'PNG', 0, 0, A4_W_MM, A4_H_MM, undefined, 'FAST');
        pdf.save(`ShushuBead_A4_300DPI_${Date.now()}.pdf`);
        showToast('已匯出 300 DPI 標準 A4 PDF 列印檔！');
      } catch (err) {
        showToast('匯出 PDF 時發生錯誤，請重試');
      }
    }

    // =========================================================================
    // 11. EVENT LISTENERS & INITIALIZATION
    // =========================================================================
    function handleUploadedFile(file) {
      if (!file || !file.type.startsWith('image/')) {
        showToast('請上傳有效的圖片檔案 (PNG / JPG / WebP)');
        return;
      }
      const reader = new FileReader();
      reader.onload = (ev) => {
        const img = new Image();
        img.onload = () => {
          const cleanName = file.name.replace(/\.[^.]+$/, '').slice(0, 18) || '自訂拼豆';
          openCropModal(img, true, cleanName);
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    }

    dom.btnCropImage.addEventListener('click', () => {
      if (!state.rawSourceImage) {
        showToast('請先上傳圖片或選擇範例圖');
        return;
      }
      openCropModal(state.rawSourceImage, false, null);
    });
    dom.cropAspectBtns.forEach((btn) => {
      btn.addEventListener('click', () => {
        const val = btn.dataset.cropAspect;
        resetCropRectToAspect(val === 'free' ? null : parseFloat(val));
      });
    });
    dom.btnCropReset.addEventListener('click', () => resetCropRectToAspect(null));
    dom.btnCropApply.addEventListener('click', applyCropAndConvert);
    dom.btnCropUseOriginal.addEventListener('click', () => {
      if (state.crop.isNewUpload && state.rawSourceImage) {
        state.sourceImage = state.rawSourceImage;
        state.preIllustSourceImage = null;
        state.illustration.applied = false;
        updateIllustrationUI();
        state.bgRemove.customColor = null;
        state.bgRemove.manualMask = null;
        state.colorMap = {};
        updateColorMapUI();
        if (state.crop.pendingName) dom.patternNameInput.value = state.crop.pendingName;
        closeCropModal();
        processBackgroundRemoval();
        showToast('已使用原圖並轉換為拼豆圖紙');
      } else {
        closeCropModal();
      }
    });
    dom.cropCanvas.addEventListener('mousedown', onCropPointerDown);
    window.addEventListener('mousemove', onCropPointerMove);
    window.addEventListener('mouseup', onCropPointerUp);
    dom.cropCanvas.addEventListener('touchstart', onCropPointerDown, { passive: false });
    window.addEventListener('touchmove', onCropPointerMove, { passive: false });
    window.addEventListener('touchend', onCropPointerUp);

    dom.dropZone.addEventListener('click', () => dom.fileInput.click());
    dom.fileInput.addEventListener('change', (e) => {
      if (e.target.files && e.target.files[0]) handleUploadedFile(e.target.files[0]);
      dom.fileInput.value = '';
    });
    dom.dropZone.addEventListener('dragover', (e) => {
      e.preventDefault();
      dom.dropZone.classList.add('border-indigo-500', 'bg-indigo-50');
    });
    dom.dropZone.addEventListener('dragleave', () => {
      dom.dropZone.classList.remove('border-indigo-500', 'bg-indigo-50');
    });
    dom.dropZone.addEventListener('drop', (e) => {
      e.preventDefault();
      dom.dropZone.classList.remove('border-indigo-500', 'bg-indigo-50');
      if (e.dataTransfer.files && e.dataTransfer.files[0]) handleUploadedFile(e.dataTransfer.files[0]);
    });

    dom.btnSampleShiba.addEventListener('click', () => generateSampleImage('shiba'));
    dom.btnSampleHeart.addEventListener('click', () => generateSampleImage('heart'));

    // Local Photo-to-Illustration Controls
    dom.illustStyleBtns.forEach((btn) => {
      btn.addEventListener('click', () => {
        state.illustration.style = btn.dataset.illustStyle;
        updateIllustrationUI();
      });
    });
    dom.btnConvertToIllustration.addEventListener('click', convertPhotoToIllustrationThenBeads);
    dom.btnRevertIllustration.addEventListener('click', revertFromIllustration);

    // Background Removal Controls
    function updateBgPanelState() {
      dom.bgControlsPanel.classList.toggle('opacity-50', !state.bgRemove.enabled);
      dom.bgControlsPanel.classList.toggle('pointer-events-none', !state.bgRemove.enabled);
    }
    dom.toggleBgRemove.addEventListener('change', () => {
      state.bgRemove.enabled = dom.toggleBgRemove.checked;
      updateBgPanelState();
      processBackgroundRemoval();
    });
    dom.btnResetBgColor.addEventListener('click', () => {
      state.bgRemove.customColor = null;
      processBackgroundRemoval();
      showToast('已重設為自動偵測背景色');
    });
    dom.btnBgModeFlood.addEventListener('click', () => {
      state.bgRemove.mode = 'flood';
      dom.btnBgModeFlood.className = 'px-2.5 py-1.5 rounded-lg text-xs font-medium border transition cursor-pointer bg-indigo-600 text-white border-indigo-600';
      dom.btnBgModeGlobal.className = 'px-2.5 py-1.5 rounded-lg text-xs font-medium border transition cursor-pointer bg-white text-slate-600 border-slate-200 hover:bg-slate-100';
      processBackgroundRemoval();
    });
    dom.btnBgModeGlobal.addEventListener('click', () => {
      state.bgRemove.mode = 'global';
      dom.btnBgModeGlobal.className = 'px-2.5 py-1.5 rounded-lg text-xs font-medium border transition cursor-pointer bg-indigo-600 text-white border-indigo-600';
      dom.btnBgModeFlood.className = 'px-2.5 py-1.5 rounded-lg text-xs font-medium border transition cursor-pointer bg-white text-slate-600 border-slate-200 hover:bg-slate-100';
      processBackgroundRemoval();
    });
    dom.bgTolerance.addEventListener('input', () => {
      state.bgRemove.tolerance = parseInt(dom.bgTolerance.value, 10);
      dom.bgToleranceVal.textContent = String(state.bgRemove.tolerance);
      processBackgroundRemoval();
    });
    dom.btnOpenManualBg.addEventListener('click', () => {
      switchPreviewTab('source');
      setBgTool('erase');
      dom.previewCanvasBox.scrollIntoView({ behavior: 'smooth', block: 'center' });
      showToast('已進入手動去背模式：可使用「去背橡皮擦」或「還原筆刷」精修');
    });

    // Manual Background Removal Toolbar Listeners
    dom.btnBgToolPick.addEventListener('click', () => setBgTool('pick'));
    dom.btnBgToolErase.addEventListener('click', () => setBgTool('erase'));
    dom.btnBgToolRestore.addEventListener('click', () => setBgTool('restore'));
    dom.btnBgToolPan.addEventListener('click', () => setBgTool('pan'));
    dom.bgBrushSize.addEventListener('input', () => {
      state.bgRemove.brushSize = parseInt(dom.bgBrushSize.value, 10);
      dom.bgBrushSizeVal.textContent = `${state.bgRemove.brushSize}px`;
      renderSourcePreview();
    });
    dom.btnResetManualBg.addEventListener('click', () => {
      if (!state.bgRemove.manualMask) return;
      state.bgRemove.manualMask.fill(0);
      rebuildBgRemovedCanvasFromMask();
      renderSourcePreview();
      convertToBeadPattern();
      showToast('已重設所有手動去背修改');
    });

    // Source Preview Canvas Pointer & Touch Events (Pick Bg Color / Manual Erase / Manual Restore / Pan)
    function onSourceCanvasPointerDown(e) {
      if (!state.sourceImage || state.activeTab !== 'source') return;

      // Right/Middle mouse button or Pan tool -> pan zoomed source image
      if (e.button === 1 || e.button === 2 || state.bgRemove.tool === 'pan') {
        if (e.cancelable) e.preventDefault();
        const pt = getPointerClientCoords(e);
        state.sourceView.isPanning = true;
        state.sourceView.panStart = {
          x: pt.x,
          y: pt.y,
          panX: state.sourceView.panX,
          panY: state.sourceView.panY
        };
        return;
      }

      const pos = getSourceCanvasImgCoords(e);
      if (!pos || !pos.inside) return;

      if (state.bgRemove.tool === 'pick') {
        const w = state.bgRemove.workW;
        const h = state.bgRemove.workH;
        const sx = Math.min(w - 1, Math.max(0, Math.floor(pos.ix)));
        const sy = Math.min(h - 1, Math.max(0, Math.floor(pos.iy)));
        const idx = (sy * w + sx) * 4;
        const d = state.bgRemove.origImageData.data;
        state.bgRemove.customColor = { r: d[idx], g: d[idx + 1], b: d[idx + 2] };
        state.bgRemove.enabled = true;
        dom.toggleBgRemove.checked = true;
        updateBgPanelState();
        processBackgroundRemoval();
        showToast('已更新去背目標顏色');
        return;
      }

      if (e.cancelable) e.preventDefault();
      state.bgRemove.isDrawing = true;
      state.bgRemove.lastImgPt = { x: pos.ix, y: pos.iy };
      state.bgRemove.hoverCanvasPt = { cx: pos.cx, cy: pos.cy };
      paintManualBgMask(pos.ix, pos.iy, pos.ix, pos.iy, state.bgRemove.tool);
    }

    function onSourceCanvasPointerMove(e) {
      if (state.activeTab !== 'source') return;
      if (state.sourceView.isPanning) {
        if (e.cancelable) e.preventDefault();
        const pt = getPointerClientCoords(e);
        state.sourceView.panX = state.sourceView.panStart.panX + (pt.x - state.sourceView.panStart.x);
        state.sourceView.panY = state.sourceView.panStart.panY + (pt.y - state.sourceView.panStart.y);
        renderSourcePreview();
        return;
      }
      const pos = getSourceCanvasImgCoords(e);
      if (pos && (state.bgRemove.tool === 'erase' || state.bgRemove.tool === 'restore')) {
        state.bgRemove.hoverCanvasPt = pos.inside ? { cx: pos.cx, cy: pos.cy } : null;
        if (!state.bgRemove.isDrawing) {
          renderSourcePreview();
        }
      }
      if (!state.bgRemove.isDrawing || !pos) return;
      if (e.cancelable) e.preventDefault();
      const prev = state.bgRemove.lastImgPt || { x: pos.ix, y: pos.iy };
      paintManualBgMask(prev.x, prev.y, pos.ix, pos.iy, state.bgRemove.tool);
      state.bgRemove.lastImgPt = { x: pos.ix, y: pos.iy };
    }

    function onSourceCanvasPointerUp() {
      if (state.sourceView.isPanning) {
        state.sourceView.isPanning = false;
      }
      if (!state.bgRemove.isDrawing) return;
      state.bgRemove.isDrawing = false;
      state.bgRemove.lastImgPt = null;
      convertToBeadPattern();
    }

    dom.sourcePreviewCanvas.addEventListener('contextmenu', (e) => e.preventDefault());
    dom.sourcePreviewCanvas.addEventListener('wheel', (e) => {
      if (!state.bgRemovedCanvas || state.activeTab !== 'source') return;
      e.preventDefault();
      const rect = dom.sourcePreviewCanvas.getBoundingClientRect();
      const dr = dom.sourcePreviewCanvas._drawRect;
      const cssW = dr ? dr.cssW : rect.width;
      const cssH = dr ? dr.cssH : rect.height;
      const cx = ((e.clientX - rect.left) / Math.max(1, rect.width)) * cssW;
      const cy = ((e.clientY - rect.top) / Math.max(1, rect.height)) * cssH;
      const step = e.deltaY < 0 ? 0.35 : -0.35;
      setPreviewZoom(state.sourceView.zoom + step, cx, cy);
    }, { passive: false });
    dom.sourcePreviewCanvas.addEventListener('mousedown', onSourceCanvasPointerDown);
    window.addEventListener('mousemove', onSourceCanvasPointerMove);
    window.addEventListener('mouseup', onSourceCanvasPointerUp);
    dom.sourcePreviewCanvas.addEventListener('mouseleave', () => {
      if (!state.bgRemove.isDrawing) {
        state.bgRemove.hoverCanvasPt = null;
        renderSourcePreview();
      }
    });
    dom.sourcePreviewCanvas.addEventListener('touchstart', onSourceCanvasPointerDown, { passive: false });
    window.addEventListener('touchmove', onSourceCanvasPointerMove, { passive: false });
    window.addEventListener('touchend', onSourceCanvasPointerUp);

    // Pegboard Size Controls
    function updateBoardPresetStyles() {
      dom.boardPresetBtns.forEach((btn) => {
        const val = parseFloat(btn.dataset.board);
        const active = state.params.boardWidthCm === val && state.params.boardHeightCm === val;
        btn.classList.toggle('border-indigo-600', active);
        btn.classList.toggle('bg-indigo-600', active);
        btn.classList.toggle('text-white', active);
        btn.classList.toggle('border-slate-200', !active);
        btn.classList.toggle('bg-white', !active);
        btn.classList.toggle('text-slate-600', !active);
      });
    }
    dom.boardPresetBtns.forEach((btn) => {
      btn.addEventListener('click', () => {
        const val = parseFloat(btn.dataset.board);
        state.params.boardWidthCm = val;
        state.params.boardHeightCm = val;
        dom.boardWidthInput.value = val;
        dom.boardHeightInput.value = val;
        updateBoardPresetStyles();
        convertToBeadPattern();
      });
    });
    function onBoardDimInput() {
      const w = Math.max(4, Math.min(30, parseFloat(dom.boardWidthInput.value) || 14));
      const h = Math.max(4, Math.min(30, parseFloat(dom.boardHeightInput.value) || 14));
      state.params.boardWidthCm = w;
      state.params.boardHeightCm = h;
      dom.boardWidthInput.value = w;
      dom.boardHeightInput.value = h;
      updateBoardPresetStyles();
      convertToBeadPattern();
    }
    dom.boardWidthInput.addEventListener('change', onBoardDimInput);
    dom.boardHeightInput.addEventListener('change', onBoardDimInput);

    // Bead Spec Controls
    dom.btnBead26.addEventListener('click', () => {
      state.params.beadSizeMm = 2.6;
      dom.btnBead26.className = 'px-3 py-2 rounded-xl text-xs font-semibold border transition cursor-pointer bg-indigo-600 text-white border-indigo-600 shadow-sm';
      dom.btnBead50.className = 'px-3 py-2 rounded-xl text-xs font-semibold border transition cursor-pointer bg-white text-slate-700 border-slate-200 hover:bg-slate-50';
      convertToBeadPattern();
    });
    dom.btnBead50.addEventListener('click', () => {
      state.params.beadSizeMm = 5.0;
      dom.btnBead50.className = 'px-3 py-2 rounded-xl text-xs font-semibold border transition cursor-pointer bg-indigo-600 text-white border-indigo-600 shadow-sm';
      dom.btnBead26.className = 'px-3 py-2 rounded-xl text-xs font-semibold border transition cursor-pointer bg-white text-slate-700 border-slate-200 hover:bg-slate-50';
      convertToBeadPattern();
    });

    // Grid Width & Presets
    dom.gridPresetBtns.forEach((btn) => {
      btn.addEventListener('click', () => {
        state.params.gridWidth = parseInt(btn.dataset.grid, 10);
        convertToBeadPattern();
      });
    });
    dom.btnGridMax.addEventListener('click', () => {
      const { maxCols, maxRows } = getBoardCapacity();
      state.params.gridWidth = maxCols;
      if (!state.params.lockGridAspect) {
        state.params.gridHeight = maxRows;
      }
      convertToBeadPattern();
    });
    dom.gridWidthSlider.addEventListener('input', () => {
      state.params.gridWidth = parseInt(dom.gridWidthSlider.value, 10);
      convertToBeadPattern();
    });
    dom.customGridW.addEventListener('change', () => {
      const { maxCols } = getBoardCapacity();
      const val = Math.max(5, Math.min(maxCols, parseInt(dom.customGridW.value, 10) || 5));
      state.params.gridWidth = val;
      dom.customGridW.value = String(val);
      convertToBeadPattern();
    });
    dom.customGridH.addEventListener('change', () => {
      const { maxRows } = getBoardCapacity();
      const val = Math.max(5, Math.min(maxRows, parseInt(dom.customGridH.value, 10) || 5));
      state.params.gridHeight = val;
      state.params.lockGridAspect = false;
      dom.toggleLockAspect.checked = false;
      dom.customGridH.value = String(val);
      convertToBeadPattern();
    });
    dom.toggleLockAspect.addEventListener('change', () => {
      state.params.lockGridAspect = dom.toggleLockAspect.checked;
      convertToBeadPattern();
    });

    // Difficulty Presets (by Bead Count)
    dom.diffBtns.forEach((btn) => {
      btn.addEventListener('click', () => applyDifficultyPreset(btn.dataset.diff));
    });

    // Photo Fidelity & Detail Controls
    function syncFidelityControlsUI() {
      const isPhoto = state.params.renderMode === 'photo';
      dom.btnModePhoto.className = isPhoto
        ? 'px-2 py-1 rounded-md text-[11px] font-semibold bg-indigo-600 text-white transition cursor-pointer'
        : 'px-2 py-1 rounded-md text-[11px] font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer';
      dom.btnModeCartoon.className = !isPhoto
        ? 'px-2 py-1 rounded-md text-[11px] font-semibold bg-indigo-600 text-white transition cursor-pointer'
        : 'px-2 py-1 rounded-md text-[11px] font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer';
      dom.ditherSlider.value = String(state.params.dither);
      dom.ditherVal.textContent = `${state.params.dither}%`;
      dom.contrastSlider.value = String(state.params.contrast);
      dom.contrastVal.textContent = `${state.params.contrast >= 0 ? '+' : ''}${state.params.contrast}%`;
      dom.saturationSlider.value = String(state.params.saturation);
      dom.saturationVal.textContent = `${state.params.saturation >= 0 ? '+' : ''}${state.params.saturation}%`;
    }
    dom.btnModePhoto.addEventListener('click', () => {
      state.params.renderMode = 'photo';
      state.params.dither = 45;
      state.params.contrast = 12;
      state.params.saturation = 10;
      syncFidelityControlsUI();
      convertToBeadPattern();
      showToast('已切換為「真實照片」高擬真模式（開啟光影混色與特徵銳化）');
    });
    dom.btnModeCartoon.addEventListener('click', () => {
      state.params.renderMode = 'cartoon';
      state.params.dither = 0;
      state.params.contrast = 0;
      state.params.saturation = 0;
      syncFidelityControlsUI();
      convertToBeadPattern();
      showToast('已切換為「插畫清晰」模式（純淨色塊無混色）');
    });
    dom.ditherSlider.addEventListener('input', () => {
      state.params.dither = parseInt(dom.ditherSlider.value, 10);
      dom.ditherVal.textContent = `${state.params.dither}%`;
      convertToBeadPattern();
    });
    dom.contrastSlider.addEventListener('input', () => {
      state.params.contrast = parseInt(dom.contrastSlider.value, 10);
      dom.contrastVal.textContent = `${state.params.contrast >= 0 ? '+' : ''}${state.params.contrast}%`;
      convertToBeadPattern();
    });
    dom.saturationSlider.addEventListener('input', () => {
      state.params.saturation = parseInt(dom.saturationSlider.value, 10);
      dom.saturationVal.textContent = `${state.params.saturation >= 0 ? '+' : ''}${state.params.saturation}%`;
      convertToBeadPattern();
    });

    // Pattern Transform inside Grid
    dom.patternZoom.addEventListener('input', () => {
      state.params.zoom = parseInt(dom.patternZoom.value, 10);
      dom.patternZoomVal.textContent = `${state.params.zoom}%`;
      convertToBeadPattern();
    });
    dom.patternOffsetX.addEventListener('input', () => {
      state.params.offsetX = parseInt(dom.patternOffsetX.value, 10);
      dom.patternOffsetXVal.textContent = `${state.params.offsetX}%`;
      convertToBeadPattern();
    });
    dom.patternOffsetY.addEventListener('input', () => {
      state.params.offsetY = parseInt(dom.patternOffsetY.value, 10);
      dom.patternOffsetYVal.textContent = `${state.params.offsetY}%`;
      convertToBeadPattern();
    });
    dom.btnResetTransform.addEventListener('click', () => {
      state.params.zoom = 100;
      state.params.offsetX = 0;
      state.params.offsetY = 0;
      dom.patternZoom.value = '100';
      dom.patternZoomVal.textContent = '100%';
      dom.patternOffsetX.value = '0';
      dom.patternOffsetXVal.textContent = '0%';
      dom.patternOffsetY.value = '0';
      dom.patternOffsetYVal.textContent = '0%';
      convertToBeadPattern();
    });

    // Preview Tabs
    function switchPreviewTab(tab) {
      state.activeTab = tab;
      const isBead = tab === 'bead';
      dom.beadPreviewCanvas.classList.toggle('hidden', !isBead);
      dom.sourcePreviewCanvas.classList.toggle('hidden', isBead);
      dom.previewZoomControls.classList.remove('hidden');
      dom.beadEditToolbarWrap.classList.toggle('hidden', !isBead);
      dom.bgEditToolbarWrap.classList.toggle('hidden', isBead);
      dom.tabBeadPreview.className = isBead
        ? 'px-2.5 py-1 rounded-lg text-xs font-semibold bg-white text-indigo-600 shadow-sm transition cursor-pointer'
        : 'px-2.5 py-1 rounded-lg text-xs font-semibold text-slate-500 hover:text-slate-700 transition cursor-pointer';
      dom.tabSourcePreview.className = !isBead
        ? 'px-2.5 py-1 rounded-lg text-xs font-semibold bg-white text-indigo-600 shadow-sm transition cursor-pointer'
        : 'px-2.5 py-1 rounded-lg text-xs font-semibold text-slate-500 hover:text-slate-700 transition cursor-pointer';
      updatePreviewZoomUI();
      if (isBead) renderBeadPreview();
      else renderSourcePreview();
    }
    dom.tabBeadPreview.addEventListener('click', () => switchPreviewTab('bead'));
    dom.tabSourcePreview.addEventListener('click', () => switchPreviewTab('source'));

    dom.toggleBoardFrame.addEventListener('change', () => {
      state.params.showBoardFrame = dom.toggleBoardFrame.checked;
      renderBeadPreview();
    });

    // Preview Zoom & Expand Controls
    dom.btnPreviewZoomIn.addEventListener('click', () => {
      const cur = state.activeTab === 'source' ? state.sourceView.zoom : state.previewView.zoom;
      setPreviewZoom(cur + 0.4);
    });
    dom.btnPreviewZoomOut.addEventListener('click', () => {
      const cur = state.activeTab === 'source' ? state.sourceView.zoom : state.previewView.zoom;
      setPreviewZoom(cur - 0.4);
    });
    dom.btnPreviewZoomReset.addEventListener('click', () => setPreviewZoom(1));
    dom.btnToggleExpandPreview.addEventListener('click', () => {
      state.previewView.expanded = !state.previewView.expanded;
      dom.previewCanvasBox.classList.toggle('h-[360px]', !state.previewView.expanded);
      dom.previewCanvasBox.classList.toggle('h-[560px]', state.previewView.expanded);
      dom.btnToggleExpandPreview.textContent = state.previewView.expanded ? '標準窗' : '大視窗';
      requestAnimationFrame(() => {
        if (state.activeTab === 'source') renderSourcePreview();
        else renderBeadPreview();
      });
    });

    dom.beadPreviewCanvas.addEventListener('wheel', (e) => {
      if (!state.currentPattern || state.activeTab !== 'bead') return;
      e.preventDefault();
      const rect = dom.beadPreviewCanvas.getBoundingClientRect();
      const lay = state.previewView.layout;
      const cssW = lay ? lay.cssW : rect.width;
      const cssH = lay ? lay.cssH : rect.height;
      const cx = ((e.clientX - rect.left) / Math.max(1, rect.width)) * cssW;
      const cy = ((e.clientY - rect.top) / Math.max(1, rect.height)) * cssH;
      const step = e.deltaY < 0 ? 0.35 : -0.35;
      setPreviewZoom(state.previewView.zoom + step, cx, cy);
    }, { passive: false });

    // Bead Canvas Pointer & Touch Events
    dom.beadPreviewCanvas.addEventListener('contextmenu', (e) => e.preventDefault());
    dom.beadPreviewCanvas.addEventListener('mousedown', onBeadCanvasPointerDown);
    window.addEventListener('mousemove', onBeadCanvasPointerMove);
    window.addEventListener('mouseup', onBeadCanvasPointerUp);
    dom.beadPreviewCanvas.addEventListener('touchstart', onBeadCanvasPointerDown, { passive: false });
    window.addEventListener('touchmove', onBeadCanvasPointerMove, { passive: false });
    window.addEventListener('touchend', onBeadCanvasPointerUp);

    // Manual Tool Buttons & Popovers
    dom.btnToolBrush.addEventListener('click', () => {
      const willOpen = state.editTool !== 'brush' || dom.palettePopover.classList.contains('hidden');
      setEditTool('brush');
      setPaletteOpen(willOpen);
    });
    dom.btnCurrentColorTrigger.addEventListener('click', () => {
      const willOpen = dom.palettePopover.classList.contains('hidden');
      setEditTool('brush');
      setPaletteOpen(willOpen);
    });
    dom.btnToolEraser.addEventListener('click', () => {
      setEditTool('eraser');
      setPaletteOpen(false);
      setReplaceOpen(false);
    });
    dom.btnToolEyedropper.addEventListener('click', () => {
      setEditTool('eyedropper');
      setPaletteOpen(false);
      setReplaceOpen(false);
    });
    dom.btnToolReplace.addEventListener('click', () => {
      const willOpen = dom.replacePopover.classList.contains('hidden');
      setEditTool('replace');
      setReplaceOpen(willOpen);
    });
    dom.btnToolPan.addEventListener('click', () => {
      setEditTool('pan');
      setPaletteOpen(false);
      setReplaceOpen(false);
    });
    dom.btnCloseReplace.addEventListener('click', () => setReplaceOpen(false));
    dom.btnApplyColorReplace.addEventListener('click', (e) => {
      e.stopPropagation();
      replaceColorInCurrentPattern(state.replaceSourceCode, state.replaceTargetColor);
    });
    dom.btnResetColorMap.addEventListener('click', (e) => {
      e.stopPropagation();
      state.colorMap = {};
      updateColorMapUI();
      convertToBeadPattern();
      showToast('已重設所有換色規則並還原原始色彩');
    });
    dom.palettePopover.addEventListener('click', (e) => e.stopPropagation());
    dom.replacePopover.addEventListener('click', (e) => e.stopPropagation());

    dom.btnUndoEdit.addEventListener('click', () => {
      if (!state.currentPattern || state.undoStack.length === 0) return;
      const snap = state.undoStack.pop();
      state.currentPattern.grid = snap.grid || snap;
      if (snap.colorMap) {
        state.colorMap = { ...snap.colorMap };
        updateColorMapUI();
      }
      updateUndoButton();
      updatePatternStats();
      renderBeadPreview();
      if (!dom.replacePopover.classList.contains('hidden')) renderReplaceSourceList();
    });

    // Close popovers when clicking outside
    document.addEventListener('click', (e) => {
      const inPalette = dom.palettePopover.contains(e.target) || dom.btnToolBrush.contains(e.target) || dom.btnCurrentColorTrigger.contains(e.target);
      if (!inPalette) setPaletteOpen(false);
      const inReplace = dom.replacePopover.contains(e.target) || dom.btnToolReplace.contains(e.target);
      if (!inReplace) setReplaceOpen(false);
    });

    // Add to A4 & A4 Toolbar Actions
    dom.btnAddToA4.addEventListener('click', addCurrentPatternToA4);
    dom.btnTrimAllA4.addEventListener('click', () => {
      if (state.a4.items.length === 0) {
        showToast('A4 畫布上目前沒有圖案');
        return;
      }
      state.a4.items.forEach((it) => applyItemTrimState(it, true));
      updateInspectorUI();
      renderA4Canvas();
      showToast('已為畫布上所有圖案截去空白格（保留 1 格邊距，比例不變）');
    });
    dom.btnAutoArrangeA4.addEventListener('click', autoArrangeA4Items);
    dom.btnClearA4.addEventListener('click', () => {
      if (state.a4.items.length === 0) return;
      state.a4.items = [];
      state.a4.selectedId = null;
      updateInspectorUI();
      renderA4Canvas();
      showToast('已清空 A4 排版畫布');
    });

    // Selected Item Inspector Controls
    dom.btnMode1to1.addEventListener('click', () => {
      const item = state.a4.items.find((it) => it.id === state.a4.selectedId);
      if (!item) return;
      item.mode = '1:1';
      updateInspectorUI();
      renderA4Canvas();
    });
    dom.btnModeEnlarge.addEventListener('click', () => {
      const item = state.a4.items.find((it) => it.id === state.a4.selectedId);
      if (!item) return;
      item.mode = 'enlarge';
      updateInspectorUI();
      renderA4Canvas();
    });
    dom.itemScaleSlider.addEventListener('input', () => {
      const item = state.a4.items.find((it) => it.id === state.a4.selectedId);
      if (!item) return;
      item.enlargeScale = parseInt(dom.itemScaleSlider.value, 10) / 100;
      dom.itemScaleVal.textContent = `${item.enlargeScale.toFixed(1)}×`;
      const wCm = ((item.width * getItemCellMm(item)) / 10).toFixed(1);
      const hCm = ((item.height * getItemCellMm(item)) / 10).toFixed(1);
      dom.selectedItemTitle.textContent = `${item.title} (${wCm}×${hCm}cm)`;
      renderA4Canvas();
    });
    dom.toggleShowCodes.addEventListener('change', () => {
      const item = state.a4.items.find((it) => it.id === state.a4.selectedId);
      if (!item) return;
      item.showCodes = dom.toggleShowCodes.checked;
      renderA4Canvas();
    });
    dom.toggleTrimEmpty.addEventListener('change', () => {
      const item = state.a4.items.find((it) => it.id === state.a4.selectedId);
      if (!item) return;
      applyItemTrimState(item, dom.toggleTrimEmpty.checked);
      updateInspectorUI();
      renderA4Canvas();
    });
    dom.btnDuplicateItem.addEventListener('click', () => {
      const item = state.a4.items.find((it) => it.id === state.a4.selectedId);
      if (!item) return;
      const copy = {
        ...item,
        id: state.a4.nextId++,
        fullGrid: cloneGrid(item.fullGrid),
        grid: cloneGrid(item.grid),
        xMm: Math.min(A4_W_MM - A4_MARGIN_MM - getItemBoundsMm(item).w, item.xMm + 12),
        yMm: Math.min(A4_H_MM - CALIBRATION_RESERVE_MM - getItemBoundsMm(item).h, item.yMm + 12)
      };
      state.a4.items.push(copy);
      state.a4.selectedId = copy.id;
      updateInspectorUI();
      renderA4Canvas();
      showToast(`已複製「${item.title}」`);
    });
    dom.btnDeleteItem.addEventListener('click', () => {
      if (!state.a4.selectedId) return;
      state.a4.items = state.a4.items.filter((it) => it.id !== state.a4.selectedId);
      state.a4.selectedId = null;
      updateInspectorUI();
      renderA4Canvas();
      showToast('已從 A4 畫布移除圖案');
    });

    // A4 Canvas Drag & Touch Events
    dom.a4Canvas.addEventListener('mousedown', onA4PointerDown);
    window.addEventListener('mousemove', onA4PointerMove);
    window.addEventListener('mouseup', onA4PointerUp);
    dom.a4Canvas.addEventListener('touchstart', onA4PointerDown, { passive: false });
    window.addEventListener('touchmove', onA4PointerMove, { passive: false });
    window.addEventListener('touchend', onA4PointerUp);

    // Export Buttons
    dom.btnExportPNG.addEventListener('click', exportA4PNG);
    dom.btnExportPDF.addEventListener('click', exportA4PDF);

    // Responsive Resize Observers
    const previewResizeObserver = new ResizeObserver(() => {
      if (state.activeTab === 'bead') renderBeadPreview();
      else renderSourcePreview();
    });
    previewResizeObserver.observe(dom.previewCanvasBox);

    const a4ResizeObserver = new ResizeObserver(() => renderA4Canvas());
    a4ResizeObserver.observe(dom.a4CanvasWrapper);

    const cropResizeObserver = new ResizeObserver(() => {
      if (state.crop.open) renderCropCanvas();
    });
    cropResizeObserver.observe(dom.cropStage);

    // Initialize App
    window.addEventListener('load', () => {
      renderPaletteGrid();
      selectBeadColor(state.selectedBeadColor);
      setEditTool('brush');
      setBgTool('erase');
      syncFidelityControlsUI();
      updateIllustrationUI();
      updateColorMapUI();
      updatePreviewZoomUI();
      updateBoardPresetStyles();
      renderA4Canvas();
      generateSampleImage('shiba');
    });
  </script>
</body>
</html>
