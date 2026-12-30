index.html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Petualangan Matematika SD — Ekspedisi Diamond</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        display: ['Fredoka', 'Comic Sans MS', 'system-ui', 'sans-serif'],
                        sans: ['Plus Jakarta Sans', 'system-ui', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <style>
        *, *::before, *::after {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
            touch-action: manipulation;
            background: #e0f2fe;
            color: #0f172a;
        }
        .bg-tropical {
            background:
                radial-gradient(circle at 12% 15%, rgba(254, 240, 138, 0.55) 0%, transparent 40%),
                radial-gradient(circle at 88% 12%, rgba(125, 211, 252, 0.55) 0%, transparent 38%),
                radial-gradient(circle at 85% 85%, rgba(110, 231, 183, 0.45) 0%, transparent 42%),
                linear-gradient(180deg, #bae6fd 0%, #e0f2fe 45%, #dcfce7 100%);
        }
        .btn-3d {
            transition: transform 0.08s ease, filter 0.12s ease;
            cursor: pointer;
            touch-action: manipulation;
        }
        .btn-3d:active {
            transform: translateY(4px) scale(0.98);
        }
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-7px); }
        }
        .anim-float { animation: floatSlow 2.6s ease-in-out infinite; }

        @keyframes pulseDiamond {
            0%, 100% { transform: scale(1) rotate(0deg); }
            50% { transform: scale(1.16) rotate(6deg); }
        }
        .anim-diamond { animation: pulseDiamond 1.4s ease-in-out infinite; }

        @keyframes popIn {
            0% { transform: scale(0.8); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }
        .anim-pop { animation: popIn 0.28s cubic-bezier(0.34, 1.56, 0.64, 1); }

        @keyframes shakeWrong {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-8px); }
            40%, 80% { transform: translateX(8px); }
        }
        .anim-shake { animation: shakeWrong 0.35s ease-in-out; }

        #confettiCanvas {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 80;
        }

        /* Print styles untuk Sertifikat Digital */
        @media print {
            body * { visibility: hidden; }
            #certificateCard, #certificateCard * { visibility: visible; }
            #certificateCard {
                position: fixed;
                left: 0;
                top: 0;
                width: 100%;
                margin: 0;
                box-shadow: none !important;
                border-width: 8px !important;
            }
            .no-print { display: none !important; }
        }
    </style>
