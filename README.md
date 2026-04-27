index.html ```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>DARK & DEMIAN - VIP PANEL</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&family=JetBrains+Mono:wght@400;700&display=swap');
        
        :root {
            --primary: #9333ea;
            --secondary: #06b6d4;
            --bg: #050505;
        }

        body {
            background-color: var(--bg);
            color: #e2e8f0;
            font-family: 'JetBrains+Mono', monospace;
            margin: 0;
            overflow: hidden;
            height: 100vh;
        }

        .orbitron { font-family: 'Orbitron', sans-serif; }

        /* Efecto de fondo animado */
        .scanline {
            width: 100%;
            height: 100px;
            z-index: 10;
            background: linear-gradient(0deg, rgba(0, 0, 0, 0) 0%, rgba(147, 51, 234, 0.1) 50%, rgba(0, 0, 0, 0) 100%);
            opacity: 0.1;
            position: absolute;
            bottom: 100%;
            animation: scanline 4s linear infinite;
        }
        @keyframes scanline {
            0% { bottom: 100%; }
            100% { bottom: -100%; }
        }

        /* Botones estilo Neumorfismo Oscuro */
        .btn-neon {
            background: #0a0a0a;
            border: 1px solid #1a1a1a;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);
            transition: all 0.3s;
        }
        .btn-neon:active {
            transform: scale(0.95);
            border-color: var(--secondary);
            box-shadow: 0 0 10px var(--secondary);
        }

        /* Menú de Modulos */
        #main-menu {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 90%;
            max-width: 380px;
            background: rgba(10, 10, 10, 0.95);
            border: 1px solid #222;
            border-radius: 25px;
            padding: 20px;
            z-index: 100;
            backdrop-filter: blur(10px);
        }

        /* Burbuja Flotante */
        #float-bubble {
            position: fixed;
            width: 55px;
            height: 55px;
            background: radial-gradient(circle, #9333ea, #581c87);
            border: 2px solid #06b6d4;
            border-radius: 50%;
            z-index: 999;
            display: none;
            align-items: center;
            justify-content: center;
            box-shadow: 0 0 20px rgba(6, 182, 212, 0.4);
            touch-action: none;
        }

        /* Switch toggle */
        .switch {
            width: 40px;
            height: 20px;
            background: #222;
            border-radius: 10px;
            position: relative;
        }
        .switch::before {
            content: '';
            position: absolute;
            width: 16px;
            height: 16px;
            background: #444;
            border-radius: 50%;
            top: 2px;
            left: 2px;
            transition: 0.3s;
        }
        .active .switch { background: #9333ea; }
        .active .switch::before { left: 22px; background: #06b6d4; }

        .hidden { display: none !important; }
    </style>
</head>
<body>
    <div class="scanline"></div>

    <!-- PANTALLA LOGIN -->
    <div id="login-view" class="flex flex-col items-center justify-center h-full p-6 text-center">
        <div class="mb-10">
            <h1 class="orbitron text-4xl font-black italic text-white">DARK & <span class="text-purple-600">DEMIAN</span></h1>
            <p class="text-[9px] tracking-[0.5em] text-zinc-500 mt-2 uppercase">System Deployment V10</p>
        </div>

        <div class="w-full max-w-xs space-y-3">
            <input type="text" id="user" placeholder="USUARIO VIP" class="w-full bg-zinc-900 border border-zinc-800 p-4 rounded-2xl outline-none focus:border-secondary text-xs text-center">
            <input type="password" id="pass" placeholder="PASSWORD" class="w-full bg-zinc-900 border border-zinc-800 p-4 rounded-2xl outline-none focus:border-secondary text-xs text-center">
            <button onclick="startApp()" class="w-full py-4 bg-purple-700 rounded-2xl orbitron font-bold text-xs shadow-lg active:bg-purple-600 transition-all">
                INICIAR PANEL
            </button>
        </div>
    </div>

    <!-- PANTALLA CARGA (CON LOGS DE TU VIDEO) -->
    <div id="load-view" class="hidden flex flex-col items-center justify-center h-full p-10">
        <div class="w-full space-y-4">
            <div class="flex justify-between items-end">
                <span class="orbitron text-[10px] text-secondary">INJECTING CORE...</span>
                <span id="percent" class="text-[10px]">0%</span>
            </div>
            <div class="h-1 bg-zinc-900 rounded-full overflow-hidden">
                <div id="progress" class="h-full bg-secondary w-0 transition-all"></div>
            </div>
            <div id="log-box" class="h-32 text-[8px] text-zinc-600 font-mono overflow-hidden flex flex-col justify-end">
                <!-- Los logs aparecerán aquí -->
            </div>
        </div>
    </div>

    <!-- BURBUJA -->
    <div id="float-bubble" onclick="toggleMenu()">
        <span class="orbitron text-white text-[11px] font-black italic">D&D</span>
    </div>

    <!-- MENÚ PRINCIPAL -->
    <div id="main-menu" class="hidden">
        <div class="flex justify-between items-center mb-6">
            <div class="orbitron text-xs font-bold text-secondary">DARK & DEMIAN VIP</div>
            <button onclick="toggleMenu()" class="text-zinc-600 hover:text-white">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
            </button>
        </div>

        <div class="space-y-2">
            <div onclick="toggleItem(this)" class="flex justify-between items-center p-3 rounded-xl bg-white/5 border border-white/5">
                <span class="text-[10px] font-bold">AIMBOT HEADSHOT</span>
                <div class="switch"></div>
            </div>
            <div onclick="toggleItem(this)" class="flex justify-between items-center p-3 rounded-xl bg-white/5 border border-white/5">
                <span class="text-[10px] font-bold">AIMLOCK PROXY</span>
                <div class="switch"></div>
            </div>
            <div onclick="toggleItem(this)" class="flex justify-between items-center p-3 rounded-xl bg-white/5 border border-white/5">
                <span class="text-[10px] font-bold">AUXILIO DE MIRA</span>
                <div class="switch"></div>
            </div>
            
            <div class="p-3">
                <div class="flex justify-between mb-2">
                    <span class="text-[10px] text-zinc-500">SENSI XIT CONTROL</span>
                    <span id="sensi-label" class="text-[10px] text-secondary">1.0x</span>
                </div>
                <input type="range" min="1" max="100" value="10" class="w-full accent-purple-600" oninput="updateSensi(this.value)">
            </div>
        </div>

        <div class="mt-6 pt-4 border-t border-white/5 flex justify-between items-center">
            <span class="text-[8px] text-zinc-600">VERSION 10.0 | SECURE BYPASS</span>
            <span class="text-[8px] text-green-500 font-bold">ONLINE</span>
        </div>
    </div>

    <script>
        const CRED = { u: "dark & demian", p: "demian xit" };
        const logs = [
            "Detectando Carpeta: /Android/data/com.dts.freefire",
            "Buscando: AIMBOT 90% N REAL.zip...",
            "Inyectando: Aimbot 97 Cabeza FF Max.7z",
            "Cargando Scripts: headshot.sh...",
            "Accediendo a: /Android/obb/com.dts.freefire",
            "Sincronizando Sensi XIT...",
            "Bypass Lite Activado.",
            "Panel Listo para el Combate."
        ];

        function startApp() {
            const u = document.getElementById('user').value.toLowerCase();
            const p = document.getElementById('pass').value;

            if (u === CRED.u && p === CRED.p) {
                document.getElementById('login-view').classList.add('hidden');
                document.getElementById('load-view').classList.remove('hidden');
                runLoading();
            } else {
                alert("DATOS INCORRECTOS");
            }
        }

        function runLoading() {
            let p = 0;
            let logIdx = 0;
            const bar = document.getElementById('progress');
            const perc = document.getElementById('percent');
            const lBox = document.getElementById('log-box');

            const int = setInterval(() => {
                p += 1;
                bar.style.width = p + "%";
                perc.innerText = p + "%";

                if (p % 12 === 0 && logIdx < logs.length) {
                    const line = document.createElement('p');
                    line.innerText = "> " + logs[logIdx];
                    lBox.appendChild(line);
                    logIdx++;
                }

                if (p >= 100) {
                    clearInterval(int);
                    document.getElementById('load-view').classList.add('hidden');
                    const bubble = document.getElementById('float-bubble');
                    bubble.style.display = 'flex';
                    bubble.style.left = '10px';
                    bubble.style.top = '40%';
                }
            }, 40)
        }

        // Lógica de arrastre de burbuja (para móvil)
        const bub = document.getElementById('float-bubble');
        let drag = false;
        let sX, sY, iX, iY;

        bub.addEventListener('touchstart', (e) => {
            drag = true;
            sX = e.touches[0].clientX;
            sY = e.touches[0].clientY;
            iX = bub.offsetLeft;
            iY = bub.offsetTop;
            bub.style.transition = 'none';
        });

        window.addEventListener('touchmove', (e) => {
            if (!drag) return;
            bub.style.left = (iX + (e.touches[0].clientX - sX)) + 'px';
            bub.style.top = (iY + (e.touches[0].clientY - sY)) + 'px';
        });

        window.addEventListener('touchend', () => {
            if (!drag) return;
            drag = false;
            bub.style.transition = '0.3s';
            if (bub.offsetLeft > window.innerWidth / 2) {
                bub.style.left = (window.innerWidth - 65) + 'px';
            } else {
                bub.style.left = '10px';
            }
        });

        function toggleMenu() {
            document.getElementById('main-menu').classList.toggle('hidden');
        }

        function toggleItem(el) {
            el.classList.toggle('active');
        }

        function updateSensi(v) {
            document.getElementById('sensi-label').innerText = (v/10).toFixed(1) + 'x';
        }
    </script>
</body>
</html>

```
