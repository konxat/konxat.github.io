---
layout: games
permalink: /games/
title: games
nav: true
nav_order: 8
---

<div>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Radiation Track Lab</title>
    <style>
        :root {
            --ink: #14213d;
            --muted: #5e6b7d;
            --paper: #f7f9fc;
            --accent: #ffb703;
            --cyan: #11b5c7;
            --danger: #ef476f;
        }

        * { box-sizing: border-box; }

        body {
            margin: 0;
            min-height: 100vh;
            color: var(--ink);
            background: #e9eef5;
            font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
        }

        button { font: inherit; }

        .shell {
            width: min(1440px, 100%);
            min-height: 100vh;
            margin: auto;
            background: var(--paper);
        }

        header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 24px;
            padding: 20px clamp(18px, 4vw, 56px);
            color: white;
            background: #14213d;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 14px;
        }

        .atom {
            display: grid;
            width: 44px;
            height: 44px;
            place-items: center;
            border: 2px solid var(--cyan);
            border-radius: 50%;
            color: var(--accent);
            font-size: 25px;
        }

        h1 { margin: 0; font-size: clamp(1.25rem, 3vw, 1.8rem); }
        .eyebrow { margin: 2px 0 0; color: #9edfe8; font-size: .75rem; letter-spacing: .12em; text-transform: uppercase; }
        .header-note { max-width: 390px; color: #c9d2e0; font-size: .86rem; text-align: right; }

        main { padding: 28px clamp(14px, 4vw, 56px) 40px; }

        .lab {
            display: grid;
            grid-template-columns: minmax(230px, 280px) minmax(0, 1fr);
            gap: 22px;
        }

        .controls, .stage-card, .analysis {
            border: 1px solid #dbe2ec;
            border-radius: 14px;
            background: white;
            box-shadow: 0 8px 28px rgba(20, 33, 61, .06);
        }

        .controls { padding: 22px; }
        .section-label {
            margin: 0 0 10px;
            color: var(--muted);
            font-size: .72rem;
            font-weight: 800;
            letter-spacing: .12em;
            text-transform: uppercase;
        }

        .radiation-list { display: grid; gap: 9px; }

        .radiation-btn {
            width: 100%;
            padding: 13px 14px;
            border: 2px solid transparent;
            border-radius: 9px;
            color: var(--ink);
            background: #eef2f7;
            cursor: pointer;
            text-align: left;
            transition: transform .15s, border-color .15s, background .15s;
        }

        .radiation-btn:hover { transform: translateX(3px); }
        .radiation-btn.active { border-color: var(--type-color); background: white; }
        .radiation-btn strong { color: var(--type-color); }
        .radiation-btn small { display: block; margin-top: 3px; color: var(--muted); }

        .slider-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin: 22px 0 7px;
        }

        input[type="range"] { width: 100%; accent-color: var(--cyan); }

        .action {
            width: 100%;
            margin-top: 22px;
            padding: 14px;
            border: 0;
            border-radius: 9px;
            color: #14213d;
            background: var(--accent);
            cursor: pointer;
            font-weight: 800;
            box-shadow: 0 4px 0 #d89500;
        }

        .action:active { transform: translateY(3px); box-shadow: 0 1px 0 #d89500; }

        .clear {
            width: 100%;
            margin-top: 12px;
            padding: 10px;
            border: 1px solid #ccd5e0;
            border-radius: 8px;
            color: var(--muted);
            background: white;
            cursor: pointer;
        }

        .explain {
            margin-top: 20px;
            padding-top: 16px;
            border-top: 1px solid #e2e7ee;
            color: var(--muted);
            font-size: .85rem;
            line-height: 1.5;
        }

        .stage-card { min-width: 0; overflow: hidden; }

        .stage-head {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 14px;
            padding: 16px 20px;
            border-bottom: 1px solid #dfe6ef;
        }

        .stage-head h2 { margin: 0; font-size: 1.05rem; }
        .legend { display: flex; gap: 14px; color: var(--muted); font-size: .76rem; }
        .legend span::before { content: ""; display: inline-block; width: 8px; height: 8px; margin-right: 5px; border-radius: 50%; background: currentColor; }

        .canvas-wrap { position: relative; height: 440px; background: #091321; }
        canvas { display: block; width: 100%; height: 100%; }
        .canvas-tip {
            position: absolute;
            left: 50%;
            top: 16px;
            transform: translateX(-50%);
            padding: 6px 11px;
            border: 1px solid rgba(255,255,255,.15);
            border-radius: 999px;
            color: #c8d5e5;
            background: rgba(0,0,0,.35);
            font-size: .72rem;
            white-space: nowrap;
            pointer-events: none;
        }

        .results {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            border-top: 1px solid #dfe6ef;
        }

        .result { padding: 15px 18px; }
        .result + .result { border-left: 1px solid #dfe6ef; }
        .result-name { font-weight: 800; }
        .result-row { display: flex; justify-content: space-between; gap: 10px; margin-top: 7px; color: var(--muted); font-size: .8rem; }
        .result-row strong { color: var(--ink); }
        .meter { height: 5px; margin-top: 7px; overflow: hidden; border-radius: 5px; background: #e6eaf0; }
        .meter span { display: block; height: 100%; background: var(--cyan); transition: width .3s; }

        .analysis {
            grid-column: 1 / -1;
            padding: 20px 24px;
        }

        .analysis h2 { margin: 0 0 8px; font-size: 1rem; }
        .analysis-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
        .insight { padding: 14px; border-left: 3px solid var(--cyan); background: #f3f8fa; color: var(--muted); font-size: .86rem; line-height: 1.45; }
        .insight strong { display: block; margin-bottom: 4px; color: var(--ink); }
        .disclaimer { margin: 17px 0 0; color: var(--muted); font-size: .74rem; }

        @media (max-width: 850px) {
            .lab { grid-template-columns: 1fr; }
            .controls { display: grid; grid-template-columns: 1fr 1fr; gap: 16px 22px; }
            .controls > .section-label { grid-column: 1 / -1; }
            .radiation-list, .dose-controls { min-width: 0; }
            .explain { margin-top: 0; padding: 0; border: 0; }
            .analysis { grid-column: auto; }
            .analysis-grid { grid-template-columns: 1fr; }
        }

        @media (max-width: 600px) {
            header { align-items: flex-start; }
            .header-note { display: none; }
            .controls { display: block; }
            .canvas-wrap { height: 400px; }
            .results { grid-template-columns: 1fr; }
            .result + .result { border-left: 0; border-top: 1px solid #dfe6ef; }
            .legend { display: none; }
        }
    </style>
</head>
<body>
    <div class="shell">
        <header>
            <div class="brand">
                <div class="atom" aria-hidden="true">⚛</div>
                <div>
                    <p class="eyebrow">Interactive physics</p>
                    <h1>Radiation Track Lab</h1>
                </div>
            </div>
            <div class="header-note">One beam, three materials. Compare ionization tracks and DNA exposure in real time.</div>
        </header>

        <main>
            <div class="lab">
                <aside class="controls" aria-label="Experiment controls">
                    <div>
                        <p class="section-label">1 · Select radiation</p>
                        <div class="radiation-list">
                            <button class="radiation-btn active" data-type="alpha" style="--type-color:#ffadad">
                                <strong>Alpha (α)</strong>
                                <small>Heavy · densely ionizing</small>
                            </button>
                            <button class="radiation-btn" data-type="beta" style="--type-color:#70d6ff">
                                <strong>Beta (β⁻)</strong>
                                <small>Electron · scattered track</small>
                            </button>
                            <button class="radiation-btn" data-type="gamma" style="--type-color:#ffd166">
                                <strong>Gamma (γ)</strong>
                                <small>Photon · sparse interactions</small>
                            </button>
                        </div>
                    </div>

                    <div class="dose-controls">
                        <div class="slider-row">
                            <span class="section-label" style="margin:0">2 · Beam dose</span>
                            <strong id="doseLabel">12 particles</strong>
                        </div>
                        <input id="dose" type="range" min="4" max="30" value="12" aria-label="Number of particles">
                        <button class="action" id="fire">Launch experiment</button>
                        <button class="clear" id="clear">Clear chamber</button>
                        <div class="explain" id="radiationExplain">
                            Alpha particles lose energy in many close collisions, producing a short, dense, nearly straight track.
                        </div>
                    </div>
                </aside>

                <section class="stage-card">
                    <div class="stage-head">
                        <h2>Particle chamber · equal path length</h2>
                        <div class="legend">
                            <span style="color:#fff">track</span>
                            <span style="color:#ff7b7b">ionization</span>
                            <span style="color:#8de969">DNA model</span>
                        </div>
                    </div>
                    <div class="canvas-wrap">
                        <canvas id="chamber" aria-label="Particle tracks through air, water, and aluminum"></canvas>
                        <div class="canvas-tip">Same incident beam · compare the resulting tracks</div>
                    </div>
                    <div class="results" id="results">
                        <div class="result" data-medium="air">
                            <div class="result-name">Air <small>· 0.001 g/cm³</small></div>
                            <div class="result-row"><span>Escaped</span><strong>—</strong></div>
                            <div class="meter"><span style="width:0%"></span></div>
                        </div>
                        <div class="result" data-medium="water">
                            <div class="result-name">Water <small>· 1.0 g/cm³</small></div>
                            <div class="result-row"><span>Escaped</span><strong>—</strong></div>
                            <div class="meter"><span style="width:0%"></span></div>
                        </div>
                        <div class="result" data-medium="aluminum">
                            <div class="result-name">Aluminum <small>· 2.7 g/cm³</small></div>
                            <div class="result-row"><span>Escaped</span><strong>—</strong></div>
                            <div class="meter"><span style="width:0%"></span></div>
                        </div>
                    </div>
                </section>

                <section class="analysis">
                    <h2>What to investigate</h2>
                    <div class="analysis-grid">
                        <div class="insight"><strong>Track shape</strong>Why is an alpha track straighter than a beta track? Discuss mass, charge, and momentum transfer.</div>
                        <div class="insight"><strong>Stopping power</strong>Does higher density always mean more interactions? Compare range, energy loss, and the type of radiation.</div>
                        <div class="insight"><strong>DNA connection</strong>Ionization in tissue can create reactive water species and direct DNA lesions. Count how many tracks reach the DNA model.</div>
                    </div>
                    <p class="disclaimer">Educational model: ranges and event probabilities are qualitative and normalized for equal display distance; they are not dosimetry predictions. Real interactions also depend strongly on particle energy and material composition.</p>
                </section>
            </div>
        </main>
    </div>

    <script>
        const canvas = document.getElementById('chamber');
        const ctx = canvas.getContext('2d');
        const fireButton = document.getElementById('fire');
        const clearButton = document.getElementById('clear');
        const doseInput = document.getElementById('dose');
        const doseLabel = document.getElementById('doseLabel');
        const radiationExplain = document.getElementById('radiationExplain');
        const resultElements = [...document.querySelectorAll('.result')];

        const radiation = {
            alpha: {
                color: '#ffadad',
                explanation: 'Alpha particles lose energy in many close collisions, producing a short, dense, nearly straight track.',
                range: { air: .72, water: .24, aluminum: .13 },
                scatter: { air: .025, water: .035, aluminum: .045 },
                eventRate: { air: .25, water: .55, aluminum: .72 }
            },
            beta: {
                color: '#70d6ff',
                explanation: 'Light beta particles are easily deflected, so their thin tracks zig-zag and become more irregular in denser media.',
                range: { air: 1.0, water: .66, aluminum: .42 },
                scatter: { air: .10, water: .23, aluminum: .29 },
                eventRate: { air: .06, water: .18, aluminum: .27 }
            },
            gamma: {
                color: '#ffd166',
                explanation: 'Gamma photons can travel far without interacting. When an interaction occurs, a secondary electron forms part of the visible track.',
                range: { air: 1.0, water: .91, aluminum: .77 },
                scatter: { air: .03, water: .13, aluminum: .18 },
                eventRate: { air: .015, water: .055, aluminum: .10 }
            }
        };

        const media = [
            { key: 'air', name: 'AIR', density: 'very low', background: '#102337' },
            { key: 'water', name: 'WATER', density: 'liquid', background: '#0b3444' },
            { key: 'aluminum', name: 'ALUMINUM', density: 'solid', background: '#303b49' }
        ];

        let state = { type: 'alpha', dose: 12, particles: [], completed: { air: 0, water: 0, aluminum: 0 } };

        function resizeCanvas() {
            const rect = canvas.getBoundingClientRect();
            const ratio = window.devicePixelRatio || 1;
            canvas.width = Math.round(rect.width * ratio);
            canvas.height = Math.round(rect.height * ratio);
            ctx.setTransform(ratio, 0, 0, ratio, 0, 0);
            draw();
        }

        function getGeometry() {
            const width = canvas.getBoundingClientRect().width;
            const height = canvas.getBoundingClientRect().height;
            const laneWidth = width / 3;
            return { width, height, laneWidth, top: 76, bottom: height - 72 };
        }

        function drawBackground() {
            const { width, height, laneWidth, top, bottom } = getGeometry();
            ctx.clearRect(0, 0, width, height);

            media.forEach((medium, index) => {
                const x = index * laneWidth;
                ctx.fillStyle = medium.background;
                ctx.fillRect(x, 0, laneWidth, height);

                ctx.fillStyle = 'rgba(255,255,255,.94)';
                ctx.font = '800 15px Inter, sans-serif';
                ctx.textAlign = 'center';
                ctx.fillText(medium.name, x + laneWidth / 2, 52);

                ctx.font = '11px Inter, sans-serif';
                ctx.fillStyle = 'rgba(255,255,255,.55)';
                ctx.fillText(medium.density + ' density', x + laneWidth / 2, 69);

                if (medium.key === 'air') drawAirTexture(x, laneWidth, height);
                if (medium.key === 'water') drawWaterTexture(x, laneWidth, height);
                if (medium.key === 'aluminum') drawAluminumTexture(x, laneWidth, height);

                ctx.strokeStyle = 'rgba(255,255,255,.12)';
                ctx.lineWidth = 1;
                ctx.beginPath();
                ctx.moveTo(x + 1, 0);
                ctx.lineTo(x + 1, height);
                ctx.stroke();

                drawDNA(x + laneWidth / 2, bottom + 8);

                ctx.fillStyle = 'rgba(255,255,255,.5)';
                ctx.font = '10px Inter, sans-serif';
                ctx.fillText('DNA model', x + laneWidth / 2, bottom + 34);
            });

            ctx.setLineDash([5, 7]);
            ctx.strokeStyle = 'rgba(255,255,255,.13)';
            media.forEach((_, i) => {
                ctx.beginPath();
                ctx.moveTo(i * laneWidth + laneWidth / 2, top);
                ctx.lineTo(i * laneWidth + laneWidth / 2, bottom);
                ctx.stroke();
            });
            ctx.setLineDash([]);
        }

        function seededNoise(seed) {
            const x = Math.sin(seed * 12.9898) * 43758.5453;
            return x - Math.floor(x);
        }

        function drawAirTexture(x, width, height) {
            ctx.fillStyle = 'rgba(255,255,255,.12)';
            for (let i = 0; i < 18; i++) {
                const px = x + seededNoise(i + 1) * width;
                const py = 90 + seededNoise(i + 40) * (height - 145);
                ctx.beginPath();
                ctx.arc(px, py, 1.4, 0, Math.PI * 2);
                ctx.fill();
            }
        }

        function drawWaterTexture(x, width, height) {
            ctx.strokeStyle = 'rgba(80,210,230,.12)';
            for (let y = 90; y < height - 50; y += 24) {
                ctx.beginPath();
                for (let px = x; px <= x + width; px += 8) {
                    const py = y + Math.sin((px + y) * .06) * 2;
                    if (px === x) ctx.moveTo(px, py); else ctx.lineTo(px, py);
                }
                ctx.stroke();
            }
        }

        function drawAluminumTexture(x, width) {
            ctx.strokeStyle = 'rgba(255,255,255,.08)';
            for (let i = 1; i < 8; i++) {
                ctx.beginPath();
                ctx.moveTo(x + width * i / 8, 82);
                ctx.lineTo(x + width * i / 8, getGeometry().bottom - 3);
                ctx.stroke();
            }
        }

        function drawDNA(x, y) {
            ctx.save();
            ctx.translate(x, y);
            ctx.strokeStyle = '#8de969';
            ctx.lineWidth = 2;
            ctx.beginPath();
            for (let i = -18; i <= 18; i += 2) {
                const py = (i + 18) * .5;
                const px = Math.sin(i * .35) * 7;
                if (i === -18) ctx.moveTo(px, py); else ctx.lineTo(px, py);
            }
            ctx.stroke();
            ctx.beginPath();
            for (let i = -18; i <= 18; i += 2) {
                const py = (i + 18) * .5;
                const px = -Math.sin(i * .35) * 7;
                if (i === -18) ctx.moveTo(px, py); else ctx.lineTo(px, py);
            }
            ctx.stroke();
            ctx.restore();
        }

        function launch() {
            clearChamber(false);
            const { laneWidth, top, bottom } = getGeometry();
            const type = radiation[state.type];
            state.completed = { air: 0, water: 0, aluminum: 0 };

            media.forEach((medium, lane) => {
                const maxLength = type.range[medium.key];
                for (let i = 0; i < state.dose; i++) {
                    const startX = lane * laneWidth + laneWidth / 2 + (Math.random() - .5) * laneWidth * .34;
                    const rangeNoise = .8 + Math.random() * .4;
                    state.particles.push({
                        lane,
                        medium: medium.key,
                        x: startX,
                        y: top + i * 2.2,
                        lastEventY: top,
                        direction: 0,
                        progress: 0,
                        range: Math.min(1, maxLength * rangeNoise),
                        scatter: type.scatter[medium.key],
                        eventRate: type.eventRate[medium.key],
                        type: state.type,
                        color: type.color,
                        path: [{ x: startX, y: top }],
                        events: [],
                        done: false,
                        startDelay: i * 70 + lane * 18,
                        born: performance.now(),
                        bottom
                    });
                }
            });
            updateResults();
        }

        function step(now) {
            const { bottom, top, laneWidth } = getGeometry();
            state.particles.forEach(particle => {
                if (particle.done || now - particle.born < particle.startDelay) return;

                const targetY = top + (bottom - top) * particle.range;
                if (particle.type === 'gamma' && Math.random() < .68) {
                    particle.direction *= .98;
                } else {
                    particle.direction += (Math.random() - .5) * particle.scatter * 2.5;
                }
                particle.direction = Math.max(-.55, Math.min(.55, particle.direction));
                particle.x += particle.direction * 3.2;

                const minX = particle.lane * laneWidth + 10;
                const maxX = (particle.lane + 1) * laneWidth - 10;
                particle.x = Math.max(minX, Math.min(maxX, particle.x));
                particle.y += 2.8;
                particle.path.push({ x: particle.x, y: particle.y });

                const interactionChance = particle.eventRate;
                if (particle.y - particle.lastEventY > 7 && Math.random() < interactionChance) {
                    particle.events.push({ x: particle.x, y: particle.y, size: particle.type === 'alpha' ? 3.5 : 2.2 });
                    particle.lastEventY = particle.y;
                }

                if (particle.y >= targetY || particle.y >= bottom) {
                    particle.done = true;
                    particle.y = Math.min(particle.y, targetY);
                    if (particle.range >= .98) state.completed[particle.medium]++;
                }
            });
            draw();
            updateResults();
            requestAnimationFrame(step);
        }

        function draw() {
            drawBackground();
            state.particles.forEach(particle => {
                if (!particle.path.length) return;
                ctx.strokeStyle = particle.color;
                ctx.globalAlpha = particle.type === 'gamma' ? .78 : .58;
                ctx.lineWidth = particle.type === 'alpha' ? 1.8 : 1.1;
                ctx.beginPath();
                particle.path.forEach((point, i) => {
                    if (i === 0) ctx.moveTo(point.x, point.y); else ctx.lineTo(point.x, point.y);
                });
                ctx.stroke();

                ctx.globalAlpha = .9;
                ctx.fillStyle = '#ff7b7b';
                particle.events.forEach(event => {
                    ctx.beginPath();
                    ctx.arc(event.x, event.y, event.size, 0, Math.PI * 2);
                    ctx.fill();
                });
                ctx.globalAlpha = 1;

                if (!particle.done && particle.path.length) {
                    const head = particle.path[particle.path.length - 1];
                    ctx.fillStyle = particle.color;
                    ctx.shadowColor = particle.color;
                    ctx.shadowBlur = 9;
                    ctx.beginPath();
                    ctx.arc(head.x, head.y, particle.type === 'alpha' ? 3.2 : 2.3, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.shadowBlur = 0;
                }
            });
        }

        function updateResults() {
            resultElements.forEach(element => {
                const medium = element.dataset.medium;
                const launched = state.particles.filter(p => p.medium === medium).length;
                const escaped = state.completed[medium];
                const percent = launched ? Math.round(escaped / launched * 100) : 0;
                element.querySelector('strong').textContent = launched ? `${escaped}/${launched}` : '—';
                element.querySelector('.meter span').style.width = `${percent}%`;
            });
        }

        function clearChamber(resetResults = true) {
            state.particles = [];
            if (resetResults) {
                state.completed = { air: 0, water: 0, aluminum: 0 };
                updateResults();
            }
            draw();
        }

        document.querySelectorAll('.radiation-btn').forEach(button => {
            button.addEventListener('click', () => {
                document.querySelectorAll('.radiation-btn').forEach(item => item.classList.remove('active'));
                button.classList.add('active');
                state.type = button.dataset.type;
                radiationExplain.textContent = radiation[state.type].explanation;
                clearChamber();
            });
        });

        doseInput.addEventListener('input', () => {
            state.dose = Number(doseInput.value);
            doseLabel.textContent = `${state.dose} particles`;
        });
        fireButton.addEventListener('click', launch);
        clearButton.addEventListener('click', () => clearChamber());
        window.addEventListener('resize', resizeCanvas);

        resizeCanvas();
        requestAnimationFrame(step);
    </script>
</body>
</html>

  
</div>