</head>
<body class="bg-tropical min-h-screen w-full overflow-x-hidden">
    <canvas id="confettiCanvas"></canvas>

    <!-- ==================== SCREEN 1: BERANDA / REGISTRASI PETUALANG ==================== -->
    <section id="screenHome" class="min-h-screen w-full flex flex-col justify-between p-4 sm:p-6 md:p-8">
        <!-- Top Bar -->
        <header class="w-full max-w-5xl mx-auto flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
                <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-sky-500 to-indigo-600 border-b-4 border-indigo-800 shadow-lg flex items-center justify-center text-3xl anim-float">
                    💎
                </div>
                <div>
                    <h1 class="font-display font-bold text-xl sm:text-3xl text-slate-900 leading-tight">
                        Petualangan Matematika SD
                    </h1>
                    <p class="text-xs sm:text-sm font-extrabold text-sky-800">
                        Ekspedisi Diamond • Kurikulum Merdeka (Fase A–C)
                    </p>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <button type="button" id="btnSoundHome" class="btn-3d px-3.5 py-2 rounded-2xl bg-white border-2 border-slate-200 border-b-4 font-bold text-sm flex items-center gap-1.5 shadow-sm">
                    <span class="sound-icon text-lg">🔊</span>
                    <span class="sound-text hidden sm:inline">Suara ON</span>
                </button>
                <button type="button" id="btnFullHome" class="btn-3d px-3.5 py-2 rounded-2xl bg-slate-800 text-white border-b-4 border-slate-950 font-bold text-sm flex items-center gap-1.5 shadow-sm">
                    <span>⛶</span>
                    <span class="hidden sm:inline">Layar Penuh</span>
                </button>
            </div>
        </header>

        <!-- Main Card Registrasi -->
        <main class="w-full max-w-4xl mx-auto bg-white/95 backdrop-blur-md rounded-3xl shadow-2xl border-4 border-white p-5 sm:p-8 my-6 flex flex-col gap-6">
            <div class="text-center">
                <span class="inline-block px-4 py-1 rounded-full bg-amber-100 text-amber-800 font-extrabold text-xs sm:text-sm border border-amber-300 mb-2">
                    ✨ Mode Petualangan Pemain Tunggal • Level 1 – 10
                </span>
                <h2 class="font-display font-bold text-2xl sm:text-4xl text-slate-900">
                    Siap Berburu Diamond Matematika?
                </h2>
                <p class="text-sm sm:text-base font-bold text-indigo-700 mt-1">
                    Dibuat oleh: Zulfian Yusmana, M.Pd
                </p>
            </div>

            <!-- 1. Input Nama Petualang -->
            <div>
                <label for="inputName" class="block font-display font-bold text-lg text-slate-800 mb-2">
                    1. Tulis Nama Petualangmu
                </label>
                <input id="inputName" type="text" maxlength="20" placeholder="Contoh: Budi, Siti, atau Andi..."
                    class="w-full px-4 py-3.5 rounded-2xl border-4 border-sky-200 focus:border-sky-500 focus:outline-none text-lg sm:text-xl font-bold text-slate-900 bg-sky-50/50 shadow-inner" />
                <p id="nameError" class="hidden text-rose-600 text-sm font-extrabold mt-1.5">
                    ⚠️ Yuk, isi nama petualangmu dulu sebelum berangkat!
                </p>
            </div>

            <!-- 2. Pilih Avatar -->
            <div>
                <div class="font-display font-bold text-lg text-slate-800 mb-2">
                    2. Pilih Avatar Petualang
                </div>
                <div id="avatarGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-3"></div>
            </div>

            <!-- 3. Pilih Fase -->
            <div>
                <div class="font-display font-bold text-lg text-slate-800 mb-2">
                    3. Pilih Fase Belajar
                </div>
                <div id="faseGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-3"></div>
            </div>

            <!-- Tombol Mulai & Reset -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-3 pt-2">
                <button type="button" id="btnStartAdventure" class="btn-3d w-full sm:w-auto px-10 py-4 rounded-2xl bg-gradient-to-r from-sky-500 via-blue-600 to-indigo-600 text-white font-display font-bold text-xl sm:text-2xl shadow-xl border-b-8 border-indigo-900 hover:brightness-110">
                    🚀 Mulai Petualangan!
                </button>
                <button type="button" id="btnResetProgress" class="btn-3d w-full sm:w-auto px-5 py-4 rounded-2xl bg-rose-100 text-rose-700 border-2 border-rose-200 border-b-4 font-bold text-sm sm:text-base hover:bg-rose-200">
                    🗑️ Reset Progres
                </button>
            </div>
        </main>

        <!-- Footer Kredit -->
        <footer class="w-full max-w-5xl mx-auto text-center text-xs sm:text-sm font-extrabold text-slate-700">
            Petualangan Matematika SD — Ekspedisi Diamond &nbsp;|&nbsp;
            <span class="text-indigo-700">Dibuat oleh: Zulfian Yusmana, M.Pd</span>
        </footer>
    </section>

    <!-- ==================== SCREEN 2: PETA PETUALANGAN (LEVEL 1–10) ==================== -->
    <section id="screenMap" class="hidden min-h-screen w-full flex flex-col p-3 sm:p-5">
        <!-- Header Profil Petualang -->
        <header class="w-full max-w-6xl mx-auto bg-white/95 backdrop-blur-md rounded-3xl shadow-lg border-4 border-white px-4 py-3 flex flex-wrap items-center justify-between gap-3 sticky top-2 z-20">
            <div class="flex items-center gap-3 min-w-0">
                <div id="mapAvatar" class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-sky-100 border-2 border-sky-300 flex items-center justify-center text-3xl shrink-0"></div>
                <div class="min-w-0">
                    <div id="mapPlayerName" class="font-display font-bold text-lg sm:text-2xl text-slate-900 truncate">Petualang</div>
                    <div class="flex flex-wrap items-center gap-1.5 text-xs font-extrabold">
                        <span id="mapFaseBadge" class="px-2 py-0.5 rounded-full bg-indigo-100 text-indigo-800">Fase A</span>
                        <span class="text-slate-500">• Dibuat oleh: Zulfian Yusmana, M.Pd</span>
                    </div>
                </div>
            </div>

            <div class="flex items-center gap-2 flex-wrap">
                <div class="px-3.5 py-2 rounded-2xl bg-amber-100 border-2 border-amber-300 flex items-center gap-1.5 shadow-sm">
                    <span class="text-xl anim-diamond">💎</span>
                    <span id="mapTotalDiamonds" class="font-display font-bold text-xl text-amber-900 tabular-nums">0</span>
                </div>
                <button type="button" id="btnViewCertMap" class="hidden btn-3d px-3.5 py-2 rounded-2xl bg-emerald-500 text-white border-b-4 border-emerald-700 font-bold text-xs sm:text-sm">
                    🏆 Sertifikat
                </button>
                <button type="button" id="btnEditProfile" class="btn-3d px-3.5 py-2 rounded-2xl bg-sky-100 text-sky-900 border-2 border-sky-300 border-b-4 font-bold text-xs sm:text-sm">
                    ✏️ Ganti Nama/Fase
                </button>
                <button type="button" id="btnSoundMap" class="btn-3d px-3 py-2 rounded-2xl bg-white border-2 border-slate-200 border-b-4 font-bold text-sm">
                    <span class="sound-icon">🔊</span>
                </button>
                <button type="button" id="btnFullMap" class="btn-3d px-3 py-2 rounded-2xl bg-slate-800 text-white border-b-4 border-slate-950 font-bold text-sm">⛶</button>
            </div>
        </header>

        <!-- Jalur Peta Petualangan Berliku -->
        <main class="w-full max-w-6xl mx-auto my-6 flex-1">
            <div class="text-center mb-5">
                <h2 class="font-display font-bold text-2xl sm:text-3xl text-slate-900">🗺️ Peta Ekspedisi Diamond</h2>
                <p class="text-sm sm:text-base font-bold text-slate-700">Selesaikan tiap pulau untuk membuka level berikutnya &amp; kumpulkan 💎 sebanyak-banyaknya!</p>
            </div>
            <div id="mapNodesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4"></div>
        </main>

        <footer class="w-full max-w-6xl mx-auto text-center py-3 text-xs sm:text-sm font-extrabold text-slate-700">
            Petualangan Matematika SD — Ekspedisi Diamond &nbsp;|&nbsp; <span class="text-indigo-700">Dibuat oleh: Zulfian Yusmana, M.Pd</span>
        </footer>
    </section>

    <!-- ==================== SCREEN 3: GAMEPLAY LEVEL ==================== -->
    <section id="screenGame" class="hidden min-h-screen w-full flex flex-col justify-between p-3 sm:p-5">
        <!-- HUD Atas -->
        <header class="w-full max-w-4xl mx-auto bg-white/95 rounded-3xl shadow-lg border-4 border-white px-4 py-3 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0">
                <button type="button" id="btnBackToMap" class="btn-3d px-3 py-1.5 rounded-xl bg-slate-100 border-2 border-slate-300 border-b-4 font-bold text-xs sm:text-sm shrink-0">
                    ← Peta
                </button>
                <div class="min-w-0">
                    <div id="hudLevelTitle" class="font-display font-bold text-base sm:text-lg text-slate-900 truncate">Level 1: Desa Angka</div>
                    <div class="text-[11px] font-bold text-indigo-700 truncate">Dibuat oleh: Zulfian Yusmana, M.Pd</div>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <div class="px-3 py-1 rounded-xl bg-amber-100 border border-amber-300 font-display font-bold text-sm sm:text-base text-amber-900 flex items-center gap-1">
                    💎 <span id="hudDiamonds">0</span>
                </div>
                <div class="px-3 py-1 rounded-xl bg-emerald-100 border border-emerald-300 font-display font-bold text-sm sm:text-base text-emerald-900">
                    Skor: <span id="hudScore">0</span>
                </div>
                <button type="button" id="btnSoundGame" class="btn-3d px-2.5 py-1 rounded-xl bg-white border-2 border-slate-200 border-b-4 text-sm">
                    <span class="sound-icon">🔊</span>
                </button>
                <button type="button" id="btnFullGame" class="btn-3d px-2.5 py-1 rounded-xl bg-slate-800 text-white border-b-4 border-slate-950 text-sm">⛶</button>
            </div>
        </header>

        <!-- Progress Bar Soal -->
        <div class="w-full max-w-4xl mx-auto mt-3">
            <div class="flex justify-between text-xs sm:text-sm font-extrabold text-slate-700 mb-1">
                <span id="hudQuestionCounter">Soal 1 / 5</span>
                <span id="hudPlayerInfo">Petualang • Fase A</span>
            </div>
            <div class="w-full h-4 bg-white rounded-full overflow-hidden border-2 border-sky-200 shadow-inner">
                <div id="hudProgressBar" class="h-full bg-gradient-to-r from-sky-400 via-blue-500 to-indigo-500 transition-all duration-300" style="width: 20%"></div>
            </div>
        </div>

        <!-- Kartu Soal Utama -->
        <main class="w-full max-w-4xl mx-auto bg-white/95 backdrop-blur-md rounded-3xl shadow-2xl border-4 border-white p-5 sm:p-7 my-4 flex flex-col gap-5 anim-pop">
            <div class="text-center flex flex-col items-center gap-3">
                <span id="qCategoryBadge" class="px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-extrabold uppercase tracking-wider">Kategori</span>
                <div id="qVisual" class="w-full flex items-center justify-center min-h-[20px]"></div>
                <h2 id="qText" class="font-display font-bold text-2xl sm:text-4xl text-slate-900 leading-snug"></h2>
            </div>

            <!-- Umpan Balik Instan -->
            <div id="qFeedback" class="hidden rounded-2xl p-3.5 text-center font-bold text-sm sm:text-base border-2"></div>

            <!-- 4 Pilihan Jawaban Besar -->
            <div id="qOptions" class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4"></div>

            <div class="flex justify-center">
                <button type="button" id="btnNextQ" class="hidden btn-3d px-8 py-3.5 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-500 text-white font-display font-bold text-xl border-b-4 border-emerald-800 shadow-lg">
                    Lanjut Soal →
                </button>
            </div>
        </main>

        <footer class="w-full max-w-4xl mx-auto text-center text-xs font-bold text-slate-600">
            Tips Laptop: Tekan tombol <strong>A/B/C/D</strong> atau <strong>1/2/3/4</strong> untuk menjawab cepat!
        </footer>
    </section>

    <!-- ==================== MODAL SELEBRASI SELESAI LEVEL ==================== -->
    <div id="modalLevelDone" class="hidden fixed inset-0 bg-slate-900/75 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="w-full max-w-lg bg-white rounded-3xl border-4 border-amber-400 shadow-2xl p-6 sm:p-8 text-center anim-pop">
            <div id="doneIcon" class="text-6xl mb-1 anim-diamond">💎</div>
            <h2 id="doneTitle" class="font-display font-bold text-3xl text-slate-900">Level Selesai!</h2>
            <p id="doneSubtitle" class="text-sm sm:text-base font-bold text-slate-600 mt-1"></p>

            <!-- Bintang -->
            <div id="doneStars" class="text-5xl my-3 tracking-widest">⭐⭐⭐</div>

            <!-- Ringkasan Hadiah Diamond -->
            <div class="grid grid-cols-3 gap-2 sm:gap-3 my-4">
                <div class="bg-sky-50 border-2 border-sky-200 rounded-2xl p-3">
                    <div class="text-xs font-extrabold text-sky-700">Benar</div>
                    <div id="doneCorrect" class="font-display font-bold text-2xl text-sky-900">5/5</div>
                </div>
                <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-3">
                    <div class="text-xs font-extrabold text-amber-700">Hadiah</div>
                    <div id="doneEarned" class="font-display font-bold text-2xl text-amber-900">+30 💎</div>
                </div>
                <div class="bg-emerald-50 border-2 border-emerald-200 rounded-2xl p-3">
                    <div class="text-xs font-extrabold text-emerald-700">Total 💎</div>
                    <div id="doneTotal" class="font-display font-bold text-2xl text-emerald-900">30</div>
                </div>
            </div>

            <div class="flex flex-col gap-2.5 mt-4">
                <button type="button" id="btnNextLevel" class="btn-3d w-full py-3.5 rounded-2xl bg-gradient-to-r from-sky-500 to-indigo-600 text-white font-display font-bold text-xl border-b-4 border-indigo-900">
                    🚀 Lanjut ke Level Berikutnya
                </button>
                <div class="grid grid-cols-2 gap-2.5">
                    <button type="button" id="btnRetryLevel" class="btn-3d py-3 rounded-2xl bg-amber-100 text-amber-900 border-2 border-amber-300 border-b-4 font-bold text-sm sm:text-base">
                        🔄 Ulangi Level
                    </button>
                    <button type="button" id="btnModalMap" class="btn-3d py-3 rounded-2xl bg-slate-200 text-slate-800 border-b-4 border-slate-400 font-bold text-sm sm:text-base">
                        🗺️ Kembali ke Peta
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== SCREEN 4: SERTIFIKAT / PIALA AKHIR ==================== -->
    <section id="screenCertificate" class="hidden min-h-screen w-full flex flex-col items-center justify-center p-4 sm:p-6">
        <div id="certificateCard" class="w-full max-w-3xl bg-gradient-to-b from-amber-50 via-white to-sky-50 rounded-3xl border-8 border-amber-400 shadow-2xl p-6 sm:p-10 text-center relative overflow-hidden">
            <div class="text-5xl sm:text-6xl mb-2">🏆</div>
            <div class="text-xs sm:text-sm font-extrabold uppercase tracking-[0.2em] text-amber-700">
                Sertifikat Penghargaan Digital
            </div>
            <h1 class="font-display font-bold text-3xl sm:text-5xl text-slate-900 mt-1">
                Master Matematika SD
            </h1>
            <p class="text-sm sm:text-base font-bold text-slate-600 mt-3">Diberikan dengan bangga kepada petualang hebat:</p>

            <div class="my-4 flex items-center justify-center gap-3">
                <span id="certAvatar" class="text-4xl sm:text-5xl"></span>
                <span id="certName" class="font-display font-bold text-3xl sm:text-5xl text-indigo-700 border-b-4 border-indigo-200 pb-1 px-4"></span>
            </div>

            <p class="text-sm sm:text-base font-bold text-slate-700 max-w-xl mx-auto">
                Telah berhasil menaklukkan seluruh <strong>10 Level Ekspedisi Diamond</strong> (Fase <span id="certFase">A</span>) dengan mengumpulkan total:
            </p>

            <div class="inline-flex items-center gap-2 bg-amber-100 border-4 border-amber-300 rounded-2xl px-6 py-3 my-4 shadow-sm">
                <span class="text-3xl anim-diamond">💎</span>
                <span id="certDiamonds" class="font-display font-bold text-4xl text-amber-900">0</span>
                <span class="font-extrabold text-amber-800">Diamond</span>
            </div>

            <div class="mt-6 pt-5 border-t-2 border-dashed border-amber-300 flex flex-col items-center">
                <div class="text-xs font-bold text-slate-500 uppercase tracking-wider">Pencipta &amp; Pengembang Aplikasi</div>
                <div class="font-display font-bold text-xl sm:text-2xl text-slate-900 mt-1">Zulfian Yusmana, M.Pd</div>
                <div class="text-xs font-bold text-indigo-700 mt-0.5">Petualangan Matematika SD — Ekspedisi Diamond</div>
            </div>
        </div>

        <div class="no-print flex flex-wrap items-center justify-center gap-3 mt-6">
            <button type="button" onclick="window.print()" class="btn-3d px-6 py-3.5 rounded-2xl bg-emerald-600 text-white font-display font-bold text-lg border-b-4 border-emerald-800 shadow-lg">
                🖨️ Cetak / Simpan Sertifikat
            </button>
            <button type="button" id="btnCertToMap" class="btn-3d px-6 py-3.5 rounded-2xl bg-sky-600 text-white font-display font-bold text-lg border-b-4 border-sky-800 shadow-lg">
                🗺️ Kembali ke Peta
            </button>
            <button type="button" id="btnCertHome" class="btn-3d px-6 py-3.5 rounded-2xl bg-white text-slate-800 font-display font-bold text-lg border-2 border-slate-300 border-b-4 shadow-lg">
                🏠 Beranda
            </button>
        </div>
    </section>

    <script>
    /* =========================================================================
       DATA KONFIGURASI, AVATAR, FASE & 10 LEVEL PETUALANGAN
    ========================================================================= */
    const STORAGE_KEY = 'petualangan_matematika_diamond_v1';

    const AVATARS = [
        { id: 'ksatria', emoji: '🛡️', label: 'Ksatria Angka' },
        { id: 'penjelajah', emoji: '🧭', label: 'Penjelajah Cilik' },
        { id: 'ilmuwan', emoji: '🔬', label: 'Ilmuwan Muda' },
        { id: 'astronot', emoji: '👨‍🚀', label: 'Astronot Math' }
    ];

    const FASES = [
        { id: 'A', label: 'Fase A', sub: 'Kelas 1–2' },
        { id: 'B', label: 'Fase B', sub: 'Kelas 3–4' },
        { id: 'C', label: 'Fase C', sub: 'Kelas 5–6' },
        { id: 'MIX', label: 'Campuran', sub: 'Semua Fase' }
    ];

    const LEVELS = [
        { id: 1, name: 'Desa Angka', topic: 'Bilangan & Nilai Tempat', icon: '🏡', color: 'from-sky-400 to-blue-500' },
        { id: 2, name: 'Jembatan Hitung', topic: 'Penjumlahan & Pengurangan', icon: '🌉', color: 'from-emerald-400 to-teal-500' },
        { id: 3, name: 'Lembah Perkalian', topic: 'Perkalian & Pembagian', icon: '⛰️', color: 'from-amber-400 to-orange-500' },
        { id: 4, name: 'Goa Pecahan', topic: 'Pecahan, Desimal & Persen', icon: '🦇', color: 'from-purple-400 to-violet-600' },
        { id: 5, name: 'Hutan Pengukuran', topic: 'Panjang, Berat & Waktu', icon: '🌲', color: 'from-lime-500 to-green-600' },
        { id: 6, name: 'Menara Geometri', topic: 'Bangun Datar & Sudut', icon: '🏰', color: 'from-pink-400 to-rose-500' },
        { id: 7, name: 'Pulau Bangun Ruang', topic: 'Kubus, Balok & Volume', icon: '🏝️', color: 'from-cyan-400 to-sky-600' },
        { id: 8, name: 'Pasar Data', topic: 'Piktogram & Diagram Batang', icon: '📊', color: 'from-indigo-400 to-blue-600' },
        { id: 9, name: 'Taman Peluang', topic: 'Peluang & Rata-rata', icon: '🎡', color: 'from-fuchsia-400 to-pink-600' },
        { id: 10, name: 'Istana Juara', topic: 'Boss Ujian Campuran', icon: '👑', color: 'from-yellow-400 via-amber-500 to-orange-600' }
    ];

    /* =========================================================================
       STATE & LOCAL STORAGE
    ========================================================================= */
    let appState = {
        name: '',
        avatarId: 'ksatria',
        fase: 'A',
        unlockedLevel: 1,
        totalDiamonds: 0,
        completed: {}, // { [levelId]: { stars, diamonds } }
        soundOn: true
    };

    let currentSession = {
        levelId: 1,
        questions: [],
        index: 0,
        correctCount: 0,
        answered: false
    };

    function loadProgress() {
        try {
            const raw = localStorage.getItem(STORAGE_KEY);
            if (raw) {
                const parsed = JSON.parse(raw);
                appState = { ...appState, ...parsed };
            }
        } catch (e) {}
    }
    function saveProgress() {
        try {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
        } catch (e) {}
    }

    /* =========================================================================
       WEB AUDIO API (Efek Suara Ceria Sintetis)
    ========================================================================= */
    let audioCtx = null;
    function getAudio() {
        if (!audioCtx) {
            const Ctx = window.AudioContext || window.webkitAudioContext;
            if (Ctx) audioCtx = new Ctx();
        }
        if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
        return audioCtx;
    }
    function playTone(freq, type = 'sine', dur = 0.12, vol = 0.12, delay = 0) {
        if (!appState.soundOn) return;
        try {
            const ctx = getAudio();
            if (!ctx) return;
            const osc = ctx.createOscillator();
            const g = ctx.createGain();
            osc.type = type;
            osc.frequency.setValueAtTime(freq, ctx.currentTime + delay);
            g.gain.setValueAtTime(vol, ctx.currentTime + delay);
            g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + delay + dur);
            osc.connect(g);
            g.connect(ctx.destination);
            osc.start(ctx.currentTime + delay);
            osc.stop(ctx.currentTime + delay + dur);
        } catch (e) {}
    }
    const sfx = {
        click: () => playTone(560, 'triangle', 0.06, 0.08),
        correct: () => {
            playTone(523.25, 'sine', 0.1, 0.12, 0);
            playTone(659.25, 'sine', 0.12, 0.12, 0.07);
            playTone(783.99, 'sine', 0.18, 0.13, 0.14);
        },
        wrong: () => {
            playTone(230, 'sawtooth', 0.12, 0.06, 0);
            playTone(175, 'sawtooth', 0.18, 0.06, 0.09);
        },
        diamond: () => {
            playTone(880, 'sine', 0.1, 0.1, 0);
            playTone(1174.66, 'sine', 0.14, 0.1, 0.07);
            playTone(1567.98, 'triangle', 0.2, 0.11, 0.14);
        },
        fanfare: () => {
            [523.25, 659.25, 783.99, 1046.5, 1318.5].forEach((n, i) => playTone(n, 'triangle', 0.26, 0.13, i * 0.11));
        }
    };

    /* =========================================================================
       UTILITAS & VISUAL SVG
    ========================================================================= */
    const rand = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;
    const pick = (arr) => arr[Math.floor(Math.random() * arr.length)];
    const shuffle = (arr) => [...arr].sort(() => Math.random() - 0.5);

    function numOpts(ans, step = 1, allowNeg = false) {
        const s = new Set([ans]);
        const cands = [ans + step, ans - step, ans + step * 2, ans - step * 2, ans + 10, ans - 10];
        for (const c of shuffle(cands)) {
            if (s.size >= 4) break;
            if (!allowNeg && c < 0) continue;
            s.add(c);
        }
        while (s.size < 4) s.add(allowNeg ? ans + rand(-8, 8) : Math.max(0, ans + rand(-5, 9)));
        return shuffle([...s]).map(String);
    }

    function svgBlocks(tens, ones) {
        let out = '';
        for (let i = 0; i < tens; i++) {
            out += `<rect x="${12 + i * 18}" y="10" width="12" height="58" rx="3" fill="#3b82f6" stroke="#1e3a8a" stroke-width="1.8"/>`;
        }
        const sx = 20 + tens * 18;
        for (let j = 0; j < ones; j++) {
            const c = j % 3, r = Math.floor(j / 3);
            out += `<rect x="${sx + c * 15}" y="${55 - r * 15}" width="12" height="12" rx="2" fill="#f59e0b" stroke="#78350f" stroke-width="1.6"/>`;
        }
        return `<svg viewBox="0 0 210 76" class="w-52 h-20 bg-sky-50 rounded-xl border-2 border-sky-200 p-1">${out}</svg>`;
    }

    function svgFracBar(num, den) {
        const cw = 200 / den;
        let r = '';
        for (let i = 0; i < den; i++) {
            r += `<rect x="${10 + i * cw}" y="8" width="${cw - 2}" height="32" rx="4" fill="${i < num ? '#8b5cf6' : '#e2e8f0'}" stroke="#0f172a" stroke-width="2"/>`;
        }
        return `<svg viewBox="0 0 220 48" class="w-56 h-12 bg-white rounded-xl border-2 border-purple-200">${r}</svg>`;
    }

    function svgBarChart(data) {
        const max = Math.max(...data.map(d => d.v), 1);
        const bars = data.map((d, i) => {
            const h = (d.v / max) * 60;
            const x = 28 + i * 52;
            const y = 76 - h;
            const col = ['#3b82f6', '#10b981', '#f59e0b', '#8b5cf6'][i % 4];
            return `<rect x="${x}" y="${y}" width="32" height="${h}" rx="4" fill="${col}" stroke="#0f172a" stroke-width="1.5"/>
                    <text x="${x + 16}" y="${y - 4}" text-anchor="middle" font-size="11" font-weight="800" fill="#0f172a">${d.v}</text>
                    <text x="${x + 16}" y="92" text-anchor="middle" font-size="10" font-weight="800" fill="#334155">${d.l}</text>`;
        }).join('');
        return `<svg viewBox="0 0 240 100" class="w-60 h-24 bg-white rounded-xl border-2 border-indigo-200 p-1">
            <line x1="20" y1="12" x2="20" y2="76" stroke="#475569" stroke-width="2"/>
            <line x1="20" y1="76" x2="230" y2="76" stroke="#475569" stroke-width="2"/>${bars}</svg>`;
    }

    function svgDice(n) {
        const pips = { 1:[[50,50]], 2:[[30,30],[70,70]], 3:[[30,30],[50,50],[70,70]], 4:[[30,30],[70,30],[30,70],[70,70]], 5:[[30,30],[70,30],[50,50],[30,70],[70,70]], 6:[[30,26],[70,26],[30,50],[70,50],[30,74],[70,74]] };
        return `<svg viewBox="0 0 100 100" class="w-16 h-16"><rect x="6" y="6" width="88" height="88" rx="18" fill="#fff" stroke="#0f172a" stroke-width="5"/>${pips[n].map(([x,y])=>`<circle cx="${x}" cy="${y}" r="8" fill="#0f172a"/>`).join('')}</svg>`;
    }

    function svgRect(wText, hText, isSquare = false) {
        return `<svg viewBox="0 0 180 100" class="w-48 h-24">
            <rect x="${isSquare ? 55 : 30}" y="16" width="${isSquare ? 70 : 120}" height="${isSquare ? 70 : 62}" rx="4" fill="#38bdf8" stroke="#0f172a" stroke-width="3.5"/>
            <text x="90" y="96" text-anchor="middle" font-size="12" font-weight="800" fill="#0f172a">${wText}</text>
            ${hText ? `<text x="164" y="52" text-anchor="middle" font-size="12" font-weight="800" fill="#0f172a">${hText}</text>` : ''}
        </svg>`;
    }

    function svgCube(s) {
        return `<svg viewBox="0 0 160 110" class="w-40 h-24">
            <polygon points="45,35 100,35 100,90 45,90" fill="#38bdf8" stroke="#0f172a" stroke-width="3"/>
            <polygon points="45,35 68,14 123,14 100,35" fill="#bae6fd" stroke="#0f172a" stroke-width="3"/>
            <polygon points="100,35 123,14 123,69 100,90" fill="#0284c7" stroke="#0f172a" stroke-width="3"/>
            <text x="72" y="106" text-anchor="middle" font-size="12" font-weight="800" fill="#0f172a">s = ${s} cm</text>
        </svg>`;
    }

    /* =========================================================================
       GENERATOR SOAL PER LEVEL (1–10) & FASE (A/B/C/MIX)
    ========================================================================= */
    function generateLevelQuestions(levelId) {
        const list = [];
        for (let i = 0; i < 5; i++) {
            const f = appState.fase === 'MIX' ? pick(['A', 'B', 'C']) : appState.fase;
            const targetLvl = levelId === 10 ? rand(1, 9) : levelId;
            list.push(makeQuestion(targetLvl, f));
        }
        return list;
    }

    function makeQuestion(lvl, f) {
        if (lvl === 1) {
            // Desa Angka: Bilangan & Nilai Tempat
            if (f === 'A') {
                const t = rand(1, 5), o = rand(1, 8), ans = t * 10 + o;
                return { cat: 'Desa Angka • Nilai Tempat', vis: svgBlocks(t, o), q: 'Berapa nilai blok puluhan & satuan ini?', a: String(ans), opts: numOpts(ans, 10), exp: `${t} puluhan (${t * 10}) + ${o} satuan = ${ans}.` };
            }
            if (f === 'B') {
                const rb = rand(1, 7), rt = rand(1, 9), pl = rand(1, 9), st = rand(0, 9);
                const n = rb * 1000 + rt * 100 + pl * 10 + st;
                return { cat: 'Desa Angka • Ribuan', vis: '', q: `Nilai tempat angka ${rb} pada ${n.toLocaleString('id-ID')} adalah?`, a: (rb * 1000).toLocaleString('id-ID'), opts: shuffle([String(rb), String(rb * 10), String(rb * 100), (rb * 1000).toLocaleString('id-ID')]), exp: `Angka ${rb} berada di posisi ribuan, jadi nilainya ${(rb * 1000).toLocaleString('id-ID')}.` };
            }
            const base = rand(1, 8) * 10, v = base + rand(1, 9), ans = Math.round(v / 10) * 10;
            return { cat: 'Desa Angka • Pembulatan', vis: '', q: `Bulatkan ${v} ke puluhan terdekat!`, a: String(ans), opts: shuffle([String(base), String(base + 10), String(Math.max(0, base - 10)), String(base + 20)]), exp: `Angka satuan ${v % 10} ${v % 10 >= 5 ? 'dibulatkan ke atas' : 'dibulatkan ke bawah'} menjadi ${ans}.` };
        }
        if (lvl === 2) {
            // Jembatan Hitung: Penjumlahan & Pengurangan
            const max = f === 'A' ? 20 : (f === 'B' ? 150 : 500);
            const a = rand(5, max), b = rand(2, Math.min(a - 1, max));
            const add = Math.random() < 0.5;
            const ans = add ? a + b : a - b;
            return { cat: 'Jembatan Hitung', vis: '', q: `${a} ${add ? '+' : '−'} ${b} = ?`, a: String(ans), opts: numOpts(ans, f === 'A' ? 1 : 5), exp: `Hasil dari ${a} ${add ? '+' : '−'} ${b} adalah ${ans}.` };
        }
        if (lvl === 3) {
            // Lembah Perkalian: Perkalian & Pembagian
            const b = f === 'A' ? rand(2, 5) : (f === 'B' ? rand(2, 9) : rand(4, 12));
            const c = f === 'A' ? rand(2, 5) : (f === 'B' ? rand(2, 9) : rand(3, 12));
            const isMul = Math.random() < 0.5;
            if (isMul) {
                const ans = b * c;
                return { cat: 'Lembah Perkalian', vis: '', q: `${b} × ${c} = ?`, a: String(ans), opts: numOpts(ans, b), exp: `${b} dikali ${c} sama dengan ${ans}.` };
            }
            const a = b * c;
            return { cat: 'Lembah Pembagian', vis: '', q: `${a} ÷ ${b} = ?`, a: String(c), opts: numOpts(c, 1), exp: `Karena ${b} × ${c} = ${a}, maka ${a} ÷ ${b} = ${c}.` };
        }
        if (lvl === 4) {
            // Goa Pecahan: Pecahan, Desimal & Persen
            if (f === 'C') {
                const p = pick([{ q: '25% dari 80 = ?', a: '20', o: ['20', '25', '15', '40'], e: '25% = 1/4, dan 80 ÷ 4 = 20.' }, { q: '0,5 + 0,25 = ?', a: '0,75', o: ['0,75', '0,55', '0,65', '0,8'], e: '0,50 + 0,25 = 0,75.' }, { q: '3/4 dalam persen = ?', a: '75%', o: ['75%', '60%', '25%', '80%'], e: '3/4 × 100% = 75%.' }]);
                return { cat: 'Goa Pecahan • Persen/Desimal', vis: '', q: p.q, a: p.a, opts: shuffle(p.o), exp: p.e };
            }
            const den = pick([2, 3, 4, 5, 6]), num = rand(1, den - 1), ans = `${num}/${den}`;
            const os = new Set([ans]);
            while (os.size < 4) { const d = pick([2, 3, 4, 5, 6]); os.add(`${rand(1, d - 1)}/${d}`); }
            return { cat: 'Goa Pecahan • Visual', vis: svgFracBar(num, den), q: 'Berapa nilai pecahan bagian berwarna?', a: ans, opts: shuffle([...os]), exp: `Ada ${num} bagian berwarna dari ${den} bagian total, jadi ${ans}.` };
        }
        if (lvl === 5) {
            // Hutan Pengukuran: Panjang, Berat & Waktu
            const bank = [
                { q: '1 meter = ... cm', a: '100 cm', o: ['100 cm', '10 cm', '50 cm', '1.000 cm'], e: '1 meter sama dengan 100 sentimeter.' },
                { q: '1 kg = ... gram', a: '1.000 g', o: ['1.000 g', '100 g', '500 g', '10 g'], e: '1 kilogram sama dengan 1.000 gram.' },
                { q: '1 jam = ... menit', a: '60 menit', o: ['60 menit', '30 menit', '100 menit', '45 menit'], e: '1 jam terdiri dari 60 menit.' },
                { q: '2 km = ... meter', a: '2.000 m', o: ['2.000 m', '200 m', '20 m', '1.200 m'], e: '1 km = 1.000 m, jadi 2 km = 2.000 m.' }
            ];
            const p = pick(bank);
            return { cat: 'Hutan Pengukuran', vis: '<div class="text-4xl">📏</div>', q: p.q, a: p.a, opts: shuffle(p.o), exp: p.e };
        }
        if (lvl === 6) {
            // Menara Geometri: Bangun Datar & Sudut
            if (f === 'A') {
                return { cat: 'Menara Geometri', vis: svgRect('Persegi', '', true), q: 'Berapa jumlah sisi bangun persegi?', a: '4 sisi', opts: shuffle(['4 sisi', '3 sisi', '5 sisi', '6 sisi']), exp: 'Persegi memiliki 4 sisi yang sama panjang.' };
            }
            const s = rand(4, 10), isLuas = Math.random() < 0.5, ans = isLuas ? s * s : 4 * s;
            return { cat: 'Menara Geometri', vis: svgRect(`s = ${s} cm`, '', true), q: isLuas ? 'Berapa luas persegi ini?' : 'Berapa keliling persegi ini?', a: `${ans} ${isLuas ? 'cm²' : 'cm'}`, opts: shuffle([`${ans} ${isLuas ? 'cm²' : 'cm'}`, `${ans + 4} ${isLuas ? 'cm²' : 'cm'}`, `${Math.max(4, ans - 4)} ${isLuas ? 'cm²' : 'cm'}`, `${ans + 8} ${isLuas ? 'cm²' : 'cm'}`]), exp: isLuas ? `Luas = s × s = ${s} × ${s} = ${ans} cm².` : `Keliling = 4 × s = 4 × ${s} = ${ans} cm.` };
        }
        if (lvl === 7) {
            // Pulau Bangun Ruang: Kubus, Balok & Volume
            if (f === 'A') {
                return { cat: 'Pulau Bangun Ruang', vis: svgCube(5), q: 'Bangun ruang apakah ini?', a: 'Kubus', opts: shuffle(['Kubus', 'Tabung', 'Kerucut', 'Bola']), exp: 'Ini adalah Kubus karena semua sisinya berbentuk persegi sama besar.' };
            }
            const s = rand(2, 6), ans = s * s * s;
            return { cat: 'Pulau Bangun Ruang • Volume', vis: svgCube(s), q: 'Berapa volume kubus ini?', a: `${ans} cm³`, opts: shuffle([`${ans} cm³`, `${ans + 8} cm³`, `${Math.max(4, ans - 4)} cm³`, `${s * s} cm³`]), exp: `Volume kubus = s × s × s = ${s} × ${s} × ${s} = ${ans} cm³.` };
        }
        if (lvl === 8) {
            // Pasar Data: Piktogram & Diagram Batang
            const d = ['Sen', 'Sel', 'Rab', 'Kam'].map(l => ({ l, v: rand(2, 9) }));
            const max = Math.max(...d.map(x => x.v));
            const top = d.find(x => x.v === max);
            return { cat: 'Pasar Data • Diagram Batang', vis: svgBarChart(d), q: 'Hari mana dengan data tertinggi?', a: top.l, opts: shuffle(['Sen', 'Sel', 'Rab', 'Kam']), exp: `Batang tertinggi ada pada hari ${top.l} dengan nilai ${top.v}.` };
        }
        // Level 9: Taman Peluang: Peluang & Rata-rata
        if (f === 'C') {
            return { cat: 'Taman Peluang • Dadu', vis: svgDice(4), q: 'Peluang muncul mata dadu GENAP?', a: '1/2', opts: shuffle(['1/2', '1/3', '1/6', '2/3']), exp: 'Angka genap ada 3 (2, 4, 6) dari 6 sisi dadu: 3/6 = 1/2.' };
        }
        return { cat: 'Taman Peluang', vis: svgDice(6), q: 'Mungkinkah muncul mata dadu angka 7?', a: 'Tidak Mungkin', opts: shuffle(['Tidak Mungkin', 'Pasti', 'Mungkin', 'Sangat Mungkin']), exp: 'Dadu biasa hanya memiliki angka 1 sampai 6.' };
    }

    /* =========================================================================
       NAVIGASI & RENDER UI
    ========================================================================= */
    function showScreen(id) {
        ['screenHome', 'screenMap', 'screenGame', 'screenCertificate'].forEach(s => {
            document.getElementById(s).classList.add('hidden');
        });
        document.getElementById(id).classList.remove('hidden');
    }

    function updateSoundUI() {
        document.querySelectorAll('.sound-icon').forEach(el => el.textContent = appState.soundOn ? '🔊' : '🔇');
        document.querySelectorAll('.sound-text').forEach(el => el.textContent = appState.soundOn ? 'Suara ON' : 'Suara OFF');
    }

    function toggleSound() {
        appState.soundOn = !appState.soundOn;
        updateSoundUI();
        saveProgress();
        if (appState.soundOn) sfx.click();
    }

    function toggleFullscreen() {
        sfx.click();
        if (!document.fullscreenElement) document.documentElement.requestFullscreen?.().catch(() => {});
        else document.exitFullscreen?.().catch(() => {});
    }

    function renderHome() {
        document.getElementById('inputName').value = appState.name || '';
        const avGrid = document.getElementById('avatarGrid');
        avGrid.innerHTML = AVATARS.map(av => {
            const active = appState.avatarId === av.id;
            return `<button type="button" data-av="${av.id}" class="av-btn btn-3d p-3 rounded-2xl border-4 flex flex-col items-center gap-1 ${active ? 'border-sky-500 bg-sky-50 shadow-md' : 'border-slate-200 bg-white'}">
                <span class="text-4xl">${av.emoji}</span>
                <span class="text-xs font-extrabold text-slate-700">${av.label}</span>
            </button>`;
        }).join('');
        avGrid.querySelectorAll('.av-btn').forEach(b => b.addEventListener('pointerdown', e => {
            e.preventDefault(); sfx.click();
            appState.avatarId = b.dataset.av;
            renderHome();
        }));

        const fGrid = document.getElementById('faseGrid');
        fGrid.innerHTML = FASES.map(f => {
            const active = appState.fase === f.id;
            return `<button type="button" data-fase="${f.id}" class="fase-btn btn-3d p-3 rounded-2xl border-4 flex flex-col items-center ${active ? 'border-indigo-500 bg-indigo-50 shadow-md' : 'border-slate-200 bg-white'}">
                <span class="font-display font-bold text-lg text-slate-900">${f.label}</span>
                <span class="text-xs font-bold text-slate-500">${f.sub}</span>
            </button>`;
        }).join('');
        fGrid.querySelectorAll('.fase-btn').forEach(b => b.addEventListener('pointerdown', e => {
            e.preventDefault(); sfx.click();
            appState.fase = b.dataset.fase;
            renderHome();
        }));
    }

    function renderMap() {
        const av = AVATARS.find(a => a.id === appState.avatarId) || AVATARS[0];
        document.getElementById('mapAvatar').textContent = av.emoji;
        document.getElementById('mapPlayerName').textContent = appState.name || 'Petualang';
        document.getElementById('mapFaseBadge').textContent = `Fase ${appState.fase}`;
        document.getElementById('mapTotalDiamonds').textContent = appState.totalDiamonds;

        const certBtn = document.getElementById('btnViewCertMap');
        if (appState.completed[10]) certBtn.classList.remove('hidden');
        else certBtn.classList.add('hidden');

        const grid = document.getElementById('mapNodesGrid');
        grid.innerHTML = LEVELS.map(lvl => {
            const unlocked = lvl.id <= appState.unlockedLevel;
            const done = appState.completed[lvl.id];
            const stars = done ? '⭐'.repeat(done.stars) + '☆'.repeat(3 - done.stars) : '';
            return `<button type="button" data-lvl="${lvl.id}" ${unlocked ? '' : 'disabled'}
                class="lvl-btn btn-3d text-left rounded-3xl p-4 border-4 shadow-lg flex flex-col justify-between min-h-[168px] transition-all
                ${unlocked ? `bg-gradient-to-br ${lvl.color} text-white border-white` : 'bg-slate-200 text-slate-500 border-slate-300 opacity-75 cursor-not-allowed'}">
                <div class="flex items-start justify-between">
                    <span class="px-2.5 py-0.5 rounded-full bg-black/25 text-xs font-extrabold">Level ${lvl.id}</span>
                    <span class="text-3xl">${unlocked ? lvl.icon : '🔒'}</span>
                </div>
                <div class="my-2">
                    <div class="font-display font-bold text-lg leading-tight">${lvl.name}</div>
                    <div class="text-xs font-bold opacity-90 mt-0.5">${lvl.topic}</div>
                </div>
                <div class="flex items-center justify-between text-xs font-extrabold pt-2 border-t border-white/25">
                    <span>${done ? stars : (unlocked ? 'Mulai ▶' : 'Terkunci')}</span>
                    ${done ? `<span>+${done.diamonds} 💎</span>` : ''}
                </div>
            </button>`;
        }).join('');

        grid.querySelectorAll('.lvl-btn').forEach(btn => {
            const id = Number(btn.dataset.lvl);
            if (id <= appState.unlockedLevel) {
                btn.addEventListener('pointerdown', e => {
                    e.preventDefault(); sfx.click();
                    startLevel(id);
                });
            }
        });
    }

    function startLevel(levelId) {
        currentSession = {
            levelId,
            questions: generateLevelQuestions(levelId),
            index: 0,
            correctCount: 0,
            answered: false
        };
        const lvl = LEVELS[levelId - 1];
        document.getElementById('hudLevelTitle').textContent = `Level ${lvl.id}: ${lvl.name}`;
        document.getElementById('hudPlayerInfo').textContent = `${appState.name} • Fase ${appState.fase}`;
        document.getElementById('hudDiamonds').textContent = appState.totalDiamonds;
        document.getElementById('hudScore').textContent = '0';
        showScreen('screenGame');
        renderQuestion();
    }

    function renderQuestion() {
        const q = currentSession.questions[currentSession.index];
        currentSession.answered = false;
        const num = currentSession.index + 1;
        document.getElementById('hudQuestionCounter').textContent = `Soal ${num} / 5`;
        document.getElementById('hudProgressBar').style.width = `${num * 20}%`;
        document.getElementById('qCategoryBadge').textContent = q.cat;
        document.getElementById('qVisual').innerHTML = q.vis || '';
        document.getElementById('qText').textContent = q.q;
        document.getElementById('qFeedback').classList.add('hidden');
        document.getElementById('btnNextQ').classList.add('hidden');

        const colors = [
            'bg-sky-100 border-sky-300 border-b-sky-500 text-sky-950 hover:bg-sky-200',
            'bg-emerald-100 border-emerald-300 border-b-emerald-500 text-emerald-950 hover:bg-emerald-200',
            'bg-amber-100 border-amber-300 border-b-amber-500 text-amber-950 hover:bg-amber-200',
            'bg-violet-100 border-violet-300 border-b-violet-500 text-violet-950 hover:bg-violet-200'
        ];
        const letters = ['A', 'B', 'C', 'D'];
        const box = document.getElementById('qOptions');
        box.innerHTML = '';
        q.opts.forEach((opt, i) => {
            const btn = document.createElement('button');
            btn.type = 'button';
            btn.dataset.val = opt;
            btn.className = `opt-btn btn-3d w-full py-4 px-4 rounded-2xl border-2 border-b-4 font-display font-bold text-lg sm:text-2xl flex items-center gap-3 text-left shadow-sm ${colors[i]}`;
            btn.innerHTML = `<span class="w-9 h-9 rounded-xl bg-white/80 flex items-center justify-center text-base font-extrabold shrink-0">${letters[i]}</span><span>${opt}</span>`;
            btn.addEventListener('pointerdown', e => {
                e.preventDefault();
                selectAnswer(opt, btn);
            });
            box.appendChild(btn);
        });
    }

    function selectAnswer(val, btn) {
        if (currentSession.answered) return;
        currentSession.answered = true;
        const q = currentSession.questions[currentSession.index];
        const ok = String(val) === String(q.a);
        const fb = document.getElementById('qFeedback');

        if (ok) {
            currentSession.correctCount++;
            sfx.correct();
            btn.className = 'btn-3d w-full py-4 px-4 rounded-2xl border-2 border-b-4 bg-emerald-500 border-emerald-700 text-white font-display font-bold text-lg sm:text-2xl flex items-center gap-3 text-left shadow-md anim-pop';
            fb.className = 'rounded-2xl p-3.5 text-center font-bold text-sm sm:text-base border-2 bg-emerald-50 border-emerald-300 text-emerald-800';
            fb.innerHTML = `✅ <strong>Benar Sekali!</strong> Hebat, ${appState.name}!`;
        } else {
            sfx.wrong();
            btn.className = 'btn-3d w-full py-4 px-4 rounded-2xl border-2 border-b-4 bg-rose-500 border-rose-700 text-white font-display font-bold text-lg sm:text-2xl flex items-center gap-3 text-left shadow-md anim-shake';
            document.querySelectorAll('.opt-btn').forEach(b => {
                if (b.dataset.val === String(q.a)) b.classList.add('ring-4', 'ring-emerald-400');
            });
            fb.className = 'rounded-2xl p-3.5 text-center font-bold text-sm sm:text-base border-2 bg-rose-50 border-rose-300 text-rose-800';
            fb.innerHTML = `❌ Belum tepat. Jawaban benar: <strong>${q.a}</strong>. <span class="block text-xs mt-1">${q.exp}</span>`;
        }
        fb.classList.remove('hidden');
        document.getElementById('hudScore').textContent = currentSession.correctCount * 20;
        const nextBtn = document.getElementById('btnNextQ');
        nextBtn.textContent = currentSession.index === 4 ? 'Lihat Hadiah Diamond 💎' : 'Lanjut Soal →';
        nextBtn.classList.remove('hidden');
    }

    function finishLevel() {
        const c = currentSession.correctCount;
        const stars = c === 5 ? 3 : (c >= 3 ? 2 : 1);
        const bossBonus = currentSession.levelId === 10 ? 50 : 0;
        const earned = c * 5 + stars * 2 + bossBonus;

        appState.totalDiamonds += earned;
        const prev = appState.completed[currentSession.levelId];
        appState.completed[currentSession.levelId] = {
            stars: Math.max(stars, prev ? prev.stars : 0),
            diamonds: Math.max(earned, prev ? prev.diamonds : 0)
        };
        if (currentSession.levelId >= appState.unlockedLevel && currentSession.levelId < 10) {
            appState.unlockedLevel = currentSession.levelId + 1;
        }
        saveProgress();

        sfx.diamond();
        startConfetti();

        document.getElementById('doneTitle').textContent = currentSession.levelId === 10 ? 'Selamat! Istana Juara Takluk!' : `Level ${currentSession.levelId} Selesai!`;
        document.getElementById('doneSubtitle').textContent = `Kerja hebat, ${appState.name}! Kamu mendapatkan hadiah Diamond.`;
        document.getElementById('doneStars').textContent = '⭐'.repeat(stars) + '☆'.repeat(3 - stars);
        document.getElementById('doneCorrect').textContent = `${c}/5`;
        document.getElementById('doneEarned').textContent = `+${earned} 💎`;
        document.getElementById('doneTotal').textContent = appState.totalDiamonds;

        const nextBtn = document.getElementById('btnNextLevel');
        nextBtn.textContent = currentSession.levelId === 10 ? '🏆 Buka Sertifikat Juara' : `🚀 Lanjut ke Level ${currentSession.levelId + 1}`;
        document.getElementById('modalLevelDone').classList.remove('hidden');
    }

    function showCertificate() {
        stopConfetti();
        sfx.fanfare();
        const av = AVATARS.find(a => a.id === appState.avatarId) || AVATARS[0];
        document.getElementById('certAvatar').textContent = av.emoji;
        document.getElementById('certName').textContent = appState.name;
        document.getElementById('certFase').textContent = appState.fase;
        document.getElementById('certDiamonds').textContent = appState.totalDiamonds;
        showScreen('screenCertificate');
        startConfetti();
    }

    /* =========================================================================
       KONFETI CANVAS
    ========================================================================= */
    let confettiId = null;
    function startConfetti() {
        const canvas = document.getElementById('confettiCanvas');
        const ctx = canvas.getContext('2d');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
        const cols = ['#facc15', '#38bdf8', '#4ade80', '#fb7185', '#c084fc', '#fb923c'];
        const pieces = Array.from({ length: 110 }, () => ({
            x: Math.random() * canvas.width, y: Math.random() * -canvas.height,
            w: rand(7, 13), h: rand(10, 16), c: pick(cols),
            vy: Math.random() * 3 + 2.5, vx: Math.random() * 2 - 1,
            r: Math.random() * 360, vr: Math.random() * 6 - 3
        }));
        function loop() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            pieces.forEach(p => {
                ctx.save(); ctx.translate(p.x, p.y); ctx.rotate((p.r * Math.PI) / 180);
                ctx.fillStyle = p.c; ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h); ctx.restore();
                p.y += p.vy; p.x += p.vx; p.r += p.vr;
                if (p.y > canvas.height + 20) { p.y = -20; p.x = Math.random() * canvas.width; }
            });
            confettiId = requestAnimationFrame(loop);
        }
        if (confettiId) cancelAnimationFrame(confettiId);
        loop();
    }
    function stopConfetti() {
        if (confettiId) cancelAnimationFrame(confettiId);
        confettiId = null;
        const c = document.getElementById('confettiCanvas');
        if (c) c.getContext('2d').clearRect(0, 0, c.width, c.height);
    }

    /* =========================================================================
       EVENT LISTENERS (POINTER, CLICK & KEYBOARD A/B/C/D atau 1/2/3/4)
    ========================================================================= */
    window.addEventListener('DOMContentLoaded', () => {
        loadProgress();
        updateSoundUI();
        renderHome();

        document.getElementById('btnStartAdventure').addEventListener('pointerdown', e => {
            e.preventDefault();
            const nameVal = document.getElementById('inputName').value.trim();
            if (!nameVal) {
                sfx.wrong();
                document.getElementById('nameError').classList.remove('hidden');
                document.getElementById('inputName').focus();
                return;
            }
            document.getElementById('nameError').classList.add('hidden');
            sfx.click();
            appState.name = nameVal;
            saveProgress();
            renderMap();
            showScreen('screenMap');
        });

        document.getElementById('btnResetProgress').addEventListener('pointerdown', e => {
            e.preventDefault();
            sfx.click();
            localStorage.removeItem(STORAGE_KEY);
            appState = { name: '', avatarId: 'ksatria', fase: 'A', unlockedLevel: 1, totalDiamonds: 0, completed: {}, soundOn: true };
            renderHome();
        });

        document.getElementById('btnEditProfile').addEventListener('pointerdown', e => { e.preventDefault(); sfx.click(); renderHome(); showScreen('screenHome'); });
        document.getElementById('btnBackToMap').addEventListener('pointerdown', e => { e.preventDefault(); sfx.click(); stopConfetti(); renderMap(); showScreen('screenMap'); });
        document.getElementById('btnViewCertMap').addEventListener('pointerdown', e => { e.preventDefault(); showCertificate(); });

        document.getElementById('btnNextQ').addEventListener('pointerdown', e => {
            e.preventDefault(); sfx.click();
            if (currentSession.index < 4) {
                currentSession.index++;
                renderQuestion();
            } else {
                finishLevel();
            }
        });

        document.getElementById('btnNextLevel').addEventListener('pointerdown', e => {
            e.preventDefault(); stopConfetti();
            document.getElementById('modalLevelDone').classList.add('hidden');
            if (currentSession.levelId === 10) showCertificate();
            else startLevel(currentSession.levelId + 1);
        });
        document.getElementById('btnRetryLevel').addEventListener('pointerdown', e => {
            e.preventDefault(); stopConfetti();
            document.getElementById('modalLevelDone').classList.add('hidden');
            startLevel(currentSession.levelId);
        });
        document.getElementById('btnModalMap').addEventListener('pointerdown', e => {
            e.preventDefault(); stopConfetti();
            document.getElementById('modalLevelDone').classList.add('hidden');
            renderMap(); showScreen('screenMap');
        });
        document.getElementById('btnCertToMap').addEventListener('pointerdown', e => { e.preventDefault(); stopConfetti(); renderMap(); showScreen('screenMap'); });
        document.getElementById('btnCertHome').addEventListener('pointerdown', e => { e.preventDefault(); stopConfetti(); renderHome(); showScreen('screenHome'); });

        ['btnSoundHome', 'btnSoundMap', 'btnSoundGame'].forEach(id => {
            document.getElementById(id).addEventListener('pointerdown', e => { e.preventDefault(); toggleSound(); });
        });
        ['btnFullHome', 'btnFullMap', 'btnFullGame'].forEach(id => {
            document.getElementById(id).addEventListener('pointerdown', e => { e.preventDefault(); toggleFullscreen(); });
        });

        // Dukungan Keyboard untuk Laptop (A/B/C/D atau 1/2/3/4)
        window.addEventListener('keydown', e => {
            const gameVisible = !document.getElementById('screenGame').classList.contains('hidden');
            if (!gameVisible) return;
            const key = e.key.toUpperCase();
            const map = { 'A': 0, '1': 0, 'B': 1, '2': 1, 'C': 2, '3': 2, 'D': 3, '4': 3 };
            if (key in map && !currentSession.answered) {
                const btns = document.querySelectorAll('.opt-btn');
                const b = btns[map[key]];
                if (b) selectAnswer(b.dataset.val, b);
            } else if (key === 'ENTER' && currentSession.answered) {
                if (currentSession.index < 4) { currentSession.index++; renderQuestion(); }
                else finishLevel();
            }
        });
    });
    </script>
</body>
</html>
