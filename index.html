
<!DOCTYPE html>
<html lang="az">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Peşə Lab — Texniki və Praktiki Baxım Portalı</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif']
          },
          colors: {
            roseLab: {
              50: '#fdf2f8',
              100: '#fce7f3',
              200: '#fbcfe8',
              300: '#f9a8d4',
              400: '#f472b6',
              500: '#ec4899',
              600: '#db2777',
              700: '#be185d',
              800: '#9d174d',
              900: '#831843',
              950: '#500724'
            },
            skyLab: {
              50: '#f0f9ff',
              100: '#e0f2fe',
              200: '#bae6fd',
              300: '#7dd3fc',
              400: '#38bdf8',
              500: '#0ea5e9',
              600: '#0284c7',
              700: '#0369a1',
              800: '#075985',
              900: '#0c4a6e',
              950: '#082f49'
            }
          }
        }
      }
    };
  </script>
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: linear-gradient(180deg, #fdf2f8 0%, #f0f9ff 55%, #fdf2f8 100%);
      color: #082f49;
      min-height: 100vh;
    }
    .glass-panel {
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(10px);
    }
    .soft-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .soft-scroll::-webkit-scrollbar-track {
      background: #f0f9ff;
      border-radius: 9999px;
    }
    .soft-scroll::-webkit-scrollbar-thumb {
      background: #f472b6;
      border-radius: 9999px;
    }
    .soft-scroll::-webkit-scrollbar-thumb:hover {
      background: #0284c7;
    }
    .drawer-backdrop {
      background: rgba(8, 47, 73, 0.36);
      backdrop-filter: blur(3px);
    }
  </style>
