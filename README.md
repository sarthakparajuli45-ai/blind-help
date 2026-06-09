<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blind Help - Your Companion</title>
    <style>
        body { 
            font-family: sans-serif; 
            background-color: #000000; 
            color: #ffffff; 
            text-align: center; 
            padding: 20px; 
        }
        .lang-btn { 
            display: block; 
            width: 100%; 
            padding: 25px; 
            margin-bottom: 40px; 
            font-size: 1.5rem; 
            background: #00FFCC; 
            color: #000000; 
            border: 4px solid #ffffff; 
            border-radius: 12px; 
            font-weight: bold; 
            cursor: pointer;
        }
        .btn { 
            display: block; 
            width: 100%; 
            padding: 45px; 
            margin: 25px 0; 
            font-size: 2rem; 
            background: #FFD700; 
            color: #000000; 
            border: 4px solid #ffffff; 
            border-radius: 20px; 
            font-weight: bold; 
            cursor: pointer;
        }
        .btn:active, .lang-btn:active {
            opacity: 0.8;
        }
        .status { 
            color: #00FFCC; 
            font-size: 1.4rem; 
            margin-top: 30px; 
            padding: 10px;
        }
    </style>
</head>
<body>

    <button class="lang-btn" onclick="toggleLanguage()" id="langBtn" aria-label="Switch to Nepali">नेपालीमा सुन्नुहोस्</button>

    <h1 id="appTitle" aria-live="polite">Blind Help App</h1>

    <button class="btn" onclick="sayTime()" id="timeBtn" aria-label="Listen to current time">Listen to Time</button>
    <button class="btn" onclick="sayBattery()" id="batteryBtn" aria-label="Listen to battery percentage">Battery Status</button>
    <button class="btn" onclick="shareApp()" id="shareBtn" aria-label="Share this app with others">Share App</button>

    <div id="status" class="status" aria-live="assertive">App is ready.</div>

    <script>
        // सुरुवाती भाषा अङ्ग्रेजी ('en') सेट गरिएको छ
        let currentLang = 'en'; 

        // अङ्ग्रेजी र नेपाली भाषाको डिक्सनरी (Translations)
        const translations = {
            en: { 
                title: "Blind Help App", 
                timeBtn: "Listen to Time", 
                batteryBtn: "Battery Status", 
                shareBtn: "Share App", 
                langBtn: "नेपालीमा सुन्नुहोस्", 
                langBtnLabel: "Switch to Nepali", 
                ready: "App is ready.", 
                shareFail: "Sharing is not supported on this device.", 
                speechLang: "en-US" 
            },
            ne: { 
                title: "ब्लाईन्ड हेल्प एप", 
                timeBtn: "समय सुन्नुहोस्", 
                batteryBtn: "ब्याट्री कति छ?", 
                shareBtn: "एप सेयर गर्नुहोस्", 
                langBtn: "Switch to English", 
                langBtnLabel: "अङ्ग्रेजीमा सुन्नुहोस्", 
                ready: "एप तयार छ।", 
                shareFail: "यो मोबाइलमा सेयर गर्ने सुविधा उपलब्ध छैन।", 
                speechLang: "ne-NP" 
            }
        };

        // अक्षरलाई आवाजमा बदल्ने मुख्य फङ्सन (Text-to-Speech)
        function speak(text) {
            window.speechSynthesis.cancel(); // पुरानो आवाज रोक्ने
            let msg = new SpeechSynthesisUtterance(text);
            msg.lang = translations[currentLang].speechLang; // भाषा सेट गर्ने
            document.getElementById('status').innerText = text; // स्क्रिनमा लेख्ने
            window.speechSynthesis.speak(msg); // बोल्ने
        }

        // भाषा बदल्ने फङ्सन
        function toggleLanguage() {
            if (currentLang === 'en') { 
                currentLang = 'ne'; 
                speak("भाषा नेपालीमा परिवर्तन भयो।"); 
            } else { 
                currentLang = 'en'; 
                speak("Language changed to English."); 
            }
            updateUI(); // स्क्रिनका बटनहरू अपडेट गर्ने
        }

        // भाषा अनुसार बटनका अक्षर र TalkBack Label फेर्ने फङ्सन
        function updateUI() {
            const langData = translations[currentLang];
            document.getElementById('appTitle').innerText = langData.title;
            
            document.getElementById('timeBtn').innerText = langData.timeBtn;
            document.getElementById('timeBtn').setAttribute('aria-label', langData.timeBtn);
            
            document.getElementById('batteryBtn').innerText = langData.batteryBtn;
            document.getElementById('batteryBtn').setAttribute('aria-label', langData.batteryBtn);
            
            document.getElementById('shareBtn').innerText = langData.shareBtn;
            document.getElementById('shareBtn').setAttribute('aria-label', langData.shareBtn);
            
            document.getElementById('langBtn').innerText = langData.langBtn;
            document.getElementById('langBtn').setAttribute('aria-label', langData.langBtnLabel);
        }

        // समय बताउने फङ्सन
        function sayTime() {
            let d = new Date();
            let text = currentLang === 'en' 
                ? "The time is " + d.getHours() + " hours and " + d.getMinutes() + " minutes." 
                : "अहिले " + d.getHours() + " बजेर " + d.getMinutes() + " मिनेट गएको छ।";
            speak(text);
        }

        // ब्याट्रीको स्थिति बताउने फङ्सन
        async function sayBattery() {
            try {
                let batt = await navigator.getBattery();
                let level = Math.floor(batt.level * 100);
                let text = currentLang === 'en' 
                    ? "Your battery is at " + level + " percent." 
                    : "तपाईंको मोबाइलमा " + level + " प्रतिशत ब्याट्री बाँकी छ।";
                speak(text);
            } catch (e) {
                let errorText = currentLang === 'en' ? "Cannot read battery status." : "ब्याट्रीको स्थिति थाहा पाउन सकिएन।";
                speak(errorText);
            }
        }

        // एपको लिङ्क अरूलाई सेयर गर्ने फङ्सन
        function shareApp() {
            if (navigator.share) { 
                navigator.share({ 
                    title: 'Blind Help', 
                    text: 'Check out the Blind Help App!',
                    url: window.location.href 
                }); 
            } else { 
                speak(translations[currentLang].shareFail); 
            }
        }
    </script>
</body>
</html>
