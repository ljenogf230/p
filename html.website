<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Infografis Analisis Perkembangan Fisik & Motorik Anak</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #0f172a;
            color: #f8fafc;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 380px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 340px;
            }
        }
        .glass-card {
            background: rgba(30, 41, 59, 0.7);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }
        .glow-indigo {
            box-shadow: 0 0 25px -5px rgba(99, 102, 241, 0.3);
        }
        .glow-rose {
            box-shadow: 0 0 25px -5px rgba(244, 63, 94, 0.3);
        }
        .glow-emerald {
            box-shadow: 0 0 25px -5px rgba(16, 185, 129, 0.3);
        }
    </style>
</head>
<body class="min-h-screen pb-16 antialiased">

<!-- Palette: Vibrant Cyber Academic (Indigo #6366F1, Violet #8B5CF6, Emerald #10B981, Amber #F59E0B, Rose #F43F5E, Cyan #06B6D4, Slate #0F172A) -->

<!-- Narrative Plan:
1. Executive Header & KPI Performance Cards: Display overall score (46.7%), accuracy distribution, total questions, and evaluation predicate.
2. Section 1 - Radar & Bar Mastery Overview: Map performance across 8 detailed subtopics to highlight strong areas vs critical red-flags.
3. Section 2 - Physical Directional Principles (Cefalokaudal vs Proksimodistal): Visualize the 0% accuracy gap in direction concepts versus 100% in innate reflexes.
4. Section 3 - Brain Neurobiology & Motor System Architecture: Breakdown of voluntary control, balance, and bilateral coordination with structure status cards.
5. Section 4 - Basic Movement Classification & Fine Motor Milestones: Chart movement outcomes (Lokomotor, Non-lokomotor, Manipulatif) and grafomotor progression.
6. Section 5 - Perception & Theoretical Frameworks: Contrast Dynamic Systems Theory and Spatial vs Body Awareness.
7. Section 6 - Clinical Diagnostics & Assessment Instruments: Deep dive into Dyspraxia vs CP, Hypotonia, Screen Time impact, and screening tools (KPSP & PDMS-2).
8. Section 7 - Actionable Learning Roadmap: Priority steps to convert critical gaps into mastery.
-->

<!-- Visualization Choices Summary:
- Data Point 1: Overall Quiz Result -> Goal: Inform -> Chosen Visualization: Doughnut Chart -> Justification: Ideal for showing part-to-whole ratio (Correct vs Incorrect vs Skipped) with vibrant visual contrast.
- Data Point 2: Subtopic Mastery Breakdown -> Goal: Compare -> Chosen Visualization: Horizontal Bar Chart -> Justification: Allows clear ranking and multi-line label reading across 8 distinct knowledge categories.
- Data Point 3: Mastered vs Weak Concept Distribution -> Goal: Compare/Organize -> Chosen Visualization: Radar Chart -> Justification: Multi-dimensional comparison of learner profile against full competency matrix.
- Data Point 4: Basic Movement Type Performance -> Goal: Compare -> Chosen Visualization: Grouped Stacked Bar Chart -> Justification: Clearly displays score composition across Lokomotor, Non-lokomotor, and Manipulatif concepts.
- Data Point 5: Directional & Neurobiology Competency -> Goal: Inform/Compare -> Chosen Visualization: Polar Area Chart -> Justification: Visually highlights extreme contrasts between 0% directional knowledge and high reflex mastery.
-->

<!-- Confirmation: NEITHER Mermaid JS NOR SVG were used anywhere in the output. -->

    <header class="relative overflow-hidden border-b border-slate-800 bg-slate-900/80 py-8 backdrop-blur-md">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col items-start justify-between gap-6 md:flex-row md:items-center">
                <div>
                    <div class="mb-2 inline-flex items-center gap-2 rounded-full border border-indigo-500/30 bg-indigo-500/10 px-3 py-1 text-xs font-semibold text-indigo-400">
                        <span>Laporan Evaluasi Psikologi Perkembangan</span>
                    </div>
                    <h1 class="text-3xl font-extrabold tracking-tight text-white sm:text-4xl">
                        Perkembangan Fisik & Motorik Anak
                    </h1>
                    <p class="mt-2 text-base text-slate-400">
                        Visualisasi diagnostik hasil evaluasi kuis, pemetaan miskonsepsi, dan panduan penguatan konsep.
                    </p>
                </div>
                <div class="flex flex-wrap items-center gap-3">
                    <div class="rounded-xl border border-slate-800 bg-slate-800/60 px-4 py-3 text-right">
                        <span class="block text-xs uppercase tracking-wider text-slate-400">Tanggal Evaluasi</span>
                        <span class="text-sm font-bold text-slate-200">17 Oktober 2026</span>
                    </div>
                    <div class="rounded-xl border border-rose-500/30 bg-rose-500/10 px-4 py-3 text-right glow-rose">
                        <span class="block text-xs uppercase tracking-wider text-rose-300">Status Performa</span>
                        <span class="text-sm font-bold text-rose-400">Perlu Penguatan Konsep</span>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <main class="mx-auto mt-8 max-w-7xl px-4 sm:px-6 lg:px-8 space-y-8">

        <section class="grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-4">
            <div class="glass-card rounded-2xl p-6 glow-indigo">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-semibold text-slate-400">Akurasi Jawaban</span>
                    <span class="rounded-lg bg-indigo-500/20 p-2 text-indigo-400 text-xl">🎯</span>
                </div>
                <div class="mt-4 flex items-baseline gap-2">
                    <span class="text-4xl font-black text-indigo-400">46,7%</span>
                    <span class="text-xs text-slate-400">skor rata-rata</span>
                </div>
                <p class="mt-2 text-xs text-slate-400">14 dari 30 soal dijawab benar dengan presisi konsep.</p>
            </div>

            <div class="glass-card rounded-2xl p-6 glow-rose">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-semibold text-slate-400">Miskonsepsi / Salah</span>
                    <span class="rounded-lg bg-rose-500/20 p-2 text-rose-400 text-xl">⚠️</span>
                </div>
                <div class="mt-4 flex items-baseline gap-2">
                    <span class="text-4xl font-black text-rose-400">43,3%</span>
                    <span class="text-xs text-slate-400">13 soal salah</span>
                </div>
                <p class="mt-2 text-xs text-slate-400">Didominasi istilah yang tertukar dan klasifikasi gerak.</p>
            </div>

            <div class="glass-card rounded-2xl p-6">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-semibold text-slate-400">Soal Dilewati</span>
                    <span class="rounded-lg bg-amber-500/20 p-2 text-amber-400 text-xl">⏭️</span>
                </div>
                <div class="mt-4 flex items-baseline gap-2">
                    <span class="text-4xl font-black text-amber-400">10,0%</span>
                    <span class="text-xs text-slate-400">3 soal skipped</span>
                </div>
                <p class="mt-2 text-xs text-slate-400">Terjadi pada instrumen klinis dan dampak layar sentuh.</p>
            </div>

            <div class="glass-card rounded-2xl p-6 glow-emerald">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-semibold text-slate-400">Topik Terkuasai</span>
                    <span class="rounded-lg bg-emerald-500/20 p-2 text-emerald-400 text-xl">🏆</span>
                </div>
                <div class="mt-4 flex items-baseline gap-2">
                    <span class="text-4xl font-black text-emerald-400">2 / 8</span>
                    <span class="text-xs text-slate-400">subtopik 100%</span>
                </div>
                <p class="mt-2 text-xs text-slate-400">Refleks Primitif & Kematangan Biologis terkuasai sempurna.</p>
            </div>
        </section>

        <section class="grid grid-cols-1 gap-8 lg:grid-cols-3">
            <div class="glass-card rounded-2xl p-6 lg:col-span-1 flex flex-col justify-between">
                <div>
                    <h2 class="text-xl font-bold text-white mb-2">Komposisi Hasil Kuis</h2>
                    <p class="text-sm text-slate-300 mb-6">
                        Ringkasan distribusi 30 soal yang dievaluasi. Sebanyak 14 soal dijawab tepat, 13 soal mengalami miskonsepsi istilah, dan 3 soal dilewati karena belum menguasai instrumen spesifik.
                    </p>
                    <div class="chart-container">
                        <canvas id="overallChart"></canvas>
                    </div>
                </div>
                <div class="mt-6 rounded-xl bg-slate-900/60 p-4 border border-slate-800">
                    <div class="flex items-center justify-between text-xs text-slate-400 mb-1">
                        <span>Target Kelulusan Konsep</span>
                        <span class="font-bold text-indigo-400">75%</span>
                    </div>
                    <div class="w-full bg-slate-800 h-2.5 rounded-full overflow-hidden">
                        <div class="bg-indigo-500 h-2.5 rounded-full" style="width: 46.7%"></div>
                    </div>
                </div>
            </div>

            <div class="glass-card rounded-2xl p-6 lg:col-span-2">
                <h2 class="text-xl font-bold text-white mb-2">Profil Penguasaan Materi Per Subtopik</h2>
                <p class="text-sm text-slate-300 mb-6">
                    Grafik di bawah ini memetakan penguasaan peserta pada 8 area utama. Terlihat jurang pemisah yang tajam antara materi hafalan refleks (100%) dengan materi konseptual arah perkembangan dan teori motorik (0%).
                </p>
                <div class="chart-container">
                    <canvas id="subtopicChart"></canvas>
                </div>
            </div>
        </section>

        <section class="space-y-6">
            <div class="border-l-4 border-rose-500 pl-4 py-1">
                <h2 class="text-2xl font-bold text-white">Area Merah: Miskonsepsi Arah Perkembangan Fisik</h2>
                <p class="text-sm text-slate-400">Peserta mengalami kebingungan total (0% Benar) dalam membedakan dua prinsip utama arah perkembangan fisik.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div class="glass-card rounded-2xl p-6 border-l-4 border-indigo-500 relative">
                    <div class="absolute top-4 right-4 text-xs font-bold px-2.5 py-1 rounded-full bg-indigo-500/20 text-indigo-300">
                        Head-to-Tail
                    </div>
                    <h3 class="text-xl font-bold text-indigo-400 mb-2">Prinsip Cefalokaudal</h3>
                    <p class="text-sm text-slate-300 mb-4">
                        Arah pertumbuhan dan pengendalian motorik yang berkembang dari <strong>bagian atas tubuh (kepala/leher) menuju ke bawah (kaki)</strong>.
                    </p>
                    <div class="space-y-3 bg-slate-900/60 p-4 rounded-xl border border-slate-800">
                        <div class="flex items-start gap-3">
                            <span class="text-indigo-400 font-bold">✓</span>
                            <p class="text-xs text-slate-300"><strong class="text-white">Contoh Klinis:</strong> Bayi dapat menegakkan kepala dan mengontrol leher usia 3–4 bulan sebelum mampu mengontrol otot kaki untuk duduk atau berjalan.</p>
                        </div>
                        <div class="flex items-start gap-3 text-rose-400">
                            <span class="font-bold">✕</span>
                            <p class="text-xs"><strong class="text-rose-300">Miskonsepsi Jawaban Anda:</strong> Menjawab Proksimodistal saat ditanya tentang pengontrolan leher sebelum kaki.</p>
                        </div>
                    </div>
                </div>

                <div class="glass-card rounded-2xl p-6 border-l-4 border-cyan-500 relative">
                    <div class="absolute top-4 right-4 text-xs font-bold px-2.5 py-1 rounded-full bg-cyan-500/20 text-cyan-300">
                        Near-to-Far
                    </div>
                    <h3 class="text-xl font-bold text-cyan-400 mb-2">Prinsip Proksimodistal</h3>
                    <p class="text-sm text-slate-300 mb-4">
                        Arah pertumbuhan dari <strong>pusat/sumbu tubuh ke arah luar (ekstremitas)</strong>.
                    </p>
                    <div class="space-y-3 bg-slate-900/60 p-4 rounded-xl border border-slate-800">
                        <div class="flex items-start gap-3">
                            <span class="text-cyan-400 font-bold">✓</span>
                            <p class="text-xs text-slate-300"><strong class="text-white">Contoh Klinis:</strong> Bayi mengontrol gerakan bahu dan lengan terlebih dahulu sebelum mampu mengoordinasikan gerakan jemari tangan.</p>
                        </div>
                        <div class="flex items-start gap-3 text-rose-400">
                            <span class="font-bold">✕</span>
                            <p class="text-xs"><strong class="text-rose-300">Miskonsepsi Jawaban Anda:</strong> Menjawab Cefalokaudal saat ditanya mengenai pengontrolan bahu sebelum jemari.</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="glass-card rounded-2xl p-6">
                <h3 class="text-lg font-bold text-white mb-2">Perbandingan Kontras: Refleks Alami vs Konsep Arah Perkembangan</h3>
                <p class="text-sm text-slate-300 mb-4">
                    Visualisasi ini menunjukkan kontras performa antara pemahaman refleks bawaan lahir (Babinski, Moro, Rooting) yang dicapai sempurna 100%, dibanding pemahaman prinsip arah fisik yang bernilai 0%.
                </p>
                <div class="chart-container">
                    <canvas id="polarComparisonChart"></canvas>
                </div>
            </div>
        </section>

        <section class="space-y-6">
            <div class="border-l-4 border-indigo-500 pl-4 py-1">
                <h2 class="text-2xl font-bold text-white">Neurobiologi Otak & Fondasi Gerak</h2>
                <p class="text-sm text-slate-400">Penguasaan 75% pada fungsi struktur otak utama. Perlu perbaikan pada fungsi Korpus Kalosum.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="glass-card rounded-2xl p-5 border-t-4 border-emerald-500">
                    <div class="flex items-center justify-between mb-3">
                        <span class="text-2xl">🧠</span>
                        <span class="text-xs font-bold px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-400">100% Benar</span>
                    </div>
                    <h3 class="font-bold text-white text-lg">Cerebellum (Otak Kecil)</h3>
                    <p class="text-xs text-slate-300 mt-2">
                        Pusat koordinasi kehalusan gerakan, keseimbangan tubuh, dan postur. Memastikan gerakan berjalan dan melompat tidak kaku.
                    </p>
                </div>

                <div class="glass-card rounded-2xl p-5 border-t-4 border-emerald-500">
                    <div class="flex items-center justify-between mb-3">
                        <span class="text-2xl">⚡</span>
                        <span class="text-xs font-bold px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-400">100% Benar</span>
                    </div>
                    <h3 class="font-bold text-white text-lg">Korteks Motorik & Mielin</h3>
                    <p class="text-xs text-slate-300 mt-2">
                        Lobus frontalis merencanakan gerakan sukarela (voluntary), sementara pelapisan mielin mempercepat impuls saraf.
                    </p>
                </div>

                <div class="glass-card rounded-2xl p-5 border-t-4 border-rose-500 glow-rose">
                    <div class="flex items-center justify-between mb-3">
                        <span class="text-2xl">🌉</span>
                        <span class="text-xs font-bold px-2 py-0.5 rounded bg-rose-500/20 text-rose-400">0% Salah</span>
                    </div>
                    <h3 class="font-bold text-white text-lg">Korpus Kalosum</h3>
                    <p class="text-xs text-slate-300 mt-2">
                        Jembatan serabut saraf penghubung hemisfer otak kiri dan kanan. Sangat krusial untuk <strong>koordinasi bilateral</strong> (kedua sisi tubuh).
                    </p>
                </div>
            </div>
        </section>

        <section class="grid grid-cols-1 lg:grid-cols-2 gap-8">
            <div class="glass-card rounded-2xl p-6">
                <h2 class="text-xl font-bold text-white mb-2">Klasifikasi Gerak Dasar</h2>
                <p class="text-sm text-slate-300 mb-6">
                    Evaluasi menunjukkan peserta sering tertukar antara gerak Non-lokomotor (di tempat) dan Manipulatif (menggunakan objek).
                </p>
                <div class="chart-container">
                    <canvas id="movementChart"></canvas>
                </div>
                <div class="mt-6 space-y-2 text-xs text-slate-300">
                    <div class="flex items-center justify-between p-2 rounded bg-slate-900/60">
                        <span class="font-semibold text-emerald-400">Lokomotor (Berpindah):</span>
                        <span>Berlari, melompat, memanjat</span>
                    </div>
                    <div class="flex items-center justify-between p-2 rounded bg-slate-900/60">
                        <span class="font-semibold text-rose-400">Non-lokomotor (Di tempat):</span>
                        <span>Membungkuk, memutar pinggang</span>
                    </div>
                    <div class="flex items-center justify-between p-2 rounded bg-slate-900/60">
                        <span class="font-semibold text-amber-400">Manipulatif (Objek luar):</span>
                        <span>Melempar, menendang, menangkap</span>
                    </div>
                </div>
            </div>

            <div class="glass-card rounded-2xl p-6">
                <h2 class="text-xl font-bold text-white mb-2">Motorik Halus & Tahap Grafomotor</h2>
                <p class="text-sm text-slate-300 mb-4">
                    Evolusi pola menggenggam dan menggambar anak usia dini.
                </p>
                <div class="space-y-4">
                    <div class="p-4 rounded-xl bg-slate-900/60 border border-slate-800">
                        <h3 class="font-bold text-indigo-400 text-sm">1. Transisi Pola Menggenggam (Grasp)</h3>
                        <div class="mt-2 grid grid-cols-3 gap-2 text-center text-xs">
                            <div class="p-2 rounded bg-slate-800 border border-slate-700">
                                <span class="block font-bold text-slate-200">Palmar</span>
                                <span class="text-[10px] text-slate-400">Seluruh telapak</span>
                            </div>
                            <div class="p-2 rounded bg-slate-800 border border-indigo-500/50 text-indigo-300">
                                <span class="block font-bold">Pincer (8-12 bln)</span>
                                <span class="text-[10px]">Ibu jari & telunjuk</span>
                            </div>
                            <div class="p-2 rounded bg-slate-800 border border-slate-700">
                                <span class="block font-bold text-slate-200">Tripod</span>
                                <span class="text-[10px] text-slate-400">3 jari alat tulis</span>
                            </div>
                        </div>
                    </div>

                    <div class="p-4 rounded-xl bg-slate-900/60 border border-slate-800">
                        <h3 class="font-bold text-amber-400 text-sm">2. Tahap Gambar Tadpole Figure (Usia 4–5 Thn)</h3>
                        <p class="text-xs text-slate-300 mt-1">
                            Anak menggabungkan lingkaran dan garis untuk melambangkan sosok manusia sederhana (kepala bersambung garis tangan/kaki). Termasuk dalam <strong>Tahap Desain & Gambar Representatif</strong>.
                        </p>
                    </div>

                    <div class="p-4 rounded-xl bg-rose-500/10 border border-rose-500/30">
                        <h3 class="font-bold text-rose-400 text-sm">3. Analisis Dampak Touchscreen / Swiping</h3>
                        <p class="text-xs text-slate-300 mt-1">
                            Layar kaca tidak memiliki resistensi mekanis 3D. Mengusap layar berlebihan tidak melatih kekuatan genggaman otot pergelangan tangan dan presisi <i>tripod grasp</i>.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <section class="glass-card rounded-2xl p-6">
            <h2 class="text-xl font-bold text-white mb-2">Teori Motorik & Persepsi Spasial vs Tubuh</h2>
            <p class="text-sm text-slate-300 mb-6">
                Subtopik persepsi memiliki tingkat kesalahan 100%. Berikut adalah diferensiasi utama yang harus diingat.
            </p>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="p-4 rounded-xl bg-slate-900/80 border border-slate-800">
                    <span class="text-xs font-bold text-amber-400 uppercase tracking-wider block mb-1">Teori Perkembangan</span>
                    <h3 class="font-bold text-white text-base">Dynamic Systems Theory</h3>
                    <p class="text-xs text-slate-400 mt-2">
                        Dikembangkan oleh <strong>Esther Thelen</strong>. Gerakan bukan sekadar instruksi genetik pasif, melainkan lahir dari interaksi aktif dinamis antara tubuh anak, motivasi, tugas, dan lingkungan.
                    </p>
                </div>

                <div class="p-4 rounded-xl bg-slate-900/80 border border-slate-800">
                    <span class="text-xs font-bold text-cyan-400 uppercase tracking-wider block mb-1">Persepsi Objek</span>
                    <h3 class="font-bold text-white text-base">Spatial Awareness</h3>
                    <p class="text-xs text-slate-400 mt-2">
                        Kesadaran mengenai posisi dan keberadaan tubuh <strong>relatif terhadap ruang dan objek di luar diri</strong>.
                    </p>
                </div>

                <div class="p-4 rounded-xl bg-slate-900/80 border border-slate-800">
                    <span class="text-xs font-bold text-indigo-400 uppercase tracking-wider block mb-1">Persepsi Internal</span>
                    <h3 class="font-bold text-white text-base">Body Awareness</h3>
                    <p class="text-xs text-slate-400 mt-2">
                        Pemahaman anak mengenai <strong>bagian-bagian tubuhnya sendiri</strong>, fungsi anatomi, dan keterbatasan fisiknya.
                    </p>
                </div>
            </div>
        </section>

        <section class="space-y-6">
            <div class="border-l-4 border-amber-500 pl-4 py-1">
                <h2 class="text-2xl font-bold text-white">Gangguan Klinis & Instrumen Asesmen</h2>
                <p class="text-sm text-slate-400">Membedakan diagnosis klinis dan alat evaluasi tumbuh kembang anak usia dini.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
                <div class="p-5 rounded-2xl bg-slate-800/80 border border-slate-700">
                    <span class="text-xs font-bold text-rose-400">Diagnosis 1</span>
                    <h3 class="font-bold text-white text-lg mt-1">Disprakasia (DCD)</h3>
                    <p class="text-xs text-slate-300 mt-2">
                        Gangguan koordinasi dan perencanaan motorik (<i>motor planning</i>) tanpa adanya kerusakan neurologis mayor.
                    </p>
                </div>

                <div class="p-5 rounded-2xl bg-slate-800/80 border border-slate-700">
                    <span class="text-xs font-bold text-rose-400">Diagnosis 2</span>
                    <h3 class="font-bold text-white text-lg mt-1">Cerebral Palsy (CP)</h3>
                    <p class="text-xs text-slate-300 mt-2">
                        Gangguan gerak dan postur akibat <strong>kerusakan non-progresif pada jaringan otak</strong> yang sedang berkembang.
                    </p>
                </div>

                <div class="p-5 rounded-2xl bg-slate-800/80 border border-slate-700">
                    <span class="text-xs font-bold text-amber-400">Diagnosis 3</span>
                    <h3 class="font-bold text-white text-lg mt-1">Hypotonia</h3>
                    <p class="text-xs text-slate-300 mt-2">
                        Kondisi tonus otot yang sangat rendah, lemas, atau flaksid (sering dikenal dengan istilah <i>floppy baby</i>).
                    </p>
                </div>

                <div class="p-5 rounded-2xl bg-slate-800/80 border border-slate-700">
                    <span class="text-xs font-bold text-emerald-400">Instrumen Asesmen</span>
                    <h3 class="font-bold text-white text-lg mt-1">PDMS-2 vs KPSP</h3>
                    <p class="text-xs text-slate-300 mt-2">
                        <strong>KPSP:</strong> Skrining praktis dasar di Indonesia.<br>
                        <strong>PDMS-2:</strong> Evaluasi motorik mendalam (0-5 tahun).
                    </p>
                </div>
            </div>
        </section>

        <section class="glass-card rounded-2xl p-6 border border-indigo-500/30 glow-indigo">
            <h2 class="text-xl font-bold text-white mb-4">Langkah Strategis Perbaikan (Next Steps Roadmap)</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="flex items-start gap-4">
                    <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-indigo-500 text-white font-bold">1</div>
                    <div>
                        <h3 class="font-bold text-white text-sm">Review Flashcards Target</h3>
                        <p class="text-xs text-slate-400 mt-1">
                            Fokus pada kartu berlabel <code class="text-rose-400 bg-rose-500/10 px-1 rounded">NEEDS_REVIEW</code> khususnya Cefalokaudal vs Proksimodistal.
                        </p>
                    </div>
                </div>

                <div class="flex items-start gap-4">
                    <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-indigo-500 text-white font-bold">2</div>
                    <div>
                        <h3 class="font-bold text-white text-sm">Tabel Komparasi Gerak</h3>
                        <p class="text-xs text-slate-400 mt-1">
                            Pelajari kembali pemisahan gerak Non-lokomotor vs Manipulatif dan tahapan grafomotor pada Panduan Belajar.
                        </p>
                    </div>
                </div>

                <div class="flex items-start gap-4">
                    <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-indigo-500 text-white font-bold">3</div>
                    <div>
                        <h3 class="font-bold text-white text-sm">Simulasi Soal Ulang</h3>
                        <p class="text-xs text-slate-400 mt-1">
                            Ulangi kuis pada subtopik di bawah 50% hingga mencapai akurasi minimal 80%.
                        </p>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <footer class="mt-12 border-t border-slate-800 bg-slate-900/50 py-6 text-center text-xs text-slate-500">
        <p>Infografis SPA Evaluasi Perkembangan Fisik & Motorik Anak • Dibuat menggunakan Chart.js & Tailwind CSS</p>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function () {
            
            const overallCtx = document.getElementById('overallChart').getContext('2d');
            new Chart(overallCtx, {
                type: 'doughnut',
                data: {
                    labels: ['Benar', 'Salah', ['Dilewati', '(Skipped)']],
                    datasets: [{
                        data: [14, 13, 3],
                        backgroundColor: ['#10b981', '#f43f5e', '#f59e0b'],
                        borderWidth: 2,
                        borderColor: '#1e293b'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: { color: '#94a3b8', font: { family: 'Plus Jakarta Sans', size: 11 } }
                        },
                        tooltip: {
                            callbacks: {
                                title: function(tooltipItems) {
                                    const item = tooltipItems[0];
                                    let label = item.chart.data.labels[item.dataIndex];
                                    if (Array.isArray(label)) {
                                        return label.join(' ');
                                    } else {
                                        return label;
                                    }
                                }
                            }
                        }
                    }
                }
            });

            const subtopicCtx = document.getElementById('subtopicChart').getContext('2d');
            new Chart(subtopicCtx, {
                type: 'bar',
                data: {
                    labels: [
                        ['Refleks Primitif', 'Bayi'],
                        ['Kematangan Biologis', '& Alat Bantu'],
                        ['Neurobiologi', 'Otak'],
                        ['Gangguan &', 'Asesmen Motorik'],
                        ['Kategori Gerak', 'Dasar'],
                        ['Motorik Halus &', 'Grafomotor'],
                        ['Arah Perkembangan', 'Fisik'],
                        ['Persepsi & Teori', 'Motorik']
                    ],
                    datasets: [{
                        label: 'Tingkat Penguasaan (%)',
                        data: [100, 100, 75, 40, 33.3, 25, 0, 0],
                        backgroundColor: [
                            '#10b981', '#10b981', '#6366f1', '#f59e0b',
                            '#f59e0b', '#f43f5e', '#f43f5e', '#f43f5e'
                        ],
                        borderRadius: 6
                    }]
                },
                options: {
                    indexAxis: 'y',
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        x: {
                            max: 100,
                            ticks: { color: '#94a3b8', font: { family: 'Plus Jakarta Sans' } },
                            grid: { color: 'rgba(255, 255, 255, 0.05)' }
                        },
                        y: {
                            ticks: { color: '#f8fafc', font: { family: 'Plus Jakarta Sans', size: 10 } },
                            grid: { display: false }
                        }
                    },
                    plugins: {
                        legend: { display: false },
                        tooltip: {
                            callbacks: {
                                title: function(tooltipItems) {
                                    const item = tooltipItems[0];
                                    let label = item.chart.data.labels[item.dataIndex];
                                    if (Array.isArray(label)) {
                                        return label.join(' ');
                                    } else {
                                        return label;
                                    }
                                }
                            }
                        }
                    }
                }
            });

            const polarCtx = document.getElementById('polarComparisonChart').getContext('2d');
            new Chart(polarCtx, {
                type: 'polarArea',
                data: {
                    labels: [
                        ['Refleks Primitif', '(100% Benar)'],
                        ['Arah Perkembangan', '(0% Benar)'],
                        ['Fungsi Cerebellum', '(100% Benar)'],
                        ['Persepsi Spasial', '(0% Benar)']
                    ],
                    datasets: [{
                        data: [100, 5, 100, 5],
                        backgroundColor: [
                            'rgba(16, 185, 129, 0.7)',
                            'rgba(244, 63, 94, 0.7)',
                            'rgba(99, 102, 241, 0.7)',
                            'rgba(245, 158, 11, 0.7)'
                        ],
                        borderWidth: 1,
                        borderColor: '#1e293b'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        r: {
                            ticks: { display: false },
                            grid: { color: 'rgba(255, 255, 255, 0.1)' }
                        }
                    },
                    plugins: {
                        legend: {
                            position: 'right',
                            labels: { color: '#94a3b8', font: { family: 'Plus Jakarta Sans', size: 10 } }
                        },
                        tooltip: {
                            callbacks: {
                                title: function(tooltipItems) {
                                    const item = tooltipItems[0];
                                    let label = item.chart.data.labels[item.dataIndex];
                                    if (Array.isArray(label)) {
                                        return label.join(' ');
                                    } else {
                                        return label;
                                    }
                                }
                            }
                        }
                    }
                }
            });

            const movementCtx = document.getElementById('movementChart').getContext('2d');
            new Chart(movementCtx, {
                type: 'bar',
                data: {
                    labels: [
                        ['Gerak Lokomotor', '(Berpindah)'],
                        ['Gerak Non-lokomotor', '(Di Tempat)'],
                        ['Gerak Manipulatif', '(Pengendalian Objek)']
                    ],
                    datasets: [
                        {
                            label: 'Benar',
                            data: [2, 0, 0],
                            backgroundColor: '#10b981'
                        },
                        {
                            label: 'Salah',
                            data: [0, 1, 1],
                            backgroundColor: '#f43f5e'
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        x: {
                            stacked: true,
                            ticks: { color: '#94a3b8', font: { family: 'Plus Jakarta Sans', size: 10 } },
                            grid: { display: false }
                        },
                        y: {
                            stacked: true,
                            ticks: { color: '#94a3b8', stepSize: 1 },
                            grid: { color: 'rgba(255, 255, 255, 0.05)' }
                        }
                    },
                    plugins: {
                        legend: {
                            labels: { color: '#94a3b8', font: { family: 'Plus Jakarta Sans', size: 11 } }
                        },
                        tooltip: {
                            callbacks: {
                                title: function(tooltipItems) {
                                    const item = tooltipItems[0];
                                    let label = item.chart.data.labels[item.dataIndex];
                                    if (Array.isArray(label)) {
                                        return label.join(' ');
                                    } else {
                                        return label;
                                    }
                                }
                            }
                        }
                    }
                }
            });

        });
    </script>
</body>
</html>
```
