<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pop Star 90s/00s New Year Party Invitation</title>
    <!-- โหลด Tailwind CSS --><script src="https://cdn.tailwindcss.com"></script>
    <!-- กำหนดค่าธีมและฟอนต์ --><style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0d1117; /* Dark background */
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 1rem;
        }
        /* Custom retro styles */
        .card-container {
            /* ธีมสีดำตัดกับนีออนเพื่อความเรโทรแบบดิจิทัล/ป๊อป */
            background: linear-gradient(135deg, #1f2937 0%, #0d1117 100%);
            border: 5px solid #ff00ff; /* Neon Pink Border */
            box-shadow: 0 0 30px #ff00ff, 0 0 15px #00ffff; /* Neon glow */
            animation: pulse 4s infinite alternate;
        }
        .neon-text {
            color: #00ffff; /* Electric Blue/Cyan */
            text-shadow: 
                0 0 5px #00ffff,
                0 0 10px #00ffff,
                0 0 20px #ff00ff;
        }
        .accent-pink {
            color: #ff00ff;
            text-shadow: 0 0 5px #ff00ff;
        }
        .gradient-button {
            background: linear-gradient(90deg, #ff00ff 0%, #00ffff 100%);
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(255, 0, 255, 0.4);
        }
        .gradient-button:hover {
            opacity: 0.9;
            box-shadow: 0 6px 20px rgba(0, 255, 255, 0.6);
            transform: translateY(-2px);
        }
        @keyframes pulse {
            0% { border-color: #ff00ff; box-shadow: 0 0 30px #ff00ff, 0 0 15px #00ffff; }
            50% { border-color: #00ffff; box-shadow: 0 0 30px #00ffff, 0 0 15px #ff00ff; }
            100% { border-color: #ff00ff; box-shadow: 0 0 30px #ff00ff, 0 0 15px #00ffff; }
        }
        /* Geometric Pattern Overlay - optional vintage digital look */
        .card-container::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            opacity: 0.05; /* Very subtle pattern */
            background-image: 
                linear-gradient(45deg, #ff00ff 25%, transparent 25%), 
                linear-gradient(-45deg, #ff00ff 25%, transparent 25%), 
                linear-gradient(45deg, transparent 75%, #00ffff 75%), 
                linear-gradient(-45deg, transparent 75%, #00ffff 75%);
            background-size: 20px 20px;
            z-index: 0;
        }
    </style>
</head>
<body class="bg-gray-900 text-white">

    <div class="card-container relative w-full max-w-sm md:max-w-md lg:max-w-lg p-6 sm:p-8 rounded-2xl z-10 mx-auto">
        
        <!-- HEADER / TITLE --><div class="text-center mb-6 border-b-4 border-dashed border-gray-600 pb-4">
            <h1 class="text-4xl sm:text-5xl font-extrabold neon-text mb-2 tracking-wider">
                90s-00s DIVA NIGHT!
            </h1>
            <h2 class="text-xl sm:text-2xl font-bold accent-pink uppercase">
                ปาร์ตี้ปีใหม่สุดเรโทร
            </h2>
        </div>

        <!-- MAIN DETAILS --><div class="space-y-4 text-lg sm:text-xl font-medium">
            <p class="flex justify-between items-center bg-gray-700/50 p-3 rounded-lg border-l-4 border-cyan-400">
                <span class="text-gray-400">วันที่:</span>
                <span class="neon-text font-bold">พฤหัสบดีที่ 19 ธ.ค. 2568</span>
            </p>
            <p class="flex justify-between items-center bg-gray-700/50 p-3 rounded-lg border-l-4 border-pink-400">
                <span class="text-gray-400">เวลา:</span>
                <span class="accent-pink font-bold">19:00 น. เป็นต้นไป</span>
            </p>
            <p class="flex justify-between items-center bg-gray-700/50 p-3 rounded-lg border-l-4 border-cyan-400">
                <span class="text-gray-400">สถานที่:</span>
                <span class="neon-text font-bold">คลับลับ (แจ้งให้ทราบภายหลัง)</span>
            </p>
        </div>

        <div class="my-6">
            <h3 class="text-2xl font-extrabold accent-pink mb-3 text-center">
                ✨ ธีมการแต่งกาย ✨
            </h3>
            <div class="bg-gray-800 p-4 rounded-xl border-2 border-dashed border-pink-600 shadow-xl">
                <p class="text-center text-white text-xl font-bold neon-text leading-tight">
                    แปลงร่างเป็น<br>
                    นักร้องหญิงยุค 90s - 2000s!
                </p>
                <p class="text-center text-sm mt-2 text-gray-400 italic">
                    (เช่น Britney, Spice Girls, T.L.C., Mariah, Christina หรือนักร้องไทยตัวแม่)
                </p>
            </div>
        </div>

        <!-- ACTIVITIES / GIFT EXCHANGE --><div class="space-y-4 pt-4 border-t-2 border-dotted border-gray-700">
            <h3 class="text-2xl font-extrabold neon-text mb-2 text-center">
                🎁 กิจกรรมห้ามพลาด 🎁
            </h3>
            
            <div class="bg-purple-900/40 p-3 rounded-lg border-2 border-yellow-300">
                <p class="text-white text-lg font-bold">
                    <span class="text-yellow-300 mr-2">1.</span>
                    ประชันชุด Pop Star ตัวแม่!
                </p>
            </div>
            <div class="bg-green-900/40 p-3 rounded-lg border-2 border-lime-400">
                <p class="text-white text-lg font-bold">
                    <span class="text-lime-400 mr-2">2.</span>
                    จับฉลากแลกของขวัญสุดปัง!
                </p>
                <p class="text-sm text-lime-200 mt-1 pl-6">
                    (มูลค่าขั้นต่ำ 1,000 บาท)
                </p>
            </div>
        </div>

        <!-- RSVP / CTA --><div class="mt-8 text-center">
            <p class="text-lg mb-4 text-gray-300">
                ยืนยันการเข้าร่วมได้เลย ก่อนวันที่ 10 ธ.ค.
            </p>
            <button class="gradient-button w-full py-3 rounded-xl font-black text-lg uppercase text-gray-900">
                I'M A SUPERSTAR! (RSVP)
            </button>
            <p class="text-xs mt-3 text-gray-500">
                Dress to impress, we're ready for your comeback!
            </p>
        </div>

    </div>
</body>
</html>

