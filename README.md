<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


    { "en": "Apa Fungsi Resistor Dalam Rangkaian?", "id": "Membatasi Aliran Arus Listrik." },
    { "en": "Apa Fungsi Kapasitor Dalam Rangkaian?", "id": "Menyimpan Energi Dalam Medan Listrik." },
    { "en": "Apa Fungsi Induktor Dalam Rangkaian?", "id": "Menyimpan Energi Dalam Medan Magnet." },
    { "en": "Resistor Adalah Elemen Pasif Atau Aktif?", "id": "Resistor Adalah Elemen Pasif." },
    { "en": "Kapasitor Adalah Elemen Pasif Atau Aktif?", "id": "Kapasitor Adalah Elemen Pasif." },
    { "en": "Induktor Adalah Elemen Pasif Atau Aktif?", "id": "Induktor Adalah Elemen Pasif." },
    { "en": "Apa Satuan Dari Resistansi?", "id": "Ohm (Ω)." },
    { "en": "Apa Satuan Dari Kapasitansi?", "id": "Farad (F)." },
    { "en": "Apa Satuan Dari Induktansi?", "id": "Henry (H)." },
    { "en": "Apa Itu Rangkaian RC?", "id": "Rangkaian Yang Terdiri Dari Resistor Dan Kapasitor." },
    { "en": "Apa Itu Rangkaian RL?", "id": "Rangkaian Yang Terdiri Dari Resistor Dan Induktor." },
    { "en": "Apa Itu Rangkaian RLC?", "id": "Rangkaian Yang Terdiri Dari Resistor, Induktor, Kapasitor." },
    { "en": "Apa Itu Konstanta Waktu?", "id": "Ukuran Kecepatan Respon Rangkaian." },
    { "en": "Apa Simbol Untuk Konstanta Waktu?", "id": "Tau (τ)." },
    { "en": "Bagaimana Rumus Konstanta Waktu Rangkaian RC?", "id": "τ = R * C." },
    { "en": "Bagaimana Rumus Konstanta Waktu Rangkaian RL?", "id": "τ = L / R." },
    { "en": "Apa Yang Terjadi Pada Kapasitor Saat Pengisian?", "id": "Tegangan Pada Kapasitor Meningkat." },
    { "en": "Apa Yang Terjadi Pada Kapasitor Saat Pengosongan?", "id": "Tegangan Pada Kapasitor Menurun." },
    { "en": "Berapa Tegangan Kapasitor Setelah Satu Tau Pengisian?", "id": "Sekitar 63.2 Persen Tegangan Maksimal." },
    { "en": "Berapa Tegangan Kapasitor Setelah Lima Tau Pengisian?", "id": "Hampir Dianggap Terisi Penuh." },
    { "en": "Apa Yang Terjadi Pada Arus Induktor Saat Energi Tumbuh?", "id": "Arus Pada Induktor Meningkat." },
    { "en": "Apa Yang Terjadi Pada Arus Induktor Saat Energi Meluruh?", "id": "Arus Pada Induktor Menurun." },
    { "en": "Berapa Arus Induktor Setelah Satu Tau?", "id": "Sekitar 63.2 Persen Arus Maksimal." },
    { "en": "Berapa Arus Induktor Setelah Lima Tau?", "id": "Hampir Mencapai Arus Maksimal." },
    { "en": "Apa Yang Dilawan Oleh Induktor?", "id": "Perubahan Arus Yang Melewatinya." },
    { "en": "Apa Yang Dilawan Oleh Kapasitor?", "id": "Perubahan Tegangan Di Antaranya." },
    { "en": "Bagaimana Perilaku Kapasitor Pada Arus DC Keadaan Tunak?", "id": "Seperti Rangkaian Terbuka (Open Circuit)." },
    { "en": "Bagaimana Perilaku Induktor Pada Arus DC Keadaan Tunak?", "id": "Seperti Rangkaian Pendek (Short Circuit)." },
    { "en": "Apa Itu Respon Transien?", "id": "Respon Sementara Rangkaian Terhadap Perubahan." },
    { "en": "Apa Itu Respon Keadaan Tunak (Steady-State)?", "id": "Perilaku Rangkaian Setelah Waktu Yang Lama." },
    { "en": "Rangkaian Orde Berapa Rangkaian RC?", "id": "Rangkaian Orde Pertama." },
    { "en": "Rangkaian Orde Berapa Rangkaian RL?", "id": "Rangkaian Orde Pertama." },
    { "en": "Rangkaian Orde Berapa Rangkaian RLC?", "id": "Rangkaian Orde Kedua." },
    { "en": "Apa Bentuk Persamaan Diferensial Rangkaian Orde Pertama?", "id": "Persamaan Diferensial Linear Orde Pertama." },
    { "en": "Apa Bentuk Persamaan Diferensial Rangkaian Orde Kedua?", "id": "Persamaan Diferensial Linear Orde Kedua." },
    { "en": "Apa Itu Respon Alami (Natural Response)?", "id": "Respon Rangkaian Tanpa Sumber Eksternal." },
    { "en": "Apa Penyebab Respon Alami?", "id": "Energi Awal Yang Tersimpan." },
    { "en": "Apa Itu Respon Paksa (Forced Response)?", "id": "Respon Rangkaian Karena Sumber Eksternal." },
    { "en": "Apa Itu Respon Tangga (Step Response)?", "id": "Respon Rangkaian Terhadap Input Fungsi Tangga." },
    { "en": "Respon Total Rangkaian Adalah Jumlah Dari?", "id": "Respon Alami Dan Respon Paksa." },
    { "en": "Apa Yang Terjadi Pada Energi Di Resistor?", "id": "Diubah Menjadi Panas (Disipasi)." },
    { "en": "Energi Dalam Kapasitor Disimpan Dalam Bentuk Apa?", "id": "Medan Listrik." },
    { "en": "Energi Dalam Induktor Disimpan Dalam Bentuk Apa?", "id": "Medan Magnet." },
    { "en": "Rumus Energi Kapasitor Adalah?", "id": "Setengah C Dikalikan V Kuadrat." },
    { "en": "Rumus Energi Induktor Adalah?", "id": "Setengah L Dikalikan I Kuadrat." },
    { "en": "Arus Apa Yang Mengalir Saat Kapasitor Terisi Penuh?", "id": "Arus Berhenti Mengalir (Nol)." },
    { "en": "Tegangan Apa Di Induktor Saat Arus Stabil?", "id": "Tegangan Menjadi Nol." },
    { "en": "Apa Itu Rangkaian RLC Seri?", "id": "R, L, Dan C Dihubungkan Secara Seri." },
    { "en": "Apa Itu Rangkaian RLC Paralel?", "id": "R, L, Dan C Dihubungkan Secara Paralel." },
    { "en": "Apa Itu Redaman (Damping)?", "id": "Efek Disipasi Energi Dalam Rangkaian." },
    { "en": "Elemen Apa Yang Menyebabkan Redaman?", "id": "Resistor." },
    { "en": "Apa Itu Respon Overdamped (Redaman Berlebih)?", "id": "Respon Lambat Tanpa Osilasi." },
    { "en": "Apa Itu Respon Critically Damped (Redaman Kritis)?", "id": "Respon Tercepat Tanpa Osilasi." },
    { "en": "Apa Itu Respon Underdamped (Redaman Kurang)?", "id": "Respon Yang Berosilasi Sebelum Stabil." },
    { "en": "Tipe Respon RLC Ditentukan Oleh Apa?", "id": "Nilai R, L, Dan C." },
    { "en": "Apa Itu Frekuensi Resonansi?", "id": "Frekuensi Di Mana Rangkaian Berosilasi Bebas." },
    { "en": "Apa Yang Terjadi Pada Rangkaian RLC Saat Resonansi?", "id": "Impedansi Menjadi Minimum Atau Maksimum." },
    { "en": "Kondisi Apa Yang Terjadi Pada Respon Underdamped?", "id": "Osilasi Terjadi." },
    { "en": "Kondisi Apa Yang Terjadi Pada Respon Overdamped?", "id": "Tidak Ada Osilasi." },
    { "en": "Apa Peran Resistor Di Rangkaian RLC?", "id": "Mengontrol Tingkat Redaman." },
    { "en": "Apakah Kapasitor Memblokir Arus DC?", "id": "Ya, Setelah Terisi Penuh." },
    { "en": "Apakah Induktor Melewatkan Arus DC?", "id": "Ya, Seperti Kawat Biasa." },
    { "en": "Apa Reaktansi Kapasitif Itu?", "id": "Hambatan Kapasitor Terhadap Arus AC." },
    { "en": "Apa Reaktansi Induktif Itu?", "id": "Hambatan Induktor Terhadap Arus AC." },
    { "en": "Bagaimana Reaktansi Kapasitif Berubah Dengan Frekuensi?", "id": "Berkurang Jika Frekuensi Naik." },
    { "en": "Bagaimana Reaktansi Induktif Berubah Dengan Frekuensi?", "id": "Meningkat Jika Frekuensi Naik." },
    { "en": "Apa Itu Impedansi?", "id": "Total Hambatan Terhadap Arus AC." },
    { "en": "Impedansi Adalah Kombinasi Dari Apa?", "id": "Resistansi Dan Reaktansi." },
    { "en": "Apa Satuan Reaktansi?", "id": "Ohm (Ω)." },
    { "en": "Apa Satuan Impedansi?", "id": "Ohm (Ω)." },
    { "en": "Apa Itu Rangkaian Orde Nol?", "id": "Rangkaian Murni Resistif." },
    { "en": "Konstanta Waktu Menunjukkan Waktu Untuk Mencapai Berapa Persen?", "id": "Enam Puluh Tiga Koma Dua Persen." },
    { "en": "Tegangan Pada Kapasitor Bisa Berubah Seketika?", "id": "Tidak, Tegangan Kapasitor Kontinu." },
    { "en": "Arus Pada Induktor Bisa Berubah Seketika?", "id": "Tidak, Arus Induktor Kontinu." },
    { "en": "Apa Itu Kondisi Awal Rangkaian?", "id": "Tegangan Atau Arus Tepat Sebelum Perubahan." },
    { "en": "Mengapa Kondisi Awal Penting?", "id": "Menentukan Respon Transien Rangkaian." },
    { "en": "Rangkaian RC Digunakan Sebagai Apa?", "id": "Filter Atau Rangkaian Pewaktu." },
    { "en": "Rangkaian RL Digunakan Sebagai Apa?", "id": "Filter Atau Penyimpan Arus." },
    { "en": "Rangkaian RLC Digunakan Sebagai Apa?", "id": "Filter, Osilator, Atau Rangkaian Tuning." },
    { "en": "Apa Itu Filter Lolos-Rendah (Low-Pass Filter)?", "id": "Melewatkan Frekuensi Rendah, Menghalangi Frekuensi Tinggi." },
    { "en": "Rangkaian RC Bisa Jadi Filter Apa?", "id": "Filter Lolos-Rendah Atau Lolos-Tinggi." },
    { "en": "Apa Itu Filter Lolos-Tinggi (High-Pass Filter)?", "id": "Melewatkan Frekuensi Tinggi, Menghalangi Frekuensi Rendah." },
    { "en": "Apa Itu Osilator?", "id": "Rangkaian Yang Menghasilkan Gelombang Periodik." },
    { "en": "Apa Itu Faktor Redaman (Damping Factor)?", "id": "Parameter Yang Menentukan Tipe Respon." },
    { "en": "Apa Simbol Faktor Redaman?", "id": "Alpha (α)." },
    { "en": "Apa Itu Frekuensi Sudut Alami Tak Teredam?", "id": "Frekuensi Osilasi Tanpa Redaman." },
    { "en": "Apa Simbol Frekuensi Sudut Alami?", "id": "Omega Nol (ω₀)." },
    { "en": "Kondisi Overdamped Terjadi Saat?", "id": "Alpha Lebih Besar Dari Omega Nol." },
    { "en": "Kondisi Critically Damped Terjadi Saat?", "id": "Alpha Sama Dengan Omega Nol." },
    { "en": "Kondisi Underdamped Terjadi Saat?", "id": "Alpha Lebih Kecil Dari Omega Nol." },
    { "en": "Di Mana Energi Disimpan Dalam Rangkaian RL?", "id": "Di Dalam Induktor." },
    { "en": "Di Mana Energi Disimpan Dalam Rangkaian RC?", "id": "Di Dalam Kapasitor." },
    { "en": "Di Mana Energi Berpindah Dalam Rangkaian RLC Underdamped?", "id": "Antara Kapasitor Dan Induktor." },
    { "en": "Elemen Apa Yang Selalu Membuang Energi?", "id": "Resistor." },
    { "en": "Apa Yang Terjadi Setelah Lima Konstanta Waktu?", "id": "Rangkaian Mencapai Keadaan Tunak." },
    { "en": "Apakah Tegangan Resistor Bisa Berubah Seketika?", "id": "Ya, Bisa Berubah Seketika." },
    { "en": "Apakah Arus Kapasitor Bisa Berubah Seketika?", "id": "Ya, Bisa Berubah Seketika." },
    { "en": "Apakah Tegangan Induktor Bisa Berubah Seketika?", "id": "Ya, Bisa Berubah Seketika." },
    { "en": "Apa Itu Respon Lengkap Rangkaian?", "id": "Jumlah Respon Alami Dan Respon Paksa." },
    { "en": "Apa Yang Menentukan Respon Alami?", "id": "Karakteristik Internal Rangkaian (R, L, C)." },
    { "en": "Apa Yang Menentukan Respon Paksa?", "id": "Bentuk Sumber Eksitasi Eksternal." },
    { "en": "Bagaimana Arus Mengalir Dalam Kapasitor?", "id": "Pergerakan Medan Listrik Antar Pelat." },
    { "en": "Apa Itu Dielektrik Dalam Kapasitor?", "id": "Bahan Isolator Di Antara Pelat Kapasitor." },
    { "en": "Apa Fungsi Inti Dalam Induktor?", "id": "Memperkuat Medan Magnet Yang Dihasilkan." },
    { "en": "Apa Hubungan Tegangan Dan Arus Di Resistor?", "id": "Sebanding Dan Sefasa (Hukum Ohm)." },
    { "en": "Apa Hubungan Arus Dan Tegangan Di Kapasitor?", "id": "Arus Mendahului Tegangan 90 Derajat." },
    { "en": "Apa Hubungan Tegangan Dan Arus Di Induktor?", "id": "Tegangan Mendahului Arus 90 Derajat." },
    { "en": "Apa Itu Fasor?", "id": "Representasi Bilangan Kompleks Dari Gelombang Sinusoidal." },
    { "en": "Mengapa Fasor Digunakan Dalam Analisis AC?", "id": "Menyederhanakan Perhitungan Rangkaian AC." },
    { "en": "Apa Itu Reaktansi?", "id": "Bagian Imajiner Dari Impedansi." },
    { "en": "Apakah Resistor Memiliki Reaktansi?", "id": "Tidak, Reaktansi Resistor Adalah Nol." },
    { "en": "Reaktansi Apa Yang Dimiliki Kapasitor?", "id": "Reaktansi Kapasitif (Xc)." },
    { "en": "Reaktansi Apa Yang Dimiliki Induktor?", "id": "Reaktansi Induktif (Xl)." },
    { "en": "Rumus Reaktansi Kapasitif Adalah?", "id": "Xc = 1 / (ωC)." },
    { "en": "Rumus Reaktansi Induktif Adalah?", "id": "Xl = ωL." },
    { "en": "Pada Frekuensi Nol (DC), Berapa Nilai Xc?", "id": "Tak Terhingga (Rangkaian Terbuka)." },
    { "en": "Pada Frekuensi Nol (DC), Berapa Nilai Xl?", "id": "Nol (Hubung Singkat)." },
    { "en": "Pada Frekuensi Sangat Tinggi, Berapa Nilai Xc?", "id": "Mendekati Nol (Hubung Singkat)." },
    { "en": "Pada Frekuensi Sangat Tinggi, Berapa Nilai Xl?", "id": "Mendekati Tak Terhingga (Rangkaian Terbuka)." },
    { "en": "Apa Rumus Impedansi Total RLC Seri?", "id": "Z = R + j(Xl - Xc)." },
    { "en": "Apa Itu Sudut Fasa?", "id": "Perbedaan Fasa Antara Tegangan Dan Arus." },
    { "en": "Rangkaian Disebut Induktif Jika?", "id": "Reaktansi Induktif Lebih Besar Dari Kapasitif." },
    { "en": "Rangkaian Disebut Kapasitif Jika?", "id": "Reaktansi Kapasitif Lebih Besar Dari Induktif." },
    { "en": "Rangkaian Disebut Resistif Jika?", "id": "Reaktansi Induktif Sama Dengan Kapasitif." },
    { "en": "Kapan Terjadi Resonansi Seri?", "id": "Ketika Xl Sama Dengan Xc." },
    { "en": "Apa Yang Terjadi Pada Impedansi Saat Resonansi Seri?", "id": "Impedansi Mencapai Nilai Minimum (Z=R)." },
    { "en": "Apa Yang Terjadi Pada Arus Saat Resonansi Seri?", "id": "Arus Mencapai Nilai Maksimum." },
    { "en": "Apa Rumus Frekuensi Resonansi (ω₀)?", "id": "ω₀ = 1 / √(LC)." },
    { "en": "Apa Itu Faktor Kualitas (Q Factor)?", "id": "Ukuran Ketajaman Kurva Resonansi." },
    { "en": "Faktor Q Tinggi Berarti Apa?", "id": "Resonansi Sangat Tajam Dan Selektif." },
    { "en": "Faktor Q Rendah Berarti Apa?", "id": "Resonansi Lebar Dan Kurang Selektif." },
    { "en": "Apa Itu Lebar Pita (Bandwidth)?", "id": "Rentang Frekuensi Di Mana Daya Setengah Maksimum." },
    { "en": "Apa Hubungan Q Dan Bandwidth?", "id": "Berbanding Terbalik (Q Tinggi, Bandwidth Sempit)." },
    { "en": "Bagaimana Kondisi Awal Kapasitor Tak Bermuatan?", "id": "Tegangan Awalnya Adalah Nol." },
    { "en": "Bagaimana Kondisi Awal Induktor Tanpa Arus?", "id": "Arus Awalnya Adalah Nol." },
    { "en": "Apa Itu Sumber DC?", "id": "Sumber Dengan Tegangan Atau Arus Konstan." },
    { "en": "Apa Itu Sumber AC?", "id": "Sumber Dengan Tegangan Atau Arus Berubah-ubah." },
    { "en": "Respon Transien Terjadi Pada Rangkaian Apa?", "id": "Rangkaian Dengan Elemen Penyimpan Energi." },
    { "en": "Berapa Lama Respon Transien Berlangsung?", "id": "Sekitar Lima Kali Konstanta Waktu." },
    { "en": "Apa Bentuk Gelombang Respon Alami Rangkaian Orde Pertama?", "id": "Eksponensial Meluruh." },
    { "en": "Apa Bentuk Gelombang Respon Alami Rangkaian RLC Underdamped?", "id": "Sinusoidal Teredam." },
    { "en": "Apa Akar Persamaan Karakteristik Untuk Rangkaian Overdamped?", "id": "Dua Akar Riil Berbeda." },
    { "en": "Apa Akar Persamaan Karakteristik Untuk Rangkaian Critically Damped?", "id": "Dua Akar Riil Kembar." },
    { "en": "Apa Akar Persamaan Karakteristik Untuk Rangkaian Underdamped?", "id": "Dua Akar Kompleks Konjugat." },
    { "en": "Faktor Redaman (α) Untuk RLC Seri?", "id": "α = R / (2L)." },
    { "en": "Faktor Redaman (α) Untuk RLC Paralel?", "id": "α = 1 / (2RC)." },
    { "en": "ω₀ Untuk RLC Seri Dan Paralel Sama?", "id": "Ya, Keduanya 1 / √(LC)." },
    { "en": "Apa Itu Admitansi (Y)?", "id": "Kebalikan Dari Impedansi (Y = 1/Z)." },
    { "en": "Apa Satuan Admitansi?", "id": "Siemens (S)." },
    { "en": "Admitansi Terdiri Dari Apa Saja?", "id": "Konduktansi (G) Dan Suseptansi (B)." },
    { "en": "Apa Itu Konduktansi (G)?", "id": "Bagian Riil Dari Admitansi." },
    { "en": "Apa Itu Suseptansi (B)?", "id": "Bagian Imajiner Dari Admitansi." },
    { "en": "Kapan Resonansi Paralel Terjadi?", "id": "Ketika Suseptansi Total Sama Dengan Nol." },
    { "en": "Apa Yang Terjadi Pada Impedansi Saat Resonansi Paralel?", "id": "Impedansi Mencapai Nilai Maksimum." },
    { "en": "Apa Yang Terjadi Pada Arus Saat Resonansi Paralel?", "id": "Arus Total Dari Sumber Minimum." },
    { "en": "Rangkaian Resonansi Paralel Disebut Juga Apa?", "id": "Rangkaian Tangki (Tank Circuit)." },
    { "en": "Mengapa Disebut Rangkaian Tangki?", "id": "Karena Menyimpan Dan Mensirkulasikan Energi." },
    { "en": "Arus Yang Beredar Dalam Rangkaian Tangki Bisa Besar?", "id": "Ya, Bisa Jauh Lebih Besar Dari Arus Sumber." },
    { "en": "Apa Itu Frekuensi Cutoff?", "id": "Frekuensi Di Mana Daya Output Setengah." },
    { "en": "Rangkaian RC Lolos-Rendah, Output Diambil Di Mana?", "id": "Di Antara Terminal Kapasitor." },
    { "en": "Rangkaian RC Lolos-Tinggi, Output Diambil Di Mana?", "id": "Di Antara Terminal Resistor." },
    { "en": "Rangkaian RL Lolos-Rendah, Output Diambil Di Mana?", "id": "Di Antara Terminal Resistor." },
    { "en": "Rangkaian RL Lolos-Tinggi, Output Diambil Di Mana?", "id": "Di Antara Terminal Induktor." },
    { "en": "Apa Itu Filter Band-Pass?", "id": "Melewatkan Rentang Frekuensi Tertentu." },
    { "en": "Rangkaian RLC Seri Bisa Jadi Filter Apa?", "id": "Filter Band-Pass." },
    { "en": "Apa Itu Filter Band-Stop (Notch Filter)?", "id": "Menolak Rentang Frekuensi Tertentu." },
    { "en": "Rangkaian RLC Paralel Bisa Jadi Filter Apa?", "id": "Filter Band-Pass." },
    { "en": "Apa Itu Daya Rata-rata Diserap Kapasitor Ideal?", "id": "Nol." },
    { "en": "Apa Itu Daya Rata-rata Diserap Induktor Ideal?", "id": "Nol." },
    { "en": "Elemen Apa Yang Menyerap Daya Rata-rata?", "id": "Hanya Resistor." },
    { "en": "Apa Itu Faktor Daya (Power Factor)?", "id": "Rasio Daya Nyata Terhadap Daya Tampak." },
    { "en": "Faktor Daya Berkisar Antara Berapa?", "id": "Nol Hingga Satu." },
    { "en": "Faktor Daya Leading Berarti Rangkaian Bersifat?", "id": "Kapasitif." },
    { "en": "Faktor Daya Lagging Berarti Rangkaian Bersifat?", "id": "Induktif." },
    { "en": "Bagaimana Cara Memperbaiki Faktor Daya Lagging?", "id": "Menambahkan Kapasitor Secara Paralel." },
    { "en": "Apa Manfaat Koreksi Faktor Daya?", "id": "Mengurangi Arus Total Dan Kehilangan Daya." },
    { "en": "Apakah Hukum Kirchhoff Berlaku Untuk Rangkaian AC?", "id": "Ya, Dengan Menggunakan Fasor." },
    { "en": "Apakah Pembagi Tegangan Berlaku Untuk Rangkaian AC?", "id": "Ya, Dengan Menggunakan Impedansi." },
    { "en": "Apakah Pembagi Arus Berlaku Untuk Rangkaian AC?", "id": "Ya, Dengan Menggunakan Impedansi Atau Admitansi." },
    { "en": "Apa Yang Terjadi Jika R=0 Dalam RLC Seri?", "id": "Menjadi Rangkaian LC, Osilasi Terus Menerus." },
    { "en": "Osilasi Rangkaian LC Ideal Berlangsung Selamanya?", "id": "Secara Teoretis Ya, Energi Terus Berpindah." },
    { "en": "Apa Itu Frekuensi Sudut Teredam (ωd)?", "id": "Frekuensi Osilasi Pada Respon Underdamped." },
    { "en": "Bagaimana Hubungan ωd Dengan ω₀?", "id": "ωd Selalu Lebih Kecil Dari ω₀." },
    { "en": "Persamaan Diferensial Rangkaian RC Tanpa Sumber?", "id": "RC(dVc/dt) + Vc = 0." },
    { "en": "Persamaan Diferensial Rangkaian RL Tanpa Sumber?", "id": "L(dI/dt) + RI = 0." },
    { "en": "Dapatkah Arus Resistor Berubah Seketika?", "id": "Ya, Bisa." },
    { "en": "Dapatkah Tegangan Kapasitor Berubah Seketika?", "id": "Tidak Bisa." },
    { "en": "Dapatkah Arus Induktor Berubah Seketika?", "id": "Tidak Bisa." },
    { "en": "Apa Itu Solusi Homogen?", "id": "Solusi Untuk Persamaan Diferensial Tanpa Input." },
    { "en": "Solusi Homogen Merepresentasikan Respon Apa?", "id": "Respon Alami." },
    { "en": "Apa Itu Solusi Partikular?", "id": "Solusi Untuk Persamaan Diferensial Dengan Input." },
    { "en": "Solusi Partikular Merepresentasikan Respon Apa?", "id": "Respon Paksa." },
    { "en": "Apa Satuan Dari L/R?", "id": "Detik (Satuan Waktu)." },
    { "en": "Apa Satuan Dari RC?", "id": "Detik (Satuan Waktu)." },
    { "en": "Apa Arti Fisis Konstanta Waktu?", "id": "Waktu Yang Dibutuhkan Untuk Perubahan Signifikan." },
    { "en": "Apa Itu Rangkaian Kopling (Coupling Circuit)?", "id": "Rangkaian Yang Melewatkan Sinyal AC, Memblokir DC." },
    { "en": "Elemen Apa Yang Digunakan Untuk Kopling AC?", "id": "Kapasitor." },
    { "en": "Apa Itu Rangkaian Bypass?", "id": "Rangkaian Yang Menyediakan Jalur Alternatif Frekuensi Rendah." },
    { "en": "Elemen Apa Yang Digunakan Untuk Bypass?", "id": "Kapasitor." },
    { "en": "Apa Sifat Induktor Pada Frekuensi Tinggi?", "id": "Seperti Rangkaian Terbuka." },
    { "en": "Apa Sifat Kapasitor Pada Frekuensi Tinggi?", "id": "Seperti Hubung Singkat." },
    { "en": "Apa Sifat Induktor Pada Frekuensi Rendah?", "id": "Seperti Hubung Singkat." },
    { "en": "Apa Sifat Kapasitor Pada Frekuensi Rendah?", "id": "Seperti Rangkaian Terbuka." },
    { "en": "Apa Itu Diferensiator?", "id": "Rangkaian Yang Menghasilkan Output Turunan Input." },
    { "en": "Rangkaian Apa Yang Bisa Menjadi Diferensiator?", "id": "Rangkaian RC Lolos-Tinggi." },
    { "en": "Apa Itu Integrator?", "id": "Rangkaian Yang Menghasilkan Output Integral Input." },
    { "en": "Rangkaian Apa Yang Bisa Menjadi Integrator?", "id": "Rangkaian RC Lolos-Rendah." },
    { "en": "Syarat Rangkaian RC Menjadi Integrator?", "id": "Konstanta Waktu Harus Jauh Lebih Besar." },
    { "en": "Syarat Rangkaian RC Menjadi Diferensiator?", "id": "Konstanta Waktu Harus Jauh Lebih Kecil." },
    { "en": "Respon Apa Yang Dihasilkan Rangkaian Orde Pertama?", "id": "Respon Eksponensial." },
    { "en": "Respon Apa Yang Dihasilkan Rangkaian Orde Kedua?", "id": "Bisa Eksponensial Atau Sinusoidal Teredam." },
    { "en": "Apa Itu Nilai Awal v(0+)?", "id": "Tegangan Tepat Setelah Waktu t=0." },
    { "en": "Apa Itu Nilai Akhir v(∞)?", "id": "Tegangan Setelah Waktu Yang Sangat Lama." },
    { "en": "Bagaimana Hubungan v(0-) Dan v(0+) Untuk Kapasitor?", "id": "v(0-) = v(0+)." },
    { "en": "Bagaimana Hubungan i(0-) Dan i(0+) Untuk Induktor?", "id": "i(0-) = i(0+)." },
    { "en": "Apa Itu Rangkaian Tanpa Sumber (Source-Free)?", "id": "Rangkaian Yang Responnya Karena Energi Awal." },
    { "en": "Apa Yang Terjadi Pada Energi Rangkaian RC Tanpa Sumber?", "id": "Energi Kapasitor Didisipasi Oleh Resistor." },
    { "en": "Apa Yang Terjadi Pada Energi Rangkaian RL Tanpa Sumber?", "id": "Energi Induktor Didisipasi Oleh Resistor." },
    { "en": "Persamaan Umum Respon Tangga Rangkaian Orde Pertama?", "id": "x(t) = x(∞) + [x(0) - x(∞)]e^(-t/τ)." },
    { "en": "Apa Yang Direpresentasikan x(t) Dalam Rumus Itu?", "id": "Bisa Tegangan Atau Arus." },
    { "en": "Apa Itu Fungsi Singularitas?", "id": "Fungsi Yang Tidak Kontinu Atau Turunannya Tidak Kontinu." },
    { "en": "Contoh Fungsi Singularitas?", "id": "Fungsi Tangga, Impuls, Dan Ramp." },
    { "en": "Apa Itu Fungsi Tangga Satuan (Unit Step)?", "id": "Nol Untuk Waktu Negatif, Satu Untuk Waktu Positif." },
    { "en": "Apa Efek Menerapkan Fungsi Tangga?", "id": "Seperti Menutup Saklar Tiba-tiba." },
    { "en": "Apa Itu Fungsi Impuls Satuan (Unit Impulse)?", "id": "Pulsa Sangat Singkat Dengan Area Satu." },
    { "en": "Apa Respon Impuls Rangkaian?", "id": "Output Rangkaian Jika Inputnya Adalah Impuls." },
    { "en": "Analisis Rangkaian RLC Paralel Lebih Mudah Menggunakan Apa?", "id": "Pendekatan Nodal." },
    { "en": "Analisis Rangkaian RLC Seri Lebih Mudah Menggunakan Apa?", "id": "Pendekatan Mesh." },
    { "en": "Apa Persamaan Karakteristik RLC Seri?", "id": "s² + (R/L)s + (1/LC) = 0." },
    { "en": "Apa Persamaan Karakteristik RLC Paralel?", "id": "s² + (1/RC)s + (1/LC) = 0." },
    { "en": "Apa Itu 's' Dalam Persamaan Karakteristik?", "id": "Variabel Frekuensi Kompleks." },
    { "en": "Akar Dari Persamaan Karakteristik Disebut Apa?", "id": "Frekuensi Alami." },
    { "en": "Apa Itu Konvolusi?", "id": "Operasi Matematis Untuk Menemukan Output Rangkaian." },
    { "en": "Output Rangkaian Adalah Konvolusi Dari Apa?", "id": "Input Dan Respon Impuls." },
    { "en": "Bagaimana Perilaku Kapasitor Dengan Sumber Tegangan Tiba-tiba?", "id": "Awalnya Seperti Hubung Singkat." },
    { "en": "Bagaimana Perilaku Induktor Dengan Sumber Arus Tiba-tiba?", "id": "Awalnya Seperti Rangkaian Terbuka." },
    { "en": "Mengapa Induktor Melawan Perubahan Arus?", "id": "Karena Menghasilkan GGL Balik (Back EMF)." },
    { "en": "Apa Itu GGL Balik?", "id": "Tegangan Yang Melawan Perubahan Fluks Magnet." },
    { "en": "Energi Apa Yang Digunakan Saat Pengosongan Kapasitor?", "id": "Energi Yang Sebelumnya Tersimpan Di Dalamnya." },
    { "en": "Apa Itu Rangkaian Dual?", "id": "Rangkaian Yang Persamaannya Memiliki Bentuk Serupa." },
    { "en": "Apa Dual Dari Rangkaian RC Seri?", "id": "Rangkaian RL Paralel." },
    { "en": "Apa Dual Dari Kapasitansi?", "id": "Induktansi." },
    { "en": "Apa Dual Dari Resistansi?", "id": "Konduktansi." },
    { "en": "Apa Dual Dari Tegangan?", "id": "Arus." },
    { "en": "Apa Dual Dari Loop?", "id": "Simpul (Node)." },
    { "en": "Apa Dual Dari Hubung Singkat?", "id": "Rangkaian Terbuka." },
    { "en": "Mengapa Konsep Dualitas Berguna?", "id": "Menyederhanakan Analisis Dengan Menerapkan Solusi Serupa." },
    { "en": "Apa Perbedaan Rangkaian Orde Pertama Dan Kedua?", "id": "Jumlah Elemen Penyimpan Energi Independen." },
    { "en": "Apakah Dua Kapasitor Seri Menjadi Orde Kedua?", "id": "Tidak, Bisa Digabung Menjadi Satu Kapasitor." },
    { "en": "Kapan Rangkaian Menjadi Orde Kedua?", "id": "Memiliki Induktor Dan Kapasitor." },
    { "en": "Apa Itu Osilasi Teredam?", "id": "Osilasi Yang Amplitudonya Mengecil Seiring Waktu." },
    { "en": "Apa Yang Menyebabkan Amplitudo Mengecil?", "id": "Disipasi Energi Oleh Resistor." },
    { "en": "Apa Itu Rangkaian Pasif?", "id": "Rangkaian Yang Tidak Mengandung Sumber Energi." },
    { "en": "Apakah R, L, C Elemen Pasif?", "id": "Ya, Ketiganya Adalah Elemen Pasif." },
    { "en": "Apa Itu Rangkaian Aktif?", "id": "Rangkaian Yang Mengandung Sumber Energi." },
    { "en": "Contoh Elemen Aktif?", "id": "Sumber Tegangan, Sumber Arus, Transistor." },
    { "en": "Apa Itu Daya Sesaat?", "id": "Daya Pada Waktu Tertentu (p(t) = v(t)i(t))." },
    { "en": "Apa Itu Daya Rata-rata?", "id": "Daya Rata-rata Selama Satu Periode." },
    { "en": "Apa Itu Daya Kompleks?", "id": "Vektor Penjumlahan Daya Nyata Dan Reaktif." },
    { "en": "Apa Satuan Daya Nyata?", "id": "Watt (W)." },
    { "en": "Apa Satuan Daya Reaktif?", "id": "Volt-Ampere Reactive (VAR)." },
    { "en": "Apa Satuan Daya Tampak (Apparent Power)?", "id": "Volt-Ampere (VA)." },
    { "en": "Daya Apa Yang Melakukan Kerja Nyata?", "id": "Daya Nyata." },
    { "en": "Daya Apa Yang Berhubungan Dengan Energi Tersimpan?", "id": "Daya Reaktif." },
    { "en": "Segitiga Daya Menghubungkan Apa?", "id": "Daya Nyata, Reaktif, Dan Tampak." },
    { "en": "Bagaimana Sisi Miring Segitiga Daya?", "id": "Daya Tampak." },
    { "en": "Bagaimana Sisi Datar Segitiga Daya?", "id": "Daya Nyata." },
    { "en": "Bagaimana Sisi Tegak Segitiga Daya?", "id": "Daya Reaktif." },
    { "en": "Apa Itu Respon Frekuensi?", "id": "Bagaimana Rangkaian Merespon Frekuensi Input Berbeda." },
    { "en": "Bagaimana Respon Frekuensi Digambarkan?", "id": "Plot Bode (Besaran Dan Fasa)." },
    { "en": "Apa Yang Diplot Dalam Plot Bode Besaran?", "id": "Penguatan (Gain) Dalam Desibel (dB) vs Frekuensi." },
    { "en": "Apa Yang Diplot Dalam Plot Bode Fasa?", "id": "Sudut Fasa Dalam Derajat vs Frekuensi." },
    { "en": "Apa Keuntungan Plot Bode?", "id": "Sumbu Frekuensi Logaritmik, Analisis Mudah." },
    { "en": "Apa Kemiringan (Slope) Filter Orde Pertama?", "id": "Dua Puluh dB Per Dekade." },
    { "en": "Apa Itu Satu Dekade?", "id": "Perubahan Frekuensi Sepuluh Kali Lipat." },
    { "en": "Apa Kemiringan Filter Orde Kedua?", "id": "Empat Puluh dB Per Dekade." },
    { "en": "Apa Pengaruh Faktor Q Pada Respon Frekuensi?", "id": "Q Tinggi Menghasilkan Puncak Resonansi Tajam." },
    { "en": "Apakah Induktor Praktis Itu Ideal?", "id": "Tidak, Memiliki Resistansi Internal (Resistansi Kumparan)." },
    { "en": "Bagaimana Memodelkan Induktor Praktis?", "id": "Induktor Ideal Seri Dengan Resistor." },
    { "en": "Apakah Kapasitor Praktis Itu Ideal?", "id": "Tidak, Memiliki Resistansi Kebocoran." },
    { "en": "Bagaimana Memodelkan Kapasitor Praktis?", "id": "Kapasitor Ideal Paralel Dengan Resistor." },
    { "en": "Apa Itu Transformasi Laplace?", "id": "Metode Matematis Untuk Menyelesaikan Persamaan Diferensial." },
    { "en": "Apa Keuntungan Transformasi Laplace?", "id": "Mengubah Persamaan Diferensial Menjadi Persamaan Aljabar." },
    { "en": "Apa Itu Domain-s?", "id": "Domain Frekuensi Kompleks Yang Digunakan Di Laplace." },
    { "en": "Impedansi Kapasitor Di Domain-s?", "id": "1 / (sC)." },
    { "en": "Impedansi Induktor Di Domain-s?", "id": "sL." },
    { "en": "Impedansi Resistor Di Domain-s?", "id": "R." },
    { "en": "Apakah Analisis Rangkaian Di Domain-s Lebih Mudah?", "id": "Ya, Karena Menjadi Seperti Analisis Rangkaian Resistif." },
    { "en": "Apa Itu Fungsi Transfer H(s)?", "id": "Rasio Output Terhadap Input Di Domain-s." },
    { "en": "Apa Itu Pole Dari Fungsi Transfer?", "id": "Nilai 's' Yang Membuat H(s) Tak Terhingga." },
    { "en": "Apa Itu Zero Dari Fungsi Transfer?", "id": "Nilai 's' Yang Membuat H(s) Nol." },
    { "en": "Pole Dan Zero Menentukan Apa?", "id": "Stabilitas Dan Respon Frekuensi Rangkaian." },
    { "en": "Bagaimana Tegangan Di Kapasitor Dihitung?", "id": "Integral Dari Arus Dibagi C." },
    { "en": "Bagaimana Arus Di Kapasitor Dihitung?", "id": "C Dikalikan Turunan Tegangan." },
    { "en": "Bagaimana Tegangan Di Induktor Dihitung?", "id": "L Dikalikan Turunan Arus." },
    { "en": "Bagaimana Arus Di Induktor Dihitung?", "id": "Integral Dari Tegangan Dibagi L." },
    { "en": "Hubungan V-I Di Kapasitor Bersifat Apa?", "id": "Diferensial Atau Integral." },
    { "en": "Hubungan V-I Di Induktor Bersifat Apa?", "id": "Diferensial Atau Integral." },
    { "en": "Hubungan V-I Di Resistor Bersifat Apa?", "id": "Aljabar (V=IR)." },
    { "en": "Apa Yang Terjadi Jika Kapasitor Dihubung Singkat?", "id": "Arus Sangat Besar Mengalir Seketika." },
    { "en": "Apa Yang Terjadi Jika Induktor Dibuka Rangkaiannya?", "id": "Tegangan Sangat Tinggi Terinduksi." },
    { "en": "Mengapa Ada Percikan Api Saat Saklar Dibuka?", "id": "Karena Efek Induktansi Rangkaian." },
    { "en": "Kapasitor Menyimpan Muatan Di Mana?", "id": "Di Pelat Konduktornya." },
    { "en": "Apa Yang Mempengaruhi Nilai Kapasitansi?", "id": "Luas Pelat, Jarak, Dan Bahan Dielektrik." },
    { "en": "Apa Yang Mempengaruhi Nilai Induktansi?", "id": "Jumlah Lilitan, Geometri, Dan Bahan Inti." },
    { "en": "Apa Itu Induktansi Diri (Self-Inductance)?", "id": "Induktansi Sebuah Kumparan Tunggal." },
    { "en": "Apa Itu Induktansi Bersama (Mutual Inductance)?", "id": "Induktansi Antara Dua Kumparan Berdekatan." },
    { "en": "Transformator Bekerja Berdasarkan Prinsip Apa?", "id": "Induktansi Bersama." },
    { "en": "Apakah Kapasitor Bisa Memiliki Resistansi?", "id": "Ya, Disebut Equivalent Series Resistance (ESR)." },
    { "en": "Apa Dampak ESR Pada Kapasitor?", "id": "Menyebabkan Pemanasan Dan Kehilangan Energi." },
    { "en": "Apa Itu Rangkaian RC Seri?", "id": "Resistor Dan Kapasitor Terhubung Seri." },
    { "en": "Apa Itu Rangkaian RL Paralel?", "id": "Resistor Dan Induktor Terhubung Paralel." },
    { "en": "Respon Lengkap Adalah Gabungan Solusi Apa?", "id": "Solusi Homogen Dan Solusi Partikular." },
    { "en": "Apa Itu Kondisi Batas?", "id": "Nilai Awal (Tegangan/Arus) Pada t=0." },
    { "en": "Untuk Apa Kondisi Batas Digunakan?", "id": "Menentukan Konstanta Dalam Solusi Lengkap." },
    { "en": "Dapatkah Respon Alami Berupa Osilasi?", "id": "Ya, Pada Rangkaian RLC Underdamped." },
    { "en": "Dapatkah Respon Paksa Berupa Eksponensial?", "id": "Bisa, Jika Inputnya Juga Eksponensial." },
    { "en": "Bentuk Respon Paksa Mengikuti Apa?", "id": "Bentuk Sinyal Input (Sumber)." },
    { "en": "Jika Input Sinusoidal, Respon Paksa Berbentuk Apa?", "id": "Sinusoidal Dengan Frekuensi Yang Sama." },
    { "en": "Apa Yang Berbeda Antara Input Dan Output Sinusoidal?", "id": "Amplitudo Dan Fasa." },
    { "en": "Apa Itu Penguatan (Gain)?", "id": "Rasio Amplitudo Output Terhadap Amplitudo Input." },
    { "en": "Apa Itu Pergeseran Fasa (Phase Shift)?", "id": "Perbedaan Sudut Fasa Antara Output Dan Input." },
    { "en": "Penguatan Dan Pergeseran Fasa Bergantung Pada Apa?", "id": "Frekuensi Sinyal Input." },
    { "en": "Apa Itu Stabilitas Rangkaian?", "id": "Kemampuan Rangkaian Kembali Ke Keseimbangan." },
    { "en": "Kapan Rangkaian Dikatakan Stabil?", "id": "Ketika Respon Alaminya Meluruh Menuju Nol." },
    { "en": "Pole Di Sebelah Kiri Bidang-s Menandakan Apa?", "id": "Rangkaian Stabil." },
    { "en": "Pole Di Sebelah Kanan Bidang-s Menandakan Apa?", "id": "Rangkaian Tidak Stabil (Osilasi Tumbuh)." },
    { "en": "Pole Di Sumbu Imajiner Menandakan Apa?", "id": "Rangkaian Marginal Stabil (Osilasi Konstan)." },
    { "en": "Rangkaian RLC Pasif Selalu Stabil?", "id": "Ya, Karena Selalu Ada Disipasi Energi." },
    { "en": "Apa Itu Sirkuit Terkopel Magnetis?", "id": "Rangkaian Dengan Induktansi Bersama." },
    { "en": "Apa Itu Konvensi Titik (Dot Convention)?", "id": "Aturan Untuk Menentukan Polaritas Tegangan Mutual." },
    { "en": "Dua Kapasitor Paralel Kapasitansinya Bagaimana?", "id": "Dijumlahkan (Ceq = C1 + C2)." },
    { "en": "Dua Kapasitor Seri Kapasitansinya Bagaimana?", "id": "Dijumlahkan Secara Invers (Seperti Resistor Paralel)." },
    { "en": "Dua Induktor Paralel Induktansinya Bagaimana?", "id": "Dijumlahkan Secara Invers (Seperti Resistor Paralel)." },
    { "en": "Dua Induktor Seri Induktansinya Bagaimana?", "id": "Dijumlahkan (Leq = L1 + L2)." },
    { "en": "Aturan Kombinasi Kapasitor Berlawanan Dengan Siapa?", "id": "Berlawanan Dengan Aturan Resistor." },
    { "en": "Aturan Kombinasi Induktor Mirip Dengan Siapa?", "id": "Mirip Dengan Aturan Resistor." },
    { "en": "Apa Yang Terjadi Pada Energi Saat Pengisian Kapasitor?", "id": "Separuh Hilang Di Resistor, Separuh Tersimpan." },
    { "en": "Efisiensi Penyimpanan Energi Kapasitor Berapa Persen?", "id": "Lima Puluh Persen." },
    { "en": "Apa Itu Respon Frekuensi Nol?", "id": "Respon Rangkaian Terhadap Sinyal DC." },
    { "en": "Bagaimana Respon Frekuensi Tinggi Filter Lolos-Rendah?", "id": "Penguatannya Menurun Drastis." },
    { "en": "Bagaimana Respon Frekuensi Rendah Filter Lolos-Tinggi?", "id": "Penguatannya Menurun Drastis." },
    { "en": "Apa Itu 'Roll-off'?", "id": "Tingkat Penurunan Penguatan Filter." },
    { "en": "Apa Nilai Penguatan DC Filter Lolos-Rendah Ideal?", "id": "Satu (Atau 0 dB)." },
    { "en": "Apa Nilai Penguatan DC Filter Lolos-Tinggi Ideal?", "id": "Nol." },
    { "en": "Apa Itu 'Passband'?", "id": "Rentang Frekuensi Yang Dilewatkan Oleh Filter." },
    { "en": "Apa Itu 'Stopband'?", "id": "Rentang Frekuensi Yang Ditolak Oleh Filter." },
    { "en": "Transisi Antara Passband Dan Stopband Terjadi Di Mana?", "id": "Di Sekitar Frekuensi Cutoff." },
    { "en": "Filter Ideal Memiliki Transisi Seperti Apa?", "id": "Transisi Sangat Tajam (Bentuk Kotak)." },
    { "en": "Apakah Filter Ideal Bisa Dibuat?", "id": "Tidak, Secara Fisik Tidak Mungkin." },
    { "en": "Apa Urutan Filter?", "id": "Menunjukkan Kompleksitas Dan Ketajaman Filter." },
    { "en": "Bagaimana Cara Meningkatkan Urutan Filter?", "id": "Menambahkan Lebih Banyak Komponen RC Atau RL." },
    { "en": "Apa Itu Filter Aktif?", "id": "Filter Yang Menggunakan Komponen Aktif (Op-Amp)." },
    { "en": "Apa Keuntungan Filter Aktif?", "id": "Dapat Memberikan Penguatan Dan Lebih Mudah Dirancang." },
    { "en": "Apa Kerugian Filter Pasif?", "id": "Tidak Dapat Memberikan Penguatan (Atenuasi)." },
    { "en": "Apa Itu 'Ringing' Dalam Respon Tangga?", "id": "Osilasi Kecil Sebelum Mencapai Nilai Akhir." },
    { "en": "Pada Respon Tipe Apa 'Ringing' Terjadi?", "id": "Respon Underdamped." },
    { "en": "Apa Itu 'Overshoot'?", "id": "Ketika Respon Melebihi Nilai Akhirnya." },
    { "en": "Pada Respon Tipe Apa 'Overshoot' Terjadi?", "id": "Respon Underdamped." },
    { "en": "Bagaimana Cara Mengurangi Overshoot?", "id": "Meningkatkan Redaman (Menambah Nilai R)." },
    { "en": "Apa Aplikasi Utama Rangkaian Resonansi?", "id": "Tuning Pada Radio Dan Televisi." },
    { "en": "Bagaimana Radio Memilih Stasiun?", "id": "Mengubah Kapasitansi Untuk Menyesuaikan Frekuensi Resonansi." },
    { "en": "Apa Itu Analisis Keadaan Tunak AC?", "id": "Menganalisis Rangkaian Dengan Sumber Sinusoidal." },
    { "en": "Apa Asumsi Dalam Analisis Keadaan Tunak AC?", "id": "Respon Transien Sudah Hilang." },
    { "en": "Kenapa Analisis DC Lebih Sederhana?", "id": "Tidak Melibatkan Fasa Dan Frekuensi." },
    { "en": "Apa Itu Suseptansi Kapasitif?", "id": "Bagian Positif Imajiner Dari Admitansi." },
    { "en": "Apa Itu Suseptansi Induktif?", "id": "Bagian Negatif Imajiner Dari Admitansi." },
    { "en": "Apa Itu Tegangan RMS (Root Mean Square)?", "id": "Nilai DC Ekuivalen Untuk Pemanasan." },
    { "en": "Analisis Daya AC Menggunakan Nilai Apa?", "id": "Nilai RMS." },
    { "en": "Bagaimana Hubungan Nilai Puncak Dan RMS Sinusoidal?", "id": "V_rms = V_puncak / √2." },
    { "en": "Daya Disipasi Di Resistor Tergantung Tegangan Apa?", "id": "Tegangan RMS." },
    { "en": "Apa Itu Linearitas Rangkaian?", "id": "Memenuhi Sifat Superposisi Dan Homogenitas." },
    { "en": "Apakah Rangkaian RLC Linear?", "id": "Ya, Jika R, L, C Konstan." },
    { "en": "Apa Itu Rangkaian Invarian Waktu?", "id": "Perilakunya Tidak Berubah Seiring Waktu." },
    { "en": "Rangkaian RLC Dengan Nilai Konstan Adalah?", "id": "Linear Dan Invarian Waktu (LTI)." },
    { "en": "Analisis Laplace Dan Fourier Untuk Sistem Apa?", "id": "Sistem LTI." },
    { "en": "Apa Perbedaan Utama Rangkaian RC Dan RL?", "id": "Tipe Elemen Penyimpan Energi." },
    { "en": "Apa Persamaan Umum Respon Alami Orde Kedua?", "id": "A₁e^(s₁t) + A₂e^(s₂t)." },
    { "en": "s₁ Dan s₂ Adalah Apa?", "id": "Akar Dari Persamaan Karakteristik." },
    { "en": "A₁ Dan A₂ Ditentukan Dari Mana?", "id": "Kondisi Awal Rangkaian (v(0) Dan i(0))." },
    { "en": "Berapa Kondisi Awal Untuk Rangkaian Orde Kedua?", "id": "Dua Kondisi Awal Diperlukan." },
    { "en": "Kondisi Awal Untuk RLC Seri?", "id": "Arus Induktor Awal Dan Tegangan Kapasitor Awal." },
    { "en": "Apa Yang Terjadi Jika Tidak Ada Resistor Di RLC?", "id": "Respon Undamped (Osilasi Murni)." },
    { "en": "Apakah Osilasi Murni Terjadi Di Rangkaian Nyata?", "id": "Tidak, Selalu Ada Resistansi Parasitik." },
    { "en": "Apa Itu Resistansi Parasitik?", "id": "Resistansi Yang Tidak Diinginkan Pada Kawat/Komponen." },
    { "en": "Apa Itu Rangkaian Diferensial?", "id": "Rangkaian Yang Hubungan V-I Nya Diferensial." },
    { "en": "Apakah Rangkaian Murni Resistif Itu Diferensial?", "id": "Tidak, Hubungannya Aljabar." },
    { "en": "Mengapa Dinamakan Rangkaian Orde Pertama?", "id": "Karena Persamaan Diferensialnya Orde Pertama." },
    { "en": "Konstanta Waktu Adalah Ukuran Apa?", "id": "Inersia Atau Kelambatan Rangkaian." },
    { "en": "Konstanta Waktu Besar Berarti Respon?", "id": "Lambat." },
    { "en": "Konstanta Waktu Kecil Berarti Respon?", "id": "Cepat." },
    { "en": "Bagaimana Cara Mengubah Konstanta Waktu RC?", "id": "Mengubah Nilai R Atau C." },
    { "en": "Apa Yang Terjadi Pada Energi Rangkaian RL Saat Saklar Dibuka?", "id": "Energi Pindah Ke Busur Api Atau Resistor." },
    { "en": "Apa Itu Dioda Freewheeling?", "id": "Dioda Untuk Memberi Jalan Arus Induktor." },
    { "en": "Di Mana Dioda Freewheeling Dipasang?", "id": "Paralel Dengan Beban Induktif." },
    { "en": "Apa Tujuan Rangkaian Snubber?", "id": "Meredam Lonjakan Tegangan Saat Switching." },
    { "en": "Rangkaian Snubber Sederhana Terdiri Dari Apa?", "id": "Resistor Dan Kapasitor Seri." },
    { "en": "Apa Arti Fisis Frekuensi Alami Tak Teredam (ω₀)?", "id": "Frekuensi Pertukaran Energi Antara L Dan C." },
    { "en": "Apa Arti Fisis Faktor Redaman (α)?", "id": "Tingkat Disipasi Energi Per Detik." },
    { "en": "Kapan Respon Rangkaian Paling Cepat Stabil?", "id": "Saat Kondisi Redaman Kritis." },
    { "en": "Aplikasi Redaman Kritis?", "id": "Sistem Suspensi Mobil, Pintu Otomatis." },
    { "en": "Apa Yang Terjadi Jika Arus Awal Induktor Nol?", "id": "Respon Hanya Tergantung Pada Sumber Eksternal." },
    { "en": "Apa Solusi Untuk Rangkaian RLC Tanpa Sumber?", "id": "Hanya Respon Alami." },
    { "en": "Apa Yang Terjadi Pada Fasa Saat Melewati Resonansi?", "id": "Fasa Berubah Cepat." },
    { "en": "Pergeseran Fasa Total Pada Rangkaian RLC Seri?", "id": "Dari +90 Hingga -90 Derajat." },
    { "en": "Pada Resonansi, Sudut Fasa Rangkaian RLC Berapa?", "id": "Nol Derajat." },
    { "en": "Pada Resonansi, Faktor Daya Berapa?", "id": "Satu (Unity Power Factor)." },
    { "en": "Apa Itu 'Kondisi Mula'?", "id": "Istilah Lain Untuk Kondisi Awal." },
    { "en": "Kapan Rangkaian Mencapai Kondisi Tunak DC?", "id": "Setelah Semua Kapasitor Terbuka Dan Induktor Terhubung Singkat." },
    { "en": "Apa Impedansi Kapasitor Di DC?", "id": "Tak Terhingga." },
    { "en": "Apa Impedansi Induktor Di DC?", "id": "Nol." },
    { "en": "Apa Itu Respon Nol-Input?", "id": "Respon Rangkaian Tanpa Input (Respon Alami)." },
    { "en": "Apa Itu Respon Nol-Keadaan?", "id": "Respon Rangkaian Dengan Input, Kondisi Awal Nol." },
    { "en": "Respon Total Adalah Jumlah Dari?", "id": "Respon Nol-Input Dan Respon Nol-Keadaan." },
    { "en": "Prinsip Ini Adalah Bentuk Lain Dari?", "id": "Prinsip Superposisi." },
    { "en": "Apa Yang Dimaksud Dengan 'Mengisi Kapasitor'?", "id": "Menyimpan Muatan Dan Energi Di Dalamnya." },
    { "en": "Apa Yang Dimaksud Dengan 'Membangun Arus' Di Induktor?", "id": "Menyimpan Energi Dalam Medan Magnetnya." },
    { "en": "Bagaimana Rangkaian RLC Memilih Frekuensi?", "id": "Dengan Resonansi Pada Frekuensi Tertentu." },
    { "en": "Dapatkah Konstanta Waktu Bernilai Negatif?", "id": "Tidak, R, L, C Selalu Positif." },
    { "en": "Dapatkah Frekuensi Resonansi Bernilai Negatif?", "id": "Tidak, Frekuensi Adalah Besaran Positif." },
    { "en": "Apa Itu Mode Umum Respon Rangkaian?", "id": "Bentuk Fungsional Dari Respon Alami (e^st)." },
    { "en": "Bagaimana Menemukan Konstanta Waktu Dari Grafik?", "id": "Waktu Yang Dibutuhkan Untuk Mencapai 63.2% Nilai Akhir." },
    { "en": "Apa Itu Rangkaian Orde Tinggi?", "id": "Rangkaian Dengan Orde Lebih Dari Dua." },
    { "en": "Bagaimana Menganalisis Rangkaian Orde Tinggi?", "id": "Menggunakan Metode Variabel Keadaan Atau Transformasi Laplace." },
    { "en": "Apa Itu Variabel Keadaan?", "id": "Kumpulan Variabel Yang Mendeskripsikan Keadaan Rangkaian." },
    { "en": "Variabel Keadaan Untuk Rangkaian Listrik Biasanya Apa?", "id": "Tegangan Kapasitor Dan Arus Induktor." },
    { "en": "Mengapa Variabel Ini Dipilih?", "id": "Karena Nilainya Tidak Bisa Berubah Seketika." },
    { "en": "Apa Itu Persamaan Keadaan?", "id": "Satu Set Persamaan Diferensial Orde Pertama." },
    { "en": "Apa Keuntungan Metode Variabel Keadaan?", "id": "Sangat Cocok Untuk Analisis Komputer." },
    { "en": "Apa Itu Matriks Transisi Keadaan?", "id": "Matriks Yang Menghubungkan Keadaan Awal Dan Akhir." },
    { "en": "Apakah Resistansi Dapat Menyimpan Energi?", "id": "Tidak, Hanya Mendisipasi Energi." },
    { "en": "Apakah Kapasitansi Dapat Mendisipasi Energi?", "id": "Kapasitor Ideal Tidak." },
    { "en": "Apakah Induktansi Dapat Mendisipasi Energi?", "id": "Induktor Ideal Tidak." },
    { "en": "Di Mana Kehilangan Energi Terjadi Dalam Rangkaian LC Nyata?", "id": "Pada Resistansi Parasitik Kumparan Dan Kawat." },
    { "en": "Rangkaian Apa Yang Digunakan Dalam Catu Daya (Power Supply)?", "id": "Rangkaian RC Atau LC Untuk Filtering." },
    { "en": "Apa Fungsi Kapasitor Dalam Catu Daya?", "id": "Meratakan Tegangan DC Hasil Penyearahan." },
    { "en": "Apa Itu Riak (Ripple)?", "id": "Variasi AC Kecil Pada Tegangan DC." },
    { "en": "Kapasitor Lebih Besar Membuat Riak Bagaimana?", "id": "Riak Menjadi Lebih Kecil." },
    { "en": "Apa Itu 'Choke'?", "id": "Induktor Yang Digunakan Untuk Memblokir AC." },
    { "en": "Di Mana 'Choke' Digunakan?", "id": "Dalam Catu Daya Dan Filter Audio." },
    { "en": "Apa Itu Resonansi Mekanis?", "id": "Getaran Amplitudo Besar Akibat Frekuensi Paksa." },
    { "en": "Apakah Ada Analogi Antara Rangkaian RLC Dan Sistem Mekanis?", "id": "Ya, Sangat Mirip." },
    { "en": "Apa Analogi Massa (m)?", "id": "Induktansi (L)." },
    { "en": "Apa Analogi Konstanta Pegas (k)?", "id": "Kebalikan Kapasitansi (1/C)." },
    { "en": "Apa Analogi Koefisien Redaman (b)?", "id": "Resistansi (R)." },
    { "en": "Apa Analogi Gaya (F)?", "id": "Tegangan (V)." },
    { "en": "Apa Analogi Kecepatan (v)?", "id": "Arus (I)." },
    { "en": "Fenomena Apa Yang Mirip Resonansi Listrik?", "id": "Runtuhnya Jembatan Tacoma Narrows." },
    { "en": "Apa Itu 'Skin Effect'?", "id": "Kecenderungan Arus AC Mengalir Di Permukaan Konduktor." },
    { "en": "Kapan 'Skin Effect' Menjadi Signifikan?", "id": "Pada Frekuensi Yang Sangat Tinggi." },
    { "en": "Apa Dampak 'Skin Effect'?", "id": "Meningkatkan Resistansi Efektif Kawat." },
    { "en": "Apa Itu Kapasitansi Parasitik?", "id": "Kapasitansi Yang Tidak Diinginkan Antar Konduktor." },
    { "en": "Apa Itu Induktansi Parasitik?", "id": "Induktansi Yang Tidak Diinginkan Pada Kawat Lurus." },
    { "en": "Pada Frekuensi Tinggi, Komponen Apa Yang Mendominasi?", "id": "Efek Parasitik." },
    { "en": "Rangkaian RC Sebagai Timer, Bagaimana Prinsipnya?", "id": "Memanfaatkan Waktu Pengisian Kapasitor Yang Dapat Diprediksi." },
    { "en": "Apa Itu IC 555 Timer?", "id": "Sirkuit Terpadu Populer Untuk Aplikasi Pewaktuan." },
    { "en": "Rangkaian Eksternal IC 555 Terdiri Dari Apa?", "id": "Resistor Dan Kapasitor." },
    { "en": "Apa Itu Rangkaian Setara Thevenin?", "id": "Sumber Tegangan Seri Dengan Impedansi." },
    { "en": "Apa Itu Rangkaian Setara Norton?", "id": "Sumber Arus Paralel Dengan Impedansi." },
    { "en": "Apakah Teorema Thevenin Berlaku Untuk Rangkaian AC?", "id": "Ya, Dengan Menggunakan Impedansi Thevenin." },
    { "en": "Bagaimana Mencari Impedansi Thevenin?", "id": "Matikan Sumber Independen, Cari Impedansi Ekuivalen." },
    { "en": "Apa Itu Transfer Daya Maksimum Dalam Rangkaian AC?", "id": "Ketika Impedansi Beban Adalah Konjugat Kompleks." },
    { "en": "Apa Konjugat Kompleks Dari Z = R + jX?", "id": "Z* = R - jX." },
    { "en": "Syarat Transfer Daya Maksimum Menjamin Apa?", "id": "Resonansi Dan Pencocokan Resistansi." },
    { "en": "Apa Itu Pencocokan Impedansi (Impedance Matching)?", "id": "Menyesuaikan Impedansi Untuk Transfer Daya Maksimal." },
    { "en": "Di Mana Pencocokan Impedansi Penting?", "id": "Antena, Amplifier, Saluran Transmisi." },
    { "en": "Bagaimana Kondisi Tunak Untuk Sumber Periodik Non-Sinusoidal?", "id": "Gunakan Analisis Deret Fourier." },
    { "en": "Apa Itu Deret Fourier?", "id": "Representasi Sinyal Periodik Sebagai Jumlah Sinusoida." },
    { "en": "Apa Itu Harmonik?", "id": "Komponen Sinusoidal Dengan Frekuensi Kelipatan Fundamental." },
    { "en": "Bagaimana Menganalisis Rangkaian Dengan Input Kotak?", "id": "Uraikan Gelombang Kotak Menjadi Harmoniknya." },
    { "en": "Apa Itu Respon Magnitudo?", "id": "Plot |H(jω)| Terhadap ω." },
    { "en": "Apa Itu Respon Fasa?", "id": "Plot Sudut H(jω) Terhadap ω." },
    { "en": "Apa Itu Arus DC?", "id": "Arus Searah (Direct Current)." },
    { "en": "Apa Itu Arus AC?", "id": "Arus Bolak-balik (Alternating Current)." },
    { "en": "Apa Yang Terjadi Jika Kapasitor Bocor?", "id": "Bertindak Seperti Kapasitor Ideal Paralel Resistor." },
    { "en": "Apa Efek Resistansi Kumparan Induktor?", "id": "Menciptakan Faktor Q Yang Terbatas." },
    { "en": "Faktor Q Rangkaian RLC Seri?", "id": "Q = ω₀L / R." },
    { "en": "Faktor Q Rangkaian RLC Paralel?", "id": "Q = R / (ω₀L)." },
    { "en": "Apa Itu Rangkaian Linear?", "id": "Rangkaian Yang Memenuhi Prinsip Superposisi." },
    { "en": "Apakah Kapasitor Dan Induktor Elemen Linear?", "id": "Ya, Hubungan V-I Nya Linear." },
    { "en": "Dapatkah Konstanta Waktu Dilihat Pada Respon Paksa?", "id": "Tidak, Itu Adalah Karakteristik Respon Alami." },
    { "en": "Apa Bentuk Respon Paksa Untuk Input DC?", "id": "Sebuah Nilai Konstanta (DC)." },
    { "en": "Energi Yang Tersimpan Dalam Kapasitor Tergantung Apa?", "id": "Kapasitansi Dan Kuadrat Tegangan." },
    { "en": "Energi Yang Tersimpan Dalam Induktor Tergantung Apa?", "id": "Induktansi Dan Kuadrat Arus." },
    { "en": "Bisakah Energi Tersimpan Bernilai Negatif?", "id": "Tidak, Energi Selalu Positif." },
    { "en": "Bagaimana Daya Disipasi Di Resistor Dihitung?", "id": "I²R Atau V²/R." },
    { "en": "Daya Disipasi Selalu Bernilai Apa?", "id": "Positif, Menandakan Energi Keluar." },
    { "en": "Apa Itu 'Kondisi Relaksasi' Rangkaian?", "id": "Kondisi Di Mana Semua Kondisi Awal Nol." },
    { "en": "Apa Itu Fungsi Jaringan?", "id": "Istilah Lain Untuk Fungsi Transfer." },
    { "en": "Bagaimana Karakteristik Rangkaian Orde Pertama?", "id": "Memiliki Satu Pole Riil." },
    { "en": "Bagaimana Karakteristik Rangkaian Orde Kedua?", "id": "Memiliki Dua Pole (Riil Atau Kompleks)." },
    { "en": "Apa Itu Frekuensi Pojok (Corner Frequency)?", "id": "Istilah Lain Untuk Frekuensi Cutoff." },
    { "en": "Pada Frekuensi Pojok, Penguatan Turun Berapa dB?", "id": "Tiga Desibel (3 dB)." },
    { "en": "Penurunan 3 dB Berarti Daya Turun Berapa?", "id": "Setengah Dari Daya Maksimal." },
    { "en": "Apa Itu Skala Logaritmik?", "id": "Skala Di Mana Jarak Mewakili Rasio." },
    { "en": "Mengapa Plot Bode Menggunakan Skala Log?", "id": "Untuk Menampilkan Rentang Frekuensi Yang Lebar." },
    { "en": "Apa Itu 'Asimtot' Dalam Plot Bode?", "id": "Garis Lurus Yang Mendekati Kurva Aktual." },
    { "en": "Analisis Plot Bode Sering Disebut Analisis Apa?", "id": "Analisis Asimtotik." },
    { "en": "Apa Itu Resonansi Seri?", "id": "Kondisi Impedansi Minimum Pada Rangkaian RLC Seri." },
    { "en": "Apa Itu Anti-Resonansi?", "id": "Istilah Lain Untuk Resonansi Paralel." },
    { "en": "Kondisi Anti-Resonansi Adalah?", "id": "Kondisi Impedansi Maksimum Pada Rangkaian RLC Paralel." },
    { "en": "Apa Itu 'Damping Ratio' (Rasio Redaman)?", "id": "Parameter Tanpa Dimensi Yang Menentukan Redaman." },
    { "en": "Apa Simbol Rasio Redaman?", "id": "Zeta (ζ)." },
    { "en": "Bagaimana Hubungan Zeta Dan Alpha?", "id": "Zeta = Alpha / ω₀." },
    { "en": "Kondisi Overdamped Dalam Zeta?", "id": "Zeta > 1." },
    { "en": "Kondisi Critically Damped Dalam Zeta?", "id": "Zeta = 1." },
    { "en": "Kondisi Underdamped Dalam Zeta?", "id": "Zeta < 1." },
    { "en": "Kondisi Undamped Dalam Zeta?", "id": "Zeta = 0." },
    { "en": "Apa Itu Persamaan Integro-Diferensial?", "id": "Persamaan Yang Mengandung Integral Dan Turunan." },
    { "en": "Analisis Rangkaian AC Menghasilkan Persamaan Apa?", "id": "Persamaan Aljabar Kompleks." },
    { "en": "Arus Dalam Rangkaian RC Seri Saat Pengisian?", "id": "Mulai Maksimum Dan Meluruh Eksponensial." },
    { "en": "Tegangan Resistor Dalam Rangkaian RC Saat Pengisian?", "id": "Mulai Maksimum Dan Meluruh Eksponensial." },
    { "en": "Tegangan Kapasitor Dalam Rangkaian RC Saat Pengisian?", "id": "Mulai Nol Dan Naik Eksponensial." },
    { "en": "Jumlah Tegangan Resistor Dan Kapasitor Selalu Sama Dengan?", "id": "Tegangan Sumber (Menurut KVL)." },
    { "en": "Tegangan Dalam Rangkaian RL Seri Saat Arus Tumbuh?", "id": "Tegangan Induktor Meluruh, Tegangan Resistor Naik." },
    { "en": "Apa Itu Respon Impuls Satuan?", "id": "Respon Rangkaian Terhadap Input Delta Dirac." },
    { "en": "Mengapa Respon Impuls Penting?", "id": "Mengkrakterisasi Rangkaian LTI Secara Penuh." },
    { "en": "Output Rangkaian Dapat Dihitung Menggunakan Integral Apa?", "id": "Integral Konvolusi." },
    { "en": "Apa Itu Sifat Kontinuitas?", "id": "Tegangan Kapasitor Dan Arus Induktor Tidak Berubah Seketika." },
    { "en": "Apa Yang Dapat Berubah Seketika Di Kapasitor?", "id": "Arus, Tegangan Resistor." },
    { "en": "Apa Yang Dapat Berubah Seketika Di Induktor?", "id": "Tegangan, Arus Resistor." },
    { "en": "Analisis Rangkaian Pada t=0- Dilakukan Untuk?", "id": "Menemukan Kondisi Awal Sebelum Saklar Bekerja." },
    { "en": "Analisis Rangkaian Pada t=∞ Dilakukan Untuk?", "id": "Menemukan Nilai Akhir (Keadaan Tunak)." },
    { "en": "Analisis Rangkaian Pada t=0+ Dilakukan Untuk?", "id": "Menemukan Nilai Turunan Awal." },
    { "en": "Apa Rumus Umum Tegangan Kapasitor?", "id": "Vc(t) = Vc(∞) + [Vc(0) - Vc(∞)]e^(-t/τ)." },
    { "en": "Apa Rumus Umum Arus Induktor?", "id": "I_L(t) = I_L(∞) + [I_L(0) - I_L(∞)]e^(-t/τ)." },
    { "en": "Apakah Rumus Ini Berlaku Untuk Rangkaian Orde Kedua?", "id": "Tidak, Ini Hanya Untuk Orde Pertama." },
    { "en": "Apa Itu 'Mode Sirkuit Pendek' Induktor?", "id": "Perilakunya Di Keadaan Tunak DC." },
    { "en": "Apa Itu 'Mode Sirkuit Terbuka' Kapasitor?", "id": "Perilakunya Di Keadaan Tunak DC." },
    { "en": "Bagaimana Cara Menemukan Konstanta Waktu Thevenin?", "id": "τ = R_th * C Atau τ = L / R_th." },
    { "en": "Kapan R_th Digunakan?", "id": "Untuk Menyederhanakan Rangkaian Dilihat Dari Elemen Penyimpan." },
    { "en": "Apa Solusi Untuk Respon RLC Underdamped?", "id": "Bentuknya e^(-αt) (A cos(ωdt) + B sin(ωdt))." },
    { "en": "Apa Itu Frekuensi Teredam (Damped Frequency)?", "id": "Frekuensi Osilasi Dalam Respon Underdamped (ωd)." },
    { "en": "Amplitudo Osilasi Teredam Dibatasi Oleh Fungsi Apa?", "id": "Oleh Selubung Eksponensial (e^-αt)." },
    { "en": "Apa Solusi Untuk Respon RLC Overdamped?", "id": "Bentuknya A₁e^(s₁t) + A₂e^(s₂t)." },
    { "en": "Apa Solusi Untuk Respon RLC Critically Damped?", "id": "Bentuknya (A₁ + A₂t)e^(-αt)." },
    { "en": "Mengapa Ada Suku 't' Di Solusi Critically Damped?", "id": "Karena Akar Persamaan Karakteristiknya Kembar." },
    { "en": "Apa Itu 'Voltage Follower'?", "id": "Konfigurasi Op-Amp Dengan Penguatan Satu." },
    { "en": "Rangkaian Apa Yang Sering Menggunakan RLC?", "id": "Rangkaian Penala (Tuning Circuit)." },
    { "en": "Apa Itu Gelombang Persegi?", "id": "Gelombang Periodik Yang Berganti Antara Dua Nilai." },
    { "en": "Respon Rangkaian RC Terhadap Gelombang Persegi?", "id": "Bentuk Gelombang Terintegrasi Atau Terdiferensiasi." },
    { "en": "Rangkaian Apa Yang Mengubah Bentuk Gelombang?", "id": "Rangkaian RC Dan RL." },
    { "en": "Apa Itu 'Time Domain Reflectometry' (TDR)?", "id": "Metode Untuk Mencari Gangguan Di Kabel." },
    { "en": "Prinsip TDR Menggunakan Apa?", "id": "Respon Tangga Dan Refleksi Sinyal." },
    { "en": "Kapan Energi Dalam Rangkaian RLC Maksimum?", "id": "Pada Awalnya (t=0) Jika Tanpa Sumber." },
    { "en": "Apakah Total Energi Dalam Rangkaian RLC Tanpa Sumber Konstan?", "id": "Tidak, Berkurang Karena Disipasi Di Resistor." },
    { "en": "Kapan Energi Dalam Rangkaian LC Tanpa Sumber Konstan?", "id": "Jika R=0, Energi Totalnya Konstan." },
    { "en": "Energi Berpindah Dari Mana Ke Mana Di Rangkaian LC?", "id": "Dari Kapasitor Ke Induktor Dan Sebaliknya." },
    { "en": "Saat Tegangan Kapasitor Maksimum, Arus Induktor Berapa?", "id": "Nol." },
    { "en": "Saat Arus Induktor Maksimum, Tegangan Kapasitor Berapa?", "id": "Nol." },
    { "en": "Kondisi Ini Mirip Dengan Sistem Mekanis Apa?", "id": "Bandul Atau Massa Pada Pegas." },
    { "en": "Apa Yang Mewakili Energi Potensial?", "id": "Energi Yang Tersimpan Di Kapasitor." },
    { "en": "Apa Yang Mewakili Energi Kinetik?", "id": "Energi Yang Tersimpan Di Induktor." },
    { "en": "Apa Itu Kualitas Faktor Rangkaian?", "id": "Rasio Energi Tersimpan Terhadap Energi Hilang Per Siklus." },
    { "en": "Q Tinggi Berarti Kehilangan Energi Bagaimana?", "id": "Kehilangan Energi Sangat Kecil." },
    { "en": "Bagaimana Cara Mendapatkan Q Tinggi?", "id": "Menggunakan Resistor Bernilai Sangat Kecil." },
    { "en": "Apa Itu 'Phase-Locked Loop' (PLL)?", "id": "Sistem Kontrol Yang Menghasilkan Sinyal Terkunci Fasa." },
    { "en": "Filter Apa Yang Digunakan Dalam PLL?", "id": "Filter Lolos-Rendah." },
    { "en": "Apa Itu 'Crossover Network' Pada Speaker?", "id": "Jaringan Filter Untuk Memisahkan Frekuensi." },
    { "en": "Filter Apa Untuk Tweeter (Frekuensi Tinggi)?", "id": "Filter Lolos-Tinggi." },
    { "en": "Filter Apa Untuk Woofer (Frekuensi Rendah)?", "id": "Filter Lolos-Rendah." },
    { "en": "Crossover Sederhana Menggunakan Rangkaian Apa?", "id": "Rangkaian RC Dan RL Orde Pertama." },
    { "en": "Dapatkah Resistor Bernilai Negatif?", "id": "Secara Fisik Tidak, Tapi Bisa Dimodelkan Di Rangkaian Aktif." },
    { "en": "Apa Itu 'Negative Impedance Converter'?", "id": "Rangkaian Aktif Yang Menghasilkan Impedansi Negatif." },
    { "en": "Apa Satuan 1/√LC?", "id": "Radian Per Detik." },
    { "en": "Bagaimana Mengubah Radian/Detik Ke Hertz?", "id": "Bagi Dengan 2π." },
    { "en": "Frekuensi Resonansi (f₀) Adalah?", "id": "f₀ = ω₀ / (2π)." },
    { "en": "Apa Itu Analisis AC?", "id": "Analisis Rangkaian Dengan Input Sinusoidal." },
    { "en": "Kenapa Analisis Sinusoidal Penting?", "id": "Banyak Sinyal Dapat Direpresentasikan Sebagai Sinusoida." },
    { "en": "Apa Itu Amplitudo?", "id": "Nilai Puncak Dari Gelombang Sinusoidal." },
    { "en": "Apa Itu Frekuensi?", "id": "Jumlah Siklus Per Detik (Hertz)." },
    { "en": "Apa Itu Fasa?", "id": "Posisi Relatif Gelombang Terhadap Waktu." },
    { "en": "Tiga Karakteristik Utama Sinusoida?", "id": "Amplitudo, Frekuensi, Dan Fasa." },
    { "en": "Apa Itu Impedansi Kompleks?", "id": "Besaran Kompleks Yang Menghubungkan Fasor V Dan I." },
    { "en": "Hukum Ohm Untuk Rangkaian AC?", "id": "V_fasor = I_fasor * Z_kompleks." },
    { "en": "Apa Itu Kondisi Awal Nol?", "id": "Rangkaian Dalam Keadaan Diam Sebelum Input Diberikan." },
    { "en": "Apa Itu Sinyal Kausal?", "id": "Sinyal Yang Bernilai Nol Untuk Waktu Negatif." },
    { "en": "Rangkaian Fisik Selalu Bersifat Kausal?", "id": "Ya, Output Tidak Bisa Mendahului Input." },
    { "en": "Apa Itu Fungsi Bobot (Weighting Function)?", "id": "Nama Lain Untuk Respon Impuls h(t)." },
    { "en": "Bagaimana Impedansi Dua Elemen Seri?", "id": "Dijumlahkan (Z_eq = Z₁ + Z₂)." },
    { "en": "Bagaimana Admitansi Dua Elemen Paralel?", "id": "Dijumlahkan (Y_eq = Y₁ + Y₂)." },
    { "en": "Apa Itu Polarisasi Kapasitor?", "id": "Beberapa Kapasitor (Elektrolit) Memiliki Polaritas +/-." },
    { "en": "Apa Yang Terjadi Jika Kapasitor Terpolarisasi Dipasang Terbalik?", "id": "Bisa Rusak Atau Meledak." },
    { "en": "Jenis Kapasitor Apa Yang Tidak Terpolarisasi?", "id": "Keramik, Mika, Film." },
    { "en": "Apa Itu 'Rated Voltage' Kapasitor?", "id": "Tegangan Maksimum Yang Boleh Diberikan." },
    { "en": "Apa Itu Toleransi Komponen?", "id": "Rentang Penyimpangan Nilai Aktual Dari Nilai Nominal." },
    { "en": "Resistor 5% Berarti Apa?", "id": "Nilai Sebenarnya Bisa Bervariasi ±5%." },
    { "en": "Bagaimana Cara Mengukur Kapasitansi?", "id": "Menggunakan LCR Meter Atau Multimeter Digital." },
    { "en": "Apa Itu 'Ringing' Pada Sinyal Digital?", "id": "Osilasi Mirip Respon Underdamped." },
    { "en": "Penyebab 'Ringing' Sinyal Digital?", "id": "Induktansi Dan Kapasitansi Parasitik Pada Jalur PCB." },
    { "en": "Bagaimana Cara Mengurangi 'Ringing'?", "id": "Menggunakan Resistor Terminasi." },
    { "en": "Bagaimana Cara Kerja Pengapian Mobil Konvensional?", "id": "Menggunakan Rangkaian RL Untuk Menciptakan Tegangan Tinggi." },
    { "en": "Apa Itu Koil Pengapian (Ignition Coil)?", "id": "Sebuah Transformator Step-Up." },
    { "en": "Apa Fungsi Kapasitor (Kondensor) Di Sistem Pengapian?", "id": "Mencegah Percikan Api Pada Kontak Poin." },
    { "en": "Apa Itu 'Ballast Resistor'?", "id": "Resistor Untuk Membatasi Arus Ke Koil." },
    { "en": "Apa Itu Arus Mula (Inrush Current)?", "id": "Arus Tinggi Sesaat Saat Perangkat Dinyalakan." },
    { "en": "Penyebab Arus Mula Pada Catu Daya?", "id": "Pengisian Kapasitor Filter Yang Kosong." },
    { "en": "Apa Itu 'Snubber Circuit'?", "id": "Rangkaian RC Untuk Melindungi Saklar Dari Lonjakan." },
    { "en": "Bagaimana Perilaku Tegangan Kapasitor Secara Matematis?", "id": "Harus Selalu Merupakan Fungsi Kontinu." },
    { "en": "Bagaimana Perilaku Arus Induktor Secara Matematis?", "id": "Harus Selalu Merupakan Fungsi Kontinu." },
    { "en": "Apa Yang Terjadi Jika Dua Sumber Ideal Berlawanan?", "id": "Secara Teori Menciptakan Situasi Mustahil." },
    { "en": "Contoh Situasi Mustahil?", "id": "Sumber Tegangan 5V Paralel Dengan Sumber 10V." },
    { "en": "Apa Itu Rangkaian Resonansi Kristal?", "id": "Osilator Sangat Stabil Menggunakan Kristal Kuarsa." },
    { "en": "Model Rangkaian Kristal Kuarsa?", "id": "Rangkaian RLC Seri Paralel Dengan Kapasitor." },
    { "en": "Kristal Memiliki Faktor Q Bagaimana?", "id": "Sangat Tinggi, Menghasilkan Stabilitas Frekuensi Tinggi." },
    { "en": "Apa Itu Frekuensi Nyquist?", "id": "Setengah Dari Frekuensi Sampling." },
    { "en": "Apa Itu 'Aliasing'?", "id": "Efek Sinyal Frekuensi Tinggi Muncul Sebagai Frekuensi Rendah." },
    { "en": "Filter Apa Yang Digunakan Untuk Mencegah Aliasing?", "id": "Filter Lolos-Rendah (Anti-Aliasing Filter)." },
    { "en": "Apa Itu 'Settling Time'?", "id": "Waktu Yang Dibutuhkan Respon Untuk Masuk Dan Tetap." },
    { "en": "Tetap Dalam Rentang Apa?", "id": "Dalam Persentase Kecil Dari Nilai Akhir." },
    { "en": "Apa Itu 'Rise Time'?", "id": "Waktu Yang Dibutuhkan Respon Naik Dari 10% Ke 90%." },
    { "en": "'Rise Time' Cepat Berarti Bandwidth Bagaimana?", "id": "Bandwidth Lebar." },
    { "en": "Apa Itu 'Delay Time'?", "id": "Waktu Yang Dibutuhkan Respon Mencapai 50% Nilai Akhir." },
    { "en": "Parameter Ini Digunakan Untuk Mengkarakterisasi Apa?", "id": "Respon Transien Sistem Orde Kedua." },
    { "en": "Bagaimana Cara Menyimpan Energi Di Medan Magnet?", "id": "Dengan Mengalirkan Arus Melalui Induktor." },
    { "en": "Bagaimana Cara Melepaskan Energi Dari Induktor?", "id": "Dengan Menghentikan Aliran Arus." },
    { "en": "Rangkaian Apa Yang Digunakan Di Lampu Neon?", "id": "Rangkaian RL (Ballast Induktif)." },
    { "en": "Fungsi Ballast Di Lampu Neon?", "id": "Menciptakan Tegangan Tinggi Awal Dan Membatasi Arus." },
    { "en": "Apa Itu Resonansi Dalam Struktur Sipil?", "id": "Getaran Berbahaya Akibat Angin Atau Gempa." },
    { "en": "Bagaimana Meredam Resonansi Gedung?", "id": "Menggunakan 'Tuned Mass Damper'." },
    { "en": "Analogi 'Tuned Mass Damper' Dalam Listrik?", "id": "Rangkaian RLC Penyerap." },
    { "en": "Apa Itu 'Grounding'?", "id": "Menghubungkan Rangkaian Ke Potensial Referensi Bumi." },
    { "en": "Tujuan Utama 'Grounding'?", "id": "Keselamatan Dan Mengurangi Gangguan (Noise)." },
    { "en": "Apa Itu 'Noise' Dalam Rangkaian?", "id": "Sinyal Listrik Yang Tidak Diinginkan." },
    { "en": "Filter Dapat Digunakan Untuk Menghilangkan 'Noise'?", "id": "Ya, Jika Frekuensi Noise Berbeda Dari Sinyal." },
    { "en": "Apa Itu Ferrite Bead?", "id": "Komponen Pasif Yang Menekan Noise Frekuensi Tinggi." },
    { "en": "Cara Kerja Ferrite Bead?", "id": "Bertindak Seperti Induktor Pada Frekuensi Tinggi." },
    { "en": "Di Mana Ferrite Bead Sering Ditemukan?", "id": "Pada Kabel USB Atau Kabel Power Laptop." },
    { "en": "Apa Itu Kapasitor Decoupling?", "id": "Kapasitor Untuk Menstabilkan Tegangan Catu Daya Lokal." },
    { "en": "Di Mana Kapasitor Decoupling Ditempatkan?", "id": "Sangat Dekat Dengan Pin Power IC." },
    { "en": "Apa Itu Persamaan Diferensial Homogen?", "id": "Persamaan Di Mana Sisi Kanan Sama Dengan Nol." },
    { "en": "Apa Itu Persamaan Diferensial Non-Homogen?", "id": "Persamaan Di Mana Sisi Kanan Adalah Fungsi Input." },
    { "en": "Solusi Lengkap Adalah Jumlah Solusi Apa?", "id": "Solusi Homogen Dan Solusi Partikular." },
    { "en": "Bagaimana Cara Menentukan Solusi Partikular?", "id": "Metode Koefisien Tak Tentu." },
    { "en": "Bentuk Solusi Partikular Bergantung Pada Apa?", "id": "Bentuk Fungsi Input (Sumber)." },
    { "en": "Apa Itu 'Kondisi Akhir'?", "id": "Nilai Tegangan/Arus Setelah Waktu Sangat Lama." },
    { "en": "Kondisi Akhir Sama Dengan Respon Apa?", "id": "Respon Paksa Atau Keadaan Tunak." },
    { "en": "Apa Itu Teorema Superposisi?", "id": "Respon Total Adalah Jumlah Respon Dari Tiap Sumber." },
    { "en": "Superposisi Berlaku Untuk Rangkaian Apa?", "id": "Hanya Untuk Rangkaian Linear." },
    { "en": "Saat Superposisi, Sumber Tegangan Lain Dibuat Apa?", "id": "Di-nolkan (Dihubung Singkat)." },
    { "en": "Saat Superposisi, Sumber Arus Lain Dibuat Apa?", "id": "Di-nolkan (Dibuka Rangkaiannya)." },
    { "en": "Apakah Superposisi Bisa Untuk Menghitung Daya?", "id": "Tidak, Karena Daya Tidak Linear (P=I²R)." },
    { "en": "Apa Itu Konduktor Ideal?", "id": "Bahan Dengan Resistansi Nol." },
    { "en": "Apa Itu Isolator Ideal?", "id": "Bahan Dengan Resistansi Tak Terhingga." },
    { "en": "Apa Itu Semikonduktor?", "id": "Bahan Dengan Sifat Antara Konduktor Dan Isolator." },
    { "en": "Contoh Semikonduktor?", "id": "Silikon Dan Germanium." },
    { "en": "Apa Itu Dioda?", "id": "Komponen Semikonduktor Yang Menyearahkan Arus." },
    { "en": "Apa Itu Transistor?", "id": "Komponen Semikonduktor Sebagai Saklar Atau Penguat." },
    { "en": "Apakah Dioda Dan Transistor Linear?", "id": "Tidak, Mereka Adalah Komponen Non-Linear." },
    { "en": "Bagaimana Menganalisis Rangkaian Dengan Dioda?", "id": "Menggunakan Model Potongan Linear Atau Model Ideal." },
    { "en": "Apa Itu 'Load Line Analysis'?", "id": "Metode Grafis Untuk Menganalisis Rangkaian Non-Linear." },
    { "en": "Apa Itu Titik Q (Quiescent Point)?", "id": "Titik Operasi DC Suatu Transistor." },
    { "en": "Apa Itu Rangkaian Pembiasan (Biasing Circuit)?", "id": "Rangkaian Untuk Menetapkan Titik Q." },
    { "en": "Kapasitor Digunakan Dalam Pembiasan Untuk Apa?", "id": "Memblokir DC Antar Tingkat Penguat." },
    { "en": "Apa Itu Model Sinyal Kecil?", "id": "Model Linear Dari Perangkat Non-Linear Di Sekitar Titik Q." },
    { "en": "Analisis AC Transistor Menggunakan Model Apa?", "id": "Model Sinyal Kecil." },
    { "en": "Apa Itu Efek Miller?", "id": "Peningkatan Kapasitansi Input Karena Penguatan." },
    { "en": "Apa Dampak Efek Miller?", "id": "Membatasi Respon Frekuensi Tinggi Penguat." },
    { "en": "Apa Itu 'Body Effect' Pada MOSFET?", "id": "Perubahan Tegangan Threshold Akibat Tegangan Substrat." },
    { "en": "Apa Itu Arus Bocor (Leakage Current)?", "id": "Arus Kecil Yang Mengalir Melalui Isolator." },
    { "en": "Apa Itu 'Thermal Runaway'?", "id": "Kondisi Di Mana Peningkatan Suhu Menyebabkan Peningkatan Arus." },
    { "en": "Apa Itu 'Heatsink'?", "id": "Komponen Untuk Membuang Panas Dari Perangkat Elektronik." },
    { "en": "Satuan Desibel (dB) Adalah Satuan Apa?", "id": "Satuan Logaritmik Untuk Rasio." },
    { "en": "Rasio Daya Dalam dB?", "id": "10 log₁₀(P₂/P₁)." },
    { "en": "Rasio Tegangan Dalam dB?", "id": "20 log₁₀(V₂/V₁)." },
    { "en": "Penguatan 0 dB Berarti Apa?", "id": "Tidak Ada Penguatan (Output Sama Dengan Input)." },
    { "en": "Penguatan 20 dB Berarti Tegangan Naik Berapa Kali?", "id": "Sepuluh Kali." },
    { "en": "Penguatan -3 dB Berarti Daya Turun Berapa?", "id": "Setengahnya." },
    { "en": "Ringkasan: Rangkaian RC Terdiri Dari Apa?", "id": "Resistor Dan Kapasitor." },
    { "en": "Ringkasan: Rangkaian RL Terdiri Dari Apa?", "id": "Resistor Dan Induktor." },
    { "en": "Ringkasan: Rangkaian RLC Terdiri Dari Apa?", "id": "Resistor, Induktor, Dan Kapasitor." },
    { "en": "Ringkasan: Kapasitor Menyimpan Energi Di?", "id": "Medan Listrik." },
    { "en": "Ringkasan: Induktor Menyimpan Energi Di?", "id": "Medan Magnet." },
    { "en": "Ringkasan: Resistor Mengubah Energi Menjadi?", "id": "Panas." },
    { "en": "Ringkasan: Konstanta Waktu RC?", "id": "τ = RC." },
    { "en": "Ringkasan: Konstanta Waktu RL?", "id": "τ = L/R." },
    { "en": "Ringkasan: Apa Yang Kontinu Di Kapasitor?", "id": "Tegangan." },
    { "en": "Ringkasan: Apa Yang Kontinu Di Induktor?", "id": "Arus." },
    { "en": "Ringkasan: Rangkaian RC Dan RL Orde Berapa?", "id": "Orde Pertama." },
    { "en": "Ringkasan: Rangkaian RLC Orde Berapa?", "id": "Orde Kedua." },
    { "en": "Ringkasan: Tiga Tipe Respon RLC?", "id": "Overdamped, Critically Damped, Underdamped." },
    { "en": "Ringkasan: Respon Underdamped Menghasilkan Apa?", "id": "Osilasi Teredam." },
    { "en": "Ringkasan: Resonansi Terjadi Ketika?", "id": "Reaktansi Induktif Sama Dengan Reaktansi Kapasitif." },
    { "en": "Ringkasan: Impedansi Adalah Hambatan Terhadap Arus?", "id": "Arus Bolak-balik (AC)." },
    { "en": "Kapasitor Ideal Memiliki Resistansi Berapa?", "id": "Tak Terhingga." },
    { "en": "Induktor Ideal Memiliki Resistansi Berapa?", "id": "Nol." },
    { "en": "Apa Yang Terjadi Pada Energi Jika Rangkaian Tanpa Sumber?", "id": "Energi Awal Akhirnya Hilang Di Resistor." },
    { "en": "Apa Itu 'Kondisi Akhir' Rangkaian?", "id": "Kondisi Setelah Waktu Sangat Lama." },
    { "en": "Jika Sumber DC, Kondisi Akhir Disebut Apa?", "id": "Keadaan Tunak DC." },
    { "en": "Dalam Keadaan Tunak DC, Induktor Menjadi Apa?", "id": "Hubung Singkat (Short Circuit)." },
    { "en": "Dalam Keadaan Tunak DC, Kapasitor Menjadi Apa?", "id": "Rangkaian Terbuka (Open Circuit)." },
    { "en": "Apa Itu 'Kondisi Awal' Rangkaian?", "id": "Kondisi Tepat Sebelum Terjadi Perubahan." },
    { "en": "Untuk Menentukan Respon Lengkap, Perlu Berapa Hal?", "id": "Tiga: Respon Akhir, Konstanta Waktu, Nilai Awal." },
    { "en": "Apa Itu Osilasi?", "id": "Gerakan Berulang Di Sekitar Titik Keseimbangan." },
    { "en": "Rangkaian Apa Yang Dapat Berosilasi?", "id": "Rangkaian LC Atau RLC Underdamped." },
    { "en": "Frekuensi Osilasi RLC Underdamped Disebut Apa?", "id": "Frekuensi Teredam." },
    { "en": "Apakah Filter Bisa Dibuat Tanpa Resistor?", "id": "Ya, Rangkaian LC." },
    { "en": "Filter LC Memiliki Respon Bagaimana?", "id": "Respon Sangat Tajam (Q Tinggi)." },
    { "en": "Apa Kerugian Filter LC?", "id": "Ukuran Induktor Besar Dan Mahal." },
    { "en": "Apa Itu Respon Impuls?", "id": "Output Ketika Input Adalah Sinyal Impuls." },
    { "en": "Apa Itu Respon Tangga?", "id": "Output Ketika Input Adalah Sinyal Tangga." },
    { "en": "Keduanya Adalah Cara Untuk Mengkarakterisasi Apa?", "id": "Perilaku Dinamis Suatu Sistem." },
    { "en": "Apakah Mungkin Membuat Induktor Pada Chip Silikon?", "id": "Sulit, Memakan Banyak Ruang." },
    { "en": "Desain IC Cenderung Menghindari Penggunaan Apa?", "id": "Induktor." },
    { "en": "Bagaimana Cara Membuat Filter Tanpa Induktor?", "id": "Menggunakan Filter RC Aktif Dengan Op-Amp." },
    { "en": "Apa Itu 'Gyrator'?", "id": "Rangkaian Aktif Yang Mensimulasikan Induktor." },
    { "en": "Gyrator Dibuat Menggunakan Apa?", "id": "Op-Amp Dan Kapasitor." },
    { "en": "Apa Hubungan Antara Domain Waktu Dan Frekuensi?", "id": "Dihubungkan Oleh Transformasi Fourier." },
    { "en": "Respon Impuls Dan Fungsi Transfer Adalah Pasangan Apa?", "id": "Pasangan Transformasi Fourier." },
    { "en": "Sinyal Sempit Di Domain Waktu, Menjadi Apa Di Domain Frekuensi?", "id": "Menjadi Lebar." },
    { "en": "Sinyal Lebar Di Domain Waktu, Menjadi Apa Di Domain Frekuensi?", "id": "Menjadi Sempit." },
    { "en": "Prinsip Ini Dikenal Sebagai Prinsip Apa?", "id": "Prinsip Ketidakpastian." },
    { "en": "Apa Itu 'Rise Time' Sebuah Filter?", "id": "Ukuran Kecepatan Respon Tangga." },
    { "en": "Hubungan Rise Time Dan Bandwidth?", "id": "Berbanding Terbalik." },
    { "en": "Filter Dengan Bandwidth Lebar Memiliki Rise Time?", "id": "Cepat." },
    { "en": "Filter Dengan Bandwidth Sempit Memiliki Rise Time?", "id": "Lambat." },
    { "en": "Apa Itu 'Group Delay'?", "id": "Ukuran Penundaan Rata-rata Sinyal Melalui Filter." },
    { "en": "Filter Dengan Fasa Linear Memiliki Group Delay Bagaimana?", "id": "Konstan." },
    { "en": "Mengapa Fasa Linear Penting?", "id": "Menghindari Distorsi Bentuk Gelombang." },
    { "en": "Filter Tipe Apa Yang Memiliki Fasa Linear Baik?", "id": "Filter Bessel." },
    { "en": "Filter Tipe Apa Yang Memiliki Respon Amplitudo Paling Datar?", "id": "Filter Butterworth." },
    { "en": "Filter Tipe Apa Yang Memiliki Roll-off Paling Tajam?", "id": "Filter Chebyshev Atau Elliptic." },
    { "en": "Apa Kerugian Filter Chebyshev?", "id": "Memiliki Riak (Ripple) Di Passband." },
    { "en": "Apa Itu 'Op-Amp'?", "id": "Penguat Diferensial Dengan Penguatan Sangat Tinggi." },
    { "en": "Apa Dua Aturan Emas Op-Amp Ideal?", "id": "Input Tidak Menarik Arus, Tegangan Input Sama." },
    { "en": "Apa Itu 'Virtual Ground' Pada Op-Amp?", "id": "Simpul Input Inverting Pada Konfigurasi Tertentu." },
    { "en": "Rangkaian Filter Sallen-Key Menggunakan Apa?", "id": "Op-Amp." },
    { "en": "Apa Itu 'Switched Capacitor Filter'?", "id": "Filter Yang Mensimulasikan Resistor Dengan Saklar Dan Kapasitor." },
    { "en": "Keuntungan 'Switched Capacitor Filter'?", "id": "Mudah Diimplementasikan Dalam IC." },
    { "en": "Apa Satuan Energi?", "id": "Joule (J)." },
    { "en": "Apa Satuan Daya?", "id": "Watt (W)." },
    { "en": "Satu Watt Sama Dengan Apa?", "id": "Satu Joule Per Detik." },
    { "en": "Apa Itu Efisiensi?", "id": "Rasio Daya Output Terhadap Daya Input." },
    { "en": "Efisiensi Selalu Bernilai Bagaimana?", "id": "Kurang Dari Atau Sama Dengan 100%." },
    { "en": "Apa Yang Menyebabkan Inefisiensi?", "id": "Kehilangan Energi (Contohnya, Panas Di Resistor)." },
    { "en": "Dapatkah Energi Diciptakan Atau Dimusnahkan?", "id": "Tidak, Energi Hanya Berubah Bentuk." },
    { "en": "Ini Adalah Prinsip Dari Hukum Apa?", "id": "Hukum Kekekalan Energi." },
    { "en": "Hukum Kirchhoff Adalah Bentuk Kekekalan Apa?", "id": "Kekekalan Muatan (KCL) Dan Energi (KVL)." },
    { "en": "Apakah Muatan Bisa Terakumulasi Di Sebuah Simpul?", "id": "Tidak, Menurut KCL." },
    { "en": "Tegangan Kapasitor Diukur Dalam Satuan?", "id": "Volt (V)." },
    { "en": "Arus Induktor Diukur Dalam Satuan?", "id": "Ampere (A)." },
    { "en": "Apa Itu Rangkaian 'Lossless'?", "id": "Rangkaian Tanpa Elemen Disipatif (Tanpa Resistor)." },
    { "en": "Contoh Rangkaian 'Lossless'?", "id": "Rangkaian LC Ideal." },
    { "en": "Apa Yang Terjadi Pada Energi Di Rangkaian 'Lossless'?", "id": "Energi Totalnya Selalu Konstan." },
    { "en": "Apa Itu 'Natural Frequency'?", "id": "Frekuensi Osilasi Sistem Tanpa Paksaan Eksternal." },
    { "en": "Apa Itu 'Forced Frequency'?", "id": "Frekuensi Sumber Paksaan Eksternal." },
    { "en": "Resonansi Terjadi Ketika Frekuensi Paksa Sama Dengan?", "id": "Frekuensi Alami Sistem." },
    { "en": "Apa Itu Impedansi Karakteristik?", "id": "Impedansi Saluran Transmisi Tak Terhingga." },
    { "en": "Apa Yang Terjadi Jika Impedansi Beban Tidak Cocok?", "id": "Terjadi Refleksi Gelombang." },
    { "en": "Refleksi Menyebabkan Apa?", "id": "Gelombang Berdiri (Standing Waves)." },
    { "en": "Apa Itu 'Voltage Standing Wave Ratio' (VSWR)?", "id": "Ukuran Ketidakcocokan Impedansi." },
    { "en": "Nilai VSWR Ideal Adalah?", "id": "Satu Banding Satu (1:1)." },
    { "en": "Bagaimana Konsep RLC Digunakan Di MRI?", "id": "Rangkaian Penala Untuk Mendeteksi Sinyal Resonansi Nuklir." },
    { "en": "Apa Itu 'Q-factor' Dalam Resonator MRI?", "id": "Menentukan Kualitas Gambar Dan Rasio Sinyal-Noise." },
    { "en": "Apakah Tubuh Manusia Memiliki Sifat Listrik?", "id": "Ya, Memiliki Resistansi Dan Kapasitansi." },
    { "en": "Rangkaian Apa Yang Digunakan Di Alat Pacu Jantung?", "id": "Rangkaian Pewaktu RC Untuk Mengontrol Denyut." },
    { "en": "Apa Itu Defibrilator?", "id": "Alat Yang Mengirim Kejut Listrik Ke Jantung." },
    { "en": "Prinsip Kerja Defibrilator Menggunakan Apa?", "id": "Pengosongan Kapasitor Berenergi Tinggi." },
    { "en": "Rangkaian Apa Yang Digunakan?", "id": "Rangkaian RLC Teredam." },
    { "en": "Mengapa Bentuk Gelombang Defibrilasi Penting?", "id": "Untuk Efektivitas Dan Mengurangi Kerusakan Jaringan." },
    { "en": "Apa Itu 'Skin Depth'?", "id": "Ukuran Seberapa Jauh Arus AC Menembus Konduktor." },
    { "en": "Pada Frekuensi Lebih Tinggi, 'Skin Depth' Bagaimana?", "id": "Menjadi Semakin Tipis." },
    { "en": "Apa Itu Kawat Litz?", "id": "Kawat Terdiri Dari Banyak Untaian Terisolasi." },
    { "en": "Mengapa Kawat Litz Digunakan?", "id": "Untuk Mengurangi 'Skin Effect' Pada Frekuensi Tinggi." },
    { "en": "Apa Tujuan Teorema Thevenin?", "id": "Menyederhanakan Rangkaian Linear Yang Kompleks." },
    { "en": "Rangkaian Ekuivalen Thevenin Terdiri Dari Apa?", "id": "Sumber Tegangan Seri Dengan Resistor." },
    { "en": "Apa Nama Sumber Tegangan Di Ekuivalen Thevenin?", "id": "Tegangan Thevenin (Vth)." },
    { "en": "Apa Nama Resistor Di Ekuivalen Thevenin?", "id": "Resistansi Thevenin (Rth)." },
    { "en": "Bagaimana Cara Mencari Tegangan Thevenin (Vth)?", "id": "Ukur Tegangan Rangkaian Terbuka (Voc)." },
    { "en": "Tegangan Rangkaian Terbuka (Voc) Diukur Di Mana?", "id": "Di Antara Dua Terminal Beban." },
    { "en": "Bagaimana Cara Mencari Resistansi Thevenin (Rth)?", "id": "Lihat Resistansi Ekuivalen Dari Terminal." },
    { "en": "Apa Yang Dilakukan Pada Sumber Saat Mencari Rth?", "id": "Semua Sumber Independen Dinonaktifkan." },
    { "en": "Bagaimana Menonaktifkan Sumber Tegangan Independen?", "id": "Menggantinya Dengan Hubung Singkat (Short Circuit)." },
    { "en": "Bagaimana Menonaktifkan Sumber Arus Independen?", "id": "Menggantinya Dengan Rangkaian Terbuka (Open Circuit)." },
    { "en": "Apakah Sumber Terkendali Dinonaktifkan Saat Mencari Rth?", "id": "Tidak, Sumber Terkendali Tetap Aktif." },
    { "en": "Jika Ada Sumber Terkendali, Bagaimana Mencari Rth?", "id": "Gunakan Sumber Uji (Test Source)." },
    { "en": "Sumber Uji Apa Yang Bisa Digunakan?", "id": "Sumber Tegangan Uji Atau Arus Uji." },
    { "en": "Rumus Rth Dengan Sumber Uji Tegangan (Vt)?", "id": "Rth = Vt / It (Arus Uji)." },
    { "en": "Apa Tujuan Teorema Norton?", "id": "Juga Untuk Menyederhanakan Rangkaian Linear." },
    { "en": "Rangkaian Ekuivalen Norton Terdiri Dari Apa?", "id": "Sumber Arus Paralel Dengan Resistor." },
    { "en": "Apa Nama Sumber Arus Di Ekuivalen Norton?", "id": "Arus Norton (In)." },
    { "en": "Apa Nama Resistor Di Ekuivalen Norton?", "id": "Resistansi Norton (Rn)." },
    { "en": "Bagaimana Hubungan Resistansi Norton Dan Thevenin?", "id": "Keduanya Sama (Rn = Rth)." },
    { "en": "Bagaimana Cara Mencari Arus Norton (In)?", "id": "Ukur Arus Hubung Singkat (Isc)." },
    { "en": "Arus Hubung Singkat (Isc) Diukur Di Mana?", "id": "Dengan Menghubung Singkat Dua Terminal Beban." },
    { "en": "Apa Hubungan Antara Vth, In, Dan Rth?", "id": "Vth = In * Rth (Hukum Ohm)." },
    { "en": "Teorema Thevenin Dan Norton Adalah Dual?", "id": "Ya, Mereka Adalah Konsep Dual." },
    { "en": "Transformasi Apa Yang Menghubungkan Keduanya?", "id": "Transformasi Sumber (Source Transformation)." },
    { "en": "Kapan Teorema Thevenin Lebih Mudah Digunakan?", "id": "Ketika Analisis Tegangan (Nodal) Lebih Mudah." },
    { "en": "Kapan Teorema Norton Lebih Mudah Digunakan?", "id": "Ketika Analisis Arus (Mesh) Lebih Mudah." },
    { "en": "Apa Manfaat Utama Teorema Ini?", "id": "Analisis Efek Perubahan Beban Menjadi Mudah." },
    { "en": "Setelah Rangkaian Disederhanakan, Apa Yang Dilakukan?", "id": "Hubungkan Kembali Beban Ke Rangkaian Ekuivalen." },
    { "en": "Arus Beban (IL) Dengan Thevenin?", "id": "IL = Vth / (Rth + RL)." },
    { "en": "Tegangan Beban (VL) Dengan Thevenin?", "id": "VL = Vth * (RL / (Rth + RL))." },
    { "en": "Teorema Ini Berlaku Untuk Rangkaian Apa?", "id": "Rangkaian Linear Bilateral." },
    { "en": "Apa Itu Rangkaian Bilateral?", "id": "Sifatnya Sama Walaupun Arah Arus Dibalik." },
    { "en": "Apakah Dioda Termasuk Komponen Bilateral?", "id": "Tidak, Dioda Adalah Unilateral." },
    { "en": "Apakah Teorema Ini Berlaku Untuk Rangkaian AC?", "id": "Ya, Dengan Menggunakan Impedansi." },
    { "en": "Dalam Rangkaian AC, Vth Dan In Menjadi Apa?", "id": "Fasor Tegangan Dan Fasor Arus." },
    { "en": "Dalam Rangkaian AC, Rth Menjadi Apa?", "id": "Impedansi Thevenin (Zth)." },
    { "en": "Bagaimana Cara Mencari Impedansi Thevenin (Zth)?", "id": "Sama Seperti Rth, Tapi Menggunakan Impedansi." },
    { "en": "Apa Itu Teorema Transfer Daya Maksimum?", "id": "Menjelaskan Kondisi Untuk Daya Maksimal Ke Beban." },
    { "en": "Kapan Terjadi Transfer Daya Maksimum Di Rangkaian DC?", "id": "Ketika Resistansi Beban Sama Dengan Resistansi Thevenin." },
    { "en": "Syarat Daya Maksimum: RL = ?", "id": "RL = Rth." },
    { "en": "Berapa Nilai Daya Maksimum Yang Ditransfer (Pmax)?", "id": "Pmax = Vth² / (4 * Rth)." },
    { "en": "Berapa Efisiensi Saat Terjadi Transfer Daya Maksimum?", "id": "Lima Puluh Persen." },
    { "en": "Mengapa Efisiensinya Hanya 50%?", "id": "Karena Daya Yang Sama Hilang Di Resistansi Thevenin." },
    { "en": "Di Mana Aplikasi Transfer Daya Maksimum Penting?", "id": "Sistem Komunikasi (Radio, Antena)." },
    { "en": "Mengapa Tidak Digunakan Dalam Sistem Tenaga Listrik?", "id": "Karena Efisiensi Rendah Tidak Dapat Diterima." },
    { "en": "Tujuan Utama Sistem Tenaga Listrik?", "id": "Efisiensi Tinggi, Bukan Daya Maksimum." },
    { "en": "Kapan Terjadi Transfer Daya Maksimum Di Rangkaian AC?", "id": "Ketika Impedansi Beban Adalah Konjugat Kompleks." },
    { "en": "Syarat Daya Maksimum AC: ZL = ?", "id": "ZL = Zth* (Konjugat Kompleks)." },
    { "en": "Jika Zth = R + jX, Maka ZL Harus?", "id": "ZL = R - jX." },
    { "en": "Apa Tujuan Membuat Reaktansi Beban Negatif?", "id": "Untuk Menghilangkan Reaktansi Sumber (Resonansi)." },
    { "en": "Apakah Teorema Thevenin Bisa Digunakan Berulang Kali?", "id": "Ya, Untuk Menyederhanakan Bagian-bagian Rangkaian." },
    { "en": "Terminal Yang Dianalisis Disebut Juga Apa?", "id": "Port." },
    { "en": "Teorema Ini Menganalisis Rangkaian Dari Sudut Pandang Siapa?", "id": "Dari Sudut Pandang Beban." },
    { "en": "Siapa Nama Penemu Teorema Thevenin?", "id": "Léon Charles Thévenin." },
    { "en": "Siapa Nama Penemu Teorema Norton?", "id": "Edward Lawry Norton." },
    { "en": "Apakah Beban (Load) Bagian Dari Perhitungan Vth?", "id": "Tidak, Beban Dilepaskan Terlebih Dahulu." },
    { "en": "Langkah Pertama Dalam Analisis Thevenin/Norton?", "id": "Identifikasi Dan Lepaskan Komponen Beban." },
    { "en": "Dapatkah Rth Bernilai Negatif?", "id": "Ya, Jika Rangkaian Mengandung Sumber Terkendali." },
    { "en": "Rth Negatif Berarti Rangkaian Bertindak Sebagai?", "id": "Sumber Energi." },
    { "en": "Cara Lain Mencari Rth Selain Mematikan Sumber?", "id": "Rth = Voc / Isc." },
    { "en": "Metode Rth = Voc / Isc Berguna Kapan?", "id": "Ketika Rangkaian Kompleks Atau Ada Sumber Terkendali." },
    { "en": "Apakah Perlu Menghitung Thevenin Dan Norton Keduanya?", "id": "Tidak, Cukup Satu Lalu Dikonversi." },
    { "en": "Apa Arti Fisik Dari Vth?", "id": "Tegangan Yang Dilihat Beban Jika Tidak Ada Arus." },
    { "en": "Apa Arti Fisik Dari In?", "id": "Arus Maksimum Yang Bisa Diberikan Ke Beban." },
    { "en": "Apa Arti Fisik Dari Rth?", "id": "Resistansi Internal Rangkaian Sumber." },
    { "en": "Jika Beban Adalah Variabel, Metode Apa Yang Terbaik?", "id": "Metode Thevenin Atau Norton." },
    { "en": "Apakah Teorema Ini Berguna Untuk Komponen Non-Linear?", "id": "Tidak, Hanya Untuk Komponen Linear." },
    { "en": "Langkah Apa Yang Paling Rawan Kesalahan?", "id": "Menghitung Rth Dengan Benar, Terutama Dengan Sumber Terkendali." },
    { "en": "Setelah Menemukan Rangkaian Ekuivalen, Apakah Rangkaian Asli Dilupakan?", "id": "Ya, Untuk Analisis Beban." },
    { "en": "Dapatkah Vth Atau In Bernilai Nol?", "id": "Ya, Jika Rangkaian Setimbang (Contoh: Jembatan Wheatstone)." },
    { "en": "Jika Vth=0, Rangkaian Ekuivalen Thevenin Menjadi Apa?", "id": "Hanya Sebuah Resistor Rth." },
    { "en": "Jika Rth=0, Rangkaian Ekuivalen Thevenin Menjadi Apa?", "id": "Sumber Tegangan Ideal Vth." },
    { "en": "Jika Rth Tak Hingga, Rangkaian Ekuivalen Norton Menjadi Apa?", "id": "Sumber Arus Ideal In." },
    { "en": "Teorema Superposisi Bisa Digunakan Mencari Vth?", "id": "Ya, Sangat Bisa." },
    { "en": "Apakah Analisis Nodal/Mesh Bisa Mencari Vth Dan Isc?", "id": "Ya, Itu Adalah Metode Utamanya." },
    { "en": "Beban Apa Yang Menarik Daya Maksimum Dari Sumber AC?", "id": "Beban Yang Cocok Secara Konjugat." },
    { "en": "Apa Itu Pencocokan Impedansi (Impedance Matching)?", "id": "Proses Menyamakan Impedansi Untuk Daya Maksimal." },
    { "en": "Alat Apa Yang Digunakan Untuk Pencocokan Impedansi?", "id": "Transformator Atau Jaringan LC." },
    { "en": "Mengapa Pencocokan Impedansi Penting Di Antena?", "id": "Untuk Transfer Daya Maksimal Dan Mencegah Refleksi." },
    { "en": "Jika Hanya Magnitudo ZL Yang Bisa Diubah, Syarat Pmax?", "id": "|ZL| = |Zth|." },
    { "en": "Teorema Thevenin Adalah Kasus Khusus Dari Teori Apa?", "id": "Teori Jaringan Dua Gerbang (Two-Port Network)." },
    { "en": "Apa Kelemahan Utama Teorema Ini?", "id": "Tidak Bisa Digunakan Untuk Menghitung Daya Internal." },
    { "en": "Untuk Menghitung Efisiensi Total, Perlu Rangkaian Apa?", "id": "Rangkaian Asli, Bukan Rangkaian Ekuivalen." },
    { "en": "Apa Itu Teorema Millman?", "id": "Menyederhanakan Rangkaian Dengan Cabang Paralel." },
    { "en": "Apakah Teorema Millman Terkait Dengan Thevenin/Norton?", "id": "Ya, Dapat Digunakan Untuk Menemukan Ekuivalennya." },
    { "en": "Terminal a-b Dipilih Di Mana?", "id": "Di Tempat Di Mana Penyederhanaan Diinginkan." },
    { "en": "Apakah Rangkaian Ekuivalen Unik?", "id": "Ya, Untuk Sepasang Terminal Tertentu." },
    { "en": "Jika Terminal Diubah, Apakah Ekuivalennya Berubah?", "id": "Ya, Vth Dan Rth Baru Harus Dihitung." },
    { "en": "Apa Itu 'Look-back Resistance'?", "id": "Istilah Lain Untuk Resistansi Thevenin." },
    { "en": "Apa Itu 'Driving Point Impedance'?", "id": "Istilah Lain Untuk Impedansi Thevenin." },
    { "en": "Bagaimana Jika Beban Sudah Diberikan?", "id": "Bisa Gunakan Thevenin Atau Metode Analisis Langsung." },
    { "en": "Kapan Thevenin Sangat Menghemat Waktu?", "id": "Ketika Hanya Perlu Tahu Arus/Tegangan Di Satu Komponen." },
    { "en": "Apa Itu Rangkaian Jembatan?", "id": "Rangkaian Dengan Empat Lengan Membentuk Berlian." },
    { "en": "Bagaimana Menganalisis Jembatan Tidak Seimbang?", "id": "Gunakan Thevenin Di Antara Titik Tengah Jembatan." },
    { "en": "Apa Kondisi Jembatan Wheatstone Seimbang?", "id": "Hasil Kali Resistor Berlawanan Adalah Sama." },
    { "en": "Tegangan Output Jembatan Seimbang?", "id": "Nol Volt." },
    { "en": "Vth Untuk Jembatan Seimbang Adalah?", "id": "Nol." },
    { "en": "Dapatkah Rth Dihitung Dengan Menyederhanakan Seri-Paralel?", "id": "Ya, Jika Tidak Ada Sumber Terkendali." },
    { "en": "Apa Yang Terjadi Pada Rth Jika Rangkaian Resonansi?", "id": "Rth Menjadi Murni Resistif." },
    { "en": "Apakah Teorema Thevenin Mengubah Perilaku Sisa Rangkaian?", "id": "Tidak, Hanya Menyederhanakan Bagian Tertentu." },
    { "en": "Apa Itu Op-Amp?", "id": "Penguat Diferensial Berpenguatan Sangat Tinggi." },
    { "en": "Op-Amp Adalah Komponen Aktif Atau Pasif?", "id": "Komponen Aktif, Membutuhkan Catu Daya." },
    { "en": "Apa Simbol Op-Amp?", "id": "Segitiga Dengan Dua Input Dan Satu Output." },
    { "en": "Apa Nama Dua Input Op-Amp?", "id": "Input Pembalik (-) Dan Non-Pembalik (+)." },
    { "en": "Apa Itu Penguatan Loop Terbuka (Open-Loop Gain)?", "id": "Penguatan Op-Amp Tanpa Umpan Balik." },
    { "en": "Berapa Nilai Penguatan Loop Terbuka Ideal?", "id": "Tak Terhingga." },
    { "en": "Apa Itu Impedansi Input Op-Amp?", "id": "Resistansi Antara Dua Terminal Input." },
    { "en": "Berapa Nilai Impedansi Input Ideal?", "id": "Tak Terhingga." },
    { "en": "Apa Artinya Impedansi Input Tak Terhingga?", "id": "Tidak Ada Arus Yang Mengalir Ke Input." },
    { "en": "Apa Itu Impedansi Output Op-Amp?", "id": "Resistansi Internal Di Terminal Output." },
    { "en": "Berapa Nilai Impedansi Output Ideal?", "id": "Nol." },
    { "en": "Apa Artinya Impedansi Output Nol?", "id": "Tegangan Output Tidak Dipengaruhi Beban." },
    { "en": "Apa Itu Umpan Balik (Feedback)?", "id": "Menghubungkan Sebagian Sinyal Output Kembali Ke Input." },
    { "en": "Apa Itu Umpan Balik Negatif?", "id": "Menghubungkan Output Ke Input Pembalik (-)." },
    { "en": "Apa Manfaat Umpan Balik Negatif?", "id": "Menstabilkan Penguatan Dan Mengurangi Distorsi." },
    { "en": "Apa Dua Aturan Emas Analisis Op-Amp Ideal?", "id": "Arus Input Nol, Tegangan Input Sama." },
    { "en": "Aturan Tegangan Input Sama Berlaku Kapan?", "id": "Ketika Umpan Balik Negatif Digunakan." },
    { "en": "Apa Itu 'Virtual Ground'?", "id": "Simpul Yang Tegangannya Nol Tapi Tidak Terhubung Ke Ground." },
    { "en": "Di Rangkaian Apa 'Virtual Ground' Terjadi?", "id": "Penguat Pembalik (Inverting Amplifier)." },
    { "en": "Apa Itu Penguat Pembalik?", "id": "Outputnya Berbeda Fasa 180 Derajat Dengan Input." },
    { "en": "Bagaimana Rumus Penguatan Penguat Pembalik?", "id": "Av = -Rf / Rin (Rf: Resistor Feedback)." },
    { "en": "Apa Itu Penguat Non-Pembalik?", "id": "Outputnya Sefasa Dengan Input." },
    { "en": "Bagaimana Rumus Penguatan Penguat Non-Pembalik?", "id": "Av = 1 + (Rf / Rin)." },
    { "en": "Apa Itu Pengikut Tegangan (Voltage Follower)?", "id": "Penguat Non-Pembalik Dengan Penguatan Satu." },
    { "en": "Bagaimana Konfigurasi Pengikut Tegangan?", "id": "Hubungkan Output Langsung Ke Input Pembalik." },
    { "en": "Apa Fungsi Pengikut Tegangan?", "id": "Sebagai Penyangga (Buffer), Mencocokkan Impedansi." },
    { "en": "Apa Itu Penguat Penjumlah (Summing Amplifier)?", "id": "Outputnya Adalah Jumlah Tertimbang Dari Beberapa Input." },
    { "en": "Rangkaian Apa Yang Digunakan Untuk Penguat Penjumlah?", "id": "Konfigurasi Penguat Pembalik Dengan Banyak Input." },
    { "en": "Apa Itu Penguat Diferensial (Differential Amplifier)?", "id": "Menguatkan Selisih Antara Dua Sinyal Input." },
    { "en": "Rumus Output Penguat Diferensial?", "id": "Vout = Av * (V₂ - V₁)." },
    { "en": "Apa Itu CMRR (Common-Mode Rejection Ratio)?", "id": "Kemampuan Menolak Sinyal Yang Sama Di Kedua Input." },
    { "en": "Berapa Nilai CMRR Ideal?", "id": "Tak Terhingga." },
    { "en": "Apa Itu Sinyal Mode-Bersama (Common-Mode)?", "id": "Sinyal Yang Muncul Bersamaan Di Kedua Input." },
    { "en": "Apa Itu Integrator Op-Amp?", "id": "Rangkaian Yang Menghasilkan Integral Dari Sinyal Input." },
    { "en": "Bagaimana Membuat Integrator Op-Amp?", "id": "Ganti Resistor Feedback Dengan Kapasitor." },
    { "en": "Apa Itu Diferensiator Op-Amp?", "id": "Rangkaian Yang Menghasilkan Turunan Dari Sinyal Input." },
    { "en": "Bagaimana Membuat Diferensiator Op-Amp?", "id": "Ganti Resistor Input Dengan Kapasitor." },
    { "en": "Masalah Apa Yang Dimiliki Diferensiator Praktis?", "id": "Tidak Stabil Dan Sensitif Terhadap Derau." },
    { "en": "Bagaimana Cara Menstabilkan Diferensiator?", "id": "Menambahkan Resistor Kecil Seri Dengan Kapasitor." },
    { "en": "Apa Itu Komparator (Comparator)?", "id": "Membandingkan Dua Tegangan Dan Memberi Output Tinggi/Rendah." },
    { "en": "Apakah Komparator Menggunakan Umpan Balik Negatif?", "id": "Tidak, Biasanya Bekerja Dalam Loop Terbuka." },
    { "en": "Apa Itu Pemicu Schmitt (Schmitt Trigger)?", "id": "Komparator Dengan Histeresis." },
    { "en": "Apa Fungsi Histeresis?", "id": "Mencegah 'Chattering' Output Dekat Titik Ambang." },
    { "en": "Bagaimana Pemicu Schmitt Dibuat?", "id": "Menggunakan Umpan Balik Positif." },
    { "en": "Apa Itu Tegangan Saturasi Op-Amp?", "id": "Tegangan Output Maksimum Dan Minimum." },
    { "en": "Tegangan Saturasi Dibatasi Oleh Apa?", "id": "Tegangan Catu Daya (+Vcc Dan -Vee)." },
    { "en": "Apa Itu 'Slew Rate'?", "id": "Laju Perubahan Tegangan Output Maksimum." },
    { "en": "Apa Satuan 'Slew Rate'?", "id": "Volt Per Mikrodetik (V/µs)." },
    { "en": "Apa Yang Terjadi Jika Sinyal Terlalu Cepat?", "id": "Output Akan Terdistorsi Karena Batasan Slew Rate." },
    { "en": "Apa Itu 'Gain-Bandwidth Product' (GBP)?", "id": "Hasil Kali Penguatan Dan Lebar Pita." },
    { "en": "Nilai GBP Untuk Op-Amp Tertentu Bagaimana?", "id": "Konstan." },
    { "en": "Jika Penguatan Dinaikkan, Lebar Pita Bagaimana?", "id": "Lebar Pita Menurun." },
    { "en": "Apa Itu Tegangan Ofset Input (Input Offset Voltage)?", "id": "Tegangan Diferensial Kecil Untuk Membuat Output Nol." },
    { "en": "Penyebab Tegangan Ofset?", "id": "Ketidaksempurnaan Dalam Rangkaian Internal Op-Amp." },
    { "en": "Apa Itu Arus Bias Input (Input Bias Current)?", "id": "Arus DC Kecil Yang Mengalir Ke Terminal Input." },
    { "en": "Bagaimana Cara Mengkompensasi Arus Bias?", "id": "Menambahkan Resistor Kompensasi." },
    { "en": "Apa Itu Filter Aktif?", "id": "Filter Yang Menggunakan Op-Amp." },
    { "en": "Keuntungan Filter Aktif Dibanding Pasif?", "id": "Dapat Memberi Penguatan, Impedansi Terkontrol, Tanpa Induktor." },
    { "en": "Contoh Topologi Filter Aktif?", "id": "Sallen-Key, Multiple Feedback." },
    { "en": "Apa Itu Osilator?", "id": "Rangkaian Yang Menghasilkan Sinyal Periodik Tanpa Input." },
    { "en": "Bagaimana Osilator Bekerja?", "id": "Menggunakan Umpan Balik Positif Untuk Menopang Osilasi." },
    { "en": "Apa Itu Kriteria Barkhausen?", "id": "Syarat Terjadinya Osilasi." },
    { "en": "Apa Dua Syarat Kriteria Barkhausen?", "id": "Penguatan Loop Satu, Pergeseran Fasa Total Nol." },
    { "en": "Contoh Rangkaian Osilator Op-Amp?", "id": "Osilator Jembatan Wien, Osilator Pergeseran Fasa." },
    { "en": "Apa Itu Penguat Instrumentasi?", "id": "Penguat Diferensial Presisi Tinggi." },
    { "en": "Ciri Khas Penguat Instrumentasi?", "id": "CMRR Sangat Tinggi, Impedansi Input Tinggi." },
    { "en": "Berapa Op-Amp Yang Digunakan Dalam Penguat Instrumentasi Klasik?", "id": "Tiga Op-Amp." },
    { "en": "Di Mana Penguat Instrumentasi Digunakan?", "id": "Pengukuran Sensor, Akuisisi Data." },
    { "en": "Apa Itu Catu Daya Ganda (Dual Supply)?", "id": "Menyediakan Tegangan Positif, Negatif, Dan Ground." },
    { "en": "Apa Itu Catu Daya Tunggal (Single Supply)?", "id": "Menyediakan Tegangan Positif Dan Ground." },
    { "en": "Bisakah Op-Amp Bekerja Dengan Catu Daya Tunggal?", "id": "Ya, Dengan Pembiasan Input Yang Tepat." },
    { "en": "Apa Itu Op-Amp 'Rail-to-Rail'?", "id": "Op-Amp Yang Outputnya Bisa Mencapai Tegangan Catu Daya." },
    { "en": "Penguatan Loop Tertutup (Closed-Loop Gain) Ditentukan Oleh Apa?", "id": "Komponen Umpan Balik Eksternal." },
    { "en": "Apakah Penguatan Loop Tertutup Bergantung Pada Op-Amp?", "id": "Hampir Tidak, Jika Penguatan Loop Terbuka Sangat Tinggi." },
    { "en": "Apa Itu Konverter Arus-ke-Tegangan?", "id": "Mengubah Sinyal Arus Input Menjadi Tegangan Output." },
    { "en": "Nama Lain Konverter Arus-ke-Tegangan?", "id": "Penguat Transimpedansi." },
    { "en": "Di Mana Penguat Transimpedansi Digunakan?", "id": "Dengan Fotodioda Dan Sensor Optik Lainnya." },
    { "en": "Apa Itu Konverter Tegangan-ke-Arus?", "id": "Menghasilkan Arus Output Yang Tergantung Tegangan Input." },
    { "en": "Nama Lain Konverter Tegangan-ke-Arus?", "id": "Penguat Transkonduktansi." },
    { "en": "Apa Itu 'Current Mirror'?", "id": "Rangkaian Yang Menyalin Arus Dari Satu Bagian Ke Bagian Lain." },
    { "en": "Apa Itu Penguat Logaritmik?", "id": "Outputnya Sebanding Dengan Logaritma Dari Input." },
    { "en": "Komponen Non-Linear Apa Yang Digunakan Di Penguat Logaritmik?", "id": "Dioda Atau Transistor Dalam Loop Umpan Balik." },
    { "en": "Apa Itu Penyearah Presisi (Precision Rectifier)?", "id": "Menyearahkan Sinyal Kecil Yang Tidak Bisa Oleh Dioda Biasa." },
    { "en": "Mengapa Disebut Presisi?", "id": "Karena Mengatasi Jatuh Tegangan Maju Dioda." },
    { "en": "Rangkaian Ini Disebut Juga Apa?", "id": "Superdioda." },
    { "en": "Apa Itu Rangkaian 'Sample and Hold'?", "id": "Mencuplik Tegangan Input Dan Menahannya Tetap." },
    { "en": "Komponen Kunci 'Sample and Hold'?", "id": "Saklar Elektronik Dan Kapasitor." },
    { "en": "Di Mana 'Sample and Hold' Digunakan?", "id": "Dalam Konverter Analog-ke-Digital (ADC)." },
    { "en": "Apakah Op-Amp Bisa Terbakar?", "id": "Ya, Jika Tegangan Catu Daya Terlalu Tinggi Atau Terbalik." },
    { "en": "Apa Itu Perlindungan Hubung Singkat Output?", "id": "Fitur Internal Yang Membatasi Arus Output." },
    { "en": "Apa Itu 'Power Op-Amp'?", "id": "Op-Amp Yang Dirancang Untuk Memberikan Arus Output Besar." },
    { "en": "Apa Itu 'Chopper-Stabilized Op-Amp'?", "id": "Op-Amp Dengan Tegangan Ofset Sangat Rendah." },
    { "en": "Bagaimana Notasi Nama Op-Amp Populer?", "id": "Contohnya Adalah 741 Atau LM324." },
    { "en": "Apa Itu 'Datasheet'?", "id": "Dokumen Yang Berisi Semua Spesifikasi Komponen." },
    { "en": "Mengapa Perlu Membaca 'Datasheet'?", "id": "Untuk Memahami Batasan Dan Karakteristik Op-Amp." },
    { "en": "Apa Itu Daya Sesaat (Instantaneous Power)?", "id": "p(t) = v(t) * i(t)." },
    { "en": "Daya Sesaat Berosilasi Pada Frekuensi Berapa?", "id": "Dua Kali Frekuensi Sumber." },
    { "en": "Apa Itu Daya Rata-rata (Average Power)?", "id": "Nilai Rata-rata Dari Daya Sesaat." },
    { "en": "Daya Rata-rata Juga Disebut Apa?", "id": "Daya Nyata Atau Daya Riil (Real Power)." },
    { "en": "Apa Satuan Daya Nyata?", "id": "Watt (W)." },
    { "en": "Komponen Apa Yang Mendisipasi Daya Nyata?", "id": "Hanya Resistor." },
    { "en": "Berapa Daya Rata-rata Diserap Induktor Ideal?", "id": "Nol Watt." },
    { "en": "Berapa Daya Rata-rata Diserap Kapasitor Ideal?", "id": "Nol Watt." },
    { "en": "Rumus Daya Rata-rata Dalam Rangkaian AC?", "id": "P = V_rms * I_rms * cos(θ)." },
    { "en": "Apa Itu V_rms Dan I_rms?", "id": "Nilai Efektif (Root Mean Square) Tegangan Dan Arus." },
    { "en": "Bagaimana Hubungan Nilai RMS Dan Puncak Sinusoidal?", "id": "V_rms = V_puncak / √2." },
    { "en": "Apa Itu Faktor Daya (Power Factor)?", "id": "Kosinus Dari Sudut Fasa (cos(θ))." },
    { "en": "θ Adalah Sudut Fasa Antara Apa?", "id": "Antara Tegangan Dan Arus." },
    { "en": "Berapa Nilai Faktor Daya?", "id": "Antara 0 Dan 1." },
    { "en": "Apa Artinya Faktor Daya Satu?", "id": "Rangkaian Murni Resistif, Tegangan Dan Arus Sefasa." },
    { "en": "Apa Artinya Faktor Daya Nol?", "id": "Rangkaian Murni Reaktif, Beda Fasa 90 Derajat." },
    { "en": "Apa Itu Faktor Daya Mendahului (Leading)?", "id": "Arus Mendahului Tegangan (Beban Kapasitif)." },
    { "en": "Apa Itu Faktor Daya Terlambat (Lagging)?", "id": "Arus Terlambat Dari Tegangan (Beban Induktif)." },
    { "en": "Apa Itu Daya Reaktif (Reactive Power)?", "id": "Daya Yang Berosilasi Antara Sumber Dan Beban." },
    { "en": "Apa Satuan Daya Reaktif?", "id": "Volt-Ampere Reactive (VAR)." },
    { "en": "Rumus Daya Reaktif (Q)?", "id": "Q = V_rms * I_rms * sin(θ)." },
    { "en": "Apa Itu Daya Tampak (Apparent Power)?", "id": "Hasil Kali V_rms Dan I_rms." },
    { "en": "Apa Satuan Daya Tampak?", "id": "Volt-Ampere (VA)." },
    { "en": "Rumus Daya Tampak (S)?", "id": "S = V_rms * I_rms." },
    { "en": "Apa Itu Segitiga Daya?", "id": "Hubungan Geometris Antara P, Q, Dan S." },
    { "en": "Sisi Datar Segitiga Daya Adalah?", "id": "Daya Nyata (P)." },
    { "en": "Sisi Tegak Segitiga Daya Adalah?", "id": "Daya Reaktif (Q)." },
    { "en": "Sisi Miring Segitiga Daya Adalah?", "id": "Daya Tampak (S)." },
    { "en": "Hubungan Matematis Segitiga Daya?", "id": "S² = P² + Q²." },
    { "en": "Apa Itu Daya Kompleks (Complex Power)?", "id": "Representasi Vektor Daya (S = P + jQ)." },
    { "en": "Rumus Daya Kompleks?", "id": "S = V_fasor * I_fasor_konjugat." },
    { "en": "Mengapa Menggunakan Konjugat Arus?", "id": "Agar Sesuai Dengan Definisi Segitiga Daya." },
    { "en": "Magnitudo Dari Daya Kompleks Adalah?", "id": "Daya Tampak (S)." },
    { "en": "Bagian Riil Dari Daya Kompleks Adalah?", "id": "Daya Nyata (P)." },
    { "en": "Bagian Imajiner Dari Daya Kompleks Adalah?", "id": "Daya Reaktif (Q)." },
    { "en": "Mengapa Perlu Koreksi Faktor Daya?", "id": "Untuk Mengurangi Arus Total Dan Kehilangan Daya." },
    { "en": "Beban Industri Biasanya Bersifat Apa?", "id": "Induktif (Contoh: Motor Listrik)." },
    { "en": "Bagaimana Cara Memperbaiki Faktor Daya Lagging?", "id": "Menambahkan Kapasitor Secara Paralel Dengan Beban." },
    { "en": "Apa Fungsi Kapasitor Koreksi?", "id": "Menyuplai Daya Reaktif Yang Dibutuhkan Beban Induktif." },
    { "en": "Apa Target Faktor Daya Yang Diinginkan?", "id": "Mendekati Satu (Biasanya Di Atas 0.95)." },
    { "en": "Apa Itu Sistem Tenaga Tiga Fasa?", "id": "Pembangkitan Dan Transmisi Menggunakan Tiga Sumber AC." },
    { "en": "Apa Keuntungan Sistem Tiga Fasa?", "id": "Lebih Efisien Dan Memberikan Daya Konstan." },
    { "en": "Bagaimana Urutan Fasa Sumber Tiga Fasa?", "id": "Berbeda Fasa 120 Derajat Satu Sama Lain." },
    { "en": "Apa Urutan Fasa Yang Umum?", "id": "Urutan Positif (abc)." },
    { "en": "Apa Itu Beban Seimbang (Balanced Load)?", "id": "Ketika Impedansi Ketiga Fasa Sama." },
    { "en": "Apa Konsekuensi Beban Seimbang?", "id": "Arus Di Saluran Netral Adalah Nol." },
    { "en": "Bagaimana Menganalisis Sistem Tiga Fasa Seimbang?", "id": "Cukup Menganalisis Satu Fasa (Analisis Per-Fasa)." },
    { "en": "Apa Itu Hubungan Bintang (Wye atau Y)?", "id": "Satu Ujung Dari Setiap Fasa Terhubung Ke Titik Netral." },
    { "en": "Apa Itu Hubungan Delta (Δ)?", "id": "Ketiga Fasa Terhubung Ujung Ke Ujung Membentuk Loop." },
    { "en": "Apa Itu Tegangan Fasa (Vp)?", "id": "Tegangan Antara Saluran Dan Netral." },
    { "en": "Apa Itu Tegangan Saluran (V_L)?", "id": "Tegangan Antara Dua Saluran." },
    { "en": "Hubungan Tegangan Di Koneksi Bintang?", "id": "V_L = √3 * Vp." },
    { "en": "Apa Itu Arus Fasa (Ip)?", "id": "Arus Yang Mengalir Melalui Satu Impedansi Fasa." },
    { "en": "Apa Itu Arus Saluran (I_L)?", "id": "Arus Yang Mengalir Di Saluran Transmisi." },
    { "en": "Hubungan Arus Di Koneksi Bintang?", "id": "I_L = Ip." },
    { "en": "Hubungan Tegangan Di Koneksi Delta?", "id": "V_L = Vp." },
    { "en": "Hubungan Arus Di Koneksi Delta?", "id": "I_L = √3 * Ip." },
    { "en": "Bagaimana Menghitung Daya Total Tiga Fasa?", "id": "Tiga Kali Daya Satu Fasa." },
    { "en": "Rumus Daya Total Tiga Fasa (P_T)?", "id": "P_T = √3 * V_L * I_L * cos(θ)." },
    { "en": "θ Di Rumus Daya Tiga Fasa Adalah Sudut Apa?", "id": "Sudut Impedansi Fasa." },
    { "en": "Bagaimana Cara Mengukur Daya Tiga Fasa?", "id": "Menggunakan Metode Dua Wattmeter." },
    { "en": "Apa Itu Transformasi Delta-Ke-Bintang?", "id": "Mengubah Konfigurasi Beban Dari Delta Ke Bintang." },
    { "en": "Mengapa Perlu Transformasi Ini?", "id": "Untuk Menyederhanakan Analisis Rangkaian." },
    { "en": "Rumus Konversi R_Y Dari R_Δ?", "id": "R_Y = (R₁R₂) / (R₁ + R₂ + R₃)." },
    { "en": "Apa Itu Saluran Netral?", "id": "Kawat Yang Terhubung Ke Titik Netral Koneksi Bintang." },
    { "en": "Fungsi Saluran Netral Di Beban Tidak Seimbang?", "id": "Membawa Arus Ketidakseimbangan." },
    { "en": "Apa Itu 'Grounding' Sistem Tenaga?", "id": "Menghubungkan Titik Netral Ke Tanah." },
    { "en": "Apa Tujuan 'Grounding'?", "id": "Keselamatan Dan Stabilitas Sistem." },
    { "en": "Apa Itu Generator Sinkron?", "id": "Mesin Yang Menghasilkan Tenaga Listrik AC Tiga Fasa." },
    { "en": "Apa Itu Motor Induksi?", "id": "Motor Listrik AC Yang Paling Umum Digunakan." },
    { "en": "Apakah Motor Induksi Beban Seimbang?", "id": "Ya, Motor Tiga Fasa Adalah Beban Seimbang." },
    { "en": "Apa Warna Kabel Fasa Di Indonesia?", "id": "Hitam, Coklat, Abu-abu (Standar Baru)." },
    { "en": "Apa Warna Kabel Netral Di Indonesia?", "id": "Biru." },
    { "en": "Apa Warna Kabel Tanah (Ground) Di Indonesia?", "id": "Hijau-Kuning." },
    { "en": "Tegangan Standar Jala-jala Satu Fasa Di Indonesia?", "id": "Dua Ratus Dua Puluh Volt (220 V)." },
    { "en": "Tegangan Ini Adalah Tegangan Fasa Atau Saluran?", "id": "Tegangan Fasa (Antara Fasa Dan Netral)." },
    { "en": "Berapa Tegangan Saluran Sistem Tiga Fasa Di Indonesia?", "id": "Tiga Ratus Delapan Puluh Volt (380 V)." },
    { "en": "Mengapa Burung Bisa Bertengger Di Kabel Tegangan Tinggi?", "id": "Karena Tidak Ada Beda Potensial Di Tubuhnya." },
    { "en": "Apa Yang Terjadi Jika Burung Menyentuh Dua Kabel Sekaligus?", "id": "Akan Tersetrum Karena Terbentuk Jalur Arus." },
    { "en": "Apa Itu Kilowatt-hour (kWh)?", "id": "Satuan Energi Yang Digunakan Perusahaan Listrik." },
    { "en": "Satu kWh Sama Dengan Berapa Joule?", "id": "Tiga Koma Enam Mega Joule (3.6 MJ)." },
    { "en": "Daya Sesaat Tiga Fasa Seimbang Bagaimana?", "id": "Konstan, Tidak Berdenyut Seperti Satu Fasa." },
    { "en": "Manfaat Daya Konstan?", "id": "Operasi Motor Lebih Halus Dan Efisien." },
    { "en": "Apa Itu Komponen Simetris?", "id": "Metode Untuk Menganalisis Sistem Tiga Fasa Tidak Seimbang." },
    { "en": "Apa Tiga Komponen Simetris Itu?", "id": "Urutan Positif, Negatif, Dan Nol." },
    { "en": "Apa Itu Gardu Listrik (Substation)?", "id": "Fasilitas Untuk Mengubah Tingkat Tegangan Listrik." },
    { "en": "Mengapa Tegangan Perlu Dinaikkan Untuk Transmisi?", "id": "Untuk Mengurangi Arus Dan Kehilangan Daya (I²R)." },
    { "en": "Alat Apa Yang Digunakan Untuk Mengubah Tegangan?", "id": "Transformator (Trafo)." },
    { "en": "Apa Itu 'Blackout'?", "id": "Pemadaman Listrik Total Di Area Yang Luas." },
    { "en": "Penyebab 'Blackout'?", "id": "Kegagalan Beruntun (Cascading Failure) Dalam Jaringan." },
    { "en": "Apa Itu 'Smart Grid'?", "id": "Jaringan Listrik Modern Dengan Komunikasi Digital." },
    { "en": "Manfaat 'Smart Grid'?", "id": "Meningkatkan Efisiensi, Keandalan, Dan Integrasi Energi Terbarukan." },
    { "en": "Apa Itu Harmonisa Dalam Sistem Tenaga?", "id": "Tegangan Atau Arus Dengan Frekuensi Kelipatan Fundamental." },
    { "en": "Penyebab Harmonisa?", "id": "Beban Non-Linear (Elektronika Daya)." },
    { "en": "Dampak Negatif Harmonisa?", "id": "Pemanasan Berlebih, Gangguan, Efisiensi Menurun." },
    { "en": "Bagaimana Mengatasi Harmonisa?", "id": "Menggunakan Filter Harmonisa." },
    { "en": "Apakah PLN Menagih Daya Reaktif?", "id": "Ya, Untuk Pelanggan Industri Dengan Faktor Daya Rendah." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
