# Muhammad-Dwi-Adi-Pangestu
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Biodata - Muhammad Dwi Adi Pangestu</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root {
            --bg-color: #ffffff;
            --section-bg: #f8fafc;
            --card-bg: #ffffff; 
            --text-main: #1e293b;
            --text-muted: #64748b;
            --accent: #0ea5e9; /* Biru cerah elegan */
            --accent-hover: #0284c7;
            --border-color: #e2e8f0;
            --font-family: 'Poppins', sans-serif;
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            text-decoration: none;
            list-style: none;
        }

        html { scroll-behavior: smooth; }

        body {
            font-family: var(--font-family);
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .section-title {
            text-align: center;
            font-size: 32px;
            margin-bottom: 50px;
            font-weight: 700;
        }

        .section-title span {
            border-bottom: 3px solid var(--accent);
            padding-bottom: 5px;
        }

        .btn {
            display: inline-block;
            padding: 10px 25px;
            background-color: transparent;
            color: var(--accent);
            border: 2px solid var(--accent);
            border-radius: 50px;
            font-weight: 600;
            transition: var(--transition);
            cursor: pointer;
            margin-top: 15px;
        }

        .btn:hover {
            background-color: var(--accent);
            color: #ffffff;
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(14, 165, 233, 0.2);
        }

        /* --- NAVIGASI --- */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            background-color: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid var(--border-color);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 70px;
        }

        .logo { font-size: 22px; font-weight: 700; letter-spacing: 1px;}
        .logo span { color: var(--accent); }
        .nav-links { display: flex; gap: 30px; }
        .nav-links a { color: var(--text-muted); font-weight: 500; transition: var(--transition); }
        .nav-links a:hover { color: var(--accent); }

        /* --- HERO SECTION --- */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            background: radial-gradient(circle at top right, #f0f9ff, transparent);
            padding-top: 80px;
        }

        .hero h1 { font-size: 42px; font-weight: 700; margin-bottom: 10px; line-height: 1.2;}
        .hero h1 span { color: var(--accent); }
        .tagline { font-size: 18px; color: var(--text-muted); margin-bottom: 30px; }
        .badge {
            background-color: #e0f2fe;
            color: var(--accent-hover);
            padding: 6px 16px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: 600;
            display: inline-block;
            margin-bottom: 20px;
        }

        /* --- ABOUT & INFO --- */
        .about { padding: 100px 0; }
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 40px;
            align-items: center;
        }

        .about-img img {
            width: 100%;
            max-width: 280px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            border: 1px solid var(--border-color);
        }

        .about-text h3 { font-size: 24px; margin-bottom: 15px; }
        .about-text p { color: var(--text-muted); margin-bottom: 15px; text-align: justify;}
        
        .personal-info {
            background: var(--section-bg);
            padding: 15px;
            border-radius: 10px;
            border: 1px solid var(--border-color);
            margin-top: 20px;
        }
        .personal-info li {
            margin-bottom: 8px;
            font-size: 14px;
        }
        .personal-info strong { color: var(--text-main); display: inline-block; width: 140px;}

        /* --- AKTIVITAS & MINAT --- */
        .details { padding: 80px 0; background-color: var(--section-bg); }
        .details-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .detail-card {
            background-color: var(--card-bg);
            padding: 30px;
            border-radius: 15px;
            border: 1px solid var(--border-color);
            transition: var(--transition);
        }

        .detail-card:hover {
            transform: translateY(-5px);
            border-color: var(--accent);
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
        }

        .detail-card i { font-size: 35px; color: var(--accent); margin-bottom: 15px; }
        .detail-card h4 { font-size: 18px; margin-bottom: 10px; }
        .detail-card p { font-size: 14px; color: var(--text-muted); }
        
        .game-tag {
            display: inline-block;
            background: #f1f5f9;
            color: var(--text-main);
            padding: 3px 8px;
            border-radius: 5px;
            font-size: 12px;
            margin: 3px 2px;
            font-weight: 500;
            border: 1px solid #e2e8f0;
        }

        /* --- KONTAK --- */
        .contact { padding: 100px 0; text-align: center; }
        .contact-box {
            max-width: 600px;
            margin: 0 auto;
            background: var(--card-bg);
            padding: 40px;
            border-radius: 20px;
            border: 1px solid var(--border-color);
            box-shadow: 0 10px 30px rgba(0,0,0,0.02);
        }

        .social-links { display: flex; justify-content: center; gap: 20px; margin: 30px 0; flex-wrap: wrap;}
        .social-btn {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 12px 25px;
            background: var(--section-bg);
            border: 1px solid var(--border-color);
            border-radius: 10px;
            color: var(--text-main);
            font-weight: 600;
            transition: var(--transition);
        }

        .social-btn:hover { background: var(--accent); color: #fff; border-color: var(--accent); }
        .social-btn i { font-size: 20px; }

        footer { text-align: center; padding: 30px 0; font-size: 14px; color: var(--text-muted); border-top: 1px solid var(--border-color); }

        /* --- RESPONSIVE UNTUK HP --- */
        @media (max-width: 768px) {
            .hero h1 { font-size: 28px; padding: 0 10px;}
            .about-grid { grid-template-columns: 1fr; text-align: center; }
            .personal-info strong { width: 100%; display: block; margin-bottom: 2px;}
            .personal-info li { text-align: left; }
            .nav-links { display: none; }
        }
    </style>
</head>
<body>

    <header>
        <div class="container">
            <nav>
                <div class="logo">M. DWI<span>.</span></div>
                <ul class="nav-links">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">Profil</a></li>
                    <li><a href="#details">Aktivitas</a></li>
                    <li><a href="#contact">Kontak</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <section id="home" class="hero">
        <div class="container">
            <div class="badge"><i class="fas fa-graduation-cap"></i> Kelas 9 THOIF</div>
            <h1>Halo, Saya <br><span>Muhammad Dwi Adi Pangestu</span></h1>
            <p class="tagline">Kepala OSIS Divisi Sosial | Siswa SMP IT Mutiara Global</p>
            <a href="#about" class="btn">Kenali Saya Lebih Lanjut</a>
        </div>
    </section>

    <section id="about" class="about">
        <div class="container">
            <h2 class="section-title"><span>Profil Saya</span></h2>
            <div class="about-grid">
                <div class="about-img">
                    <img src="https://via.placeholder.com/300" alt="Foto Dwi">
                </div>
                <div class="about-text">
                    <h3>Pelajar Aktif dari Pekanbaru</h3>
                    <p>Saya adalah siswa kelas 9 THOIF di <strong>SMP IT Mutiara Global</strong>. Saat ini, saya diberikan amanah untuk menjabat sebagai Kepala OSIS Divisi Sosial untuk masa bakti 2025/2026. Selain fokus pada organisasi, saya juga memiliki ketertarikan yang sangat kuat pada dunia sains dan teknologi.</p>
                    
                    <ul class="personal-info">
                        <li><strong>Nama Lengkap:</strong> Muhammad Dwi Adi Pangestu</li>
                        <li><strong>Tempat, Tanggal Lahir:</strong> Pekanbaru, 26 Maret 2011</li>
                        <li><strong>Pendidikan:</strong> SMP IT Mutiara Global</li>
                        <li><strong>Organisasi:</strong> Kepala OSIS Divisi Sosial (25/26)</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <section id="details" class="details">
        <div class="container">
            <h2 class="section-title"><span>Aktivitas & Minat</span></h2>
            <div class="details-grid">
                
                <div class="detail-card">
                    <i class="fas fa-users"></i>
                    <h4>Kepemimpinan (OSIS)</h4>
                    <p>Memimpin Divisi Sosial OSIS periode 2025/2026. Fokus pada penyusunan dan pelaksanaan program kerja yang berdampak positif bagi lingkungan sekolah dan teman sebaya.</p>
                </div>
                
                <div class="detail-card">
                    <i class="fas fa-atom"></i>
                    <h4>Sains & Akademik</h4>
                    <p>Memiliki minat yang besar pada ilmu pengetahuan alam dan eksakta. Aktif belajar dan berlatih soal-soal sains untuk memperluas wawasan dan persiapan olimpiade.</p>
                </div>
                
                <div class="detail-card">
                    <i class="fas fa-gamepad"></i>
                    <h4>Gaming & E-Sports</h4>
                    <p>Saya sangat menikmati berbagai genre game simulator, strategi, hingga battle royale. Beberapa game yang sering saya mainkan antara lain:</p>
                    <div style="margin-top: 10px;">
                        <span class="game-tag">Mobile Legends</span>
                        <span class="game-tag">PUBG Mobile</span>
                        <span class="game-tag">COC</span>
                        <span class="game-tag">Minecraft</span>
                        <span class="game-tag">RFS</span>
                        <span class="game-tag">Aerofly</span>
                        <span class="game-tag">Bussid</span>
                    </div>
                    <div style="margin-top: 10px; font-size: 13px; color: var(--text-main);">
                        <strong>Free Fire ID:</strong> 2092978297 <br>
                        <strong>Roblox:</strong> Dwi0823
                    </div>
                </div>
                
                <div class="detail-card">
                    <i class="fas fa-laptop-code"></i>
                    <h4>Eksplorasi Digital</h4>
                    <p>Gemar melakukan editing visual, bereksperimen dengan AI Image Generation, serta mempelajari dasar-dasar coding website (HTML & CSS).</p>
                </div>

            </div>
        </div>
    </section>

    <section id="contact" class="contact">
        <div class="container">
            <h2 class="section-title"><span>Hubungi Saya</span></h2>
            <div class="contact-box">
                <p style="color: var(--text-muted); margin-bottom: 20px;">Ingin berdiskusi mengenai program kerja OSIS, kolaborasi, main bareng (mabar), atau sekadar menyapa? Silakan hubungi saya melalui platform di bawah ini.</p>
                
                <div class="social-links">
                    <a href="https://wa.me/628566655594" target="_blank" class="social-btn">
                        <i class="fab fa-whatsapp" style="color: #25D366;"></i> WhatsApp
                    </a>
                    
                    <a href="https://www.instagram.com/hmmm__dwzz?igsh=ZnVvcWRkOXY5N3pz" target="_blank" class="social-btn">
                        <i class="fab fa-instagram" style="color: #E1306C;"></i> Instagram
                    </a>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2026 Muhammad Dwi Adi Pangestu | SMP IT Mutiara Global.</p>
        </div>
    </footer>

</body>
</html>
