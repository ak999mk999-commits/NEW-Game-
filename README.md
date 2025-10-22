<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>जेम क्रश - Gem Crush (Match-3)</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #333;
            color: white;
            padding: 20px;
        }
        .game-info {
            margin-bottom: 20px;
        }
        .grid {
            display: grid;
            /* 8x8 ग्रिड बनाने के लिए 8 कॉलम */
            grid-template-columns: repeat(8, 1fr); 
            grid-gap: 2px;
            width: 400px; /* 8 * 50px */
            height: 400px;
            margin: 20px auto;
            border: 5px solid #000;
            background-color: #111;
        }
        .gem {
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            font-size: 20px;
            border-radius: 5px;
            /* ट्रांजिशन से स्वैपिंग स्मूथ दिखेगी */
            transition: all 0.1s ease-in-out; 
            box-shadow: inset 0 0 5px rgba(0, 0, 0, 0.5);
        }
        /* रत्नों के लिए 5 अलग-अलग रंग (Emoji का उपयोग) */
        .color-0 { background-color: #e74c3c; } /* Red */
        .color-1 { background-color: #3498db; } /* Blue */
        .color-2 { background-color: #2ecc71; } /* Green */
        .color-3 { background-color: #f1c40f; } /* Yellow */
        .color-4 { background-color: #9b59b6; } /* Purple */

        /* क्लिक पर हाईलाइट करने के लिए */
        .selected {
            border: 4px solid #fff;
            box-shadow: 0 0 15px #fff;
            transform: scale(0.95);
        }
    </style>
</head>
<body>

    <h1>जेम क्रश - Gem Crush</h1>
    <div class="game-info">
        <p>लेवल: <span id="level">1</span> | लक्ष्य स्कोर: <span id="target-score">1000</span> | स्कोर: <span id="score">0</span></p>
    </div>

    <div class="grid" id="game-grid">
        </div>

    <script>
        const GRID_WIDTH = 8;
        const GRID_SIZE = GRID_WIDTH * GRID_WIDTH;
        const NUM_COLORS = 5; // 5 अलग-अलग रत्न प्रकार
        const GEM_SYMBOLS = ['🔴', '🔵', '🟢', '🟡', '🟣']; // इमोजी
        
        const gridElement = document.getElementById('game-grid');
        let board = []; // यह 2D एरे गेम स्टेट को रखेगा
        let score = 0;
        let level = 1;
        let targetScore = 1000;
        
        let selectedGem = null; // पहले क्लिक किए गए रत्न को ट्रैक करता है
        let isSwapping = false; // यह सुनिश्चित करता है कि स्वैपिंग के दौरान कोई और क्लिक न हो

        // --- 1. लेवल और स्कोर डिस्प्ले अपडेट करें ---
        function updateGameInfo() {
            document.getElementById('level').textContent = level;
            // लेवल बढ़ने के साथ टारगेट स्कोर बढ़ाएँ
            targetScore = 1000 * level; 
            document.getElementById('target-score').textContent = targetScore;
            document.getElementById('score').textContent = score;
        }

        // --- 2. रैंडम रत्न जनरेट करें ---
        function generateRandomGem() {
            return Math.floor(Math.random() * NUM_COLORS);
        }

        // --- 3. गेम बोर्ड को शुरू करें ---
        function createBoard() {
            gridElement.innerHTML = ''; // ग्रिड को खाली करें
            board = [];
            for (let i = 0; i < GRID_SIZE; i++) {
                const gemValue = generateRandomGem();
                const gemDiv = document.createElement('div');
                
                // HTML विशेषताएँ (Attributes) सेट करें ताकि हम स्थिति जान सकें
                gemDiv.setAttribute('data-id', i);
                gemDiv.setAttribute('data-color', gemValue);
                gemDiv.classList.add('gem', `color-${gemValue}`);
                gemDiv.textContent = GEM_SYMBOLS[gemValue];

                // क्लिक इवेंट जोड़ें
                gemDiv.addEventListener('click', handleGemClick);

                gridElement.appendChild(gemDiv);
                
                // 2D एरे में डेटा स्टोर करें (सिंपल 1D एरे का उपयोग)
                board.push(gemValue);
            }
            updateGameInfo();
            // TODO: सुनिश्चित करें कि बोर्ड में शुरुआत में कोई मैच न हो (Game Logic)
        }

        // --- 4. रत्न क्लिक हैंडलर (स्वैपिंग के लिए) ---
        function handleGemClick(e) {
            if (isSwapping) return; // स्वैपिंग के दौरान कोई क्लिक नहीं

            const clickedGem = e.target;
            const id = parseInt(clickedGem.getAttribute('data-id'));

            // यदि पहले से कोई रत्न चुना नहीं गया है
            if (!selectedGem) {
                selectedGem = clickedGem;
                selectedGem.classList.add('selected');
            } 
            // यदि दूसरा रत्न चुना गया है
            else if (selectedGem === clickedGem) {
                // पहले चुने गए रत्न पर फिर से क्लिक करने पर उसे अचयनित करें
                selectedGem.classList.remove('selected');
                selectedGem = null;
            }
            else {
                // दूसरा रत्न क्लिक हुआ, अब स्वैप की जाँच करें
                const id2 = id;
                const id1 = parseInt(selectedGem.getAttribute('data-id'));

                // जांचें कि क्या दोनों पास-पास हैं (क्षैतिज या लंबवत)
                if (isAdjacent(id1, id2)) {
                    isSwapping = true;
                    swapGems(selectedGem, clickedGem);
                    
                    // अचयनित करें और लॉजिक को रीसेट करें
                    selectedGem.classList.remove('selected');
                    selectedGem = null;
                    
                    // स्वैप के बाद मैच की जाँच करें (TODO: यह मुख्य लॉजिक है)
                    // checkMatchesAndRefill();

                } else {
                    // पास-पास नहीं है, तो नया रत्न चुनें
                    selectedGem.classList.remove('selected');
                    selectedGem = clickedGem;
                    selectedGem.classList.add('selected');
                }
            }
        }

        // --- 5. आस-पास की जाँच करें (Adjacent Check) ---
        function isAdjacent(id1, id2) {
            const row1 = Math.floor(id1 / GRID_WIDTH);
            const col1 = id1 % GRID_WIDTH;
            const row2 = Math.floor(id2 / GRID_WIDTH);
            const col2 = id2 % GRID_WIDTH;

            // क्षैतिज रूप से आस-पास (Same Row, Cols differ by 1)
            const isHorizontalAdjacent = row1 === row2 && Math.abs(col1 - col2) === 1;
            // लंबवत रूप से आस-पास (Same Col, Rows differ by 1)
            const isVerticalAdjacent = col1 === col2 && Math.abs(row1 - row2) === 1;

            return isHorizontalAdjacent || isVerticalAdjacent;
        }

        // --- 6. रत्नों को स्वैप करें (HTML में विज़ुअल स्वैप) ---
        function swapGems(gem1, gem2) {
            // *यह फंक्शन केवल विज़ुअल स्वैप करता है, डेटा स्वैप मैचिंग लॉजिक में होगा*
            
            // डेटा को एरे में स्वैप करें
            const id1 = parseInt(gem1.getAttribute('data-id'));
            const id2 = parseInt(gem2.getAttribute('data-id'));
            
            // सिर्फ डेटा-कलर और कंटेंट स्वैप करने का एक सरल तरीका
            const tempColor = gem1.getAttribute('data-color');
            const tempContent = gem1.textContent;

            gem1.setAttribute('data-color', gem2.getAttribute('data-color'));
            gem1.className = `gem color-${gem2.getAttribute('data-color')}`;
            gem1.textContent = gem2.textContent;

            gem2.setAttribute('data-color', tempColor);
            gem2.className = `gem color-${tempColor}`;
            gem2.textContent = tempContent;
            
            // 200ms के बाद स्वैपिंग समाप्त करें ताकि अगला क्लिक हो सके
            setTimeout(() => {
                isSwapping = false; 
            }, 200); 
        }

        // गेम शुरू करें
        createBoard();

        // --------------------------------------------------------
        // TODO: अब आपको निम्नलिखित मुख्य Match-3 लॉजिक लागू करना होगा:
        // 1. checkMatchesAndRefill(): मिलान की जाँच करें, मिलान वाले रत्नों को हटाएँ, स्कोर अपडेट करें।
        // 2. dropGems(): हटाए गए रत्नों की जगह भरने के लिए रत्नों को नीचे गिराएँ (Gravity)।
        // 3. fillEmptySpaces(): ग्रिड के शीर्ष पर नए रैंडम रत्न जनरेट करें।
        // 4. Level Up Logic: यदि स्कोर टारगेट स्कोर से अधिक है, तो level बढ़ाएँ और createBoard() को कॉल करें।
        // --------------------------------------------------------

    </script>

</body> <audio id="background-music" loop autoplay>
    <source src="game_music.mp3" type="audio/mpeg">
    <source src="game_music.ogg" type="audio/ogg">
    आपका ब्राउज़र ऑडियो तत्व का समर्थन नहीं करता है।
</audio>

<script>
    // ऑटोप्ले को सुनिश्चित करने के लिए (कुछ ब्राउज़र इसे ब्लॉक करते हैं)
    document.addEventListener('DOMContentLoaded', () => {
        const music = document.getElementById('background-music');
        
        // यूज़र इंटरेक्शन के बाद ही प्ले करने का प्रयास करें
        document.body.addEventListener('click', () => {
            if (music.paused) {
                music.play().catch(error => {
                    console.log("संगीत चलाने में असमर्थ:", error);
                });
            }
        }, { once: true }); // केवल पहले क्लिक पर
    });
</script>

</html>
