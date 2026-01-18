# Adzest-Font
download many fonts you want and set to your system.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Adzest Font Downloader</title>
    <link href="https://fonts.googleapis.com/css2?family=Macondo&family=Open+Sans&family=Roboto&family=Pacifico&family=Lobster&family=Great+Vibes&family=Baloo+2&display=swap" rel="stylesheet">
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: flex-start;
            min-height: 100vh;
            background: linear-gradient(-45deg, #ff6b6b, #f06595, #845ef7, #5c7cfa);
            background-size: 400% 400%;
            animation: gradientAnimation 15s ease infinite;
            padding-top: 50px;
        }
        h1 {
            color: white;
            font-size: 50px;
            text-shadow: 2px 2px 10px rgba(0,0,0,0.7);
        }
        .font-card {
            background: rgba(255,255,255,0.9);
            padding: 20px;
            margin: 15px;
            border-radius: 12px;
            width: 350px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        .font-card button {
            margin-top: 10px;
            padding: 10px 20px;
            font-size: 16px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            background-color: #ff512f;
            color: white;
            transition: 0.3s;
        }
        .font-card button:hover {
            background-color: #dd2476;
        }
        .font-card button:disabled {
            background-color: gray;
            cursor: not-allowed;
        }
        .macondo-text { font-family: 'Macondo', cursive; font-size: 24px; color: #333; }
        .roboto-text { font-family: 'Roboto', sans-serif; font-size: 24px; color: #333; }
        .opensans-text { font-family: 'Open Sans', sans-serif; font-size: 24px; color: #333; }
        .pacifico-text { font-family: 'Pacifico', cursive; font-size: 24px; color: #333; }
        .lobster-text { font-family: 'Lobster', cursive; font-size: 24px; color: #333; }
        .greatvibes-text { font-family: 'Great Vibes', cursive; font-size: 24px; color: #333; }
        .baloo2-text { font-family: 'Baloo 2', cursive; font-size: 24px; color: #333; }
        @keyframes gradientAnimation {
            0% {background-position: 0% 50%;}
            50% {background-position: 100% 50%;}
            100% {background-position: 0% 50%;}
        }
    </style>
</head>
<body>
    <h1>Adzest Font Downloader</h1>

    <div class="font-card" data-font="Macondo">
        <h2>Macondo Font</h2>
        <p class="macondo-text">This is Macondo font. Elegant, hand-written style headings.</p>
        <button onclick="downloadFont('Macondo', 'https://github.com/google/fonts/raw/main/ofl/macondo/Macondo-Regular.ttf')">Download</button>
    </div>

    <div class="font-card" data-font="Roboto">
        <h2>Roboto Font</h2>
        <p class="roboto-text">This is Roboto font. Clean, modern, highly readable text.</p>
        <button onclick="downloadFont('Roboto', 'https://github.com/google/fonts/raw/main/apache/roboto/Roboto-Regular.ttf')">Download</button>
    </div>

    <div class="font-card" data-font="OpenSans">
        <h2>Open Sans Font</h2>
        <p class="opensans-text">This is Open Sans font. Great for websites, apps, and UI readability.</p>
        <button onclick="downloadFont('OpenSans', 'https://github.com/google/fonts/raw/main/apache/opensans/OpenSans-Regular.ttf')">Download</button>
    </div>

    <div class="font-card" data-font="Pacifico">
        <h2>Pacifico Font</h2>
        <p class="pacifico-text">This is Pacifico font. Smooth, cursive, and stylish headings.</p>
        <button onclick="downloadFont('Pacifico', 'https://github.com/google/fonts/raw/main/ofl/pacifico/Pacifico-Regular.ttf')">Download</button>
    </div>

    <div class="font-card" data-font="Lobster">
        <h2>Lobster Font</h2>
        <p class="lobster-text">This is Lobster font. Bold, decorative, and perfect for banners.</p>
        <button onclick="downloadFont('Lobster', 'https://github.com/google/fonts/raw/main/ofl/lobster/Lobster-Regular.ttf')">Download</button>
    </div>

    <div class="font-card" data-font="GreatVibes">
        <h2>Great Vibes Font</h2>
        <p class="greatvibes-text">This is Great Vibes font. Elegant, flowing cursive style.</p>
        <button onclick="downloadFont('GreatVibes', 'https://github.com/google/fonts/raw/main/ofl/greatvibes/GreatVibes-Regular.ttf')">Download</button>
    </div>

    <div class="font-card" data-font="Baloo2">
        <h2>Baloo 2 Font (Hindi/Hinglish)</h2>
        <p class="baloo2-text">यह फ़ॉन्ट हिंदी और हिंग्लिश के लिए परफेक्ट है। आपका टेक्स्ट स्टाइलिश लगेगा!</p>
        <button onclick="downloadFont('Baloo2', 'https://github.com/google/fonts/raw/main/ofl/baloo2/Baloo2-Regular.ttf')">Download</button>
    </div>

    <script>
        function downloadFont(name, url) {
            if (!localStorage.getItem(name)) {
                const a = document.createElement('a');
                a.href = url;
                a.download = name + '.ttf';
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                localStorage.setItem(name, 'downloaded');
                updateButtons();
            }
        }

        function updateButtons() {
            document.querySelectorAll('.font-card').forEach(card => {
                const fontName = card.getAttribute('data-font');
                const button = card.querySelector('button');
                if (localStorage.getItem(fontName)) {
                    button.textContent = 'Downloaded';
                    button.disabled = true;
                }
            });
        }

        window.onload = updateButtons;
    </script>
</body>
</html>
