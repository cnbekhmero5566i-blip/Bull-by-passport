```html
<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Mobile Passport Pro - Siren System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Kantumruy+Pro:wght@300;400;700&display=swap');
        body { 
            font-family: 'Kantumruy Pro', sans-serif; 
            background: #020617; 
            color: #f8fafc;
            overflow: hidden;
        }
        .siren-active {
            animation: siren-flash 0.2s infinite;
        }
        @keyframes siren-flash {
            0% { background-color: #7f1d1d; }
            50% { background-color: #ef4444; }
            100% { background-color: #7f1d1d; }
        }
        .radar-scan {
            position: relative;
            width: 140px;
            height: 140px;
            border: 2px solid rgba(99, 102, 241, 0.2);
            border-radius: 50%;
        }
        .scanning::after {
            content: '';
            position: absolute;
            inset: 0;
            border-top: 3px solid #6366f1;
            border-radius: 50%;
            animation: spin 2s linear infinite;
        }
        @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        .glass { background: rgba(15, 23, 42, 0.8); backdrop-filter: blur(15px); border: 1px solid rgba(255,255,255,0.1); }
    </style>
</head>
<body class="h-screen flex flex-col">

    <!-- Emergency Overlay -->
    <div id="emergency-overlay" class="fixed inset-0 z-50 hidden flex flex-col items-center justify-center siren-active">
        <i class="fas fa-exclamation-triangle text-8xl mb-4 text-white animate-bounce"></i>
        <h2 class="text-3xl font-black text-white mb-2 uppercase">បញ្ហាអ៊ីនធឺណិត!</h2>
        <p class="text-xl text-white font-bold mb-6">អ៊ីនធឺណិតអស់ ឬមានបញ្ហាបច្ចេកទេស</p>
        <button onclick="stopSiren()" class="px-10 py-4 bg-white text-red-600 rounded-full font-black shadow-2xl">បិទសារ៉ែន</button>
    </div>

    <!-- Header -->
    <header class="p-6 flex justify-between items-center border-b border-slate-800">
        <div>
            <h1 class="text-2xl font-black text-indigo-400 italic">MOBILE PASSPORT</h1>
            <p class="text-[10px] text-slate-500 uppercase tracking-[0.2em] font-bold">Pro Edition v2.0</p>
        </div>
        <div onclick="toggleSystem()" id="master-switch" class="w-16 h-8 bg-slate-800 rounded-full p-1 cursor-pointer transition-all duration-500 relative">
            <div id="switch-knob" class="w-6 h-6 bg-slate-400 rounded-full transition-all duration-500 shadow-lg"></div>
        </div>
    </header>

    <main class="flex-1 overflow-y-auto p-4 space-y-4 pb-24">
        
        <!-- Distance & Status Card -->
        <div class="glass rounded-3xl p-6 flex flex-col items-center shadow-2xl">
            <div id="radar-ui" class="radar-scan mb-4 flex items-center justify-center">
                <i id="wifi-icon" class="fas fa-wifi text-3xl text-slate-600"></i>
            </div>
            <div class="text-center">
                <p class="text-xs text-slate-500 font-bold uppercase mb-1">ឧបករណ៍កំពុងភ្ជាប់ (ចម្ងាយ)</p>
                <h2 id="dist-val" class="text-5xl font-black text-white">0.0 <span class="text-xl text-slate-600">M</span></h2>
            </div>
        </div>

        <!-- Network Configuration -->
        <div class="glass rounded-3xl p-6 space-y-4">
            <h3 class="text-xs font-bold text-slate-500 uppercase tracking-widest flex items-center gap-2">
                <i class="fas fa-network-wired text-indigo-500"></i> កំណត់រចនាសម្ព័ន្ធបណ្តាញ
            </h3>
            
            <div class="space-y-3">
                <div class="bg-slate-900/50 p-3 rounded-2xl border border-slate-700">
                    <label class="text-[10px] text-slate-500 font-bold ml-1 uppercase">ឈ្មោះ Wi-Fi ដែលគេនឹងឃើញ</label>
                    <input type="text" id="wifi-name" value="Mobile_Passport_Connect" class="w-full bg-transparent p-1 font-bold text-indigo-300 outline-none">
                </div>
                <div class="bg-slate-900/50 p-3 rounded-2xl border border-slate-700">
                    <label class="text-[10px] text-slate-500 font-bold ml-1 uppercase">លេខកូដសម្ងាត់</label>
                    <input type="text" id="wifi-pass" value="password88" class="w-full bg-transparent p-1 font-bold text-indigo-300 outline-none">
                </div>
            </div>

            <!-- Band Selection -->
            <div class="grid grid-cols-2 gap-3">
                <button onclick="setBand('2.4')" id="b24" class="py-4 rounded-2xl border-2 border-indigo-600 bg-indigo-600/20 font-bold">
                    2.4 GHz <span class="block text-[8px] opacity-60">ចម្ងាយឆ្ងាយ</span>
                </button>
                <button onclick="setBand('5')" id="b5" class="py-4 rounded-2xl border border-slate-700 bg-slate-800/40 font-bold">
                    5.0 GHz <span class="block text-[8px] opacity-60">ល្បឿនលឿន</span>
                </button>
            </div>
        </div>

        <!-- Data Status -->
        <div class="glass rounded-3xl p-5 border-l-4 border-green-500">
            <div class="flex justify-between items-center mb-2">
                <span class="text-xs font-bold text-slate-400">ស្ថានភាពអ៊ីនធឺណិត</span>
                <span id="data-percent" class="text-xs font-bold text-green-400">95%</span>
            </div>
            <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden">
                <div id="data-bar" class="h-full bg-green-500 transition-all duration-1000" style="width: 95%"></div>
            </div>
            <p class="text-[10px] text-slate-500 mt-2 italic">* ប្រព័ន្ធនឹងបន្លឺសារ៉ែនអូតូ បើអ៊ីនធឺណិតអស់</p>
        </div>

    </main>

    <!-- Fixed Footer Action -->
    <div class="p-4 glass border-t border-slate-800 fixed bottom-0 w-full z-40">
        <button onclick="applySettings()" class="w-full bg-indigo-600 hover:bg-indigo-500 py-4 rounded-2xl font-black shadow-xl transition-transform active:scale-95 flex items-center justify-center gap-3">
            <i class="fas fa-save"></i> រក្សាទុក និងផ្សាយសញ្ញាភ្លាមៗ
        </button>
    </div>

    <!-- Audio Element for Siren -->
    <audio id="siren-audio" loop>
        <source src="https://www.soundjay.com/buttons/beep-01a.mp3" type="audio/mpeg">
    </audio>

    <script>
        let isSystemOn = false;
        let dataLevel = 95;
        let sirenActive = false;
        let currentBand = '2.4';
        let monitorInterval;
        const sirenAudio = document.getElementById('siren-audio');

        function toggleSystem() {
            isSystemOn = !isSystemOn;
            const knob = document.getElementById('switch-knob');
            const bg = document.getElementById('master-switch');
            const radar = document.getElementById('radar-ui');
            const icon = document.getElementById('wifi-icon');

            if(isSystemOn) {
                knob.style.transform = "translateX(32px)";
                knob.classList.replace('bg-slate-400', 'bg-white');
                bg.classList.replace('bg-slate-800', 'bg-indigo-600');
                radar.classList.add('scanning');
                icon.classList.replace('text-slate-600', 'text-indigo-400');
                startDataConsumption();
                startDistanceMonitor();
            } else {
                knob.style.transform = "translateX(0px)";
                knob.classList.replace('bg-white', 'bg-slate-400');
                bg.classList.replace('bg-indigo-600', 'bg-slate-800');
                radar.classList.remove('scanning');
                icon.classList.replace('text-indigo-400', 'text-slate-600');
                stopDataConsumption();
                stopDistanceMonitor();
                stopSiren();
            }
        }

        function setBand(band) {
            currentBand = band;
            const b24 = document.getElementById('b24');
            const b5 = document.getElementById('b5');
            if(band === '2.4') {
                b24.className = "py-4 rounded-2xl border-2 border-indigo-600 bg-indigo-600/20 font-bold";
                b5.className = "py-4 rounded-2xl border border-slate-700 bg-slate-800/40 font-bold text-slate-500";
            } else {
                b5.className = "py-4 rounded-2xl border-2 border-indigo-600 bg-indigo-600/20 font-bold";
                b24.className = "py-4 rounded-2xl border border-slate-700 bg-slate-800/40 font-bold text-slate-500";
            }
        }

        function applySettings() {
            const name = document.getElementById('wifi-name').value;
            alert("បានរក្សាទុក! ឈ្មោះ '" + name + "' ត្រូវបានផ្សព្វផ្សាយក្នុងប្រព័ន្ធ " + currentBand + "GHz ។ អ្នកដទៃអាចភ្ជាប់បានឥឡូវនេះ។");
            if(!isSystemOn) toggleSystem();
        }

        function startDataConsumption() {
            monitorInterval = setInterval(() => {
                if(dataLevel > 0) {
                    dataLevel -= 2; // បង្ហាញពីការប្រើប្រាស់ Data
                    updateDataUI();
                } else {
                    triggerSiren();
                }
            }, 3000);
        }

        function updateDataUI() {
            const bar = document.getElementById('data-bar');
            const text = document.getElementById('data-percent');
            bar.style.width = dataLevel + "%";
            text.innerText = dataLevel + "%";
            if(dataLevel < 20) bar.className = "h-full bg-red-500";
        }

        function triggerSiren() {
            sirenActive = true;
            document.getElementById('emergency-overlay').style.display = "flex";
            sirenAudio.play().catch(e => console.log("Audio play blocked by browser"));
            // ប្រើ Vibration ប្រសិនបើជា Mobile
            if(navigator.vibrate) navigator.vibrate([500, 200, 500, 200, 500]);
        }

        function stopSiren() {
            sirenActive = false;
            document.getElementById('emergency-overlay').style.display = "none";
            sirenAudio.pause();
            sirenAudio.currentTime = 0;
            dataLevel = 100; // Reset Data
            updateDataUI();
        }

        function startDistanceMonitor() {
            window.distTimer = setInterval(() => {
                const randomDist = (Math.random() * 10 + 0.5).toFixed(1);
                document.getElementById('dist-val').innerHTML = `${randomDist} <span class="text-xl text-slate-600">M</span>`;
            }, 2000);
        }

        function stopDistanceMonitor() {
            clearInterval(window.distTimer);
            document.getElementById('dist-val').innerHTML = `0.0 <span class="text-xl text-slate-600">M</span>`;
        }

        function stopDataConsumption() {
            clearInterval(monitorInterval);
        }
    </script>
</body>
</html>

```
# Bull-by-passport
