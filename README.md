<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Rythmo — Séquenceur de sons web</title>
<style>
  :root{
    --bg:#0b0e14; --panel:#141924; --line:#232a3a;
    --txt:#e8ecf5; --dim:#8b96ad; --acc:#5ee0c0; --acc2:#a78bfa;
  }
  *{box-sizing:border-box}
  body{
    margin:0; padding:28px 18px 60px; min-height:100vh;
    background:radial-gradient(1200px 600px at 50% -10%,#1b2436,#0b0e14 60%);
    color:var(--txt); font:16px/1.55 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  }
  .wrap{max-width:820px;margin:0 auto}
  h1{font-size:1.9rem;margin:0 0 4px;letter-spacing:-.02em}
  h1 span{color:var(--acc)}
  .sub{color:var(--dim);margin:0 0 24px}
  .card{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:18px;margin-bottom:16px}
  .row{display:flex;flex-wrap:wrap;gap:14px 20px;align-items:center}
  label{display:flex;flex-direction:column;gap:6px;font-size:.85rem;color:var(--dim)}
  label b{color:var(--txt);font-weight:600}
  input[type=range]{width:150px;accent-color:var(--acc)}
  button{
    background:#1d2534;color:var(--txt);border:1px solid var(--line);
    padding:9px 15px;border-radius:9px;cursor:pointer;font-size:.9rem;transition:.15s
  }
  button:hover{border-color:var(--acc);color:var(--acc)}
  button.primary{background:var(--acc);color:#06201a;border-color:transparent;font-weight:600}
  button.primary:hover{filter:brightness(1.1);color:#06201a}
  #grid{display:flex;flex-direction:column;gap:6px;overflow-x:auto}
  .lane{display:flex;align-items:center;gap:8px}
  .laneName{width:104px;flex:none;font-size:.8rem;color:var(--dim);text-align:right}
  .cells{display:flex;gap:4px}
  .cell{
    width:34px;height:34px;flex:none;border-radius:7px;cursor:pointer;
    background:#1a2130;border:1px solid var(--line);transition:.1s
  }
  .cell.on{background:var(--acc);border-color:var(--acc);box-shadow:0 0 12px #5ee0c055}
  .cell.kick.on{background:var(--acc2);border-color:var(--acc2);box-shadow:0 0 12px #a78bfa55}
  .cell.play{outline:2px solid #fff;outline-offset:1px}
  canvas{width:100%;height:110px;display:block;background:#0f1420;border:1px solid var(--line);border-radius:10px}
  .hint{color:var(--dim);font-size:.82rem;margin-top:10px}
  code{background:#0f1420;padding:2px 6px;border-radius:5px;color:var(--acc)}
</style>
</head>
<body>
<div class="wrap">
  <h1>Ryth<span>mo</span> — séquenceur de sons web</h1>
  <p class="sub">Tous les sons sont synthétisés et encodés en WAV dans le navigateur. Aucun fichier, aucune dépendance.</p>

  <div class="card">
    <div class="row">
      <button id="play" class="primary">▶ Lecture</button>
      <button id="stop">■ Stop</button>
      <label><b>Tempo : <span id="bpmV">110</span> BPM</b>
        <input type="range" id="bpm" min="50" max="200" value="110"></label>
      <label><b>Volume</b>
        <input type="range" id="vol" min="0" max="100" value="70"></label>
      <label><b>Mesures</b>
        <input type="range" id="bars" min="1" max="8" value="2"></label>
    </div>
  </div>

  <div class="card">
    <div id="grid"></div>
    <p class="hint">Cliquez sur les cases pour activer une percussion. Vos sons sont ensuite exportables en WAV.</p>
  </div>

  <div class="card">
    <canvas id="scope"></canvas>
    <div class="row" style="margin-top:14px">
      <button id="dl">⬇ Exporter le WAV</button>
      <button id="rnd">🎲 Aléatoire</button>
      <button id="clr">✕ Tout effacer</button>
    </div>
  </div>
</div>

<script>
/* ---------- 1. Synthèse : mêmes fonctions que votre code d'origine ---------- */
const SR = 8000;

function tone(dur, freq, gain, decay){
  const n = Math.round(SR * dur), b = new Float32Array(n);
  for (let i = 0; i < n; i++){
    const t = i / SR;
    b[i] = (Math.sin(2*Math.PI*freq*t)*.7 + Math.sin(2*Math.PI*freq*2*t)*.2)
           * Math.exp(-t*decay) * gain;
  }
  return b;
}

// Bruit blanc filtré, pour la basse continue (le "sss")
function noise(dur, gain, decay){
  const n = Math.round(SR * dur), b = new Float32Array(n);
  let prev = 0;
  for (let i = 0; i < n; i++){
    const w = Math.random()*2 - 1;
    prev = prev*0.72 + w*0.28;              // passe-bas simple
    b[i] = prev * Math.exp(-(i/SR)*decay) * gain;
  }
  return b;
}

// Coupe-bandes + fondu de sortie pour éviter les clics
function finalize(b, fade = 0.012){
  const out = new Float32Array(b.length);
  const f = Math.min(Math.round(SR*fade), b.length >> 1);
  for (let i = 0; i < b.length; i++){
    let s = b[i];
    if (s >  1) s =  1;
    if (s < -1) s = -1;
    let g = 1;
    if (i < f) g = i/f;
    else if (i > b.length-f) g = (b.length-i)/f;
    out[i] = s*g;
  }
  return out;
}

/* ---------- 2. Banque de sons ---------- */
const KICK = finalize(tone(0.16, 55, 0.85, 26));          // grave : votre son 55 Hz
const TAP  = finalize(tone(0.07, 110, 0.45, 55));         // aigu  : votre son 110 Hz
const SNR  = finalize(noise(0.13, 0.5, 30));
const HAT  = finalize(noise(0.04, 0.28, 90));

const TRACKS = [
  { name:'Grosse caisse', buf:KICK, cls:'kick' },
  { name:'Caisse claire', buf:SNR,  cls:''     },
  { name:'Charley',       buf:HAT,  cls:''     },
  { name:'Tap',           buf:TAP,  cls:''     }
];

/* ---------- 3. Encodage WAV (identique à votre script) ---------- */
function encodeWAV(samples){
  const len = samples.length;
  const buf = new ArrayBuffer(44 + len*2), v = new DataView(buf);
  const w = (o,s)=>{ for(let i=0;i<s.length;i++) v.setUint8(o+i, s.charCodeAt(i)); };
  w(0,'RIFF'); v.setUint32(4, 36+len*2, true); w(8,'WAVE');
  w(12,'fmt '); v.setUint32(16,16,true); v.setUint16(20,1,true); v.setUint16(22,1,true);
  v.setUint32(24,SR,true); v.setUint32(28,SR*2,true);
  v.setUint16(32,2,true); v.setUint16(34,16,true);
  w(36,'data'); v.setUint32(40, len*2, true);
  for (let i=0;i<len;i++){
    const s = Math.max(-1, Math.min(1, samples[i]));
    v.setInt16(44+i*2, s<0 ? s*0x8000 : s*0x7FFF, true);
  }
  const u = new Uint8Array(buf);
  let bin = '';
  for (let i=0;i<u.length;i+=0x8000) bin += String.fromCharCode.apply(null, u.subarray(i,i+0x8000));
  return 'data:audio/wav;base64,' + btoa(bin);
}

/* ---------- 4. Interface : grille ---------- */
const STEPS = 16;
let bars = 2;
const total = () => STEPS * bars;
let pattern = TRACKS.map(()=>new Array(total()).fill(false));

const grid = document.getElementById('grid');
function buildGrid(){
  grid.innerHTML = '';
  TRACKS.forEach((tr, ti)=>{
    const lane = document.createElement('div');
    lane.className = 'lane';
    const nm = document.createElement('div');
    nm.className = 'laneName'; nm.textContent = tr.name;
    lane.appendChild(nm);
    const cells = document.createElement('div');
    cells.className = 'cells';
    for (let s=0;s<total();s++){
      const c = document.createElement('div');
      c.className = 'cell ' + tr.cls + (pattern[ti][s] ? ' on' : '');
      c.dataset.ti = ti; c.dataset.s = s;
      if (s % 4 === 0) c.style.background = c.style.background; // repère visuel
      c.onclick = ()=>{
        pattern[ti][s] = !pattern[ti][s];
        c.classList.toggle('on', pattern[ti][s]);
        if (pattern[ti][s]) preview(ti);
      };
      cells.appendChild(c);
    }
    lane.appendChild(cells);
    grid.appendChild(lane);
  });
}

/* ---------- 5. Moteur audio ---------- */
let ctx = null, master = null, analyser = null;
let playing = false, timer = null, step = 0, nextTime = 0;

function audio(){
  if (!ctx){
    ctx = new (window.AudioContext || window.webkitAudioContext)();
    master = ctx.createGain();
    master.gain.value = document.getElementById('vol').value/100;
    analyser = ctx.createAnalyser();
    analyser.fftSize = 2048;
    master.connect(analyser); analyser.connect(ctx.destination);
  }
  if (ctx.state === 'suspended') ctx.resume();
  return ctx;
}

function preview(ti){
  audio();
  const src = ctx.createBufferSource();
  src.buffer = toAudioBuffer(TRACKS[ti].buf);
  src.connect(master); src.start();
}

function toAudioBuffer(f32){
  const b = ctx.createBuffer(1, f32.length, SR);
  b.copyToChannel(f32, 0);
  return b;
}

function schedule(){
  const spb = 60 / document.getElementById('bpm').value / 4; // croche
  while (nextTime < ctx.currentTime + 0.15){
    const s = step % total();
    TRACKS.forEach((tr, ti)=>{
      if (pattern[ti][s]){
        const src = ctx.createBufferSource();
        src.buffer = toAudioBuffer(tr.buf);
        src.connect(master); src.start(nextTime);
      }
    });
    markColumn(s);
    nextTime += spb;
    step++;
  }
  timer = setTimeout(schedule, 40);
}

let lastCol = -1;
function markColumn(s){
  const cells = grid.querySelectorAll('.cell');
  const per = total();
  cells.forEach(c=>c.classList.remove('play'));
  if (s === lastCol) return;
  lastCol = s;
  cells.forEach(c=>{ if (+c.dataset.s === s) c.classList.add('play'); });
}

document.getElementById('play').onclick = ()=>{
  audio();
  if (playing) return;
  playing = true; step = 0; nextTime = ctx.currentTime + 0.06;
  schedule();
  document.getElementById('play').textContent = '▶ Lecture…';
};
document.getElementById('stop').onclick = ()=>{
  playing = false; clearTimeout(timer); lastCol = -1;
  grid.querySelectorAll('.cell').forEach(c=>c.classList.remove('play'));
  document.getElementById('play').textContent = '▶ Lecture';
};

/* ---------- 6. Contrôles ---------- */
document.getElementById('bpm').oninput = e=>{
  document.getElementById('bpmV').textContent = e.target.value;
};
document.getElementById('vol').oninput = e=>{
  if (master) master.gain.value = e.target.value/100;
};
document.getElementById('bars').oninput = e=>{
  const n = +e.target.value, old = pattern;
  pattern = TRACKS.map((_, ti)=>{
    const arr = new Array(STEPS*n).fill(false);
    for (let i=0;i<old[ti].length;i++) arr[i] = old[ti][i];
    return arr;
  });
  buildGrid();
};
document.getElementById('rnd').onclick = ()=>{
  pattern = TRACKS.map((_, ti)=>{
    const p = [0.25, 0.2, 0.5, 0.15][ti];
    return Array.from({length: total()}, (_, i)=> Math.random() < p || i===0 && ti===0);
  });
  buildGrid();
};
document.getElementById('clr').onclick = ()=>{
  pattern = TRACKS.map(()=>new Array(total()).fill(false));
  buildGrid();
};

/* Export WAV du motif complet */
document.getElementById('dl').onclick = ()=>{
  const spb = 60 / +document.getElementById('bpm').value / 4;
  const len = Math.ceil(total()*spb*SR) + SR;
  const out = new Float32Array(len);
  for (let s=0;s<total();s++){
    const off = Math.round(s*spb*SR);
    TRACKS.forEach((tr, ti)=>{
      if (!pattern[ti][s]) return;
      const b = tr.buf;
      for (let i=0;i<b.length && off+i<len;i++) out[off+i] += b[i]*0.9;
    });
  }
  const a = new Audio(encodeWAV(finalize(out)));
  a.src = encodeWAV(finalize(out));
  const blobUrl = URL.createObjectURL(dataURLtoBlob(encodeWAV(finalize(out))));
  const link = document.createElement('a');
  link.href = blobUrl; link.download = 'rythmo.wav'; link.click();
  setTimeout(()=>URL.revokeObjectURL(blobUrl), 4000);
};

function dataURLtoBlob(durl){
  const b64 = durl.split(',')[1], bin = atob(b64), u = new Uint8Array(bin.length);
  for (let i=0;i<bin.length;i++) u[i] = bin.charCodeAt(i);
  return new Blob([u], {type:'audio/wav'});
}

/* ---------- 7. Oscilloscope ---------- */
const cv = document.getElementById('scope'), cx = cv.getContext('2d');
function draw(){
  requestAnimationFrame(draw);
  const w = cv.width = cv.clientWidth * devicePixelRatio;
  const h = cv.height = cv.clientHeight * devicePixelRatio;
  cx.clearRect(0,0,w,h);
  cx.strokeStyle = '#5ee0c0'; cx.lineWidth = 2*devicePixelRatio;
  cx.beginPath();
  if (analyser){
    const d = new Uint8Array(analyser.fftSize);
    analyser.getByteTimeDomainData(d);
    for (let i=0;i<d.length;i++){
      const x = i/d.length*w, y = h/2 + (d[i]-128)/128*h*0.45;
      i ? cx.lineTo(x,y) : cx.moveTo(x,y);
    }
  } else {
    cx.moveTo(0,h/2); cx.lineTo(w,h/2);
  }
  cx.stroke();
}

/* ---------- 8. Motif de départ (votre boucle d'origine) ---------- */
pattern[0][0] = true;  pattern[0][6] = true;   // grosse caisse
pattern[3][4] = true;  pattern[3][12] = true;  // tap
buildGrid();
draw();
</script>
</body>
</html>
