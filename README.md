<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>About Us | P-Labs</title>
    <style>
        body {
            background: #000;
            color: #fff;
            font-family: 'Segoe UI', Roboto, sans-serif;
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            padding-bottom: 80px;
        }
        .header {
            text-align: center;
            padding: 30px 20px 10px 20px;
        }
        .header h1 {
            color: #39FF14;
            font-size: 2.5rem;
            margin: 0;
            letter-spacing: 2px;
            font-style: italic;
        }
        .main-container {
            width: 100%;
            max-width: 600px;
            padding: 15px;
            box-sizing: border-box;
        }
        .content-card {
            background: #0a0a0a;
            border: 2px solid #222;
            border-radius: 20px;
            padding: 25px;
            line-height: 1.6;
            box-shadow: 0 0 15px rgba(255, 255, 255, 0.02);
        }
        .content-card h2 {
            color: #39FF14;
            font-size: 1.4rem;
            margin-top: 25px;
            margin-bottom: 10px;
            border-bottom: 1px solid #111;
            padding-bottom: 5px;
        }
        .content-card h2:first-of-type {
            margin-top: 0;
        }
        .content-card p {
            color: #bbb;
            font-size: 0.95rem;
            margin: 0 0 15px 0;
        }
        .content-card ul {
            padding-left: 20px;
            margin: 0 0 20px 0;
        }
        .content-card li {
            color: #ccc;
            margin-bottom: 8px;
            font-size: 0.95rem;
        }
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background: #050505;
            border-top: 1px solid #111;
            display: flex;
            justify-content: space-around;
            padding: 12px 0;
            box-sizing: border-box;
            z-index: 1000;
        }
        .nav-item {
            color: #666;
            font-size: 0.85rem;
            font-weight: bold;
            display: flex;
            flex-direction: column;
            align-items: center;
            transition: 0.2s;
            text-decoration: none;
        }
        .nav-item.active {
            color: #39FF14;
            text-shadow: 0 0 10px rgba(57, 255, 20, 0.3);
        }
        .nav-icon {
            font-size: 1.2rem;
            margin-bottom: 3px;
        }
    </style>
</head>
<body>

    <div class="header">
        <h1>P-LABS INTELLIGENCE</h1>
    </div>

    <div class="main-container">
        <div class="content-card">
            <h2>About Us</h2>
            <p>Welcome to <b>Study Hub by Prakhar</b>! We are dedicated to providing high-quality study notes and educational content to help students excel in their exams. Our goal is to make learning simpler, faster, and more effective for everyone.</p>
            
            <h2>Our Mission</h2>
            <p>At <b>Study Hub by Prakhar</b>, we believe that knowledge should be accessible to all. Our mission is to create well-structured study materials that make complex topics easy to understand.</p>
            
            <h2>Why Choose Us?</h2>
            <ul>
                <li>✓ Well-organized and easy-to-understand notes</li>
                <li>✓ Free study resources for various subjects</li>
                <li>✓ Regular updates with the latest educational content</li>
            </ul>
        </div>
    </div>

    <div class="bottom-nav">
        <a href="index.html" class="nav-item">
            <span class="nav-icon">📊</span>
            <span>VS Engine</span>
        </a>
        <a href="about.html" class="nav-item active">
            <span class="nav-icon">ℹ️</span>
            <span>About Us</span>
        </a>
    </div>

</body>
</html>
