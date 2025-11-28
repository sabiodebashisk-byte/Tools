<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VidCompress Pro | Download & Compress Videos</title>
    <meta name="description" content="Free online video downloader and compressor for Facebook, YouTube, Instagram, and Telegram. Optimize your videos with customizable compression levels.">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #6C63FF;
            --primary-dark: #5A52D3;
            --secondary: #FF6584;
            --accent: #36D1DC;
            --dark: #121212;
            --dark-light: #1E1E1E;
            --light: #F5F5F7;
            --gray: #8E8E93;
            --success: #4CD964;
            --warning: #FF9500;
            --card-bg: rgba(255, 255, 255, 0.05);
            --card-border: rgba(255, 255, 255, 0.1);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, var(--dark), var(--dark-light));
            color: var(--light);
            line-height: 1.6;
            min-height: 100vh;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        header {
            background: rgba(18, 18, 18, 0.8);
            backdrop-filter: blur(10px);
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid var(--card-border);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--light);
            text-decoration: none;
        }
        
        .logo-icon {
            background: linear-gradient(135deg, var(--primary), var(--accent));
            width: 40px;
            height: 40px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 10px;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 1.5rem;
        }
        
        nav ul li a {
            color: var(--light);
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
            position: relative;
        }
        
        nav ul li a:hover {
            color: var(--primary);
        }
        
        nav ul li a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s ease;
        }
        
        nav ul li a:hover::after {
            width: 100%;
        }
        
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--light);
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        .hero {
            padding: 4rem 0;
            text-align: center;
        }
        
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            line-height: 1.2;
        }
        
        .hero p {
            font-size: 1.2rem;
            color: var(--gray);
            max-width: 700px;
            margin: 0 auto 2rem;
        }
        
        .tool-container {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 2.5rem;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            border: 1px solid var(--card-border);
            backdrop-filter: blur(10px);
            margin-bottom: 3rem;
        }
        
        .tool-header {
            text-align: center;
            margin-bottom: 2rem;
        }
        
        .tool-header h2 {
            font-size: 2rem;
            margin-bottom: 0.5rem;
            color: var(--light);
        }
        
        .tool-header p {
            color: var(--gray);
        }
        
        .platform-selector {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 2rem;
        }
        
        .platform-btn {
            background: var(--card-bg);
            border: 2px solid var(--card-border);
            border-radius: 15px;
            padding: 1.2rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: center;
        }
        
        .platform-btn i {
            font-size: 2.5rem;
            margin-bottom: 10px;
            transition: all 0.3s ease;
        }
        
        .platform-btn span {
            font-weight: 500;
            transition: all 0.3s ease;
        }
        
        .platform-btn.active {
            border-color: var(--primary);
            background: rgba(108, 99, 255, 0.1);
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(108, 99, 255, 0.2);
        }
        
        .platform-btn.active i,
        .platform-btn.active span {
            color: var(--primary);
        }
        
        .platform-btn.facebook.active i {
            color: #1877F2;
        }
        
        .platform-btn.youtube.active i {
            color: #FF0000;
        }
        
        .platform-btn.instagram.active i {
            color: #E4405F;
        }
        
        .platform-btn.telegram.active i {
            color: #0088CC;
        }
        
        .url-input-container {
            margin-bottom: 2rem;
            position: relative;
        }
        
        .url-input-container input {
            width: 100%;
            padding: 1.2rem 1.5rem;
            background: var(--dark-light);
            border: 2px solid var(--card-border);
            border-radius: 15px;
            font-size: 1rem;
            color: var(--light);
            transition: all 0.3s ease;
        }
        
        .url-input-container input:focus {
            border-color: var(--primary);
            outline: none;
            box-shadow: 0 0 0 3px rgba(108, 99, 255, 0.2);
        }
        
        .url-input-container input::placeholder {
            color: var(--gray);
        }
        
        .compression-options {
            margin-bottom: 2rem;
        }
        
        .compression-options h3 {
            margin-bottom: 1.5rem;
            color: var(--light);
            font-size: 1.5rem;
        }
        
        .compression-levels {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 15px;
            margin-bottom: 2rem;
        }
        
        .compression-level {
            background: var(--card-bg);
            border: 2px solid var(--card-border);
            border-radius: 15px;
            padding: 1.5rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .compression-level.active {
            border-color: var(--primary);
            background: rgba(108, 99, 255, 0.1);
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(108, 99, 255, 0.2);
        }
        
        .compression-level h4 {
            margin-bottom: 10px;
            color: var(--light);
        }
        
        .quality-indicator {
            height: 8px;
            background: var(--dark-light);
            border-radius: 4px;
            margin: 15px 0;
            overflow: hidden;
        }
        
        .quality-fill {
            height: 100%;
            border-radius: 4px;
        }
        
        .quality-fill.low {
            width: 30%;
            background: var(--warning);
        }
        
        .quality-fill.medium {
            width: 60%;
            background: var(--primary);
        }
        
        .quality-fill.high {
            width: 90%;
            background: var(--success);
        }
        
        .slider-container {
            margin-bottom: 1.5rem;
        }
        
        .slider-container label {
            display: block;
            margin-bottom: 10px;
            font-weight: 500;
            color: var(--light);
        }
        
        .slider-with-value {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .slider {
            flex: 1;
            height: 8px;
            -webkit-appearance: none;
            background: var(--dark-light);
            border-radius: 4px;
            outline: none;
        }
        
        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 20px;
            height: 20px;
            background: var(--primary);
            border-radius: 50%;
            cursor: pointer;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
        }
        
        .slider-value {
            min-width: 50px;
            text-align: center;
            font-weight: 600;
            color: var(--primary);
        }
        
        .file-size-info {
            display: flex;
            justify-content: space-between;
            margin-top: 5px;
            color: var(--gray);
            font-size: 0.9rem;
        }
        
        .action-buttons {
            display: flex;
            gap: 15px;
            margin-top: 2rem;
        }
        
        .btn {
            padding: 1.2rem 2rem;
            border: none;
            border-radius: 15px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            flex: 1;
        }
        
        .btn i {
            margin-right: 8px;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            box-shadow: 0 5px 15px rgba(108, 99, 255, 0.4);
        }
        
        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(108, 99, 255, 0.5);
        }
        
        .btn-secondary {
            background: var(--card-bg);
            color: var(--light);
            border: 2px solid var(--card-border);
        }
        
        .btn-secondary:hover {
            background: var(--dark-light);
            transform: translateY(-3px);
        }
        
        .progress-container {
            display: none;
            margin-top: 2rem;
            background: var(--dark-light);
            border-radius: 15px;
            overflow: hidden;
            border: 1px solid var(--card-border);
        }
        
        .progress-header {
            display: flex;
            justify-content: space-between;
            padding: 1rem 1.5rem;
            background: rgba(0, 0, 0, 0.2);
        }
        
        .progress-bar {
            height: 8px;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            width: 0%;
            transition: width 0.5s ease;
        }
        
        .progress-text {
            padding: 1rem 1.5rem;
            font-weight: 500;
        }
        
        .result-container {
            display: none;
            margin-top: 2rem;
            padding: 2rem;
            background: var(--card-bg);
            border-radius: 15px;
            border: 1px solid var(--card-border);
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .result-header {
            display: flex;
            align-items: center;
            margin-bottom: 1.5rem;
        }
        
        .result-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, var(--success), #2ecc71);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
        }
        
        .result-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            margin-bottom: 2rem;
        }
        
        .result-card {
            background: var(--dark-light);
            border-radius: 10px;
            padding: 1.5rem;
            text-align: center;
        }
        
        .result-card .value {
            font-size: 1.8rem;
            font-weight: 700;
            margin-bottom: 5px;
        }
        
        .result-card .label {
            color: var(--gray);
            font-size: 0.9rem;
        }
        
        .ad-container {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 1.5rem;
            margin: 2rem 0;
            text-align: center;
            border: 1px dashed var(--card-border);
        }
        
        .ad-label {
            font-size: 0.8rem;
            color: var(--gray);
            margin-bottom: 10px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .ad-space {
            height: 90px;
            background: var(--dark-light);
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 10px;
            color: var(--gray);
        }
        
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            margin: 4rem 0;
        }
        
        .feature-card {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 2rem;
            text-align: center;
            border: 1px solid var(--card-border);
            transition: all 0.3s ease;
        }
        
        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
        }
        
        .feature-icon {
            width: 70px;
            height: 70px;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1.5rem;
        }
        
        .feature-card h3 {
            margin-bottom: 1rem;
            color: var(--light);
        }
        
        .feature-card p {
            color: var(--gray);
        }
        
        footer {
            background: var(--dark-light);
            padding: 4rem 0 2rem;
            margin-top: 4rem;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            margin-bottom: 2rem;
        }
        
        .footer-column h3 {
            margin-bottom: 1.5rem;
            font-size: 1.2rem;
            color: var(--light);
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 10px;
        }
        
        .footer-column ul li a {
            color: var(--gray);
            text-decoration: none;
            transition: color 0.3s ease;
        }
        
        .footer-column ul li a:hover {
            color: var(--primary);
        }
        
        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid var(--card-border);
            color: var(--gray);
            font-size: 0.9rem;
        }
        
        /* Responsive Styles */
        @media (max-width: 992px) {
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .tool-container {
                padding: 2rem;
            }
        }
        
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 1rem;
                justify-content: center;
            }
            
            .hero h1 {
                font-size: 2rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .action-buttons {
                flex-direction: column;
            }
            
            .btn {
                width: 100%;
            }
            
            .mobile-menu-btn {
                display: block;
                position: absolute;
                top: 1rem;
                right: 1rem;
            }
            
            nav ul {
                display: none;
                flex-direction: column;
                width: 100%;
                text-align: center;
                margin-top: 1rem;
            }
            
            nav ul.show {
                display: flex;
            }
            
            nav ul li {
                margin: 0.5rem 0;
            }
        }
        
        @media (max-width: 576px) {
            .tool-container {
                padding: 1.5rem;
            }
            
            .platform-selector {
                grid-template-columns: 1fr 1fr;
            }
            
            .compression-levels {
                grid-template-columns: 1fr;
            }
            
            .result-info {
                grid-template-columns: 1fr;
            }
            
            .features {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <a href="#" class="logo">
                    <div class="logo-icon">
                        <i class="fas fa-video"></i>
                    </div>
                    VidCompress Pro
                </a>
                <button class="mobile-menu-btn" id="mobile-menu-btn">
                    <i class="fas fa-bars"></i>
                </button>
                <nav>
                    <ul id="nav-menu">
                        <li><a href="#">Home</a></li>
                        <li><a href="#">How It Works</a></li>
                        <li><a href="#">Features</a></li>
                        <li><a href="#">FAQ</a></li>
                        <li><a href="#">Contact</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <h1>Download & Compress Videos from Social Media</h1>
            <p>Easily download videos from Facebook, YouTube, Instagram, and Telegram with customizable compression options to save storage space and bandwidth.</p>
        </div>
    </section>

    <div class="container">
        <div class="tool-container">
            <div class="tool-header">
                <h2>Video Download & Compression Tool</h2>
                <p>Select platform, paste URL, choose compression level, and download optimized video</p>
            </div>
            
            <div class="platform-selector">
                <div class="platform-btn facebook active" data-platform="facebook">
                    <i class="fab fa-facebook"></i>
                    <span>Facebook</span>
                </div>
                <div class="platform-btn youtube" data-platform="youtube">
                    <i class="fab fa-youtube"></i>
                    <span>YouTube</span>
                </div>
                <div class="platform-btn instagram" data-platform="instagram">
                    <i class="fab fa-instagram"></i>
                    <span>Instagram</span>
                </div>
                <div class="platform-btn telegram" data-platform="telegram">
                    <i class="fab fa-telegram"></i>
                    <span>Telegram</span>
                </div>
            </div>
            
            <div class="url-input-container">
                <input type="text" id="video-url" placeholder="Paste Facebook video URL here...">
            </div>
            
            <div class="compression-options">
                <h3>Compression Settings</h3>
                
                <div class="compression-levels">
                    <div class="compression-level active" data-level="low">
                        <h4>Low Compression</h4>
                        <div class="quality-indicator">
                            <div class="quality-fill low"></div>
                        </div>
                        <p>High Quality</p>
                        <p>Larger File Size</p>
                    </div>
                    <div class="compression-level" data-level="medium">
                        <h4>Medium Compression</h4>
                        <div class="quality-indicator">
                            <div class="quality-fill medium"></div>
                        </div>
                        <p>Balanced</p>
                        <p>Medium File Size</p>
                    </div>
                    <div class="compression-level" data-level="high">
                        <h4>High Compression</h4>
                        <div class="quality-indicator">
                            <div class="quality-fill high"></div>
                        </div>
                        <p>Smaller Size</p>
                        <p>Lower Quality</p>
                    </div>
                </div>
                
                <div class="slider-container">
                    <label for="quality-slider">Video Quality</label>
                    <div class="slider-with-value">
                        <input type="range" id="quality-slider" class="slider" min="10" max="100" value="80">
                        <div class="slider-value" id="quality-value">80%</div>
                    </div>
                    <div class="file-size-info">
                        <span>Smaller File</span>
                        <span>Larger File</span>
                    </div>
                </div>
                
                <div class="slider-container">
                    <label for="resolution-slider">Resolution</label>
                    <div class="slider-with-value">
                        <input type="range" id="resolution-slider" class="slider" min="1" max="5" value="3">
                        <div class="slider-value" id="resolution-value">720p</div>
                    </div>
                    <div class="file-size-info">
                        <span>360p</span>
                        <span>1080p</span>
                    </div>
                </div>
            </div>
            
            <div class="action-buttons">
                <button class="btn btn-primary" id="download-btn">
                    <i class="fas fa-download"></i>
                    Download Compressed Video
                </button>
                <button class="btn btn-secondary" id="compress-btn">
                    <i class="fas fa-compress-alt"></i>
                    Compress Only
                </button>
            </div>
            
            <div class="progress-container" id="progress-container">
                <div class="progress-header">
                    <span>Processing Video</span>
                    <span id="progress-percent">0%</span>
                </div>
                <div class="progress-bar" id="progress-bar"></div>
                <div class="progress-text" id="progress-text">Initializing...</div>
            </div>
            
            <div class="result-container" id="result-container">
                <div class="result-header">
                    <div class="result-icon">
                        <i class="fas fa-check"></i>
                    </div>
                    <h3>Compression Complete!</h3>
                </div>
                <div class="result-info">
                    <div class="result-card">
                        <div class="value" id="original-size">--</div>
                        <div class="label">Original Size</div>
                    </div>
                    <div class="result-card">
                        <div class="value" id="compressed-size">--</div>
                        <div class="label">Compressed Size</div>
                    </div>
                    <div class="result-card">
                        <div class="value" id="savings">--</div>
                        <div class="label">Space Saved</div>
                    </div>
                </div>
                <button class="btn btn-primary" id="download-result-btn">
                    <i class="fas fa-download"></i>
                    Download Compressed Video
                </button>
            </div>
        </div>
        
        <div class="ad-container">
            <div class="ad-label">Advertisement</div>
            <div class="ad-space">
                <!-- Google AdSense Ad Unit -->
                <!-- Replace ca-pub-XXXXXXXXXXXXXXXX with your AdSense publisher ID -->
                <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX"
                     crossorigin="anonymous"></script>
                <!-- Your AdSense unit ID -->
                <ins class="adsbygoogle"
                     style="display:block"
                     data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
                     data-ad-slot="XXXXXXXXXX"
                     data-ad-format="auto"
                     data-full-width-responsive="true"></ins>
                <script>
                     (adsbygoogle = window.adsbygoogle || []).push({});
                </script>
            </div>
        </div>
        
        <div class="features">
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-bolt"></i>
                </div>
                <h3>Fast Processing</h3>
                <p>Our optimized algorithms ensure quick video compression without long waiting times.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-shield-alt"></i>
                </div>
                <h3>Secure & Private</h3>
                <p>Your videos are processed securely and never stored on our servers.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-mobile-alt"></i>
                </div>
                <h3>Mobile Optimized</h3>
                <p>Works perfectly on all devices - smartphones, tablets, and desktops.</p>
            </div>
        </div>
        
        <div class="ad-container">
            <div class="ad-label">Advertisement</div>
            <div class="ad-space">
                <!-- Google AdSense Ad Unit -->
                <!-- Replace ca-pub-XXXXXXXXXXXXXXXX with your AdSense publisher ID -->
                <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX"
                     crossorigin="anonymous"></script>
                <!-- Your AdSense unit ID -->
                <ins class="adsbygoogle"
                     style="display:block"
                     data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
                     data-ad-slot="XXXXXXXXXX"
                     data-ad-format="auto"
                     data-full-width-responsive="true"></ins>
                <script>
                     (adsbygoogle = window.adsbygoogle || []).push({});
                </script>
            </div>
        </div>
    </div>
    
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>VidCompress Pro</h3>
                    <p>The ultimate tool for downloading and compressing videos from popular social media platforms.</p>
                </div>
                <div class="footer-column">
                    <h3>Quick Links</h3>
                    <ul>
                        <li><a href="#">Home</a></li>
                        <li><a href="#">How It Works</a></li>
                        <li><a href="#">Features</a></li>
                        <li><a href="#">Pricing</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Legal</h3>
                    <ul>
                        <li><a href="#">Privacy Policy</a></li>
                        <li><a href="#">Terms of Service</a></li>
                        <li><a href="#">Cookie Policy</a></li>
                        <li><a href="#">Disclaimer</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Contact Us</h3>
                    <ul>
                        <li><a href="#"><i class="fas fa-envelope"></i> support@vidcompress.com</a></li>
                        <li><a href="#"><i class="fas fa-globe"></i> www.vidcompress.com</a></li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 VidCompress Pro. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const navMenu = document.getElementById('nav-menu');
        
        mobileMenuBtn.addEventListener('click', () => {
            navMenu.classList.toggle('show');
        });
        
        // Platform Selection
        const platformBtns = document.querySelectorAll('.platform-btn');
        platformBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                platformBtns.forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                
                // Update placeholder text based on platform
                const urlInput = document.getElementById('video-url');
                const platform = btn.dataset.platform;
                urlInput.placeholder = `Paste ${platform.charAt(0).toUpperCase() + platform.slice(1)} video URL here...`;
            });
        });
        
        // Compression Level Selection
        const compressionLevels = document.querySelectorAll('.compression-level');
        compressionLevels.forEach(level => {
            level.addEventListener('click', () => {
                compressionLevels.forEach(l => l.classList.remove('active'));
                level.classList.add('active');
                
                // Update quality slider based on compression level
                const qualitySlider = document.getElementById('quality-slider');
                const resolutionSlider = document.getElementById('resolution-slider');
                
                if (level.dataset.level === 'low') {
                    qualitySlider.value = 90;
                    resolutionSlider.value = 4;
                } else if (level.dataset.level === 'medium') {
                    qualitySlider.value = 70;
                    resolutionSlider.value = 3;
                } else {
                    qualitySlider.value = 50;
                    resolutionSlider.value = 2;
                }
                
                updateQualityValue();
                updateResolutionValue();
            });
        });
        
        // Quality Slider
        const qualitySlider = document.getElementById('quality-slider');
        const qualityValue = document.getElementById('quality-value');
        
        function updateQualityValue() {
            qualityValue.textContent = `${qualitySlider.value}%`;
        }
        
        qualitySlider.addEventListener('input', updateQualityValue);
        
        // Resolution Slider
        const resolutionSlider = document.getElementById('resolution-slider');
        const resolutionValue = document.getElementById('resolution-value');
        
        function updateResolutionValue() {
            const resolutions = ['360p', '480p', '720p', '1080p', 'Original'];
            resolutionValue.textContent = resolutions[resolutionSlider.value - 1];
        }
        
        resolutionSlider.addEventListener('input', updateResolutionValue);
        
        // Download Button
        const downloadBtn = document.getElementById('download-btn');
        downloadBtn.addEventListener('click', processVideo);
        
        // Compress Button
        const compressBtn = document.getElementById('compress-btn');
        compressBtn.addEventListener('click', processVideo);
        
        // Download Result Button
        const downloadResultBtn = document.getElementById('download-result-btn');
        downloadResultBtn.addEventListener('click', () => {
            alert('Your compressed video is downloading!');
        });
        
        // Process Video Function
        function processVideo() {
            const url = document.getElementById('video-url').value;
            if (!url) {
                alert('Please enter a video URL');
                return;
            }
            
            // Validate URL format
            if (!isValidUrl(url)) {
                alert('Please enter a valid video URL');
                return;
            }
            
            // Show progress container
            const progressContainer = document.getElementById('progress-container');
            const progressBar = document.getElementById('progress-bar');
            const progressPercent = document.getElementById('progress-percent');
            const progressText = document.getElementById('progress-text');
            progressContainer.style.display = 'block';
            
            // Hide result container if it was shown before
            const resultContainer = document.getElementById('result-container');
            resultContainer.style.display = 'none';
            
            // Simulate processing
            let progress = 0;
            const steps = [
                "Initializing...",
                "Downloading video...",
                "Analyzing video properties...",
                "Applying compression...",
                "Finalizing output..."
            ];
            
            let stepIndex = 0;
            progressText.textContent = steps[stepIndex];
            
            const interval = setInterval(() => {
                progress += Math.random() * 10;
                if (progress >= 100) {
                    progress = 100;
                    clearInterval(interval);
                    
                    // Show result after processing
                    setTimeout(showResult, 500);
                }
                
                progressBar.style.width = `${progress}%`;
                progressPercent.textContent = `${Math.round(progress)}%`;
                
                // Update progress text based on progress
                if (progress >= 20 && stepIndex < 1) {
                    stepIndex = 1;
                    progressText.textContent = steps[stepIndex];
                } else if (progress >= 40 && stepIndex < 2) {
                    stepIndex = 2;
                    progressText.textContent = steps[stepIndex];
                } else if (progress >= 60 && stepIndex < 3) {
                    stepIndex = 3;
                    progressText.textContent = steps[stepIndex];
                } else if (progress >= 80 && stepIndex < 4) {
                    stepIndex = 4;
                    progressText.textContent = steps[stepIndex];
                }
            }, 300);
        }
        
        // Show Result Function
        function showResult() {
            const progressContainer = document.getElementById('progress-container');
            const resultContainer = document.getElementById('result-container');
            
            // Hide progress container
            progressContainer.style.display = 'none';
            
            // Calculate random file sizes for demonstration
            const originalSizeMB = (Math.random() * 50 + 10).toFixed(1);
            const compressionRatio = 0.3 + (Math.random() * 0.5); // 30% to 80% of original size
            const compressedSizeMB = (originalSizeMB * compressionRatio).toFixed(1);
            const savings = ((1 - compressionRatio) * 100).toFixed(0);
            
            // Update result container with calculated values
            document.getElementById('original-size').textContent = `${originalSizeMB} MB`;
            document.getElementById('compressed-size').textContent = `${compressedSizeMB} MB`;
            document.getElementById('savings').textContent = `${savings}%`;
            
            // Show result container
            resultContainer.style.display = 'block';
            
            // Scroll to result
            resultContainer.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        }
        
        // URL validation function
        function isValidUrl(string) {
            try {
                new URL(string);
                return true;
            } catch (_) {
                return false;
            }
        }
        
        // Initialize values
        updateQualityValue();
        updateResolutionValue();
    </script>
</body>
</html>
