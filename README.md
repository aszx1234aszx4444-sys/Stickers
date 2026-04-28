<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Animated Stickers</title>
    <style>
        body {
            margin: 0;
            padding: 20px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            font-family: 'Arial', sans-serif;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 30px;
        }

        .sticker-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            max-width: 1000px;
            width: 100%;
        }

        .sticker {
            width: 140px;
            height: 140px;
            position: relative;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        .sticker:hover {
            transform: scale(1.1) rotate(5deg);
        }

        /* Heart Sticker */
        .heart {
            background: conic-gradient(from 45deg, #ff6b6b 0deg 90deg, #feca57 90deg 180deg, #48dbfb 180deg 270deg, #ff9ff3 270deg 360deg);
            clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 75% 58%, 87% 87%, 50% 70%, 13% 87%, 25% 58%, 2% 35%, 39% 35%);
            animation: heartBeat 2s infinite;
        }

        @keyframes heartBeat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        /* Star Sticker */
        .star {
            background: radial-gradient(circle at 30% 30%, #ffd700 0%, #ffed4e 40%, #ff6b35 100%);
            clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%);
            animation: starTwinkle 1.5s infinite alternate;
        }

        @keyframes starTwinkle {
            0% { opacity: 0.7; transform: scale(1) rotate(0deg); }
            100% { opacity: 1; transform: scale(1.2) rotate(180deg); }
        }

        /* Flower Sticker */
        .flower {
            background: conic-gradient(from 0deg, #ff9ff3 0deg 45deg, #54a0ff 45deg 90deg, #5f27cd 90deg 135deg, #00d2d3 135deg 180deg, #ff9ff3 180deg 225deg, #54a0ff 225deg 270deg, #5f27cd 270deg 315deg, #00d2d3 315deg 360deg);
            clip-path: polygon(50% 20%, 60% 40%, 80% 40%, 70% 60%, 80% 80%, 50% 90%, 20% 80%, 30% 60%, 20% 40%, 40% 40%);
            animation: flowerBloom 3s infinite;
        }

        @keyframes flowerBloom {
            0%, 100% { transform: scale(1) rotate(0deg); }
            25% { transform: scale(1.1) rotate(90deg); }
            50% { transform: scale(0.9) rotate(180deg); }
            75% { transform: scale(1.15) rotate(270deg); }
        }

        /* Rocket Sticker */
        .rocket {
            background: linear-gradient(45deg, #ff4757 0%, #ff6b7a 50%, #ffa502 100%);
            clip-path: polygon(50% 0%, 61% 35%, 75% 35%, 85% 60%, 75% 85%, 50% 100%, 25% 85%, 15% 60%, 25% 35%, 39% 35%);
            animation: rocketLaunch 2s infinite;
        }

        @keyframes rocketLaunch {
            0% { transform: translateY(0) rotate(-2deg); }
            50% { transform: translateY(-10px) rotate(2deg); }
            100% { transform: translateY(0) rotate(-2deg); }
        }

        /* Speech Bubble */
        .speech-bubble {
            background: linear-gradient(135deg, #a8e6cf 0%, #88d8a3 100%);
            border-radius: 20px;
            position: relative;
            animation: bubbleFloat 2.5s infinite ease-in-out;
        }

        .speech-bubble::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 30%;
            width: 0;
            height: 0;
            border: 10px solid transparent;
            border-top-color: #88d8a3;
        }

        @keyframes bubbleFloat {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
        }

        /* Music Note */
        .music-note {
            background: linear-gradient(45deg, #3742fa 0%, #2f3542 50%, #5352ed 100%);
            clip-path: polygon(25% 0%, 75% 0%, 100% 50%, 75% 100%, 25% 100%, 0% 50%);
            animation: musicBounce 1s infinite;
        }

        @keyframes musicBounce {
            0%, 100% { transform: scaleY(1); }
            50% { transform: scaleY(1.2); }
        }

        /* Download Button */
        .download-btn {
            background: linear-gradient(45deg, #00b894, #00cec9);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 50px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 8px 25px rgba(0, 184, 148, 0.3);
            transition: all 0.3s ease;
        }

        .download-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 35px rgba(0, 184, 148, 0.4);
        }

        h1 {
            color: white;
            text-align: center;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
            margin-bottom: 10px;
        }
    </style>
</head>
<body>
    <h1>🎉 Animated Stickers 🎉</h1>
    
    <div class="sticker-container">
        <div class="sticker heart" title="Heart"></div>
        <div class="sticker star" title="Star"></div>
        <div class="sticker flower" title="Flower"></div>
        <div class="sticker rocket" title="Rocket"></div>
        <div class="sticker speech-bubble" title="Speech Bubble"></div>
        <div class="sticker music-note" title="Music Note"></div>
    </div>

    <button class="download-btn" onclick="downloadSticker()">💾 Download Sticker PNG</button>

    <script>
        function downloadSticker() {
            // Create canvas to capture sticker
            const canvas = document.createElement('canvas');
            const ctx = canvas.getContext('2d');
            canvas.width = 200;
            canvas.height = 200;
            
            // You can modify this to capture specific stickers
            ctx.fillStyle = '#ff6b6b';
            ctx.beginPath();
            ctx.moveTo(100, 20);
            ctx.lineTo(120, 60);
            ctx.lineTo(160, 60);
            ctx.lineTo(140, 85);
            ctx.lineTo(150, 120);
            ctx.lineTo(100, 105);
            ctx.lineTo(50, 120);
            ctx.lineTo(60, 85);
            ctx.lineTo(40, 60);
            ctx.lineTo(80, 60);
            ctx.closePath();
            ctx.fill();
            
            // Download as PNG
            const link = document.createElement('a');
            link.download = 'sticker.png';
            link.href = canvas.toDataURL();
            link.click();
            
            // Show notification
            showNotification('Sticker downloaded! 🎉');
        }

        function showNotification(message) {
            const notification = document.createElement('div');
            notification.textContent = message;
            notification.style.cssText = `
                position: fixed;
                top: 20px;
                right: 20px;
                background: #00b894;
                color: white;
                padding: 15px 25px;
                border-radius: 10px;
                box-shadow: 0 4px 15px rgba(0,0,0,0.2);
                z-index: 1000;
                animation: slideIn 0.3s ease;
            `;
            
            document.body.appendChild(notification);
            
            setTimeout(() => {
                notification.remove();
            }, 3000);
        }

        // Add click effects to stickers
        document.querySelectorAll('.sticker').forEach(sticker => {
            sticker.addEventListener('click', function() {
                this.style.transform = 'scale(1.3) rotate(15deg)';
                setTimeout(() => {
                    this.style.transform = 'scale(1) rotate(0deg)';
                }, 200);
                
                // Copy sticker style to clipboard (simplified)
                navigator.clipboard.writeText(`<div class="sticker ${this.className.split(' ')[1]}"></div>`);
                showNotification('Sticker CSS copied to clipboard! 📋');
            });
        });
    </script>

    <style>
        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
    </style>
</body>
</html>