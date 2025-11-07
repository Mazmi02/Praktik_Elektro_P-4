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


  { "en": "Apa Itu Sensor Gas Katalitik (Catalytic)?", "id": "Mendeteksi Gas Mudah Terbakar (Perubahan Resistansi)." },
  { "en": "Apa Itu Sensor Gas Inframerah (Infrared/IR)?", "id": "Mendeteksi Gas (Penyerapan Spektrum) Inframerah." },
  { "en": "Apa Itu Sensor Gas Elektrokima (Electrochemical)?", "id": "Mendeteksi Gas Beracun (Reaksi Kimia, Hasilkan Arus)." },
  { "en": "Apa Itu Sensor Gas Oksida Logam (MOS)?", "id": "Sensor (Resistansi Berubah) Mendeteksi Berbagai Gas." },
  { "en": "Apa Itu Batas Ledak Bawah (LEL)?", "id": "Konsentrasi Gas (Minimum) Yang Dapat Meledak." },
  { "en": "Apa Kepanjangan LEL (Lower Explosive Limit)?", "id": "Batas Ledak Bawah." },
  { "en": "Apa Itu Batas Ledak Atas (UEL)?", "id": "Konsentrasi Gas (Maksimum) Yang Dapat Meledak." },
  { "en": "Apa Kepanjangan UEL (Upper Explosive Limit)?", "id": "Batas Ledak Atas." },
  { "en": "Apa Itu Nilai Ambang Batas (TLV)?", "id": "Batas (Paparan) Zat Kimia (Aman) Bagi Pekerja." },
  { "en": "Apa Kepanjangan TLV (Threshold Limit Value)?", "id": "Nilai Ambang Batas." },
  { "en": "Apa Itu Detektor Empat Gas (Four-Gas Detector)?", "id": "Detektor (Portabel) Mengukur O2, LEL, CO, H2S." },
  { "en": "Apa Itu Kalibrasi Bump (Bump Test) Detektor Gas?", "id": "Tes (Fungsional) Singkat (Memastikan) Sensor Merespon." },
  { "en": "Apa Itu Kalibrasi Penuh (Full Calibration) Detektor Gas?", "id": "Mengatur (Akurasi) Sensor (Menggunakan) Gas Standar." },
  { "en": "Apa Itu Kontroler Pid (Photoionization Detector)?", "id": "Sensor (Sensitif) Mendeteksi Senyawa Organik Volatil (VOC)." },
  { "en": "Apa Kepanjangan VOC (Volatile Organic Compounds)?", "id": "Senyawa Organik Volatil." },
  { "en": "Apa Itu Representasi Ruang Keadaan (State-Space)?", "id": "Model (Matematis) Sistem Kontrol (Matriks A, B, C, D)." },
  { "en": "Apa Itu Variabel Keadaan (State Variable)?", "id": "Variabel (Internal) Menggambarkan Status Sistem." },
  { "en": "Apa Itu Matriks A (Matriks Sistem)?", "id": "Matriks (Menggambarkan) Dinamika Internal Sistem." },
  { "en": "Apa Itu Matriks B (Matriks Input)?", "id": "Matriks (Menggambarkan) Pengaruh Input Ke Keadaan." },
  { "en": "Apa Itu Matriks C (Matriks Output)?", "id": "Matriks (Menggambarkan) Pengaruh Keadaan Ke Output." },
  { "en": "Apa Itu Matriks D (Matriks Umpan Maju)?", "id": "Matriks (Pengaruh) Input Langsung Ke Output." },
  { "en": "Apa Itu Keterkontrolan (Controllability)?", "id": "Kemampuan (Input) Mengatur Semua Variabel Keadaan." },
  { "en": "Apa Itu Keteramatan (Observability)?", "id": "Kemampuan (Output) Mengetahui Semua Variabel Keadaan." },
  { "en": "Apa Itu Penempatan Kutub (Pole Placement)?", "id": "Metode (Desain Kontrol) Menempatkan Kutub Loop Tertutup." },
  { "en": "Apa Itu Pengamat Keadaan (State Observer)?", "id": "Sistem (Estimasi) Variabel Keadaan (Yang Tidak Terukur)." },
  { "en": "Apa Itu Pengamat Luenberger (Luenberger Observer)?", "id": "Tipe (Pengamat Keadaan) Paling Umum." },
  { "en": "Apa Itu Kontrol Optimal (Optimal Control)?", "id": "Desain (Kontroler) Meminimalkan Indeks Kinerja (Biaya)." },
  { "en": "Apa Itu Kontrol LQR (Linear Quadratic Regulator)?", "id": "Kontroler (Optimal) Meminimalkan Fungsi Biaya Kuadratik." },
  { "en": "Apa Itu Filter Kalman (Kalman Filter)?", "id": "Pengamat (Optimal) Estimasi Keadaan (Dalam Sistem Bernoise)." },
  { "en": "Apa Itu Sistem MIMO (Multiple-Input Multiple-Output)?", "id": "Sistem (Kontrol) Banyak Input Dan Banyak Output." },
  { "en": "Apa Itu Sistem SISO (Single-Input Single-Output)?", "id": "Sistem (Kontrol) Satu Input Dan Satu Output." },
  { "en": "Apa Itu Kontrol Adaptif (Adaptive Control)?", "id": "Kontroler (Menyesuaikan) Parameternya (Saat Sistem Berubah)." },
  { "en": "Apa Itu Kontrol Kuat (Robust Control)?", "id": "Kontroler (Tahan) Terhadap Ketidakpastian Model Sistem." },
  { "en": "Apa Itu Kontrol Prediktif Model (MPC)?", "id": "Kontroler (Menggunakan Model) Memprediksi Perilaku Masa Depan." },
  { "en": "Apa Kepanjangan MPC (Model Predictive Control)?", "id": "Kontrol Prediktif Model." },
  { "en": "Apa Itu Ruang (Workspace) Robot?", "id": "Area (Total) Yang Dapat Dijangkau Ujung (End-Effector) Robot." },
  { "en": "Apa Itu Singularitas (Singularity) Robot?", "id": "Konfigurasi (Robot) Kehilangan Derajat Kebebasan (DOF)." },
  { "en": "Apa Itu Titik Pusat Alat (TCP)?", "id": "Titik (Fokus) Kerja Di Ujung (End-Effector) Robot." },
  { "en": "Apa Kepanjangan TCP (Tool Center Point)?", "id": "Titik Pusat Alat." },
  { "en": "Apa Itu Pengajaran (Teaching) Robot?", "id": "Proses (Memprogram) Robot (Merekam Titik-Titik) Koordinat." },
  { "en": "Apa Itu Teach Pendant (Pendant Pengajar)?", "id": "Perangkat (Genggam) Kontrol Manual Dan Pemrograman Robot." },
  { "en": "Apa Itu Pemrograman Offline (Offline Programming) Robot?", "id": "Memprogram (Robot) Menggunakan Simulasi Komputer (Tanpa Robot Fisik)." },
  { "en": "Apa Itu Interpolasi Sambungan (Joint Interpolation)?", "id": "Pergerakan (Robot) Antar Titik (Setiap Sendi) Bergerak Mandiri." },
  { "en": "Apa Itu Interpolasi Linear (Linear Interpolation)?", "id": "Pergerakan (Robot) Ujung TCP (Bergerak) Garis Lurus." },
  { "en": "Apa Itu Interpolasi Lingkaran (Circular Interpolation)?", "id": "Pergerakan (Robot) Ujung TCP (Bergerak) Membentuk Lingkaran." },
  { "en": "Apa Itu Sensor Gaya/Torsi (Force/Torque Sensor) Robot?", "id": "Sensor (Di Pergelangan) Mengukur Gaya Interaksi." },
  { "en": "Apa Itu Kontrol Kepatuhan (Compliance Control) Robot?", "id": "Robot (Dapat) Menyesuaikan Gerakan (Berdasarkan Gaya Sentuh)." },
  { "en": "Apa Itu Visi Robot (Robot Vision)?", "id": "Penggunaan (Kamera) Memandu Gerakan Robot." },
  { "en": "Apa Itu Kalibrasi Kamera (Camera Calibration)?", "id": "Proses (Menentukan) Parameter Internal Dan Eksternal Kamera." },
  { "en": "Apa Itu Pemrosesan Citra (Image Processing)?", "id": "Mengubah (Gambar) Menjadi Data (Mendeteksi Tepi, Bentuk)." },
  { "en": "Apa Itu AGV (Automated Guided Vehicle)?", "id": "Robot (Kendaraan) Bergerak Otomatis (Mengikuti Jalur)." },
  { "en": "Apa Itu AMR (Autonomous Mobile Robot)?", "id": "Robot (Kendaraan) Bergerak Otonom (Tanpa Jalur, Navigasi)." },
  { "en": "Apa Beda AGV (Automated Guided Vehicle) Dan AMR (Autonomous Mobile Robot)?", "id": "AGV (Ikut Jalur), AMR (Otonom, Navigasi)." },
  { "en": "Apa Itu SLAM (Simultaneous Localization and Mapping)?", "id": "AMR (Membangun Peta) Sambil Melacak Lokasi Sendiri." },
  { "en": "Apa Itu LiDAR (Light Detection and Ranging)?", "id": "Sensor (Laser Berputar) Untuk Navigasi SLAM." },
  { "en": "Apa Itu ROS (Robot Operating System)?", "id": "Kerangka Kerja (Perangkat Lunak) Fleksibel Untuk Robotika." },
  { "en": "Apa Itu Pneumatika (Pneumatics)?", "id": "Sistem (Otomasi) Menggunakan Udara Bertekanan." },
  { "en": "Apa Itu Hidrolika (Hydraulics)?", "id": "Sistem (Otomasi) Menggunakan Cairan Bertekanan (Oli)." },
  { "en": "Apa Keunggulan Pneumatika?", "id": "Cepat, Bersih, Murah, Aman (Tidak Mudah Terbakar)." },
  { "en": "Apa Keunggulan Hidrolika?", "id": "Kekuatan (Gaya) Sangat Besar, Kontrol Presisi." },
  { "en": "Apa Itu Kompresor (Compressor)?", "id": "Mesin (Menghasilkan) Udara Bertekanan." },
  { "en": "Apa Itu Unit FRL (Filter-Regulator-Lubricator)?", "id": "Unit (Persiapan) Udara (Saring, Atur Tekanan, Lumasi)." },
  { "en": "Apa Itu Katup Kontrol Arah (Directional Control Valve)?", "id": "Katup (Mengatur) Arah Aliran Udara Pneumatik." },
  { "en": "Apa Itu Katup 3/2 (Tiga Port, Dua Posisi)?", "id": "Katup (Umum) Mengontrol Silinder Aksi Tunggal." },
  { "en": "Apa Itu Katup 5/2 (Lima Port, Dua Posisi)?", "id": "Katup (Umum) Mengontrol Silinder Aksi Ganda." },
  { "en": "Apa Itu Silinder Aksi Tunggal (Single-Acting)?", "id": "Silinder (Maju) Tekanan Udara, (Mundur) Pegas." },
  { "en": "Apa Itu Silinder Aksi Ganda (Double-Acting)?", "id": "Silinder (Maju Dan Mundur) Tekanan Udara." },
  { "en": "Apa Itu Katup Kontrol Aliran (Flow Control Valve)?", "id": "Katup (Mengatur) Kecepatan Gerakan Silinder." },
  { "en": "Apa Itu Peredam (Silencer/Muffler) Pneumatik?", "id": "Mengurangi (Kebisingan) Suara Udara Buang." },
  { "en": "Apa Itu Pompa Hidrolik (Hydraulic Pump)?", "id": "Mesin (Menghasilkan) Aliran Oli Bertekanan." },
  { "en": "Apa Itu Tangki Hidrolik (Hydraulic Reservoir)?", "id": "Wadah (Menyimpan) Oli Hidrolik." },
  { "en": "Apa Itu Akumulator (Accumulator) Hidrolik?", "id": "Menyimpan (Energi) Tekanan Hidrolik (Menggunakan Gas)." },
  { "en": "Apa Itu Motor Hidrolik (Hydraulic Motor)?", "id": "Aktuator (Mengubah) Tekanan Hidrolik Menjadi Gerak Putar." },
  { "en": "Apa Itu Katup Proporsional (Proportional Valve)?", "id": "Katup (Kontrol Analog) Aliran/Tekanan Presisi." },
  { "en": "Apa Itu Katup Servo (Servo Valve)?", "id": "Katup (Kontrol) Performa Sangat Tinggi (Sistem Servo-Hidrolik)." },
  { "en": "Apa Itu Sistem Tenaga Fluida (Fluid Power)?", "id": "Istilah (Umum) Mencakup Pneumatika Dan Hidrolika." },
  { "en": "Apa Itu Diagram Sirkuit Pneumatika/Hidrolika?", "id": "Gambar (Simbol Standar) Logika Aliran Sistem Fluida." },
  { "en": "Apa Itu Standar ISO (International Organization for Standardization) 1219?", "id": "Standar (Internasional) Simbol Grafis Tenaga Fluida." },
  { "en": "Apa Itu Pelumas (Lubricant)?", "id": "Zat (Oli, Gemuk) Mengurangi Gesekan Antar Permukaan." },
  { "en": "Apa Itu Viskositas (Viscosity)?", "id": "Ukuran (Kekentalan) Fluida (Resistansi Terhadap Aliran)." },
  { "en": "Apa Itu Indeks Viskositas (Viscosity Index/VI)?", "id": "Ukuran (Perubahan) Viskositas Terhadap Suhu." },
  { "en": "Apa Itu Gemuk (Grease)?", "id": "Pelumas (Semi-Padat) Campuran Oli Dan Pengental (Sabun)." },
  { "en": "Apa Itu Tribologi (Tribology)?", "id": "Ilmu (Mempelajari) Gesekan, Keausan, Dan Pelumasan." },
  { "en": "Apa Itu Keausan (Wear)?", "id": "Hilangnya (Material) Permukaan Akibat Gesekan Mekanis." },
  { "en": "Apa Itu Keausan Abrasif (Abrasive Wear)?", "id": "Keausan (Goresan) Akibat Partikel Keras (Kontaminasi)." },
  { "en": "Apa Itu Keausan Adhesif (Adhesive Wear)?", "id": "Keausan (Pelekatan) Akibat Kontak Logam-Ke-Logam." },
  { "en": "Apa Itu Pelumasan Batas (Boundary Lubrication)?", "id": "Lapisan (Film) Pelumas Sangat Tipis (Kontak Permukaan)." },
  { "en": "Apa Itu Pelumasan Hidrodinamik (Hydrodynamic Lubrication)?", "id": "Permukaan (Sepenuhnya) Terpisah Oleh Lapisan Pelumas (Film)." },
  { "en": "Apa Itu Analisis Minyak (Oil Analysis)?", "id": "Mendeteksi (Partikel Aus, Kontaminasi) Kesehatan Mesin." },
  { "en": "Apa Itu Spektroskopi (Spectroscopy) Oli?", "id": "Menganalisis (Kandungan Logam) Partikel Aus Dalam Oli." },
  { "en": "Apa Itu Viskometer (Viscometer)?", "id": "Alat (Mengukur) Viskositas (Kekentalan) Cairan." },
  { "en": "Apa Itu Perhitungan Partikel (Particle Counting) Oli?", "id": "Menghitung (Jumlah Partikel) Kontaminan Dalam Oli." },
  { "en": "Apa Itu Kode Kebersihan ISO (ISO Cleanliness Code)?", "id": "Standar (Mengukur) Tingkat Kebersihan Oli Hidrolik." },
  { "en": "Apa Itu Filtrasi (Filtration) Oli?", "id": "Proses (Membersihkan) Oli (Menyaring Kontaminan Padat)." },
  { "en": "Apa Itu Peringkat Beta (Beta Ratio) Filter?", "id": "Ukuran (Efisiensi) Filter Menangkap Partikel." },
  { "en": "Apa Itu Peringkat Mikron (Micron Rating) Filter?", "id": "Ukuran (Partikel) Yang Dapat Ditangkap Filter." },
  { "en": "Apa Itu Filter Absolut (Absolute Rating)?", "id": "Filter (Menangkap) 99.9 Persen Partikel Ukuran Tertentu." },
  { "en": "Apa Itu Filter Nominal (Nominal Rating)?", "id": "Filter (Menangkap) Persentase (Rendah) Partikel Ukuran Tertentu." },
  { "en": "Apa Itu Desikan (Desiccant) Breather?", "id": "Filter (Pernapasan) Tangki (Menyerap Kelembaban Udara)." },
  { "en": "Apa Itu Kavitasi (Cavitation)?", "id": "Fenomena (Gelembung Uap) Rusaknya Pompa Hidrolik." },
  { "en": "Apa Itu Energi Terbarukan (Renewable Energy)?", "id": "Energi Dari Sumber Daya Alam Yang Dapat Dipulihkan." },
  { "en": "Sebutkan Contoh Energi Terbarukan?", "id": "Surya, Angin, Air, Panas Bumi, Biomassa." },
  { "en": "Apa Itu Sel Surya (Solar Cell)?", "id": "Komponen Mengubah Cahaya Matahari Menjadi Listrik DC." },
  { "en": "Apa Itu Panel Surya (Solar Panel)?", "id": "Kumpulan Sel Surya Yang Dirangkai Seri/Paralel." },
  { "en": "Apa Itu Array Surya (Solar Array)?", "id": "Kumpulan Panel Surya Yang Digabung (Instalasi Besar)." },
  { "en": "Apa Itu Irradiasi (Irradiance) Surya?", "id": "Kekuatan Daya Sinar Matahari (Watt/Meter Persegi)." },
  { "en": "Apa Itu Kemiringan (Tilt Angle) Panel Surya?", "id": "Sudut (Panel Terhadap Horizontal) Untuk Efisiensi Maksimal." },
  { "en": "Apa Itu Azimut (Azimuth) Panel Surya?", "id": "Sudut Arah Panel Menghadap (Utara Atau Selatan)." },
  { "en": "Apa Itu Dioda Bypass (Bypass Diode) Panel Surya?", "id": "Dioda (Paralel) Melindungi Sel Yang Ternaungi (Hotspot)." },
  { "en": "Apa Itu Dioda Blokir (Blocking Diode) Panel Surya?", "id": "Dioda (Seri) Mencegah Arus Balik Ke Panel (Malam Hari)." },
  { "en": "Apa Itu Pengontrol Muatan (Charge Controller) Surya?", "id": "Mengatur Pengisian Baterai (Mencegah Overcharge)." },
  { "en": "Apa Itu Kontroler MPPT (Maximum Power Point Tracking)?", "id": "Pengontrol Muatan (Efisiensi Tinggi) Mencari Titik Daya Maksimal." },
  { "en": "Apa Itu Inverter Surya (Solar Inverter)?", "id": "Mengubah Listrik DC Panel Surya Menjadi AC." },
  { "en": "Apa Itu Inverter On-Grid (Grid-Tied)?", "id": "Inverter (Sinkron) Langsung Terhubung Ke Jaringan PLN." },
  { "en": "Apa Itu Inverter Off-Grid (Stand-Alone)?", "id": "Inverter (Mandiri) Mengisi Baterai (Tidak Terhubung PLN)." },
  { "en": "Apa Itu Inverter Hibrida (Hybrid Inverter)?", "id": "Gabungan Fungsi On-Grid Dan Off-Grid (Baterai Dan PLN)." },
  { "en": "Apa Itu Proteksi Anti-Islanding (Anti-Islanding)?", "id": "Fitur (Inverter On-Grid) Mati Otomatis Saat PLN Padam." },
  { "en": "Apa Itu Net Metering (Metering Ekspor-Impor)?", "id": "Sistem (PLN) Menghitung Kelebihan Listrik Yang Diekspor." },
  { "en": "Apa Itu Turbin Angin (Wind Turbine)?", "id": "Mengubah Energi Kinetik Angin Menjadi Listrik." },
  { "en": "Apa Itu Nacelle (Nacelle) Turbin Angin?", "id": "Rumah (Casing) Generator Dan Gearbox Di Puncak Menara." },
  { "en": "Apa Itu Gearbox (Gearbox) Turbin Angin?", "id": "Meningkatkan Kecepatan Putaran (Rendah) Bilah Ke Generator." },
  { "en": "Apa Itu Generator (Generator) Turbin Angin?", "id": "Mengubah Putaran Mekanis Menjadi Energi Listrik." },
  { "en": "Apa Itu Generator Turbin Angin Tipe DFIG?", "id": "Generator Induksi Umpan Ganda (Paling Umum)." },
  { "en": "Apa Itu Anemometer (Anemometer)?", "id": "Alat Pengukur Kecepatan Angin." },
  { "en": "Apa Itu Vane Angin (Wind Vane)?", "id": "Alat Pengukur Arah Angin." },
  { "en": "Apa Itu Kecepatan Cut-In Turbin Angin?", "id": "Kecepatan Angin (Minimum) Turbin Mulai Beroperasi." },
  { "en": "Apa Itu Kecepatan Cut-Out Turbin Angin?", "id": "Kecepatan Angin (Maksimum) Turbin Harus Berhenti (Aman)." },
  { "en": "Apa Itu Energi Geotermal (Geothermal)?", "id": "Energi Panas Yang Berasal Dari Dalam Inti Bumi." },
  { "en": "Apa Itu PLTP (Pembangkit Listrik Tenaga Panas Bumi)?", "id": "Pembangkit (Menggunakan Uap) Panas Bumi Memutar Turbin." },
  { "en": "Apa Itu Energi Biomassa (Biomass)?", "id": "Energi Dari Bahan Organik (Kayu, Sampah, Kotoran)." },
  { "en": "Apa Itu Biogas (Biogas)?", "id": "Gas Metana (CH4) Hasil Penguraian (Anaerobik) Biomassa." },
  { "en": "Apa Itu Digester (Digester) Biogas?", "id": "Reaktor (Wadah Kedap Udara) Pembuatan Biogas." },
  { "en": "Apa Itu Gas Metana (Methane/CH4)?", "id": "Komponen Utama Biogas (Dapat Digunakan Sebagai Bahan Bakar)." },
  { "en": "Apa Itu Energi Pasang Surut (Tidal Energy)?", "id": "Energi (Dihasilkan) Dari Gerakan Naik Turun Air Laut." },
  { "en": "Apa Itu Energi Gelombang (Wave Energy)?", "id": "Energi (Dihasilkan) Dari Gerakan Osilasi (Ombak) Permukaan Laut." },
  { "en": "Apa Itu OTEC (Ocean Thermal Energy Conversion)?", "id": "Energi (Dihasilkan) Dari Perbedaan Suhu Laut (Permukaan Dan Dalam)." },
  { "en": "Apa Itu Kendaraan Listrik (Electric Vehicle/EV)?", "id": "Kendaraan (Menggunakan) Motor Listrik Untuk Penggerak." },
  { "en": "Apa Itu Kendaraan Listrik Baterai (BEV)?", "id": "Kendaraan (Murni Listrik) Yang Menggunakan Baterai." },
  { "en": "Apa Itu PHEV (Plug-in Hybrid Electric Vehicle)?", "id": "Hybrid (Baterai) Dapat Dicas Dari Luar (Stop Kontak)." },
  { "en": "Apa Itu Baterai Li-Ion (Lithium-Ion)?", "id": "Tipe Baterai (Densitas Energi Tinggi) Utama Untuk EV." },
  { "en": "Apa Itu BMS (Battery Management System)?", "id": "Sistem (Elektronik) Mengelola (Melindungi) Baterai EV." },
  { "en": "Apa Itu OCV (Open Circuit Voltage) Baterai?", "id": "Tegangan Baterai Saat Tanpa Beban (Relatif SOC)." },
  { "en": "Apa Itu SOC (State of Charge) Baterai?", "id": "Persentase (Sisa Energi) Yang Tersimpan Dalam Baterai." },
  { "en": "Apa Itu SOH (State of Health) Baterai?", "id": "Ukuran (Kesehatan/Degradasi) Baterai Relatif Kapasitas Awal." },
  { "en": "Apa Itu Pengisi Daya On-Board (OBC)?", "id": "Pengisi Daya (Konverter AC-DC) Terpasang Di Dalam Mobil EV." },
  { "en": "Apa Itu Pengisi Daya DC (DC Fast Charger)?", "id": "Stasiun Pengisian (Eksternal) Daya Tinggi (Bypass OBC)." },
  { "en": "Apa Itu Konektor CCS (Combined Charging System)?", "id": "Standar Konektor DC Cepat (Eropa/Amerika)." },
  { "en": "Apa Itu Konektor CHAdeMO?", "id": "Standar Konektor DC Cepat (Jepang)." },
  { "en": "Apa Itu Konektor NACS (North American Charging Standard)?", "id": "Standar (Tesla) Yang Sekarang Digunakan Di Amerika Utara." },
  { "en": "Apa Itu V2G (Vehicle-to-Grid)?", "id": "Mobil (Dapat) Menjual Listrik Kembali Ke Jaringan Grid." },
  { "en": "Apa Itu V2H (Vehicle-to-Home)?", "id": "Mobil (Dapat) Menyediakan Listrik Untuk Rumah Tangga." },
  { "en": "Apa Itu Jaringan Komunikasi CAN Bus?", "id": "Bus Data (Dua Kabel) Kuat (Digunakan Di Mobil)." },
  { "en": "Apa Itu ECU (Electronic Control Unit)?", "id": "Unit Kontrol Elektronik (Komputer) Di Dalam Mobil." },
  { "en": "Apa Itu Komponen Elektronik (Electronic Component)?", "id": "Unit Dasar Rangkaian Elektronik (Resistor, Transistor)." },
  { "en": "Apa Itu Komponen THT (Through-Hole)?", "id": "Komponen (Kaki Menembus) PCB (Solder Dari Bawah)." },
  { "en": "Apa Itu Komponen SMD (Surface Mount)?", "id": "Komponen (Kecil, Langsung Disolder) Di Permukaan PCB." },
  { "en": "Apa Itu Solder Tangan (Hand Soldering)?", "id": "Proses Penyolderan Manual Menggunakan Solder Listrik." },
  { "en": "Apa Itu Solder Mask (Masker Solder)?", "id": "Lapisan (Pelindung Hijau) PCB (Melindungi Jalur Tembaga)." },
  { "en": "Apa Itu Soldering Flux (Flux Solder)?", "id": "Cairan (Pembersih) Mencegah Oksidasi (Saat Menyolder)." },
  { "en": "Apa Itu Pembersih Kontak (Contact Cleaner)?", "id": "Cairan (Pelarut) Membersihkan Kontak Listrik (Peralatan)." },
  { "en": "Apa Itu Perbaikan Komponen (Rework)?", "id": "Proses Melepas Dan Memasang Kembali Komponen (Rusak)." },
  { "en": "Apa Itu Stasiun Udara Panas (Hot Air Station)?", "id": "Alat (Rework) Melepas Komponen SMD (Menggunakan Udara Panas)." },
  { "en": "Apa Itu Kabel Jumper (Jumper Wire)?", "id": "Kabel (Penghubung) Sementara (Di Breadboard Atau PCB)." },
  { "en": "Apa Itu Multimeter Digital (DMM)?", "id": "Alat Ukur (Volt, Ampere, Ohm) Digital." },
  { "en": "Apa Itu Osiloskop (Oscilloscope)?", "id": "Alat (Visual) Menganalisis Bentuk Gelombang Listrik." },
  { "en": "Apa Itu Catu Daya (Power Supply) Lab?", "id": "Sumber Daya (DC Stabil) Yang Tegangan/Arusnya Dapat Diatur." },
  { "en": "Apa Itu Tang Ampere (Clamp Meter)?", "id": "Alat Ukur Arus (AC) Tanpa Memutus Kabel." },
  { "en": "Apa Itu Tespen (Test Pen)?", "id": "Alat (Sederhana) Mendeteksi Keberadaan Tegangan (Fasa)." },
  { "en": "Apa Itu Kabel Fasa (Live/Hot)?", "id": "Kabel (Membawa) Tegangan Listrik Aktif Dari Sumber." },
  { "en": "Apa Itu Kabel Netral (Neutral)?", "id": "Kabel (Jalur Kembali) Arus Ke Sumber (Tegangan Nol)." },
  { "en": "Apa Itu Kabel Ground (Earth)?", "id": "Kabel (Keselamatan) Terhubung Ke Tanah (Bumi)." },
  { "en": "Apa Warna Kabel Fasa Standar (PUIL)?", "id": "Hitam, Cokelat, Atau Abu-Abu." },
  { "en": "Apa Warna Kabel Netral Standar (PUIL)?", "id": "Biru." },
  { "en": "Apa Warna Kabel Ground Standar (PUIL)?", "id": "Kuning Dengan Garis Hijau (Loreng)." },
  { "en": "Apa Kepanjangan PUIL?", "id": "Persyaratan Umum Instalasi Listrik." },
  { "en": "Apa Itu MCB (Miniature Circuit Breaker)?", "id": "Pemutus (Proteksi) Beban Lebih Dan Hubung Singkat." },
  { "en": "Apa Itu Sekring (Fuse)?", "id": "Perangkat Proteksi (Kawat Meleleh) Sekali Pakai." },
  { "en": "Apa Itu RCCB (Residual Current Circuit Breaker)?", "id": "Pemutus (Proteksi) Sengatan Listrik (Arus Sisa)." },
  { "en": "Apa Itu RCBO (Residual Current Breaker with Overcurrent)?", "id": "Gabungan Fungsi RCCB Dan MCB Dalam Satu Unit." },
  { "en": "Apa Itu Grounding (Pembumian)?", "id": "Koneksi (Sistem Listrik) Ke Tanah (Untuk Keselamatan)." },
  { "en": "Apa Itu Batang Ground (Ground Rod)?", "id": "Batang Logam (Tembaga) Dipancangkan Ke Dalam Tanah." },
  { "en": "Apa Itu Resistansi Pembumian?", "id": "Hambatan (Ground Rod) Ke Tanah (Harus Sangat Rendah)." },
  { "en": "Apa Itu Earth Tester (Penguji Bumi)?", "id": "Alat Ukur (Resistansi) Sistem Pembumian." },
  { "en": "Apa Itu Transformator (Trafo)?", "id": "Mengubah (Menaikkan Atau Menurunkan) Tegangan AC." },
  { "en": "Apa Prinsip Kerja Transformator?", "id": "Induksi Elektromagnetik (Hukum Faraday)." },
  { "en": "Apa Itu Trafo Step-Up?", "id": "Trafo (Menaikkan) Tegangan (Lilitan Sekunder Lebih Banyak)." },
  { "en": "Apa Itu Trafo Step-Down?", "id": "Trafo (Menurunkan) Tegangan (Lilitan Primer Lebih Banyak)." },
  { "en": "Apa Itu Tap Changer (Pengubah Tap)?", "id": "Mekanisme (Mengubah Rasio Lilitan) Mengatur Tegangan Output." },
  { "en": "Apa Itu Tap Changer On-Load (OLTC)?", "id": "Mengubah Tap (Saat) Trafo Masih Beroperasi (Berbeban)." },
  { "en": "Apa Itu Tap Changer Off-Load (DETC)?", "id": "Mengubah Tap (Saat) Trafo Sudah Dimatikan (Tidak Berbeban)." },
  { "en": "Apa Itu Minyak Trafo (Transformer Oil)?", "id": "Cairan (Isolasi Dan Pendingin) Di Dalam Trafo Besar." },
  { "en": "Apa Itu Silica Gel (Silika Gel) Trafo?", "id": "Menyerap Kelembaban (Uap Air) Udara Yang Masuk Trafo." },
  { "en": "Apa Itu Relai Buchholz (Buchholz Relay)?", "id": "Relai Proteksi (Gas/Minyak) Internal Trafo." },
  { "en": "Apa Itu Konservator (Conservator) Trafo?", "id": "Tangki (Cadangan) Minyak Di Atas Trafo Utama." },
  { "en": "Apa Itu Sirip (Fins/Radiators) Trafo?", "id": "Permukaan (Luas) Logam (Membuang Panas) Trafo." },
  { "en": "Apa Itu Transformator Isolasi (Isolation Transformer)?", "id": "Trafo (Rasio 1:1) Untuk Isolasi Galvani Dan Noise." },
  { "en": "Apa Itu Sistem Kontrol Terprogram (PCS)?", "id": "Sistem (Komputer) Mengelola Otomasi Industri." },
  { "en": "Apa Kepanjangan PCS (Process Control System)?", "id": "Sistem Kontrol Proses." },
  { "en": "Apa Itu Kontroler Pid (Photoionization Detector)?", "id": "Sensor Gas (Mendeteksi) Senyawa Organik Volatil (VOC)." },
  { "en": "Apa Itu Sel Beban (Load Cell) Tipe S?", "id": "Sel Beban (Berbentuk S) Untuk Pengukuran Tarik Dan Tekan." },
  { "en": "Apa Itu Sel Beban (Load Cell) Tipe Pancake?", "id": "Sel Beban (Profil Rendah) Untuk Pengukuran Tekanan Tinggi." },
  { "en": "Apa Itu Sel Beban (Load Cell) Tipe Shear Beam?", "id": "Sel Beban (Balok Geser) Untuk Timbangan Lantai." },
  { "en": "Apa Itu Konverter Tegangan Ke Frekuensi (VFC)?", "id": "Rangkaian (Mengubah) Tegangan Input Menjadi Pulsa Frekuensi." },
  { "en": "Apa Itu Konverter Frekuensi Ke Tegangan (FVC)?", "id": "Rangkaian (Mengubah) Pulsa Frekuensi Menjadi Tegangan Analog." },
  { "en": "Apa Itu Isolator Optik (Optical Isolator)?", "id": "Sama Dengan Optocoupler (Menggunakan Cahaya Untuk Isolasi)." },
  { "en": "Apa Itu Isolasi Galvanik (Galvanic Isolation)?", "id": "Memisahkan (Dua Sirkuit) Secara Fisik (Tanpa Koneksi Listrik)." },
  { "en": "Apa Itu Isolasi Kapasitif (Capacitive Isolation)?", "id": "Isolasi (Menggunakan) Kapasitor (Untuk Memblokir DC, Melewatkan AC)." },
  { "en": "Apa Itu Isolasi Magnetik (Magnetic Isolation)?", "id": "Isolasi (Menggunakan) Induktor Atau Trafo (Untuk Memblokir DC)." },
  { "en": "Apa Itu Uji Durabilitas (Durability Testing)?", "id": "Pengujian (Ketahanan Produk) Dalam Jangka Waktu Lama." },
  { "en": "Apa Itu Uji Penuaan Dipercepat (Accelerated Aging)?", "id": "Pengujian (Menciptakan) Penuaan Cepat Di Laboratorium." },
  { "en": "Apa Itu Uji Kelelahan (Fatigue Test)?", "id": "Pengujian (Ketahanan Material) Terhadap Beban Berulang Siklus." },
  { "en": "Apa Itu Uji Korosi (Corrosion Test)?", "id": "Pengujian (Ketahanan) Material Terhadap Lingkungan Korosif." },
  { "en": "Apa Itu Uji Thermal Cycling (Siklus Termal)?", "id": "Pengujian (Suhu Naik-Turun) Berulang (Ketahanan Solder)." },
  { "en": "Apa Itu Uji Kepadatan Daya (Power Density Test)?", "id": "Pengujian (Daya Output) Per Satuan Volume (Kompak, Kecil)." },
  { "en": "Apa Itu Torsi (Torque) Motor?", "id": "Gaya Putar (Yang Dihasilkan) Poros Motor." },
  { "en": "Apa Itu Torsi Tahan (Holding Torque) Motor Stepper?", "id": "Torsi (Maksimal) Menahan Posisi (Saat Motor Diam)." },
  { "en": "Apa Itu Torsi Tarik (Pull-In Torque) Motor Stepper?", "id": "Torsi (Maksimal) Menarik Kecepatan Penuh (Tanpa Kehilangan Langkah)." },
  { "en": "Apa Itu Torsi Tarik Keluar (Pull-Out Torque) Motor Stepper?", "id": "Torsi (Maksimal) Menahan Beban (Saat Motor Sudah Berjalan)." },
  { "en": "Apa Itu Kehilangan Langkah (Missing Steps) Motor Stepper?", "id": "Rotor (Gagal) Mengikuti Pulsa Kontrol (Kecepatan Terlalu Tinggi)." },
  { "en": "Apa Itu Resonansi (Resonance) Motor Stepper?", "id": "Titik Kecepatan (Motor Bergetar) Dengan Amplitudo Besar." },
  { "en": "Apa Itu Penyangga Lunak (Soft Landing) Motor Servo?", "id": "Kontrol (Gerakan Lambat) Motor Servo Menghindari Benturan." },
  { "en": "Apa Itu Roda Gigi (Gearbox) Motor?", "id": "Mekanisme (Reduksi Kecepatan) Dan Peningkatan Torsi." },
  { "en": "Apa Itu Rasio Reduksi (Reduction Ratio) Gearbox?", "id": "Perbandingan (Putaran Input) Terhadap (Putaran Output)." },
  { "en": "Apa Itu Efisiensi (Efficiency) Gearbox?", "id": "Rasio (Daya Output) Terhadap Daya Input (Rugi-Rugi Panas)." },
  { "en": "Apa Itu Backlash (Kelonggaran) Gearbox?", "id": "Gerak (Spasi) Putar Bebas Antara Roda Gigi (Kerugian Presisi)." },
  { "en": "Apa Itu Motor Linier (Linear Motor)?", "id": "Motor (Gerakan Lurus) Tanpa Konversi Rotasi (Contoh: Maglev)." },
  { "en": "Apa Itu Motor Linier Reluktansi (Linear Reluctance Motor)?", "id": "Motor Linier (Bekerja) Berdasar Prinsip Reluktansi Minimum." },
  { "en": "Apa Itu Motor Linier Induksi (Linear Induction Motor)?", "id": "Motor Linier (Bekerja) Berdasar Prinsip Motor Induksi Standar." },
  { "en": "Apa Itu Gaya Dorong (Thrust Force) Motor Linier?", "id": "Gaya (Linier) Yang Dihasilkan Oleh Motor Linier." },
  { "en": "Apa Itu Brake (Rem) Motor?", "id": "Perangkat (Mekanis) Menghentikan Atau Menahan Poros Motor." },
  { "en": "Apa Itu Rem Elektromekanis (Electromechanical Brake)?", "id": "Rem (Pegas Terpasang) Dilepas Dengan Gaya Elektromagnet (Listrik)." },
  { "en": "Apa Itu Rem Magnetik (Magnetic Brake)?", "id": "Rem (Mekanik) Menggunakan Gaya Tarik Magnetik (Kopling Magnet)." },
  { "en": "Apa Itu Encoder Absolut Multiturn?", "id": "Encoder (Menyimpan Posisi) Lebih Dari Satu Putaran Penuh." },
  { "en": "Apa Itu Encoder Inkremental Kuadratur (Quadrature)?", "id": "Encoder (Dua Pulsa A, B) Saling Geser 90 Derajat (Arah)." },
  { "en": "Apa Itu Resolusi Encoder (Encoder Resolution)?", "id": "Jumlah (Pulsa/Kode) Yang Dihasilkan Encoder Per Putaran." },
  { "en": "Apa Itu Sistem Visi Mesin (Machine Vision)?", "id": "Teknologi (Kamera) Memberi Kemampuan Melihat Ke Komputer." },
  { "en": "Apa Itu Pemrosesan Citra (Image Processing)?", "id": "Operasi (Matematis) Pada Gambar (Memperbaiki, Menganalisis)." },
  { "en": "Apa Itu Pengenalan Pola (Pattern Recognition)?", "id": "Teknik (Mencari) Pola Tertentu Dalam Data Atau Gambar." },
  { "en": "Apa Itu Pengambilan Citra (Image Acquisition)?", "id": "Proses (Mengambil) Gambar (Dari Kamera) Ke Komputer." },
  { "en": "Apa Itu Komponen Kamera Industri?", "id": "Sensor (CCD/CMOS), Lensa, Dan Antarmuka Komunikasi." },
  { "en": "Apa Itu Sensor Gambar CCD (Charge-Coupled Device)?", "id": "Sensor Gambar (Lama) Kualitas Tinggi (Sensitivitas Cahaya)." },
  { "en": "Apa Itu Sensor Gambar CMOS (Complementary Metal-Oxide)?", "id": "Sensor Gambar (Modern) Cepat, Hemat Daya, Integrasi Tinggi." },
  { "en": "Apa Itu Resolusi Kamera (Camera Resolution)?", "id": "Jumlah (Piksel Horizontal) Dikali (Piksel Vertikal) Sensor." },
  { "en": "Apa Itu Laju Bingkai (Frame Rate) Kamera?", "id": "Jumlah (Gambar) Yang Diambil Kamera Per Detik (FPS)." },
  { "en": "Apa Itu Waktu Eksposur (Exposure Time) Kamera?", "id": "Durasi (Sensor) Terkena Cahaya (Menentukan Kecerahan)." },
  { "en": "Apa Itu Lensa C-Mount (C-Mount Lens)?", "id": "Standar (Ulir Pemasangan) Lensa Kamera Industri." },
  { "en": "Apa Itu Lapangan Pandang (Field of View/FOV)?", "id": "Area (Total) Yang Dapat Dilihat Oleh Kamera." },
  { "en": "Apa Itu Kedalaman Fokus (Depth of Field/DOF)?", "id": "Rentang (Jarak) Objek Tampak Jelas (Fokus)." },
  { "en": "Apa Itu Pencahayaan Terstruktur (Structured Lighting)?", "id": "Proyeksi Pola (Laser) Ke Objek (Untuk Pengukuran 3D)." },
  { "en": "Apa Itu Kalibrasi Kamera (Camera Calibration)?", "id": "Proses (Menentukan) Parameter Optik (Agar Akurasi Jarak Benar)." },
  { "en": "Apa Itu Sistem Koordinat Kamera?", "id": "Sistem (X, Y, Z) (Titik Acuan) Di Ruang Nyata." },
  { "en": "Apa Itu Pengenalan Karakter Optik (OCR)?", "id": "Teknologi (Membaca Teks) Dari Gambar (Visual)." },
  { "en": "Apa Itu Pembacaan Kode Batang (Barcode Reader)?", "id": "Sistem (Membaca) Data Yang Dikodekan Dalam Kode Batang." },
  { "en": "Apa Itu Pembacaan Kode QR (QR Code Reader)?", "id": "Sistem (Membaca) Data Yang Dikodekan Dalam Kode Respon Cepat." },
  { "en": "Apa Itu Deteksi Tepi (Edge Detection)?", "id": "Algoritma (Mencari) Batas (Perubahan Intensitas) Dalam Gambar." },
  { "en": "Apa Itu Segmentasi Gambar (Image Segmentation)?", "id": "Proses (Membagi) Gambar Menjadi Area (Region) Yang Bermakna." },
  { "en": "Apa Itu Filter Konvolusi (Convolutional Filter)?", "id": "Kernel (Matriks Kecil) Digunakan (Ekstraksi Fitur) Gambar." },
  { "en": "Apa Itu Jaringan Saraf Konvolusional (CNN)?", "id": "Arsitektur (Deep Learning) Yang Unggul Untuk Pemrosesan Gambar." },
  { "en": "Apa Itu Pembelajaran Transfer (Transfer Learning)?", "id": "Menggunakan (Model AI) Yang Sudah Dilatih (Untuk Tugas Baru)." },
  { "en": "Apa Itu Inferensi (Inference) AI?", "id": "Proses (Menggunakan Model AI) Membuat Prediksi/Keputusan." },
  { "en": "Apa Itu Akuisisi Data (Data Acquisition)?", "id": "Proses (Mengumpulkan) Data Fisik (Sensor) Ke Sistem Komputer." },
  { "en": "Apa Kepanjangan DAQ (Data Acquisition)?", "id": "Akuisisi Data." },
  { "en": "Apa Itu Kartu DAQ (DAQ Card)?", "id": "Perangkat (PCB) Antarmuka (ADC, DAC) Ke Komputer (USB, PCI)." },
  { "en": "Apa Itu Multiplexing (Multiplexing) DAQ?", "id": "Menggunakan (Satu ADC) Untuk Mengambil Sampel Banyak Sinyal Analog." },
  { "en": "Apa Itu Single-Ended Input DAQ?", "id": "Pengukuran (Tegangan) Relatif Terhadap Ground (Rentang Kecil)." },
  { "en": "Apa Itu Differential Input DAQ?", "id": "Pengukuran (Perbedaan Tegangan) Antara Dua Input (Tahan Noise)." },
  { "en": "Apa Keunggulan Differential Input DAQ?", "id": "Mengurangi (Pengaruh) Noise Mode Bersama (Common Mode Noise)." },
  { "en": "Apa Itu Sinyal Mode Bersama (Common Mode Signal)?", "id": "Sinyal Noise (Yang Sama) Muncul Di Kedua Input Diferensial." },
  { "en": "Apa Itu Sinyal Mode Diferensial (Differential Mode Signal)?", "id": "Sinyal (Sebenarnya) Berbeda Di Antara Dua Input Diferensial." },
  { "en": "Apa Itu Gain (Penguatan) DAQ?", "id": "Faktor (Pengali) Memperkuat Sinyal Masukan Analog." },
  { "en": "Apa Itu Aliasing (Aliasing) DAQ?", "id": "Distorsi (Sinyal) Akibat Laju Sampling Terlalu Rendah (Nyquist)." },
  { "en": "Apa Itu Filter Anti-Aliasing (Anti-Aliasing Filter)?", "id": "Filter (Analog LPF) Sebelum ADC (Mencegah Aliasing)." },
  { "en": "Apa Itu Jitter (Jitter) Sampling?", "id": "Variasi (Waktu Tunda) Antara Sampel Yang Diambil." },
  { "en": "Apa Itu Noise Quantization (Derau Kuantisasi)?", "id": "Noise (Error) Akibat Pembulatan Sinyal Analog Ke Nilai Digital." },
  { "en": "Apa Itu SNR (Signal-to-Noise Ratio)?", "id": "Rasio (Kualitas) Sinyal Terhadap Derau (Noise) (Satuan DB)." },
  { "en": "Apa Itu ENOB (Effective Number of Bits)?", "id": "Resolusi (Efektif) ADC (Setelah Memperhitungkan Noise)." },
  { "en": "Apa Itu Settling Time (Waktu Mapag) DAQ?", "id": "Waktu (Dibutuhkan) Sinyal Mencapai (Batas Akurasi) Target." },
  { "en": "Apa Itu Multiplexer (Multiplexer) DAQ?", "id": "Rangkaian (Analog Switch) Memilih Satu Saluran Input." },
  { "en": "Apa Itu Sampel dan Tahan (Sample and Hold)?", "id": "Rangkaian (Menjaga) Sinyal Input Tetap Konstan Selama ADC." },
  { "en": "Apa Itu Kalibrasi Diri (Self-Calibration) DAQ?", "id": "Fitur (Perangkat Keras) DAQ Mengoreksi Kesalahan Internal." },
  { "en": "Apa Itu Terminal Blok (Terminal Block) DAQ?", "id": "Konektor (Sekrup/Pegas) Antarmuka Kabel Lapangan Ke Kartu DAQ." },
  { "en": "Apa Itu Antarmuka Perangkat Keras (Hardware Interface)?", "id": "Standar (Koneksi Fisik) Antara Dua Perangkat Keras." },
  { "en": "Apa Itu Antarmuka Perangkat Lunak (Software Interface)?", "id": "Standar (Komunikasi) Antara Dua Program (Contoh: API)." },
  { "en": "Apa Itu Antarmuka Pengguna (User Interface/UI)?", "id": "Cara (Visual/Fisik) Manusia Berinteraksi Dengan Mesin." },
  { "en": "Apa Itu Pengalaman Pengguna (User Experience/UX)?", "id": "Keseluruhan (Perasaan/Kepuasan) Pengguna Saat Menggunakan Sistem." },
  { "en": "Apa Itu Sistem Waktu Nyata (Real-Time System)?", "id": "Sistem (Komputasi) Yang Harus Merespon Dalam Batas Waktu Tepat." },
  { "en": "Apa Itu Sistem Waktu Nyata Keras (Hard Real-Time)?", "id": "Sistem (Gagal Total) Jika Batas Waktu Terlewat (Contoh: ABS)." },
  { "en": "Apa Itu Sistem Waktu Nyata Lunak (Soft Real-Time)?", "id": "Sistem (Kinerja Menurun) Jika Batas Waktu Terlewat (Contoh: Streaming)." },
  { "en": "Apa Itu Batas Waktu (Deadline) Sistem Waktu Nyata?", "id": "Waktu (Maksimal) Yang Diizinkan Untuk Menyelesaikan Tugas." },
  { "en": "Apa Itu Jitter (Jitter) Sistem Waktu Nyata?", "id": "Variasi (Waktu Eksekusi) Tugas Yang Seharusnya Konsisten." },
  { "en": "Apa Itu Latensi (Latency) Sistem Waktu Nyata?", "id": "Waktu (Tunda) Dari Input Hingga Output Dihasilkan." },
  { "en": "Apa Itu Throughput (Throughput) Sistem?", "id": "Jumlah (Tugas/Data) Yang Diselesaikan Per Satuan Waktu." },
  { "en": "Apa Itu RTOS (Real-Time Operating System)?", "id": "Sistem Operasi (Dirancang) Untuk Aplikasi Waktu Nyata (Deterministik)." },
  { "en": "Apa Itu Penjadwalan Prioritas (Priority Scheduling) RTOS?", "id": "RTOS (Menjalankan) Tugas Berdasarkan Tingkat Kepentingan (Prioritas)." },
  { "en": "Apa Itu Penjadwalan Round Robin (Round Robin) RTOS?", "id": "RTOS (Memberi) Jatah Waktu Yang Sama Bergiliran (Non-Prioritas)." },
  { "en": "Apa Itu Pre-emptive Scheduling (Penjadwalan Pre-emptif)?", "id": "Tugas (Prioritas Tinggi) Dapat Menyela (Interrupt) Tugas Prioritas Rendah." },
  { "en": "Apa Itu Non-Pre-emptive Scheduling (Penjadwalan Non-Pre-emptif)?", "id": "Tugas (Harus Selesai) Penuh Sebelum Tugas Lain Berjalan." },
  { "en": "Apa Itu Inversi Prioritas (Priority Inversion)?", "id": "Masalah (Tugas Prioritas Tinggi) Tertahan Oleh Tugas Prioritas Rendah." },
  { "en": "Apa Itu Mutex (Mutual Exclusion) RTOS?", "id": "Objek (Sinkronisasi) Mencegah Dua Tugas Mengakses Sumber Daya Bersamaan." },
  { "en": "Apa Itu Semaphore (Semaphore) RTOS?", "id": "Objek (Sinkronisasi) Mengontrol Akses Ke Sejumlah Sumber Daya Terbatas." },
  { "en": "Apa Itu Antrian Pesan (Message Queue) RTOS?", "id": "Metode (Komunikasi) Antar Tugas (Mengirim Data Dalam Antrian)." },
  { "en": "Apa Itu Watchdog Timer (WDT)?", "id": "Timer (Perangkat Keras) Mereset Sistem Jika Terjadi 'Hang' (Macet)." },
  { "en": "Apa Fungsi 'Menendang' Watchdog (Kicking the Watchdog)?", "id": "Proses (Software) Memberi Sinyal Ke WDT (Sistem Masih Berjalan)." },
  { "en": "Apa Itu Sistem Tertanam (Embedded System)?", "id": "Sistem (Komputer) Khusus (Tertanam) Dalam Perangkat Mekanis/Listrik." },
  { "en": "Apa Itu Mikrokontroler (Microcontroller)?", "id": "Komputer (Kecil) Dalam Satu Chip (CPU, RAM, ROM, I/O)." },
  { "en": "Apa Itu Mikroprosesor (Microprocessor)?", "id": "Hanya (CPU) Dalam Satu Chip (Membutuhkan Komponen Eksternal)." },
  { "en": "Apa Perbedaan Utama Mikrokontroler Dan Mikroprosesor?", "id": "Mikrokontroler (Sistem Lengkap), Mikroprosesor (Hanya CPU)." },
  { "en": "Apa Itu Arsitektur Harvard?", "id": "Arsitektur (Memori Program) Dan (Memori Data) Terpisah." },
  { "en": "Apa Itu Arsitektur Von Neumann?", "id": "Arsitektur (Memori Program) Dan (Memori Data) Bersatu (Satu Bus)." },
  { "en": "Apa Keunggulan Arsitektur Harvard?", "id": "Lebih Cepat (Akses Memori Program Dan Data Bersamaan)." },
  { "en": "Apa Itu Memori Flash (Flash Memory)?", "id": "Memori (Non-Volatil) Tempat Menyimpan Kode Program (Firmware)." },
  { "en": "Apa Itu SRAM (Static RAM)?", "id": "Memori (Volatil) Cepat (Tempat Menyimpan Variabel) Data Kerja." },
  { "en": "Apa Itu EEPROM (Electrically Erasable PROM)?", "id": "Memori (Non-Volatil) Lambat (Menyimpan Konfigurasi) Tahan Lama." },
  { "en": "Apa Itu Register (Register) CPU?", "id": "Memori (Internal CPU) Yang Sangat Cepat (Menyimpan Data Sementara)." },
  { "en": "Apa Itu Osilator (Oscillator) Mikrokontroler?", "id": "Komponen (Pembangkit) Sinyal Jam (Clock) (Detak Jantung CPU)." },
  { "en": "Apa Itu Osilator Kristal (Crystal Oscillator)?", "id": "Osilator (Eksternal) Menggunakan Kristal Kuarsa (Sangat Stabil)." },
  { "en": "Apa Itu Osilator Internal (Internal Oscillator)?", "id": "Osilator (Bawaan) Chip (Kurang Akurat, Tapi Hemat Biaya)." },
  { "en": "Apa Itu Siklus Mesin (Machine Cycle)?", "id": "Jumlah (Siklus Clock) Yang Dibutuhkan Untuk Satu Instruksi Dasar." },
  { "en": "Apa Itu Set Instruksi (Instruction Set)?", "id": "Kumpulan (Perintah) Yang Dipahami Oleh CPU (Bahasa Mesin)." },
  { "en": "Apa Itu RISC (Reduced Instruction Set Computer)?", "id": "Arsitektur (Set Instruksi Sederhana) (Contoh: ARM, AVR)." },
  { "en": "Apa Itu CISC (Complex Instruction Set Computer)?", "id": "Arsitektur (Set Instruksi Kompleks) (Contoh: x86 Intel)." },
  { "en": "Apa Itu GPIO (General Purpose Input Output)?", "id": "Pin (Digital) Mikrokontroler (Dapat Diprogram) Sebagai Input/Output." },
  { "en": "Apa Itu Mode Input GPIO?", "id": "Mode (Pin) Menerima Sinyal (Membaca) Tegangan (Tinggi/Rendah)." },
  { "en": "Apa Itu Mode Output GPIO?", "id": "Mode (Pin) Mengirim Sinyal (Mengatur) Tegangan (Tinggi/Rendah)." },
  { "en": "Apa Itu Resistor Pull-Up (Pull-Up Resistor)?", "id": "Resistor (Menarik) Pin Ke VCC (Mencegah Keadaan Mengambang)." },
  { "en": "Apa Itu Resistor Pull-Down (Pull-Down Resistor)?", "id": "Resistor (Menarik) Pin Ke Ground (Mencegah Keadaan Mengambang)." },
  { "en": "Apa Itu Keadaan Mengambang (Floating State)?", "id": "Kondisi (Pin Input) Tidak Terhubung (Nilai Tidak Tentu)." },
  { "en": "Apa Itu Open-Drain (Drain Terbuka)?", "id": "Output (Hanya Bisa) Menarik Ke Ground (Membutuhkan Pull-Up Eksternal)." },
  { "en": "Apa Itu Push-Pull (Push-Pull) Output?", "id": "Output (Standar) Dapat Mendorong Ke VCC Dan Menarik Ke Ground." },
  { "en": "Apa Itu Interrupt (Interupsi)?", "id": "Sinyal (Eksternal/Internal) Yang Menyela Program Utama (Prioritas)." },
  { "en": "Apa Itu ISR (Interrupt Service Routine)?", "id": "Fungsi (Kode) Yang Dijalankan Saat Terjadi Interupsi." },
  { "en": "Apa Itu Vektor Interupsi (Interrupt Vector)?", "id": "Tabel (Alamat Memori) Yang Menunjuk Lokasi ISR (Setiap Interupsi)." },
  { "en": "Apa Itu Interupsi Eksternal (External Interrupt)?", "id": "Interupsi (Dipicu) Oleh Perubahan Sinyal Pada Pin Eksternal." },
  { "en": "Apa Itu Interupsi Timer (Timer Interrupt)?", "id": "Interupsi (Dipicu) Saat Timer Mencapai Nilai Tertentu (Overflow)." },
  { "en": "Apa Itu Timer/Counter (Pewaktu/Penghitung)?", "id": "Periferal (Menghitung) Siklus Clock (Internal) Atau Pulsa (Eksternal)." },
  { "en": "Apa Itu Mode Timer?", "id": "Timer (Menghitung) Siklus Clock Internal (Mengukur Waktu)." },
  { "en": "Apa Itu Mode Counter?", "id": "Timer (Menghitung) Pulsa (Tepi Naik/Turun) Pada Pin Eksternal." },
  { "en": "Apa Itu Prescaler (Prescaler) Timer?", "id": "Pembagi (Frekuensi Clock) Untuk Memperlambat Laju Timer." },
  { "en": "Apa Itu Overflow (Overflow) Timer?", "id": "Kondisi (Timer) Mencapai Nilai Maksimal Dan Kembali Ke Nol." },
  { "en": "Apa Itu Mode Input Capture (Penangkapan Input)?", "id": "Mode (Timer) Mencatat Waktu Saat Terjadi Sinyal Eksternal." },
  { "en": "Apa Itu Mode Output Compare (Pembandingan Output)?", "id": "Mode (Timer) Menghasilkan Sinyal Output Saat Nilai Timer Cocok." },
  { "en": "Apa Itu PWM (Pulse Width Modulation)?", "id": "Teknik (Mengatur) Daya Analog (Dengan Mengubah) Lebar Pulsa Digital." },
  { "en": "Apa Itu Siklus Kerja (Duty Cycle) PWM?", "id": "Persentase (Waktu) Sinyal PWM Berada Di Level Tinggi (On)." },
  { "en": "Apa Itu Frekuensi (Frequency) PWM?", "id": "Seberapa Cepat (Siklus PWM) Berulang Per Detik (Hz)." },
  { "en": "Apa Itu Resolusi (Resolution) PWM?", "id": "Jumlah (Langkah) Siklus Kerja Yang Dapat Diatur (Contoh: 8-bit)." },
  { "en": "Apa Itu Komunikasi Serial (Serial Communication)?", "id": "Mengirim (Data) Satu Bit Demi Satu Bit Melalui Satu Jalur." },
  { "en": "Apa Itu Komunikasi Paralel (Parallel Communication)?", "id": "Mengirim (Data) Banyak Bit Sekaligus Melalui Banyak Jalur." },
  { "en": "Apa Kelemahan Komunikasi Paralel?", "id": "Membutuhkan (Banyak Kabel) Dan Rentan Terhadap Skew (Waktu Tiba)." },
  { "en": "Apa Itu Komunikasi Sinkron (Synchronous)?", "id": "Komunikasi (Membutuhkan) Sinyal Clock Bersama (Antara Pengirim-Penerima)." },
  { "en": "Apa Itu Komunikasi Asinkron (Asynchronous)?", "id": "Komunikasi (Tidak Membutuhkan) Sinyal Clock Bersama (Ada Start/Stop Bit)." },
  { "en": "Apa Itu UART (Universal Asynchronous Receiver-Transmitter)?", "id": "Protokol (Serial Asinkron) Umum (Pin TX, RX, GND)." },
  { "en": "Apa Itu Baud Rate (Baud Rate)?", "id": "Kecepatan (Simbol/Bit) Ditransmisikan Per Detik (Bit/s)." },
  { "en": "Apa Itu Start Bit (Bit Awal) UART?", "id": "Sinyal (Transisi) Menandakan Awal Transmisi Data." },
  { "en": "Apa Itu Stop Bit (Bit Akhir) UART?", "id": "Sinyal (Transisi) Menandakan Akhir Transmisi Data." },
  { "en": "Apa Itu Parity Bit (Bit Paritas) UART?", "id": "Bit (Opsional) Untuk Pengecekan Kesalahan (Error Checking) Sederhana." },
  { "en": "Apa Itu Paritas Ganjil (Odd Parity)?", "id": "Jumlah (Bit 1) Harus Ganjil (Termasuk Parity Bit)." },
  { "en": "Apa Itu Paritas Genap (Even Parity)?", "id": "Jumlah (Bit 1) Harus Genap (Termasuk Parity Bit)." },
  { "en": "Apa Itu RS-232 (Recommended Standard 232)?", "id": "Standar (Tegangan) UART (Tegangan Tinggi +/- 12V, Jarak Jauh)." },
  { "en": "Apa Itu RS-485 (Recommended Standard 485)?", "id": "Standar (Diferensial) UART (Multi-Drop, Tahan Noise, Jarak Jauh)." },
  { "en": "Apa Itu TTL (Transistor-Transistor Logic) Level UART?", "id": "Standar (Tegangan) UART (0V Dan 3.3V/5V) (Antar Chip)." },
  { "en": "Apa Itu I2C (Inter-Integrated Circuit)?", "id": "Protokol (Serial Sinkron) Dua Kabel (SDA, SCL) (Banyak Perangkat)." },
  { "en": "Apa Itu SDA (Serial Data) I2C?", "id": "Jalur (Data) Dua Arah Pada I2C." },
  { "en": "Apa Itu SCL (Serial Clock) I2C?", "id": "Jalur (Clock) Yang Dibangkitkan Oleh Master Pada I2C." },
  { "en": "Apa Itu Master (Master) I2C?", "id": "Perangkat (Menginisiasi) Komunikasi Dan Membangkitkan Clock." },
  { "en": "Apa Itu Slave (Slave) I2C?", "id": "Perangkat (Merespon) Master (Memiliki Alamat Unik)." },
  { "en": "Apa Itu Alamat (Address) I2C?", "id": "Nomor (Unik) 7-bit Atau 10-bit Yang Mengidentifikasi Slave." },
  { "en": "Apa Itu SPI (Serial Peripheral Interface)?", "id": "Protokol (Serial Sinkron) Cepat (4 Kabel: MISO, MOSI, SCK, SS)." },
  { "en": "Apa Itu MOSI (Master Out Slave In)?", "id": "Jalur (Data) Dari Master Ke Slave (SPI)." },
  { "en": "Apa Itu MISO (Master In Slave Out)?", "id": "Jalur (Data) Dari Slave Ke Master (SPI)." },
  { "en": "Apa Itu SCK (Serial Clock) SPI?", "id": "Jalur (Clock) Yang Dibangkitkan Oleh Master (SPI)." },
  { "en": "Apa Itu SS (Slave Select) SPI?", "id": "Jalur (Pilih) Slave Yang Aktif (Dikelola Master) (SPI)." },
  { "en": "Apa Keunggulan SPI Dibanding I2C?", "id": "Lebih Cepat (Full-Duplex) Dan Protokol Lebih Sederhana." },
  { "en": "Apa Keunggulan I2C Dibanding SPI?", "id": "Hanya (Dua Kabel) Dan Mendukung Banyak Slave (Dengan Alamat)." },
  { "en": "Apa Itu CAN Bus (Controller Area Network)?", "id": "Protokol (Serial) Kuat (Dua Kabel Diferensial) Untuk Otomotif/Industri." },
  { "en": "Apa Keunggulan CAN Bus?", "id": "Sangat (Tahan Noise), Deteksi Kesalahan, Multi-Master." },
  { "en": "Apa Itu Bit Dominan (Dominant Bit) CAN Bus?", "id": "Logika '0' (Tegangan Diferensial Tinggi) Mengalahkan Bit Resesif." },
  { "en": "Apa Itu Bit Resesif (Recessive Bit) CAN Bus?", "id": "Logika '1' (Tegangan Diferensial Rendah) Kalah Oleh Dominan." },
  { "en": "Apa Itu Arbitrasi (Arbitration) CAN Bus?", "id": "Proses (Non-Destruktif) Menentukan Prioritas Pesan (ID Terendah Menang)." },
  { "en": "Apa Itu LIN Bus (Local Interconnect Network)?", "id": "Protokol (Serial) Lambat, Kabel Tunggal, Biaya Rendah (Otomotif)." },
  { "en": "Apa Itu One-Wire (1-Wire) Protocol?", "id": "Protokol (Komunikasi) Hanya Menggunakan Satu Jalur Data (Dan Ground)." },
  { "en": "Apa Itu ADC (Analog-to-Digital Converter)?", "id": "Periferal (Mengubah) Sinyal Analog (Tegangan) Menjadi Nilai Digital." },
  { "en": "Apa Itu Resolusi (Resolution) ADC?", "id": "Jumlah (Bit) Yang Digunakan ADC (Menentukan Kehalusan Pengukuran)." },
  { "en": "Apa Arti ADC 10-bit?", "id": "Menghasilkan (Nilai Digital) Dari 0 Hingga 1023 (2 Pangkat 10)." },
  { "en": "Apa Itu Tegangan Referensi (Reference Voltage) ADC?", "id": "Tegangan (Maksimal) Yang Menjadi Acuan Skala Penuh ADC." },
  { "en": "Apa Itu Laju Sampling (Sample Rate) ADC?", "id": "Seberapa Cepat (ADC) Mengambil Sampel Sinyal Analog Per Detik (SPS)." },
  { "en": "Apa Itu Teorema Nyquist (Nyquist Theorem)?", "id": "Laju Sampling (Harus) Minimal Dua Kali Frekuensi Sinyal Tertinggi." },
  { "en": "Apa Itu ADC Tipe Flash (Flash ADC)?", "id": "ADC (Sangat Cepat) Menggunakan Banyak Komparator (Paralel)." },
  { "en": "Apa Itu ADC Tipe SAR (Successive Approximation)?", "id": "ADC (Umum) Keseimbangan Baik (Kecepatan Dan Resolusi) (Paling Umum)." },
  { "en": "Apa Itu ADC Tipe Sigma-Delta (Sigma-Delta ADC)?", "id": "ADC (Resolusi Sangat Tinggi) Menggunakan Oversampling (Audio)." },
  { "en": "Apa Itu DAC (Digital-to-Analog Converter)?", "id": "Periferal (Mengubah) Nilai Digital Menjadi Sinyal Analog (Tegangan)." },
  { "en": "Apa Itu DAC Tipe R-2R Ladder?", "id": "DAC (Umum) Menggunakan Jaringan Resistor R Dan 2R (Presisi)." },
  { "en": "Apa Itu Komparator Analog (Analog Comparator)?", "id": "Periferal (Membandingkan) Dua Tegangan Analog (Output Digital)." },
  { "en": "Apa Itu Brown-Out Detector (BOD)?", "id": "Sirkuit (Mereset) Mikrokontroler Jika Tegangan VCC Turun Terlalu Rendah." },
  { "en": "Apa Itu Mode Tidur (Sleep Mode) Mikrokontroler?", "id": "Mode (Hemat Daya) Mematikan CPU Dan Periferal Yang Tidak Perlu." },
  { "en": "Apa Itu Mode Deep Sleep (Tidur Pulas)?", "id": "Mode (Hemat Daya) Paling Ekstrem (Hanya Menjaga RAM/Timer)." },
  { "en": "Apa Itu Wake-Up Source (Sumber Bangun)?", "id": "Sinyal (Interupsi Eksternal, Timer) Yang Membangunkan MCU Dari Tidur." },
  { "en": "Apa Itu Firmware (Firmware)?", "id": "Perangkat Lunak (Software) Yang Tertanam Di Dalam Hardware (ROM/Flash)." },
  { "en": "Apa Itu Bootloader (Bootloader)?", "id": "Program (Kecil) Yang Berjalan Saat Startup (Untuk Memuat Program Utama)." },
  { "en": "Apa Itu Pemrograman Di-Sistem (In-System Programming/ISP)?", "id": "Metode (Memprogram) Chip (MCU) Langsung Di Papan Sirkuit (PCB)." },
  { "en": "Apa Itu JTAG (Joint Test Action Group)?", "id": "Antarmuka (Standar) Untuk Pengujian (Boundary Scan) Dan Debugging PCB." },
  { "en": "Apa Itu Debugging (Debugging)?", "id": "Proses (Mencari) Dan Memperbaiki Kesalahan (Bug) Dalam Kode." },
  { "en": "Apa Itu Debugger (Debugger)?", "id": "Perangkat (Keras/Lunak) Membantu Proses Debugging (Breakpoint, Step)." },
  { "en": "Apa Itu Breakpoint (Titik Henti)?", "id": "Titik (Dalam Kode) Di Mana Eksekusi Akan Berhenti (Untuk Inspeksi)." },
  { "en": "Apa Itu Step Over (Langkahi)?", "id": "Debugging (Menjalankan) Satu Baris Kode (Tanpa Masuk Ke Fungsi)." },
  { "en": "Apa Itu Step Into (Masuk Ke)?", "id": "Debugging (Menjalankan) Satu Baris Kode (Masuk Ke Dalam Fungsi)." },
  { "en": "Apa Itu Step Out (Keluar Dari)?", "id": "Debugging (Menjalankan) Sisa Fungsi (Dan Berhenti Setelah Kembali)." },
  { "en": "Apa Itu IDE (Integrated Development Environment)?", "id": "Perangkat Lunak (Editor, Compiler, Debugger) Terintegrasi." },
  { "en": "Apa Itu Compiler (Kompilator)?", "id": "Program (Menerjemahkan) Kode Sumber (C/C++) Menjadi Bahasa Mesin (Biner)." },
  { "en": "Apa Itu Linker (Penaut)?", "id": "Program (Menggabungkan) File Objek (Hasil Kompilasi) Menjadi File Eksekusi." },
  { "en": "Apa Itu Bahasa Assembly (Assembly Language)?", "id": "Bahasa (Level Rendah) Representasi Teks Dari Instruksi Mesin." },
  { "en": "Apa Itu Bahasa C (C Language)?", "id": "Bahasa (Level Menengah) Paling Umum Untuk Pemrograman Embedded." },
  { "en": "Apa Itu Bahasa C++ (C++ Language)?", "id": "Bahasa C (Dengan Fitur) Berorientasi Objek (OOP) (Embedded)." },
  { "en": "Apa Itu OOP (Object-Oriented Programming)?", "id": "Paradigma (Pemrograman) Berbasis Objek (Kelas, Enkapsulasi)." },
  { "en": "Apa Itu Enkapsulasi (Encapsulation)?", "id": "OOP (Menyembunyikan) Data Internal Objek (Hanya Lewat Metode)." },
  { "en": "Apa Itu Pewarisan (Inheritance)?", "id": "OOP (Kelas Turunan) Mewarisi Sifat Dari Kelas Induk." },
  { "en": "Apa Itu Polimorfisme (Polymorphism)?", "id": "OOP (Objek Berbeda) Merespon Pesan Yang Sama (Dengan Cara Berbeda)." },
  { "en": "Apa Itu Pointer (Penunjuk) Dalam Bahasa C?", "id": "Variabel (Menyimpan) Alamat Memori Dari Variabel Lain." },
  { "en": "Apa Itu Aritmatika Pointer (Pointer Arithmetic)?", "id": "Operasi (Matematika) Pada Alamat Memori Yang Disimpan Pointer." },
  { "en": "Apa Itu Dereferensi (Dereferencing) Pointer?", "id": "Mengakses (Nilai) Yang Tersimpan Di Alamat Yang Ditunjuk Pointer." },
  { "en": "Apa Itu Alokasi Memori Dinamis (Dynamic Memory)?", "id": "Meminta (Memori) Saat Program Berjalan (Malloc, Free)." },
  { "en": "Apa Itu Stack (Tumpukan) Memori?", "id": "Memori (Otomatis) Untuk Variabel Lokal (LIFO - Last In First Out)." },
  { "en": "Apa Itu Heap (Heap) Memori?", "id": "Memori (Tersedia) Untuk Alokasi Dinamis (Malloc)." },
  { "en": "Apa Itu Stack Overflow (Tumpukan Meluap)?", "id": "Error (Stack) Kehabisan Ruang (Biasanya Akibat Rekursi Dalam)." },
  { "en": "Apa Itu Kebocoran Memori (Memory Leak)?", "id": "Error (Memori Dinamis) Dipesan Tapi Tidak Pernah Dibebaskan (Free)." },
  { "en": "Apa Itu Variabel Volatile (Volatile Variable)?", "id": "Kata Kunci (Memberi Tahu Compiler) Nilai Dapat Berubah Kapan Saja (ISR)." },
  { "en": "Apa Itu Endianness (Endianness)?", "id": "Urutan (Byte) Disimpan Dalam Memori (Big Endian vs Little Endian)." },
  { "en": "Apa Itu Big Endian?", "id": "Byte (Paling Signifikan) Disimpan Di Alamat Terendah (Motorola)." },
  { "en": "Apa Itu Little Endian?", "id": "Byte (Paling Tidak Signifikan) Disimpan Di Alamat Terendah (Intel)." },
  { "en": "Apa Itu Bitwise Operator (Operator Bitwise)?", "id": "Operator (Logika) Yang Bekerja Pada Level Bit (AND, OR, XOR, NOT)." },
  { "en": "Apa Itu Bitwise AND (&)?", "id": "Operator (Bitwise) Hasil 1 Jika Kedua Bit Adalah 1." },
  { "en": "Apa Itu Bitwise OR (|)?", "id": "Operator (Bitwise) Hasil 1 Jika Salah Satu Bit Adalah 1." },
  { "en": "Apa Itu Bitwise XOR (^)?", "id": "Operator (Bitwise) Hasil 1 Jika Bit Berbeda (Satu 1, Satu 0)." },
  { "en": "Apa Itu Bitwise NOT (~)?", "id": "Operator (Bitwise) Membalik Semua Bit (0 Menjadi 1, 1 Menjadi 0)." },
  { "en": "Apa Itu Bit Shift Left (Geser Kiri <<)?", "id": "Operator (Bitwise) Menggeser Bit Ke Kiri (Sama Dengan Kali 2)." },
  { "en": "Apa Itu Bit Shift Right (Geser Kanan >>)?", "id": "Operator (Bitwise) Menggeser Bit Ke Kanan (Sama Dengan Bagi 2)." },
  { "en": "Apa Itu Bit Masking (Penopeng Bit)?", "id": "Teknik (Menggunakan AND/OR) Untuk Mengatur Atau Membaca Bit Tertentu." },
  { "en": "Apa Itu Pengujian Perangkat Keras (Hardware Testing)?", "id": "Proses (Verifikasi) Fungsi Fisik Sirkuit Elektronik." },
  { "en": "Apa Itu Pengujian Perangkat Lunak (Software Testing)?", "id": "Proses (Verifikasi) Program (Firmware) Bekerja Sesuai Harapan." },
  { "en": "Apa Itu Pengujian Unit (Unit Testing)?", "id": "Pengujian (Bagian Terkecil) Kode (Fungsi/Metode) Secara Terisolasi." },
  { "en": "Apa Itu Pengujian Integrasi (Integration Testing)?", "id": "Pengujian (Interaksi) Antara Modul-Modul Yang Berbeda." },
  { "en": "Apa Itu Pengujian Sistem (System Testing)?", "id": "Pengujian (Sistem Lengkap) Yang Sudah Terintegrasi." },
  { "en": "Apa Itu Pengujian Regresi (Regression Testing)?", "id": "Pengujian (Ulang) Memastikan Perubahan Baru Tidak Merusak Fitur Lama." },
  { "en": "Apa Itu Verifikasi (Verification)?", "id": "Proses (Memastikan) Produk Dibuat Dengan Benar (Sesuai Desain)." },
  { "en": "Apa Itu Validasi (Validation)?", "id": "Proses (Memastikan) Produk Yang Dibuat Benar (Sesuai Kebutuhan)." },
  { "en": "Apa Itu Studi Kelayakan (Feasibility Study)?", "id": "Analisis (Awal) Menentukan Apakah Proyek Layak Dikerjakan." },
  { "en": "Apa Itu Bukti Konsep (Proof of Concept/PoC)?", "id": "Prototipe (Sederhana) Membuktikan Ide Atau Teknologi Dapat Bekerja." },
  { "en": "Apa Itu Prototipe (Prototype)?", "id": "Model (Kerja Awal) Dari Produk (Untuk Pengujian/Demo)." },
  { "en": "Apa Itu Produk Minimum Yang Layak (MVP)?", "id": "Versi (Produk) Dengan Fitur Minimal (Cukup Untuk Rilis Awal)." },
  { "en": "Apa Itu Desain Untuk Manufaktur (DFM)?", "id": "Praktik (Desain) Memastikan Produk Mudah Dan Murah Diproduksi." },
  { "en": "Apa Itu Desain Untuk Pengujian (DFT)?", "id": "Praktik (Desain) Memasukkan Fitur (Memudahkan) Pengujian Produk." },
  { "en": "Apa Itu Analisis Toleransi (Tolerance Analysis)?", "id": "Analisis (Variasi) Komponen (Mempengaruhi) Kinerja Sirkuit." },
  { "en": "Apa Itu Analisis Skenario Terburuk (WCCA)?", "id": "Analisis (Sirkuit) Pada Kondisi (Toleransi) Komponen Paling Ekstrem." },
  { "en": "Apa Itu Bill of Materials (BOM)?", "id": "Daftar (Semua Komponen) Yang Dibutuhkan Untuk Membuat Produk." },
  { "en": "Apa Itu Pabrikan Peralatan Asli (OEM)?", "id": "Perusahaan (Membuat) Produk (Yang Dijual) Dengan Merek Perusahaan Lain." },
  { "en": "Apa Itu Manufaktur Kontrak (Contract Manufacturer/CM)?", "id": "Perusahaan (Dibayar) Untuk Memproduksi Desain Milik Perusahaan Lain." },
  { "en": "Apa Itu Properti Intelektual (Intellectual Property/IP)?", "id": "Karya (Non-Fisik) Hasil Pemikiran (Paten, Hak Cipta, Desain)." },
  { "en": "Apa Itu Paten (Patent)?", "id": "Hak (Eksklusif) Pemerintah (Melindungi) Penemuan (Invensi) Baru." },
  { "en": "Apa Itu Hak Cipta (Copyright)?", "id": "Hak (Eksklusif) Melindungi Karya Kreatif (Kode, Buku, Musik)." },
  { "en": "Apa Itu Merek Dagang (Trademark)?", "id": "Simbol (Nama/Logo) Yang Mengidentifikasi Merek (Perusahaan)." },
  { "en": "Apa Itu Rahasia Dagang (Trade Secret)?", "id": "Informasi (Rahasia) Yang Memberi Keunggulan Kompetitif (Formula)." },
  { "en": "Apa Itu Rekayasa Balik (Reverse Engineering)?", "id": "Proses (Membongkar) Produk (Untuk Memahami) Cara Kerjanya." },
  { "en": "Apa Itu Keusangan (Obsolescence) Komponen?", "id": "Kondisi (Komponen) Tidak Lagi Diproduksi Oleh Pabrikan." },
  { "en": "Apa Itu Manajemen Keusangan (Obsolescence Management)?", "id": "Proses (Mengelola) Risiko (Akibat) Komponen Usang." },
  { "en": "Apa Itu Pengganti Drop-In (Drop-In Replacement)?", "id": "Komponen (Pengganti) Yang Sama Persis (Fungsi, Bentuk, Pin)." },
  { "en": "Apa Itu Kualifikasi Komponen (Component Qualification)?", "id": "Proses (Pengujian) Memastikan Komponen Baru Memenuhi Standar." },
  { "en": "Apa Itu Sumber Tunggal (Single Source)?", "id": "Komponen (Hanya) Dibuat Oleh Satu Pemasok (Risiko Tinggi)." },
  { "en": "Apa Itu Stabilitas Sudut Rotor (Rotor Angle Stability)?", "id": "Kemampuan Generator Tetap Sinkron Pasca Gangguan." },
  { "en": "Apa Itu Stabilitas Tegangan (Voltage Stability)?", "id": "Kemampuan Sistem Menjaga Tegangan Stabil Pasca Gangguan." },
  { "en": "Apa Itu Stabilitas Frekuensi (Frequency Stability)?", "id": "Kemampuan Sistem Menjaga Frekuensi Stabil Pasca Gangguan." },
  { "en": "Apa Itu Ayunan Daya (Power Swing)?", "id": "Osilasi (Fluktuasi) Daya (MW, MVAR) Antar Generator." },
  { "en": "Apa Itu PSS (Power System Stabilizer)?", "id": "Sistem (Kontrol) Peredam Ayunan Daya Generator." },
  { "en": "Apa Itu FACTS (Flexible AC Transmission Systems)?", "id": "Sistem (Elektronika Daya) Pengatur Aliran Daya AC." },
  { "en": "Apa Itu SVC (Static VAR Compensator)?", "id": "FACTS (Pasif) Mengatur Tegangan (Menyerap/Injeksi VAR)." },
  { "en": "Apa Itu STATCOM (Static Synchronous Compensator)?", "id": "FACTS (Aktif, Inverter) Kontrol VAR Cepat." },
  { "en": "Apa Itu TCSC (Thyristor Controlled Series Capacitor)?", "id": "FACTS (Kapasitor Seri) Mengatur Impedansi Saluran." },
  { "en": "Apa Itu UPFC (Unified Power Flow Controller)?", "id": "FACTS (Kontrol) Aliran Daya Aktif Dan Reaktif." },
  { "en": "Apa Itu Material Dielektrik (Dielectric Material)?", "id": "Bahan (Isolator) Yang Dapat dipolarisasi Medan Listrik." },
  { "en": "Apa Itu Kekuatan Dielektrik (Dielectric Strength)?", "id": "Tegangan (Maksimum) Yang Dapat Ditahan Isolator." },
  { "en": "Apa Itu Konstanta Dielektrik (Dielectric Constant/Er)?", "id": "Kemampuan (Bahan) Menyimpan Energi (Medan Listrik)." },
  { "en": "Apa Itu Rugi-Rugi Dielektrik (Dielectric Loss)?", "id": "Energi (Hilang) Menjadi Panas Dalam Dielektrik AC." },
  { "en": "Apa Itu Faktor Disipasi (Dissipation Factor/Tan Delta)?", "id": "Ukuran (Rasio) Rugi-Rugi Dielektrik Suatu Material." },
  { "en": "Apa Itu Material Feromagnetik (Ferromagnetic)?", "id": "Material (Mudah) Ditarik Kuat Oleh Magnet (Besi)." },
  { "en": "Apa Itu Material Paramagnetik (Paramagnetic)?", "id": "Material (Ditarik) Lemah Oleh Medan Magnet (Aluminium)." },
  { "en": "Apa Itu Material Diamagnetik (Diamagnetic)?", "id": "Material (Ditolak) Lemah Oleh Medan Magnet (Tembaga)." },
  { "en": "Apa Itu Kurva Histeresis (Hysteresis Loop/B-H Curve)?", "id": "Grafik (Karakteristik) Material Magnetik (Saturasi, Remanensi)." },
  { "en": "Apa Itu Material Magnet Lunak (Soft Magnetic)?", "id": "Mudah (Dimagnetkan), Koersivitas Rendah (Inti Trafo)." },
  { "en": "Apa Itu Material Magnet Keras (Hard Magnetic)?", "id": "Sulit (Dimagnetkan), Koersivitas Tinggi (Magnet Permanen)." },
  { "en": "Apa Itu Sensor MEMS (Micro-Electro-Mechanical Systems)?", "id": "Sensor (Mekanis) Sangat Kecil (Dibuat Di Chip)." },
  { "en": "Apa Itu Akselerometer (Accelerometer)?", "id": "Sensor (Mengukur) Percepatan Linear Dan Getaran." },
  { "en": "Apa Itu Giroskop (Gyroscope)?", "id": "Sensor (Mengukur) Kecepatan Sudut (Rotasi)." },
  { "en": "Apa Itu IMU (Inertial Measurement Unit)?", "id": "Gabungan (Sensor) Akselerometer Dan Giroskop." },
  { "en": "Apa Itu Magnetometer (Magnetometer)?", "id": "Sensor (Mengukur) Medan Magnet (Kompas Digital)." },
  { "en": "Apa Itu Sensor Tekanan (Pressure Sensor) Piezo-Resistif?", "id": "Sensor (Tekanan) Mengubah Resistansi (Akibat Regangan)." },
  { "en": "Apa Itu Sensor Tekanan (Pressure Sensor) Kapasitif?", "id": "Sensor (Tekanan) Mengubah Kapasitansi (Jarak Pelat)." },
  { "en": "Apa Itu Sensor Kelembaban (Humidity Sensor) Kapasitif?", "id": "Sensor (Kelembaban) Mengubah Konstanta Dielektrik Polimer." },
  { "en": "Apa Itu Sensor Kelembaban (Humidity Sensor) Resistif?", "id": "Sensor (Kelembaban) Mengubah Resistansi (Garam Higroskopis)." },
  { "en": "Apa Itu Standar NEMA (National Electrical Manufacturers Association)?", "id": "Standar (Manufaktur) Listrik Amerika Utara (Rating Enclosure)." },
  { "en": "Apa Itu Standar IEC (International Electrotechnical Commission)?", "id": "Standar (Elektroteknik) Internasional (Global)." },
  { "en": "Apa Itu Peringkat IP (Ingress Protection)?", "id": "Standar (IEC) Proteksi Casing (Debu Dan Air)." },
  { "en": "Apa Arti IP67 (Ingress Protection 67)?", "id": "Tahan (Debu Total 6), Tahan (Rendam Sementara 7)." },
  { "en": "Apa Itu Peringkat NEMA Tipe 1 (Type 1)?", "id": "Casing (Indoor) Melindungi (Kontak) Benda Padat." },
  { "en": "Apa Itu Peringkat NEMA Tipe 3R (Type 3R)?", "id": "Casing (Outdoor) Melindungi (Hujan, Salju Es)." },
  { "en": "Apa Itu Peringkat NEMA Tipe 4X (Type 4X)?", "id": "Casing (Tahan Air Kuat) Dan Tahan Korosi." },
  { "en": "Apa Itu Peringkat NEMA Tipe 7 (Type 7)?", "id": "Casing (Tahan Ledakan/Explosion-Proof) Lokasi Berbahaya (Gas)." },
  { "en": "Apa Itu Lokasi Berbahaya (Hazardous Location)?", "id": "Area (Resiko Tinggi) Kebakaran Atau Ledakan (Gas/Debu)." },
  { "en": "Apa Itu Klasifikasi Kelas 1 (Class I) HazLoc?", "id": "Lokasi (Berbahaya) Gas Atau Uap Mudah Terbakar." },
  { "en": "Apa Itu Klasifikasi Kelas 2 (Class II) HazLoc?", "id": "Lokasi (Berbahaya) Debu Mudah Terbakar (Debu Batu Bara)." },
  { "en": "Apa Itu Klasifikasi Kelas 3 (Class III) HazLoc?", "id": "Lokasi (Berbahaya) Serat Mudah Terbakar (Kapas)." },
  { "en": "Apa Itu Klasifikasi Divisi 1 (Division 1) HazLoc?", "id": "Bahaya (Hadir) Terus Menerus (Selama Operasi Normal)." },
  { "en": "Apa Itu Klasifikasi Divisi 2 (Division 2) HazLoc?", "id": "Bahaya (Hadir) Hanya (Saat Kondisi) Abnormal (Kebocoran)." },
  { "en": "Apa Itu Peralatan Intrinsically Safe (IS)?", "id": "Peralatan (Energi Sangat Rendah) Tidak Memicu Ledakan." },
  { "en": "Apa Itu Peralatan Explosion Proof (XP)?", "id": "Peralatan (Casing Mampu) Menahan Ledakan Internal." },
  { "en": "Apa Itu Penghalang (Barrier) Zener?", "id": "Pembatas (Energi) Pasif (Untuk Sirkuit) Intrinsically Safe." },
  { "en": "Apa Itu Isolator (Isolator) Galvani?", "id": "Pembatas (Energi) Aktif (Isolasi Trafo) Intrinsically Safe." },
  { "en": "Apa Itu Tabung Foton (Photomultiplier Tube/PMT)?", "id": "Detektor (Sangat Sensitif) Mendeteksi Foton (Cahaya)." },
  { "en": "Apa Itu Dioda Longsor (Avalanche Photodiode/APD)?", "id": "Fotodioda (Penguatan Internal) Sangat Sensitif (Mirip PMT)." },
  { "en": "Apa Itu Efek Longsor (Avalanche Effect)?", "id": "Proses (Perkalian) Pembawa Muatan (Akibat Medan Listrik Kuat)." },
  { "en": "Apa Itu CCD (Charge-Coupled Device)?", "id": "Sensor (Gambar) Menggeser (Paket Muatan) Analog." },
  { "en": "Apa Itu CMOS (Complementary Metal-Oxide-Semiconductor) Sensor Gambar?", "id": "Sensor (Gambar) (Tiap Piksel) Punya Penguat Sendiri." },
  { "en": "Apa Beda CCD Dan CMOS Sensor?", "id": "CCD (Noise Rendah), CMOS (Lebih Cepat, Murah, Integrasi)." },
  { "en": "Apa Itu Piksel (Pixel)?", "id": "Elemen (Gambar) Terkecil Pada Sensor Atau Layar." },
  { "en": "Apa Itu Harmonisa (Harmonics)?", "id": "Frekuensi (Kelipatan) Dari Frekuensi Fundamental (50/60 Hz)." },
  { "en": "Apa Itu THD (Total Harmonic Distortion)?", "id": "Ukuran (Persentase) Total Distorsi (Gelombang) Harmonisa." },
  { "en": "Apa Itu Beban Non-Linear (Non-Linear Load)?", "id": "Beban (Menarik) Arus (Tidak Sinusoidal) (Sumber Harmonisa)." },
  { "en": "Apa Contoh Beban Non-Linear?", "id": "Catu Daya (SMPS), VFD, Lampu Fluoresen/LED." },
  { "en": "Apa Itu Harmonisa Orde Ketiga (Triplen Harmonics)?", "id": "Harmonisa (Kelipatan 3) Yang Menumpuk Di Netral." },
  { "en": "Apa Dampak Harmonisa Triplen?", "id": "Menyebabkan (Kabel Netral) Sangat Panas (Overheating)." },
  { "en": "Apa Itu Faktor-K (K-Factor) Trafo?", "id": "Rating (Trafo) Menahan Panas (Akibat) Beban Harmonisa." },
  { "en": "Apa Itu Filter Pasif (Passive Filter) Harmonisa?", "id": "Rangkaian (LC) Ditala (Menyerap) Frekuensi Harmonisa." },
  { "en": "Apa Itu Filter Aktif (Active Filter) Harmonisa?", "id": "Inverter (Elektronika Daya) Menyuntikkan Anti-Harmonisa." },
  { "en": "Apa Itu Koreksi Faktor Daya (PFC)?", "id": "Membuat (Input) Beban (Tampak) Resistif (Faktor Daya 1)." },
  { "en": "Apa Itu PFC Pasif (Passive PFC)?", "id": "Menggunakan (Induktor/Kapasitor) Besar (Memperbaiki PF)." },
  { "en": "Apa Itu PFC Aktif (Active PFC)?", "id": "Menggunakan (Konverter Boost) Mengatur Arus Input (Sinusoidal)." },
  { "en": "Apa Itu Kontak Kering (Dry Contact)?", "id": "Kontak (Relai) Terisolasi (Tidak Memiliki) Tegangan Sendiri." },
  { "en": "Apa Itu Kontak Basah (Wet Contact)?", "id": "Kontak (Relai) Yang (Menyediakan) Sumber Tegangan (Internal)." },
  { "en": "Apa Itu Logika (Ladder) Rung?", "id": "Satu (Baris) Logika (Horizontal) Dalam Diagram Ladder." },
  { "en": "Apa Itu Logika (Ladder) Rail?", "id": "Dua (Garis) Vertikal (Sumber Daya) Diagram Ladder." },
  { "en": "Apa Itu Kontak NO (Normally Open)?", "id": "Kontak (Terbuka) Saat Koil Relai (Tidak Aktif)." },
  { "en": "Apa Itu Kontak NC (Normally Closed)?", "id": "Kontak (Tertutup) Saat Koil Relai (Tidak Aktif)." },
  { "en": "Apa Itu Rangkaian Pengunci (Latching/Seal-In)?", "id": "Kontak (Bantu) Menjaga Koil (Relai) Tetap Aktif." },
  { "en": "Apa Itu Rangkaian Interlock (Interlock)?", "id": "Logika (Mencegah) Dua Kontaktor (Berlawanan) Aktif Bersamaan." },
  { "en": "Apa Itu Relai Waktu Tunda (Time Delay Relay)?", "id": "Relai (Timer) Menunda (Aksi) Kontak (On/Off)." },
  { "en": "Apa Itu Relai On-Delay (Tunda Nyala)?", "id": "Timer (Mulai Hitung) Saat Koil (Diberi Energi)." },
  { "en": "Apa Itu Relai Off-Delay (Tunda Mati)?", "id": "Timer (Mulai Hitung) Saat Koil (Energi Dilepas)." },
  { "en": "Apa Itu Relai Latching (Latching Relay)?", "id": "Relai (Mekanikal) Mengunci Posisi (Tanpa Daya Koil)." },
  { "en": "Apa Itu Efek Peltier (Peltier Effect)?", "id": "Arus (Listrik) Menghasilkan (Perpindahan) Panas (Pendingin TEC)." },
  { "en": "Apa Itu Efek Seebeck (Seebeck Effect)?", "id": "Perbedaan (Panas) Menghasilkan (Tegangan) Listrik (Termokopel)." },
  { "en": "Apa Itu Efek Hall (Hall Effect)?", "id": "Medan (Magnet) Menghasilkan (Tegangan) Listrik (Sensor Arus)." },
  { "en": "Apa Itu Efek Piezoelektrik (Piezoelectric Effect)?", "id": "Tekanan (Mekanis) Menghasilkan (Tegangan) Listrik (Sensor Getar)." },
  { "en": "Apa Itu Superkonduktor (Superconductor)?", "id": "Material (Resistansi Listrik) Nol (Di Suhu Sangat Dingin)." },
  { "en": "Apa Itu Suhu Kritis (Critical Temperature/Tc)?", "id": "Suhu (Maksimum) Material (Menjadi) Superkonduktor." },
  { "en": "Apa Itu Efek Meissner (Meissner Effect)?", "id": "Superkonduktor (Menolak) Medan Magnet (Levitasi Magnetik)." },
  { "en": "Apa Itu SQUID (Superconducting Quantum Interference Device)?", "id": "Sensor (Magnet) Paling Sensitif (Berbasis Kuantum)." },
  { "en": "Apa Itu Sel Bahan Bakar (Fuel Cell)?", "id": "Mengubah (Energi Kimia) Hidrogen (Langsung) Menjadi Listrik." },
  { "en": "Apa Itu Elektroliser (Electrolyzer)?", "id": "Alat (Memecah) Air (Menjadi Hidrogen) Menggunakan Listrik." },
  { "en": "Apa Itu Hidrogen Hijau (Green Hydrogen)?", "id": "Hidrogen (Dihasilkan) Menggunakan Listrik (Energi) Terbarukan." },
  { "en": "Apa Itu LCR Meter?", "id": "Alat (Ukur) Presisi (Induktansi, Kapasitansi, Resistansi)." },
  { "en": "Apa Itu Penganalisis Spektrum (Spectrum Analyzer)?", "id": "Alat (Ukur) Sinyal (Dalam Domain) Frekuensi." },
  { "en": "Apa Itu Penganalisis Jaringan Vektor (VNA)?", "id": "Alat (Ukur) Karakteristik (S-Parameter) Jaringan RF." },
  { "en": "Apa Itu Penganalisis Logika (Logic Analyzer)?", "id": "Alat (Merekam) Banyak (Sinyal Digital) Secara Bersamaan." },
  { "en": "Apa Itu Osiloskop Penyimpanan Digital (DSO)?", "id": "Osiloskop (Menyimpan) Data (Bentuk Gelombang) Digital." },
  { "en": "Apa Itu Osiloskop Sinyal Campuran (MSO)?", "id": "Gabungan (Osiloskop Analog) Dan (Penganalisis Logika) Digital." },
  { "en": "Apa Itu Probe Diferensial (Differential Probe)?", "id": "Probe (Osiloskop) Mengukur (Tegangan) Antara Dua Titik (Non-Ground)." },
  { "en": "Apa Itu Probe Arus (Current Probe)?", "id": "Probe (Osiloskop) Mengukur (Bentuk Gelombang) Arus Listrik." },
  { "en": "Apa Itu Beban Elektronik (Electronic Load)?", "id": "Alat (Tes) Catu Daya (Beban Yang Dapat Diprogram)." },
  { "en": "Apa Itu SMU (Source Measure Unit)?", "id": "Alat (Gabungan) Sumber Dan Pengukur (Presisi Tinggi)." },
  { "en": "Apa Itu Router (Router)?", "id": "Perangkat Jaringan Menghubungkan Jaringan Berbeda." },
  { "en": "Apa Itu Switch (Switch)?", "id": "Perangkat Jaringan Menghubungkan Perangkat Dalam Satu LAN." },
  { "en": "Apa Itu Hub (Hub)?", "id": "Perangkat Jaringan Lama Mengulang Sinyal Ke Semua Port." },
  { "en": "Apa Itu Repeater (Repeater)?", "id": "Perangkat Jaringan Menguatkan Sinyal Untuk Jarak Jauh." },
  { "en": "Apa Itu Bridge (Bridge)?", "id": "Perangkat Jaringan Menghubungkan Dua Segmen LAN." },
  { "en": "Apa Itu Gateway (Gateway)?", "id": "Perangkat Jaringan Menerjemahkan Antar Protokol Berbeda." },
  { "en": "Apa Itu Model OSI (Open Systems Interconnection)?", "id": "Standar Konseptual 7 Lapisan Komunikasi Jaringan." },
  { "en": "Apa Itu Lapisan Fisik (Physical Layer) OSI?", "id": "Lapisan 1: Transmisi Bit Sinyal Listrik Dan Kabel." },
  { "en": "Apa Itu Lapisan Taut Data (Data Link Layer) OSI?", "id": "Lapisan 2: Mengatur Akses Fisik Dan MAC Address." },
  { "en": "Apa Itu Lapisan Jaringan (Network Layer) OSI?", "id": "Lapisan 3: Routing Paket Antar Jaringan (IP Address)." },
  { "en": "Apa Itu Lapisan Transport (Transport Layer) OSI?", "id": "Lapisan 4: Koneksi End-to-End (TCP Dan UDP)." },
  { "en": "Apa Itu Lapisan Sesi (Session Layer) OSI?", "id": "Lapisan 5: Mengelola Sesi Atau Dialog Komunikasi." },
  { "en": "Apa Itu Lapisan Presentasi (Presentation Layer) OSI?", "id": "Lapisan 6: Translasi Format Data (Enkripsi, Kompresi)." },
  { "en": "Apa Itu Lapisan Aplikasi (Application Layer) OSI?", "id": "Lapisan 7: Antarmuka Pengguna Ke Jaringan (HTTP, FTP)." },
  { "en": "Apa Itu Model TCP/IP (Transmission Control Protocol/Internet Protocol)?", "id": "Model Praktis Jaringan Yang Digunakan Internet (4 Lapis)." },
  { "en": "Apa Itu Alamat IP (IP Address)?", "id": "Alamat Logis Unik Perangkat Di Jaringan." },
  { "en": "Apa Itu IPv4 (Internet Protocol version 4)?", "id": "Alamat IP Versi 4 32-bit (Contoh: 192.168.1.1)." },
  { "en": "Apa Itu IPv6 (Internet Protocol version 6)?", "id": "Alamat IP Versi 6 128-bit (Menggantikan IPv4)." },
  { "en": "Apa Itu Alamat MAC (Media Access Control)?", "id": "Alamat Fisik Unik Perangkat Keras Jaringan (NIC)." },
  { "en": "Apa Itu Subnet Mask?", "id": "Menentukan Bagian Network Dan Host Dari IP Address." },
  { "en": "Apa Itu Default Gateway?", "id": "Alamat Router Untuk Mengakses Jaringan Luar (Internet)." },
  { "en": "Apa Itu DNS (Domain Name System)?", "id": "Sistem Menerjemahkan Nama Domain Menjadi IP Address." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol)?", "id": "Server Memberi IP Address Otomatis Ke Klien Jaringan." },
  { "en": "Apa Itu NAT (Network Address Translation)?", "id": "Mengubah Banyak IP Privat Menjadi Satu IP Publik." },
  { "en": "Apa Itu LAN (Local Area Network)?", "id": "Jaringan Area Lokal Terbatas (Satu Gedung, Rumah)." },
  { "en": "Apa Itu WAN (Wide Area Network)?", "id": "Jaringan Area Luas (Antar Kota, Negara, Internet)." },
  { "en": "Apa Itu MAN (Metropolitan Area Network)?", "id": "Jaringan Area Skala Metropolitan (Kota)." },
  { "en": "Apa Itu WLAN (Wireless Local Area Network)?", "id": "Jaringan LAN Nirkabel Menggunakan Teknologi Wi-Fi." },
  { "en": "Apa Itu Wi-Fi (Wireless Fidelity)?", "id": "Standar Teknologi Jaringan Nirkabel (IEEE 802.11)." },
  { "en": "Apa Itu Titik Akses (Access Point/AP)?", "id": "Perangkat Pusat Koneksi Jaringan Nirkabel (Wi-Fi)." },
  { "en": "Apa Itu SSID (Service Set Identifier)?", "id": "Nama Jaringan Wi-Fi Yang Ditampilkan Publik." },
  { "en": "Apa Itu WEP (Wired Equivalent Privacy)?", "id": "Standar Keamanan Wi-Fi Lama Yang Sangat Lemah." },
  { "en": "Apa Itu WPA (Wi-Fi Protected Access)?", "id": "Standar Keamanan Wi-Fi Pengganti WEP (Menggunakan TKIP)." },
  { "en": "Apa Itu WPA2 (Wi-Fi Protected Access 2)?", "id": "Standar Keamanan Wi-Fi Modern (Menggunakan AES)." },
  { "en": "Apa Itu WPA3 (Wi-Fi Protected Access 3)?", "id": "Standar Keamanan Wi-Fi Terbaru (Lebih Kuat Dari WPA2)." },
  { "en": "Apa Itu Ethernet?", "id": "Teknologi Jaringan Kabel LAN Paling Umum." },
  { "en": "Apa Itu Kabel UTP (Unshielded Twisted Pair)?", "id": "Kabel Ethernet Umum (Kategori Cat 5e/6)." },
  { "en": "Apa Itu Kabel STP (Shielded Twisted Pair)?", "id": "Kabel UTP Dengan Lapisan Pelindung Foil (Tahan Interferensi)." },
  { "en": "Apa Itu Kabel Fiber Optik (Fiber Optic)?", "id": "Kabel Transmisi Data Menggunakan Cahaya Kaca (Sangat Cepat)." },
  { "en": "Apa Itu Mode Tunggal (Single-Mode) Fiber?", "id": "Fiber Inti Kecil Untuk Jarak Sangat Jauh (Laser)." },
  { "en": "Apa Itu Mode Ganda (Multi-Mode) Fiber?", "id": "Fiber Inti Besar Untuk Jarak Pendek (LED)." },
  { "en": "Apa Itu HTTP (Hypertext Transfer Protocol)?", "id": "Protokol Aplikasi Untuk World Wide Web (WWW)." },
  { "en": "Apa Itu HTTPS (HTTP Secure)?", "id": "Versi Aman HTTP Yang Menggunakan Enkripsi TLS/SSL." },
  { "en": "Apa Itu FTP (File Transfer Protocol)?", "id": "Protokol Aplikasi Standar Untuk Transfer File." },
  { "en": "Apa Itu SMTP (Simple Mail Transfer Protocol)?", "id": "Protokol Standar Untuk Mengirim Email." },
  { "en": "Apa Itu POP3 (Post Office Protocol 3)?", "id": "Protokol Standar Untuk Mengambil Email (Mengunduh)." },
  { "en": "Apa Itu IMAP (Internet Message Access Protocol)?", "id": "Protokol Standar Untuk Mengakses Email (Sinkronisasi)." },
  { "en": "Apa Itu SSH (Secure Shell)?", "id": "Protokol Aman Untuk Akses Remote Terminal (Shell)." },
  { "en": "Apa Itu Telnet?", "id": "Protokol Akses Remote Terminal Yang Tidak Aman." },
  { "en": "Apa Itu Ping?", "id": "Perintah Jaringan Menguji Konektivitas Host (ICMP)." },
  { "en": "Apa Itu Traceroute (Tracert)?", "id": "Perintah Jaringan Melacak Rute Paket Ke Host." },
  { "en": "Apa Itu Refraksi (Pembiasan)?", "id": "Pembelokan Cahaya Saat Melewati Medium Berbeda." },
  { "en": "Apa Itu Refleksi (Pemantulan)?", "id": "Pemantulan Cahaya Saat Mengenai Permukaan." },
  { "en": "Apa Itu Difraksi (Lenturan)?", "id": "Pembelokan Gelombang Cahaya Saat Melewati Celah Sempit." },
  { "en": "Apa Itu Interferensi (Interference)?", "id": "Interaksi Penjumlahan Atau Pengurangan Dua Gelombang." },
  { "en": "Apa Itu Polarisasi (Polarization)?", "id": "Pembatasan Arah Getar Gelombang Cahaya." },
  { "en": "Apa Itu Laser?", "id": "Sumber Cahaya Koheren Dan Monokromatik." },
  { "en": "Apa Itu Cahaya Koheren (Coherent)?", "id": "Cahaya Dengan Hubungan Fasa Yang Tetap Dan Stabil." },
  { "en": "Apa Itu Cahaya Monokromatik (Monochromatic)?", "id": "Cahaya Yang Terdiri Dari Satu Panjang Gelombang (Satu Warna)." },
  { "en": "Apa Itu Spektrum Elektromagnetik?", "id": "Rentang Semua Frekuensi Radiasi Elektromagnetik." },
  { "en": "Apa Itu Sinar Inframerah (Infrared)?", "id": "Radiasi Elektromagnetik Di Bawah Cahaya Merah (Panas)." },
  { "en": "Apa Itu Sinar Ultraviolet (UV)?", "id": "Radiasi Elektromagnetik Di Atas Cahaya Ungu." },
  { "en": "Apa Itu Sinar-X (X-Ray)?", "id": "Radiasi Elektromagnetik Frekuensi Sangat Tinggi (Medis)." },
  { "en": "Apa Itu Sinar Gamma (Gamma Ray)?", "id": "Radiasi Elektromagnetik Paling Energik (Radioaktif)." },
  { "en": "Apa Itu Foton (Photon)?", "id": "Kuantum Atau Paket Energi Cahaya (Partikel Cahaya)." },
  { "en": "Apa Itu Efek Fotolistrik (Photoelectric Effect)?", "id": "Keluarnya Elektron Dari Logam Saat Dikenai Cahaya." },
  { "en": "Apa Itu Dualitas Gelombang-Partikel?", "id": "Konsep Materi Dan Cahaya Bersifat Gelombang Sekaligus Partikel." },
  { "en": "Apa Itu Lensa Konveks (Cembung)?", "id": "Lensa Yang Mengumpulkan Cahaya (Titik Fokus Positif)." },
  { "en": "Apa Itu Lensa Konkaf (Cekung)?", "id": "Lensa Yang Menyebarkan Cahaya (Titik Fokus Negatif)." },
  { "en": "Apa Itu Jarak Fokus (Focal Length)?", "id": "Jarak Dari Pusat Lensa Ke Titik Fokus." },
  { "en": "Apa Itu Apertur (Aperture)?", "id": "Bukaan Lensa Yang Mengontrol Jumlah Cahaya Masuk." },
  { "en": "Apa Itu F-Stop (F-Number)?", "id": "Rasio Jarak Fokus Terhadap Diameter Apertur." },
  { "en": "Apa Itu Aberasi Kromatik (Chromatic Aberration)?", "id": "Cacat Lensa Fokus Warna Berbeda Di Titik Berbeda." },
  { "en": "Apa Itu Aberasi Sferis (Spherical Aberration)?", "id": "Cacat Lensa Fokus Tepi Dan Tengah Di Titik Berbeda." },
  { "en": "Apa Itu Mikroskop (Microscope)?", "id": "Alat Optik Melihat Objek Sangat Kecil." },
  { "en": "Apa Itu Teleskop (Telescope)?", "id": "Alat Optik Melihat Objek Sangat Jauh." },
  { "en": "Apa Itu Serat Optik (Optical Fiber)?", "id": "Media Transmisi Cahaya Berbasis Pantulan Internal Total." },
  { "en": "Apa Itu Pantulan Internal Total (Total Internal Reflection)?", "id": "Pantulan Sempurna Cahaya Di Dalam Medium Padat." },
  { "en": "Apa Itu LED (Light Emitting Diode)?", "id": "Dioda Semikonduktor Yang Memancarkan Cahaya." },
  { "en": "Apa Itu OLED (Organic Light Emitting Diode)?", "id": "LED Yang Menggunakan Lapisan Bahan Organik." },
  { "en": "Apa Itu LCD (Liquid Crystal Display)?", "id": "Layar Yang Menggunakan Kristal Cair Dan Lampu Latar." },
  { "en": "Apa Itu Lampu Latar (Backlight)?", "id": "Sumber Cahaya Di Belakang Panel LCD." },
  { "en": "Apa Itu Panel E-Ink (E-Ink)?", "id": "Tampilan Bistabil Reflektif Yang Sangat Hemat Daya." },
  { "en": "Apa Itu Tampilan Bistabil (Bistable Display)?", "id": "Tampilan Yang Hanya Butuh Daya Saat Berubah (E-Ink)." },
  { "en": "Apa Itu Optocoupler (Optoisolator)?", "id": "Isolasi Sirkuit Menggunakan Cahaya (LED Dan Fototransistor)." },
  { "en": "Apa Itu Fototransistor (Phototransistor)?", "id": "Transistor Yang Diaktifkan Oleh Cahaya (Bukan Arus Basis)." },
  { "en": "Apa Itu Fotodioda (Photodiode)?", "id": "Dioda Semikonduktor Mendeteksi Cahaya (Menghasilkan Arus)." },
  { "en": "Apa Itu Sel Surya (Solar Cell/Photovoltaic)?", "id": "Mengubah Energi Cahaya Matahari Langsung Menjadi Listrik." },
  { "en": "Apa Itu LDR (Light Dependent Resistor)?", "id": "Resistor Nilai Hambatan Berubah Tergantung Intensitas Cahaya." },
  { "en": "Apa Itu Interferometer (Interferometer)?", "id": "Alat Mengukur Sifat Gelombang Menggunakan Interferensi." },
  { "en": "Apa Itu Holografi (Holography)?", "id": "Teknik Merekam Gambar Tiga Dimensi Menggunakan Laser." },
  { "en": "Apa Itu Spektrometer (Spectrometer)?", "id": "Alat Memisahkan Dan Mengukur Komponen Spektral Cahaya." },
  { "en": "Apa Itu Efek Raman (Raman Scattering)?", "id": "Hamburan Cahaya Tidak Elastis Untuk Identifikasi Material." },
  { "en": "Apa Itu Efek Doppler (Doppler Effect)?", "id": "Pergeseran Frekuensi Gelombang Akibat Gerakan Sumber." },
  { "en": "Apa Itu Pergeseran Merah (Redshift)?", "id": "Efek Doppler Cahaya Benda Menjauh (Alam Semesta)." },
  { "en": "Apa Itu Pergeseran Biru (Blueshift)?", "id": "Efek Doppler Cahaya Benda Mendekat." },
  { "en": "Apa Itu Radiasi Benda Hitam (Black-Body Radiation)?", "id": "Radiasi Elektromagnetik Dilepaskan Benda Berdasarkan Suhu." },
  { "en": "Apa Itu Hukum Planck (Planck's Law)?", "id": "Rumus Mekanika Kuantum Menjelaskan Radiasi Benda Hitam." },
  { "en": "Apa Itu Hukum Stefan-Boltzmann?", "id": "Total Energi Radiasi Benda Hitam Sebanding Pangkat Empat Suhu." },
  { "en": "Apa Itu Hukum Pergeseran Wien (Wien's Law)?", "id": "Puncak Panjang Gelombang Radiasi Benda Hitam Bergeser Tergantung Suhu." },
  { "en": "Apa Itu Jembatan Rangka (Truss Bridge)?", "id": "Jembatan Menggunakan Struktur Rangka Batang Segitiga." },
  { "en": "Apa Itu Jembatan Gantung (Suspension Bridge)?", "id": "Jembatan Digantung Oleh Kabel Utama Dan Hanger." },
  { "en": "Apa Itu Jembatan Kabel-Tetap (Cable-Stayed Bridge)?", "id": "Jembatan Kabel Langsung Terhubung Dari Menara Ke Gelagar." },
  { "en": "Apa Itu Jembatan Lengkung (Arch Bridge)?", "id": "Jembatan Menyalurkan Beban Melalui Bentuk Lengkungan." },
  { "en": "Apa Itu Abutment (Abutment) Jembatan?", "id": "Struktur Penahan Dukungan Di Kedua Ujung Jembatan." },
  { "en": "Apa Itu Dermaga (Pier) Jembatan?", "id": "Struktur Penyangga Kolom Di Tengah Bentang Jembatan." },
  { "en": "Apa Itu Gelagar (Girder) Jembatan?", "id": "Struktur Balok Horizontal Utama Penahan Lantai Kendaraan." },
  { "en": "Apa Itu Dek (Deck) Jembatan?", "id": "Permukaan Lantai Jembatan Tempat Lalu Lintas Lewat." },
  { "en": "Apa Itu Sambungan Ekspansi (Expansion Joint) Jembatan?", "id": "Celah Fleksibel Mengakomodasi Pemuaian Material." },
  { "en": "Apa Itu Terowongan (Tunnel)?", "id": "Jalur Bawah Tanah Menembus Bukit Atau Bawah Air." },
  { "en": "Apa Itu Mesin Bor Terowongan (TBM)?", "id": "Mesin Pengebor Otomatis Untuk Membuat Terowongan." },
  { "en": "Apa Kepanjangan TBM (Tunnel Boring Machine)?", "id": "Mesin Bor Terowongan." },
  { "en": "Apa Itu Metode Gali-Dan-Tutup (Cut-and-Cover)?", "id": "Menggali Parit, Membangun Terowongan, Menimbun Kembali." },
  { "en": "Apa Itu Mekanika Tanah (Soil Mechanics)?", "id": "Studi Sifat Dan Perilaku Tanah Untuk Teknik Sipil." },
  { "en": "Apa Itu Kapasitas Dukung (Bearing Capacity) Tanah?", "id": "Kemampuan Tanah Menahan Beban Fondasi Tanpa Runtuh." },
  { "en": "Apa Itu Penurunan (Settlement) Tanah?", "id": "Penurunan Vertikal Tanah Akibat Beban Fondasi." },
  { "en": "Apa Itu Dinding Penahan (Retaining Wall)?", "id": "Dinding Struktur Menahan Tekanan Lateral Tanah." },
  { "en": "Apa Itu Hidrologi (Hydrology)?", "id": "Ilmu Studi Pergerakan, Distribusi, Dan Kualitas Air Bumi." },
  { "en": "Apa Itu Drainase (Drainage)?", "id": "Sistem Saluran Pembuangan Air Permukaan Atau Bawah Tanah." },
  { "en": "Apa Itu Irigasi (Irrigation)?", "id": "Sistem Pengairan Buatan Untuk Lahan Pertanian." },
  { "en": "Apa Itu Denah (Floor Plan) Arsitektur?", "id": "Gambar Tampak Atas Tata Ruang Internal Bangunan." },
  { "en": "Apa Itu Tampak (Elevation) Arsitektur?", "id": "Gambar Tampak Luar Sisi Bangunan Depan, Samping." },
  { "en": "Apa Itu Potongan (Section) Arsitektur?", "id": "Gambar Penampang Vertikal Menunjukkan Struktur Internal." },
  { "en": "Apa Itu Bangunan Hijau (Green Building)?", "id": "Bangunan Desain Efisien Energi Dan Ramah Lingkungan." },
  { "en": "Apa Kepanjangan HVAC (Heating, Ventilation, and Air Conditioning)?", "id": "Sistem Pemanas, Ventilasi, Dan Pendingin Udara." },
  { "en": "Apa Fungsi Ventilasi (Ventilation)?", "id": "Proses Penggantian Atau Sirkulasi Udara Dalam Ruangan." },
  { "en": "Apa Itu Unit Penanganan Udara (AHU)?", "id": "Unit Sentral Mengkondisikan Dan Mensirkulasikan Udara HVAC." },
  { "en": "Apa Kepanjangan AHU (Air Handling Unit)?", "id": "Unit Penanganan Udara." },
  { "en": "Apa Itu Pendingin (Chiller)?", "id": "Mesin Besar Mendinginkan Air Untuk Sistem AC Sentral." },
  { "en": "Apa Itu Saluran (Ducting) HVAC?", "id": "Saluran Pipa Kotak Distribusi Udara Dingin Atau Panas." },
  { "en": "Apa Itu Termostat (Thermostat)?", "id": "Sensor Pengatur Suhu Ruangan Kontrol AC Atau Pemanas." },
  { "en": "Apa Itu Sistem Plambing (Plumbing)?", "id": "Sistem Perpipaan Distribusi Air Bersih Dan Pembuangan Air Kotor." },
  { "en": "Apa Itu Perangkap P (P-Trap) Plambing?", "id": "Pipa Lengkung Menahan Air Mencegah Bau Selokan Masuk." },
  { "en": "Apa Itu Sistem Sprinkler (Fire Sprinkler)?", "id": "Sistem Pemadam Kebakaran Pancaran Air Otomatis." },
  { "en": "Apa Itu Alarm Kebakaran (Fire Alarm)?", "id": "Sistem Deteksi Asap Atau Panas Peringatan Dini Kebakaran." },
  { "en": "Apa Itu Detektor Asap (Smoke Detector)?", "id": "Sensor Mendeteksi Adanya Partikel Asap Di Udara." },
  { "en": "Apa Itu Detektor Panas (Heat Detector)?", "id": "Sensor Mendeteksi Kenaikan Suhu Ekstrem Akibat Kebakaran." },
  { "en": "Apa Itu APAR (Alat Pemadam Api Ringan)?", "id": "Tabung Pemadam Api Portabel Manual." },
  { "en": "Apa Itu Sistem Hidran (Hydrant System)?", "id": "Sistem Pipa Pasokan Air Pemadam Kebakaran." },
  { "en": "Apa Itu Manajemen Proyek (Project Management)?", "id": "Merencanakan, Melaksanakan, Dan Mengendalikan Proyek." },
  { "en": "Apa Itu Lingkup (Scope) Proyek?", "id": "Batasan Pekerjaan Yang Harus Diselesaikan Dalam Proyek." },
  { "en": "Apa Itu Bagan Gantt (Gantt Chart)?", "id": "Bagan Batang Visualisasi Jadwal Atau Timeline Proyek." },
  { "en": "Apa Itu Jalur Kritis (Critical Path) Proyek?", "id": "Rangkaian Tugas Terpanjang Menentukan Durasi Total Proyek." },
  { "en": "Apa Itu WBS (Work Breakdown Structure)?", "id": "Pemecahan Proyek Menjadi Tugas-Tugas Kecil Terkelola." },
  { "en": "Apa Itu Tonggak (Milestone) Proyek?", "id": "Titik Pencapaian Penting Tanggal Dalam Proyek." },
  { "en": "Apa Itu Pemangku Kepentingan (Stakeholder) Proyek?", "id": "Siapapun Yang Tertarik Atau Terdampak Oleh Proyek." },
  { "en": "Apa Itu Manajemen Risiko (Risk Management)?", "id": "Mengidentifikasi Dan Merespon Potensi Masalah Proyek." },
  { "en": "Apa Itu Metodologi Waterfall (Air Terjun)?", "id": "Metodologi Proyek Linear Tahap Demi Tahap." },
  { "en": "Apa Itu Metodologi Agile (Tangkas)?", "id": "Metodologi Proyek Iteratif Dan Fleksibel." },
  { "en": "Apa Itu Scrum (Scrum)?", "id": "Kerangka Kerja Populer Manajemen Proyek Agile." },
  { "en": "Apa Itu Sprint (Sprint) Dalam Scrum?", "id": "Siklus Kerja Waktu Tetap 1-4 Minggu Dalam Scrum." },
  { "en": "Apa Itu Analisis SWOT (SWOT Analysis)?", "id": "Analisis Kekuatan, Kelemahan, Peluang, Ancaman." },
  { "en": "Apa Kepanjangan SWOT?", "id": "Strengths, Weaknesses, Opportunities, Threats." },
  { "en": "Apa Itu Studi Kelayakan (Feasibility Study)?", "id": "Analisis Menentukan Apakah Proyek Layak Dikerjakan." },
  { "en": "Apa Itu Pengembalian Investasi (ROI)?", "id": "Ukuran Profitabilitas Rasio Keuntungan Terhadap Biaya." },
  { "en": "Apa Kepanjangan ROI (Return on Investment)?", "id": "Pengembalian Investasi." },
  { "en": "Apa Itu Titik Impas (Break-Even Point/BEP)?", "id": "Titik Dimana Total Pendapatan Sama Dengan Total Biaya." },
  { "en": "Apa Itu Depresiasi (Depreciation/Penyusutan)?", "id": "Penurunan Nilai Aset Seiring Waktu Akuntansi." },
  { "en": "Apa Itu Aset (Asset)?", "id": "Sumber Daya Bernilai Ekonomi Yang Dimiliki Perusahaan." },
  { "en": "Apa Itu Liabilitas (Liability)?", "id": "Kewajiban Atau Hutang Perusahaan." },
  { "en": "Apa Itu Ekuitas (Equity)?", "id": "Nilai Kepemilikan Aset Dikurangi Liabilitas." },
  { "en": "Apa Itu Neraca (Balance Sheet)?", "id": "Laporan Keuangan Posisi Aset, Liabilitas, Ekuitas." },
  { "en": "Apa Itu Laporan Laba Rugi (Income Statement)?", "id": "Laporan Keuangan Pendapatan Dan Biaya Periode Tertentu." },
  { "en": "Apa Itu Fisika Kuantum?", "id": "Studi Materi Dan Energi Pada Skala Atomik." },
  { "en": "Apa Itu Prinsip Ketidakpastian Heisenberg?", "id": "Posisi Dan Momentum Tidak Pasti Bersamaan." },
  { "en": "Apa Itu Terowongan Kuantum (Quantum Tunneling)?", "id": "Partikel Menembus Penghalang Energi Potensial." },
  { "en": "Apa Itu Dualitas Gelombang-Partikel?", "id": "Partikel Elektron Bersifat Gelombang Dan Partikel." },
  { "en": "Apa Itu Atom (Atom)?", "id": "Unit Dasar Pembentuk Materi Terkecil." },
  { "en": "Apa Itu Inti Atom (Atomic Nucleus)?", "id": "Pusat Atom Berisi Proton Dan Neutron." },
  { "en": "Apa Itu Neutron (Neutron)?", "id": "Partikel Subatom Bermuatan Netral Di Inti." },
  { "en": "Apa Itu Isotop (Isotope)?", "id": "Atom Unsur Sama Dengan Jumlah Neutron Berbeda." },
  { "en": "Apa Itu Ion (Ion)?", "id": "Atom Atau Molekul Yang Bermuatan Listrik." },
  { "en": "Apa Itu Kation (Cation)?", "id": "Ion Yang Bermuatan Positif Kehilangan Elektron." },
  { "en": "Apa Itu Anion (Anion)?", "id": "Ion Yang Bermuatan Negatif Menerima Elektron." },
  { "en": "Apa Itu Molekul (Molecule)?", "id": "Gabungan Dua Atom Atau Lebih Ikatan Kimia." },
  { "en": "Apa Itu Ikatan Kovalen (Covalent Bond)?", "id": "Ikatan Kimia Berbagi Pasangan Elektron Valensi." },
  { "en": "Apa Itu Ikatan Ionik (Ionic Bond)?", "id": "Ikatan Kimia Gaya Tarik Antar Ion Berlawanan." },
  { "en": "Apa Itu Ikatan Logam (Metallic Bond)?", "id": "Ikatan Lautan Elektron Antar Atom Logam." },
  { "en": "Apa Itu Larutan (Solution)?", "id": "Campuran Homogen Terlarut Dan Pelarut." },
  { "en": "Apa Itu Pelarut (Solvent)?", "id": "Komponen Jumlah Terbanyak Dalam Larutan Contoh: Air." },
  { "en": "Apa Itu Zat Terlarut (Solute)?", "id": "Komponen Jumlah Lebih Sedikit Dalam Larutan Garam." },
  { "en": "Apa Itu Molaritas (Molarity)?", "id": "Satuan Konsentrasi Mol Zat Terlarut Per Liter Larutan." },
  { "en": "Apa Itu Reaksi Kimia (Chemical Reaction)?", "id": "Proses Mengubah Reaktan Menjadi Produk Zat Baru." },
  { "en": "Apa Itu Katalis (Catalyst)?", "id": "Zat Mempercepat Laju Reaksi Tanpa Ikut Bereaksi." },
  { "en": "Apa Itu Enzim (Enzyme)?", "id": "Katalis Biologis Protein Dalam Tubuh Makhluk Hidup." },
  { "en": "Apa Itu Asam (Acid)?", "id": "Zat Melepas Ion H+ Dalam Air PH < 7." },
  { "en": "Apa Itu Basa (Base)?", "id": "Zat Melepas Ion OH- Dalam Air PH > 7." },
  { "en": "Apa Itu Skala PH (PH Scale)?", "id": "Ukuran Tingkat Keasaman Atau Kebasaan 0-14." },
  { "en": "Apa Itu Reaksi Netralisasi (Neutralization)?", "id": "Reaksi Antara Asam Dan Basa Menghasilkan Garam, Air." },
  { "en": "Apa Itu Elektrokimia (Electrochemistry)?", "id": "Studi Hubungan Listrik Dan Reaksi Kimia." },
  { "en": "Apa Itu Sel Volta (Voltaic/Galvanic Cell)?", "id": "Menghasilkan Listrik Energi Dari Reaksi Kimia Spontan." },
  { "en": "Apa Itu Anoda (Anode) Sel Volta?", "id": "Elektroda Tempat Terjadinya Reaksi Oksidasi Kutub Negatif." },
  { "en": "Apa Itu Katoda (Cathode) Sel Volta?", "id": "Elektroda Tempat Terjadinya Reaksi Reduksi Kutub Positif." },
  { "en": "Apa Itu Oksidasi (Oxidation)?", "id": "Proses Pelepasan Kehilangan Elektron Biloks Naik." },
  { "en": "Apa Itu Reduksi (Reduction)?", "id": "Proses Penerimaan Penangkapan Elektron Biloks Turun." },
  { "en": "Apa Itu Reaksi Redoks (Redox Reaction)?", "id": "Reaksi Gabungan Reduksi Dan Oksidasi Terjadi Bersamaan." },
  { "en": "Apa Itu Elektrolit (Electrolyte)?", "id": "Cairan Larutan Yang Dapat Menghantarkan Listrik Ion." },
  { "en": "Apa Itu Jembatan Garam (Salt Bridge)?", "id": "Penghubung Menetralkan Muatan Ion Antar Setengah Sel." },
  { "en": "Apa Itu Elektroplating (Electroplating/Penyepuhan)?", "id": "Pelapisan Logam Menggunakan Metode Elektrolisis." },
  { "en": "Apa Itu Kalkulus (Calculus)?", "id": "Cabang Matematika Studi Perubahan Limit, Turunan, Integral." },
  { "en": "Apa Itu Turunan (Derivative)?", "id": "Mengukur Laju Perubahan Sesaat Suatu Fungsi." },
  { "en": "Apa Itu Integral (Integral)?", "id": "Kebalikan Turunan Mengukur Luas Di Bawah Kurva." },
  { "en": "Apa Itu Persamaan Diferensial (Differential Equation)?", "id": "Persamaan Matematika Melibatkan Turunan Suatu Fungsi." },
  { "en": "Apa Itu Aljabar Linear (Linear Algebra)?", "id": "Cabang Matematika Studi Vektor Matriks, Ruang Vektor." },
  { "en": "Apa Itu Aljabar Linear (Linear Algebra)?", "id": "Cabang Matematika Studi Vektor Matriks Ruang Vektor." },
  { "en": "Apa Itu Vektor (Vector)?", "id": "Besaran Matematika Yang Memiliki Arah Dan Nilai." },
  { "en": "Apa Itu Skalar (Scalar)?", "id": "Besaran Matematika Yang Hanya Memiliki Nilai." },
  { "en": "Apa Itu Matriks (Matrix)?", "id": "Susunan Angka Persegi Panjang Dalam Baris Dan Kolom." },
  { "en": "Apa Itu Determinan (Determinant) Matriks?", "id": "Nilai Skalar Unik Dari Matriks Bujur Sangkar." },
  { "en": "Apa Itu Invers (Inverse) Matriks?", "id": "Matriks Kebalikan Jika Dikalikan Menjadi Identitas." },
  { "en": "Apa Itu Eigenvalue (Nilai Eigen)?", "id": "Skalar Karakteristik Transformasi Linear Suatu Matriks." },
  { "en": "Apa Itu Eigenvector (Vektor Eigen)?", "id": "Vektor Arahnya Tetap Setelah Transformasi Linear Matriks." },
  { "en": "Apa Itu Analisis Fourier (Fourier Analysis)?", "id": "Memecah Sinyal Kompleks Menjadi Gelombang Sinus Sederhana." },
  { "en": "Apa Itu Deret Fourier (Fourier Series)?", "id": "Representasi Fungsi Periodik Sebagai Jumlah Sinusoida." },
  { "en": "Apa Itu Transformasi Fourier (Fourier Transform)?", "id": "Mengubah Sinyal Domain Waktu Ke Domain Frekuensi." },
  { "en": "Apa Itu Struktur Data (Data Structure)?", "id": "Cara Mengatur Dan Menyimpan Data Di Komputer." },
  { "en": "Apa Itu Array (Array/Larik)?", "id": "Kumpulan Elemen Tipe Sama Disimpan Berurutan." },
  { "en": "Apa Itu Linked List (Daftar Tertaut)?", "id": "Kumpulan Elemen Node Terhubung Menggunakan Pointer." },
  { "en": "Apa Itu Stack (Tumpukan)?", "id": "Struktur Data LIFO (Last In, First Out)." },
  { "en": "Apa Itu Queue (Antrian)?", "id": "Struktur Data FIFO (First In, First Out)." },
  { "en": "Apa Itu Pohon (Tree)?", "id": "Struktur Data Hierarkis Node Induk Dan Anak." },
  { "en": "Apa Itu Pohon Biner (Binary Tree)?", "id": "Pohon Setiap Node Memiliki Maksimal Dua Anak." },
  { "en": "Apa Itu Graf (Graph)?", "id": "Struktur Data Kumpulan Titik Node Dihubungkan Tepi Edge." },
  { "en": "Apa Itu Tabel Hash (Hash Table)?", "id": "Struktur Data Pencarian Cepat Menggunakan Fungsi Hash." },
  { "en": "Apa Itu Algoritma (Algorithm)?", "id": "Langkah-Langkah Logis Terurut Menyelesaikan Suatu Masalah." },
  { "en": "Apa Itu Kompleksitas Waktu (Time Complexity)?", "id": "Ukuran Seberapa Lama Algoritma Berjalan (Big O)." },
  { "en": "Apa Itu Notasi Big O (Big O Notation)?", "id": "Notasi Menggambarkan Performa Asimptotik Algoritma." },
  { "en": "Apa Itu Algoritma Pengurutan (Sorting Algorithm)?", "id": "Algoritma Mengurutkan Kumpulan Data Angka." },
  { "en": "Apa Itu Bubble Sort (Sortir Gelembung)?", "id": "Algoritma Pengurutan Sederhana Membandingkan Pasangan Bersebelahan." },
  { "en": "Apa Itu Quick Sort (Sortir Cepat)?", "id": "Algoritma Pengurutan Efisien Divide And Conquer Pivot." },
  { "en": "Apa Itu Algoritma Pencarian (Searching Algorithm)?", "id": "Algoritma Menemukan Data Elemen Dalam Kumpulan." },
  { "en": "Apa Itu Pencarian Linear (Linear Search)?", "id": "Mencari Data Satu Per Satu Dari Awal." },
  { "en": "Apa Itu Pencarian Biner (Binary Search)?", "id": "Mencari Data Data Harus Terurut Bagi Dua." },
  { "en": "Apa Itu Pemrosesan Bahasa Alami (NLP)?", "id": "Cabang AI Memahami Dan Memproses Bahasa Manusia." },
  { "en": "Apa Kepanjangan NLP (Natural Language Processing)?", "id": "Pemrosesan Bahasa Alami." },
  { "en": "Apa Itu Visi Komputer (Computer Vision)?", "id": "Cabang AI Memahami Dan Menganalisis Gambar Visual." },
  { "en": "Apa Itu Sistem Pakar (Expert System)?", "id": "AI Mensimulasikan Pengetahuan Dan Keputusan Pakar." },
  { "en": "Apa Itu Jaringan Saraf Konvolusional (CNN)?", "id": "Jenis Deep Learning Sangat Baik Untuk Visi Komputer." },
  { "en": "Apa Kepanjangan CNN (Convolutional Neural Network)?", "id": "Jaringan Saraf Konvolusional." },
  { "en": "Apa Itu Jaringan Saraf Berulang (RNN)?", "id": "Jenis Deep Learning Memiliki Memori Data Sekuensial." },
  { "en": "Apa Kepanjangan RNN (Recurrent Neural Network)?", "id": "Jaringan Saraf Berulang." },
  { "en": "Apa Itu LSTM (Long Short-Term Memory)?", "id": "Arsitektur RNN Mengatasi Hilangnya Gradien." },
  { "en": "Apa Itu Transformer (Model Arsitektur)?", "id": "Model Deep Learning Berbasis Perhatian Attention Populer." },
  { "en": "Apa Itu Model Bahasa Besar (LLM)?", "id": "Model AI Transformer Dilatih Data Teks Sangat Besar." },
  { "en": "Apa Kepanjangan LLM (Large Language Model)?", "id": "Model Bahasa Besar." },
  { "en": "Apa Itu Realitas Virtual (Virtual Reality/VR)?", "id": "Simulasi Imersif Pengguna Masuk Dunia Digital." },
  { "en": "Apa Itu Realitas Tertambah (Augmented Reality/AR)?", "id": "Melapisi Informasi Digital Grafis Ke Dunia Nyata." },
  { "en": "Apa Itu Realitas Campuran (Mixed Reality/MR)?", "id": "Gabungan Interaksi Dunia Nyata Dan Virtual." },
  { "en": "Apa Itu Metaverse (Metaverse)?", "id": "Konsep Ruang Virtual Internet Tiga Dimensi." },
  { "en": "Apa Itu Blockchain (Rantai Blok)?", "id": "Buku Besar Digital Terdistribusi Aman Tidak Berubah." },
  { "en": "Apa Itu Mata Uang Kripto (Cryptocurrency)?", "id": "Mata Uang Digital Menggunakan Kriptografi Di Blockchain." },
  { "en": "Apa Itu Bitcoin (Bitcoin)?", "id": "Mata Uang Kripto Pertama Paling Terkenal." },
  { "en": "Apa Itu Penambangan (Mining) Kripto?", "id": "Proses Verifikasi Transaksi Membuat Blok Blockchain." },
  { "en": "Apa Itu Kontrak Pintar (Smart Contract)?", "id": "Program Otomatis Eksekusi Disimpan Di Blockchain." },
  { "en": "Apa Itu Tokenisasi (Tokenization)?", "id": "Representasi Aset Digital Token Di Blockchain." },
  { "en": "Apa Itu NFT (Non-Fungible Token)?", "id": "Token Unik Tidak Dapat Ditukar Di Blockchain." },
  { "en": "Apa Itu DeFi (Decentralized Finance)?", "id": "Layanan Keuangan Terdesentralisasi Di Blockchain." },
  { "en": "Apa Itu Linux?", "id": "Sistem Operasi Open-Source Banyak Digunakan Server." },
  { "en": "Apa Itu Kernel (Kernel) Linux?", "id": "Inti Utama Dari Sistem Operasi Linux." },
  { "en": "Apa Itu Terminal (Terminal) Linux?", "id": "Antarmuka Baris Perintah CLI Untuk Perintah Teks." },
  { "en": "Apa Itu Shell (Shell) Linux?", "id": "Program Penerjemah Perintah Pengguna Contoh: Bash." },
  { "en": "Apa Perintah 'Ls' (Ls Command) Di Linux?", "id": "Menampilkan Daftar List File Dan Direktori." },
  { "en": "Apa Perintah 'Cd' (Cd Command) Di Linux?", "id": "Mengubah Direktori Change Directory Saat Ini." },
  { "en": "Apa Perintah 'Pwd' (Pwd Command) Di Linux?", "id": "Menampilkan Direktori Kerja Saat Ini Print Working Directory." },
  { "en": "Apa Perintah 'Mkdir' (Mkdir Command) Di Linux?", "id": "Membuat Direktori Make Directory Baru." },
  { "en": "Apa Perintah 'Rm' (Rm Command) Di Linux?", "id": "Menghapus Remove File Atau Direktori." },
  { "en": "Apa Perintah 'Cp' (Cp Command) Di Linux?", "id": "Menyalin Copy File Atau Direktori." },
  { "en": "Apa Perintah 'Mv' (Mv Command) Di Linux?", "id": "Memindahkan Move Atau Mengganti Nama Rename File." },
  { "en": "Apa Perintah 'Sudo' (Sudo Command) Di Linux?", "id": "Menjalankan Perintah Sebagai Super User Root." },
  { "en": "Apa Itu Root (Root) Di Linux?", "id": "Pengguna Dengan Hak Akses Tertinggi Administrator." },
  { "en": "Apa Itu Izin File (File Permission) Linux?", "id": "Mengatur Hak Aksa Baca, Tulis, Eksekusi." },
  { "en": "Apa Perintah 'Chmod' (Chmod Command)?", "id": "Mengubah Izin Change Mode File." },
  { "en": "Apa Perintah 'Chown' (Chown Command)?", "id": "Mengubah Kepemilikan Change Owner File." },
  { "en": "Apa Itu Skrip Shell (Shell Script)?", "id": "File Berisi Kumpulan Perintah Linux Otomatisasi." },
  { "en": "Apa Itu Cron (Cron Job)?", "id": "Penjadwal Tugas Otomatis Scheduler Di Linux." },
  { "en": "Apa Itu SSH (Secure Shell)?", "id": "Protokol Koneksi Remote Terminal Yang Aman Terenkripsi." },
  { "en": "Apa Itu SCP (Secure Copy Protocol)?", "id": "Menyalin File Antar Komputer Melalui SSH." },
  { "en": "Apa Itu RDP (Remote Desktop Protocol)?", "id": "Protokol Remote Desktop Grafis GUI Milik Microsoft." },
  { "en": "Apa Itu VNC (Virtual Network Computing)?", "id": "Sistem Remote Desktop Grafis GUI Lintas Platform." },
  { "en": "Apa Itu Server Web (Web Server)?", "id": "Perangkat Lunak Penyaji Halaman Web Contoh: Apache, Nginx." },
  { "en": "Apa Itu Server Basis Data (Database Server)?", "id": "Perangkat Lunak Pengelola Basis Data Contoh: MySQL, PostgreSQL." },
  { "en": "Apa Itu Server Aplikasi (Application Server)?", "id": "Menjalankan Logika Bisnis Aplikasi Web." },
  { "en": "Apa Itu Virtualisasi (Virtualization)?", "id": "Membuat Versi Virtual Mesin, Jaringan, Penyimpanan." },
  { "en": "Apa Itu Mesin Virtual (Virtual Machine/VM)?", "id": "Emulasi Sistem Komputer Menjalankan OS Di Dalam OS." },
  { "en": "Apa Itu Hypervisor?", "id": "Perangkat Lunak Yang Membuat Dan Menjalankan Mesin Virtual." },
  { "en": "Apa Itu Tipe 1 Hypervisor (Bare-Metal)?", "id": "Hypervisor Berjalan Langsung Di Atas Hardware Fisik." },
  { "en": "Apa Itu Tipe 2 Hypervisor (Hosted)?", "id": "Hypervisor Berjalan Di Atas Sistem Operasi Lain." },
  { "en": "Apa Itu Komputasi Awan (Cloud Computing)?", "id": "Layanan Komputasi Server, Storage Melalui Internet." },
  { "en": "Apa Itu IaaS (Infrastructure as a Service)?", "id": "Menyewa Infrastruktur Virtual VM, Jaringan Di Cloud." },
  { "en": "Apa Itu PaaS (Platform as a Service)?", "id": "Menyewa Platform Basis Data, Server Web Di Cloud." },
  { "en": "Apa Itu SaaS (Software as a Service)?", "id": "Menyewa Perangkat Lunak Jadi Email, CRM Di Cloud." },
  { "en": "Sebutkan Penyedia Cloud Publik Utama?", "id": "AWS Amazon, Azure Microsoft, GCP Google." },
  { "en": "Apa Itu Awan Privat (Private Cloud)?", "id": "Infrastruktur Cloud Didedikasikan Untuk Satu Organisasi." },
  { "en": "Apa Itu Awan Hibrida (Hybrid Cloud)?", "id": "Gabungan Penggunaan Awan Publik Dan Awan Privat." },
  { "en": "Apa Itu Skalabilitas (Scalability) Cloud?", "id": "Kemampuan Menambah Scale-Out Kapasitas Dengan Mudah." },
  { "en": "Apa Itu Elastisitas (Elasticity) Cloud?", "id": "Kemampuan Menambah/Mengurangi Kapasitas Secara Otomatis." },
  { "en": "Apa Itu Cadangan (Backup) Data?", "id": "Proses Menyalin Data Untuk Pemulihan Bencana." },
  { "en": "Apa Itu Cadangan Penuh (Full Backup)?", "id": "Menyalin Semua Data Setiap Kali Backup." },
  { "en": "Apa Itu Cadangan Inkremental (Incremental Backup)?", "id": "Hanya Menyalin Data Yang Berubah Sejak Backup Terakhir." },
  { "en": "Apa Itu Cadangan Diferensial (Differential Backup)?", "id": "Menyalin Data Yang Berubah Sejak Backup Penuh Terakhir." },
  { "en": "Apa Itu Pemulihan Bencana (Disaster Recovery/DR)?", "id": "Rencana Mengembalikan Sistem IT Setelah Bencana." },
  { "en": "Apa Itu RPO (Recovery Point Objective)?", "id": "Batas Toleransi Kehilangan Data Maksimal Waktu." },
  { "en": "Apa Itu RTO (Recovery Time Objective)?", "id": "Batas Waktu Maksimal Sistem Boleh Mati Offline." },
  { "en": "Apa Itu Ketersediaan Tinggi (High Availability/HA)?", "id": "Desain Sistem Mengurangi Waktu Henti Downtime Minimal." },
  { "en": "Apa Itu Failover?", "id": "Proses Perpindahan Otomatis Ke Sistem Cadangan Standby." },
  { "en": "Apa Itu Sistem Rem (Braking System)?", "id": "Mekanisme Untuk Memperlambat Atau Menghentikan Kendaraan." },
  { "en": "Apa Itu Rem Cakram (Disc Brake)?", "id": "Rem Menggunakan Kaliper Menjepit Piringan Rotor Besi." },
  { "en": "Apa Itu Rem Tromol (Drum Brake)?", "id": "Rem Menggunakan Sepatu Rem Mengembang Menekan Tromol." },
  { "en": "Apa Itu Kaliper (Caliper) Rem?", "id": "Komponen Rem Cakram Rumah Piston Dan Kampas Rem." },
  { "en": "Apa Itu Kampas Rem (Brake Pad)?", "id": "Bahan Gesek Yang Menjepit Piringan Rem Cakram." },
  { "en": "Apa Itu Sepatu Rem (Brake Shoe)?", "id": "Bahan Gesek Yang Menekan Bagian Dalam Rem Tromol." },
  { "en": "Apa Itu Minyak Rem (Brake Fluid)?", "id": "Cairan Hidrolik Meneruskan Tekanan Dari Master Ke Rem." },
  { "en": "Apa Itu Sistem Hidrolik (Hydraulic System)?", "id": "Sistem Menggunakan Fluida Cairan Bertekanan Transmisi Gaya." },
  { "en": "Apa Itu Master Silinder (Master Cylinder) Rem?", "id": "Komponen Mengubah Tekanan Pedal Rem Menjadi Tekanan Hidrolik." },
  { "en": "Apa Itu ABS (Anti-lock Braking System)?", "id": "Sistem Mencegah Roda Terkunci Saat Pengereman Keras." },
  { "en": "Apa Manfaat ABS (Anti-lock Braking System)?", "id": "Memungkinkan Pengemudi Tetap Mengendalikan Arah Saat Rem Mendadak." },
  { "en": "Apa Itu EBD (Electronic Brakeforce Distribution)?", "id": "Distribusi Tenaga Rem Otomatis Antara Roda Depan Belakang." },
  { "en": "Apa Itu Kontrol Traksi (Traction Control System/TCS)?", "id": "Sistem Mencegah Roda Selip Kehilangan Traksi Saat Akselerasi." },
  { "en": "Apa Itu Kontrol Stabilitas (Electronic Stability Control/ESC)?", "id": "Sistem Otomatis Membantu Menjaga Mobil Tetap Di Jalurnya." },
  { "en": "Apa Itu Suspensi (Suspension) Mobil?", "id": "Sistem Menghubungkan Roda Ke Bodi Menyerap Guncangan." },
  { "en": "Apa Fungsi Pegas (Spring) Suspensi?", "id": "Menopang Berat Kendaraan Dan Menyerap Guncangan Awal." },
  { "en": "Apa Fungsi Peredam Kejut (Shock Absorber/Damper)?", "id": "Meredam Osilasi Pantulan Pegas Agar Mobil Stabil." },
  { "en": "Apa Itu Suspensi MacPherson Strut?", "id": "Tipe Suspensi Depan Umum Menggabungkan Pegas Dan Peredam." },
  { "en": "Apa Itu Suspensi Double Wishbone?", "id": "Tipe Suspensi Menggunakan Dua Lengan Kontrol (A-Arm)." },
  { "en": "Apa Itu Bilah Penstabil (Stabilizer Bar/Sway Bar)?", "id": "Batang Besi Mengurangi Body Roll Miring Saat Berbelok." },
  { "en": "Apa Itu Rangka (Frame) Mobil?", "id": "Struktur Rangka Utama Tempat Mesin Dan Bodi Dipasang." },
  { "en": "Apa Itu Rangka Ladder (Ladder Frame)?", "id": "Tipe Rangka Tangga Lurus Kuat Untuk Truk SUV." },
  { "en": "Apa Itu Rangka Monokok (Monocoque/Unibody)?", "id": "Struktur Bodi Dan Rangka Menyatu Menjadi Satu." },
  { "en": "Apa Itu Aerodinamika (Aerodynamics)?", "id": "Studi Gerakan Udara Dan Interaksinya Dengan Benda Padat." },
  { "en": "Apa Itu Gaya Angkat (Lift)?", "id": "Gaya Aerodinamika Vertikal Ke Atas (Sayap Pesawat)." },
  { "en": "Apa Itu Gaya Hambat (Drag)?", "id": "Gaya Aerodinamika Menghambat Gerakan Benda (Hambatan Udara)." },
  { "en": "Apa Itu Koefisien Hambatan (Drag Coefficient/Cd)?", "id": "Ukuran Seberapa Aerodinamis Bentuk Suatu Benda." },
  { "en": "Apa Itu Gaya Tekan Bawah (Downforce)?", "id": "Gaya Aerodinamika Menekan Mobil Ke Bawah (Mobil Balap)." },
  { "en": "Apa Itu Spoiler (Spoiler)?", "id": "Alat Aerodinamika Mengganggu Aliran Udara Mengurangi Angkat." },
  { "en": "Apa Itu Sayap (Wing) Mobil?", "id": "Alat Aerodinamika Menciptakan Gaya Tekan Bawah Downforce." },
  { "en": "Apa Itu ECU (Engine Control Unit)?", "id": "Komputer Otak Mengatur Fungsi Mesin (Injeksi, Pengapian)." },
  { "en": "Apa Itu OBD-II (On-Board Diagnostics II)?", "id": "Port Standar Diagnostik Membaca Kode Kesalahan ECU." },
  { "en": "Apa Itu Mode Limp (Limp Mode)?", "id": "Mode Darurat ECU Membatasi Performa Mesin Saat Rusak." },
  { "en": "Apa Itu Sensor MAF (Mass Airflow Sensor)?", "id": "Sensor Mengukur Massa Udara Yang Masuk Ke Mesin." },
  { "en": "Apa Itu Sensor MAP (Manifold Absolute Pressure)?", "id": "Sensor Mengukur Tekanan Udara Di Dalam Intake Manifold." },
  { "en": "Apa Itu Sensor Oksigen (Oxygen Sensor/O2)?", "id": "Sensor Mengukur Kadar Oksigen Di Gas Buang." },
  { "en": "Apa Itu Sensor Posisi Engkol (Crankshaft Sensor)?", "id": "Sensor Mengukur Posisi Dan Kecepatan Putaran Poros Engkol." },
  { "en": "Apa Itu Sensor Posisi Noken As (Camshaft Sensor)?", "id": "Sensor Mengukur Posisi Noken As (Timing Katup)." },
  { "en": "Apa Itu Sensor Suhu Pendingin (Coolant Temp Sensor)?", "id": "Sensor Mengukur Suhu Cairan Pendingin Mesin." },
  { "en": "Apa Itu Sensor Ketukan (Knock Sensor)?", "id": "Sensor Mendengarkan Getaran Ketukan Detonasi Mesin." },
  { "en": "Apa Itu Aktuator (Actuator)?", "id": "Komponen Bergerak Mengubah Sinyal Listrik Menjadi Gerakan." },
  { "en": "Apa Itu Aktuator Idle (Idle Air Control Valve/IACV)?", "id": "Aktuator Mengatur Udara Masuk Saat Mesin Stasioner." },
  { "en": "Apa Itu Throttle Body (Badan Gas)?", "id": "Katup Mengatur Jumlah Udara Masuk Ke Mesin." },
  { "en": "Apa Itu Drive-by-Wire (Electronic Throttle)?", "id": "Kontrol Gas Elektronik Tanpa Kabel (Menggunakan Motor)." },
  { "en": "Apa Itu EGR (Exhaust Gas Recirculation)?", "id": "Sistem Mengembalikan Gas Buang Ke Mesin Turunkan Emisi NOx." },
  { "en": "Apa Itu Konverter Katalitik (Catalytic Converter)?", "id": "Komponen Knalpot Mengubah Emisi Berbahaya Menjadi Aman." },
  { "en": "Apa Itu Kendaraan Hibrida (Hybrid Vehicle)?", "id": "Kendaraan Menggunakan Mesin Bensin Dan Motor Listrik." },
  { "en": "Apa Itu Hibrida Paralel (Parallel Hybrid)?", "id": "Mesin Bensin Dan Motor Listrik Dapat Menggerakkan Roda." },
  { "en": "Apa Itu Hibrida Seri (Series Hybrid)?", "id": "Motor Listrik Menggerakkan Roda, Mesin Bensin Generator." },
  { "en": "Apa Itu Kendaraan Listrik (Electric Vehicle/EV)?", "id": "Kendaraan Murni Menggunakan Motor Listrik Dan Baterai." },
  { "en": "Apa Itu BEV (Battery Electric Vehicle)?", "id": "Kendaraan Listrik Baterai Murni (EV Penuh)." },
  { "en": "Apa Itu PHEV (Plug-in Hybrid Electric Vehicle)?", "id": "Hibrida Baterai Dapat Diisi Ulang Dari Listrik Eksternal." },
  { "en": "Apa Itu FCEV (Fuel Cell Electric Vehicle)?", "id": "Kendaraan Listrik Menggunakan Sel Bahan Bakar Hidrogen." },
  { "en": "Apa Itu Pengereman Regeneratif (Regenerative Braking)?", "id": "Sistem Mengubah Energi Pengereman Menjadi Listrik Baterai." },
  { "en": "Apa Itu Baterai Lithium-Ion (Li-Ion)?", "id": "Tipe Baterai Isi Ulang Paling Umum Untuk EV." },
  { "en": "Apa Itu BMS (Battery Management System)?", "id": "Sistem Elektronik Mengelola Dan Melindungi Baterai EV." },
  { "en": "Apa Itu Pengisian Daya AC (AC Charging) EV?", "id": "Pengisian Lambat Menggunakan On-Board Charger Mobil." },
  { "en": "Apa Itu Pengisian Daya DC (DC Charging) EV?", "id": "Pengisian Cepat Langsung Ke Baterai (Fast Charging)." },
  { "en": "Apa Itu Stasiun Pengisian (Charging Station) EV?", "id": "Infrastruktur Tempat Mengisi Ulang Baterai EV." },
  { "en": "Apa Itu Kecemasan Jangkauan (Range Anxiety) EV?", "id": "Kekhawatiran Pengemudi Kehabisan Baterai EV Di Jalan." },
  { "en": "Apa Itu Termodinamika (Thermodynamics)?", "id": "Cabang Fisika Studi Panas, Kerja, Energi." },
  { "en": "Apa Itu Hukum Pertama Termodinamika?", "id": "Hukum Kekekalan Energi (Energi Tidak Dapat Diciptakan)." },
  { "en": "Apa Itu Hukum Kedua Termodinamika?", "id": "Entropi Total Alam Semesta Selalu Meningkat." },
  { "en": "Apa Itu Entropi (Entropy)?", "id": "Ukuran Ketidakteraturan Atau Keacakan Dalam Sistem." },
  { "en": "Apa Itu Hukum Ketiga Termodinamika?", "id": "Entropi Kristal Sempurna Adalah Nol Pada Nol Absolut." },
  { "en": "Apa Itu Nol Absolut (Absolute Zero)?", "id": "Suhu Terendah Yang Mungkin (0 Kelvin)." },
  { "en": "Apa Itu Konduksi (Conduction)?", "id": "Perpindahan Panas Melalui Kontak Langsung Benda Padat." },
  { "en": "Apa Itu Konveksi (Convection)?", "id": "Perpindahan Panas Melalui Gerakan Fluida (Cair Atau Gas)." },
  { "en": "Apa Itu Radiasi (Radiation)?", "id": "Perpindahan Panas Melalui Gelombang Elektromagnetik (Inframerah)." },
  { "en": "Apa Itu Penukar Panas (Heat Exchanger)?", "id": "Perangkat Mentransfer Panas Antara Dua Fluida." },
  
  { "en": "Apa Itu Titik Didih (Boiling Point)?", "id": "Suhu Dimana Cairan Berubah Menjadi Gas." },
  { "en": "Apa Itu Titik Beku (Freezing Point)?", "id": "Suhu Dimana Cairan Berubah Menjadi Padat." },
  { "en": "Apa Itu Panas Laten (Latent Heat)?", "id": "Energi Panas Diserap Atau Dilepas Saat Perubahan Fasa." },
  { "en": "Apa Itu Panas Spesifik (Specific Heat)?", "id": "Jumlah Panas Menaikkan Suhu Satu Satuan Massa Benda." },
  { "en": "Apa Itu Mekanika Fluida (Fluid Mechanics)?", "id": "Studi Perilaku Fluida Cair Dan Gas." },
  { "en": "Apa Itu Viskositas (Viscosity)?", "id": "Ukuran Kekentalan Atau Hambatan Alir Fluida." },
  { "en": "Apa Itu Kepadatan (Density)?", "id": "Massa Per Satuan Volume Suatu Zat." },
  { "en": "Apa Itu Tekanan (Pressure)?", "id": "Gaya Per Satuan Luas Yang Diterapkan Fluida." },
  { "en": "Apa Itu Prinsip Archimedes (Archimedes' Principle)?", "id": "Gaya Apung Benda Sama Dengan Berat Fluida Dipindahkan." },
  { "en": "Apa Itu Prinsip Bernoulli (Bernoulli's Principle)?", "id": "Fluida Cepat Tekanan Rendah, Fluida Lambat Tekanan Tinggi." },
  { "en": "Apa Itu Aliran Laminar (Laminar Flow)?", "id": "Aliran Fluida Halus Teratur Lapis Demi Lapis." },
  { "en": "Apa Itu Aliran Turbulen (Turbulent Flow)?", "id": "Aliran Fluida Kacau Berputar Tidak Teratur." },
  { "en": "Apa Itu Bilangan Reynolds (Reynolds Number)?", "id": "Angka Memprediksi Aliran Laminar Atau Turbulen." },
  { "en": "Apa Itu Kavitasi (Cavitation)?", "id": "Pembentukan Gelembung Uap Dalam Cairan Akibat Tekanan Rendah." },
  { "en": "Apa Itu Pompa (Pump)?", "id": "Mesin Menambah Energi Tekanan Pada Fluida Cairan." },
  { "en": "Apa Itu Pompa Sentrifugal (Centrifugal Pump)?", "id": "Pompa Menggunakan Impeller Berputar Memindahkan Cairan." },
  { "en": "Apa Itu Pompa Perpindahan Positif (Positive Displacement)?", "id": "Pompa Memindahkan Volume Tetap Cairan Setiap Siklus." },
  { "en": "Apa Itu Turbin (Turbine)?", "id": "Mesin Mengambil Energi Dari Aliran Fluida Gerak Putar." },
  { "en": "Apa Itu Turbin Uap (Steam Turbine)?", "id": "Turbin Digerakkan Oleh Energi Ekspansi Uap Bertekanan." },
  { "en": "Apa Itu Turbin Air (Hydro Turbine)?", "id": "Turbin Digerakkan Oleh Energi Potensial Aliran Air." },
  { "en": "Apa Itu Kompresor (Compressor)?", "id": "Mesin Menambah Energi Tekanan Pada Fluida Gas." },
  { "en": "Apa Itu Kompresor Aksial (Axial Compressor)?", "id": "Kompresor Aliran Gas Sejajar Sumbu Poros." },
  { "en": "Apa Itu Kompresor Sentrifugal (Centrifugal Compressor)?", "id": "Kompresor Aliran Gas Tegak Lurus Sumbu Poros." },
  { "en": "Apa Itu Akustik (Acoustics)?", "id": "Ilmu Fisika Yang Mempelajari Suara." },
  { "en": "Apa Itu Frekuensi (Frequency) Suara?", "id": "Ukuran Nada Suara Tinggi Rendah Diukur Hertz." },
  { "en": "Apa Itu Amplitudo (Amplitude) Suara?", "id": "Ukuran Keras Lemah Suara Volume Diukur Desibel." },
  { "en": "Apa Itu Desibel (Decibel/dB)?", "id": "Satuan Logaritmik Mengukur Intensitas Suara." },
  { "en": "Apa Itu Gema (Echo)?", "id": "Pantulan Suara Yang Terdengar Jelas Setelah Suara Asli." },
  { "en": "Apa Itu Gaung (Reverberation)?", "id": "Kumpulan Pantulan Suara Membuat Suara Bertahan Lama." },
  { "en": "Apa Itu Peredam Suara (Soundproofing)?", "id": "Mencegah Transmisi Suara Antar Ruangan (Blokir)." },
  { "en": "Apa Itu Penyerapan Suara (Acoustic Treatment)?", "id": "Mengontrol Pantulan Suara Gaung Di Dalam Ruangan (Serap)." },
  { "en": "Apa Itu Ultrasonik (Ultrasound)?", "id": "Suara Frekuensi Di Atas Pendengaran Manusia." },
  { "en": "Apa Itu Infrasonik (Infrasound)?", "id": "Suara Frekuensi Di Bawah Pendengaran Manusia." },
  { "en": "Apa Itu Logam (Metal)?", "id": "Material Buram Mengkilap Konduktor Listrik Panas." },
  { "en": "Apa Itu Non-Logam (Non-Metal)?", "id": "Material Isolator Rapuh Tidak Mengkilap." },
  { "en": "Apa Itu Metaloid (Metalloid)?", "id": "Material Sifat Antara Logam Dan Non-Logam Semikonduktor." },
  { "en": "Apa Itu Logam Paduan (Alloy)?", "id": "Campuran Dua Logam Atau Lebih." },
  { "en": "Apa Itu Baja (Steel)?", "id": "Logam Paduan Besi Dan Karbon." },
  { "en": "Apa Itu Baja Tahan Karat (Stainless Steel)?", "id": "Baja Paduan Besi Kromium Tahan Karat." },
  { "en": "Apa Itu Kuningan (Brass)?", "id": "Logam Paduan Tembaga Dan Seng." },
  { "en": "Apa Itu Perunggu (Bronze)?", "id": "Logam Paduan Tembaga Dan Timah." },
  { "en": "Apa Itu Polimer (Polymer)?", "id": "Molekul Rantai Panjang Terdiri Dari Unit Berulang Monomer." },
  { "en": "Apa Itu Plastik (Plastic)?", "id": "Material Polimer Sintetis Yang Dapat Dibentuk." },
  { "en": "Apa Itu Termoplastik (Thermoplastic)?", "id": "Plastik Dapat Dilelehkan Dan Dibentuk Berulang Kali." },
  { "en": "Apa Itu Termoset (Thermoset)?", "id": "Plastik Mengeras Permanen Setelah Dipanaskan Sekali." },
  { "en": "Apa Itu Elastomer (Elastomer)?", "id": "Polimer Elastis Yang Dapat Meregang Dan Kembali Karet." },
  { "en": "Apa Itu Keramik (Ceramic)?", "id": "Material Padat Anorganik Non-Logam Keras Rapuh Isolator." },
  { "en": "Apa Itu Komposit (Composite)?", "id": "Material Gabungan Dua Bahan Berbeda Sifat Unggul." },
  { "en": "Apa Itu Serat Karbon (Carbon Fiber)?", "id": "Material Komposit Sangat Kuat Dan Sangat Ringan." },
  { "en": "Apa Itu Serat Kaca (Fiberglass)?", "id": "Material Komposit Serat Kaca Dalam Matriks Polimer." },
  { "en": "Apa Itu Kekuatan Tarik (Tensile Strength)?", "id": "Ketahanan Material Maksimal Terhadap Tarikan Hingga Putus." },
  { "en": "Apa Itu Kekuatan Tekan (Compressive Strength)?", "id": "Ketahanan Material Maksimal Terhadap Tekanan." },
  { "en": "Apa Itu Kekerasan (Hardness) Material?", "id": "Ketahanan Material Terhadap Goresan Atau Lekukan Permukaan." },
  { "en": "Apa Itu Keuletan (Ductility) Material?", "id": "Kemampuan Material Diregangkan Menjadi Kawat Tanpa Patah." },
  { "en": "Apa Itu Kelenturan (Malleability) Material?", "id": "Kemampuan Material Ditempa Menjadi Lembaran Tipis Tanpa Patah." },
  { "en": "Apa Itu Keliatan (Toughness) Material?", "id": "Kemampuan Material Menyerap Energi Benturan Sebelum Patah." },
  { "en": "Apa Itu Kerapuhan (Brittleness) Material?", "id": "Sifat Material Mudah Patah Tanpa Deformasi Plastis." },
  { "en": "Apa Itu Deformasi Elastis (Elastic Deformation)?", "id": "Perubahan Bentuk Kembali Ke Semula Saat Beban Dilepas." },
  { "en": "Apa Itu Deformasi Plastis (Plastic Deformation)?", "id": "Perubahan Bentuk Permanen Tidak Kembali Saat Beban Dilepas." },
  { "en": "Apa Itu Batas Elastis (Elastic Limit)?", "id": "Batas Tegangan Maksimal Untuk Deformasi Elastis." },
  { "en": "Apa Itu Kelelahan (Fatigue) Material?", "id": "Kegagalan Material Akibat Beban Berulang Siklus." },
  { "en": "Apa Itu Mulur (Creep) Material?", "id": "Deformasi Perlahan Akibat Tegangan Konstan Suhu Tinggi." },
  { "en": "Apa Itu Titik Leleh (Melting Point)?", "id": "Suhu Dimana Benda Padat Berubah Menjadi Cair." },
  { "en": "Apa Itu Korosi (Corrosion)?", "id": "Kerusakan Degradasi Material Akibat Reaksi Kimia Lingkungan." },
  { "en": "Apa Itu Karat (Rust)?", "id": "Istilah Umum Korosi Oksidasi Pada Besi Dan Baja." },
  { "en": "Apa Itu Pelapisan Galvanis (Galvanizing)?", "id": "Melapisi Besi Atau Baja Dengan Seng (Zinc) Mencegah Karat." },
  { "en": "Apa Itu Proteksi Katodik (Cathodic Protection)?", "id": "Metode Melindungi Logam Menjadikannya Katoda Sel Elektrokimia." },
  { "en": "Apa Itu Anoda Korban (Sacrificial Anode)?", "id": "Logam Lebih Reaktif Seng Dikorbankan Untuk Melindungi Logam Lain." },
  { "en": "Apa Itu Konduktivitas Listrik (Electrical Conductivity)?", "id": "Kemampuan Material Menghantarkan Arus Listrik." },
  { "en": "Apa Itu Konduktivitas Termal (Thermal Conductivity)?", "id": "Kemampuan Material Menghantarkan Panas." },
  { "en": "Apa Itu Resistivitas (Resistivity)?", "id": "Ukuran Hambatan Intrinsik Material Terhadap Arus Listrik." },
  { "en": "Apa Itu Koefisien Muai Termal (Thermal Expansion)?", "id": "Ukuran Seberapa Banyak Material Memuai Saat Dipanaskan." },
  { "en": "Apa Itu Semikonduktor (Semiconductor)?", "id": "Material Konduktivitas Antara Konduktor Dan Isolator." },
  { "en": "Apa Itu Silikon (Silicon)?", "id": "Elemen Metaloid Bahan Dasar Utama Semikonduktor." },
  { "en": "Apa Itu Doping (Doping) Semikonduktor?", "id": "Proses Menambah Ketidakmurnian (Impurity) Ke Semikonduktor." },
  { "en": "Apa Itu Semikonduktor Tipe-N (N-Type)?", "id": "Doping Kelebihan Elektron (Pembawa Muatan Negatif)." },
  { "en": "Apa Itu Semikonduktor Tipe-P (P-Type)?", "id": "Doping Kekurangan Elektron Menciptakan Lubang (Hole Positif)." },
  { "en": "Apa Itu Lubang (Hole) Semikonduktor?", "id": "Kekosongan Elektron Bertindak Sebagai Pembawa Muatan Positif." },
  { "en": "Apa Itu Sambungan P-N (P-N Junction)?", "id": "Batas Pertemuan Antara Semikonduktor Tipe P Dan Tipe N." },
  { "en": "Apa Itu Dioda (Diode)?", "id": "Komponen Sambungan P-N Hanya Mengalirkan Arus Satu Arah." },
  { "en": "Apa Itu Transistor (Transistor)?", "id": "Komponen Semikonduktor Penguat Atau Saklar Listrik." },
  { "en": "Apa Itu Sirkuit Terpadu (Integrated Circuit/IC)?", "id": "Kumpulan Komponen Elektronik Dibuat Dalam Satu Chip Silikon." },
  { "en": "Apa Itu Biomaterial (Biomaterial)?", "id": "Material Buatan Dirancang Berinteraksi Dengan Sistem Biologis." },
  { "en": "Apa Itu Nanoteknologi (Nanotechnology)?", "id": "Teknologi Rekayasa Material Pada Skala Nano (Atomik)." },
  { "en": "Apa Itu Nanomaterial (Nanomaterial)?", "id": "Material Setidaknya Satu Dimensi Berukuran Nanometer." },
  { "en": "Apa Itu Grafena (Graphene)?", "id": "Lapisan Tunggal Atom Karbon (Sarang Lebah) Kuat Tipis." },
  { "en": "Apa Itu Sel Punca (Stem Cell)?", "id": "Sel Induk Belum Terdiferensiasi Dapat Berubah Jadi Sel Lain." },
  { "en": "Apa Itu DNA (Deoxyribonucleic Acid)?", "id": "Molekul Heliks Ganda Membawa Instruksi Genetik." },
  { "en": "Apa Itu Gen (Gene)?", "id": "Segmen DNA Yang Mengkode Protein Tertentu." },
  { "en": "Apa Itu Kromosom (Chromosome)?", "id": "Struktur DNA Yang Terorganisir Di Dalam Inti Sel." },
  { "en": "Apa Itu Genom (Genome)?", "id": "Keseluruhan Set Instruksi Genetik DNA Suatu Organisme." },
  { "en": "Apa Itu Mutasi (Mutation)?", "id": "Perubahan Permanen Pada Urutan DNA." },
  { "en": "Apa Itu RNA (Ribonucleic Acid)?", "id": "Molekul Rantai Tunggal Berperan Dalam Sintesis Protein." },
  { "en": "Apa Itu Mitokondria (Mitochondria)?", "id": "Organel Sel Pembangkit Energi (Pabrik Tenaga Sel)." },
  { "en": "Apa Itu Kloroplas (Chloroplast)?", "id": "Organel Sel Tumbuhan Tempat Terjadinya Fotosintesis." },
  { "en": "Apa Itu Fotosintesis (Photosynthesis)?", "id": "Proses Tumbuhan Mengubah Cahaya Matahari Menjadi Energi Kimia." },
  { "en": "Apa Itu Respirasi Seluler (Cellular Respiration)?", "id": "Proses Sel Memecah Glukosa Menjadi Energi ATP." },
  { "en": "Apa Itu ATP (Adenosine Triphosphate)?", "id": "Molekul Pembawa Energi Utama Dalam Sel." },
  { "en": "Apa Itu Metabolisme (Metabolism)?", "id": "Semua Reaksi Kimia Yang Terjadi Dalam Makhluk Hidup." },
  { "en": "Apa Itu Homeostasis (Homeostasis)?", "id": "Kemampuan Menjaga Keseimbangan Kondisi Internal Tubuh." },
  { "en": "Apa Itu Evolusi (Evolution)?", "id": "Perubahan Sifat Terwariskan Populasi Seiring Waktu." },
  { "en": "Apa Itu Seleksi Alam (Natural Selection)?", "id": "Proses Organisme Adaptif Bertahan Hidup Berkembang Biak." },
  { "en": "Apa Itu Adaptasi (Adaptation)?", "id": "Ciri Atau Sifat Yang Membantu Organisme Bertahan Hidup." },
  { "en": "Apa Itu Spesies (Species)?", "id": "Kelompok Organisme Dapat Saling Kawin Menghasilkan Keturunan Subur." },
  { "en": "Apa Itu Ekosistem (Ecosystem)?", "id": "Sistem Komunitas Makhluk Hidup Dan Lingkungan Abiotiknya." },
  { "en": "Apa Itu Komunitas (Community)?", "id": "Kumpulan Berbagai Populasi Spesies Di Suatu Area." },
  { "en": "Apa Itu Populasi (Population)?", "id": "Sekelompok Individu Dari Spesies Yang Sama Di Area Sama." },
  { "en": "Apa Itu Faktor Abiotik (Abiotic Factor)?", "id": "Komponen Lingkungan Tak Hidup (Air, Udara, Suhu)." },
  { "en": "Apa Itu Faktor Biotik (Biotic Factor)?", "id": "Komponen Lingkungan Hidup (Tumbuhan, Hewan, Bakteri)." },
  { "en": "Apa Itu Rantai Makanan (Food Chain)?", "id": "Urutan Transfer Energi Makanan Dari Produsen Ke Konsumen." },
  { "en": "Apa Itu Jaring-Jaring Makanan (Food Web)?", "id": "Gabungan Rantai Makanan Yang Saling Berhubungan." },
  { "en": "Apa Itu Produsen (Producer) Ekosistem?", "id": "Organisme Membuat Makanan Sendiri (Tumbuhan, Alga)." },
  { "en": "Apa Itu Konsumen (Consumer) Ekosistem?", "id": "Organisme Mendapat Energi Memakan Organisme Lain." },
  { "en": "Apa Itu Dekomposer (Decomposer/Pengurai)?", "id": "Organisme Mengurai Sisa Makhluk Mati (Bakteri, Jamur)." },
  { "en": "Apa Itu Herbivora (Herbivore)?", "id": "Hewan Yang Hanya Memakan Tumbuhan." },
  { "en": "Apa Itu Karnivora (Carnivore)?", "id": "Hewan Yang Hanya Memakan Daging Hewan Lain." },
  { "en": "Apa Itu Omnivora (Omnivore)?", "id": "Hewan Yang Memakan Tumbuhan Dan Daging." },
  { "en": "Apa Itu Simbiosis (Symbiosis)?", "id": "Hubungan Dekat Jangka Panjang Antara Dua Spesies Berbeda." },
  { "en": "Apa Itu Mutualisme (Mutualism)?", "id": "Simbiosis Keduanya Saling Mendapat Keuntungan." },
  { "en": "Apa Itu Komensalisme (Commensalism)?", "id": "Simbiosis Satu Untung, Satunya Tidak Terpengaruh." },
  { "en": "Apa Itu Parasitisme (Parasitism)?", "id": "Simbiosis Satu Untung (Parasit), Satunya Rugi (Inang)." },
  { "en": "Apa Itu Atmosfer (Atmosphere)?", "id": "Lapisan Gas Yang Menyelubungi Planet Bumi." },
  { "en": "Apa Itu Troposfer (Troposphere)?", "id": "Lapisan Atmosfer Paling Bawah Tempat Cuaca Terjadi." },
  { "en": "Apa Itu Stratosfer (Stratosphere)?", "id": "Lapisan Atmosfer Di Atas Troposfer (Lapisan Ozon)." },
  { "en": "Apa Itu Lapisan Ozon (Ozone Layer)?", "id": "Lapisan Gas O3 Di Stratosfer Menyerap Radiasi UV." },
  { "en": "Apa Itu Efek Rumah Kaca (Greenhouse Effect)?", "id": "Proses Pemanasan Bumi Gas Menjebak Radiasi Panas." },
  { "en": "Apa Itu Pemanasan Global (Global Warming)?", "id": "Peningkatan Suhu Rata-Rata Permukaan Bumi Jangka Panjang." },
  { "en": "Apa Itu Perubahan Iklim (Climate Change)?", "id": "Perubahan Jangka Panjang Pola Cuaca Global." },
  { "en": "Apa Itu Reluktansi (Reluctance)?", "id": "Ukuran Hambatan Material Terhadap Fluks Magnetik." },
  { "en": "Apa Itu Permeabilitas (Permeability)?", "id": "Ukuran Kemampuan Material Mendukung Medan Magnet." },
  { "en": "Apa Hubungan Reluktansi Dan Permeabilitas?", "id": "Reluktansi Berbanding Terbalik Dengan Permeabilitas." },
  { "en": "Apa Itu Rangkaian Magnetik (Magnetic Circuit)?", "id": "Jalur Tertutup Tempat Mengalirnya Fluks Magnetik." },
  { "en": "Apa Itu GGM (Gaya Gerak Magnet) (MMF)?", "id": "Penyebab Timbulnya Fluks Magnet (Analog Tegangan V)." },
  { "en": "Apa Kepanjangan MMF (Magnetomotive Force)?", "id": "Gaya Gerak Magnet." },
  { "en": "Apa Rumus GGM (Gaya Gerak Magnet)?", "id": "Jumlah Lilitan (N) Dikali Arus (I) (N x I)." },
  { "en": "Apa Satuan GGM (Gaya Gerak Magnet)?", "id": "Amper-Lilit (Ampere-Turns)." },
  { "en": "Apa Itu Hukum Ohm (Ohm's Law) Rangkaian Magnetik?", "id": "Fluks Sama Dengan GGM Dibagi Reluktansi." },
  { "en": "Apa Itu Celah Udara (Air Gap)?", "id": "Celah (Spasi) Udara Disengaja Dalam Inti Magnetik." },
  { "en": "Mengapa Celah Udara (Air Gap) Dibutuhkan?", "id": "Mencegah Saturasi Inti Dan Menyimpan Energi (Induktor)." },
  { "en": "Apa Itu Saturasi (Saturation) Inti?", "id": "Kondisi Inti Tidak Dapat Menyimpan Fluks Magnetik Lagi." },
  { "en": "Apa Itu Kurva B-H (B-H Curve)?", "id": "Grafik Hubungan Kerapatan Fluks (B) Dan Kuat Medan (H)." },
  { "en": "Apa Itu Histeresis (Hysteresis) Magnetik?", "id": "Ketinggalan (Lag) Fluks Saat Kuat Medan Dibalikkan." },
  { "en": "Apa Itu Rugi-Rugi Histeresis (Hysteresis Loss)?", "id": "Energi Hilang (Panas) Akibat Siklus Histeresis." },
  { "en": "Apa Itu Arus Eddy (Eddy Current)?", "id": "Arus Berputar (Sirkuler) Yang Diinduksi Dalam Inti Konduktif." },
  { "en": "Apa Itu Rugi-Rugi Arus Eddy (Eddy Current Loss)?", "id": "Energi Hilang (Panas) Akibat Arus Eddy." },
  { "en": "Bagaimana Mengurangi Rugi-Rugi Arus Eddy?", "id": "Menggunakan Inti Besi Berlaminasi (Laminated Core)." },
  { "en": "Apa Itu Inti Laminasi (Laminated Core)?", "id": "Inti Besi Terdiri Dari Lapisan Tipis Terisolasi." },
  { "en": "Apa Itu Inti Ferit (Ferrite Core)?", "id": "Inti Magnetik Keramik Resistivitas Tinggi Frekuensi Tinggi." },
  { "en": "Apa Itu Material Magnet Lunak (Soft Magnetic)?", "id": "Material Mudah Dimagnetkan Dan Dilepaskan (Permeabilitas Tinggi)." },
  { "en": "Apa Itu Material Magnet Keras (Hard Magnetic)?", "id": "Material Sulit Dimagnetkan (Koersivitas Tinggi) Magnet Permanen." },
  { "en": "Apa Itu Koersivitas (Coercivity)?", "id": "Kekuatan Medan (H) Membalikkan Magnetisasi Menjadi Nol." },
  { "en": "Apa Itu Remanensi (Remanence)?", "id": "Sisa Kepadatan Fluks (B) Setelah Kuat Medan (H) Nol." },
  { "en": "Apa Itu Magnet Permanen (Permanent Magnet)?", "id": "Material Magnet Keras (Mempertahankan Medan Magnet Kuat)." },
  { "en": "Apa Itu Neodymium (Neodymium) Magnet?", "id": "Magnet Permanen (Bahan Langka) Paling Kuat Saat Ini." },
  { "en": "Apa Itu Efek Kulit (Skin Effect)?", "id": "Arus AC Frekuensi Tinggi Cenderung Mengalir Di Permukaan." },
  { "en": "Apa Itu Kawat Litz (Litz Wire)?", "id": "Kabel (Serat Halus Terisolasi) Mengurangi Efek Kulit." },
  { "en": "Apa Itu Efek Proksimitas (Proximity Effect)?", "id": "Arus (Konduktor Berdekatan) Saling Mempengaruhi Distribusinya." },
  { "en": "Apa Itu Motor DC (Direct Current)?", "id": "Motor Listrik Yang Ditenagai Oleh Arus Searah." },
  { "en": "Apa Itu Motor DC Sikat (Brushed DC)?", "id": "Motor DC Menggunakan Sikat Karbon Dan Komutator." },
  { "en": "Apa Itu Komutator (Commutator)?", "id": "Saklar (Mekanis Berputar) Membalikkan Arah Arus Rotor." },
  { "en": "Apa Itu Sikat (Brush) Motor?", "id": "Kontak (Karbon) Menyalurkan Listrik Ke Komutator." },
  { "en": "Apa Itu Armatur (Armature) Motor DC?", "id": "Komponen (Rotor) Tempat Lilitan Yang Berputar." },
  { "en": "Apa Itu Medan (Field) Motor DC?", "id": "Medan Magnet (Stator) Yang Diam (Magnet Permanen/Lilitan)." },
  { "en": "Apa Itu Motor DC Shunt (Shunt Wound)?", "id": "Lilitan Medan Diparalel Dengan Lilitan Armatur." },
  { "en": "Apa Itu Motor DC Seri (Series Wound)?", "id": "Lilitan Medan Diseri Dengan Lilitan Armatur." },
  { "en": "Apa Sifat Motor DC Seri?", "id": "Torsi Awal Sangat Tinggi, Kecepatan Bervariasi (Beban)." },
  { "en": "Apa Sifat Motor DC Shunt?", "id": "Kecepatan Relatif Konstan, Torsi Awal Sedang." },
  { "en": "Apa Itu Motor DC Kompon (Compound)?", "id": "Gabungan (Lilitan Medan) Seri Dan Shunt." },
  { "en": "Apa Itu GGL Balik (Back EMF) Motor?", "id": "Tegangan (Induksi) Dihasilkan Armatur (Melawan Sumber)." },
  { "en": "Apa Fungsi GGL Balik (Back EMF)?", "id": "Mengatur (Membatasi) Arus Armatur Secara Alami." },
  { "en": "Apa Itu Motor DC Tanpa Sikat (BLDC)?", "id": "Motor DC (Komutasi Elektronik) Tanpa Sikat Mekanis." },
  { "en": "Apa Kepanjangan BLDC (Brushless DC Motor)?", "id": "Motor DC Tanpa Sikat." },
  { "en": "Apa Itu Komutasi Elektronik (Electronic Commutation)?", "id": "Menggunakan (Sensor Hall, Kontroler) Menggantikan Sikat." },
  { "en": "Apa Keunggulan Motor BLDC?", "id": "Efisien Tinggi, Awet, Perawatan Rendah, Tidak Berisik." },
  { "en": "Apa Itu Motor Stepper (Stepper Motor)?", "id": "Motor (Bergerak) Langkah Demi Langkah (Sudut Diskrit)." },
  { "en": "Apa Itu Motor Stepper Hibrida (Hybrid)?", "id": "Tipe (Stepper) Paling Umum (Gabungan VR Dan PM)." },
  { "en": "Apa Itu Mode Langkah Penuh (Full Step)?", "id": "Mode (Stepper) Mengaktifkan Dua Fasa Sekaligus." },
  { "en": "Apa Itu Mode Setengah Langkah (Half Step)?", "id": "Mode (Stepper) Mengaktifkan (Satu Dan Dua Fasa) Bergantian." },
  { "en": "Apa Itu Langkah Mikro (Microstepping)?", "id": "Mode (Stepper) Arus Fasa Bervariasi (Gerakan Halus)." },
  { "en": "Apa Itu Motor Servo (Servo Motor)?", "id": "Sistem (Motor Loop Tertutup) Kontrol Posisi Akurat." },
  { "en": "Apa Itu Umpan Balik (Feedback) Servo?", "id": "Sensor (Encoder/Potensiometer) Membaca Posisi Aktual." },
  { "en": "Apa Itu Driver Servo (Servo Drive)?", "id": "Kontroler (Elektronik) Menerima Perintah, Menggerakkan Motor Servo." },
  { "en": "Apa Itu Penyetelan (Tuning) Servo?", "id": "Mengatur (Gain Kontroler PID) Agar Respon Cepat Stabil." },
  { "en": "Apa Itu Motor Induksi (Induction Motor)?", "id": "Motor AC (Asinkron) Paling Umum Di Industri." },
  { "en": "Apa Itu Kecepatan Sinkron (Synchronous Speed)?", "id": "Kecepatan Putaran Medan Magnet Stator." },
  { "en": "Apa Itu Slip (Slip) Motor Induksi?", "id": "Perbedaan (Persentase) Antara Kecepatan Sinkron Dan Rotor." },
  { "en": "Apa Itu Rotor Sangkar Tupai (Squirrel Cage)?", "id": "Tipe (Rotor) Paling Umum (Batang Konduktor Dihubung Singkat)." },
  { "en": "Apa Itu Rotor Lilit (Wound Rotor) Motor Induksi?", "id": "Rotor (Memiliki Lilitan) Terhubung Ke Cincin Slip (Slip Ring)." },
  { "en": "Apa Fungsi Cincin Slip (Slip Ring) Rotor Lilit?", "id": "Menambahkan (Resistansi Eksternal) Mengontrol Torsi Awal." },
  { "en": "Apa Itu Motor Induksi Satu Fasa?", "id": "Motor AC (Satu Fasa) Membutuhkan Bantuan Starter." },
  { "en": "Apa Itu Lilitan Bantu (Auxiliary Winding)?", "id": "Lilitan (Kedua) Motor Satu Fasa (Membantu Start Awal)." },
  { "en": "Apa Itu Kapasitor Start (Starting Capacitor)?", "id": "Kapasitor (Seri) Lilitan Bantu (Menciptakan Beda Fasa)." },
  { "en": "Apa Itu Kapasitor Jalan (Running Capacitor)?", "id": "Kapasitor (Permanen) Memperbaiki Efisiensi Saat Berjalan." },
  { "en": "Apa Itu Saklar Sentrifugal (Centrifugal Switch)?", "id": "Saklar (Memutus) Lilitan Bantu (Saat Motor Mencapai Kecepatan)." },
  { "en": "Apa Itu Motor Kutub Terbelah (Split-Phase)?", "id": "Motor (Satu Fasa) Lilitan Bantu (Resistansi Tinggi)." },
  { "en": "Apa Itu Motor Kapasitor (Capacitor-Start)?", "id": "Motor (Satu Fasa) Menggunakan Kapasitor Start (Torsi Tinggi)." },
  { "en": "Apa Itu Motor Kapasitor Permanen (PSC)?", "id": "Motor (Satu Fasa) Menggunakan Kapasitor Jalan (Kipas Angin)." },
  { "en": "Apa Kepanjangan PSC (Permanent Split-Capacitor)?", "id": "Kapasitor Terbelah Permanen." },
  { "en": "Apa Itu Motor Kutub Bayangan (Shaded Pole)?", "id": "Motor (Satu Fasa) Daya Sangat Kecil (Kipas Kecil)." },
  { "en": "Apa Itu Generator (Generator)?", "id": "Mesin (Mengubah) Energi Mekanis Menjadi Energi Listrik." },
  { "en": "Apa Itu Alternator (Alternator)?", "id": "Nama (Lain) Untuk Generator Listrik AC." },
  { "en": "Apa Itu Generator Sinkron (Synchronous Generator)?", "id": "Generator AC (Frekuensi) Sinkron (Dengan Putaran Rotor)." },
  { "en": "Apa Itu Sistem Eksitasi (Excitation System) Generator?", "id": "Sistem (Menyuplai) Arus DC (Ke Lilitan Medan) Rotor." },
  { "en": "Apa Itu Eksiter Tanpa Sikat (Brushless Exciter)?", "id": "Sistem (Eksitasi) Modern (Tanpa Sikat) Menggunakan Dioda Berputar." },
  { "en": "Apa Itu AVR (Automatic Voltage Regulator)?", "id": "Kontroler (Otomatis) Mengatur (Tegangan Output) Generator." },
  { "en": "Bagaimana AVR (Automatic Voltage Regulator) Bekerja?", "id": "Mengatur (Arus Eksitasi) Untuk Menjaga Tegangan Stabil." },
  { "en": "Apa Itu Governor (Governor) Mesin?", "id": "Kontroler (Mengatur) Bahan Bakar (Menjaga Kecepatan/Frekuensi) Stabil." },
  { "en": "Apa Itu Sinkronisasi (Paralel) Generator?", "id": "Proses (Menghubungkan) Generator (Secara Paralel) Ke Jaringan." },
  { "en": "Apa Syarat Sinkronisasi (Paralel)?", "id": "Tegangan Sama, Frekuensi Sama, Fasa Sama, Urutan Fasa Sama." },
  { "en": "Apa Itu Sinkronoskop (Synchroscope)?", "id": "Alat (Bantu Visual) Menunjukkan (Perbedaan Fasa) Saat Sinkronisasi." },
  { "en": "Apa Itu Pembagian Beban (Load Sharing)?", "id": "Proses (Membagi) Beban (Daya Aktif/Reaktif) Antar Generator Paralel." },
  { "en": "Apa Itu Kontrol Droop (Droop Control)?", "id": "Metode (Pembagian Beban) (Frekuensi Turun) Saat Beban Naik." },
  { "en": "Apa Itu Kontrol Isochronous (Isochronous Control)?", "id": "Metode (Kontrol) Menjaga (Frekuensi) Tepat Konstan (Satu Generator)." },
  { "en": "Apa Itu Motor Sinkron (Synchronous Motor)?", "id": "Motor AC (Rotor) Berputar (Tepat) Pada Kecepatan Sinkron." },
  { "en": "Apa Itu Kondensor Sinkron (Synchronous Condenser)?", "id": "Motor (Sinkron) Tanpa Beban (Hanya) Mengatur Daya Reaktif." },
  { "en": "Bagaimana Motor Sinkron Start?", "id": "Membutuhkan (Lilitan Peredam/Amortisseur) Seperti Motor Induksi." },
  { "en": "Apa Itu Lilitan Peredam (Damper/Amortisseur)?", "id": "Lilitan (Mirip Sangkar Tupai) Di Rotor Motor Sinkron." },
  { "en": "Apa Itu Motor Reluktansi (Reluctance Motor)?", "id": "Motor (Sinkron) Bekerja (Berdasarkan) Prinsip Reluktansi Minimum." },
  { "en": "Apa Itu Motor Histeresis (Hysteresis Motor)?", "id": "Motor (Sinkron) Bekerja (Berdasarkan) Efek Histeresis Magnetik." },
  { "en": "Apa Itu Motor Induksi Linear (LIM)?", "id": "Motor Induksi (Dibuka Datar) Menghasilkan Gerakan Linear." },
  { "en": "Apa Itu Maglev (Magnetic Levitation)?", "id": "Melayang (Menggunakan) Gaya Tolak (Atau Tarik) Magnet." },
  { "en": "Apa Itu Bearing (Bantalan) Magnetik?", "id": "Bantalan (Penyangga Poros) Tanpa Kontak Fisik (Melayang)." },
  { "en": "Apa Itu Kopling (Coupling) Magnetik?", "id": "Meneruskan Torsi (Putaran) Antar Poros (Tanpa Kontak)." },
  { "en": "Apa Itu Pengereman Arus Eddy (Eddy Current Brake)?", "id": "Pengereman (Non-Kontak) (Menggunakan) Medan Magnet (Arus Eddy)." },
  { "en": "Apa Itu Pemanasan Induksi (Induction Heating)?", "id": "Memanaskan (Logam Konduktif) Menggunakan (Arus Eddy) Frekuensi Tinggi." },
  { "en": "Apa Itu Hukum Ampere (Ampere's Law)?", "id": "Arus Listrik (Menghasilkan) Medan Magnet (Yang Melingkarinya)." },
  { "en": "Apa Itu Hukum Faraday (Faraday's Law of Induction)?", "id": "Perubahan (Fluks Magnet) Menginduksi (Tegangan) Listrik (GGL)." },
  { "en": "Apa Itu Hukum Lenz (Lenz's Law)?", "id": "Arus (Induksi) Melawan (Arah) Perubahan (Fluks) Penyebabnya." },
  { "en": "Apa Itu Persamaan Maxwell (Maxwell's Equations)?", "id": "Empat (Persamaan) Dasar (Fondasi) Elektromagnetisme Klasik." },
  { "en": "Apa Itu Gelombang Elektromagnetik (EM Wave)?", "id": "Getaran (Medan Listrik Dan Magnet) Merambat (Tanpa Medium)." },
  { "en": "Apa Itu Kecepatan Cahaya (Speed of Light/C)?", "id": "Kecepatan (Rambat) Gelombang Elektromagnetik (Di Ruang Hampa)." },
  { "en": "Apa Itu Pembelajaran Terawasi (Supervised Learning)?", "id": "Model Belajar Dari Data Yang Sudah Diberi Label." },
  { "en": "Apa Itu Pembelajaran Tak Terawasi (Unsupervised Learning)?", "id": "Model Belajar Dari Data Yang Tidak Diberi Label." },
  { "en": "Apa Itu Pengklasifikasian (Classification)?", "id": "Tugas Pembelajaran Terawasi Memprediksi Kategori Diskrit." },
  { "en": "Apa Itu Regresi (Regression)?", "id": "Tugas Pembelajaran Terawasi Memprediksi Nilai Kontinu." },
  { "en": "Apa Itu Pengelompokan (Clustering)?", "id": "Tugas Pembelajaran Tak Terawasi Menemukan Grup Pola." },
  { "en": "Apa Itu Pengurangan Dimensi (Dimension Reduction)?", "id": "Tugas Tak Terawasi Mengurangi Jumlah Fitur Variabel." },
  { "en": "Apa Itu Basis Data (Database)?", "id": "Kumpulan Data Terstruktur Disimpan Secara Elektronik." },
  { "en": "Apa Itu DBMS (Database Management System)?", "id": "Perangkat Lunak Mengelola Membuat Mengakses Basis Data." },
  { "en": "Apa Itu Basis Data Relasional (Relational Database)?", "id": "Basis Data Menggunakan Tabel Baris Dan Kolom." },
  { "en": "Apa Itu SQL (Structured Query Language)?", "id": "Bahasa Standar Berinteraksi Dengan Basis Data Relasional." },
  { "en": "Apa Itu Kunci Primer (Primary Key)?", "id": "Kolom Unik Mengidentifikasi Setiap Baris Dalam Tabel." },
  { "en": "Apa Itu Kunci Asing (Foreign Key)?", "id": "Kolom Kunci Menghubungkan Satu Tabel Ke Kunci Primer Tabel Lain." },
  { "en": "Apa Itu NoSQL (Not Only SQL)?", "id": "Basis Data Non-Relasional Fleksibel Skalabilitas Tinggi." },
  { "en": "Apa Itu Basis Data Dokumen (Document Database)?", "id": "Tipe NoSQL Menyimpan Data Format Dokumen JSON." },
  { "en": "Apa Itu Basis Data Key-Value (Key-Value Store)?", "id": "Tipe NoSQL Paling Sederhana Kunci Dan Nilai." },
  { "en": "Apa Itu Basis Data Graf (Graph Database)?", "id": "Tipe NoSQL Fokus Pada Hubungan Antar Data Node Edge." },
  { "en": "Apa Itu JavaScript (JavaScript)?", "id": "Bahasa Pemrograman Utama Sisi Klien Untuk Interaktivitas Web." },
  { "en": "Apa Itu HTML (HyperText Markup Language)?", "id": "Bahasa Markup Standar Struktur Halaman Web." },
  { "en": "Apa Itu CSS (Cascading Style Sheets)?", "id": "Bahasa Mengatur Tampilan Dan Gaya Desain Halaman Web." },
  { "en": "Apa Itu API (Application Programming Interface)?", "id": "Antarmuka Perangkat Lunak Program Berkomunikasi Satu Sama Lain." },
  { "en": "Apa Itu REST (Representational State Transfer)?", "id": "Gaya Arsitektur API Populer Menggunakan HTTP." },
  { "en": "Apa Itu JSON (JavaScript Object Notation)?", "id": "Format Teks Ringan Pertukaran Data Populer." },
  { "en": "Apa Itu XML (Extensible Markup Language)?", "id": "Bahasa Markup Dirancang Menyimpan Dan Mengangkut Data." },
  { "en": "Apa Itu Git (Git)?", "id": "Sistem Kontrol Versi Terdistribusi Populer." },
  { "en": "Apa Itu Kontrol Versi (Version Control)?", "id": "Sistem Melacak Dan Mengelola Perubahan Kode." },
  { "en": "Apa Itu Repositori (Repository)?", "id": "Penyimpanan Pusat Proyek Git Berisi Kode Dan Sejarah." },
  { "en": "Apa Itu Commit (Commit) Git?", "id": "Rekaman Simpanan Perubahan Kode Di Repositori Lokal." },
  { "en": "Apa Itu Push (Push) Git?", "id": "Mengirim Perubahan Commit Lokal Ke Repositori Jarak Jauh." },
  { "en": "Apa Itu Pull (Pull) Git?", "id": "Mengambil Perubahan Terbaru Dari Repositori Jarak Jauh." },
  { "en": "Apa Itu Branch (Cabang) Git?", "id": "Garis Pengembangan Independen Dalam Repositori." },
  { "en": "Apa Itu Merge (Menggabungkan) Git?", "id": "Menggabungkan Perubahan Dari Satu Cabang Ke Cabang Lain." },
  { "en": "Apa Itu GitHub (GitHub)?", "id": "Platform Hosting Repositori Git Berbasis Web Populer." },
  { "en": "Apa Itu GitLab (GitLab)?", "id": "Platform Alternatif GitHub Sering Di-Host Sendiri." },
  { "en": "Apa Itu Open Source (Sumber Terbuka)?", "id": "Perangkat Lunak Kode Sumbernya Terbuka Publik." },
  { "en": "Apa Itu Lisensi (License) Perangkat Lunak?", "id": "Dokumen Legal Mengatur Penggunaan Distribusi Perangkat Lunak." },
  { "en": "Apa Itu Lisensi MIT (MIT License)?", "id": "Lisensi Open Source Sangat Permisif Bebas." },
  { "en": "Apa Itu Lisensi GPL (General Public License)?", "id": "Lisensi Open Source Copyleft Mewajibkan Turunan Open Source." },
  { "en": "Apa Itu Agile (Agile Software Development)?", "id": "Metodologi Pengembangan Perangkat Lunak Iteratif Fleksibel." },
  { "en": "Apa Itu Scrum (Scrum)?", "id": "Kerangka Kerja (Framework) Populer Dalam Agile." },
  { "en": "Apa Itu Sprint (Sprint) Scrum?", "id": "Periode Waktu Kerja Tetap Singkat Dalam Scrum." },
  { "en": "Apa Itu Product Backlog (Daftar Produk) Scrum?", "id": "Daftar Prioritas Fitur Yang Diinginkan Dalam Produk." },
  { "en": "Apa Itu Sprint Backlog (Daftar Sprint) Scrum?", "id": "Daftar Tugas Diambil Dari Product Backlog Dikerjakan Sprint." },
  { "en": "Apa Itu Daily Stand-up (Rapat Harian) Scrum?", "id": "Rapat Harian Singkat Koordinasi Tim." },
  { "en": "Apa Itu Kanban (Kanban)?", "id": "Metodologi Agile Visual Menggunakan Papan Dan Kolom." },
  { "en": "Apa Itu Waterfall (Model Air Terjun)?", "id": "Metodologi Pengembangan Perangkat Lunak Linear Berurutan." },
  { "en": "Apa Itu DevOps (Development and Operations)?", "id": "Kultur Menggabungkan Pengembangan Perangkat Lunak Dan Operasi IT." },
  { "en": "Apa Itu CI/CD (Continuous Integration/Continuous Delivery)?", "id": "Praktik Otomatisasi Integrasi Dan Pengiriman Kode." },
  { "en": "Apa Itu Continuous Integration (Integrasi Berkelanjutan)?", "id": "Otomatisasi Penggabungan Pembangunan Pengujian Kode." },
  { "en": "Apa Itu Continuous Delivery (Pengiriman Berkelanjutan)?", "id": "Otomatisasi Rilis Kode Ke Produksi Siap Deploy." },
  { "en": "Apa Itu Continuous Deployment (Penerapan Berkelanjutan)?", "id": "Otomatisasi Penuh Rilis Kode Ke Produksi." },
  { "en": "Apa Itu Kontainer (Container) Perangkat Lunak?", "id": "Unit Standar Mengemas Kode Dependensinya." },
  { "en": "Apa Itu Docker (Docker)?", "id": "Platform Populer Membuat Menjalankan Kontainer." },
  { "en": "Apa Itu Kubernetes (Kubernetes/K8s)?", "id": "Platform Orkestrasi Kontainer Otomatisasi Skala." },
  { "en": "Apa Itu Orkestrasi (Orchestration)?", "id": "Manajemen Otomatis Koordinasi Sistem Komputer Kompleks." },
  { "en": "Apa Itu Arsitektur Layanan Mikro (Microservices)?", "id": "Membangun Aplikasi Sebagai Kumpulan Layanan Kecil Independen." },
  { "en": "Apa Itu Arsitektur Monolitik (Monolithic)?", "id": "Membangun Aplikasi Sebagai Satu Unit Tunggal Terpadu." },
  { "en": "Apa Keuntungan Layanan Mikro (Microservices)?", "id": "Skalabilitas Independen, Fleksibilitas Teknologi, Perawatan Mudah." },
  { "en": "Apa Kerugian Layanan Mikro (Microservices)?", "id": "Sangat Kompleks, Manajemen Jaringan, Pemantauan Sulit." },
  { "en": "Apa Itu Pengujian Unit (Unit Testing)?", "id": "Menguji Bagian Terkecil Kode Fungsi Secara Terisolasi." },
  { "en": "Apa Itu Pengujian Integrasi (Integration Testing)?", "id": "Menguji Interaksi Antar Modul Komponen." },
  { "en": "Apa Itu Pengujian Sistem (System Testing)?", "id": "Menguji Keseluruhan Sistem Aplikasi Lengkap." },
  { "en": "Apa Itu Pengujian Penerimaan (Acceptance Testing)?", "id": "Pengujian Memastikan Sistem Memenuhi Kebutuhan Bisnis." },
  { "en": "Apa Itu Pengujian Regresi (Regression Testing)?", "id": "Memastikan Perubahan Baru Tidak Merusak Fitur Lama." },
  { "en": "Apa Itu TDD (Test-Driven Development)?", "id": "Pengembangan Kode Ditulis Setelah Tes Gagal Dibuat." },
  { "en": "Apa Itu BDD (Behavior-Driven Development)?", "id": "Pengembangan Berbasis Skenario Perilaku Pengguna." },
  { "en": "Apa Itu Refactoring (Refaktor Kode)?", "id": "Memperbaiki Struktur Internal Kode Tanpa Mengubah Fungsinya." },
  { "en": "Apa Itu Utang Teknis (Technical Debt)?", "id": "Implikasi Biaya Jangka Panjang Akibat Solusi Cepat Buruk." },
  { "en": "Apa Itu Kode Terbaca (Readable Code)?", "id": "Kode Yang Mudah Dipahami Dibaca Oleh Manusia Lain." },
  { "en": "Apa Itu Debugging (Debugging)?", "id": "Proses Menemukan Dan Memperbaiki Kesalahan Bug Kode." },
  { "en": "Apa Itu Breakpoint (Breakpoint)?", "id": "Titik Henti Disengaja Saat Debugging Inspeksi Variabel." },
  { "en": "Apa Itu Stack Trace (Jejak Tumpukan)?", "id": "Laporan Daftar Panggilan Fungsi Saat Terjadi Error." },
  { "en": "Apa Itu SDK (Software Development Kit)?", "id": "Kumpulan Alat Pustaka Untuk Mengembangkan Perangkat Lunak." },
  { "en": "Apa Itu Lingkungan Pengembangan (IDE)?", "id": "Perangkat Lunak Editor Kode, Compiler, Debugger Terintegrasi." },
  { "en": "Apa Kepanjangan IDE (Integrated Development Environment)?", "id": "Lingkungan Pengembangan Terintegrasi." },
  { "en": "Apa Itu Kompiler (Compiler)?", "id": "Program Menerjemahkan Kode Sumber Ke Bahasa Mesin." },
  { "en": "Apa Itu Interpreter (Interpreter)?", "id": "Program Menjalankan Kode Sumber Baris Demi Baris." },
  { "en": "Apa Itu Bahasa Terkompilasi (Compiled Language)?", "id": "Bahasa Membutuhkan Kompilasi Sebelum Dijalankan C, Java." },
  { "en": "Apa Itu Bahasa Terinterpretasi (Interpreted Language)?", "id": "Bahasa Dijalankan Langsung Interpreter Python, JavaScript." },
  { "en": "Apa Itu JIT (Just-In-Time) Compilation?", "id": "Kompilasi Saat Runtime (Gabungan Keduanya)." },
  { "en": "Apa Itu Bahasa Statis (Static Typing)?", "id": "Tipe Variabel Diperiksa Saat Kompilasi C, Java." },
  { "en": "Apa Itu Bahasa Dinamis (Dynamic Typing)?", "id": "Tipe Variabel Diperiksa Saat Runtime Python, JavaScript." },
  { "en": "Apa Itu Pengumpulan Sampah (Garbage Collection)?", "id": "Manajemen Memori Otomatis Membebaskan Memori Tak Terpakai." },
  { "en": "Apa Itu Pointer (Penunjuk)?", "id": "Variabel Menyimpan Alamat Memori Variabel Lain." },
  { "en": "Apa Itu Rekursi (Recursion)?", "id": "Fungsi Yang Memanggil Dirinya Sendiri." },
  { "en": "Apa Itu Kasus Dasar (Base Case) Rekursi?", "id": "Kondisi Berhenti Agar Rekursi Tidak Tak Terbatas." },
  { "en": "Apa Itu OOP (Object-Oriented Programming)?", "id": "Paradigma Pemrograman Berbasis Objek Dan Kelas." },
  { "en": "Apa Itu Kelas (Class) OOP?", "id": "Cetakan Blueprint Untuk Membuat Objek." },
  { "en": "Apa Itu Objek (Object) OOP?", "id": "Instansi Nyata Dari Sebuah Kelas." },
  { "en": "Apa Itu Enkapsulasi (Encapsulation) OOP?", "id": "Menyembunyikan Data Internal Membungkus Dalam Objek." },
  { "en": "Apa Itu Pewarisan (Inheritance) OOP?", "id": "Kelas Turunan Mewarisi Sifat Metode Dari Kelas Induk." },
  { "en": "Apa Itu Polimorfisme (Polymorphism) OOP?", "id": "Objek Berbeda Merespon Pesan Sama Cara Berbeda." },
  { "en": "Apa Itu Abstraksi (Abstraction) OOP?", "id": "Menyembunyikan Detail Kompleks Menampilkan Fungsi Esensial." },
  { "en": "Apa Itu Pemrograman Fungsional (Functional Programming)?", "id": "Paradigma Pemrograman Menggunakan Fungsi Murni Imutabilitas." },
  { "en": "Apa Itu Fungsi Murni (Pure Function)?", "id": "Fungsi Output Hanya Bergantung Input, Tanpa Efek Samping." },
  { "en": "Apa Itu Imutabilitas (Immutability)?", "id": "Data Tidak Dapat Diubah Setelah Dibuat." },
  { "en": "Apa Itu Desain Pola (Design Patterns)?", "id": "Solusi Umum Dapat Digunakan Ulang Masalah Desain." },
  { "en": "Apa Itu Pola Singleton (Singleton Pattern)?", "id": "Memastikan Sebuah Kelas Hanya Memiliki Satu Instansi." },
  { "en": "Apa Itu Pola Pabrik (Factory Pattern)?", "id": "Pola Membuat Objek Tanpa Menentukan Kelas Tepat." },
  { "en": "Apa Itu Pola Pengamat (Observer Pattern)?", "id": "Objek Memberi Notifikasi Otomatis Ke Pengamat Perubahan." },
  { "en": "Apa Itu Antarmuka (Interface) Pemrograman?", "id": "Kontrak Menentukan Metode Yang Harus Diimplementasi Kelas." },
  { "en": "Apa Itu CAD (Computer-Aided Design)?", "id": "Perangkat Lunak Desain Berbantuan Komputer 2D Dan 3D." },
  { "en": "Apa Itu CAM (Computer-Aided Manufacturing)?", "id": "Perangkat Lunak Manufaktur Berbantuan Komputer." },
  { "en": "Apa Fungsi CAM (Computer-Aided Manufacturing)?", "id": "Menghasilkan Jalur Alat G-Code Untuk Mesin CNC." },
  { "en": "Apa Itu CAE (Computer-Aided Engineering)?", "id": "Perangkat Lunak Rekayasa Berbantuan Komputer." },
  { "en": "Apa Fungsi CAE (Computer-Aided Engineering)?", "id": "Analisis Dan Simulasi Desain Teknik FEA CFD." },
  { "en": "Apa Itu FEA (Finite Element Analysis)?", "id": "Metode Simulasi Analisis Kekuatan Stres Struktur." },
  { "en": "Apa Itu CFD (Computational Fluid Dynamics)?", "id": "Metode Simulasi Analisis Aliran Fluida Dan Panas." },
  { "en": "Apa Itu Manufaktur Aditif (Additive Manufacturing)?", "id": "Proses Manufaktur Menambah Material Lapis Demi Lapis." },
  { "en": "Apa Nama Populer Manufaktur Aditif?", "id": "Pencetakan 3D Atau 3D Printing." },
  { "en": "Apa Itu Manufaktur Subtraktif (Subtractive)?", "id": "Proses Manufaktur Membuang Material Dari Blok Awal." },
  { "en": "Apa Contoh Manufaktur Subtraktif?", "id": "Pemesinan CNC Milling Pembubutan." },
  { "en": "Apa Itu FDM (Fused Deposition Modeling)?", "id": "Teknik Cetak 3D Melelehkan Filamen Plastik." },
  { "en": "Apa Itu Filamen (Filament)?", "id": "Material Plastik Berbentuk Gulungan Benang Untuk FDM." },
  { "en": "Apa Itu PLA (Polylactic Acid)?", "id": "Filamen Cetak 3D Paling Umum Berbasis Tumbuhan." },
  { "en": "Apa Itu ABS (Acrylonitrile Butadiene Styrene)?", "id": "Filamen Cetak 3D Kuat Tahan Panas." },
  { "en": "Apa Itu PETG (Polyethylene Terephthalate Glycol)?", "id": "Filamen Cetak 3D Kuat Tahan Kimia Fleksibel." },
  { "en": "Apa Itu SLA (Stereolithography)?", "id": "Teknik Cetak 3D Menggunakan Resin Cair Dan Laser UV." },
  { "en": "Apa Itu Resin (Resin) Cetak 3D?", "id": "Cairan Fotopolimer Mengeras Saat Terkena Sinar UV." },
  { "en": "Apa Keunggulan Cetak 3D SLA?", "id": "Resolusi Sangat Tinggi Permukaan Sangat Halus." },
  { "en": "Apa Itu SLS (Selective Laser Sintering)?", "id": "Teknik Cetak 3D Menggunakan Laser Meleburkan Serbuk." },
  { "en": "Apa Itu File STL (Stereolithography)?", "id": "Format File 3D Standar Untuk Pencetakan 3D." },
  { "en": "Apa Itu Perangkat Lunak Slicer (Pengiris)?", "id": "Program Mengubah Model 3D STL Menjadi G-Code." },
  { "en": "Apa Itu Ekstruder (Extruder) Printer 3D?", "id": "Mekanisme Mendorong Dan Melelehkan Filamen." },
  { "en": "Apa Itu Hotend (Hotend) Printer 3D?", "id": "Bagian Ujung Ekstruder Yang Panas Nozzle." },
  { "en": "Apa Itu Nozzle (Nozzle) Printer 3D?", "id": "Ujung Logam Tempat Filamen Cair Keluar." },
  { "en": "Apa Itu Bed (Bed) Printer 3D?", "id": "Platform Alas Tempat Objek Cetakan Dibangun." },
  { "en": "Apa Itu Heated Bed (Bed Pemanas)?", "id": "Platform Cetak Dipanaskan Mencegah Warping." },
  { "en": "Apa Itu Warping (Melengkung) Cetak 3D?", "id": "Masalah Cetakan Mengangkat Di Sudut Akibat Pendinginan." },
  { "en": "Apa Itu Adhesi (Adhesion) Bed?", "id": "Kemampuan Lapisan Pertama Cetakan Menempel Kuat Ke Bed." },
  { "en": "Apa Itu Infill (Isian) Cetak 3D?", "id": "Pola Struktur Internal Di Dalam Cetakan Hemat Material." },
  { "en": "Apa Itu Support (Dukungan) Cetak 3D?", "id": "Struktur Bantu Dicetak Menopang Bagian Menggantung Overhang." },
  { "en": "Apa Itu Raft (Rakit) Cetak 3D?", "id": "Lapisan Dasar Dicetak Di Bawah Objek Membantu Adhesi." },
  { "en": "Apa Itu Brim (Tepi) Cetak 3D?", "id": "Garis Tepi Lebar Dicetak Sekeliling Lapisan Pertama." },
  { "en": "Apa Itu Stringing (Benang) Cetak 3D?", "id": "Sisa Filamen Tipis Seperti Jaring Laba-Laba." },
  { "en": "Apa Itu Retraksi (Retraction) Printer 3D?", "id": "Mekanisme Menarik Filamen Mundur Mencegah Stringing." },
  { "en": "Apa Itu Mesin CNC (Computer Numerical Control)?", "id": "Mesin Perkakas Yang Dikontrol Oleh Komputer." },
  { "en": "Apa Itu G-Code (G-Code)?", "id": "Bahasa Pemrograman Perintah Standar Mesin CNC." },
  { "en": "Apa Itu Mesin Bubut (Lathe)?", "id": "Mesin Perkakas Benda Kerja Berputar Alat Potong Diam." },
  { "en": "Apa Itu Mesin Frais (Milling Machine)?", "id": "Mesin Perkakas Alat Potong Berputar Benda Kerja Bergerak." },
  { "en": "Apa Itu Sumbu (Axis) Mesin CNC?", "id": "Arah Gerakan Mesin (Contoh: X, Y, Z)." },
  { "en": "Apa Itu Mesin CNC 3-Sumbu (3-Axis)?", "id": "Mesin Bergerak Dalam Arah X, Y, Dan Z." },
  { "en": "Apa Itu Mesin CNC 5-Sumbu (5-Axis)?", "id": "Mesin 3 Sumbu Ditambah Dua Sumbu Rotasi (A, B/C)." },
  { "en": "Apa Itu Alat Potong (Cutting Tool) CNC?", "id": "Mata Bor End Mill Pahat Bubut." },
  { "en": "Apa Itu End Mill (End Mill)?", "id": "Alat Potong Frais Mirip Mata Bor Ujung Datar/Bulat." },
  { "en": "Apa Itu Pahat Bubut (Lathe Tool)?", "id": "Alat Potong Tajam Digunakan Pada Mesin Bubut." },
  { "en": "Apa Itu Kecepatan Potong (Cutting Speed)?", "id": "Kecepatan Relatif Alat Potong Terhadap Benda Kerja." },
  { "en": "Apa Itu Laju Umpan (Feed Rate)?", "id": "Kecepatan Alat Potong Bergerak Maju Ke Benda Kerja." },
  { "en": "Apa Itu Cairan Pendingin (Coolant) CNC?", "id": "Cairan Pendingin Pelumas Proses Pemesinan." },
  { "en": "Apa Itu Toleransi (Tolerance) Pemesinan?", "id": "Variasi Ukuran Yang Diizinkan Dalam Proses Manufaktur." },
  { "en": "Apa Itu GD&T (Geometric Dimensioning and Tolerancing)?", "id": "Sistem Simbol Toleransi Geometris Gambar Teknik." },
  { "en": "Apa Itu Jangka Sorong (Vernier Caliper)?", "id": "Alat Ukur Presisi Mengukur Diameter Luar Dalam Kedalaman." },
  { "en": "Apa Itu Mikrometer (Micrometer)?", "id": "Alat Ukur Sangat Presisi Mengukur Ketebalan Diameter Luar." },
  { "en": "Apa Itu Pengukur Dial (Dial Indicator)?", "id": "Alat Ukur Presisi Menunjukkan Variasi Jarak Kecil." },
  { "en": "Apa Itu CMM (Coordinate Measuring Machine)?", "id": "Mesin Pengukur Tiga Dimensi 3D Sangat Akurat." },
  { "en": "Apa Itu Cetak Injeksi (Injection Molding)?", "id": "Proses Manufaktur Mencetak Plastik Cair Ke Cetakan." },
  { "en": "Apa Itu Cetakan (Mold)?", "id": "Cetakan Logam (Baja) Presisi Untuk Cetak Injeksi." },
  { "en": "Apa Itu Ekstrusi (Extrusion)?", "id": "Proses Mendorong Material Melewati Cetakan (Profil Kontinu)." },
  { "en": "Apa Itu Pengelasan (Welding)?", "id": "Proses Menyambung Logam Dengan Cara Melelehkannya." },
  { "en": "Apa Itu Pengelasan SMAW (Shielded Metal Arc Welding)?", "id": "Las Busur Listrik Menggunakan Elektroda Terbungkus." },
  { "en": "Apa Itu Pengelasan MIG (Metal Inert Gas)?", "id": "Las Busur Listrik Menggunakan Kawat Las Gulungan Gas Inert." },
  { "en": "Apa Itu Pengelasan TIG (Tungsten Inert Gas)?", "id": "Las Busur Listrik Elektroda Tungsten Non-Konsumsi Gas Inert." },
  { "en": "Apa Itu Pengelasan Titik (Spot Welding)?", "id": "Las Resistansi Menjepit Dua Lembar Logam." },
  { "en": "Apa Itu Pematrian (Brazing)?", "id": "Menyambung Logam Bahan Pengisi Meleleh Induk Tidak Meleleh." },
  { "en": "Apa Itu Penyolderan (Soldering)?", "id": "Pematrian Titik Leleh Bahan Pengisi Sangat Rendah (Timah)." },
  { "en": "Apa Itu Perlakuan Panas (Heat Treatment)?", "id": "Proses Pemanasan Pendinginan Logam Mengubah Sifat Mekanis." },
  { "en": "Apa Itu Annealing (Annealing)?", "id": "Perlakuan Panas Melunakkan Logam Menghilangkan Stres Internal." },
  { "en": "Apa Itu Quenching (Quenching)?", "id": "Pendinginan Sangat Cepat Logam Panas Mengeraskannya." },
  { "en": "Apa Itu Tempering (Tempering)?", "id": "Pemanasan Ulang Logam Keras Mengurangi Kerapuhan." },
  { "en": "Apa Itu Pengerasan Kasus (Case Hardening)?", "id": "Mengeraskan Permukaan Logam Saja Bagian Dalam Ulet." },
  { "en": "Apa Itu Korosi (Corrosion)?", "id": "Kerusakan Logam Akibat Reaksi Elektrokimia Lingkungan." },
  { "en": "Apa Itu Pencegahan Korosi (Corrosion Prevention)?", "id": "Metode Melindungi Logam Dari Korosi (Pelapisan, Cat)." },
  { "en": "Apa Itu Pelapisan Galvanis (Galvanizing)?", "id": "Melapisi Besi Atau Baja Dengan Lapisan Seng (Zinc)." },
  { "en": "Apa Itu Anodisasi (Anodizing)?", "id": "Proses Pelapisan Oksida Pelindung Pada Aluminium." },
  { "en": "Apa Itu Proteksi Katodik (Cathodic Protection)?", "id": "Melindungi Logam Menjadikannya Katoda (Menggunakan Anoda Korban)." },
  { "en": "Apa Itu Anoda Korban (Sacrificial Anode)?", "id": "Logam Lebih Reaktif Seng Magnesium Mengorbankan Diri." },
  { "en": "Apa Itu Mekanika (Mechanics)?", "id": "Ilmu Fisika Tentang Gaya Gerak Dan Keseimbangan." },
  { "en": "Apa Itu Statika (Statics)?", "id": "Cabang Mekanika Mempelajari Benda Dalam Keadaan Diam." },
  { "en": "Apa Itu Dinamika (Dynamics)?", "id": "Cabang Mekanika Mempelajari Benda Yang Bergerak." },
  { "en": "Apa Itu Kinematika (Kinematics)?", "id": "Studi Gerakan Tanpa Memperdulikan Penyebab (Gaya)." },
  { "en": "Apa Itu Kinetika (Kinetics)?", "id": "Studi Gerakan Yang Memperhitungkan Penyebab (Gaya, Torsi)." },
  { "en": "Apa Itu Gaya (Force)?", "id": "Tarikan Atau Dorongan Yang Menyebabkan Perubahan Gerak." },
  { "en": "Apa Itu Massa (Mass)?", "id": "Ukuran Kelembaman (Inersia) Suatu Benda." },
  { "en": "Apa Itu Berat (Weight)?", "id": "Gaya Gravitasi Yang Bekerja Pada Massa Benda." },
  { "en": "Apa Itu Hukum Gerak Newton Pertama?", "id": "Benda Diam Tetap Diam, Benda Bergerak Tetap Bergerak." },
  { "en": "Apa Itu Hukum Gerak Newton Kedua?", "id": "Gaya Sama Dengan Massa Dikali Percepatan (F=ma)." },
  { "en": "Apa Itu Hukum Gerak Newton Ketiga?", "id": "Setiap Aksi Memiliki Reaksi Sama Besar Berlawanan Arah." },
  { "en": "Apa Itu Momentum (Momentum)?", "id": "Ukuran Kesulitan Menghentikan Benda (Massa Dikali Kecepatan)." },
  { "en": "Apa Itu Impuls (Impulse)?", "id": "Perubahan Momentum (Gaya Dikali Selang Waktu)." },
  { "en": "Apa Itu Kerja (Work) Fisika?", "id": "Transfer Energi (Gaya Dikali Jarak Perpindahan)." },
  { "en": "Apa Itu Energi (Energy)?", "id": "Kemampuan Untuk Melakukan Kerja." },
  { "en": "Apa Itu Energi Kinetik (Kinetic Energy)?", "id": "Energi Yang Dimiliki Benda Karena Gerakannya." },
  { "en": "Apa Itu Energi Potensial (Potential Energy)?", "id": "Energi Yang Dimiliki Benda Karena Posisinya (Ketinggian)." },
  { "en": "Apa Itu Hukum Kekekalan Energi?", "id": "Energi Tidak Dapat Diciptakan Dihancurkan, Hanya Berubah Bentuk." },
  { "en": "Apa Itu Daya (Power)?", "id": "Laju Melakukan Kerja (Kerja Dibagi Waktu) Satuan Watt." },
  { "en": "Apa Itu Torsi (Torque)?", "id": "Gaya Putar Yang Menyebabkan Benda Berotasi." },
  { "en": "Apa Itu Momen Inersia (Moment of Inertia)?", "id": "Ukuran Kelembaman Rotasi Benda (Analog Massa)." },
  { "en": "Apa Itu Momentum Sudut (Angular Momentum)?", "id": "Ukuran Momentum Rotasi Benda (Analog Momentum Linear)." },
  { "en": "Apa Itu Tegangan (Stress) Mekanis?", "id": "Gaya Internal Per Satuan Luas Dalam Material." },
  { "en": "Apa Itu Regangan (Strain) Mekanis?", "id": "Deformasi Perubahan Bentuk Material Akibat Tegangan." },
  { "en": "Apa Itu Modulus Elastisitas (Young's Modulus)?", "id": "Ukuran Kekakuan Material (Rasio Tegangan Terhadap Regangan)." },
  { "en": "Apa Itu Gesekan (Friction)?", "id": "Gaya Menghambat Gerakan Antara Dua Permukaan Bersentuhan." },
  { "en": "Apa Itu Koefisien Gesek Statis?", "id": "Rasio Gaya Gesek Statis Maksimal Terhadap Gaya Normal." },
  { "en": "Apa Itu Koefisien Gesek Kinetis?", "id": "Rasio Gaya Gesek Kinetis Terhadap Gaya Normal." },
  { "en": "Apa Itu Gerak Rotasi (Rotational Motion)?", "id": "Gerakan Benda Berputar Mengelilingi Sumbu Tetap." },
  { "en": "Apa Itu Gerak Translasi (Translational Motion)?", "id": "Gerakan Benda Berpindah Posisi Tanpa Berputar." },
  { "en": "Apa Itu Gerak Melingkar (Circular Motion)?", "id": "Gerakan Benda Bergerak Dalam Lintasan Berbentuk Lingkaran." },
  { "en": "Apa Itu Gaya Sentripetal (Centripetal Force)?", "id": "Gaya Menuju Pusat Yang Menjaga Benda Bergerak Melingkar." },
  { "en": "Apa Itu Gaya Sentrifugal (Centrifugal Force)?", "id": "Gaya Semu Yang Dirasakan Benda Menjauhi Pusat Rotasi." },
  { "en": "Apa Itu Gerak Harmonik Sederhana (Simple Harmonic Motion)?", "id": "Gerak Bolak-Balik Periodik Melalui Titik Keseimbangan." },
  { "en": "Apa Contoh Gerak Harmonik Sederhana?", "id": "Gerakan Pegas Atau Bandul Sederhana." },
  { "en": "Apa Itu Periode (Period) Gerak Harmonik?", "id": "Waktu Yang Dibutuhkan Untuk Satu Osilasi Penuh." },
  { "en": "Apa Itu Frekuensi (Frequency) Gerak Harmonik?", "id": "Jumlah Osilasi Yang Terjadi Per Detik." },
  { "en": "Apa Itu Amplitudo (Amplitude) Gerak Harmonik?", "id": "Simpangan Maksimum Dari Titik Keseimbangan." },
  { "en": "Apa Itu Resonansi (Resonance) Mekanis?", "id": "Amplitudo Getaran Membesar Saat Frekuensi Paksa Sama." },
  { "en": "Apa Itu Redaman (Damping) Mekanis?", "id": "Proses Pengurangan Amplitudo Osilasi Akibat Gesekan." },
  { "en": "Apa Itu Gelombang (Wave)?", "id": "Getaran Yang Merambat Membawa Energi." },
  { "en": "Apa Itu Gelombang Transversal (Transverse Wave)?", "id": "Arah Getar Tegak Lurus Arah Rambat Contoh: Cahaya." },
  { "en": "Apa Itu Gelombang Longitudinal (Longitudinal Wave)?", "id": "Arah Getar Sejajar Arah Rambat Contoh: Suara." },
  { "en": "Apa Itu Panjang Gelombang (Wavelength)?", "id": "Jarak Antara Dua Puncak Atau Lembah Gelombang." },
  { "en": "Apa Itu Kecepatan Gelombang (Wave Speed)?", "id": "Kecepatan Rambat Gelombang (Frekuensi Kali Panjang Gelombang)." },
  { "en": "Apa Itu Interferensi (Interference) Gelombang?", "id": "Interaksi Penjumlahan Atau Pengurangan Dua Gelombang." },
  { "en": "Apa Itu Interferensi Konstruktif?", "id": "Gelombang Saling Menguatkan Amplitudo Bertambah." },
  { "en": "Apa Itu Interferensi Destruktif?", "id": "Gelombang Saling Melemahkan Amplitudo Berkurang." },
  { "en": "Apa Itu Difraksi (Diffraction) Gelombang?", "id": "Pembelokan Gelombang Saat Melewati Celah Sempit." },
  { "en": "Apa Itu Refraksi (Refraction) Gelombang?", "id": "Pembelokan Gelombang Saat Melewati Medium Berbeda." },
  { "en": "Apa Itu Refleksi (Reflection) Gelombang?", "id": "Pemantulan Gelombang Saat Mengenai Permukaan Batas." },
  { "en": "Apa Itu Prinsip Superposisi (Superposition)?", "id": "Perpindahan Total Gelombang Adalah Jumlah Perpindahan Individu." },
  { "en": "Apa Itu Gelombang Berdiri (Standing Wave)?", "id": "Gelombang Hasil Interferensi Tampak Diam (Pola Simpul Perut)." },
  { "en": "Apa Itu Simpul (Node) Gelombang Berdiri?", "id": "Titik Pada Gelombang Berdiri Yang Amplitudonya Nol." },
  { "en": "Apa Itu Perut (Antinode) Gelombang Berdiri?", "id": "Titik Pada Gelombang Berdiri Yang Amplitudonya Maksimum." },
  { "en": "Apa Itu Efek Doppler (Doppler Effect)?", "id": "Perubahan Frekuensi Akibat Gerakan Relatif Sumber Atau Pengamat." },
  { "en": "Apa Itu Gelombang Kejut (Shock Wave)?", "id": "Gelombang Tekanan Dihasilkan Benda Bergerak Lebih Cepat Suara." },
  { "en": "Apa Itu Dentuman Sonik (Sonic Boom)?", "id": "Suara Ledakan Terdengar Saat Gelombang Kejut Lewat." },
  { "en": "Apa Itu Bilangan Mach (Mach Number)?", "id": "Rasio Kecepatan Benda Terhadap Kecepatan Suara." },
  { "en": "Apa Itu Kecepatan Subsonik (Subsonic)?", "id": "Kecepatan Di Bawah Kecepatan Suara (Mach < 1)." },
  { "en": "Apa Itu Kecepatan Supersonik (Supersonic)?", "id": "Kecepatan Di Atas Kecepatan Suara (Mach > 1)." },
  { "en": "Apa Itu Kecepatan Hipersonik (Hypersonic)?", "id": "Kecepatan Sangat Tinggi Di Atas Mach 5." },
  { "en": "Apa Itu Robotika (Robotics)?", "id": "Disiplin Ilmu Desain Konstruksi Operasi Robot." },
  { "en": "Apa Itu Robot Industri (Industrial Robot)?", "id": "Robot Otomatis Dapat Diprogram Digunakan Manufaktur." },
  { "en": "Apa Itu Lengan Robot (Robotic Arm)?", "id": "Manipulator Mekanis Mirip Lengan Manusia (Sendi, Mata Rantai)." },
  { "en": "Apa Itu Derajat Kebebasan (Degrees of Freedom/DOF)?", "id": "Jumlah Sumbu Gerak Independen Yang Dimiliki Robot." },
  { "en": "Apa Itu End-Effector (End-Effector)?", "id": "Alat Di Ujung Lengan Robot (Gripper, Welder, Obeng)." },
  { "en": "Apa Itu Gripper (Gripper) Robot?", "id": "End-Effector Berfungsi Menjepit Atau Memegang Objek." },
  { "en": "Apa Itu Aktuator (Actuator) Robot?", "id": "Komponen Penggerak Robot (Motor Listrik, Hidrolik)." },
  { "en": "Apa Itu Sensor (Sensor) Robot?", "id": "Komponen Memberi Input Ke Robot (Kamera, Sensor Jarak)." },
  { "en": "Apa Itu Kontroler (Controller) Robot?", "id": "Unit Komputer Otak Yang Mengatur Gerakan Robot." },
  { "en": "Apa Itu Kinematika Maju (Forward Kinematics)?", "id": "Menghitung Posisi End-Effector Berdasarkan Sudut Sendi." },
  { "en": "Apa Itu Kinematika Balik (Inverse Kinematics)?", "id": "Menghitung Sudut Sendi Yang Dibutuhkan Posisi Target." },
  { "en": "Apa Itu Ruang Kerja (Workspace) Robot?", "id": "Area Volume Ruang Yang Dapat Dijangkau End-Effector." },
  { "en": "Apa Itu Robot Kartesian (Cartesian Robot)?", "id": "Robot Bergerak 3 Sumbu Linear Tegak Lurus X Y Z." },
  { "en": "Apa Itu Robot SCARA (SCARA Robot)?", "id": "Robot 4 Sumbu Gerakan Cepat Presisi Perakitan Horizontal." },
  { "en": "Apa Itu Robot Artikulasi (Articulated Robot)?", "id": "Robot Lengan Sendi Putar Paling Fleksibel (6-Sumbu)." },
  { "en": "Apa Itu Robot Delta (Delta Robot)?", "id": "Robot Paralel Gerakan Sangat Cepat (Pick And Place)." },
  { "en": "Apa Itu Robot Kolaboratif (Cobot)?", "id": "Robot Dirancang Bekerja Aman Berdampingan Dengan Manusia." },
  { "en": "Apa Itu Robot Bergerak (Mobile Robot)?", "id": "Robot Yang Dapat Berpindah Tempat (Beroda, Berkaki)." },
  { "en": "Apa Itu AGV (Automated Guided Vehicle)?", "id": "Robot Bergerak Otomatis Mengikuti Jalur Magnetik Garis." },
  { "en": "Apa Itu AMR (Autonomous Mobile Robot)?", "id": "Robot Bergerak Otonom Navigasi Mandiri Tanpa Jalur." },
  { "en": "Apa Itu Navigasi (Navigation) Robot?", "id": "Proses Robot Menentukan Posisi Merencanakan Rute." },
  { "en": "Apa Itu SLAM (Simultaneous Localization and Mapping)?", "id": "Algoritma Robot Membangun Peta Menentukan Lokasi Bersamaan." },
  { "en": "Apa Itu LiDAR (Light Detection and Ranging)?", "id": "Sensor Menggunakan Laser Berputar Mengukur Jarak (Peta 3D)." },
  { "en": "Apa Itu Sensor Ultrasonik (Ultrasonic Sensor)?", "id": "Sensor Mengukur Jarak Menggunakan Pantulan Gelombang Suara." },
  { "en": "Apa Itu Sensor Inframerah (Infrared/IR Sensor) Jarak?", "id": "Sensor Mengukur Jarak Menggunakan Pantulan Cahaya Inframerah." },
  { "en": "Apa Itu Umpan Balik Paksa (Force Feedback)?", "id": "Sensor Mengukur Gaya Torsi Interaksi (Haptic)." },
  { "en": "Apa Itu Visi Robot (Robot Vision)?", "id": "Penggunaan Kamera Dan Pemrosesan Citra Pada Robot." },
  { "en": "Apa Itu Drone (Drone)?", "id": "Pesawat Tanpa Awak (UAV) Yang Dikendalikan Jarak Jauh." },
  { "en": "Apa Kepanjangan UAV (Unmanned Aerial Vehicle)?", "id": "Kendaraan Udara Tanpa Awak." },
  { "en": "Apa Itu Quadcopter (Quadcopter)?", "id": "Drone Paling Umum Menggunakan Empat Baling-Baling." },
  { "en": "Apa Itu Gimbal (Gimbal) Kamera Drone?", "id": "Mekanisme Stabilisasi Menjaga Kamera Tetap Stabil." },
  { "en": "Apa Itu Kontroler Penerbangan (Flight Controller)?", "id": "Komputer Otak Drone Mengatur Kestabilan Penerbangan." },
  { "en": "Apa Itu Geofencing (Geofencing)?", "id": "Batas Virtual Mencegah Drone Terbang Ke Area Terlarang." },
  { "en": "Apa Itu Return-to-Home (RTH)?", "id": "Fitur Drone Kembali Ke Titik Awal Otomatis." },
  { "en": "Apa Itu Kecerdasan Buatan (Artificial Intelligence/AI)?", "id": "Simulasi Kecerdasan Manusia Oleh Sistem Komputer." },
  { "en": "Apa Itu Pembelajaran Mesin (Machine Learning/ML)?", "id": "Cabang AI Sistem Belajar Dari Data Tanpa Program." },
  { "en": "Apa Itu Pembelajaran Mendalam (Deep Learning/DL)?", "id": "Cabang ML Menggunakan Jaringan Saraf Tiruan Kompleks." },
  { "en": "Apa Itu Jaringan Saraf Tiruan (Neural Network)?", "id": "Model Komputasi Terinspirasi Otak Manusia (Neuron, Lapisan)." },
  { "en": "Apa Itu Data Latih (Training Data)?", "id": "Data Digunakan Untuk Melatih Model Pembelajaran Mesin." },
  { "en": "Apa Itu Data Uji (Test Data)?", "id": "Data Baru Digunakan Mengukur Performa Model Terlatih." },
  { "en": "Apa Itu Overfitting (Overfitting)?", "id": "Model Terlalu Hafal Data Latih Performa Buruk Data Baru." },
  { "en": "Apa Itu Underfitting (Underfitting)?", "id": "Model Terlalu Sederhana Gagal Menangkap Pola Data." },
  { "en": "Apa Itu Fitur (Feature) Pembelajaran Mesin?", "id": "Variabel Input Independen Yang Digunakan Untuk Prediksi." },
  { "en": "Apa Itu Label (Label) Pembelajaran Mesin?", "id": "Variabel Output Target Yang Diprediksi (Data Terawasi)." },
  { "en": "Apa Itu Pembelajaran Terawasi (Supervised Learning)?", "id": "Melatih Model Menggunakan Data Berlabel (Input Dan Output)." },
  { "en": "Apa Itu Pembelajaran Tak Terawasi (Unsupervised Learning)?", "id": "Melatih Model Menggunakan Data Tak Berlabel (Mencari Pola)." },
  { "en": "Apa Itu Pembelajaran Penguatan (Reinforcement Learning)?", "id": "Agen Belajar Bertindak Di Lingkungan (Reward Penalti)." },
  { "en": "Apa Itu Regresi (Regression) Pembelajaran Mesin?", "id": "Tugas Terawasi Memprediksi Nilai Kontinu (Harga, Suhu)." },
  { "en": "Apa Itu Klasifikasi (Classification) Pembelajaran Mesin?", "id": "Tugas Terawasi Memprediksi Kategori Diskrit (Email Spam)." },
  { "en": "Apa Itu Pengelompokan (Clustering) Pembelajaran Mesin?", "id": "Tugas Tak Terawasi Mengelompokkan Data Mirip." },
  { "en": "Apa Itu Algoritma K-Means (K-Means)?", "id": "Algoritma Clustering Populer Membagi Data Menjadi K Kelompok." },
  { "en": "Apa Itu Algoritma Regresi Linear (Linear Regression)?", "id": "Algoritma Regresi Mencari Hubungan Linear Garis Lurus." },
  { "en": "Apa Itu Algoritma Regresi Logistik (Logistic Regression)?", "id": "Algoritma Klasifikasi Biner Memprediksi Probabilitas." },
  { "en": "Apa Itu Pohon Keputusan (Decision Tree)?", "id": "Model Klasifikasi Regresi Struktur Seperti Diagram Alir." },
  { "en": "Apa Itu Hutan Acak (Random Forest)?", "id": "Kumpulan Banyak Pohon Keputusan Mengurangi Overfitting." },
  { "en": "Apa Itu Support Vector Machine (SVM)?", "id": "Algoritma Klasifikasi Mencari Batas Pemisah Optimal." },
  { "en": "Apa Itu K-Nearest Neighbors (KNN)?", "id": "Algoritma Klasifikasi Berdasarkan K Tetangga Terdekat." },
  { "en": "Apa Itu Naive Bayes (Naive Bayes)?", "id": "Algoritma Klasifikasi Berbasis Probabilitas Teorema Bayes." },
  { "en": "Apa Itu Pengurangan Dimensi (Dimension Reduction)?", "id": "Mengurangi Jumlah Fitur Tanpa Kehilangan Informasi Penting." },
  { "en": "Apa Itu PCA (Principal Component Analysis)?", "id": "Metode Pengurangan Dimensi Populer (Tak Terawasi)." },
  { "en": "Apa Itu Pemrosesan Bahasa Alami (NLP)?", "id": "Cabang AI Memahami Memproses Bahasa Manusia." },
  { "en": "Apa Itu Tokenisasi (Tokenization) NLP?", "id": "Memecah Teks Menjadi Unit Kecil Kata Atau Kalimat." },
  { "en": "Apa Itu Stemming (Stemming) NLP?", "id": "Mengubah Kata Menjadi Bentuk Dasar (Memotong Awalan Akhiran)." },
  { "en": "Apa Itu Lematisasi (Lemmatization) NLP?", "id": "Mengubah Kata Menjadi Bentuk Dasar Kamus (Lemma)." },
  { "en": "Apa Itu Stop Words (Stop Words) NLP?", "id": "Kata-Kata Umum Yang Sering Dihilangkan (Contoh: Dan, Di, Yang)." },
  { "en": "Apa Itu Tegangan Dropout (Dropout Voltage) LDO?", "id": "Perbedaan Tegangan Input-Output Minimum Agar LDO Bekerja." },
  { "en": "Apa Itu Arus Diam (Quiescent Current/Iq)?", "id": "Arus Yang Digunakan Regulator Saat Tidak Ada Beban." },
  { "en": "Apa Itu PSRR (Power Supply Rejection Ratio)?", "id": "Kemampuan Regulator Menolak Noise Dari Sisi Input." },
  { "en": "Apa Itu Regulasi Saluran (Line Regulation)?", "id": "Kemampuan Output Stabil Saat Input Berubah." },
  { "en": "Apa Itu Regulasi Beban (Load Regulation)?", "id": "Kemampuan Output Stabil Saat Beban Berubah." },
  { "en": "Apa Itu Penguat Kelas AB (Class AB)?", "id": "Gabungan Kelas A Dan B Mengurangi Crossover Distortion." },
  { "en": "Apa Itu Distorsi Crossover (Crossover Distortion)?", "id": "Cacat Sinyal Dekat Titik Nol Pada Penguat Kelas B." },
  { "en": "Apa Itu Pelarian Termal (Thermal Runaway) BJT?", "id": "Siklus Panas Menyebabkan Arus Naik Hingga Transistor Rusak." },
  { "en": "Apa Itu Pasangan Darlington (Darlington Pair)?", "id": "Dua Transistor BJT (Tersambung) Menghasilkan Beta Sangat Tinggi." },
  { "en": "Apa Itu Penguat Cascode (Cascode Amplifier)?", "id": "Konfigurasi (CE Diikuti CB) Frekuensi Tinggi Bandwidth Lebar." },
  { "en": "Apa Itu Efek Miller (Miller Effect)?", "id": "Kapasitansi Umpan Balik Tampak Membesar Dikalikan Gain." },
  { "en": "Apa Itu Kapasitansi Miller (Miller Capacitance)?", "id": "Kapasitansi Antara Input Dan Output (Contoh: Gate-Drain)." },
  { "en": "Apa Itu Beban Aktif (Active Load)?", "id": "Mengganti Resistor Beban (Dengan Cermin Arus) Gain Tinggi." },
  { "en": "Apa Itu Cermin Arus (Current Mirror)?", "id": "Rangkaian (Dua Transistor) Menyalin Arus Referensi." },
  { "en": "Apa Itu Sumber Arus Widlar (Widlar Current Source)?", "id": "Modifikasi Cermin Arus (Menghasilkan) Arus Kecil Presisi." },
  { "en": "Apa Itu Cermin Arus Wilson (Wilson Current Mirror)?", "id": "Cermin Arus (Tiga Transistor) Output Impedansi Tinggi." },
  { "en": "Apa Itu Referensi Celah Pita (Bandgap Reference)?", "id": "Sirkuit (Menghasilkan) Tegangan Referensi (Sangat Stabil) Suhu." },
  { "en": "Apa Itu Filter Kapasitor-Saklar (Switched-Capacitor)?", "id": "Filter (Menggunakan) Kapasitor Dan Saklar (Menggantikan Resistor)." },
  { "en": "Apa Itu PLL (Phase-Locked Loop)?", "id": "Sistem (Umpan Balik) Mengunci (Fasa) Osilator (Ke Referensi)." },
  { "en": "Apa Itu VCO (Voltage-Controlled Oscillator)?", "id": "Osilator (Frekuensi Output) Dikendalikan (Tegangan) Input." },
  { "en": "Apa Itu Detektor Fasa (Phase Detector/PD)?", "id": "Rangkaian (Membandingkan Fasa) Dua Sinyal (Menghasilkan Error)." },
  { "en": "Apa Itu Filter Loop (Loop Filter) PLL?", "id": "Filter (Low Pass) Menstabilkan (Tegangan Kontrol) VCO." },
  { "en": "Apa Itu Rentang Tangkap (Capture Range) PLL?", "id": "Rentang (Frekuensi) Dimana (PLL) Dapat (Mulai) Mengunci." },
  { "en": "Apa Itu Rentang Kunci (Lock Range) PLL?", "id": "Rentang (Frekuensi) Dimana (PLL) Dapat (Tetap) Terkunci." },
  { "en": "Apa Itu Penyintesis Frekuensi (Frequency Synthesizer)?", "id": "Rangkaian (PLL) Menghasilkan (Banyak) Frekuensi (Dari Satu Referensi)." },
  { "en": "Apa Itu Sintesis Digital Langsung (DDS)?", "id": "Teknik (Digital) Menghasilkan (Gelombang) Frekuensi (Sangat Presisi)." },
  { "en": "Apa Kepanjangan DDS (Direct Digital Synthesis)?", "id": "Sintesis Digital Langsung." },
  { "en": "Apa Itu Osilator Terkendali Numerik (NCO)?", "id": "Osilator (Digital) Inti (Dari Sistem) DDS." },
  { "en": "Apa Itu Derau Fasa (Phase Noise)?", "id": "Fluktuasi (Jitter) Fasa (Sinyal) Dalam Domain Frekuensi." },
  { "en": "Apa Itu Jitter (Jitter) Waktu?", "id": "Deviasi (Waktu) Tepi Sinyal (Dari Posisi) Ideal." },
  { "en": "Apa Itu Diagram Mata (Eye Diagram)?", "id": "Tampilan (Osiloskop) Menganalisis (Kualitas) Sinyal Digital Cepat." },
  { "en": "Apa Itu Interferensi Antar Simbol (ISI)?", "id": "Distorsi (Satu Simbol) Mengganggu (Simbol) Berikutnya." },
  { "en": "Apa Itu Filter Raised-Cosine?", "id": "Filter (Digital) Meminimalkan (Interferensi Antar Simbol) ISI." },
  { "en": "Apa Itu Integritas Sinyal (Signal Integrity/SI)?", "id": "Kualitas (Sinyal Listrik) Bebas (Distorsi, Noise, Refleksi)." },
  { "en": "Apa Itu Integritas Daya (Power Integrity/PI)?", "id": "Kualitas (Jaringan Catu Daya) PCB (Stabil, Bebas Noise)." },
  { "en": "Apa Itu Kapasitor Decoupling (Decoupling Capacitor)?", "id": "Kapasitor (Menyuplai) Arus (Sesaat) Ke IC (Lokal)." },
  { "en": "Apa Itu Kapasitor Bypass (Bypass Capacitor)?", "id": "Kapasitor (Menyaring) Noise (Frekuensi Tinggi) Ke Ground." },
  { "en": "Apa Itu Impedansi Target (Target Impedance) PI?", "id": "Impedansi (Maksimum) Jaringan Catu Daya (Agar Stabil)." },
  { "en": "Apa Itu Induktansi Parasitik (Parasitic Inductance)?", "id": "Induktansi (Tidak Diinginkan) Pada (Jalur PCB) Kaki Komponen." },
  { "en": "Apa Itu Kapasitansi Parasitik (Parasitic Capacitance)?", "id": "Kapasitansi (Tidak Diinginkan) Antar (Jalur) Komponen." },
  { "en": "Apa Itu Pantulan Tanah (Ground Bounce)?", "id": "Noise (Lonjakan Tegangan) Pada (Jalur Ground) Akibat Switching." },
  { "en": "Apa Itu Crosstalk (Crosstalk)?", "id": "Gangguan (Sinyal) Antara (Dua Jalur) PCB (Berdekatan)." },
  { "en": "Apa Itu Saluran Transmisi (Transmission Line)?", "id": "Kabel (Atau Jalur PCB) Frekuensi Tinggi (Impedansi Karakteristik)." },
  { "en": "Apa Itu Impedansi Karakteristik (Zo)?", "id": "Impedansi (Alami) Saluran Transmisi (Terhadap Sinyal AC)." },
  { "en": "Apa Itu Refleksi (Reflection) Sinyal?", "id": "Pantulan (Sinyal) Akibat (Ketidakcocokan) Impedansi." },
  { "en": "Apa Itu Pencocokan Impedansi (Impedance Matching)?", "id": "Membuat (Impedansi Beban) Sama (Dengan Impedansi Saluran)." },
  { "en": "Apa Itu Resistor Terminasi (Termination Resistor)?", "id": "Resistor (Di Ujung) Saluran (Mencegah) Refleksi." },
  { "en": "Apa Itu Pensinyalan Diferensial (Differential Signaling)?", "id": "Mengirim (Sinyal) Menggunakan (Dua Kabel) Berlawanan (Tahan Noise)." },
  { "en": "Apa Itu Penolakan Mode Bersama (Common-Mode Rejection)?", "id": "Kemampuan (Penerima Diferensial) Menolak (Noise) Yang Sama." },
  { "en": "Apa Itu LVDS (Low-Voltage Differential Signaling)?", "id": "Standar (Pensinyalan Diferensial) Cepat (Tegangan Rendah)." },
  { "en": "Apa Itu Jalur Microstrip (Microstrip Line)?", "id": "Jalur (PCB) Di (Atas Lapisan) Eksternal (Di Atas Ground Plane)." },
  { "en": "Apa Itu Jalur Stripline (Stripline)?", "id": "Jalur (PCB) Terkubur (Di Antara) Dua (Ground Plane)." },
  { "en": "Apa Itu Konstanta Dielektrik (Er)?", "id": "Sifat (Substrat PCB) Mempengaruhi (Impedansi) Dan (Kecepatan)." },
  { "en": "Apa Itu Rugi Tangen (Loss Tangent/Tan Delta)?", "id": "Ukuran (Kerugian Sinyal) Dalam (Material) Dielektrik PCB." },
  { "en": "Apa Itu Efek Kulit (Skin Effect)?", "id": "Arus (Frekuensi Tinggi) Cenderung (Mengalir) Di (Permukaan) Konduktor." },
  { "en": "Apa Itu Kawat Litz (Litz Wire)?", "id": "Kabel (Serat Terisolasi) Mengurangi (Efek Kulit) Frekuensi Tinggi." },
  { "en": "Apa Itu Efek Proksimitas (Proximity Effect)?", "id": "Distribusi (Arus) Terganggu (Akibat) Medan (Konduktor) Berdekatan." },
  { "en": "Apa Itu Pelindung RF (RF Shielding)?", "id": "Casing (Logam) Mencegah (Interferensi) Elektromagnetik (EMI)." },
  { "en": "Apa Itu Kandang Faraday (Faraday Cage)?", "id": "Selungkup (Konduktif) Memblokir (Medan Listrik) Statis Eksternal." },
  { "en": "Apa Itu EMI (Electromagnetic Interference)?", "id": "Interferensi (Gangguan) Elektromagnetik." },
  { "en": "Apa Itu EMC (Electromagnetic Compatibility)?", "id": "Kecocokan (Elektromagnetik) (Tidak Mengganggu/Terganggu)." },
  { "en": "Apa Itu Emisi Terkonduksi (Conducted Emissions)?", "id": "Noise (EMI) Merambat (Melalui) Kabel Daya." },
  { "en": "Apa Itu Emisi Terpancar (Radiated Emissions)?", "id": "Noise (EMI) Memancar (Melalui) Udara (Sebagai Gelombang Radio)." },
  { "en": "Apa Itu Imunitas (Immunity/Susceptibility)?", "id": "Kemampuan (Alat) Bertahan (Terhadap Gangguan) EMI." },
  { "en": "Apa Itu Ruang Anechoic (Anechoic Chamber)?", "id": "Ruangan (Kedap Pantulan) Uji (Emisi/Imunitas) Terpancar." },
  { "en": "Apa Itu LISN (Line Impedance Stabilization Network)?", "id": "Alat (Uji EMC) Mengisolasi (Daya) Mengukur (Emisi Terkonduksi)." },
  { "en": "Apa Itu Probe Arus (Current Probe) EMC?", "id": "Probe (Klem) Mengukur (Arus Noise) RF (Pada Kabel)." },
  { "en": "Apa Itu Pistol ESD (ESD Gun Simulator)?", "id": "Alat (Uji Imunitas) Mensimulasikan (Kejadian) Pelepasan Muatan Statis." },
  { "en": "Apa Itu HBM (Human-Body Model)?", "id": "Model (ESD) Mensimulasikan (Pelepasan Muatan) Tubuh Manusia." },
  { "en": "Apa Itu CDM (Charged-Device Model)?", "id": "Model (ESD) Mensimulasikan (Pelepasan Muatan) Dari Perangkat Sendiri." },
  { "en": "Apa Itu Latch-up (Latch-up) CMOS?", "id": "Kondisi (Hubung Singkat) Internal (Struktur SCR Parasitik) CMOS." },
  { "en": "Apa Itu Rangkaian Crowbar (Crowbar Circuit)?", "id": "Rangkaian (Proteksi) Menghubung Singkat (Paksa) Catu Daya (Overvoltage)." },
  { "en": "Apa Itu Rangkaian Snubber (Snubber Circuit)?", "id": "Rangkaian (RC/RCD) Melindungi (Saklar) Dari (Lonjakan) Switching." },
  { "en": "Apa Itu Peringkat dV/dt (dv/dt Rating)?", "id": "Laju (Kenaikan Tegangan) Maksimum (Dapat Ditahan) Thyristor." },
  { "en": "Apa Itu Peringkat dI/dt (di/dt Rating)?", "id": "Laju (Kenaikan Arus) Maksimum (Dapat Ditahan) Thyristor." },
  { "en": "Apa Itu Sekring PTC (Polysilicon Fuse/Polyfuse)?", "id": "Sekring (Dapat Pulih) Resistansi (Naik Drastis) Saat Panas." },
  { "en": "Apa Itu Arus Inrush (Inrush Current)?", "id": "Lonjakan (Arus) Awal (Saat Catu Daya) Dinyalakan." },
  { "en": "Apa Itu Termistor NTC (NTC Thermistor) Inrush?", "id": "Resistor (NTC) Membatasi (Arus Inrush) Awal (Resistansi Tinggi)." },
  { "en": "Apa Itu Varistor (MOV - Metal Oxide Varistor)?", "id": "Resistor (Berbasis Tegangan) Menjepit (Lonjakan Tegangan) Transien." },
  { "en": "Apa Itu Dioda TVS (TVS Diode)?", "id": "Dioda (Zener) Respon (Sangat Cepat) Menjepit (Lonjakan) ESD." },
  { "en": "Apa Itu GDT (Gas Discharge Tube)?", "id": "Tabung (Gas) Proteksi (Surja Besar) (Respon Lambat)." },
  { "en": "Apa Beda Crowbar Dan Clamping?", "id": "Crowbar (Hubung Singkat Paksa), Clamping (Membatasi Tegangan)." },
  { "en": "Apa Itu Koordinasi Isolasi (Insulation Coordination)?", "id": "Mengoordinasikan (Kekuatan Isolasi) Dengan (Level Proteksi) Arrester." },
  { "en": "Apa Itu BIL (Basic Impulse Insulation Level)?", "id": "Level (Tegangan Impuls) Maksimum (Ditahan) Isolasi." },
  { "en": "Apa Itu Jarak Rambat (Creepage Distance)?", "id": "Jarak (Terpendek) Sepanjang (Permukaan) Isolator (Antar Konduktor)." },
  { "en": "Apa Itu Jarak Bebas (Clearance Distance)?", "id": "Jarak (Terpendek) Melalui (Udara) (Antar Konduktor)." },
  { "en": "Apa Itu CTI (Comparative Tracking Index)?", "id": "Ukuran (Ketahanan) Isolator (Terhadap) Pembentukan (Jejak Karbon)." },
  { "en": "Apa Itu Potting (Potting Compound)?", "id": "Pengecoran (Resin Epoksi) Melindungi (Elektronik) Dari (Lingkungan)." },
  { "en": "Apa Itu Pelapisan Konformal (Conformal Coating)?", "id": "Lapisan (Tipis, Pelindung) Yang (Menyesuaikan) Bentuk PCB." },
  { "en": "Apa Itu Peringkat IP (Ingress Protection)?", "id": "Standar (IEC) Proteksi (Casing) Terhadap (Debu Dan Air)." },
  { "en": "Apa Itu Peringkat NEMA (NEMA Rating)?", "id": "Standar (Amerika Utara) Untuk (Casing) Peralatan Listrik." },
  { "en": "Apa Itu Keamanan Intrinsik (Intrinsic Safety/IS)?", "id": "Desain (Energi Rendah) Mencegah (Timbulnya) Percikan (Area Berbahaya)." },
  { "en": "Apa Itu Enklosur Tahan Ledakan (Explosion Proof/Ex-d)?", "id": "Enklosur (Mampu) Menahan (Ledakan) Internal (Tidak Menyebar)." },
  { "en": "Apa Itu Rekayasa Keandalan (Reliability Engineering)?", "id": "Disiplin (Teknik) Memastikan (Produk) Berfungsi (Sesuai) Waktu." },
  { "en": "Apa Itu MTBF (Mean Time Between Failures)?", "id": "Waktu (Rata-Rata) Antara (Kegagalan) Produk (Dapat Diperbaiki)." },
  { "en": "Apa Itu MTTF (Mean Time To Failure)?", "id": "Waktu (Rata-Rata) Hingga (Gagal) Produk (Tidak Dapat Diperbaiki)." },
  { "en": "Apa Itu MTTR (Mean Time To Repair)?", "id": "Waktu (Rata-Rata) Yang (Dibutuhkan) Untuk (Memperbaiki) Produk." },
  { "en": "Apa Itu Ketersediaan (Availability)?", "id": "Persentase (Waktu) Produk (Siap) Beroperasi Normal." },
  { "en": "Apa Itu Kurva Bak Mandi (Bathtub Curve)?", "id": "Grafik (Tingkat Kegagalan) (Awal Tinggi, Lalu Rendah, Naik Lagi)." },
  { "en": "Apa Itu Kegagalan Awal (Infant Mortality)?", "id": "Tingkat (Kegagalan) Tinggi (Di Awal) Akibat (Cacat) Produksi." },
  { "en": "Apa Itu Kegagalan Aus (Wear-Out Failure)?", "id": "Tingkat (Kegagalan) Naik (Di Akhir) Akibat (Penuaan)." },
  { "en": "Apa Itu Burn-in (Burn-in Testing)?", "id": "Proses Uji Coba Awal Produk Mendeteksi Kegagalan Dini." },
  { "en": "Apa Itu Analisis Pohon Kegagalan (FTA)?", "id": "Metode Analisis Grafik Top-Down Penyebab Kegagalan." },
  { "en": "Apa Kepanjangan FTA (Fault Tree Analysis)?", "id": "Analisis Pohon Kegagalan." },
  { "en": "Apa Itu FMEA (Failure Modes and Effects Analysis)?", "id": "Metode Analisis Bottom-Up Mengidentifikasi Mode Gagal." },
  { "en": "Apa Itu RPN (Risk Priority Number) FMEA?", "id": "Angka Prioritas Risiko (Severity x Occurrence x Detection)." },
  { "en": "Apa Itu Derating (Derating) Komponen?", "id": "Mengoperasikan Komponen Di Bawah Batas Maksimum (Awet)." },
  { "en": "Apa Itu Fisika Kegagalan (Physics of Failure)?", "id": "Studi Proses Mekanisme Fisik Penyebab Kegagalan." },
  { "en": "Apa Itu Elektromigrasi (Electromigration)?", "id": "Pergerakan Atom Logam Akibat Aliran Elektron Padat." },
  { "en": "Apa Dampak Elektromigrasi?", "id": "Menyebabkan Sirkuit Terbuka (Void) Atau Hubung Singkat (Hillock)." },
  { "en": "Apa Itu Manajemen Termal (Thermal Management)?", "id": "Mengelola Pembuangan Panas Dari Komponen Elektronik." },
  { "en": "Apa Itu Heatsink (Heatsink/Pendingin)?", "id": "Komponen Logam Pasif Menyebarkan Panas Ke Udara." },
  { "en": "Apa Itu Hambatan Termal (Thermal Resistance)?", "id": "Ukuran Seberapa Sulit Panas Mengalir Antar Material." },
  { "en": "Apa Itu Pipa Panas (Heat Pipe)?", "id": "Perangkat Transfer Panas Dua Fasa Sangat Efisien." },
  { "en": "Bagaimana Pipa Panas (Heat Pipe) Bekerja?", "id": "Cairan Menguap Di Sisi Panas, Mengembun Di Sisi Dingin." },
  { "en": "Apa Itu Pelat Dingin (Cold Plate)?", "id": "Platform Logam Didinginkan Oleh Cairan (Liquid Cooling)." },
  { "en": "Apa Itu Pendinginan Cair (Liquid Cooling)?", "id": "Menggunakan Cairan (Air, Oli) Mengangkut Panas." },
  { "en": "Apa Itu TIM (Thermal Interface Material)?", "id": "Material (Pasta, Pad) Mengisi Celah Udara Antar Permukaan." },
  { "en": "Apa Contoh TIM (Thermal Interface Material)?", "id": "Pasta Termal (Thermal Paste) Atau Pad Termal (Thermal Pad)." },
  { "en": "Mengapa TIM (Thermal Interface Material) Penting?", "id": "Udara Adalah Isolator Panas Buruk, TIM Konduktor Baik." },
  { "en": "Apa Itu TEC (Thermoelectric Cooler)?", "id": "Pendingin Efek Peltier Menggunakan Listrik Memindahkan Panas." },
  { "en": "Apa Kelemahan TEC (Thermoelectric Cooler)?", "id": "Kurang Efisien, Menghasilkan Panas Tambahan Di Sisi Panas." },
  { "en": "Apa Itu TEG (Thermoelectric Generator)?", "id": "Generator Efek Seebeck Mengubah Perbedaan Panas Jadi Listrik." },
  { "en": "Apa Itu Baterai (Battery)?", "id": "Perangkat Menyimpan Energi Kimia Diubah Menjadi Listrik." },
  { "en": "Apa Itu Sel Primer (Primary Cell) Baterai?", "id": "Baterai Sekali Pakai Tidak Dapat Diisi Ulang." },
  { "en": "Apa Itu Sel Sekunder (Secondary Cell) Baterai?", "id": "Baterai Dapat Diisi Ulang (Rechargeable)." },
  { "en": "Apa Itu Baterai Alkaline (Alkaline)?", "id": "Baterai Primer Umum (Mangan Dioksida, Seng, Kalium Hidroksida)." },
  { "en": "Apa Itu Baterai Lithium (Lithium) Primer?", "id": "Baterai Primer Kepadatan Energi Tinggi Tegangan 3V." },
  { "en": "Apa Itu Baterai Lithium-Ion (Li-ion)?", "id": "Baterai Sekunder Kepadatan Energi Tinggi Paling Populer." },
  { "en": "Apa Itu Anoda (Anode) Baterai Li-ion?", "id": "Elektroda Negatif (Umumnya Grafit) Saat Pelepasan Muatan." },
  { "en": "Apa Itu Katoda (Cathode) Baterai Li-ion?", "id": "Elektroda Positif (Oksida Logam LCO, NMC) Saat Pelepasan." },
  { "en": "Apa Itu Elektrolit (Electrolyte) Baterai Li-ion?", "id": "Media Cairan Garam Lithium Mengantarkan Ion (Bukan Elektron)." },
  { "en": "Apa Itu Separator (Separator) Baterai?", "id": "Pemisah Membran Mencegah Anoda Katoda Bersentuhan." },
  { "en": "Apa Itu Baterai LFP (Lithium Iron Phosphate)?", "id": "Tipe Li-ion Katoda Besi Fosfat (Siklus Hidup Tinggi, Aman)." },
  { "en": "Apa Itu Baterai NMC (Nickel Manganese Cobalt)?", "id": "Tipe Li-ion Katoda NMC (Kepadatan Energi Tinggi, EV)." },
  { "en": "Apa Itu Baterai Lipo (Lithium Polymer)?", "id": "Tipe Li-ion Menggunakan Elektrolit Polimer (Fleksibel, Tipis)." },
  { "en": "Apa Itu Baterai NiMH (Nickel-Metal Hydride)?", "id": "Baterai Sekunder (Pengganti NiCd) Kepadatan Cukup Baik." },
  { "en": "Apa Itu Baterai NiCd (Nickel-Cadmium)?", "id": "Baterai Sekunder Lama (Sangat Kuat) Memiliki Efek Memori." },
  { "en": "Apa Itu Baterai Asam Timbal (Lead-Acid)?", "id": "Baterai Sekunder Murah Berat (Aki Mobil, UPS)." },
  { "en": "Apa Itu Kapasitas (Capacity) Baterai?", "id": "Jumlah Muatan (Energi) Tersimpan Diukur (Amper-Jam/Ah)." },
  { "en": "Apa Itu Peringkat C (C-Rate) Baterai?", "id": "Ukuran Arus Pengisian/Pelepasan Relatif Terhadap Kapasitas." },
  { "en": "Apa Arti 1C (1C Rate)?", "id": "Arus Mengisi Penuh Baterai Dalam Waktu Satu Jam." },
  { "en": "Apa Itu Siklus Hidup (Cycle Life) Baterai?", "id": "Jumlah Siklus Isi-Penuh Hingga Kapasitas Turun." },
  { "en": "Apa Itu DoD (Depth of Discharge)?", "id": "Persentase Kapasitas Baterai Yang Telah Digunakan." },
  { "en": "Apa Itu SoC (State of Charge)?", "id": "Persentase Sisa Kapasitas Baterai Yang Tersimpan." },
  { "en": "Apa Itu SoH (State of Health)?", "id": "Ukuran Kondisi Baterai (Kapasitas Saat Ini Dibanding Baru)." },
  { "en": "Apa Itu Efek Memori (Memory Effect)?", "id": "Fenomena (Baterai NiCd) Kehilangan Kapasitas (Jika Tidak Penuh)." },
  { "en": "Apa Itu Pelepasan Diri (Self-Discharge)?", "id": "Baterai Kehilangan Muatan Perlahan Meskipun Tidak Digunakan." },
  { "en": "Apa Itu BMS (Battery Management System)?", "id": "Sistem Elektronik Melindungi Mengelola Baterai (Li-ion)." },
  { "en": "Apa Fungsi BMS (Battery Management System)?", "id": "Proteksi (Overcharge, Over-discharge, Suhu), Penyeimbangan Sel." },
  { "en": "Apa Itu Penyeimbangan Sel (Cell Balancing)?", "id": "Fungsi BMS Menyamakan Tegangan Sel Baterai Seri." },
  { "en": "Apa Itu Pelarian Termal (Thermal Runaway) Baterai?", "id": "Reaksi Berantai Eksotermik Baterai Terbakar Meledak." },
  { "en": "Apa Itu Superkapasitor (Supercapacitor)?", "id": "Kapasitor Kepadatan Energi Sangat Tinggi (Celah Antara Baterai)." },
  { "en": "Apa Itu EDLC (Electric Double-Layer Capacitor)?", "id": "Nama Lain Superkapasitor (Menyimpan Muatan Fisik)." },
  { "en": "Apa Keunggulan Superkapasitor (Supercapacitor)?", "id": "Isi Ulang Sangat Cepat, Siklus Hidup Hampir Tak Terbatas." },
  { "en": "Apa Kelemahan Superkapasitor (Supercapacitor)?", "id": "Kepadatan Energi Jauh Lebih Rendah Dari Baterai." },
  { "en": "Apa Itu Energi Terbarukan (Renewable Energy)?", "id": "Sumber Energi Dari Proses Alam Berkelanjutan." },
  { "en": "Apa Itu Energi Surya (Solar Energy)?", "id": "Energi Yang Berasal Dari Radiasi Cahaya Matahari." },
  { "en": "Apa Itu Panel Surya (Solar Panel/Photovoltaic)?", "id": "Perangkat Mengubah Energi Cahaya Matahari Menjadi Listrik DC." },
  { "en": "Apa Itu Sel Surya (Solar Cell)?", "id": "Unit Dasar Semikonduktor Dalam Panel Surya." },
  { "en": "Apa Itu Efisiensi (Efficiency) Panel Surya?", "id": "Persentase Energi Cahaya Diubah Menjadi Energi Listrik." },
  { "en": "Apa Itu MPPT (Maximum Power Point Tracking)?", "id": "Algoritma Kontroler Mengambil Daya Maksimum Dari Panel Surya." },
  { "en": "Apa Itu Kontroler Pengisian Surya (Solar Charge Controller)?", "id": "Mengatur Pengisian Daya Dari Panel Surya Ke Baterai." },
  { "en": "Apa Beda MPPT (Maximum Power Point Tracking) Dan PWM (Pulse Width Modulation) Kontroler Surya?", "id": "MPPT Lebih Canggih Efisien, PWM Lebih Sederhana Murah." },
  { "en": "Apa Itu Inverter Surya (Solar Inverter)?", "id": "Mengubah Listrik DC Panel Surya Menjadi Listrik AC." },
  { "en": "Apa Itu Inverter On-Grid (Grid-Tied)?", "id": "Inverter Sinkron Dengan Jaringan Listrik PLN." },
  { "en": "Apa Itu Inverter Off-Grid (Stand-Alone)?", "id": "Inverter Sistem Mandiri (Membutuhkan Baterai)." },
  { "en": "Apa Itu Inverter Hibrida (Hybrid Inverter)?", "id": "Inverter Gabungan On-Grid Dan Off-Grid (Bisa Dengan Baterai)." },
  { "en": "Apa Itu Net Metering (Net Metering)?", "id": "Skema Ekspor Impor Listrik Surplus Ke Jaringan PLN." },
  { "en": "Apa Itu Energi Angin (Wind Energy)?", "id": "Energi Yang Berasal Dari Gerakan Udara Angin." },
  { "en": "Apa Itu Turbin Angin (Wind Turbine)?", "id": "Mesin Mengubah Energi Kinetik Angin Menjadi Listrik." },
  { "en": "Apa Itu HAWT (Horizontal Axis Wind Turbine)?", "id": "Turbin Angin Sumbu Horizontal Paling Umum (Baling-Baling)." },
  { "en": "Apa Itu VAWT (Vertical Axis Wind Turbine)?", "id": "Turbin Angin Sumbu Vertikal (Tidak Perlu Arah Angin)." },
  { "en": "Apa Itu Energi Air (Hydropower)?", "id": "Energi Yang Berasal Dari Gerakan Aliran Air." },
  { "en": "Apa Itu PLTA (Pembangkit Listrik Tenaga Air)?", "id": "Pembangkit Listrik Menggunakan Turbin Air Dan Bendungan." },
  { "en": "Apa Itu Energi Geotermal (Geothermal Energy)?", "id": "Energi Panas Yang Berasal Dari Dalam Bumi." },
  { "en": "Apa Itu Energi Biomassa (Biomass Energy)?", "id": "Energi Berasal Dari Bahan Organik (Kayu, Limbah)." },
  { "en": "Apa Itu Jaringan Cerdas (Smart Grid)?", "id": "Jaringan Listrik Modern Komunikasi Digital Dua Arah." },
  { "en": "Apa Itu Meteran Cerdas (Smart Meter)?", "id": "Meteran Listrik Digital Komunikasi Dua Arah." },
  { "en": "Apa Itu Respon Permintaan (Demand Response)?", "id": "Program Konsumen Mengurangi Beban Listrik Saat Puncak." },
  { "en": "Apa Itu Penyimpanan Energi (Energy Storage)?", "id": "Menyimpan Energi Listrik Untuk Digunakan Nanti (Baterai)." },
  { "en": "Apa Itu Distribusi Terdistribusi (Distributed Generation)?", "id": "Pembangkit Listrik Skala Kecil Dekat Titik Konsumsi (Surya Atap)." },
  { "en": "Apa Itu Microgrid (Microgrid)?", "id": "Jaringan Listrik Skala Kecil Lokal (Bisa Lepas Dari PLN)." },
  { "en": "Apa Itu Antena (Antenna)?", "id": "Perangkat Mengubah Sinyal Listrik Menjadi Gelombang Radio (Vice Versa)." },
  { "en": "Apa Itu Radiator (Radiator) Antena?", "id": "Elemen Konduktif Antena Yang Memancarkan Gelombang." },
  { "en": "Apa Itu Antena Dipol (Dipole Antenna)?", "id": "Antena Sederhana Terdiri Dari Dua Elemen Konduktor." },
  { "en": "Apa Itu Antena Monopol (Monopole Antenna)?", "id": "Antena Setengah Dipol Bekerja Di Atas Ground Plane." },
  { "en": "Apa Itu Ground Plane (Ground Plane)?", "id": "Permukaan Konduktif Bertindak Sebagai Reflektor (Bumi/Logam)." },
  { "en": "Apa Itu Penguatan (Gain) Antena?", "id": "Ukuran Kemampuan Antena Memfokuskan Sinyal Arah Tertentu." },
  { "en": "Apa Itu Direktifitas (Directivity) Antena?", "id": "Kemampuan Antena Memancarkan Energi Ke Satu Arah." },
  { "en": "Apa Itu Antena Isotropik (Isotropic Antenna)?", "id": "Antena Ideal Memancar Sama Kuat Ke Segala Arah (Gain 0 dBi)." },
  { "en": "Apa Itu Pola Radiasi (Radiation Pattern)?", "id": "Grafik 3D Kekuatan Sinyal Yang Dipancarkan Antena." },
  { "en": "Apa Itu Antena Omnidireksional (Omnidirectional)?", "id": "Antena Memancar Kuat Ke Segala Arah Horizontal (Bentuk Donat)." },
  { "en": "Apa Itu Antena Direksional (Directional)?", "id": "Antena Memfokuskan Pancaran Ke Satu Arah Tertentu (Yagi)." },
  { "en": "Apa Itu Antena Yagi (Yagi-Uda)?", "id": "Antena Direksional (TV Lama) Elemen Reflektor, Driven, Direktor." },
  { "en": "Apa Itu Antena Parabola (Parabolic Dish)?", "id": "Antena Reflektor Bentuk Piringan Gain Sangat Tinggi (Satelit)." },
  { "en": "Apa Itu Antena Patch (Patch Antenna)?", "id": "Antena Datar Dicetak Di PCB (GPS, Wi-Fi)." },
  { "en": "Apa Itu Polarisasi (Polarization) Antena?", "id": "Orientasi Medan Listrik Gelombang Radio (Vertikal/Horizontal)." },
  { "en": "Apa Itu Polarisasi Melingkar (Circular Polarization)?", "id": "Medan Listrik Berputar Saat Merambat (GPS, Satelit)." },
  { "en": "Apa Itu Impedansi (Impedance) Antena?", "id": "Impedansi Input Antena Pada Titik Umpan (Matching)." },
  { "en": "Apa Itu SWR (Standing Wave Ratio)?", "id": "Rasio Gelombang Berdiri Ukuran Kecocokan Impedansi." },
  { "en": "Apa Kepanjangan SWR (Standing Wave Ratio)?", "id": "Rasio Gelombang Berdiri." },
  { "en": "Apa Arti SWR (Standing Wave Ratio) 1:1?", "id": "Kecocokan Impedansi Sempurna (Tidak Ada Pantulan)." },
  { "en": "Apa Itu Balun (Balun)?", "id": "Komponen (Trafo) Menghubungkan (Saluran Seimbang) Ke (Tak Seimbang)." },
  { "en": "Apa Fungsi Balun (Balanced-to-Unbalanced)?", "id": "Mencocokkan (Kabel Coaxial Tak Seimbang) Ke (Antena Dipol Seimbang)." },
  { "en": "Apa Itu Garis Umpan (Feedline)?", "id": "Kabel Transmisi Menghubungkan Radio Ke Antena." },
  { "en": "Apa Itu Kabel Koaksial (Coaxial Cable)?", "id": "Kabel Transmisi (Inti Konduktor) Dikelilingi (Pelindung Konduktif)." },
  { "en": "Apa Itu Impedansi Saluran Transmisi?", "id": "Impedansi Karakteristik Kabel Koaksial Atau Twisted Pair." },
  { "en": "Apa Itu Kabel Twisted Pair (Pasangan Terpilin)?", "id": "Dua Kabel Tembaga Diisolasi Yang Saling Melilit." },
  { "en": "Mengapa Kabel Twisted Pair (Pasangan Terpilin) Dililit?", "id": "Untuk Mengurangi Interferensi Elektromagnetik EMI Dan Crosstalk." },
  { "en": "Apa Itu UTP (Unshielded Twisted Pair)?", "id": "Kabel Pasangan Terpilin Tanpa Lapisan Pelindung Eksternal." },
  { "en": "Apa Itu STP (Shielded Twisted Pair)?", "id": "Kabel Pasangan Terpilin Dengan Lapisan Pelindung Foil." },
  { "en": "Apa Itu Kabel Kategori 5e (Cat 5e)?", "id": "Kabel UTP Standar Mendukung Hingga 1 Gigabit Per Detik." },
  { "en": "Apa Itu Kabel Kategori 6 (Cat 6)?", "id": "Kabel UTP Performa Lebih Tinggi Mengurangi Crosstalk." },
  { "en": "Apa Itu Konektor RJ45 (Registered Jack 45)?", "id": "Konektor Standar Delapan Pin Untuk Kabel Ethernet." },
  { "en": "Apa Itu Standar Pengkabelan T568A?", "id": "Standar Urutan Warna Kabel Jaringan RJ45." },
  { "en": "Apa Itu Standar Pengkabelan T568B?", "id": "Standar Urutan Warna Kabel Jaringan RJ45 Paling Umum." },
  { "en": "Apa Itu Kabel Straight-Through (Lurus)?", "id": "Urutan Pin Ujung Satu Dan Ujung Dua Sama T568B." },
  { "en": "Kapan Kabel Straight-Through (Lurus) Digunakan?", "id": "Menghubungkan Perangkat Berbeda PC Ke Switch." },
  { "en": "Apa Itu Kabel Crossover (Silang)?", "id": "Urutan Pin Ujung Satu T568A Ujung Dua T568B." },
  { "en": "Kapan Kabel Crossover (Silang) Digunakan?", "id": "Menghubungkan Perangkat Sejenis PC Ke PC Switch Ke Switch." },
  { "en": "Apa Itu PoE (Power over Ethernet)?", "id": "Menyalurkan Daya Listrik DC Melalui Kabel Jaringan Ethernet." },
  { "en": "Apa Aplikasi PoE (Power over Ethernet)?", "id": "Kamera IP, Titik Akses Wi-Fi, Telepon VoIP." },
  { "en": "Apa Itu Switch (Saklar) PoE (Power over Ethernet)?", "id": "Switch Jaringan Yang Menyediakan Daya PoE Langsung." },
  { "en": "Apa Itu Injektor (Injector) PoE (Power over Ethernet)?", "id": "Adaptor Menambahkan Daya PoE Ke Kabel Jaringan Biasa." },
  { "en": "Apa Itu Splitter (Pemisah) PoE (Power over Ethernet)?", "id": "Memisahkan Data Dan Daya Listrik Di Sisi Perangkat." },
  { "en": "Apa Itu Ethernet (Ethernet)?", "id": "Teknologi Jaringan Kabel LAN Paling Dominan Saat Ini." },
  { "en": "Apa Itu Fast Ethernet?", "id": "Standar Ethernet Dengan Kecepatan 100 Megabit Per Detik." },
  { "en": "Apa Itu Gigabit Ethernet?", "id": "Standar Ethernet Dengan Kecepatan 1000 Megabit Per Detik." },
  { "en": "Apa Itu Alamat MAC (Media Access Control)?", "id": "Alamat Fisik Unik 48-bit Setiap Perangkat Jaringan." },
  { "en": "Apa Itu Bingkai (Frame) Ethernet?", "id": "Unit Data Yang Dikirim Pada Lapisan Data Link." },
  { "en": "Apa Itu CSMA/CD (Carrier Sense Multiple Access)?", "id": "Metode Akses Ethernet Lama Mendeteksi Tabrakan." },
  { "en": "Apa Itu Mode Full-Duplex (Dupleks Penuh)?", "id": "Komunikasi Dapat Mengirim Dan Menerima Data Bersamaan." },
  { "en": "Apa Itu Mode Half-Duplex (Setengah Dupleks)?", "id": "Komunikasi Hanya Dapat Mengirim Atau Menerima Bergantian." },
  { "en": "Apa Itu Negosiasi Otomatis (Auto-Negotiation)?", "id": "Fitur Perangkat Ethernet Otomatis Menentukan Kecepatan Dupleks." },
  { "en": "Apa Itu VLAN (Virtual LAN)?", "id": "Jaringan LAN Virtual Membagi Jaringan Fisik Logis." },
  { "en": "Apa Fungsi VLAN (Virtual LAN)?", "id": "Meningkatkan Keamanan Mengisolasi Lalu Lintas Jaringan." },
  { "en": "Apa Itu Port Trunk (Trunk Port) VLAN?", "id": "Port Switch Yang Membawa Lalu Lintas Banyak VLAN." },
  { "en": "Apa Itu Port Akses (Access Port) VLAN?", "id": "Port Switch Yang Hanya Milik Satu VLAN." },
  { "en": "Apa Itu Protokol 802.1Q (802.1Q)?", "id": "Standar Penandaan (Tagging) Frame Ethernet Untuk VLAN." },
  { "en": "Apa Itu Spanning Tree Protocol (STP)?", "id": "Protokol Mencegah Loop Jaringan Pada Switch Redundan." },
  { "en": "Apa Itu Loop Jaringan (Network Loop)?", "id": "Kondisi Jaringan Redundan Menyebabkan Badai Siaran." },
  { "en": "Apa Itu Badai Siaran (Broadcast Storm)?", "id": "Lalu Lintas Siaran Berputar Tak Henti Di Jaringan Loop." },
  { "en": "Apa Itu Agregasi Tautan (Link Aggregation/LAG)?", "id": "Menggabungkan Beberapa Port Fisik Menjadi Satu Tautan Logis." },
  { "en": "Apa Fungsi Agregasi Tautan (Link Aggregation)?", "id": "Meningkatkan Bandwidth Dan Redundansi Antar Switch." },
  { "en": "Apa Itu Protokol LACP (Link Aggregation Control Protocol)?", "id": "Protokol Otomatis Mengelola Agregasi Tautan." },
  { "en": "Apa Itu Kualitas Layanan (Quality of Service/QoS)?", "id": "Memberi Prioritas Lalu Lintas Jaringan (Suara, Video)." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol)?", "id": "Protokol Memberi Alamat IP Otomatis Ke Klien." },
  { "en": "Apa Itu DNS (Domain Name System)?", "id": "Protokol Menerjemahkan Nama Domain Menjadi Alamat IP." },
  { "en": "Apa Itu ARP (Address Resolution Protocol)?", "id": "Protokol Memetakan Alamat IP Ke Alamat MAC Di LAN." },
  { "en": "Apa Itu ICMP (Internet Control Message Protocol)?", "id": "Protokol Pesan Kontrol Jaringan (Digunakan Ping, Traceroute)." },
  { "en": "Apa Itu TCP (Transmission Control Protocol)?", "id": "Protokol Transport Andal Berorientasi Koneksi (Nomor Urut, ACK)." },
  { "en": "Apa Itu UDP (User Datagram Protocol)?", "id": "Protokol Transport Cepat Tidak Andal (Tanpa Koneksi)." },
  { "en": "Apa Itu Jabat Tangan Tiga Arah (Three-Way Handshake) TCP?", "id": "Proses (SYN, SYN-ACK, ACK) Memulai Koneksi TCP." },
  { "en": "Apa Itu Jendela Geser (Sliding Window) TCP?", "id": "Mekanisme Kontrol Aliran (Flow Control) TCP." },
  { "en": "Apa Itu Kontrol Kemacetan (Congestion Control) TCP?", "id": "Mekanisme TCP Mengurangi Laju Kirim Saat Jaringan Padat." },
  { "en": "Apa Itu Nomor Port (Port Number)?", "id": "Alamat Logis Mengidentifikasi Aplikasi Di Lapisan Transport." },
  { "en": "Apa Itu Socket (Soket) Jaringan?", "id": "Kombinasi Alamat IP Dan Nomor Port (Endpoint Komunikasi)." },
  { "en": "Apa Itu Server (Server)?", "id": "Komputer Menyediakan Layanan (Web, File) Di Jaringan." },
  { "en": "Apa Itu Klien (Client)?", "id": "Komputer Meminta Layanan Dari Server." },
  { "en": "Apa Itu Server Web (Web Server)?", "id": "Perangkat Lunak Melayani Permintaan Halaman Web (HTTP)." },
  { "en": "Apa Itu HTTP (Hypertext Transfer Protocol)?", "id": "Protokol Lapisan Aplikasi Untuk World Wide Web." },
  { "en": "Apa Itu HTTPS (HTTP Secure)?", "id": "Versi Aman HTTP Menggunakan Enkripsi SSL TLS." },
  { "en": "Apa Itu SSL/TLS (Secure Sockets Layer)?", "id": "Protokol Enkripsi Kriptografi Untuk Keamanan Jaringan." },
  { "en": "Apa Itu Sertifikat SSL (SSL Certificate)?", "id": "Sertifikat Digital Memverifikasi Identitas Situs Web (HTTPS)." },
  { "en": "Apa Itu Otoritas Sertifikat (Certificate Authority/CA)?", "id": "Organisasi Terpercaya Menerbitkan Sertifikat SSL." },
  { "en": "Apa Itu Enkripsi (Encryption)?", "id": "Proses Mengubah Data Menjadi Kode Rahasia (Ciphertext)." },
  { "en": "Apa Itu Dekripsi (Decryption)?", "id": "Proses Mengembalikan Ciphertext Menjadi Data Asli (Plaintext)." },
  { "en": "Apa Itu Kunci Simetris (Symmetric Key)?", "id": "Satu Kunci Rahasia Sama Digunakan Enkripsi Dekripsi." },
  { "en": "Apa Itu Kunci Asimetris (Asymmetric Key)?", "id": "Sepasang Kunci (Publik Dan Privat) Digunakan Enkripsi Dekripsi." },
  { "en": "Apa Itu Kunci Publik (Public Key)?", "id": "Kunci Asimetris Boleh Dibagikan Untuk Enkripsi." },
  { "en": "Apa Itu Kunci Privat (Private Key)?", "id": "Kunci Asimetris Harus Dirahasikan Untuk Dekripsi." },
  { "en": "Apa Itu Tanda Tangan Digital (Digital Signature)?", "id": "Membuktikan Keaslian Integritas Data Menggunakan Kunci Privat." },
  { "en": "Apa Itu Fungsi Hash (Hash Function)?", "id": "Algoritma Menghasilkan Sidik Jari Digital Ukuran Tetap." },
  { "en": "Apa Sifat Fungsi Hash?", "id": "Satu Arah (Irreversible) Dan Tahan Tabrakan." },
  { "en": "Apa Itu SHA-256 (Secure Hash Algorithm 256-bit)?", "id": "Algoritma Fungsi Hash Kriptografi Populer." },
  { "en": "Apa Itu Firewall (Firewall)?", "id": "Sistem Keamanan Jaringan Memonitor Menyaring Lalu Lintas." },
  { "en": "Apa Itu Firewall Stateful (Stateful)?", "id": "Firewall Melacak Status Koneksi Aktif." },
  { "en": "Apa Itu Firewall Stateless (Stateless)?", "id": "Firewall Memeriksa Paket Individual Tanpa Konteks Koneksi." },
  { "en": "Apa Itu Firewall Aplikasi Web (WAF)?", "id": "Firewall Khusus Melindungi Aplikasi Web (HTTP) Dari Serangan." },
  { "en": "Apa Itu VPN (Virtual Private Network)?", "id": "Membuat Terowongan Koneksi Aman Terenkripsi Lewat Internet." },
  { "en": "Apa Itu Protokol Tunneling (Tunneling Protocol)?", "id": "Membungkus Paket Data Dalam Paket Lain (Contoh: PPTP, L2TP)." },
  { "en": "Apa Itu IPsec (Internet Protocol Security)?", "id": "Rangkaian Protokol Keamanan Mengenkripsi Paket IP." },
  { "en": "Apa Itu IDS (Intrusion Detection System)?", "id": "Sistem Mendeteksi Aktivitas Jaringan Mencurigakan (Alarm)." },
  { "en": "Apa Itu IPS (Intrusion Prevention System)?", "id": "Sistem IDS Yang Juga Aktif Memblokir Ancaman." },
  { "en": "Apa Itu Honeypot (Honeypot)?", "id": "Sistem Umpan Dirancang Menarik Menjebak Penyerang Siber." },
  { "en": "Apa Itu Malware (Malware)?", "id": "Perangkat Lunak Berbahaya (Virus, Worm, Trojan, Ransomware)." },
  { "en": "Apa Itu Virus (Virus)?", "id": "Malware Menempel Program Lain Membutuhkan Eksekusi Manusia." },
  { "en": "Apa Itu Worm (Cacing)?", "id": "Malware Mandiri Menyebar Otomatis Antar Jaringan." },
  { "en": "Apa Itu Trojan (Trojan Horse)?", "id": "Malware Menyamar Sebagai Program Legal/Berguna." },
  { "en": "Apa Itu Ransomware (Ransomware)?", "id": "Malware Mengenkripsi File Korban Dan Meminta Tebusan." },
  { "en": "Apa Itu Spyware (Spyware)?", "id": "Malware Diam-Diam Memata-Matai Aktivitas Pengguna." },
  { "en": "Apa Itu Adware (Adware)?", "id": "Perangkat Lunak Menampilkan Iklan Yang Tidak Diinginkan." },
  { "en": "Apa Itu Phishing (Phishing)?", "id": "Penipuan Email Situs Web Palsu Mencuri Kredensial." },
  { "en": "Apa Itu Spear Phishing (Spear Phishing)?", "id": "Phishing Yang Sangat Tertarget Ke Individu Tertentu." },
  { "en": "Apa Itu Serangan DDoS (Distributed Denial of Service)?", "id": "Membanjiri Target Dengan Lalu Lintas Dari Banyak Sumber." },
  { "en": "Apa Itu Botnet (Botnet)?", "id": "Jaringan Komputer Terinfeksi (Zombie) Dikendalikan Jarak Jauh." },
  { "en": "Apa Itu Serangan Man-in-the-Middle (MITM)?", "id": "Penyerang Menyadap Komunikasi Antara Dua Pihak." },
  { "en": "Apa Itu Injeksi SQL (SQL Injection)?", "id": "Serangan Memasukkan Kode SQL Berbahaya Ke Formulir Web." },
  { "en": "Apa Itu Cross-Site Scripting (XSS)?", "id": "Serangan Memasukkan Skrip Berbahaya Ke Situs Web Sah." },
  { "en": "Apa Itu Zero-Day Exploit (Eksploitasi Hari Nol)?", "id": "Serangan Mengeksploitasi Kerentanan Yang Belum Diketahui Vendor." },
  { "en": "Apa Itu Patch (Patch) Keamanan?", "id": "Pembaruan Perangkat Lunak Memperbaiki Kerentanan Keamanan." },
  { "en": "Apa Itu Autentikasi (Authentication)?", "id": "Proses Verifikasi Identitas Pengguna (Siapa Anda)." },
  { "en": "Apa Itu Otorisasi (Authorization)?", "id": "Proses Pemberian Hak Akses (Apa Yang Boleh Anda Lakukan)." },
  { "en": "Apa Itu Autentikasi Dua Faktor (2FA)?", "id": "Autentikasi Dua Lapisan (Password Dan Kode OTP)." },
  { "en": "Apa Itu OTP (One-Time Password)?", "id": "Kata Sandi Dinamis Yang Hanya Berlaku Sekali." },
  { "en": "Apa Itu Biometrik (Biometrics)?", "id": "Autentikasi Menggunakan Ciri Fisik (Sidik Jari, Wajah)." },
  { "en": "Apa Itu Kerberos (Kerberos)?", "id": "Protokol Autentikasi Jaringan Menggunakan Tiket Terenkripsi." },
  { "en": "Apa Itu LDAP (Lightweight Directory Access Protocol)?", "id": "Protokol Mengakses Mengelola Layanan Direktori (Informasi Pengguna)." },
  { "en": "Apa Itu Active Directory (AD)?", "id": "Layanan Direktori Microsoft Mengelola Pengguna Dan Komputer Jaringan." },
  { "en": "Apa Itu Domain Controller (DC)?", "id": "Server Menjalankan Active Directory (Autentikasi Pengguna)." },
  { "en": "Apa Itu Group Policy (GPO)?", "id": "Fitur AD Mengatur Kebijakan Pengaturan Pengguna Komputer." },
  { "en": "Apa Itu Unit Organisasi (Organizational Unit/OU)?", "id": "Kontainer Dalam AD Mengelompokkan Objek (Pengguna, Komputer)." },
  { "en": "Apa Itu LDAP (Lightweight Directory Access Protocol)?", "id": "Protokol Aplikasi Mengakses Dan Mengelola Layanan Direktori." },
  { "en": "Apa Itu Kerberos (Kerberos)?", "id": "Protokol Autentikasi Jaringan Default Di Active Directory." },
  { "en": "Apa Itu Tiket (Ticket) Kerberos?", "id": "Token Kriptografi Membuktikan Identitas Pengguna Ke Layanan." },
  { "en": "Apa Itu RADIUS (Remote Authentication Dial-In User Service)?", "id": "Protokol Jaringan Autentikasi Otorisasi Akuntansi Terpusat." },
  { "en": "Apa Aplikasi RADIUS (Remote Authentication Dial-In User Service)?", "id": "Autentikasi Pengguna Jaringan Wi-Fi (WPA2-Enterprise) Dan VPN." },
  { "en": "Apa Itu TACACS+ (Terminal Access Controller Access-Control System Plus)?", "id": "Protokol Autentikasi Cisco (Mirip RADIUS) (Manajemen Perangkat)." },
  { "en": "Apa Itu Sertifikat Digital (Digital Certificate)?", "id": "File Elektronik Mengikat Identitas Dengan Kunci Publik." },
  { "en": "Apa Itu Otoritas Sertifikat (Certificate Authority/CA)?", "id": "Entitas Terpercaya Menerbitkan Dan Menandatangani Sertifikat." },
  { "en": "Apa Itu Infrastruktur Kunci Publik (PKI)?", "id": "Sistem Membuat Mengelola Mendistribusikan Sertifikat Digital." },
  { "en": "Apa Kepanjangan PKI (Public Key Infrastructure)?", "id": "Infrastruktur Kunci Publik." },
  { "en": "Apa Itu Daftar Pencabutan Sertifikat (CRL)?", "id": "Daftar Sertifikat Digital Yang Tidak Berlaku Lagi (Dicabut)." },
  { "en": "Apa Kepanjangan CRL (Certificate Revocation List)?", "id": "Daftar Pencabutan Sertifikat." },
  { "en": "Apa Itu OCSP (Online Certificate Status Protocol)?", "id": "Protokol Internet Memeriksa Status Sertifikat (Valid/Dicabut)." },
  { "en": "Apa Itu Enkripsi Kunci Simetris?", "id": "Satu Kunci Rahasia Sama Digunakan Enkripsi Dekripsi." },
  { "en": "Apa Contoh Algoritma Simetris?", "id": "AES (Advanced Encryption Standard), DES (Data Encryption Standard), 3DES." },
  { "en": "Apa Itu Enkripsi Kunci Asimetris?", "id": "Sepasang Kunci (Publik Dan Privat) Digunakan Enkripsi Dekripsi." },
  { "en": "Apa Contoh Algoritma Asimetris?", "id": "RSA (Rivest-Shamir-Adleman), ECC (Elliptic Curve Cryptography)." },
  { "en": "Apa Itu Pertukaran Kunci Diffie-Hellman?", "id": "Metode Kriptografi Aman Bertukar Kunci Simetris." },
  { "en": "Apa Itu Tanda Tangan Digital (Digital Signature)?", "id": "Validasi Keaslian Integritas Data Menggunakan Kunci Privat." },
  { "en": "Apa Itu Fungsi Hash Kriptografi?", "id": "Algoritma Satu Arah Menghasilkan Sidik Jari Data Unik." },
  { "en": "Apa Contoh Algoritma Hash?", "id": "SHA-256 (Secure Hash Algorithm 256-bit), MD5 (Message Digest 5)." },
  { "en": "Apa Itu Serangan Tabrakan (Collision Attack)?", "id": "Menemukan Dua Input Berbeda Menghasilkan Hash Yang Sama." },
  { "en": "Apa Itu Serangan Ulang Tahun (Birthday Attack)?", "id": "Teknik Serangan Probabilitas Menemukan Tabrakan Hash." },
  { "en": "Apa Itu Salt (Garam) Kriptografi?", "id": "Data Acak Unik Ditambahkan Sebelum Proses Hash Password." },
  { "en": "Mengapa Menggunakan Salt (Garam) Hash?", "id": "Mencegah Serangan Tabel Pelangi (Rainbow Table Attack)." },
  { "en": "Apa Itu Tabel Pelangi (Rainbow Table)?", "id": "Tabel Hash Yang Sudah Dihitung Sebelumnya (Membobol Password)." },
  { "en": "Apa Itu Kriptanalisis (Cryptanalysis)?", "id": "Ilmu Menganalisis Dan Memecahkan Kode Sandi Kriptografi." },
  { "en": "Apa Itu Serangan Brute-Force (Brute-Force Attack)?", "id": "Mencoba Semua Kemungkinan Kombinasi Kunci Atau Password." },
  { "en": "Apa Itu Analisis Frekuensi (Frequency Analysis)?", "id": "Kriptanalisis Klasik Menghitung Frekuensi Huruf (Cipherteks)." },
  { "en": "Apa Itu Steganografi (Steganography)?", "id": "Seni Menyembunyikan Pesan Rahasia Dalam Media Lain (Gambar)." },
  { "en": "Apa Beda Kriptografi Dan Steganografi?", "id": "Kriptografi (Pesan Acak), Steganografi (Pesan Tersembunyi)." },
  { "en": "Apa Itu Kuantum (Quantum) Fisika?", "id": "Fisika Benda Sangat Kecil (Skala Atom Subatom)." },
  { "en": "Apa Itu Qubit (Quantum Bit)?", "id": "Unit Dasar Informasi Kuantum (Bisa 0, 1, Keduanya)." },
  { "en": "Apa Itu Superposisi (Superposition) Kuantum?", "id": "Kemampuan Qubit Berada Dalam Keadaan 0 Dan 1 Bersamaan." },
  { "en": "Apa Itu Keterkaitan (Entanglement) Kuantum?", "id": "Koneksi Dua Qubit (Status Saling Terkait) Meski Terpisah Jauh." },
  { "en": "Apa Itu Komputasi Kuantum (Quantum Computing)?", "id": "Komputasi Menggunakan Prinsip Mekanika Kuantum (Superposisi)." },
  { "en": "Apa Itu Algoritma Shor (Shor's Algorithm)?", "id": "Algoritma Kuantum (Memfaktorkan) Bilangan Besar (Ancaman RSA)." },
  { "en": "Apa Itu Algoritma Grover (Grover's Algorithm)?", "id": "Algoritma Kuantum (Pencarian) Data Tak Terstruktur (Cepat)." },
  { "en": "Apa Itu Dekoherensi (Decoherence) Kuantum?", "id": "Hilangnya Sifat Kuantum (Superposisi) Akibat Gangguan Lingkungan." },
  { "en": "Apa Tantangan Terbesar Komputasi Kuantum?", "id": "Menjaga Koherensi Qubit (Mengatasi Dekoherensi)." },
  { "en": "Apa Itu Kriptografi Kuantum (Quantum Cryptography)?", "id": "Menggunakan Prinsip Kuantum (Foton) Untuk Keamanan Komunikasi." },
  { "en": "Apa Itu Distribusi Kunci Kuantum (QKD)?", "id": "Metode (Aman) Berbagi Kunci Enkripsi (Berbasis Kuantum)." },
  { "en": "Apa Kepanjangan QKD (Quantum Key Distribution)?", "id": "Distribusi Kunci Kuantum." },
  { "en": "Apa Itu Protokol BB84 (Protokol Kuantum)?", "id": "Protokol (QKD) Pertama Menggunakan Polarisasi Foton." },
  { "en": "Apa Itu Kriptografi Pasca-Kuantum (PQC)?", "id": "Algoritma (Kriptografi Klasik) Yang (Diyakini) Aman (Dari Serangan Kuantum)." },
  { "en": "Apa Kepanjangan PQC (Post-Quantum Cryptography)?", "id": "Kriptografi Pasca-Kuantum." },
  { "en": "Apa Itu Elektronika Kuantum (Quantum Electronics)?", "id": "Studi (Efek Kuantum) Pada (Perilaku) Elektron (Laser, Semikonduktor)." },
  { "en": "Apa Itu Efek Terowongan (Tunneling Effect)?", "id": "Partikel (Kuantum) Menembus (Penghalang) Potensial (Energi)." },
  { "en": "Apa Itu Dioda Terowongan (Tunnel Diode/Esaki Diode)?", "id": "Dioda (Menggunakan) Efek Terowongan (Resistansi Negatif)." },
  { "en": "Apa Itu Mikroskop Terowongan Pindai (STM)?", "id": "Mikroskop (Resolusi Atom) Menggunakan (Arus) Terowongan Kuantum." },
  { "en": "Apa Kepanjangan STM (Scanning Tunneling Microscope)?", "id": "Mikroskop Terowongan Pindai." },
  { "en": "Apa Itu Titik Kuantum (Quantum Dot)?", "id": "Nanokristal (Semikonduktor) Sifat (Optik) Tergantung Ukuran." },
  { "en": "Apa Aplikasi Titik Kuantum (Quantum Dot)?", "id": "Layar Tampilan (TV QLED), Pencitraan Medis, Sel Surya." },
  { "en": "Apa Itu Sumur Kuantum (Quantum Well)?", "id": "Struktur (Semikonduktor Tipis) Menjebak (Partikel) Satu Dimensi." },
  { "en": "Apa Itu Kawat Kuantum (Quantum Wire)?", "id": "Struktur (Semikonduktor) Menjebak (Partikel) Dua Dimensi." },
  { "en": "Apa Itu Efek Hall Kuantum (Quantum Hall Effect)?", "id": "Efek (Kuantum) Resistansi Hall (Terkuantisasi) Di Suhu Dingin." },
  { "en": "Apa Itu Efek Hall Kuantum Spin (Quantum Spin Hall)?", "id": "Material (Isolator Topologis) Konduksi (Spin) Di Tepi." },
  { "en": "Apa Itu Isolator Topologis (Topological Insulator)?", "id": "Material (Isolator) Di Dalam, (Konduktor) Di Permukaan." },
  { "en": "Apa Itu Spintronik (Spintronics)?", "id": "Elektronik (Berbasis) Sifat (Spin) Elektron (Bukan Muatan)." },
  { "en": "Apa Itu GMR (Giant Magnetoresistance)?", "id": "Efek (Perubahan Resistansi) Besar (Akibat Medan Magnet) (Head HDD)." },
  { "en": "Apa Kepanjangan GMR (Giant Magnetoresistance)?", "id": "Magnetoresistansi Raksasa." },
  { "en": "Apa Itu MRAM (Magnetoresistive RAM)?", "id": "Memori (Non-Volatil) Menyimpan (Data) Menggunakan (Orientasi) Spin." },
  { "en": "Apa Itu Sirkuit Logika CMOS (Complementary MOS)?", "id": "Logika (Digital) Menggunakan (Pasangan) Transistor PMOS Dan NMOS." },
  { "en": "Apa Keunggulan Logika CMOS?", "id": "Konsumsi Daya (Statis) Sangat Rendah." },
  { "en": "Apa Itu Inverter CMOS (Inverter CMOS)?", "id": "Gerbang (NOT) Dasar (Satu PMOS, Satu NMOS)." },
  { "en": "Apa Itu Gerbang NAND (NAND Gate) CMOS?", "id": "Dua (PMOS Paralel) Di Atas, Dua (NMOS Seri) Di Bawah." },
  { "en": "Apa Itu Gerbang NOR (NOR Gate) CMOS?", "id": "Dua (PMOS Seri) Di Atas, Dua (NMOS Paralel) Di Bawah." },
  { "en": "Apa Itu Gerbang Transmisi (Transmission Gate) CMOS?", "id": "Saklar (Analog) Elektronik (Satu PMOS, Satu NMOS) Paralel." },
  { "en": "Apa Itu Logika Pass-Transistor (Pass-Transistor Logic)?", "id": "Logika (Menggunakan) Transistor (Hanya NMOS) Sebagai Saklar." },
  { "en": "Apa Kelemahan Logika Pass-Transistor?", "id": "Degradasi (Tegangan) Sinyal (Tidak Bisa Melewatkan '1' Penuh)." },
  { "en": "Apa Itu Logika Dinamis (Dynamic Logic)?", "id": "Logika (CMOS) Menggunakan (Sinyal Clock) Mengurangi Jumlah Transistor." },
  { "en": "Apa Itu Logika Domino (Domino Logic)?", "id": "Tipe (Logika Dinamis) (Output Dihubungkan) Ke Inverter." },
  { "en": "Apa Itu Fan-In (Fan-In) Gerbang Logika?", "id": "Jumlah (Input) Maksimum (Yang Dimiliki) Gerbang Logika." },
  { "en": "Apa Itu Fan-Out (Fan-Out) Gerbang Logika?", "id": "Jumlah (Input Gerbang Lain) Yang (Dapat Digerakkan) Output." },
  { "en": "Apa Itu Margin Derau (Noise Margin)?", "id": "Batas (Tegangan Noise) Yang (Dapat Ditoleransi) Gerbang." },
  { "en": "Apa Itu VIL (Voltage Input Low)?", "id": "Tegangan (Input) Maksimum (Yang Dianggap) Logika '0' (Rendah)." },
  { "en": "Apa Itu VIH (Voltage Input High)?", "id": "Tegangan (Input) Minimum (Yang Dianggap) Logika '1' (Tinggi)." },
  { "en": "Apa Itu VOL (Voltage Output Low)?", "id": "Tegangan (Output) Maksimum (Saat Mengeluarkan) Logika '0' (Rendah)." },
  { "en": "Apa Itu VOH (Voltage Output High)?", "id": "Tegangan (Output) Minimum (Saat Mengeluarkan) Logika '1' (Tinggi)." },
  { "en": "Apa Itu Arus Bocor (Leakage Current)?", "id": "Arus (Kecil) Yang (Tetap Mengalir) Saat Transistor (Off)." },
  { "en": "Apa Itu Disipasi Daya Statis (Static Power)?", "id": "Daya (Hilang) Akibat (Arus Bocor) Saat (Sirkuit) Diam." },
  { "en": "Apa Itu Disipasi Daya Dinamis (Dynamic Power)?", "id": "Daya (Hilang) Akibat (Pengisian Kapasitor) Saat (Switching)." },
  { "en": "Apa Rumus Daya Dinamis (P_dyn)?", "id": "Proporsional (Kapasitansi) C, (Tegangan) V-Kuadrat, (Frekuensi) F." },
  { "en": "Apa Itu Penurunan Skala (Scaling) CMOS?", "id": "Proses (Mengecilkan) Ukuran (Transistor) (Hukum Moore)." },
  { "en": "Apa Itu Efek Saluran Pendek (Short-Channel Effect)?", "id": "Masalah (Transistor) Akibat (Ukuran Channel) Terlalu Pendek." },
  { "en": "Apa Itu FinFET (Fin Field-Effect Transistor)?", "id": "Arsitektur (Transistor 3D) (Gate Mengelilingi) Saluran (Fin)." },
  { "en": "Mengapa Beralih Ke FinFET?", "id": "Mengurangi (Efek Saluran Pendek) Dan (Arus Bocor)." },
  { "en": "Apa Itu GAAFET (Gate-All-Around FET)?", "id": "Arsitektur (Transistor) (Gate Mengelilingi) Saluran (Sepenuhnya)." },
  { "en": "Apa Itu Desain VLSI (Very Large Scale Integration)?", "id": "Proses (Desain) Sirkuit Terpadu (Sangat Kompleks)." },
  { "en": "Apa Itu HDL (Hardware Description Language)?", "id": "Bahasa (Deskripsi) Perangkat Keras (VHDL, Verilog)." },
  { "en": "Apa Itu VHDL (VHSIC Hardware Description Language)?", "id": "Bahasa (Standar IEEE) Deskripsi Perangkat Keras." },
  { "en": "Apa Itu Verilog (Verilog)?", "id": "Bahasa (Alternatif) Deskripsi Perangkat Keras (Mirip C)." },
  { "en": "Apa Itu RTL (Register-Transfer Level)?", "id": "Level (Abstraksi Desain) Menggambarkan (Aliran Data) Antar Register." },
  { "en": "Apa Itu Sintesis (Synthesis) Logika?", "id": "Proses (Kompilasi) Kode (RTL/HDL) Menjadi (Gerbang Logika)." },
  { "en": "Apa Itu Penempatan Dan Perutean (Place and Route)?", "id": "Proses (Desain Fisik) Menempatkan (Gerbang) Merutekan (Kabel)." },
  { "en": "Apa Itu FPGA (Field-Programmable Gate Array)?", "id": "Chip (Dapat Diprogram) (Berisi Blok Logika) Dan (Interkoneksi)." },
  { "en": "Apa Itu Blok Logika (Logic Block) FPGA?", "id": "Unit (Dasar) FPGA (Berisi LUT Dan Flip-Flop)." },
  { "en": "Apa Itu LUT (Look-Up Table) FPGA?", "id": "Memori (Kecil) Mengimplementasikan (Fungsi Logika) Kombinasional." },
  { "en": "Apa Itu CPLD (Complex Programmable Logic Device)?", "id": "Perangkat (Logika Terprogram) Lebih (Sederhana) Dari FPGA." },
  { "en": "Apa Itu ASIC (Application-Specific Integrated Circuit)?", "id": "Chip (Didesain) Khusus (Hanya Untuk) Satu Aplikasi (Kinerja Tinggi)." },
  { "en": "Apa Beda FPGA (Field-Programmable Gate Array) Dan ASIC (Application-Specific Integrated Circuit)?", "id": "FPGA (Dapat Diprogram Ulang), ASIC (Permanen, Cepat, Murah Massal)." }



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
