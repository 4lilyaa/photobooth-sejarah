
# photobooth-sejarah
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Photobooth Sejarah &amp; BPK RI — Studio AI</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Courier+Prime:ital,wght@0,400;0,700;1,400&family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <!-- QRCode.js Library -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

  <!-- MediaPipe Face Detection (CDN) -->
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/face_detection/face_detection.js" crossorigin="anonymous"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            parchment: '#F4EFE6',
            parchmentDark: '#E6DEC8',
            mahogany: '#3E2723',
            mahoganyLight: '#5D4037',
            maroon: '#6D2932',
            maroonDark: '#4E1B22',
            gold: '#C5A059',
            goldLight: '#DFC180',
            ink: '#1C1917',
          },
          fontFamily: {
            serif: ['"Playfair Display"', 'Georgia', 'serif'],
            mono: ['"Courier Prime"', 'monospace'],
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
          },
        },
      },
    };
  </script>

  <style>
    .film-grain {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      pointer-events: none;
      z-index: 40;
      opacity: 0.04;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
    }

    @keyframes flashBoom {
      0% { opacity: 1; }
      100% { opacity: 0; }
    }
    .animate-flash {
      animation: flashBoom 0.65s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    .museum-shadow {
      box-shadow: 0 18px 40px -12px rgba(62, 39, 35, 0.22), 0 4px 12px -2px rgba(62, 39, 35, 0.12);
    }

    .double-border-gold {
      border: 2px solid #C5A059;
      outline: 1px solid rgba(197, 160, 89, 0.45);
      outline-offset: -6px;
    }
  </style>
</head>
<body class="bg-parchment text-mahogany font-sans antialiased min-h-screen flex flex-col selection:bg-maroon selection:text-parchment overflow-x-hidden">

  <!-- Film Grain -->
  <div class="film-grain"></div>

  <!-- Flash Kamera -->
  <div id="flashOverlay" class="fixed inset-0 bg-white pointer-events-none z-50 opacity-0"></div>

  <!-- HEADER -->
  <header class="bg-mahogany text-parchment border-b-4 border-gold sticky top-0 z-30 shadow-md">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between gap-2">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-maroon border border-gold flex items-center justify-center text-gold shadow-inner shrink-0">
          <i data-lucide="landmark" class="w-5 h-5 sm:w-6 sm:h-6"></i>
        </div>
        <div>
          <span class="block font-mono text-[10px] sm:text-xs uppercase tracking-[0.2em] text-goldLight">Arsip &amp; Edukasi Sejarah</span>
          <h1 class="font-serif font-bold text-base sm:text-xl tracking-tight text-parchment leading-tight">
            Photobooth Sejarah &amp; BPK RI
          </h1>
        </div>
      </div>

      <!-- Stepper 5 Langkah -->
      <nav aria-label="Tahapan Photobooth" class="flex items-center gap-1 sm:gap-1.5 bg-ink/45 px-2.5 sm:px-3.5 py-1.5 rounded-full border border-gold/30 font-mono text-[10px] sm:text-xs overflow-x-auto">
        <span id="badge-home" class="px-2 py-0.5 rounded-full bg-gold text-mahogany font-bold whitespace-nowrap">1. Data</span>
        <span class="text-gold/50">›</span>
        <span id="badge-quiz" class="px-2 py-0.5 rounded-full text-parchment/60 whitespace-nowrap">2. Kuis</span>
        <span class="text-gold/50">›</span>
        <span id="badge-customize" class="px-2 py-0.5 rounded-full text-parchment/60 whitespace-nowrap">3. Gaya</span>
        <span class="text-gold/50">›</span>
        <span id="badge-camera" class="px-2 py-0.5 rounded-full text-parchment/60 whitespace-nowrap">4. Foto</span>
        <span class="text-gold/50">›</span>
        <span id="badge-result" class="px-2 py-0.5 rounded-full text-parchment/60 whitespace-nowrap">5. Hasil</span>
      </nav>
    </div>
  </header>

  <!-- KONTEN UTAMA -->
  <main class="flex-1 max-w-4xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-10 relative z-10">

    <!-- STEP 1: REGISTRASI -->
    <section id="step-home" class="step-section bg-parchmentDark/60 border-2 border-mahogany/20 rounded-3xl p-6 sm:p-10 museum-shadow double-border-gold">
      <div class="text-center max-w-2xl mx-auto mb-8">
        <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-maroon/10 border border-maroon/25 text-maroon font-mono text-xs font-bold uppercase tracking-wider mb-3">
          <i data-lucide="camera" class="w-3.5 h-3.5"></i>
          <span>Deteksi Wajah AI • 1 – 6 Orang Sekaligus</span>
        </div>
        <h2 class="font-serif font-extrabold text-3xl sm:text-5xl text-maroon leading-tight mb-3">
          Menjelajah Waktu Bersama Sejarah Bangsa
        </h2>
        <p class="text-sm sm:text-base text-mahogany/85 leading-relaxed">
          Jawab <strong>5 soal kuis sejarah &amp; BPK RI</strong> dengan benar untuk membuka akses kamera AI dengan kostum &amp; aksesoris otomatis yang mengikuti wajah Anda!
        </p>
      </div>

      <form id="registrationForm" novalidate class="max-w-lg mx-auto bg-parchment border border-mahogany/20 rounded-2xl p-5 sm:p-7 shadow-sm space-y-6">
        <div>
          <label for="visitorNameInput" class="block font-mono text-xs font-bold uppercase tracking-wider text-mahogany mb-2">
            Nama Lengkap Pengunjung / Perwakilan Grup <span class="text-maroon">*</span>
          </label>
          <div class="relative">
            <span class="absolute inset-y-0 left-3.5 flex items-center text-mahogany/50">
              <i data-lucide="user" class="w-5 h-5"></i>
            </span>
            <input
              type="text"
              id="visitorNameInput"
              required
              placeholder="Contoh: Budi Santoso / Siti Aminah"
              maxlength="45"
              class="w-full pl-11 pr-4 py-3.5 rounded-xl bg-white/85 border-2 border-mahogany/25 focus:border-maroon focus:outline-none font-sans text-base font-medium text-ink placeholder:text-mahogany/40 transition"
            />
          </div>
        </div>

        <div>
          <label class="block font-mono text-xs font-bold uppercase tracking-wider text-mahogany mb-2">
            Pilih Gender <span class="text-maroon">*</span>
          </label>
          <div class="grid grid-cols-2 gap-3 sm:gap-4">
            <button
              type="button"
              data-gender="Laki-laki"
              class="gender-card flex flex-col items-center justify-center gap-2 p-4 sm:p-5 rounded-2xl border-2 border-mahogany/20 bg-white/75 hover:border-maroon/60 transition cursor-pointer active:scale-[0.98]"
            >
              <div class="w-12 h-12 rounded-full bg-mahogany/10 text-mahogany flex items-center justify-center">
                <i data-lucide="user-check" class="w-6 h-6"></i>
              </div>
              <span class="font-serif font-bold text-lg">Laki-laki</span>
              <span class="font-mono text-[11px] text-mahogany/70 text-center">Pejabat, Kolonial, Pegawai BPK</span>
            </button>

            <button
              type="button"
              data-gender="Perempuan"
              class="gender-card flex flex-col items-center justify-center gap-2 p-4 sm:p-5 rounded-2xl border-2 border-mahogany/20 bg-white/75 hover:border-maroon/60 transition cursor-pointer active:scale-[0.98]"
            >
              <div class="w-12 h-12 rounded-full bg-maroon/10 text-maroon flex items-center justify-center">
                <i data-lucide="user-check" class="w-6 h-6"></i>
              </div>
              <span class="font-serif font-bold text-lg">Perempuan</span>
              <span class="font-mono text-[11px] text-mahogany/70 text-center">Pejabat, Kebaya, Pegawai BPK</span>
            </button>
          </div>
        </div>

        <div class="pt-2">
          <button
            type="submit"
            id="btnStartQuiz"
            disabled
            class="w-full py-4 px-6 rounded-2xl bg-maroon text-parchment font-mono font-bold text-base sm:text-lg tracking-wide shadow-lg flex items-center justify-center gap-3 disabled:opacity-40 disabled:cursor-not-allowed hover:bg-maroonDark active:scale-[0.99] transition"
          >
            <span>Mulai Kuis Sejarah</span>
            <i data-lucide="arrow-right" class="w-5 h-5"></i>
          </button>
          <p id="step1Hint" class="text-center font-mono text-xs text-mahogany/65 mt-2.5">
            Isi nama lengkap dan pilih gender terlebih dahulu.
          </p>
        </div>
      </form>
    </section>

    <!-- STEP 2: KUIS -->
    <section id="step-quiz" class="step-section hidden bg-parchmentDark/60 border-2 border-mahogany/20 rounded-3xl p-6 sm:p-9 museum-shadow">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-5 border-b border-mahogany/15">
        <div>
          <span class="font-mono text-xs font-bold uppercase tracking-widest text-maroon">Tahap 2 • Uji Wawasan Kebangsaan</span>
          <h2 class="font-serif font-bold text-2xl sm:text-3xl text-mahogany">
            Kuis Sejarah &amp; BPK RI
          </h2>
        </div>
        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-xl bg-mahogany text-gold font-mono text-xs font-bold self-start sm:self-auto">
          <i data-lucide="award" class="w-4 h-4"></i>
          <span>Syarat Lulus: 5 / 5 Benar</span>
        </div>
      </div>

      <p class="mt-4 text-sm text-mahogany/85">
        Halo <strong id="quizVisitorName" class="text-maroon">Pengunjung</strong>! Jawab kelima soal di bawah ini dengan benar untuk membuka bilik foto.
      </p>

      <div id="quizQuestionsContainer" class="mt-6 space-y-5"></div>
      <div id="quizResultBanner" class="hidden mt-6 p-5 rounded-2xl border-2"></div>

      <div class="mt-7 flex flex-col sm:flex-row items-center justify-between gap-3 pt-5 border-t border-mahogany/15">
        <button
          type="button"
          id="btnBackToHome"
          class="w-full sm:w-auto px-5 py-3 rounded-xl border border-mahogany/30 hover:bg-mahogany/5 font-mono text-xs sm:text-sm font-bold flex items-center justify-center gap-2 transition"
        >
          <i data-lucide="arrow-left" class="w-4 h-4"></i>
          <span>Ubah Data Diri</span>
        </button>

        <div class="w-full sm:w-auto flex flex-col sm:flex-row gap-3">
          <button
            type="button"
            id="btnRetryQuiz"
            class="hidden w-full sm:w-auto px-6 py-3.5 rounded-xl bg-mahogany hover:bg-ink text-gold font-mono text-sm font-bold flex items-center justify-center gap-2 shadow-md transition"
          >
            <i data-lucide="rotate-ccw" class="w-4 h-4"></i>
            <span>Ulangi Kuis</span>
          </button>

          <button
            type="button"
            id="btnSubmitQuiz"
            class="w-full sm:w-auto px-7 py-3.5 rounded-xl bg-maroon hover:bg-maroonDark text-parchment font-mono text-sm font-bold flex items-center justify-center gap-2 shadow-lg transition"
          >
            <i data-lucide="check-circle-2" class="w-4 h-4"></i>
            <span>Periksa Jawaban</span>
          </button>

          <button
            type="button"
            id="btnProceedToCustomize"
            class="hidden w-full sm:w-auto px-7 py-3.5 rounded-xl bg-emerald-800 hover:bg-emerald-900 text-white font-mono text-sm font-bold flex items-center justify-center gap-2 shadow-lg transition"
          >
            <span>Lanjut Pilih Kostum &amp; Foto</span>
            <i data-lucide="arrow-right" class="w-4 h-4"></i>
          </button>
        </div>
      </div>
    </section>

    <!-- STEP 3: KOSTUM, AKSESORIS & FILTER -->
    <section id="step-customize" class="step-section hidden bg-parchmentDark/60 border-2 border-mahogany/20 rounded-3xl p-6 sm:p-9 museum-shadow">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-5 border-b border-mahogany/15">
        <div>
          <span class="font-mono text-xs font-bold uppercase tracking-widest text-maroon">Tahap 3 • Persiapan Penampilan</span>
          <h2 class="font-serif font-bold text-2xl sm:text-3xl text-mahogany">
            Pilih Kostum, Aksesoris &amp; Filter
          </h2>
        </div>
        <span id="wardrobeGenderBadge" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full bg-maroon text-parchment font-mono text-xs font-bold self-start sm:self-auto">
          <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
          <span>Mode: Laki-laki</span>
        </span>
      </div>

      <div class="mt-6 space-y-7">
        <div>
          <label class="block font-mono text-xs font-bold uppercase tracking-wider text-mahogany mb-3">
            1. Pilih Busana Bersejarah (Overlay AI Otomatis) <span class="text-maroon">*</span>
          </label>
          <div id="outfitOptionsGrid" class="grid grid-cols-1 sm:grid-cols-3 gap-3.5"></div>
        </div>

        <div>
          <label class="block font-mono text-xs font-bold uppercase tracking-wider text-mahogany mb-3">
            2. Pilih Aksesoris Pelengkap (Mengikuti Posisi Wajah) <span class="text-maroon">*</span>
          </label>
          <div id="accessoryOptionsGrid" class="grid grid-cols-1 sm:grid-cols-3 gap-3.5"></div>
        </div>

        <div>
          <label class="block font-mono text-xs font-bold uppercase tracking-wider text-mahogany mb-3">
            3. Pilih Nuansa Filter Fotografi <span class="text-maroon">*</span>
          </label>
          <div id="filterOptionsGrid" class="grid grid-cols-1 sm:grid-cols-3 gap-3.5">
            <button type="button" data-filter="Sepia Klasik" class="filter-btn p-4 rounded-2xl border-2 border-mahogany/20 bg-white/80 text-left hover:border-maroon transition">
              <div class="flex items-center justify-between mb-2">
                <span class="w-8 h-8 rounded-lg bg-[#795548] text-parchment flex items-center justify-center font-mono text-xs font-bold">SEP</span>
                <i data-lucide="check" class="w-4 h-4 text-maroon opacity-0 check-icon"></i>
              </div>
              <div class="font-serif font-bold text-base">Sepia Klasik</div>
              <p class="font-mono text-xs text-mahogany/70 mt-0.5">Nuansa cokelat hangat khas arsip lama.</p>
            </button>

            <button type="button" data-filter="Hitam Putih (BW)" class="filter-btn p-4 rounded-2xl border-2 border-mahogany/20 bg-white/80 text-left hover:border-maroon transition">
              <div class="flex items-center justify-between mb-2">
                <span class="w-8 h-8 rounded-lg bg-zinc-800 text-white flex items-center justify-center font-mono text-xs font-bold">B&amp;W</span>
                <i data-lucide="check" class="w-4 h-4 text-maroon opacity-0 check-icon"></i>
              </div>
              <div class="font-serif font-bold text-base">Hitam Putih (BW)</div>
              <p class="font-mono text-xs text-mahogany/70 mt-0.5">Monokrom kontras tinggi ala plat foto klasik.</p>
            </button>

            <button type="button" data-filter="Vintage Warna Pudar" class="filter-btn p-4 rounded-2xl border-2 border-mahogany/20 bg-white/80 text-left hover:border-maroon transition">
              <div class="flex items-center justify-between mb-2">
                <span class="w-8 h-8 rounded-lg bg-[#C5A059] text-mahogany flex items-center justify-center font-mono text-xs font-bold">VTG</span>
                <i data-lucide="check" class="w-4 h-4 text-maroon opacity-0 check-icon"></i>
              </div>
              <div class="font-serif font-bold text-base">Vintage Warna Pudar</div>
              <p class="font-mono text-xs text-mahogany/70 mt-0.5">Warna film analog lembut dengan nuansa hangat.</p>
            </button>
          </div>
        </div>

        <div>
          <label class="block font-mono text-xs font-bold uppercase tracking-wider text-mahogany mb-3">
            4. Perkiraan Jumlah Orang dalam Foto (1–6 Orang)
          </label>
          <div id="groupCountGrid" class="grid grid-cols-6 gap-2 sm:gap-3">
            <button type="button" data-count="1" class="count-btn p-3 rounded-xl border-2 border-maroon bg-maroon text-parchment font-mono font-bold text-sm text-center transition">1</button>
            <button type="button" data-count="2" class="count-btn p-3 rounded-xl border-2 border-mahogany/20 bg-white/80 font-mono font-bold text-sm text-center hover:border-maroon transition">2</button>
            <button type="button" data-count="3" class="count-btn p-3 rounded-xl border-2 border-mahogany/20 bg-white/80 font-mono font-bold text-sm text-center hover:border-maroon transition">3</button>
            <button type="button" data-count="4" class="count-btn p-3 rounded-xl border-2 border-mahogany/20 bg-white/80 font-mono font-bold text-sm text-center hover:border-maroon transition">4</button>
            <button type="button" data-count="5" class="count-btn p-3 rounded-xl border-2 border-mahogany/20 bg-white/80 font-mono font-bold text-sm text-center hover:border-maroon transition">5</button>
            <button type="button" data-count="6" class="count-btn p-3 rounded-xl border-2 border-mahogany/20 bg-white/80 font-mono font-bold text-sm text-center hover:border-maroon transition">6</button>
          </div>
          <p class="font-mono text-[11px] text-mahogany/70 mt-1.5">
            AI akan otomatis mendeteksi hingga 6 wajah di kamera dan memasangkan kostum + aksesoris pada masing-masing orang.
          </p>
        </div>
      </div>

      <div class="mt-8 flex flex-col sm:flex-row items-center justify-between gap-3 pt-5 border-t border-mahogany/15">
        <button
          type="button"
          id="btnBackToQuiz"
          class="w-full sm:w-auto px-5 py-3 rounded-xl border border-mahogany/30 hover:bg-mahogany/5 font-mono text-xs sm:text-sm font-bold flex items-center justify-center gap-2 transition"
        >
          <i data-lucide="arrow-left" class="w-4 h-4"></i>
          <span>Kembali ke Kuis</span>
        </button>

        <button
          type="button"
          id="btnOpenCamera"
          class="w-full sm:w-auto px-7 py-3.5 rounded-xl bg-maroon hover:bg-maroonDark text-parchment font-mono text-sm font-bold flex items-center justify-center gap-2 shadow-lg transition"
        >
          <i data-lucide="camera" class="w-4 h-4"></i>
          <span>Buka Kamera AI</span>
        </button>
      </div>
    </section>

    <!-- STEP 4: KAMERA + LIVE AR OVERLAY -->
    <section id="step-camera" class="step-section hidden bg-parchmentDark/60 border-2 border-mahogany/20 rounded-3xl p-6 sm:p-9 museum-shadow">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-4 border-b border-mahogany/15">
        <div>
          <span class="font-mono text-xs font-bold uppercase tracking-widest text-maroon">Tahap 4 • Bilik Kamera &amp; Pelacakan Wajah AI</span>
          <h2