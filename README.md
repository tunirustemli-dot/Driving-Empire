<!doctype html>
<html lang="az">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Driving Empire — Prototip</title>
  <style>
    html,body{margin:0;height:100%;overflow:hidden;background:#0b0f14;color:#e6edf3;font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
    canvas#c{display:block;width:100vw;height:100vh}
    #top{position:fixed;top:14px;left:14px;right:14px;display:flex;justify-content:space-between;align-items:center;pointer-events:none;z-index:10}
    .pill{pointer-events:auto;background:rgba(15,21,29,.82);border:1px solid rgba(255,255,255,.12);border-radius:10px;padding:8px 12px;font-size:13px;backdrop-filter:blur(8px)}
    #hud{position:fixed;bottom:16px;left:16px;background:rgba(15,21,29,.86);border:1px solid rgba(255,255,255,.12);border-radius:12px;padding:12px 14px;min-width:210px;z-index:10}
    #hud .spd{font-size:28px;font-weight:700;line-height:1}
    #hud .sub{font-size:12px;color:#9fb0c2;margin-top:4px}
    #mapWrap{position:fixed;bottom:16px;right:16px;width:156px;height:156px;border-radius:12px;overflow:hidden;border:1px solid rgba(255,255,255,.14);background:rgba(11,15,20,.9);z-index:10}
    #notice{position:fixed;top:64px;left:50%;transform:translateX(-50%);background:rgba(20,28,38,.92);border:1px solid rgba(255,255,255,.16);padding:8px 14px;border-radius:999px;font-size:13px;display:none;z-index:20}
    button{background:#1c2735;color:#e6edf3;border:1px solid rgba(255,255,255,.15);border-radius:8px;padding:6px 10px;cursor:pointer;font-size:12px}
    button:hover{background:#263548}
  </style>
</head>
<body>
  <div id="top">
    <div class="pill"><b>Driving Empire</b> · WASD / Oxlar: Sür · Boşluq: Əyləc · R: Sıfırla · C: Kamera</div>
    <div class="pill" style="display:flex;gap:8px;align-items:center">
      <span id="sig">İşıqfor: YAŞIL</span>
      <button id="btnSave">Yadda saxla</button>
      <button id="btnReset">Mərkəzə qaytar</button>
    </div>
  </div>
  <div id="notice"></div>
  <div id="hud">
    <div class="spd"><span id="kmh">0</span> <span style="font-size:13px;font-weight:500;color:#9fb0c2">km/s</span></div>
    <div class="sub" id="pos">X: 0 · Z: 0 · Bal: 0</div>
  </div>
  <div id="mapWrap"><canvas id="minimap" width="156" height="156"></canvas></div>
  <canvas id="c"></canvas>

  <script>
  (() => {
    const SAVE_KEY = 'bakiSurucuSave_v1';
    const canvas = document.getElementById('c');
    const ctx = canvas.getContext('2d');
    const mini = document.getElementById('minimap');
    const mctx = mini.getContext('2d');
    const noticeEl = document.getElementById('notice');

    const msg = (t) => {
      noticeEl.textContent = t;
      noticeEl.style.display = 'block';
      clearTimeout(msg._t);
      msg._t = setTimeout(() => { noticeEl.style.display = 'none'; }, 2000);
    };

    const state = {
      x: 0, z: 0, angle: 0, speed: 0,
      camMode: 0, score: 0,
      target: { x: 140, z: -120 }
    };

    try {
      const saved = JSON.parse(localStorage.getItem(SAVE_KEY) || 'null');
      if (saved && Number.isFinite(saved.x) && Number.isFinite(saved.z)) {
        Object.assign(state, saved);
      }
    } catch {}

    const buildings = [];
    for (let gx = -5; gx <= 5; gx++) {
      for (let gz = -5; gz <= 5; gz++) {
        if ((gx === 0 && gz === 0) || Math.abs(gx) % 2 === 0 && Math.abs(gz) % 2 === 0) continue;
        const bx = gx * 70, bz = gz * 70;
        const h = 26 + ((Math.abs(gx * 37 + gz * 17) % 5) * 14);
        buildings.push({ x: bx, z: bz, w: 34, d: 34, h });
      }
    }

    const keys = {};
    addEventListener('keydown', e => {
      const k = e.key.toLowerCase();
      keys[k] = true;
      if (k === 'c') { state.camMode = (state.camMode + 1) % 2; msg(state.camMode ? 'Kamera: Yaxın' : 'Kamera: Geniş'); }
      if (k === 'r') { state.x = 0; state.z = 0; state.speed = 0; state.angle = 0; msg('Maşın sıfırlandı'); }
    });
    addEventListener('keyup', e => { keys[e.key.toLowerCase()] = false; });

    document.getElementById('btnSave').onclick = () => {
      localStorage.setItem(SAVE_KEY, JSON.stringify(state));
      msg('Yadda saxlanıldı');
    };
    document.getElementById('btnReset').onclick = () => {
      state.x = 0; state.z = 0; state.speed = 0; state.angle = 0;
      msg('Mərkəzə qaytarıldı');
    };

    function resize() {
      canvas.width = innerWidth * devicePixelRatio;
      canvas.height = innerHeight * devicePixelRatio;
    }
    addEventListener('resize', resize);
    resize();

    function project(wx, wy, wz, camX, camY, camZ, yaw) {
      const dx = wx - camX, dy = wy - camY, dz = wz - camZ;
      const cos = Math.cos(-yaw), sin = Math.sin(-yaw);
      const rx = dx * cos - dz * sin;
      const rz = dx * sin + dz * cos;
      if (rz <= 1.2) return null;
      const fov = Math.min(canvas.width, canvas.height) * 0.78;
      return {
        x: canvas.width * 0.5 + (rx / rz) * fov,
        y: canvas.height * 0.56 - ((dy) / rz) * fov,
        z: rz
      };
    }

    function drawBox(b, camX, camY, camZ, yaw) {
      const hw = b.w * 0.5, hd = b.d * 0.5;
      const corners = [
        [b.x-hw,0,b.z-hd],[b.x+hw,0,b.z-hd],[b.x+hw,0,b.z+hd],[b.x-hw,0,b.z+hd],
        [b.x-hw,b.h,b.z-hd],[b.x+hw,b.h,b.z-hd],[b.x+hw,b.h,b.z+hd],[b.x-hw,b.h,b.z+hd]
      ].map(([x,y,z]) => project(x,y,z,camX,camY,camZ,yaw));
      if (corners.some(p => !p)) return;
      const depth = corners.reduce((a,p)=>a+p.z,0)/8;
      return { corners, depth };
    }

    let last = performance.now();
    function loop(now) {
      const dt = Math.min(0.05, (now - last) / 1000);
      last = now;

      const accel = (keys['w'] || keys['arrowup']) ? 1 : 0;
      const brake = (keys['s'] || keys['arrowdown']) ? 1 : 0;
      const left  = (keys['a'] || keys['arrowleft']) ? 1 : 0;
      const right = (keys['d'] || keys['arrowright']) ? 1 : 0;
      const hand  = keys[' '] ? 1 : 0;

      state.speed += (accel * 44 - brake * 36) * dt;
      if (hand) state.speed *= Math.pow(0.08, dt);
      state.speed *= Math.pow(0.55, dt);
      state.speed = Math.max(-18, Math.min(58, state.speed));

      const turnFactor = Math.min(1, Math.abs(state.speed) / 8) * (state.speed >= -0.2 ? 1 : -1);
      state.angle += (right - left) * 2.1 * turnFactor * dt;

      const nx = state.x + Math.sin(state.angle) * state.speed * dt;
      const nz = state.z + Math.cos(state.angle) * state.speed * dt;

      const hit = buildings.some(b => Math.abs(nx - b.x) < b.w*0.5 + 2.2 && Math.abs(nz - b.z) < b.d*0.5 + 2.2);
      if (hit) {
        state.speed *= -0.35;
        msg('Toqquşma!');
      } else {
        state.x = nx; state.z = nz;
      }

      const distTarget = Math.hypot(state.x - state.target.x, state.z - state.target.z);
      if (distTarget < 14) {
        state.score += 100;
        state.target.x = (Math.random() - 0.5) * 520;
        state.target.z = (Math.random() - 0.5) * 520;
        msg('Çatdırılma tamamlandı! +100');
      }

      // Render
      const grad = ctx.createLinearGradient(0,0,0,canvas.height);
      grad.addColorStop(0,'#0e1722');
      grad.addColorStop(0.55,'#1b2838');
      grad.addColorStop(0.55,'#141920');
      grad.addColorStop(1,'#0b0e13');
      ctx.fillStyle = grad;
      ctx.fillRect(0,0,canvas.width,canvas.height);

      const distCam = state.camMode ? 9.5 : 17;
      const hCam = state.camMode ? 4.2 : 8.5;
      const camX = state.x - Math.sin(state.angle) * distCam;
      const camZ = state.z - Math.cos(state.angle) * distCam;

      // Yol xətləri
      ctx.strokeStyle = 'rgba(255,210,110,.25)';
      ctx.lineWidth = 2;
      for (let g = -350; g <= 350; g += 70) {
        const p1 = project(g, 0.05, state.z - 120, camX, hCam, camZ, state.angle);
        const p2 = project(g, 0.05, state.z + 220, camX, hCam, camZ, state.angle);
        if (p1 && p2) { ctx.beginPath(); ctx.moveTo(p1.x,p1.y); ctx.lineTo(p2.x,p2.y); ctx.stroke(); }
      }

      // Binalar
      const faces = buildings
        .map(b => drawBox(b, camX, hCam, camZ, state.angle))
        .filter(Boolean)
        .sort((a,b) => b.depth - a.depth);

      for (const f of faces) {
        const c = f.corners;
        ctx.fillStyle = 'rgba(34,48,66,.92)';
        ctx.strokeStyle = 'rgba(140,175,210,.25)';
        ctx.lineWidth = 1;
        const sides = [[0,1,5,4],[1,2,6,5],[2,3,7,6],[3,0,4,7],[4,5,6,7]];
        for (let s = 0; s < sides.length; s++) {
          const idx = sides[s];
          ctx.beginPath();
          ctx.moveTo(c[idx[0]].x, c[idx[0]].y);
          for (let i = 1; i < idx.length; i++) ctx.lineTo(c[idx[i]].x, c[idx[i]].y);
          ctx.closePath();
          ctx.fillStyle = s === 4 ? '#2b3d54' : `rgba(${28+s*6},${40+s*7},${58+s*8},.95)`;
          ctx.fill();
          ctx.stroke();
        }
      }

      // Hədəf sütunu
      const tBot = project(state.target.x, 0, state.target.z, camX, hCam, camZ, state.angle);
      const tTop = project(state.target.x, 28, state.target.z, camX, hCam, camZ, state.angle);
      if (tBot && tTop) {
        ctx.strokeStyle = '#38bdf8';
        ctx.lineWidth = 5;
        ctx.beginPath(); ctx.moveTo(tBot.x,tBot.y); ctx.lineTo(tTop.x,tTop.y); ctx.stroke();
      }

      // Maşın silueti
      const carP = project(state.x, 0.7, state.z, camX, hCam, camZ, state.angle);
      if (carP) {
        const w = Math.max(24, 240 / carP.z), h = w * 0.55;
        ctx.fillStyle = '#e2e8f0';
        ctx.fillRect(carP.x - w/2, carP.y - h/2, w, h);
        ctx.fillStyle = '#ef4444';
        ctx.fillRect(carP.x - w/2, carP.y + h*0.15, w, h*0.35);
      }

      // Minimap
      mctx.clearRect(0,0,156,156);
      const scale = 0.2;
      mctx.save();
      mctx.translate(78,78);
      mctx.fillStyle = '#1e293b';
      for (const b of buildings) {
        mctx.fillRect((b.x - state.x)*scale - b.w*scale/2, (b.z - state.z)*scale - b.d*scale/2, b.w*scale, b.d*scale);
      }
      mctx.fillStyle = '#38bdf8';
      mctx.beginPath();
      mctx.arc((state.target.x - state.x)*scale, (state.target.z - state.z)*scale, 4, 0, Math.PI*2);
      mctx.fill();
      mctx.fillStyle = '#f97316';
      mctx.beginPath(); mctx.arc(0,0,4,0,Math.PI*2); mctx.fill();
      mctx.restore();

      // HUD
      const sigCycle = Math.floor(now / 7000) % 2;
      document.getElementById('sig').textContent = sigCycle ? 'İşıqfor: QIRMIZI' : 'İşıqfor: YAŞIL';
      document.getElementById('kmh').textContent = Math.round(Math.abs(state.speed) * 3.1);
      document.getElementById('pos').textContent = `X: ${state.x.toFixed(0)} · Z: ${state.z.toFixed(0)} · Bal: ${state.score}`;

      requestAnimationFrame(loop);
    }
    requestAnimationFrame(loop);
  })();
  </script>
</body>
</html>