</head>
<body class="antialiased selection:bg-roseLab-200 selection:text-skyLab-950">
  <!-- Toast Feedback Banner -->
  <div
    id="toast-banner"
    role="status"
    aria-live="polite"
    class="fixed bottom-5 right-5 z-50 hidden max-w-sm rounded-2xl border border-roseLab-300 bg-white/95 px-4 py-3 text-xs sm:text-sm font-semibold text-skyLab-950 shadow-xl"
  ></div>

  <!-- Top Header with Focused Brand & Three-Line ("☰") Menu Button -->
  <header class="sticky top-0 z-40 border-b border-roseLab-200/90 bg-white/90 backdrop-blur-md">
    <div class="mx-auto max-w-4xl px-4 sm:px-6">
      <div class="flex h-16 items-center justify-between gap-3">
        <button
          id="brand-home-btn"
          type="button"
          class="flex items-center gap-3 text-left group shrink-0"
        >
          <span class="flex h-10 w-10 items-center justify-center rounded-2xl bg-gradient-to-br from-roseLab-500 to-skyLab-600 text-white font-extrabold text-sm shadow-sm group-hover:scale-[1.03] transition-transform">
            PL
          </span>
          <div class="leading-tight">
            <span class="block text-base sm:text-lg font-extrabold tracking-tight text-skyLab-950">
              Peşə <span class="text-roseLab-600">Lab</span>
            </span>
            <span id="active-section-subtitle" class="block text-[11px] font-medium text-slate-600">
              Missiya
            </span>
          </div>
        </button>

        <div class="flex items-center gap-2 shrink-0">
          <button
            id="header-auth-chip"
            type="button"
            data-open-view="auth"
            class="inline-flex items-center gap-1.5 rounded-xl border border-roseLab-300 bg-roseLab-50 px-3 py-2 text-xs font-bold text-roseLab-900 hover:bg-roseLab-100 transition-colors max-w-[150px] truncate"
          >
            Giriş / Qeydiyyat
          </button>

          <button
            id="hamburger-btn"
            type="button"
            aria-label="Bölmə menyusunu aç"
            aria-expanded="false"
            aria-controls="slide-drawer"
            class="inline-flex h-11 w-11 items-center justify-center rounded-2xl border border-roseLab-300 bg-gradient-to-br from-roseLab-50 to-skyLab-50 text-skyLab-950 hover:from-roseLab-100 hover:to-skyLab-100 transition-all shadow-sm"
          >
            <span class="text-lg font-black leading-none" aria-hidden="true">☰</span>
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Slide-Over Navigation Drawer ("☰") -->
  <div id="drawer-backdrop" class="drawer-backdrop fixed inset-0 z-50 hidden" aria-hidden="true"></div>
  <aside
    id="slide-drawer"
    aria-label="Bölmə Seçimi"
    class="fixed top-0 right-0 z-50 h-full w-80 max-w-[88vw] translate-x-full bg-white border-l border-roseLab-200 shadow-2xl transition-transform duration-200 flex flex-col justify-between p-5"
  >
    <div class="space-y-4 overflow-y-auto soft-scroll pr-1">
      <div class="flex items-center justify-between border-b border-roseLab-100 pb-3.5">
        <div>
          <div class="text-sm font-extrabold text-skyLab-950">Peşə Lab Bölmələri</div>
          <div class="text-[11px] text-slate-500">Seçdiyiniz bölmə ekranda açılır</div>
        </div>
        <button
          id="close-drawer-btn"
          type="button"
          aria-label="Menyunu bağla"
          class="flex h-9 w-9 items-center justify-center rounded-xl border border-roseLab-200 bg-roseLab-50 text-sm font-extrabold text-roseLab-900 hover:bg-roseLab-100"
        >
          ✕
        </button>
      </div>

      <nav id="drawer-nav-list" class="space-y-1.5 text-sm font-bold">
        <button type="button" data-nav-view="mission" class="drawer-item w-full flex items-center justify-between rounded-2xl px-3.5 py-2.5 text-left transition-colors">
          <span>Missiya</span>
          <span class="text-xs">→</span>
        </button>
        <button type="button" data-nav-view="about" class="drawer-item w-full flex items-center justify-between rounded-2xl px-3.5 py-2.5 text-left transition-colors">
          <span>Haqqımda</span>
          <span class="text-xs">→</span>
        </button>
        <button type="button" data-nav-view="levels" class="drawer-item w-full flex items-center justify-between rounded-2xl px-3.5 py-2.5 text-left transition-colors">
          <span>Təhsil Pillələri</span>
          <span class="text-xs">→</span>
        </button>
        <button type="button" data-nav-view="specializations" class="drawer-item w-full flex items-center justify-between rounded-2xl px-3.5 py-2.5 text-left transition-colors">
          <span>İxtisaslar</span>
          <span class="text-xs">→</span>
        </button>
        <button type="button" data-nav-view="tgt" class="drawer-item w-full flex items-center justify-between rounded-2xl px-3.5 py-2.5 text-left transition-colors">
          <span>Tələbə Gənclər Təşkilatı (TGT)</span>
          <span class="text-xs">→</span>
        </button>
        <button type="button" data-nav-view="auth" class="drawer-item w-full flex items-center justify-between rounded-2xl px-3.5 py-2.5 text-left transition-colors">
          <span>Qeydiyyat və Giriş</span>
          <span class="text-xs">→</span>
        </button>
        <button type="button" data-nav-view="author" class="drawer-item w-full flex items-center justify-between rounded-2xl px-3.5 py-2.5 text-left transition-colors">
          <span>Müəllif Bölməsi</span>
          <span class="text-xs font-extrabold">PIN</span>
        </button>
        <button type="button" data-nav-view="chat" class="drawer-item w-full flex items-center justify-between rounded-2xl px-3.5 py-2.5 text-left transition-colors">
          <span>Çat</span>
          <span class="text-xs">→</span>
        </button>
        <button type="button" data-nav-view="comments" class="drawer-item w-full flex items-center justify-between rounded-2xl px-3.5 py-2.5 text-left transition-colors">
          <span>Şərhlər</span>
          <span class="text-xs">→</span>
        </button>
        <button type="button" data-nav-view="media" class="drawer-item w-full flex items-center justify-between rounded-2xl px-3.5 py-2.5 text-left transition-colors">
          <span>Şəkil &amp; Video</span>
          <span class="text-xs">→</span>
        </button>
      </nav>
    </div>

    <div class="pt-4 border-t border-skyLab-100 text-[11px] text-center text-slate-500">
      Peşə Lab &bull; ☰ Menyudan bölmə seçin
    </div>
  </aside>

  <!-- Single Active Section Viewport -->
  <main class="mx-auto max-w-4xl px-4 sm:px-6 py-8 sm:py-10">
    <!-- VIEW 1: MISSIYA (Default Focused Main Screen) -->
    <section id="view-mission" data-view-panel="mission" aria-labelledby="mission-title" class="glass-panel rounded-3xl border-2 border-roseLab-300/90 p-6 sm:p-10 shadow-sm relative overflow-hidden space-y-6">
      <div class="pointer-events-none absolute -top-24 -right-24 h-64 w-64 rounded-full bg-skyLab-200/60 blur-2xl"></div>
      <div class="pointer-events-none absolute -bottom-24 -left-24 h-64 w-64 rounded-full bg-roseLab-200/60 blur-2xl"></div>

      <div class="relative z-10 flex flex-wrap items-center justify-between gap-3">
        <span class="inline-flex items-center gap-2 rounded-full border border-roseLab-300 bg-roseLab-100 px-4 py-1.5 text-xs font-extrabold uppercase tracking-wider text-roseLab-900">
          Peşə Lab &bull; Missiya
        </span>
        <div class="flex items-center gap-2">
          <button
            type="button"
            data-edit-trigger="mission"
            class="rounded-full border border-skyLab-300 bg-skyLab-50 px-3.5 py-1.5 text-xs font-bold text-skyLab-950 hover:bg-skyLab-100 transition-colors"
          >
            Dəyişiklik et
          </button>
          <button
            type="button"
            id="open-menu-from-mission-btn"
            class="rounded-full bg-gradient-to-r from-roseLab-500 to-skyLab-600 px-3.5 py-1.5 text-xs font-bold text-white hover:from-roseLab-600 hover:to-skyLab-700 transition-all"
          >
            ☰ Bölmələr
          </button>
        </div>
      </div>

      <div class="relative z-10 space-y-4">
        <h1 id="mission-title" class="text-3xl sm:text-5xl font-black tracking-tight text-skyLab-950 leading-[1.12]"></h1>
        <p id="mission-statement" class="text-base sm:text-xl font-medium text-slate-700 leading-relaxed"></p>
      </div>

      <div id="mission-pillars" class="relative z-10 grid grid-cols-1 sm:grid-cols-3 gap-4 pt-1"></div>

      <div id="editor-mission" class="relative z-10 hidden rounded-2xl border border-roseLab-300 bg-roseLab-50/90 p-4 sm:p-5 space-y-3">
        <div class="text-xs font-extrabold uppercase tracking-wider text-roseLab-900">Missiyanı Redaktə Et</div>
        <input id="input-mission-title" type="text" placeholder="Missiya başlığı" class="w-full rounded-xl border border-roseLab-200 bg-white px-3.5 py-2 text-xs sm:text-sm font-semibold text-slate-900" />
        <textarea id="input-mission-statement" rows="3" placeholder="Əsas missiya mətni" class="w-full rounded-xl border border-roseLab-200 bg-white px-3.5 py-2 text-xs sm:text-sm text-slate-900"></textarea>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
          <input id="input-pillar-0" type="text" placeholder="1-ci sütun" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs text-slate-900" />
          <input id="input-pillar-1" type="text" placeholder="2-ci sütun" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs text-slate-900" />
          <input id="input-pillar-2" type="text" placeholder="3-cü sütun" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs text-slate-900" />
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button type="button" data-save-section="mission" class="rounded-xl bg-roseLab-500 px-4 py-2 text-xs sm:text-sm font-bold text-white hover:bg-roseLab-600">Yadda saxla</button>
          <button type="button" data-cancel-section="mission" class="rounded-xl border border-slate-300 bg-white px-3.5 py-2 text-xs sm:text-sm font-semibold text-slate-700">Bağla</button>
        </div>
      </div>
    </section>

    <!-- VIEW 2: HAQQIMDA -->
    <section id="view-about" data-view-panel="about" aria-labelledby="about-title" class="hidden glass-panel rounded-3xl border border-skyLab-200 p-6 sm:p-8 shadow-sm space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <span class="rounded-full bg-skyLab-100 px-3.5 py-1 text-xs font-extrabold text-skyLab-950">Haqqımda</span>
        <button
          type="button"
          data-edit-trigger="about"
          class="rounded-full border border-roseLab-300 bg-roseLab-50 px-3.5 py-1.5 text-xs font-bold text-roseLab-900 hover:bg-roseLab-100 transition-colors"
        >
          Dəyişiklik et
        </button>
      </div>
      <h2 id="about-title" class="text-2xl sm:text-3xl font-extrabold text-skyLab-950"></h2>
      <p id="about-body" class="text-sm sm:text-base text-slate-700 leading-relaxed"></p>

      <div id="editor-about" class="hidden rounded-2xl border border-skyLab-300 bg-skyLab-50/90 p-4 sm:p-5 space-y-3">
        <div class="text-xs font-extrabold uppercase tracking-wider text-skyLab-950">Haqqımda Bölməsini Redaktə Et</div>
        <input id="input-about-title" type="text" placeholder="Haqqımda başlığı" class="w-full rounded-xl border border-skyLab-200 bg-white px-3.5 py-2 text-xs sm:text-sm font-semibold text-slate-900" />
        <textarea id="input-about-body" rows="4" placeholder="Haqqımda mətni" class="w-full rounded-xl border border-skyLab-200 bg-white px-3.5 py-2 text-xs sm:text-sm text-slate-900"></textarea>
        <div class="flex flex-wrap items-center gap-2">
          <button type="button" data-save-section="about" class="rounded-xl bg-skyLab-600 px-4 py-2 text-xs sm:text-sm font-bold text-white hover:bg-skyLab-700">Yadda saxla</button>
          <button type="button" data-cancel-section="about" class="rounded-xl border border-slate-300 bg-white px-3.5 py-2 text-xs sm:text-sm font-semibold text-slate-700">Bağla</button>
        </div>
      </div>
    </section>

    <!-- VIEW 3: TƏHSİL PİLLƏLƏRİ -->
    <section id="view-levels" data-view-panel="levels" aria-labelledby="levels-heading" class="hidden space-y-4">
      <div class="glass-panel rounded-3xl border border-roseLab-200/90 p-6 sm:p-8 shadow-sm space-y-2">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <span class="text-xs font-extrabold uppercase tracking-wider text-roseLab-600">Təhsil Pillələri</span>
          <button
            type="button"
            data-edit-trigger="levels"
            class="rounded-full border border-skyLab-300 bg-skyLab-50 px-3.5 py-1.5 text-xs font-bold text-skyLab-950 hover:bg-skyLab-100 transition-colors"
          >
            Dəyişiklik et
          </button>
        </div>
        <h2 id="levels-heading" class="text-2xl sm:text-3xl font-extrabold text-skyLab-950">
          İlk Peşə, Texniki Peşə və Yüksək Peşə Təhsili
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
          Müddət, təhsil bazası, təqaüd, imtahan və qiymətləndirmə sistemi, həmçinin universitetə keçid şansı.
        </p>

        <div id="editor-levels" class="hidden pt-3 space-y-3 border-t border-roseLab-200/80">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs font-extrabold uppercase tracking-wider text-skyLab-950">Səviyyəni Redaktə Et</span>
            <select id="select-edit-level" class="rounded-xl border border-skyLab-300 bg-white px-3 py-1.5 text-xs sm:text-sm font-bold text-skyLab-950"></select>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <input id="input-level-duration" type="text" placeholder="Müddət" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
            <input id="input-level-base" type="text" placeholder="Təhsil bazası" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
            <input id="input-level-scholarship" type="text" placeholder="Təqaüd" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
            <input id="input-level-uni" type="text" placeholder="Universitetə keçid şansı" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          </div>
          <textarea id="input-level-assessment" rows="2" placeholder="İmtahan və qiymətləndirmə" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm"></textarea>
          <div class="flex flex-wrap items-center gap-2">
            <button type="button" data-save-section="levels" class="rounded-xl bg-skyLab-600 px-4 py-2 text-xs sm:text-sm font-bold text-white hover:bg-skyLab-700">Yadda saxla</button>
            <button type="button" data-cancel-section="levels" class="rounded-xl border border-slate-300 bg-white px-3.5 py-2 text-xs sm:text-sm font-semibold text-slate-700">Bağla</button>
          </div>
        </div>
      </div>

      <div id="levels-cards-list" class="space-y-4"></div>
    </section>

    <!-- VIEW 4: İXTİSASLAR -->
    <section id="view-specializations" data-view-panel="specializations" aria-labelledby="specs-heading" class="hidden space-y-4">
      <div class="glass-panel rounded-3xl border border-skyLab-200 p-6 sm:p-8 shadow-sm space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <span class="text-xs font-extrabold uppercase tracking-wider text-skyLab-700">12 İxtisas &amp; Baxım Bələdçisi</span>
            <h2 id="specs-heading" class="text-2xl sm:text-3xl font-extrabold text-skyLab-950 mt-0.5">
              İxtisaslar
            </h2>
          </div>
          <button
            id="toggle-add-spec-btn"
            type="button"
            class="rounded-full border border-roseLab-300 bg-roseLab-50 px-3.5 py-1.5 text-xs font-bold text-roseLab-900 hover:bg-roseLab-100 transition-colors"
          >
            + Yeni ixtisas əlavə et
          </button>
        </div>

        <div>
          <label for="spec-search-input" class="sr-only">İxtisas axtar</label>
          <input
            id="spec-search-input"
            type="text"
            placeholder="İxtisas yazın (məs: Elektrik, Qaynaq, Aşpazlıq, Robototexnika...)"
            class="w-full rounded-2xl border border-skyLab-300 bg-white px-4 py-3 text-xs sm:text-sm font-medium text-slate-900 focus:border-roseLab-400 focus:outline-none"
          />
          <p class="mt-1.5 text-[11px] sm:text-xs text-slate-600">
            Siyahıda olmayan ixtisas adı yazsanız, dərhal kart yaradılır və <strong>Siyahıya bərkit</strong> düyməsi ilə əlavə edilə bilər.
          </p>
        </div>

        <div id="spec-domain-pills" class="flex flex-wrap gap-2"></div>

        <div id="dynamic-spec-preview" class="hidden"></div>

        <form id="add-spec-form" novalidate class="hidden rounded-2xl border border-roseLab-200 bg-roseLab-50/70 p-4 sm:p-5 space-y-3">
          <div class="text-xs font-extrabold uppercase tracking-wider text-roseLab-900">Yeni İxtisas Əlavə Et</div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <input id="new-spec-name" type="text" placeholder="İxtisas adı *" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
            <select id="new-spec-domain" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm font-semibold text-skyLab-950">
              <option value="Energetika və Avtomatika">Energetika və Avtomatika</option>
              <option value="İKT və Şəbəkə">İKT və Şəbəkə</option>
              <option value="Nəqliyyat və Mexanika">Nəqliyyat və Mexanika</option>
              <option value="İstehsal və Metal">İstehsal və Metal</option>
              <option value="İqlim və Sənaye Sistemləri">İqlim və Sənaye Sistemləri</option>
              <option value="Digər Peşələr">Digər Peşələr</option>
            </select>
            <input id="new-spec-level" type="text" placeholder="Təhsil səviyyəsi (məs: Texniki peşə təhsili)" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
            <input id="new-spec-duration" type="text" placeholder="Müddət (məs: 3 il)" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          </div>
          <input id="new-spec-daily" type="text" placeholder="Gündəlik baxım qaydası *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <input id="new-spec-tool" type="text" placeholder="Alət qulluğu qaydası *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <input id="new-spec-safety" type="text" placeholder="Təhlükəsizlik qaydası *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <div class="flex flex-wrap items-center gap-2">
            <button type="submit" class="rounded-xl bg-gradient-to-r from-roseLab-500 to-skyLab-600 px-4 py-2 text-xs sm:text-sm font-bold text-white hover:from-roseLab-600 hover:to-skyLab-700">İxtisası Əlavə Et</button>
            <button type="button" id="cancel-add-spec-btn" class="rounded-xl border border-slate-300 bg-white px-3.5 py-2 text-xs sm:text-sm font-semibold text-slate-700">Bağla</button>
          </div>
        </form>
      </div>

      <div id="specs-cards-list" class="space-y-4"></div>
    </section>

    <!-- VIEW 5: TƏLƏBƏ GƏNCLƏR TƏŞKİLATI (TGT) -->
    <section id="view-tgt" data-view-panel="tgt" aria-labelledby="tgt-heading" class="hidden glass-panel rounded-3xl border border-roseLab-200 p-6 sm:p-8 shadow-sm space-y-6">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <div>
          <span class="text-xs font-extrabold uppercase tracking-wider text-roseLab-600">Tələbə Özünüidarəetməsi</span>
          <h2 id="tgt-heading" class="text-2xl sm:text-3xl font-extrabold text-skyLab-950 mt-0.5">
            Tələbə Gənclər Təşkilatı (TGT)
          </h2>
        </div>
        <span class="rounded-full bg-roseLab-100 px-3.5 py-1 text-xs font-bold text-roseLab-900">
          Üzv sayı: <span id="tgt-count">0</span>
        </span>
      </div>

      <div class="space-y-2.5">
        <h3 class="text-sm font-extrabold uppercase tracking-wider text-skyLab-900">TGT Strukturu</h3>
        <div id="tgt-structure-cards" class="space-y-2.5"></div>
      </div>

      <form id="tgt-member-form" novalidate class="rounded-2xl border border-skyLab-200 bg-skyLab-50/65 p-4 sm:p-5 space-y-3">
        <h3 class="text-sm sm:text-base font-extrabold text-skyLab-950">TGT Üzvü Əlavə Et</h3>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
          <input id="tgt-f-ad" type="text" placeholder="Ad *" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <input id="tgt-f-soyad" type="text" placeholder="Soyad *" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <input id="tgt-f-atadi" type="text" placeholder="Ata adı *" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <input id="tgt-f-nomre" type="text" placeholder="Nömrə *" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <input id="tgt-f-ixtisas" type="text" placeholder="İxtisas *" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <input id="tgt-f-il" type="text" placeholder="İl *" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <select id="tgt-f-seviyye" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm font-semibold text-skyLab-950">
            <option value="İlk peşə">İlk peşə</option>
            <option value="Texniki peşə" selected>Texniki peşə</option>
            <option value="Yüksək peşə">Yüksək peşə</option>
          </select>
          <select id="tgt-f-odenis" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm font-semibold text-skyLab-950">
            <option value="Dövlət sifarişi" selected>Dövlət sifarişi</option>
            <option value="Ödənişli">Ödənişli</option>
          </select>
          <select id="tgt-f-dil" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm font-semibold text-skyLab-950">
            <option value="Azərbaycan" selected>Azərbaycan</option>
            <option value="Rus">Rus</option>
            <option value="İngilis">İngilis</option>
          </select>
        </div>
        <button type="submit" class="w-full sm:w-auto rounded-xl bg-gradient-to-r from-roseLab-500 to-skyLab-600 px-5 py-2.5 text-xs sm:text-sm font-bold text-white hover:from-roseLab-600 hover:to-skyLab-700">
          TGT Siyahısına Əlavə Et
        </button>
      </form>

      <div id="tgt-members-roster" class="space-y-3"></div>
    </section>

    <!-- VIEW 6: QEYDİYYAT VƏ GİRİŞ -->
    <section id="view-auth" data-view-panel="auth" aria-labelledby="auth-heading" class="hidden glass-panel rounded-3xl border border-skyLab-200 p-6 sm:p-8 shadow-sm space-y-6">
      <div>
        <span class="text-xs font-extrabold uppercase tracking-wider text-skyLab-700">İstifadəçi Kabineti</span>
        <h2 id="auth-heading" class="text-2xl sm:text-3xl font-extrabold text-skyLab-950 mt-0.5">
          Qeydiyyat və Giriş
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 mt-1">
          <strong>Ad Soyad</strong>, <strong>Nömrə</strong>, <strong>FİN</strong> və <strong>Seriya nömrəsi</strong> ilə qeydiyyatdan keçin və ya daxil olun.
        </p>
      </div>

      <div id="auth-session-banner" class="rounded-2xl border border-roseLab-200 bg-roseLab-50/70 p-4 text-xs sm:text-sm"></div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
        <div class="rounded-2xl border border-roseLab-200 bg-roseLab-50/45 p-4 sm:p-5 space-y-3">
          <h3 class="text-sm sm:text-base font-extrabold text-skyLab-950">Qeydiyyat</h3>
          <form id="register-account-form" novalidate class="space-y-2.5">
            <input id="reg-adsoyad" type="text" placeholder="Ad Soyad *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
            <input id="reg-nomre" type="text" placeholder="Nömrə *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <input id="reg-fin" type="text" maxlength="7" placeholder="FİN *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm uppercase" />
              <input id="reg-seriya" type="text" placeholder="Seriya nömrəsi *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm uppercase" />
            </div>
            <button type="submit" class="w-full rounded-xl bg-gradient-to-r from-roseLab-500 to-skyLab-600 px-4 py-2.5 text-xs sm:text-sm font-bold text-white hover:from-roseLab-600 hover:to-skyLab-700">
              Qeydiyyatdan Keç
            </button>
          </form>
        </div>

        <div class="rounded-2xl border border-skyLab-200 bg-skyLab-50/55 p-4 sm:p-5 space-y-3">
          <h3 class="text-sm sm:text-base font-extrabold text-skyLab-950">Giriş</h3>
          <form id="login-account-form" novalidate class="space-y-2.5">
            <input id="login-adsoyad" type="text" placeholder="Ad Soyad *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
            <input id="login-nomre" type="text" placeholder="Nömrə *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <input id="login-fin" type="text" maxlength="7" placeholder="FİN *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm uppercase" />
              <input id="login-seriya" type="text" placeholder="Seriya nömrəsi *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm uppercase" />
            </div>
            <button type="submit" class="w-full rounded-xl bg-skyLab-600 px-4 py-2.5 text-xs sm:text-sm font-bold text-white hover:bg-skyLab-700">
              Daxil Ol
            </button>
          </form>
        </div>
      </div>

      <div id="registered-accounts-list" class="space-y-2"></div>
    </section>

    <!-- VIEW 7: MÜƏLLİF BÖLMƏSİ (PIN 2026 + EDIT PERMISSION + BACKUP EXPORT/IMPORT) -->
    <section id="view-author" data-view-panel="author" aria-labelledby="author-heading" class="hidden glass-panel rounded-3xl border-2 border-roseLab-300 p-6 sm:p-8 shadow-sm space-y-6">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div>
          <span class="text-xs font-extrabold uppercase tracking-wider text-roseLab-700">Müəllif İdarəetməsi</span>
          <h2 id="author-heading" class="text-2xl sm:text-3xl font-extrabold text-skyLab-950 mt-0.5">
            Müəllif Bölməsi
          </h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-1">
            PIN kod: <strong class="text-roseLab-800">2026</strong>. Redaktə icazəsini, bərkidilmiş elanı və JSON ehtiyat nüsxəsini idarə edin.
          </p>
        </div>
        <span id="author-lock-badge" class="rounded-full bg-roseLab-100 px-3.5 py-1 text-xs font-extrabold text-roseLab-900">
          Kilidli
        </span>
      </div>

      <div id="author-locked-panel" class="rounded-2xl border border-roseLab-200 bg-roseLab-50/75 p-4 sm:p-5 space-y-3">
        <label for="author-pin-input" class="block text-xs sm:text-sm font-bold text-skyLab-950">
          Müəllif kabinetinə daxil olmaq üçün PIN kodu daxil edin:
        </label>
        <div class="flex flex-col sm:flex-row gap-2.5">
          <input id="author-pin-input" type="password" inputmode="numeric" placeholder="PIN kod (2026)" class="flex-1 rounded-xl border border-skyLab-300 bg-white px-3.5 py-2.5 text-xs sm:text-sm font-semibold" />
          <button id="author-unlock-btn" type="button" class="rounded-xl bg-gradient-to-r from-roseLab-500 to-skyLab-600 px-5 py-2.5 text-xs sm:text-sm font-bold text-white hover:from-roseLab-600 hover:to-skyLab-700">
            Kabineti Aç
          </button>
        </div>
      </div>

      <div id="author-unlocked-panel" class="hidden space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-2 rounded-2xl border border-skyLab-200 bg-skyLab-50/80 p-4">
          <div class="space-y-0.5">
            <div class="text-xs sm:text-sm font-extrabold text-skyLab-950">Müəllif Redaktə İcazəsi</div>
            <div class="text-xs text-slate-600">Aktiv olduqda Missiya, Haqqımda və Təhsil Pillələri üzərində "Dəyişiklik et" işləyir.</div>
          </div>
          <div class="flex items-center gap-2">
            <button id="toggle-official-edit-btn" type="button" class="rounded-xl bg-skyLab-600 px-3.5 py-2 text-xs font-bold text-white hover:bg-skyLab-700">
              İcazəni Dəyiş
            </button>
            <button id="author-lock-btn" type="button" class="rounded-xl border border-roseLab-300 bg-white px-3.5 py-2 text-xs font-bold text-roseLab-800 hover:bg-roseLab-50">
              Kilidlə
            </button>
          </div>
        </div>

        <form id="author-announcement-form" novalidate class="rounded-2xl border border-roseLab-200 bg-roseLab-50/55 p-4 sm:p-5 space-y-3">
          <div class="text-xs sm:text-sm font-extrabold text-skyLab-950">Bərkidilmiş Elan (Çatda Görünür)</div>
          <div class="flex flex-col sm:flex-row gap-2.5">
            <input id="author-announcement-input" type="text" placeholder="Rəsmi elan mətni..." class="flex-1 rounded-xl border border-roseLab-200 bg-white px-3.5 py-2 text-xs sm:text-sm" />
            <button type="submit" class="rounded-xl bg-roseLab-500 px-4 py-2 text-xs sm:text-sm font-bold text-white hover:bg-roseLab-600">Dərc Et</button>
          </div>
        </form>

        <!-- Backup Export & Import -->
        <div class="rounded-2xl border border-skyLab-200 bg-white p-4 sm:p-5 space-y-3">
          <div class="text-xs sm:text-sm font-extrabold text-skyLab-950">JSON Ehtiyat Nüsxə (Export / Import)</div>
          <p class="text-xs text-slate-600">
            Bütün portal məlumatlarını JSON kimi yükləyə və ya əvvəlki JSON ehtiyat nüsxəsini bərpa edə bilərsiniz.
          </p>
          <div class="flex flex-wrap items-center gap-2.5">
            <button id="export-backup-btn" type="button" class="rounded-xl bg-skyLab-600 px-4 py-2 text-xs font-bold text-white hover:bg-skyLab-700">
              JSON Yüklə (Export)
            </button>
            <label class="cursor-pointer rounded-xl border border-roseLab-300 bg-roseLab-50 px-4 py-2 text-xs font-bold text-roseLab-900 hover:bg-roseLab-100">
              JSON Bərpa Et (Import)
              <input id="import-backup-file" type="file" accept="application/json,.json" class="hidden" />
            </label>
            <button id="author-clear-chat-btn" type="button" class="rounded-xl border border-slate-300 bg-white px-3.5 py-2 text-xs font-bold text-slate-700 hover:bg-slate-50">
              Çatı Təmizlə
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- VIEW 8: ÇAT -->
    <section id="view-chat" data-view-panel="chat" aria-labelledby="chat-heading" class="hidden glass-panel rounded-3xl border border-skyLab-200 p-6 sm:p-8 shadow-sm space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <div>
          <span class="text-xs font-extrabold uppercase tracking-wider text-skyLab-700">Canlı Müzakirə</span>
          <h2 id="chat-heading" class="text-2xl sm:text-3xl font-extrabold text-skyLab-950 mt-0.5">Çat</h2>
        </div>
        <span class="rounded-full bg-skyLab-100 px-3.5 py-1 text-xs font-bold text-skyLab-950">
          Mesaj: <span id="chat-message-count">0</span>
        </span>
      </div>

      <div id="pinned-announcement-box" class="hidden rounded-2xl border border-roseLab-300 bg-roseLab-50/90 p-3.5 text-xs sm:text-sm text-roseLab-950"></div>

      <div id="chat-messages-box" class="soft-scroll max-h-72 overflow-y-auto rounded-2xl border border-skyLab-100 bg-skyLab-50/45 p-3.5 space-y-2.5"></div>

      <form id="chat-send-form" novalidate class="flex flex-col sm:flex-row gap-2.5">
        <input id="chat-sender-field" type="text" placeholder="Adınız (ixtiyari)" class="sm:w-44 rounded-xl border border-skyLab-200 bg-white px-3 py-2.5 text-xs sm:text-sm" />
        <input id="chat-text-field" type="text" placeholder="Çata mesaj yazın..." class="flex-1 rounded-xl border border-skyLab-200 bg-white px-3.5 py-2.5 text-xs sm:text-sm" />
        <button type="submit" class="rounded-xl bg-skyLab-600 px-5 py-2.5 text-xs sm:text-sm font-bold text-white hover:bg-skyLab-700">Göndər</button>
      </form>
    </section>

    <!-- VIEW 9: ŞƏRHLƏR -->
    <section id="view-comments" data-view-panel="comments" aria-labelledby="comments-heading" class="hidden glass-panel rounded-3xl border border-roseLab-200 p-6 sm:p-8 shadow-sm space-y-5">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <div>
          <span class="text-xs font-extrabold uppercase tracking-wider text-roseLab-600">İstifadəçi Rəyləri</span>
          <h2 id="comments-heading" class="text-2xl sm:text-3xl font-extrabold text-skyLab-950 mt-0.5">Şərhlər</h2>
        </div>
        <button id="copy-all-comments-btn" type="button" class="rounded-xl border border-skyLab-300 bg-skyLab-50 px-3.5 py-1.5 text-xs font-bold text-skyLab-950 hover:bg-skyLab-100">
          Şərhləri kopyala
        </button>
      </div>

      <form id="comment-post-form" novalidate class="rounded-2xl border border-roseLab-200 bg-roseLab-50/50 p-4 sm:p-5 space-y-3">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <input id="comment-author-field" type="text" placeholder="Ad Soyad *" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <input id="comment-topic-field" type="text" placeholder="Mövzu / İxtisas (ixtiyari)" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
        </div>
        <textarea id="comment-body-field" rows="3" placeholder="Şərhinizi yazın... *" class="w-full rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm"></textarea>
        <button type="submit" class="rounded-xl bg-gradient-to-r from-roseLab-500 to-skyLab-600 px-5 py-2.5 text-xs sm:text-sm font-bold text-white hover:from-roseLab-600 hover:to-skyLab-700">
          Şərh Yaz
        </button>
      </form>

      <div id="comments-feed" class="space-y-3"></div>
    </section>

    <!-- VIEW 10: ŞƏKİL & VİDEO -->
    <section id="view-media" data-view-panel="media" aria-labelledby="media-heading" class="hidden glass-panel rounded-3xl border border-skyLab-200 p-6 sm:p-8 shadow-sm space-y-5">
      <div>
        <span class="text-xs font-extrabold uppercase tracking-wider text-skyLab-700">Vizual Materiallar</span>
        <h2 id="media-heading" class="text-2xl sm:text-3xl font-extrabold text-skyLab-950 mt-0.5">Şəkil &amp; Video</h2>
      </div>

      <form id="media-upload-form" novalidate class="rounded-2xl border border-skyLab-200 bg-skyLab-50/55 p-4 sm:p-5 space-y-3">
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
          <input id="media-title-field" type="text" placeholder="Başlıq *" class="sm:col-span-2 rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <select id="media-type-field" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm font-semibold text-skyLab-950">
            <option value="image">Şəkil</option>
            <option value="video">Video</option>
          </select>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <input id="media-url-field" type="url" placeholder="Şəkil və ya video keçidi (https://...)" class="rounded-xl border border-skyLab-200 bg-white px-3 py-2 text-xs sm:text-sm" />
          <input id="media-file-field" type="file" accept="image/*,video/*" class="rounded-xl border border-roseLab-200 bg-white px-3 py-1.5 text-xs text-slate-700" />
        </div>
        <button type="submit" class="rounded-xl bg-gradient-to-r from-roseLab-500 to-skyLab-600 px-5 py-2.5 text-xs sm:text-sm font-bold text-white hover:from-roseLab-600 hover:to-skyLab-700">
          Əlavə Et
        </button>
      </form>

      <div id="media-items-list" class="space-y-4"></div>
    </section>
  </main>

  <script>
    (function () {
      'use strict';

      const AUTHOR_PIN = '2026';

      const KEYS = {
        ACTIVE_VIEW: 'peselab_v7_active_view',
        OFFICIAL_EDIT_ALLOWED: 'peselab_v7_official_edit_allowed',
        MISSION: 'peselab_v7_mission',
        ABOUT: 'peselab_v7_about',
        LEVELS: 'peselab_v7_levels',
        SPECS: 'peselab_v7_specs',
        TGT_MEMBERS: 'peselab_v7_tgt_members',
        USERS: 'peselab_v7_users',
        SESSION: 'peselab_v7_session',
        ANNOUNCEMENT: 'peselab_v7_announcement',
        CHAT: 'peselab_v7_chat',
        COMMENTS: 'peselab_v7_comments',
        MEDIA: 'peselab_v7_media'
      };

      const VIEW_LABELS = {
        mission: 'Missiya',
        about: 'Haqqımda',
        levels: 'Təhsil Pillələri',
        specializations: 'İxtisaslar',
        tgt: 'Tələbə Gənclər Təşkilatı (TGT)',
        auth: 'Qeydiyyat və Giriş',
        author: 'Müəllif Bölməsi',
        chat: 'Çat',
        comments: 'Şərhlər',
        media: 'Şəkil & Video'
      };

      const DEFAULT_MISSION = {
        title: 'Texniki Baxım Mədəniyyəti və Peşəkar Kadr Hazırlığı üçün Rəqəmsal Mərkəz',
        statement:
          'Peşə Lab-ın missiyası ilk peşə, texniki peşə və yüksək peşə təhsili pillələrində təhsil alan gənclərə və ustalara gündəlik texniki baxım, alət qulluğu, təhlükəsizlik, qiymətləndirmə və təhsil imkanları üzrə dəqiq və praktik bələdçi təqdim etməkdir.',
        pillars: [
          { badge: '01 • Gündəlik Baxım', text: 'Avadanlıq və iş sahəsinin hər məşğələdən əvvəl və sonra ardıcıl yoxlanışı.' },
          { badge: '02 • Təhsil Pillələri', text: 'İlk, texniki və yüksək peşə üzrə müddət, baza, təqaüd və universitetə keçid bələdçisi.' },
          { badge: '03 • Tələbə İcması', text: '☰ menyusu vasitəsilə TGT, qeydiyyat, müəllif bölməsi, çat, şərhlər və mediaya keçid.' }
        ]
      };

      const DEFAULT_ABOUT = {
        title: 'Peşə Lab Haqqımda',
        body:
          'Peşə Lab peşə təhsili sahəsində nəzəri biliklərlə emalatxana praktikası arasındakı boşluğu azaltmaq üçün yaradılıb. Səhifə əsas ekranda sadə və fokuslanmış saxlanılır; digər bütün bölmələr yuxarı sağ ☰ menyusu vasitəsilə seçilib açılır.'
      };

      const DEFAULT_LEVELS = [
        {
          id: 'ilk-pese',
          name: 'İlk peşə təhsili',
          duration: '6 ay – 1 il',
          admissionBase: 'Ümumi orta (9-cu sinif) və ya tam orta (11-ci sinif) təhsil bazası',
          scholarship: 'Dövlət sifarişi ilə oxuyan tələbələr üçün müəyyən olunmuş qaydada təqaüd və sosial dəstək imkanı',
          assessment: 'Nəzəri sorğu/test və emalatxanada praktiki tapşırıqların nəticələrinə əsaslanan qiymətləndirmə',
          universityChance: 'Müvafiq qaydalara uyğun növbəti təhsil pillələrinə və ali təhsilə keçid imkanı'
        },
        {
          id: 'texniki-pese',
          name: 'Texniki peşə təhsili',
          duration: '2 – 3 il',
          admissionBase: 'Ümumi orta təhsil (9-cu sinif) bazası',
          scholarship: 'Dövlət hesabına təhsil alan tələbələr üçün akademik müvəffəqiyyətə uyğun təqaüd imkanı',
          assessment: 'Semestr imtahanları, istehsalat/tədris təcrübəsi qiymətləndirməsi və yekun ixtisas imtahanı',
          universityChance: 'Tam orta təhsil sənədi və qəbul imtahanı nəticələrinə əsasən universitetə keçid şansı'
        },
        {
          id: 'yuksek-pese',
          name: 'Yüksək peşə təhsili',
          duration: '3 – 4 il',
          admissionBase: 'Tam orta təhsil (11-ci sinif) bazası',
          scholarship: 'Dövlət hesabına oxuyan tələbələr üçün göstəricilərə əsasən təqaüd imkanı',
          assessment: 'Modul/semestr imtahanları, layihə və laboratoriya qiymətləndirməsi, buraxılış imtahanı',
          universityChance: 'Yüksək — ali təhsil müəssisələrinə qəbul qaydalarına uyğun universitetə keçid imkanı'
        }
      ];

      const DEFAULT_SPECS = [
        {
          id: 'sp-1',
          name: 'Elektrik və Elektronika',
          domain: 'Energetika və Avtomatika',
          level: 'Texniki peşə təhsili',
          duration: '3 il',
          dailyCare: 'Naqil izolyasiyası, klemens sıxlığı və iş masasının təmizliyi yoxlanılır.',
          toolCare: 'Dielektrik vintaçanlar, multimetr probu və lehim ucu quru və saz saxlanır.',
          safety: 'Gərginlik kəsilmədən dövrəyə toxunulmur; dielektrik əlcək və eynək taxılır.'
        },
        {
          id: 'sp-2',
          name: 'Kompüter və Şəbəkə',
          domain: 'İKT və Şəbəkə',
          level: 'Texniki peşə təhsili',
          duration: '3 il',
          dailyCare: 'Soyutma ventilyatorlarının tozu təmizlənir, şəbəkə kabelləri səliqələnir.',
          toolCare: 'Krimper, kabel test cihazı və anti-statik vasitələr quru qutuda saxlanır.',
          safety: 'Statik elektrik boşaldılır, açıq korpusda ehtiyatlı davranılır.'
        },
        {
          id: 'sp-3',
          name: 'Avtomobil və Mexanika',
          domain: 'Nəqliyyat və Mexanika',
          level: 'Yüksək peşə təhsili',
          duration: '3 – 4 il',
          dailyCare: 'Mühərrik yağı, soyuducu/əyləc mayeləri, təkər təzyiqi və sızmalar yoxlanılır.',
          toolCare: 'Açar dəstləri, dinamometrik açar və domkrat təmizlənir və yağlanır.',
          safety: 'Qaldırılmış avtomobil altında etibarlı dayaq dirəyi olmadan işləmək olmaz.'
        },
        {
          id: 'sp-4',
          name: 'Emalatxana Avadanlıqları',
          domain: 'İstehsal və Metal',
          level: 'İlk peşə təhsili',
          duration: '6 ay – 1 il',
          dailyCare: 'Mühafizə örtükləri, qəza dayandırma düyməsi və yonqar təmizliyi yoxlanılır.',
          toolCare: 'Kəsici və ölçmə alətləri iti, quru və səliqəli saxlanır.',
          safety: 'Qoruyucu eynək və bağlı ayaqqabı məcburidir; boş geyim və əlcək olmaz.'
        },
        {
          id: 'sp-5',
          name: 'Qaynaq və Metal İşləmə',
          domain: 'İstehsal və Metal',
          level: 'Texniki peşə təhsili',
          duration: '2 – 3 il',
          dailyCare: 'Qaynaq kabelləri, elektrod tutucusu, qaz şlanqları və şlak qalıqları yoxlanır.',
          toolCare: 'Qaynaq maskasının şüşəsi, şlak çəkici və metal fırçalar saz saxlanır.',
          safety: 'Qaynaq maskası, odadavamlı geyim və ventilyasiya vacibdir.'
        },
        {
          id: 'sp-6',
          name: 'İsitmə, Soyutma və Havalandırma',
          domain: 'İqlim və Sənaye Sistemləri',
          level: 'Texniki peşə təhsili',
          duration: '3 il',
          dailyCare: 'Hava filtrləri, drenaj xətləri, təzyiq göstəriciləri və səslər yoxlanılır.',
          toolCare: 'Manometrik kollektor, vakuum nasosu və boru kəsənlər təmiz saxlanır.',
          safety: 'Soyuducu aqent və elektrik işlərində eynək və əlcək istifadə edilir.'
        },
        {
          id: 'sp-7',
          name: 'Sənaye Avtomatlaşdırması',
          domain: 'Energetika və Avtomatika',
          level: 'Yüksək peşə təhsili',
          duration: '3 – 4 il',
          dailyCare: 'İdarəetmə şkafının indikatorları, sensor kabelləri və toz səviyyəsi yoxlanılır.',
          toolCare: 'Dəqiq vintaçanlar, multimetr və ölçü cihazları qorunur.',
          safety: 'Avtomatik iş rejimində hərəkət edən ötürücülərdən təhlükəsiz məsafədə dayanılır.'
        },
        {
          id: 'sp-8',
          name: 'Tibbi Avadanlıqlara Baxım',
          domain: 'İqlim və Sənaye Sistemləri',
          level: 'Yüksək peşə təhsili',
          duration: '3 – 4 il',
          dailyCare: 'Korpusun vəziyyəti, naqillər, göstəricilər və təmizlik təlimata uyğun yoxlanır.',
          toolCare: 'Yalnız uyğun təmizləyici vasitələr və ayrılmış alət çantası istifadə olunur.',
          safety: 'Gigiyena qaydalarına və nasaz cihazın dərhal ayrılmasına riayət edilir.'
        },
        {
          id: 'sp-9',
          name: 'Kənd Təsərrüfatı Texnikası',
          domain: 'Nəqliyyat və Mexanika',
          level: 'Texniki peşə təhsili',
          duration: '2 – 3 il',
          dailyCare: 'Mühərrik yağı, yanacaq, hidravlika mayesi, hava filtri və radiator yoxlanılır.',
          toolCare: 'Yağlama şprisi, açarlar və işçi aqreqat hissələri təmizlənib yağlanır.',
          safety: 'Tənzimləmədən əvvəl mühərrik söndürülür və mühafizə örtükləri bağlı qalır.'
        },
        {
          id: 'sp-10',
          name: 'Lift və Yükqaldırıcı Avadanlıqlar',
          domain: 'İqlim və Sənaye Sistemləri',
          level: 'Yüksək peşə təhsili',
          duration: '3 – 4 il',
          dailyCare: 'Əyləc sistemi, kanat/zəncir vəziyyəti, düymələr və titrəmə yoxlanılır.',
          toolCare: 'Ölçü və mexaniki baxım alətləri zərbədən qorunmuş şəkildə saxlanır.',
          safety: 'Nominal yük həddi aşılmır, təhlükəsizlik kilidləri qorunur.'
        },
        {
          id: 'sp-11',
          name: 'Telekommunikasiya və Optik Xətlər',
          domain: 'İKT və Şəbəkə',
          level: 'Texniki peşə təhsili',
          duration: '3 il',
          dailyCare: 'Optik/mis kabellərin əyilmə radiusu, muftalar və qutular yoxlanılır.',
          toolCare: 'Optik təmizləyicilər, kəsici/soyucu alətlər və ölçü cihazları saxlanır.',
          safety: 'Optik lifin ucuna birbaşa gözlə baxılmır; sahə mühafizəsi təmin edilir.'
        },
        {
          id: 'sp-12',
          name: 'Sənaye Nasosları və Kompressorlar',
          domain: 'İstehsal və Metal',
          level: 'İlk peşə təhsili',
          duration: '6 ay – 1 il',
          dailyCare: 'Təzyiq göstəricisi, titrəmə, yağlama səviyyəsi və sızmalar yoxlanılır.',
          toolCare: 'Açarlar, kipləşdirici materiallar və ölçü alətləri səliqəli saxlanır.',
          safety: 'Təzyiqli xətt açılmadan əvvəl təzyiq boşaldılır və qoruyucu vasitələr taxılır.'
        }
      ];

      const TGT_STRUCTURE = [
        { role: 'TGT Sədri', desc: 'Təşkilatın ümumi idarəçiliyi və tələbə təşəbbüslərinin əlaqələndirilməsi.' },
        { role: 'Sədr Müavinləri', desc: 'Tədris-praktika dəstəyi, müraciətlər və şöbələrin işinin təşkili.' },
        { role: 'Layihə və Tədbir Departamenti', desc: 'Peşə yarışları, ustad dərsləri və tələbə tədbirlərinin keçirilməsi.' },
        { role: 'Media və Kommunikasiya Komandası', desc: 'Tələbə fəaliyyətlərinin foto/video işıqlandırılması və elanlar.' },
        { role: 'Könüllülər Qrupu', desc: 'Yeni tələbələrin uyğunlaşması, emalatxana nizamı və sosial təşəbbüslər.' }
      ];

      const DEFAULT_TGT_MEMBERS = [
        {
          id: 'tgt-1',
          ad: 'Aysel',
          soyad: 'Quliyeva',
          atadi: 'Elçin',
          nomre: '+994 50 321 45 67',
          ixtisas: 'Elektrik və Elektronika',
          il: '2026 / II kurs',
          seviyye: 'Texniki peşə',
          odenis: 'Dövlət sifarişi',
          dil: 'Azərbaycan'
        }
      ];

      const DEFAULT_USERS = [
        { fullName: 'Nigar Məmmədova', phone: '+994 50 555 22 11', fin: '7AB8C9D', serial: 'AA1234567' }
      ];

      const DEFAULT_CHAT = [
        { id: 'ch-1', sender: 'Peşə Lab', text: 'Xoş gəldiniz! Bölmələr arasında ☰ menyusu ilə keçid edə bilərsiniz.', time: nowShort() }
      ];

      const DEFAULT_COMMENTS = [
        { id: 'cm-1', author: 'Rəşad K.', topic: 'Təhsil Pillələri', text: 'Pillələr üzrə müddət, baza və keçid şansı barədə məlumatlar aydın və səliqəlidir.', time: nowShort() }
      ];

      const DEFAULT_MEDIA = [
        {
          id: 'md-1',
          title: 'Peşə Lab — Texniki Baxım Portalı',
          type: 'image',
          url: 'https://placehold.co/800x340/fdf2f8/0c4a6e?text=Pese+Lab'
        }
      ];

      function nowShort() {
        try {
          return new Date().toLocaleTimeString('az-AZ', { hour: '2-digit', minute: '2-digit' });
        } catch (_e) {
          return 'İndi';
        }
      }

      function loadJson(key, fallback) {
        try {
          const raw = localStorage.getItem(key);
          if (!raw) return fallback;
          const parsed = JSON.parse(raw);
          return parsed !== null && parsed !== undefined ? parsed : fallback;
        } catch (_err) {
          return fallback;
        }
      }

      function saveJson(key, value) {
        try {
          localStorage.setItem(key, JSON.stringify(value));
        } catch (_err) {
          // Ignore storage write errors in restricted environments
        }
      }

      function escapeHtml(val) {
        return String(val ?? '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      function sanitizeMediaUrl(url) {
        const clean = String(url ?? '').trim();
        if (!clean) return '';
        if (
          clean.startsWith('https://') ||
          clean.startsWith('http://') ||
          clean.startsWith('data:image/') ||
          clean.startsWith('data:video/') ||
          clean.startsWith('blob:')
        ) {
          return clean;
        }
        return '';
      }

      function normalizeText(str) {
        return String(str ?? '')
          .toLowerCase()
          .replace(/ə/g, 'e')
          .replace(/ı/g, 'i')
          .replace(/ö/g, 'o')
          .replace(/ü/g, 'u')
          .replace(/ğ/g, 'g')
          .replace(/ş/g, 's')
          .replace(/ç/g, 'c')
          .trim();
      }

      function normalizeCode(str) {
        return String(str ?? '').replace(/\s+/g, '').toUpperCase().trim();
      }

      function normalizePhone(str) {
        return String(str ?? '').replace(/[^\d+]/g, '').trim();
      }

      function titleCaseAz(raw) {
        const cleaned = String(raw ?? '').trim().replace(/\s+/g, ' ');
        if (!cleaned) return 'Yeni İxtisas';
        return cleaned
          .split(' ')
          .map((w) => (w ? w.charAt(0).toUpperCase() + w.slice(1) : ''))
          .join(' ');
      }

      function buildDynamicSpecCard(rawName) {
        const name = titleCaseAz(rawName);
        return {
          id: 'dyn-' + normalizeText(name).replace(/[^a-z0-9]+/g, '-'),
          name,
          domain: 'Digər Peşələr',
          level: 'Texniki peşə təhsili',
          duration: '2 – 3 il',
          dailyCare: `${name} üzrə işə başlamazdan əvvəl iş sahəsi və avadanlıqların sazlığı yoxlanılır.`,
          toolCare: `${name} alət və cihazları işdən sonra təmizlənir, qurudulur və yerində saxlanır.`,
          safety: `${name} məşğələlərində fərdi mühafizə və təhlükəsizlik qaydalarına riayət edilir.`
        };
      }

      let toastTimer = null;
      function showToast(message) {
        const el = document.getElementById('toast-banner');
        if (!el) return;
        el.textContent = message;
        el.classList.remove('hidden');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          el.classList.add('hidden');
        }, 2800);
      }

      const savedView = loadJson(KEYS.ACTIVE_VIEW, 'mission');
      const state = {
        activeView: VIEW_LABELS[savedView] ? savedView : 'mission',
        officialEditAllowed: Boolean(loadJson(KEYS.OFFICIAL_EDIT_ALLOWED, false)),
        authorUnlocked: false,
        mission: Object.assign({}, DEFAULT_MISSION, loadJson(KEYS.MISSION, {})),
        about: Object.assign({}, DEFAULT_ABOUT, loadJson(KEYS.ABOUT, {})),
        levels: Array.isArray(loadJson(KEYS.LEVELS, DEFAULT_LEVELS)) ? loadJson(KEYS.LEVELS, DEFAULT_LEVELS) : [...DEFAULT_LEVELS],
        specs: Array.isArray(loadJson(KEYS.SPECS, DEFAULT_SPECS)) ? loadJson(KEYS.SPECS, DEFAULT_SPECS) : [...DEFAULT_SPECS],
        tgtMembers: Array.isArray(loadJson(KEYS.TGT_MEMBERS, DEFAULT_TGT_MEMBERS))
          ? loadJson(KEYS.TGT_MEMBERS, DEFAULT_TGT_MEMBERS)
          : [...DEFAULT_TGT_MEMBERS],
        users: Array.isArray(loadJson(KEYS.USERS, DEFAULT_USERS)) ? loadJson(KEYS.USERS, DEFAULT_USERS) : [...DEFAULT_USERS],
        session: loadJson(KEYS.SESSION, null),
        announcement: loadJson(KEYS.ANNOUNCEMENT, ''),
        chat: Array.isArray(loadJson(KEYS.CHAT, DEFAULT_CHAT)) ? loadJson(KEYS.CHAT, DEFAULT_CHAT) : [...DEFAULT_CHAT],
        comments: Array.isArray(loadJson(KEYS.COMMENTS, DEFAULT_COMMENTS))
          ? loadJson(KEYS.COMMENTS, DEFAULT_COMMENTS)
          : [...DEFAULT_COMMENTS],
        media: Array.isArray(loadJson(KEYS.MEDIA, DEFAULT_MEDIA)) ? loadJson(KEYS.MEDIA, DEFAULT_MEDIA) : [...DEFAULT_MEDIA],
        searchQuery: '',
        activeDomain: 'ALL',
        drawerOpen: false
      };

      function setDrawerState(open) {
        state.drawerOpen = Boolean(open);
        const drawer = document.getElementById('slide-drawer');
        const backdrop = document.getElementById('drawer-backdrop');
        const btn = document.getElementById('hamburger-btn');
        if (btn) btn.setAttribute('aria-expanded', state.drawerOpen ? 'true' : 'false');
        if (state.drawerOpen) {
          backdrop?.classList.remove('hidden');
          drawer?.classList.remove('translate-x-full');
        } else {
          drawer?.classList.add('translate-x-full');
          backdrop?.classList.add('hidden');
        }
      }

      function switchView(viewName, closeDrawer = true) {
        if (!VIEW_LABELS[viewName]) return;
        state.activeView = viewName;
        saveJson(KEYS.ACTIVE_VIEW, state.activeView);

        document.querySelectorAll('[data-view-panel]').forEach((panel) => {
          const isMatch = panel.getAttribute('data-view-panel') === viewName;
          panel.classList.toggle('hidden', !isMatch);
        });

        document.querySelectorAll('[data-nav-view]').forEach((btn) => {
          const isCurrent = btn.getAttribute('data-nav-view') === viewName;
          btn.className = isCurrent
            ? 'drawer-item w-full flex items-center justify-between rounded-2xl bg-gradient-to-r from-roseLab-500 to-skyLab-600 px-3.5 py-2.5 text-left text-white transition-colors'
            : 'drawer-item w-full flex items-center justify-between rounded-2xl bg-roseLab-50/75 px-3.5 py-2.5 text-left text-skyLab-950 hover:bg-skyLab-100 transition-colors';
        });

        const subtitleEl = document.getElementById('active-section-subtitle');
        if (subtitleEl) subtitleEl.textContent = VIEW_LABELS[viewName];

        if (closeDrawer) setDrawerState(false);
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      function renderMission() {
        document.getElementById('mission-title').textContent = state.mission.title || '';
        document.getElementById('mission-statement').textContent = state.mission.statement || '';
        const pillars = Array.isArray(state.mission.pillars) && state.mission.pillars.length === 3
          ? state.mission.pillars
          : DEFAULT_MISSION.pillars;

        const grid = document.getElementById('mission-pillars');
        if (grid) {
          const styles = [
            'border-roseLab-200 bg-roseLab-50/85 text-roseLab-900',
            'border-skyLab-200 bg-skyLab-50/85 text-skyLab-950',
            'border-roseLab-200 bg-white/95 text-roseLab-900'
          ];
          grid.innerHTML = pillars.map((p, i) => `
            <div class="rounded-2xl border ${styles[i % styles.length]} p-4 space-y-1">
              <div class="text-xs font-extrabold uppercase tracking-wider">${escapeHtml(p.badge)}</div>
              <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${escapeHtml(p.text)}</p>
            </div>
          `).join('');
        }
      }

      function renderAbout() {
        document.getElementById('about-title').textContent = state.about.title || '';
        document.getElementById('about-body').textContent = state.about.body || '';
      }

      function populateLevelEditor() {
        const id = document.getElementById('select-edit-level')?.value;
        const lvl = state.levels.find((l) => l.id === id) || state.levels[0];
        if (!lvl) return;
        document.getElementById('input-level-duration').value = lvl.duration || '';
        document.getElementById('input-level-base').value = lvl.admissionBase || '';
        document.getElementById('input-level-scholarship').value = lvl.scholarship || '';
        document.getElementById('input-level-uni').value = lvl.universityChance || '';
        document.getElementById('input-level-assessment').value = lvl.assessment || '';
      }

      function renderLevels() {
        const list = document.getElementById('levels-cards-list');
        const select = document.getElementById('select-edit-level');
        if (!list) return;

        list.innerHTML = state.levels.map((lvl, idx) => {
          const border = idx % 2 === 0 ? 'border-roseLab-200' : 'border-skyLab-200';
          const tag = idx % 2 === 0 ? 'bg-roseLab-100 text-roseLab-900' : 'bg-skyLab-100 text-skyLab-950';
          return `
            <article class="glass-panel rounded-3xl border ${border} p-6 shadow-sm space-y-3">
              <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
                <div class="flex items-center gap-2.5">
                  <span class="rounded-full ${tag} px-3 py-1 text-xs font-extrabold">0${idx + 1}</span>
                  <h3 class="text-xl font-extrabold text-skyLab-950">${escapeHtml(lvl.name)}</h3>
                </div>
                <span class="rounded-full bg-skyLab-50 border border-skyLab-200 px-3 py-1 text-xs font-bold text-skyLab-900">
                  Müddət: ${escapeHtml(lvl.duration)}
                </span>
              </div>
              <div class="space-y-1.5 text-xs sm:text-sm text-slate-700 leading-relaxed">
                <div><strong class="text-skyLab-950">Təhsil bazası:</strong> ${escapeHtml(lvl.admissionBase)}</div>
                <div><strong class="text-skyLab-950">Təqaüd:</strong> ${escapeHtml(lvl.scholarship)}</div>
                <div><strong class="text-skyLab-950">İmtahan və qiymətləndirmə:</strong> ${escapeHtml(lvl.assessment)}</div>
                <div><strong class="text-roseLab-800">Universitetə keçid şansı:</strong> ${escapeHtml(lvl.universityChance)}</div>
              </div>
            </article>
          `;
        }).join('');

        if (select) {
          const currentId = select.value;
          select.innerHTML = state.levels.map((l) => `<option value="${escapeHtml(l.id)}">${escapeHtml(l.name)}</option>`).join('');
          if (currentId && state.levels.some((l) => l.id === currentId)) select.value = currentId;
          populateLevelEditor();
        }
      }

      function renderDomainPills() {
        const pillsWrap = document.getElementById('spec-domain-pills');
        if (!pillsWrap) return;
        const domains = ['ALL', ...Array.from(new Set(state.specs.map((s) => s.domain).filter(Boolean)))];
        pillsWrap.innerHTML = domains.map((dom) => {
          const isActive = state.activeDomain === dom;
          const label = dom === 'ALL' ? 'Hamısı' : dom;
          const cls = isActive
            ? 'bg-gradient-to-r from-roseLab-500 to-skyLab-600 text-white border-transparent'
            : 'bg-white text-skyLab-950 border-skyLab-200 hover:bg-roseLab-50';
          return `<button type="button" data-domain-pill="${escapeHtml(dom)}" class="rounded-full border px-3.5 py-1.5 text-xs font-bold transition-all ${cls}">${escapeHtml(label)}</button>`;
        }).join('');
      }

      function renderSpecializations() {
        renderDomainPills();
        const qNorm = normalizeText(state.searchQuery);
        const filtered = state.specs.filter((sp) => {
          const domainOk = state.activeDomain === 'ALL' || sp.domain === state.activeDomain;
          if (!domainOk) return false;
          if (!qNorm) return true;
          return (
            normalizeText(sp.name).includes(qNorm) ||
            normalizeText(sp.domain).includes(qNorm) ||
            normalizeText(sp.level).includes(qNorm) ||
            normalizeText(sp.dailyCare).includes(qNorm)
          );
        });

        const dynBox = document.getElementById('dynamic-spec-preview');
        const exactExists = state.specs.some((s) => normalizeText(s.name) === qNorm);
        if (qNorm.length >= 2 && filtered.length === 0 && !exactExists && dynBox) {
          const gen = buildDynamicSpecCard(state.searchQuery);
          dynBox.classList.remove('hidden');
          dynBox.innerHTML = `
            <div class="rounded-2xl border-2 border-roseLab-300 bg-gradient-to-br from-roseLab-50/90 to-skyLab-50/90 p-5 space-y-3">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div>
                  <span class="rounded-full bg-roseLab-500 px-2.5 py-0.5 text-[11px] font-bold text-white">Avtomatik Yaradıldı</span>
                  <h3 class="text-lg font-extrabold text-skyLab-950 mt-1">${escapeHtml(gen.name)}</h3>
                </div>
                <button id="pin-dynamic-spec-btn" type="button" data-pin-name="${escapeHtml(gen.name)}" class="rounded-xl bg-skyLab-600 px-3.5 py-2 text-xs font-bold text-white hover:bg-skyLab-700">
                  Siyahıya bərkit
                </button>
              </div>
              <div class="text-xs text-slate-600"><strong>Səviyyə:</strong> ${escapeHtml(gen.level)} &bull; <strong>Müddət:</strong> ${escapeHtml(gen.duration)}</div>
              <div class="space-y-1.5 text-xs sm:text-sm text-slate-700">
                <div><strong class="text-skyLab-950">Gündəlik baxım:</strong> ${escapeHtml(gen.dailyCare)}</div>
                <div><strong class="text-skyLab-950">Alət qulluğu:</strong> ${escapeHtml(gen.toolCare)}</div>
                <div><strong class="text-roseLab-800">Təhlükəsizlik:</strong> ${escapeHtml(gen.safety)}</div>
              </div>
            </div>
          `;
        } else if (dynBox) {
          dynBox.classList.add('hidden');
          dynBox.innerHTML = '';
        }

        const list = document.getElementById('specs-cards-list');
        if (!list) return;

        if (filtered.length === 0) {
          list.innerHTML = `<div class="glass-panel rounded-3xl border border-skyLab-200 p-6 text-center text-xs sm:text-sm text-slate-600">${qNorm ? 'Bu ada uyğun hazır ixtisas yoxdur — yuxarıda avtomatik kart yaradıldı.' : 'Bu kateqoriyada ixtisas tapılmadı.'}</div>`;
          return;
        }

        list.innerHTML = filtered.map((sp) => `
          <article class="glass-panel rounded-3xl border border-skyLab-200 p-6 shadow-sm space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2 border-b border-skyLab-100 pb-3">
              <div>
                <h3 class="text-lg sm:text-xl font-extrabold text-skyLab-950">${escapeHtml(sp.name)}</h3>
                <div class="text-xs text-slate-500">${escapeHtml(sp.domain)} &bull; ${escapeHtml(sp.level)} (${escapeHtml(sp.duration)})</div>
              </div>
              <span class="rounded-full bg-roseLab-100 px-3 py-1 text-xs font-bold text-roseLab-900">Texniki Baxım</span>
            </div>
            <div class="space-y-1.5 text-xs sm:text-sm text-slate-700 leading-relaxed">
              <div><strong class="text-skyLab-950">Gündəlik baxım:</strong> ${escapeHtml(sp.dailyCare)}</div>
              <div><strong class="text-skyLab-950">Alət qulluğu:</strong> ${escapeHtml(sp.toolCare)}</div>
              <div><strong class="text-roseLab-800">Təhlükəsizlik:</strong> ${escapeHtml(sp.safety)}</div>
            </div>
          </article>
        `).join('');
      }

      function renderTgtSection() {
        const structWrap = document.getElementById('tgt-structure-cards');
        const rosterWrap = document.getElementById('tgt-members-roster');
        const countEl = document.getElementById('tgt-count');
        if (countEl) countEl.textContent = String(state.tgtMembers.length);

        if (structWrap) {
          structWrap.innerHTML = TGT_STRUCTURE.map((item, idx) => `
            <div class="rounded-2xl border border-roseLab-200/80 bg-white/95 p-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div class="text-xs sm:text-sm font-extrabold text-skyLab-950">
                <span class="mr-2 rounded-full bg-roseLab-100 px-2.5 py-0.5 text-[11px] text-roseLab-900">0${idx + 1}</span>
                ${escapeHtml(item.role)}
              </div>
              <div class="text-xs sm:text-sm text-slate-600 sm:text-right">${escapeHtml(item.desc)}</div>
            </div>
          `).join('');
        }

        if (rosterWrap) {
          if (state.tgtMembers.length === 0) {
            rosterWrap.innerHTML = `<div class="rounded-2xl border border-skyLab-100 bg-white p-5 text-center text-xs sm:text-sm text-slate-500">TGT üzv siyahısı boşdur.</div>`;
            return;
          }
          rosterWrap.innerHTML = state.tgtMembers.map((m, idx) => `
            <div class="rounded-2xl border border-skyLab-200 bg-white p-4 space-y-2">
              <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-2">
                <div class="text-xs sm:text-sm font-extrabold text-skyLab-950">
                  ${idx + 1}. ${escapeHtml(m.soyad)} ${escapeHtml(m.ad)} ${escapeHtml(m.atadi)} oğlu/qızı
                </div>
                <div class="flex items-center gap-2">
                  <span class="rounded-full bg-roseLab-100 px-2.5 py-0.5 text-[11px] font-bold text-roseLab-900">
                    ${escapeHtml(m.seviyye)} &bull; ${escapeHtml(m.il)}
                  </span>
                  <button type="button" data-remove-tgt="${escapeHtml(m.id)}" class="rounded-lg bg-roseLab-500 px-2.5 py-0.5 text-xs font-bold text-white hover:bg-roseLab-600">Sil</button>
                </div>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2 text-xs text-slate-700">
                <div><strong>Nömrə:</strong> ${escapeHtml(m.nomre)}</div>
                <div><strong>İxtisas:</strong> ${escapeHtml(m.ixtisas)}</div>
                <div><strong>Ödəniş növü:</strong> ${escapeHtml(m.odenis)}</div>
                <div><strong>Tədris dili:</strong> ${escapeHtml(m.dil)}</div>
              </div>
            </div>
          `).join('');
        }
      }

      function renderAuthSection() {
        const chip = document.getElementById('header-auth-chip');
        const banner = document.getElementById('auth-session-banner');
        const accountsList = document.getElementById('registered-accounts-list');

        if (state.session) {
          if (chip) chip.textContent = state.session.fullName;
          if (banner) {
            banner.innerHTML = `
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div class="space-y-0.5">
                  <div><strong class="text-skyLab-950">Daxil olub: ${escapeHtml(state.session.fullName)}</strong> <span class="text-roseLab-800 font-semibold">&bull; ${escapeHtml(state.session.phone)}</span></div>
                  <div class="text-xs text-slate-600">FİN: <strong>${escapeHtml(state.session.fin)}</strong> &bull; Seriya nömrəsi: <strong>${escapeHtml(state.session.serial)}</strong></div>
                </div>
                <button id="sign-out-btn" type="button" class="rounded-xl border border-roseLab-300 bg-white px-3.5 py-1.5 text-xs font-bold text-roseLab-800 hover:bg-roseLab-100">Çıxış</button>
              </div>
            `;
          }
        } else {
          if (chip) chip.textContent = 'Giriş / Qeydiyyat';
          if (banner) banner.textContent = 'Hazırda aktiv sessiya yoxdur. Ad Soyad, Nömrə, FİN və Seriya nömrəsi ilə qeydiyyatdan keçə və ya daxil ola bilərsiniz.';
        }

        if (accountsList) {
          accountsList.innerHTML = state.users.map((u) => `
            <div class="rounded-2xl border border-skyLab-200/80 bg-white px-4 py-2.5 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs">
              <div><strong class="text-skyLab-950">${escapeHtml(u.fullName)}</strong> <span class="text-slate-600">&bull; ${escapeHtml(u.phone)}</span></div>
              <div class="flex flex-wrap items-center gap-2">
                <span class="rounded-full bg-roseLab-100 px-2.5 py-0.5 font-bold text-roseLab-900">FİN: ${escapeHtml(u.fin)}</span>
                <span class="rounded-full bg-skyLab-100 px-2.5 py-0.5 font-bold text-skyLab-950">Seriya: ${escapeHtml(u.serial)}</span>
              </div>
            </div>
          `).join('');
        }
      }

      function renderAuthorSection() {
        const badge = document.getElementById('author-lock-badge');
        const lockedBox = document.getElementById('author-locked-panel');
        const unlockedBox = document.getElementById('author-unlocked-panel');
        const togglePermBtn = document.getElementById('toggle-official-edit-btn');

        if (state.authorUnlocked) {
          if (badge) {
            badge.textContent = 'Açıqdır';
            badge.className = 'rounded-full bg-skyLab-100 px-3.5 py-1 text-xs font-extrabold text-skyLab-950';
          }
          lockedBox?.classList.add('hidden');
          unlockedBox?.classList.remove('hidden');
        } else {
          if (badge) {
            badge.textContent = 'Kilidli';
            badge.className = 'rounded-full bg-roseLab-100 px-3.5 py-1 text-xs font-extrabold text-roseLab-900';
          }
          lockedBox?.classList.remove('hidden');
          unlockedBox?.classList.add('hidden');
        }

        if (togglePermBtn) {
          togglePermBtn.textContent = state.officialEditAllowed
            ? 'Redaktə İcazəsini Bağla (Aktiv)'
            : 'Redaktə İcazəsini Ver (Bağlı)';
        }
      }

      function renderChatSection() {
        const countEl = document.getElementById('chat-message-count');
        const msgBox = document.getElementById('chat-messages-box');
        const pinBox = document.getElementById('pinned-announcement-box');
        if (countEl) countEl.textContent = String(state.chat.length);

        if (pinBox) {
          if (state.announcement) {
            pinBox.classList.remove('hidden');
            pinBox.innerHTML = `<strong class="uppercase tracking-wider text-xs">Bərkidilmiş Elan:</strong> ${escapeHtml(state.announcement)}`;
          } else {
            pinBox.classList.add('hidden');
            pinBox.innerHTML = '';
          }
        }

        if (!msgBox) return;
        if (state.chat.length === 0) {
          msgBox.innerHTML = `<div class="py-5 text-center text-xs sm:text-sm text-slate-500">Çatda mesaj yoxdur.</div>`;
          return;
        }
        msgBox.innerHTML = state.chat.map((m) => `
          <div class="rounded-2xl border border-skyLab-200/80 bg-white p-3 space-y-1">
            <div class="flex items-center justify-between gap-2 text-xs">
              <span class="font-extrabold text-roseLab-800">${escapeHtml(m.sender)}</span>
              <span class="text-[11px] text-slate-400">${escapeHtml(m.time)}</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-800">${escapeHtml(m.text)}</p>
          </div>
        `).join('');
        msgBox.scrollTop = msgBox.scrollHeight;
      }

      function renderCommentsSection() {
        const feed = document.getElementById('comments-feed');
        if (!feed) return;
        if (state.comments.length === 0) {
          feed.innerHTML = `<div class="rounded-2xl border border-roseLab-100 bg-roseLab-50/40 p-5 text-center text-xs sm:text-sm text-slate-500">Hələ şərh yoxdur.</div>`;
          return;
        }
        feed.innerHTML = state.comments.map((c) => `
          <div class="rounded-2xl border border-roseLab-200/80 bg-white p-4 space-y-1.5">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex flex-wrap items-center gap-2">
                <strong class="text-xs sm:text-sm text-skyLab-950">${escapeHtml(c.author)}</strong>
                ${c.topic ? `<span class="rounded-full bg-skyLab-100 px-2.5 py-0.5 text-[11px] font-bold text-skyLab-900">${escapeHtml(c.topic)}</span>` : ''}
              </div>
              <div class="flex items-center gap-2">
                <span class="text-[11px] text-slate-400">${escapeHtml(c.time)}</span>
                <button type="button" data-remove-comment="${escapeHtml(c.id)}" class="rounded-lg bg-roseLab-500 px-2 py-0.5 text-[11px] font-bold text-white hover:bg-roseLab-600">Sil</button>
              </div>
            </div>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${escapeHtml(c.text)}</p>
          </div>
        `).join('');
      }

      function renderMediaSection() {
        const list = document.getElementById('media-items-list');
        if (!list) return;
        if (state.media.length === 0) {
          list.innerHTML = `<div class="rounded-2xl border border-skyLab-100 bg-white p-5 text-center text-xs sm:text-sm text-slate-500">Hələ media əlavə edilməyib.</div>`;
          return;
        }
        list.innerHTML = state.media.map((item) => {
          const safeUrl = sanitizeMediaUrl(item.url);
          const visualHtml =
            item.type === 'video'
              ? safeUrl
                ? `<video controls src="${escapeHtml(safeUrl)}" class="w-full max-h-96 rounded-2xl border border-skyLab-200 bg-slate-950"></video>`
                : `<div class="rounded-2xl border border-roseLab-200 bg-roseLab-50 p-4 text-xs text-rose-800">Video mənbəyi tapılmadı.</div>`
              : `<img src="${escapeHtml(safeUrl || 'https://placehold.co/800x340/fdf2f8/0c4a6e?text=Pese+Lab')}" alt="${escapeHtml(item.title)}" onerror="this.onerror=null;this.src='https://placehold.co/800x340/fdf2f8/0c4a6e?text=Pese+Lab';" class="w-full max-h-96 object-cover rounded-2xl border border-skyLab-200" />`;

          return `
            <article class="rounded-2xl border border-skyLab-200/90 bg-white p-4 sm:p-5 space-y-3">
              <div class="flex items-center justify-between gap-2">
                <h3 class="text-sm sm:text-base font-extrabold text-skyLab-950">${escapeHtml(item.title)}</h3>
                <div class="flex items-center gap-2">
                  <span class="rounded-full ${item.type === 'video' ? 'bg-roseLab-100 text-roseLab-900' : 'bg-skyLab-100 text-skyLab-950'} px-2.5 py-0.5 text-[11px] font-bold">
                    ${item.type === 'video' ? 'Video' : 'Şəkil'}
                  </span>
                  <button type="button" data-remove-media="${escapeHtml(item.id)}" class="rounded-lg bg-roseLab-500 px-2.5 py-1 text-xs font-bold text-white hover:bg-roseLab-600">Sil</button>
                </div>
              </div>
              ${visualHtml}
            </article>
          `;
        }).join('');
      }

      function openSectionEditor(section) {
        if (!state.officialEditAllowed) {
          showToast('Redaktə üçün əvvəlcə Müəllif Bölməsində (PIN: 2026) icazəni aktiv edin.');
          switchView('author');
          return;
        }
        if (section === 'mission') {
          const pillars = Array.isArray(state.mission.pillars) && state.mission.pillars.length === 3
            ? state.mission.pillars
            : DEFAULT_MISSION.pillars;
          document.getElementById('input-mission-title').value = state.mission.title || '';
          document.getElementById('input-mission-statement').value = state.mission.statement || '';
          document.getElementById('input-pillar-0').value = pillars[0]?.text || '';
          document.getElementById('input-pillar-1').value = pillars[1]?.text || '';
          document.getElementById('input-pillar-2').value = pillars[2]?.text || '';
          document.getElementById('editor-mission')?.classList.remove('hidden');
        } else if (section === 'about') {
          document.getElementById('input-about-title').value = state.about.title || '';
          document.getElementById('input-about-body').value = state.about.body || '';
          document.getElementById('editor-about')?.classList.remove('hidden');
        } else if (section === 'levels') {
          populateLevelEditor();
          document.getElementById('editor-levels')?.classList.remove('hidden');
        }
      }

      function exportBackupJson() {
        const payload = {
          portal: 'Peşə Lab',
          exportedAt: new Date().toISOString(),
          mission: state.mission,
          about: state.about,
          levels: state.levels,
          specs: state.specs,
          tgtMembers: state.tgtMembers,
          users: state.users,
          announcement: state.announcement,
          chat: state.chat,
          comments: state.comments,
          media: state.media
        };
        const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'pese-lab-backup.json';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        showToast('JSON ehtiyat nüsxəsi yükləndi.');
      }

      function importBackupJson(file) {
        if (!file) return;
        const reader = new FileReader();
        reader.onload = function (ev) {
          try {
            const data = JSON.parse(String(ev.target?.result ?? '{}'));
            if (data.mission) {
              state.mission = Object.assign({}, DEFAULT_MISSION, data.mission);
              saveJson(KEYS.MISSION, state.mission);
            }
            if (data.about) {
              state.about = Object.assign({}, DEFAULT_ABOUT, data.about);
              saveJson(KEYS.ABOUT, state.about);
            }
            if (Array.isArray(data.levels)) {
              state.levels = data.levels;
              saveJson(KEYS.LEVELS, state.levels);
            }
            if (Array.isArray(data.specs)) {
              state.specs = data.specs;
              saveJson(KEYS.SPECS, state.specs);
            }
            if (Array.isArray(data.tgtMembers)) {
              state.tgtMembers = data.tgtMembers;
              saveJson(KEYS.TGT_MEMBERS, state.tgtMembers);
            }
            if (Array.isArray(data.users)) {
              state.users = data.users;
              saveJson(KEYS.USERS, state.users);
            }
            if (typeof data.announcement === 'string') {
              state.announcement = data.announcement;
              saveJson(KEYS.ANNOUNCEMENT, state.announcement);
            }
            if (Array.isArray(data.chat)) {
              state.chat = data.chat;
              saveJson(KEYS.CHAT, state.chat);
            }
            if (Array.isArray(data.comments)) {
              state.comments = data.comments;
              saveJson(KEYS.COMMENTS, state.comments);
            }
            if (Array.isArray(data.media)) {
              state.media = data.media;
              saveJson(KEYS.MEDIA, state.media);
            }

            renderMission();
            renderAbout();
            renderLevels();
            renderSpecializations();
            renderTgtSection();
            renderAuthSection();
            renderChatSection();
            renderCommentsSection();
            renderMediaSection();
            showToast('JSON ehtiyat nüsxəsi bərpa olundu.');
          } catch (_err) {
            showToast('JSON faylı oxuna bilmədi.');
          }
        };
        reader.readAsText(file);
      }

      function bindEvents() {
        document.getElementById('hamburger-btn')?.addEventListener('click', () => setDrawerState(!state.drawerOpen));
        document.getElementById('close-drawer-btn')?.addEventListener('click', () => setDrawerState(false));
        document.getElementById('drawer-backdrop')?.addEventListener('click', () => setDrawerState(false));
        document.getElementById('open-menu-from-mission-btn')?.addEventListener('click', () => setDrawerState(true));
        document.getElementById('brand-home-btn')?.addEventListener('click', () => switchView('mission'));

        document.querySelectorAll('[data-nav-view]').forEach((btn) => {
          btn.addEventListener('click', () => switchView(btn.getAttribute('data-nav-view')));
        });

        document.querySelectorAll('[data-open-view]').forEach((btn) => {
          btn.addEventListener('click', () => switchView(btn.getAttribute('data-open-view')));
        });

        document.querySelectorAll('[data-edit-trigger]').forEach((btn) => {
          btn.addEventListener('click', () => openSectionEditor(btn.getAttribute('data-edit-trigger')));
        });

        document.querySelectorAll('[data-cancel-section]').forEach((btn) => {
          btn.addEventListener('click', () => {
            document.getElementById('editor-' + btn.getAttribute('data-cancel-section'))?.classList.add('hidden');
          });
        });

        document.querySelectorAll('[data-save-section]').forEach((btn) => {
          btn.addEventListener('click', () => {
            const sec = btn.getAttribute('data-save-section');
            if (sec === 'mission') {
              const prev = Array.isArray(state.mission.pillars) ? state.mission.pillars : DEFAULT_MISSION.pillars;
              state.mission = {
                title: document.getElementById('input-mission-title').value.trim() || DEFAULT_MISSION.title,
                statement: document.getElementById('input-mission-statement').value.trim() || DEFAULT_MISSION.statement,
                pillars: [
                  { badge: prev[0]?.badge || '01 • Gündəlik Baxım', text: document.getElementById('input-pillar-0').value.trim() || prev[0]?.text || '' },
                  { badge: prev[1]?.badge || '02 • Təhsil Pillələri', text: document.getElementById('input-pillar-1').value.trim() || prev[1]?.text || '' },
                  { badge: prev[2]?.badge || '03 • Tələbə İcması', text: document.getElementById('input-pillar-2').value.trim() || prev[2]?.text || '' }
                ]
              };
              saveJson(KEYS.MISSION, state.mission);
              renderMission();
              document.getElementById('editor-mission')?.classList.add('hidden');
              showToast('Missiya yadda saxlandı.');
            } else if (sec === 'about') {
              state.about = {
                title: document.getElementById('input-about-title').value.trim() || DEFAULT_ABOUT.title,
                body: document.getElementById('input-about-body').value.trim() || DEFAULT_ABOUT.body
              };
              saveJson(KEYS.ABOUT, state.about);
              renderAbout();
              document.getElementById('editor-about')?.classList.add('hidden');
              showToast('Haqqımda yadda saxlandı.');
            } else if (sec === 'levels') {
              const lvlId = document.getElementById('select-edit-level')?.value;
              const idx = state.levels.findIndex((l) => l.id === lvlId);
              if (idx >= 0) {
                state.levels[idx] = Object.assign({}, state.levels[idx], {
                  duration: document.getElementById('input-level-duration').value.trim() || state.levels[idx].duration,
                  admissionBase: document.getElementById('input-level-base').value.trim() || state.levels[idx].admissionBase,
                  scholarship: document.getElementById('input-level-scholarship').value.trim() || state.levels[idx].scholarship,
                  universityChance: document.getElementById('input-level-uni').value.trim() || state.levels[idx].universityChance,
                  assessment: document.getElementById('input-level-assessment').value.trim() || state.levels[idx].assessment
                });
                saveJson(KEYS.LEVELS, state.levels);
                renderLevels();
                document.getElementById('editor-levels')?.classList.add('hidden');
                showToast(`${state.levels[idx].name} yeniləndi.`);
              }
            }
          });
        });

        document.getElementById('select-edit-level')?.addEventListener('change', populateLevelEditor);

        // Specializations
        document.getElementById('spec-search-input')?.addEventListener('input', (e) => {
          state.searchQuery = e.target.value || '';
          renderSpecializations();
        });

        document.getElementById('spec-domain-pills')?.addEventListener('click', (e) => {
          const pill = e.target.closest('[data-domain-pill]');
          if (!pill) return;
          state.activeDomain = pill.getAttribute('data-domain-pill') || 'ALL';
          renderSpecializations();
        });

        document.getElementById('dynamic-spec-preview')?.addEventListener('click', (e) => {
          const pinBtn = e.target.closest('#pin-dynamic-spec-btn');
          if (!pinBtn) return;
          const rawName = pinBtn.getAttribute('data-pin-name') || state.searchQuery;
          if (!state.specs.some((s) => normalizeText(s.name) === normalizeText(rawName))) {
            state.specs.unshift(buildDynamicSpecCard(rawName));
            saveJson(KEYS.SPECS, state.specs);
            state.activeDomain = 'ALL';
            state.searchQuery = '';
            document.getElementById('spec-search-input').value = '';
            renderSpecializations();
            showToast(`${titleCaseAz(rawName)} siyahıya bərkidildi.`);
          }
        });

        document.getElementById('toggle-add-spec-btn')?.addEventListener('click', () => {
          document.getElementById('add-spec-form')?.classList.toggle('hidden');
        });
        document.getElementById('cancel-add-spec-btn')?.addEventListener('click', () => {
          document.getElementById('add-spec-form')?.classList.add('hidden');
        });

        document.getElementById('add-spec-form')?.addEventListener('submit', (e) => {
          e.preventDefault();
          const name = document.getElementById('new-spec-name').value.trim();
          const domain = document.getElementById('new-spec-domain').value;
          const level = document.getElementById('new-spec-level').value.trim() || 'Texniki peşə təhsili';
          const duration = document.getElementById('new-spec-duration').value.trim() || '2 – 3 il';
          const dailyCare = document.getElementById('new-spec-daily').value.trim();
          const toolCare = document.getElementById('new-spec-tool').value.trim();
          const safety = document.getElementById('new-spec-safety').value.trim();
          if (!name || !dailyCare || !toolCare || !safety) {
            showToast('İxtisas adı və bütün baxım qaydalarını doldurun.');
            return;
          }
          state.specs.unshift({ id: 'sp-' + Date.now(), name: titleCaseAz(name), domain, level, duration, dailyCare, toolCare, safety });
          saveJson(KEYS.SPECS, state.specs);
          renderSpecializations();
          e.target.reset();
          e.target.classList.add('hidden');
          showToast('Yeni ixtisas əlavə edildi.');
        });

        // TGT
        document.getElementById('tgt-member-form')?.addEventListener('submit', (e) => {
          e.preventDefault();
          const ad = document.getElementById('tgt-f-ad').value.trim();
          const soyad = document.getElementById('tgt-f-soyad').value.trim();
          const atadi = document.getElementById('tgt-f-atadi').value.trim();
          const nomre = document.getElementById('tgt-f-nomre').value.trim();
          const ixtisas = document.getElementById('tgt-f-ixtisas').value.trim();
          const il = document.getElementById('tgt-f-il').value.trim();
          const seviyye = document.getElementById('tgt-f-seviyye').value;
          const odenis = document.getElementById('tgt-f-odenis').value;
          const dil = document.getElementById('tgt-f-dil').value;
          if (!ad || !soyad || !atadi || !nomre || !ixtisas || !il) {
            showToast('Bütün məcburi TGT sahələrini doldurun.');
            return;
          }
          state.tgtMembers.unshift({
            id: 'tgt-' + Date.now(),
            ad: titleCaseAz(ad),
            soyad: titleCaseAz(soyad),
            atadi: titleCaseAz(atadi),
            nomre,
            ixtisas: titleCaseAz(ixtisas),
            il,
            seviyye,
            odenis,
            dil
          });
          saveJson(KEYS.TGT_MEMBERS, state.tgtMembers);
          renderTgtSection();
          e.target.reset();
          showToast('TGT üzvü əlavə edildi.');
        });

        document.getElementById('tgt-members-roster')?.addEventListener('click', (e) => {
          const btn = e.target.closest('[data-remove-tgt]');
          if (!btn) return;
          state.tgtMembers = state.tgtMembers.filter((m) => m.id !== btn.getAttribute('data-remove-tgt'));
          saveJson(KEYS.TGT_MEMBERS, state.tgtMembers);
          renderTgtSection();
          showToast('TGT üzvü silindi.');
        });

        // Auth (Ad Soyad, Nömrə, FİN, Seriya nömrəsi)
        document.getElementById('register-account-form')?.addEventListener('submit', (e) => {
          e.preventDefault();
          const fullName = document.getElementById('reg-adsoyad').value.trim();
          const phone = document.getElementById('reg-nomre').value.trim();
          const fin = normalizeCode(document.getElementById('reg-fin').value);
          const serial = normalizeCode(document.getElementById('reg-seriya').value);
          if (!fullName || !phone || !fin || !serial) {
            showToast('Ad Soyad, Nömrə, FİN və Seriya nömrəsini daxil edin.');
            return;
          }
          const record = { fullName: titleCaseAz(fullName), phone, fin, serial };
          const idx = state.users.findIndex((u) => normalizeCode(u.fin) === fin && normalizeCode(u.serial) === serial);
          if (idx >= 0) state.users[idx] = record;
          else state.users.unshift(record);
          state.session = record;
          saveJson(KEYS.USERS, state.users);
          saveJson(KEYS.SESSION, state.session);
          renderAuthSection();
          e.target.reset();
          showToast(`Qeydiyyat tamamlandı: ${record.fullName}`);
        });

        document.getElementById('login-account-form')?.addEventListener('submit', (e) => {
          e.preventDefault();
          const fullName = document.getElementById('login-adsoyad').value.trim();
          const phone = document.getElementById('login-nomre').value.trim();
          const fin = normalizeCode(document.getElementById('login-fin').value);
          const serial = normalizeCode(document.getElementById('login-seriya').value);
          if (!fullName || !phone || !fin || !serial) {
            showToast('Giriş üçün bütün sahələri doldurun.');
            return;
          }
          const found = state.users.find(
            (u) =>
              normalizeText(u.fullName) === normalizeText(fullName) &&
              normalizePhone(u.phone) === normalizePhone(phone) &&
              normalizeCode(u.fin) === fin &&
              normalizeCode(u.serial) === serial
          );
          if (found) {
            state.session = found;
            saveJson(KEYS.SESSION, state.session);
            renderAuthSection();
            e.target.reset();
            showToast(`Xoş gəldiniz, ${found.fullName}!`);
          } else {
            showToast('Məlumatlar uyğun gəlmədi. Qeydiyyatdan keçin.');
          }
        });

        document.getElementById('auth-session-banner')?.addEventListener('click', (e) => {
          if (e.target.closest('#sign-out-btn')) {
            state.session = null;
            saveJson(KEYS.SESSION, null);
            renderAuthSection();
            showToast('Çıxış edildi.');
          }
        });

        // Author (PIN 2026 + edit permission + announcement + backup export/import)
        document.getElementById('author-unlock-btn')?.addEventListener('click', () => {
          const pin = String(document.getElementById('author-pin-input')?.value ?? '').trim();
          if (pin === AUTHOR_PIN) {
            state.authorUnlocked = true;
            document.getElementById('author-pin-input').value = '';
            renderAuthorSection();
            showToast('Müəllif bölməsi açıldı.');
          } else {
            showToast('PIN kod yanlışdır (2026).');
          }
        });

        document.getElementById('author-lock-btn')?.addEventListener('click', () => {
          state.authorUnlocked = false;
          document.getElementById('editor-mission')?.classList.add('hidden');
          document.getElementById('editor-about')?.classList.add('hidden');
          document.getElementById('editor-levels')?.classList.add('hidden');
          renderAuthorSection();
          showToast('Müəllif bölməsi kilidləndi.');
        });

        document.getElementById('toggle-official-edit-btn')?.addEventListener('click', () => {
          state.officialEditAllowed = !state.officialEditAllowed;
          saveJson(KEYS.OFFICIAL_EDIT_ALLOWED, state.officialEditAllowed);
          if (!state.officialEditAllowed) {
            document.getElementById('editor-mission')?.classList.add('hidden');
            document.getElementById('editor-about')?.classList.add('hidden');
            document.getElementById('editor-levels')?.classList.add('hidden');
          }
          renderAuthorSection();
          showToast(state.officialEditAllowed ? 'Redaktə icazəsi verildi.' : 'Redaktə icazəsi bağlandı.');
        });

        document.getElementById('author-announcement-form')?.addEventListener('submit', (e) => {
          e.preventDefault();
          const inp = document.getElementById('author-announcement-input');
          state.announcement = inp.value.trim();
          saveJson(KEYS.ANNOUNCEMENT, state.announcement);
          renderChatSection();
          inp.value = '';
          showToast(state.announcement ? 'Bərkidilmiş elan dərc edildi.' : 'Elan silindi.');
        });

        document.getElementById('export-backup-btn')?.addEventListener('click', exportBackupJson);
        document.getElementById('import-backup-file')?.addEventListener('change', (e) => {
          const file = e.target.files?.[0];
          importBackupJson(file);
          e.target.value = '';
        });

        document.getElementById('author-clear-chat-btn')?.addEventListener('click', () => {
          state.chat = [];
          saveJson(KEYS.CHAT, state.chat);
          renderChatSection();
          showToast('Çat təmizləndi.');
        });

        // Chat
        document.getElementById('chat-send-form')?.addEventListener('submit', (e) => {
          e.preventDefault();
          const senderInp = document.getElementById('chat-sender-field');
          const textInp = document.getElementById('chat-text-field');
          const sender = senderInp.value.trim() || (state.session ? state.session.fullName : 'İstifadəçi');
          const text = textInp.value.trim();
          if (!text) {
            showToast('Mesaj yazın.');
            return;
          }
          state.chat.push({ id: 'ch-' + Date.now(), sender, text, time: nowShort() });
          saveJson(KEYS.CHAT, state.chat);
          renderChatSection();
          textInp.value = '';
          textInp.focus();
        });

        // Comments
        document.getElementById('comment-post-form')?.addEventListener('submit', (e) => {
          e.preventDefault();
          const authorInp = document.getElementById('comment-author-field');
          const topicInp = document.getElementById('comment-topic-field');
          const bodyInp = document.getElementById('comment-body-field');
          const author = authorInp.value.trim() || (state.session ? state.session.fullName : '');
          const topic = topicInp.value.trim();
          const text = bodyInp.value.trim();
          if (!author || !text) {
            showToast('Ad Soyad və şərh mətnini daxil edin.');
            return;
          }
          state.comments.unshift({ id: 'cm-' + Date.now(), author, topic, text, time: nowShort() });
          saveJson(KEYS.COMMENTS, state.comments);
          renderCommentsSection();
          bodyInp.value = '';
          showToast('Şərh əlavə olundu.');
        });

        document.getElementById('comments-feed')?.addEventListener('click', (e) => {
          const btn = e.target.closest('[data-remove-comment]');
          if (!btn) return;
          state.comments = state.comments.filter((c) => c.id !== btn.getAttribute('data-remove-comment'));
          saveJson(KEYS.COMMENTS, state.comments);
          renderCommentsSection();
       
