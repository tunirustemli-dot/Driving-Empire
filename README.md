
Gemini ilə söhbət
proqramin git hub ucun kodun ver

GitHub repozitoriyası (və GitHub Pages ilə birbaşa işlətmək) üçün hazır faylları hazırladım:

ZIP paketi: 

ZIP ikonu
driving-empire-github
 ZIP 
Əsas oyun faylı (index.html): 

HTML ikonu
index
 HTML 
Təsvir faylı (README.md): 

MD ikonu
README
# Driving Empire (Yeni Şəhər)

Brauzer əsaslı, WebGL ilə işləyən 3D sürücülük və açıq dünya oyunu.

## Xüsusiyyətlər
- **WebGL 3D qrafika:** Şəhər küçələri, sahil xətti, körpülər, yanacaqdoldurma məntəqələri, hotel və market interyerləri.
- **Avtomobil və tüninq:** 18 model, rəng, mühərrik, asqı, disk tüninqi, nömrə nişanı seçimi, 1–4 sürətlər qutusu (`D`, `R`, `N`, `P`), dönmə/qəza işıqları, faralar, selektor və şüşəsilənlər.
- **Kameralar və salon:** Arxa kamera, salon kamerası (güzgülər və dönən sükan), yuxarı və sərbəst kamera.
- **İqtisadiyyat və tapşırıqlar:** Taksi/çatdırılma sifarişləri, yarışlar, gizli sandıqlar, yanacaq doldurma, cərimələr və polis təqibi.
- **Telefon interfeysi:** Zənglər, Tokitok lentı, xəritə, cərimələr, balans və ayarlar.
- **Yaddaş:** İrəliləyiş, balans, qaraj, çanta və sosial şərhlər `localStorage` üzərindən saxlanılır.

## GitHub Pages-də işə salma
1. Repozitoriyaya `index.html` (və ya `Driving_Empire_Yeni.html`) faylını yükləyin.
2. **Settings → Pages** bölməsində **Deploy from a branch** seçin, `main` budağını və `/ (root)` qovluğunu saxlayın.
3. Yaranan linkdən oyunu birbaşa açın (əlavə build və ya server tələb olunmur).

## Əsas idarəetmə
- `W / ↑` — Qaz
- `S / ↓` — Əyləc / geri
- `A D / ← →` — Sükan
- `1 / 2 / 3 / 4` — `D / R / N / P`
- `I` — Mühərrik
- `C` — Kamera
- `E` — Min / düş / qarşılıqlı əlaqə
- `F` — Telefon
- `U` — Yanacaq doldur / dayandır
- `J` — Sifariş götür / ləğv et
- `Q` — Siqnal
- `T` — Tüninq
- `M` — Xəritə
- `Esc` — Menyu
GitHub-a yükləmə (Terminal / Git)
Bash
git init
git add index.html README.md .gitignore
git commit -m "Initial commit: Driving Empire WebGL game"
git branch -M main
git remote add origin https://github.com/<ISTIFADECI_ADI>/<REPO_ADI>.git
git push -u origin main
GitHub Pages aktivləşdirmə
Repozitoriyada Settings → Pages bölməsinə keçin.

Build and deployment → Source altında Deploy from a branch seçin.

Budaq kimi main, qovluq kimi / (root) seçib Save edin.

Qeyd: Koddakı localStorage açarları (bakiSurucuSave, yeniSeherEk, yeniSeherNomre, yeniSeherCanta, tokiSocial) dəyişdirilməyib ki, mövcud oyun irəliləyişi itməsin.   
Driving_Empire_Yeni.html

Gemini süni intellektdir və səhvlərə yol verə bilər.







Təhlil edilir
<!doctype html>
<html lang="az"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Driving Empire</title>
<style>
canvas#scene{background:linear-gradient(180deg,#4f8bbd 0%,#a6c9df 43%,#d4e2e9 68%,#a6c9df 100%)}
*{box-sizing:border-box}body{margin:0;background:#101924;color:#edf4ff;font:15px system-ui,sans-serif;overflow:hidden}canvas{display:block;width:100vw;height:100vh}button,select,input{font:inherit}button,select{background:#213247;color:white;border:1px solid #51667c;border-radius:9px;padding:9px 13px;cursor:pointer}button:hover{background:#37516c}#top,#hud,#help,#panel,#notice{position:absolute;background:#101c2ce8;border:1px solid #54677980;border-radius:14px;backdrop-filter:blur(10px)}#top{top:12px;left:12px;right:12px;padding:10px 14px;display:flex;gap:9px;align-items:center;flex-wrap:wrap}strong{font-size:20px;letter-spacing:.5px;margin-right:auto}#hud{bottom:15px;left:15px;padding:14px;min-width:180px}#speed{font-size:40px;font-weight:750;line-height:1.1}small{color:#afc3d9}#help{bottom:15px;right:15px;padding:12px;line-height:1.6;max-width:310px;font-size:13px}#panel{top:70px;right:14px;padding:16px;width:270px;display:none;max-height:75vh;overflow:auto}label{display:block;margin:10px 0}input[type=range],select{width:100%}#notice{top:78px;left:50%;transform:translateX(-50%);padding:8px 16px;pointer-events:none;display:none}#touch{display:none;position:absolute;bottom:95px;left:12px;gap:8px}#touch button{touch-action:none} @media(pointer:coarse){#touch{display:flex}#help{display:none}}@media(max-width:700px){#help{display:none}#top{gap:5px}strong{font-size:15px}button,select{padding:6px}#panel{top:100px}}

#mobileTools{display:none}
@media(pointer:coarse){
html,body{overscroll-behavior:none;touch-action:manipulation}
#scene{touch-action:none}
#touch{display:none;position:fixed;bottom:max(14px,env(safe-area-inset-bottom));left:0;right:0;padding:0 max(16px,env(safe-area-inset-right));justify-content:space-between;align-items:end;z-index:8;pointer-events:none}
body.mobilePlaying #touch{display:flex}
.touchSteer,.touchPedals{display:flex;gap:10px;align-items:end;pointer-events:auto}
#touch button{width:clamp(52px,12vw,86px);height:clamp(56px,13vw,88px);border-radius:18px;background:#16283bc9;border:2px solid #b3ccdf;color:white;font-size:22px;font-weight:bold;touch-action:none;user-select:none;-webkit-user-select:none}
#touch button:active{background:#526e85}
#touch .gasPad{background:#206c50d9;font-size:17px;height:clamp(72px,18vw,112px)}
#touch .brakePad{background:#813e38d9;font-size:15px}
body.mobilePlaying #mobileTools{display:flex;position:fixed;top:52px;left:8px;gap:5px;z-index:8}
#mobileTools button{font-size:12px;padding:8px;background:#15283bdb}
#top{max-height:45vh;overflow:auto}
#mapView{bottom:115px;right:10px;width:105px;height:105px}
#hud{bottom:110px;left:10px}
#dashReadout{bottom:115px;left:10px}
#mainMenu{overflow:auto}
}
.tokiVideo{position:relative}.tokiVideo canvas{max-width:100%;height:auto}.tokiActions{position:absolute;right:8px;bottom:14px;display:grid;gap:8px}.tokiActions button{border-radius:50%;background:#142337dd;color:white;width:40px;height:40px;padding:0}#commentForm{display:flex;gap:5px}#commentText{min-width:0;flex:1}
#menuTrack{display:none}label:has(#menuTrack){display:none!important}


#punchView{display:none;position:absolute;z-index:5;pointer-events:none;left:7%;bottom:-12%;width:min(24vw,320px);height:auto;transform-origin:20% 95%}
#punchView.swing{display:block;animation:punchSwing .32s ease-in-out}
@keyframes punchSwing{0%,100%{transform:translate(-30%,40%) rotate(-15deg)}42%{transform:translate(25%,-28%) rotate(9deg)}}
#phoneOverlay{display:none;position:absolute;inset:0;z-index:30;background:#07101c45}
#phoneBody{position:absolute;right:clamp(12px,4vw,70px);bottom:20px;width:min(340px,94vw);height:min(580px,92vh);padding:14px;background:linear-gradient(145deg,#263647,#101722);border:3px solid #657484;border-radius:32px;box-shadow:0 15px 50px #0009;color:#edf6ff;display:flex;flex-direction:column;overflow:hidden}
.phoneStatus,.phoneNav{display:flex;justify-content:space-between;align-items:center;gap:6px}
.phoneStatus{padding:2px 9px 10px;font-size:13px;color:#b9d1df}
#phoneScreen{flex:1;overflow:auto;padding:12px;background:linear-gradient(155deg,#223a51,#142535);border-radius:17px}
#phoneScreen h2{margin:5px 0 14px;font-size:23px}#phoneScreen p{color:#b7ccdc;font-size:14px}
.appGrid{display:grid;grid-template-columns:1fr 1fr;gap:9px}.appGrid button{min-height:73px;text-align:left;background:#29465d}
.appGrid b{display:block;font-size:22px;margin-bottom:3px}.phoneNav{padding-top:10px}.phoneNav button{font-size:12px;padding:7px 10px}
.phoneList{display:grid;gap:9px}.phoneList button{text-align:left}.phoneList small{display:block;margin-top:3px}
#phoneMapCanvas{width:100%;height:auto;border:1px solid #617889;border-radius:12px}
#tokiCanvas{width:100%;height:auto;display:block;border-radius:13px;touch-action:pan-y}
#interiorView{display:none;position:absolute;inset:0;width:100vw;height:100vh;pointer-events:none;z-index:2}
#weatherView,#wiperView,#worldLabels{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
#weatherView{z-index:3}#worldLabels{z-index:4;overflow:hidden}
#worldLabels span{display:none;position:absolute;transform:translate(-50%,-50%);padding:4px 9px;border:1px solid #eac96e;background:#182637df;color:#ffe4a0;border-radius:7px;font-weight:700;font-size:12px;white-space:nowrap}
#wiperView{display:none;z-index:4;overflow:hidden}
#wiperView i{position:absolute;bottom:8%;width:36%;height:5px;background:#171b20;border-radius:8px;transform-origin:0 50%;box-shadow:0 1px 2px #000}
#wiperView i:first-child{left:15%;transform:rotate(-12deg)}#wiperView i:last-child{left:53%;transform:rotate(-12deg)}
#wiperView.on i{animation:wipe 1.5s ease-in-out infinite}
@keyframes wipe{0%,100%{transform:rotate(-12deg)}50%{transform:rotate(-75deg)}}
#driveBar{display:none;position:absolute;z-index:6;bottom:8px;left:50%;transform:translateX(-50%);gap:5px;justify-content:center;flex-wrap:wrap;width:min(700px,96vw);pointer-events:none}
#driveBar button{pointer-events:auto;padding:7px 10px;background:#142337ee;font-size:13px}
#driveBar button.active{background:#846321}
#hotelDialog,#marketDialog{display:none;position:absolute;inset:0;z-index:15;background:#071321bb;place-items:center}
#hud{bottom:65px;z-index:5}#mapView{bottom:70px}#mirrorUI{z-index:4}#dashReadout{bottom:65px;z-index:5}
#quickControls{z-index:7}#settingsBtn{z-index:8}
@media(max-width:700px){#driveBar button{padding:5px 7px;font-size:11px}#hud{bottom:85px}#mapView{bottom:90px;width:115px;height:115px}#dashReadout{bottom:85px;min-width:100px;padding:5px}}
#top{display:none;top:55px;left:auto;right:12px;width:min(330px,94vw);z-index:6}
#settingsBtn{position:absolute;top:12px;right:12px;z-index:7;padding:8px 12px;background:#142337e8}
#quickControls{display:none;position:absolute;top:230px;right:12px;width:min(330px,94vw);background:#101c2cf2;border:1px solid #52677d;border-radius:12px;padding:10px;z-index:6;gap:6px;flex-wrap:wrap}
#quickControls small{width:100%}#quickControls button.active{background:#846321}
#mirrorUI{display:none;pointer-events:none;position:absolute;inset:0}
.mirror{position:absolute;border:3px solid #242a31;box-shadow:0 2px 9px #0009;border-radius:9px}
#mirrorCenter{left:40%;top:9%;width:20%;height:11%}
#mirrorLeft{left:1.5%;top:40%;width:15%;height:10%}
#mirrorRight{right:1.5%;top:40%;width:15%;height:10%}
#mapView{position:absolute;right:14px;bottom:14px;width:170px;height:170px;border:2px solid #596f83;border-radius:12px;background:#182b39;cursor:pointer;z-index:2}
#mapView.big{width:min(68vh,75vw);height:min(68vh,75vw);z-index:5}
#help{display:none}#panel{z-index:20}
#mainMenu{position:absolute;inset:0;z-index:10;display:grid;place-items:center;background:linear-gradient(120deg,#071321c9,#12263b8c);backdrop-filter:blur(3px)}
#top select{width:auto;max-width:165px}
.menuCard{width:min(420px,94vw);max-height:94vh;overflow:auto;padding:26px;background:#101e30f5;border:1px solid #49647c;border-radius:20px;box-shadow:0 18px 65px #0007}
.menuCard h1{font-size:34px;margin:5px 0}.menuCard p{color:#adc2d7;margin:0 0 18px}.menuActions{display:flex;gap:10px;margin:18px 0}.menuActions button{flex:1}#startGame{background:#16816e;font-weight:750;letter-spacing:1px}#panel{z-index:20}#resumeGame{margin-top:10px}.fuelBar{height:7px;border-radius:5px;background:#263b4d;overflow:hidden;margin:4px 0 8px}.fuelBar i{display:block;height:100%;background:#51c7a2;width:70%}#wallet,#fuelLabel,#raceInfo{font-size:13px;margin-top:5px}#raceInfo{color:#ffd276}#refuel{padding:5px 8px;margin-top:6px}
#worldStatus{font-size:13px;color:#9bd7e8;margin-top:4px}
#impactFlash{position:absolute;inset:0;pointer-events:none;opacity:0;box-shadow:inset 0 0 85px 20px #c54736;transition:opacity .12s}
#dashReadout{display:none;position:absolute;bottom:16px;left:50%;transform:translateX(-50%);padding:10px 18px;border:1px solid #4a7790;border-radius:12px;background:#0b1825ed;color:#b8eaff;min-width:145px;pointer-events:none;text-align:center}
#dashSpeed{font-size:35px;font-variant-numeric:tabular-nums;color:#e1f8ff;line-height:1.15}#speedBar{height:4px;background:#263d4d;border-radius:5px;margin-top:5px;overflow:hidden}#speedBar i{display:block;height:100%;width:0;background:linear-gradient(90deg,#45d4c2,#f0b249,#f45b48)}
</style>

<canvas id="scene"></canvas>
<canvas id="interiorView"></canvas>
<svg id="punchView" viewBox="0 0 320 300" aria-hidden="true"><defs><linearGradient id="gloveShade" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#68727c"/><stop offset=".55" stop-color="#39444f"/><stop offset="1" stop-color="#242c35"/></linearGradient></defs><path d="M35 300 L85 179 Q69 145 88 110 L116 76 Q126 62 144 69 L196 82 Q215 91 222 111 L230 149 Q227 170 207 181 L172 205 L152 300Z" fill="url(#gloveShade)" stroke="#222a32" stroke-width="5"/><path d="M88 116 Q110 97 132 105 L171 121 Q187 132 179 148 Q170 161 150 154 L113 143 Q95 141 88 130Z" fill="#505b65" stroke="#303944" stroke-width="4"/><path d="M120 85 L178 104 M137 76 L192 94 M99 163 Q125 184 153 186" fill="none" stroke="#77828a" stroke-width="3" opacity=".65"/></svg>
<button id="settingsBtn" aria-label="Ayarlar">⚙ Ayarlar</button>
<div id="mirrorUI"><div id="mirrorCenter" class="mirror"></div><div id="mirrorLeft" class="mirror"></div><div id="mirrorRight" class="mirror"></div></div>
<canvas id="mapView" width="480" height="480" aria-label="Şəhər xəritəsi"></canvas>
<canvas id="weatherView"></canvas>
<div id="wiperView"><i></i><i></i></div>
<div id="worldLabels"><span id="cityGateLabel">MƏRKƏZ QÜLLƏSİ</span><span id="hotelLabel">HOTEL</span><span id="marketLabel">MARKET</span><span id="raceLabel0">YARIŞ 1</span><span id="raceLabel1">YARIŞ 2</span><span id="fuelWorldLabel">YANACAQ</span><span id="hotelExitLabel">ÇIXIŞ · E</span><span id="bedLabel">ÇARPAYI · E</span><span id="marketExitLabel">ÇIXIŞ · E</span><span id="marketDeskLabel">KASSA · E</span></div>
<div id="marketDialog"><div class="menuCard"><small>MARKET</small><h1>Alış-veriş</h1><p id="marketMessage">Məhsul seç.</p><div class="phoneList"><button id="buyFuel">10 L yanacaq · 30 ₼</button><button id="buyRepair">Maşını təmir et · 120 ₼</button><button id="marketClose">Bağla</button></div></div></div>
<div id="driveBar"><button id="engineBtn">🔑 Xodla</button><button id="actionBtn">E · Min / düş</button><button id="phoneBtn">📱 F · Telefon</button><button id="wiperBtn">Silən: avtomatik</button></div>
<div id="phoneOverlay"><div id="phoneBody" role="dialog" aria-label="Telefon">
<div class="phoneStatus"><b id="phoneTime">14:00</b><span>▮▮▮ ▰</span></div>
<div id="phoneScreen"></div><div class="phoneNav"><button id="phoneHome">⌂ Ana ekran</button><button id="phoneClose">Bağla · F</button></div>
</div></div>
<div id="hotelDialog"><div class="menuCard"><small>HOTEL</small><h1>Gecələmə</h1><p>Otaq 60 ₼. Səhərə qədər dincəl.</p><div class="menuActions"><button id="hotelCancel">Geri</button><button id="hotelSleep">Otaq götür</button></div></div></div>
<div id="top"><strong>DRIVING EMPIRE</strong><select id="city" aria-label="Şəhər"><option value="driving">Yeni şəhər</option></select><select id="vehicle" aria-label="Maşın"></select><button id="cam">Kamera (C)</button><button id="tune">Tüninq (T)</button><button id="exit">Düş / min (E)</button><button id="menuBtn">Menyu</button></div>
<div id="quickControls"><button id="leftSignal">◀ Sol</button><button id="rightSignal">Sağ ▶</button><button id="hazard">⚠ Qəza</button><button id="headlights">İşıqlar</button><button id="flashBtn">Selektor · B</button><button id="mapBtn">Xəritə (M)</button><button id="soundBtn">Səs: açıq</button><label>Hava <select id="weatherSelect"><option value="auto">Avtomatik</option><option value="clear">Açıq</option><option value="cloud">Buludlu</option><option value="rain">Yağış</option><option value="fog">Duman</option></select></label><button id="timeBtn">Gündüz / gecə</button><small>Z / X dönmə · V qəza · L işıq · G silən · B selektor</small></div>
<div id="hud"><div id="speed">0 <small>km/s</small></div><small id="status"></small><div id="worldStatus"></div><div id="damage"></div><div id="wallet"></div><div id="fuelLabel"></div><div class="fuelBar"><i id="fuelFill"></i></div><div id="raceInfo"></div><button id="refuel" hidden>Yanacaq doldur (U)</button></div>
<div id="help">W / ↑ qaz · S / ↓ əyləc və geri<br>A D / ← → sükan<br>C kamera · E düş / min<br>T tüninq · Sol klik zərbə<br>U yanacaq · G silən · B selektor · R yarış · Esc menyu<br>Gəzərkən WASD, siçanı sürüşdürərək baxış</div>
<div id="panel"><b>Maşın tüninqi</b><label>Rəng <input id="paint" type="color"></label><label>Mühərrik <input id="engine" type="range" min="1" max="5" value="2"></label><label>Asqı hündürlüyü <input id="susp" type="range" min="1" max="5" value="3"></label><label>Disk ölçüsü <input id="rim" type="range" min="1" max="5" value="3"></label><button id="close">Bağla</button></div>
<div id="notice"></div><div id="touch" aria-label="Toxunma idarəsi">
<div class="touchSteer"><button data-key="KeyA" aria-label="Sol">◀</button><button data-key="KeyD" aria-label="Sağ">▶</button></div>
<div class="touchPedals"><button data-key="KeyS" class="brakePad">Əyləc</button><button data-key="KeyW" class="gasPad">Qaz</button></div>
</div>
<div id="mobileTools"><button data-mobile="cam">📷 Kamera</button><button data-mobile="exit">Min / düş</button><button data-mobile="phoneBtn">📱 Telefon</button></div>
<div id="impactFlash"></div>
<div id="mainMenu">
<div class="menuCard"><small>3D SÜRÜCÜLÜK</small><h1>Driving Empire</h1><p>Yeni şəhərin küçələrində sür.</p>
<label>Şəhər <select id="menuCity"><option value="driving">Yeni şəhər</option></select></label>
<label>Maşın <select id="menuCar"></select></label>
<label>Rejim <select id="menuMode"><option value="free">Sərbəst sürüş</option></select></label>
<label hidden>Yarış yolu <select id="menuTrack"><option value="0">Şəhər dairəsi · 500 ₼</option><option value="1">Uzun dövrə · 900 ₼</option></select></label>
<div class="menuActions"><button id="menuTune">Tüninq</button><button id="startGame">BAŞLA</button></div>
<small id="menuMoney"></small><button id="resumeGame" hidden>Oyuna qayıt</button><button id="roadService" hidden>Yol yardımı · 100 ₼-dək</button></div></div>

<script>

const $=id=>document.getElementById(id), canvas=$('scene'), gl=canvas.getContext('webgl',{antialias:true});
if(!gl){document.body.innerHTML='WebGL dəstəyi tələb olunur.';throw Error('WebGL')}
function shader(type,src){
if(type===gl.FRAGMENT_SHADER&&src.includes('lampPos')){
src=src.replace('void main(){float fog=','uniform highp vec3 eye;uniform vec3 envLight;uniform vec2 lamps[16];uniform vec3 envFogColor;uniform float envFog;uniform float wet;void main(){float fog=')
.replace('exp(-dist*.009)','exp(-dist*envFog)')
.replace('vec3 c=color+detail*max(0.,norm.y);','vec3 c=(color+detail*max(0.,norm.y))*envLight; if(norm.y>.8)c+=wet*.035*(1.-smoothstep(4.,32.,dist));')
.replace('c+=vec3(.035,.055,.07)*','c+=vec3(.035,.055,.07)*max(.35,envLight.x)*')
.replace('gl_FragColor=vec4','vec3 N=normalize(norm);vec3 V=normalize(eye-world);vec3 H=normalize(V+normalize(vec3(-.45,.85,.3)));float spec=pow(max(0.,dot(N,H)),32.);c+=vec3(.10,.11,.13)*spec*(.4+wet);if(dist<3.){float grain2=fract(sin(dot(mod(world.xy*260.+world.z*31.,100.),vec2(17.13,47.21)))*3527.3);c+=(grain2-.5)*.025*(1.-smoothstep(1.,3.,dist));}if(color.b>color.r*1.13&&color.g>color.r*1.08&&abs(norm.y)<.8){float lit=step(.72,fract(sin(floor(world.y/3.)*37.+floor(world.x/3.)*13.+floor(world.z/3.)*17.)*4375.));c+=vec3(.66,.46,.21)*lit*max(0.,.65-envLight.x);} if(norm.y>.8&&world.y<.3&&envLight.x<.7){float g=0.;for(int i=0;i<16;i++){g+=1.-smoothstep(1.,12.,length(world.xz-lamps[i]));}c+=vec3(.42,.30,.13)*min(g,1.3)*(.7-envLight.x)*2.;} if(length(norm)>2.){c=color*(envLight.x<.7?1.5:.95);} gl_FragColor=vec4')
.replace('mix(c,vec3(.65,.79,.87),','mix(c,envFogColor,');
}
let s=gl.createShader(type);gl.shaderSource(s,src);gl.compileShader(s);if(!gl.getShaderParameter(s,gl.COMPILE_STATUS))throw Error(gl.getShaderInfoLog(s));return s}
let prog=gl.createProgram();
gl.attachShader(prog,shader(gl.VERTEX_SHADER,`attribute vec3 p;attribute vec3 col;attribute vec3 normal;uniform vec3 eye;uniform vec3 rightV;uniform vec3 upV;uniform vec3 forwardV;uniform float aspect;varying vec3 color;varying float dist;varying vec3 world;varying vec3 norm;void main(){vec3 d=p-eye;float z=dot(d,forwardV);float x=dot(d,rightV);float y=dot(d,upV);gl_Position=vec4(x*1.38/aspect,y*1.38,z*1.0004-0.24,z);float l=.48+.52*max(0.,dot(normalize(normal),normalize(vec3(-.45,.85,.3))));color=col*l;dist=length(d);world=p;norm=normal;}`));
gl.attachShader(prog,shader(gl.FRAGMENT_SHADER,`precision mediump float;uniform vec3 lampPos;uniform vec3 lampDir;uniform float lampOn;varying vec3 color;varying float dist;varying vec3 world;varying vec3 norm;void main(){float fog=1.-exp(-dist*.009);float grain=fract(sin(dot(mod(world.xz*19.,100.),vec2(12.9898,78.233)))*4375.5453);float detail=(grain-.5)*.045*(1.-smoothstep(12.,35.,dist));vec3 c=color+detail*max(0.,norm.y);if(color.b>color.r*1.13&&color.g>color.r*1.08&&abs(norm.y)<.8){c+=vec3(.035,.055,.07)*(.5+.5*sin(world.y*1.8+world.x*.2+world.z*.2));}vec3 ray=world-lampPos;float len=length(ray.xz);float cone=dot(normalize(ray.xz+vec2(.0001)),lampDir.xz);float beam=smoothstep(.88,.98,cone)*smoothstep(1.,3.,len)*(1.-smoothstep(8.,24.,len))*(1.-smoothstep(.3,2.8,world.y));c+=lampOn*beam*vec3(.27,.25,.18);gl_FragColor=vec4(mix(c,vec3(.65,.79,.87),min(.95,fog)),1.);}`));
gl.linkProgram(prog);gl.useProgram(prog);gl.enable(gl.DEPTH_TEST);
let attrs=['p','col','normal'].map(n=>gl.getAttribLocation(prog,n)), uniforms=Object.fromEntries(['eye','rightV','upV','forwardV','aspect'].map(n=>[n,gl.getUniformLocation(prog,n)]));
let lampUniforms=['lampPos','lampDir','lampOn'].map(n=>gl.getUniformLocation(prog,n));
let envUniforms=['envLight','envFogColor','envFog','wet'].map(n=>gl.getUniformLocation(prog,n));
let verts=[];
const rgb=h=>{let n=parseInt(h.replace('#',''),16);return [(n>>16&255)/255,(n>>8&255)/255,(n&255)/255]};
function face(a,b,c,d,color,n){for(let p of [a,b,c,a,c,d])verts.push(...p,...color,...n)}
function smoothQuad(a,b,c,d,color){for(let [p,n] of [a,b,c,a,c,d])verts.push(...p,...color,...n)}
function roundedBox(x,y,z,w,h,d,r,c,ang=0){
let color=rgb(c),half=[w/2,h/2,d/2],co=Math.cos(ang),si=Math.sin(ang);
r=Math.min(r,...half.map(v=>v*.95));
function turn(v){return [v[0]*co+v[2]*si,v[1],-v[0]*si+v[2]*co]}
function levels(a){return [-a,-a+r*.35,-a+r,a-r,a-r*.35,a]}
function sample(p,axis,side){let q=p.map((v,i)=>Math.max(-half[i]+r,Math.min(half[i]-r,v)));
let n=p.map((v,i)=>v-q[i]),len=Math.hypot(...n);
if(len<1e-8){n=[0,0,0];n[axis]=side;len=1}
n=n.map(v=>v/len);let t=turn(q.map((v,i)=>v+n[i]*r));
return [[x+t[0],y+t[1],z+t[2]],turn(n)]}
for(let axis=0;axis<3;axis++)for(let side of [-1,1]){
let u=(axis+1)%3,v=(axis+2)%3,U=levels(half[u]),V=levels(half[v]);
function S(i,j){let p=[0,0,0];p[axis]=side*half[axis];p[u]=U[i];p[v]=V[j];return sample(p,axis,side)}
for(let i=0;i<5;i++)for(let j=0;j<5;j++)smoothQuad(S(i,j),S(i+1,j),S(i+1,j+1),S(i,j+1),color)
}}
function ellipsoid(x,y,z,rx,ry,rz,c,ang=0,detail=16){
let co=Math.cos(ang),si=Math.sin(ang),color=rgb(c);
function turn(v){return [v[0]*co+v[2]*si,v[1],-v[0]*si+v[2]*co]}
function S(i,j){let u=i*2*Math.PI/detail,v=-Math.PI/2+j*Math.PI/8;
let n=[Math.cos(v)*Math.cos(u),Math.sin(v),Math.cos(v)*Math.sin(u)];
let p=turn([n[0]*rx,n[1]*ry,n[2]*rz]),nn=norm(turn([n[0]/rx,n[1]/ry,n[2]/rz]));
return [[x+p[0],y+p[1],z+p[2]],nn]}
for(let i=0;i<detail;i++)for(let j=0;j<8;j++)smoothQuad(S(i,j),S(i+1,j),S(i+1,j+1),S(i,j+1),color);
}
function box(x,y,z,w,h,d,c,ang=0){if(typeof c==='string')c=rgb(c);let co=Math.cos(ang),si=Math.sin(ang);
function pt(a,b,e){return [x+a*co+e*si,y+b,z-a*si+e*co]}
function norm(a,b,e){return [a*co+e*si,b,-a*si+e*co]}
let a=w/2,b=d/2,H=h/2;
let v=[pt(-a,-H,-b),pt(a,-H,-b),pt(a,-H,b),pt(-a,-H,b),pt(-a,H,-b),pt(a,H,-b),pt(a,H,b),pt(-a,H,b)];
for(let [i,j,k,l,n] of [[0,1,5,4,[0,0,-1]],[3,7,6,2,[0,0,1]],[0,4,7,3,[-1,0,0]],[1,2,6,5,[1,0,0]],[4,5,6,7,[0,1,0]],[0,3,2,1,[0,-1,0]]])face(v[i],v[j],v[k],v[l],c,norm(...n))}
function wheel(x,y,z,r,width,ang,c){let co=Math.cos(ang),si=Math.sin(ang),color=rgb(c);
function p(t,a){let yy=Math.cos(t)*r,zz=Math.sin(t)*r;return [x+a*co+zz*si,y+yy,z-a*si+zz*co]}
for(let i=0;i<12;i++){let a=i*Math.PI/6,b=(i+1)*Math.PI/6;face(p(a,-width/2),p(b,-width/2),p(b,width/2),p(a,width/2),color,[0,Math.cos(a),Math.sin(a)]);for(let side of [-1,1]){let mid=[x+side*width/2*co,y,z-side*width/2*si];face(mid,p(a,side*width/2),p(b,side*width/2),mid,color,[side*co,0,-side*si])}}}
function upload(){let b=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,b);gl.bufferData(gl.ARRAY_BUFFER,new Float32Array(verts),gl.STATIC_DRAW);let obj={b,n:verts.length/9};verts=[];return obj}
function draw(o){gl.bindBuffer(gl.ARRAY_BUFFER,o.b);attrs.forEach((a,i)=>{gl.enableVertexAttribArray(a);gl.vertexAttribPointer(a,3,gl.FLOAT,false,36,i*12)});gl.drawArrays(gl.TRIANGLES,0,o.n)}
const models=['Şimşək Kupe','Qasırğa Universal','Zirvə Sedan','Dədə Klassik','Külək 9','Alov GT','Karvan 4x4','Nərgiz Sedan','Cığır Mini','Yol Ustası','Qırğı S','Pələng V10','Gecə R','İldırım Elektrik','Qala 6x','Ox Sport','Səhra Kruizer','Bala Hetçbek'];
const paints=['#3274ce','#b82f36','#c3c9d0','#ddd0a5','#e3ac29','#e76a29','#384944','#6b79a4','#398c82','#a9aeb5','#d23c34','#e4a936','#344c77','#6793a4','#303438','#a63d3b','#a89a77','#526c9a'];
const maxSpeeds=[52,54,51,39,56,53,46,44,51,53,62,64,58,57,48,60,43,49];
models.forEach((m,i)=>$('vehicle').add(new Option(m,i)));
let configs=models.map((m,i)=>({paint:paints[i],engine:2,susp:3,rim:3}));
let city='driving',staticMesh,seed=92,obstacles=[],traffic=[],people=[],features=[],signals=[],bounce=0,bounceV=0,tilt=0,car={x:-282,z:3,a:Math.PI/2,v:0,damage:0},walk=false,px=0,pz=0,look=0,pitch=0,cam=0,keys={},last=0,clock=0,contact=0;
let fines=[];
let engineOn=false;
let menuOpen=true,started=false,stations=[],fuel=35,money=1000,race=null;
let steerAngle=0,indicator=0,indicatorArmed=false,hazards=false,lights=false,soundOn=true,mapBig=false,settingsOpen=false,heat=0,offenseTime=0,policeCooldown=0,speedTime=0,engineOsc=null,engineGain=null,sirenOsc=null,sirenGain=null,lastTick=-1;
let pursuitUnit=null,speedFlag=false,slowTime=0,throttle=0;
const hotel={x:8,z:21},raceStarts=[{x:-140,z:160},{x:-310,z:160}];
const market={x:-34,z:-21};
let hotelOpen=false,navTrack=-1,worldMinutes=840,weatherAge=0,weatherType='clear',weatherNext=65,rainAmt=0,fogAmt=0,cloudAmt=0,weatherTarget={rain:0,fog:0,cloud:0},envSky=[.65,.79,.87],wiperMode=0;
let indoors=false,phoneOpen=false,phonePage='home',gpsTarget=null,marketOpen=false;
const hotelInside={x:1000,z:1000};
try{let save=JSON.parse(localStorage.getItem('bakiSurucuSave')||'null');if(save){fines=Array.isArray(save.fines)?save.fines:[];money=Math.max(0,Number(save.money)||0);fuel=Math.max(0,Math.min(50,Number(save.fuel)||0));if(save.map===2&&save.car&&[save.car.x,save.car.z,save.car.a].every(Number.isFinite))car={...save.car,damage:Number(save.car.damage)||0,v:0};if(Array.isArray(save.configs))save.configs.forEach((c,i)=>configs[i]&&Object.assign(configs[i],c));if(models[save.vehicle])$('vehicle').value=save.vehicle;if(Number.isFinite(save.worldMinutes))worldMinutes=save.worldMinutes%1440}}catch(e){}
function saveGame(){try{localStorage.setItem('bakiSurucuSave',JSON.stringify({map:2,money,fuel,worldMinutes,fines,configs,vehicle:+$('vehicle').value,car:indoors?undefined:{x:car.x,z:car.z,a:car.a,damage:car.damage}}))}catch(e){}}
function norm(v){let l=Math.hypot(...v)||1;return v.map(x=>x/l)}function cross(a,b){return [a[1]*b[2]-a[2]*b[1],a[2]*b[0]-a[0]*b[2],a[0]*b[1]-a[1]*b[0]]}
// Separating-axis test for two vehicle bodies
function vehicleOverlap(a,b){let axes=[a.a||0,b.a||0].flatMap(t=>[[Math.cos(t),-Math.sin(t)],[Math.sin(t),Math.cos(t)]]);
function radius(v,ax){let t=v.a||0;return .9*Math.abs(ax[0]*Math.cos(t)-ax[1]*Math.sin(t))+2.25*Math.abs(ax[0]*Math.sin(t)+ax[1]*Math.cos(t))}
return axes.every(ax=>Math.abs((a.x-b.x)*ax[0]+(a.z-b.z)*ax[1])<radius(a,ax)+radius(b,ax)-.025)}
const pedNear=(v,p)=>{let dx=p.x-v.x,dz=p.z-v.z;return Math.abs(dx*Math.cos(v.a)-dz*Math.sin(v.a))<1.15&&Math.abs(dx*Math.sin(v.a)+dz*Math.cos(v.a))<2.6};

</script>
<script>
// Sifarişlər (taksi və çatdırılma), küçə adları və şəhər detalları
let job=null;
const jobPoint=()=>{let r=ROADS[Math.floor(Math.random()*ROADS.length)],p=r.pts[Math.floor(Math.random()*r.pts.length)];return {x:p[0],z:p[1],job:true}};
function newJob(){
if(job){job=null;gpsTarget=null;msg('Sifariş ləğv edildi');return}
if(race){msg('Əvvəl yarışı bitir');return}
let taxi=Math.random()<.5,a=jobPoint(),b=jobPoint();
while(Math.hypot(a.x-b.x,a.z-b.z)<100)b=jobPoint();
a.name=taxi?'Sərnişini götür':'Bağlamanı götür';b.name=taxi?'Sərnişini çatdır':'Bağlamanı çatdır';
job={target:a,drop:b,pay:Math.round(30+Math.hypot(a.x-b.x,a.z-b.z)*.4),loaded:false};
gpsTarget=a;navTrack=-1;msg(a.name+' · '+job.pay+' ₼')}
function updateJob(){
if(!job||indoors||race)return;
let t=job.target;gpsTarget=t;
if(walk||Math.hypot(car.x-t.x,car.z-t.z)>8||Math.abs(car.v)>1)return;
if(!job.loaded){job.loaded=true;job.damage=car.damage;job.fines=fines.length;job.target=gpsTarget=job.drop;msg('Götürdün. İndi ünvana sür');return}
let clean=car.damage<=job.damage&&fines.length===job.fines,pay=Math.round(job.pay*(clean?1.3:1));
money+=pay;job=null;gpsTarget=null;saveGame();msg('+'+pay+' ₼'+(clean?' · təmiz sürüş bonusu':''))}
function drawStreets(ctx,N,scale,cx,cz){
let X=x=>N/2+(x-cx)*scale,Y=z=>N/2-(z-cz)*scale;
ctx.fillStyle='#e8e4da';ctx.fillRect(0,0,N,N);
ctx.fillStyle='#9cccdf';ctx.beginPath();for(let [x,z] of SHORE)ctx.lineTo(X(x),Y(z));ctx.lineTo(X(700),Y(-800));ctx.lineTo(X(-700),Y(-800));ctx.fill();
ctx.fillStyle='#cfc7ba';for(let o of obstacles)if(o.d>6&&o.x<900)ctx.fillRect(X(o.x-o.w/2),Y(o.z+o.d/2),o.w*scale,o.d*scale);
ctx.lineJoin=ctx.lineCap='round';
for(let [w,c] of [[3,'#aaa498'],[1.2,'#ffffff']]){ctx.lineWidth=12*scale+w;ctx.strokeStyle=c;for(let r of ROADS){ctx.beginPath();for(let [x,z] of r.pts)ctx.lineTo(X(x),Y(z));ctx.stroke()}}
ctx.lineCap='butt';ctx.fillStyle='#39434a';ctx.font='7px system-ui';
for(let r of ROADS){if(scale<.3&&r.pts.length<4)continue;let k=Math.floor(r.pts.length/2),[a,b]=r.pts[k-1],[c,d]=r.pts[k],g=Math.atan2(b-d,c-a);if(Math.abs(g)>Math.PI/2)g+=Math.PI;ctx.save();ctx.translate(X((a+c)/2),Y((b+d)/2));ctx.rotate(g);ctx.fillText(r.name,-18,2.5);ctx.restore()}
}
addEventListener('pagehide',()=>saveGame());
addEventListener('DOMContentLoaded',()=>{let b=document.createElement('button');b.textContent='📦 Sifariş (J)';b.onclick=()=>{if(!menuOpen&&!phoneOpen)newJob()};$('driveBar').appendChild(b);addEventListener('keydown',e=>{if(e.code==='KeyJ'&&!e.repeat)b.onclick()})});

</script>
<script>
let gear='D';
function rand(){seed=(seed*1664525+1013904223)>>>0;return seed/4294967296}
const pick=a=>a[Math.floor(rand()*a.length)];
function stationLot(i,j){return !(i===0&&j===0)&&((i%3===0&&j%3===0)||(Math.abs(i)===1&&j===0)||(i===0&&j===1))}
function parkLot(i,j){return !stationLot(i,j)&&((i===1&&j===1)||(i===2&&j===1)||(i===2&&j===2)||(i===-4&&j===1)||(i===-4&&j===2)||(i===-2&&j===-2)||(i===4&&j===-2)||(i===5&&j===3))}
function buildStation(x,z){
let pumps=[{x,z:z-3.6},{x,z:z+3.6}];stations.push({x,z,pumps});
// Flush entrances connect the forecourt to the streets on both sides.
box(x,.012,z,30,.035,29,'#777e82');
box(x,.033,z,27,.015,18,'#69747b');
for(let side of [-1,1]){
box(x+side*15,.018,z,4,.025,10,'#69747b');
for(let t of [-1,1])box(x+side*11,.049,z+t*5.1,5,.014,.13,'#e0d9bb');
box(x+side*5,2.22,z, .22,4.4,.22,'#65737a');
obstacles.push({x:x+side*5,z,w:.28,d:.28});
}
// Shop at the back of the station
box(x,1.65,z+11,12,3.25,4.5,'#c1b7a0');
box(x,3.4,z+11,12.5,.28,4.8,'#50636a');
box(x,1.55,z+8.69,9.5,2.1,.09,'#36586b');
for(let k=-2;k<=2;k++)box(x+k*1.8,1.55,z+8.62,.08,2.15,.10,'#a8b7ba');
obstacles.push({x,z:z+11,w:12,d:4.5});
// Pump islands and canopy
for(let p of pumps){
box(p.x,.11,p.z,3.2,.18,1.25,'#a2a8a7');
box(p.x,.95,p.z,.74,1.55,.70,'#e0e4df');
box(p.x,1.38,p.z-.36,.59,.34,.06,'#233943');
box(p.x,1.39,p.z-.40,.42,.16,.025,'#5acbb4');
box(p.x+.43,.91,p.z,.12,.72,.24,'#29343b');
obstacles.push({x:p.x,z:p.z,w:3.2,d:1.25});
}
box(x,4.45,z,13,.32,12,'#167e70');
box(x,4.24,z,12.7,.08,11.7,'#dce7df');
box(x,4.52,z-6.04,10,.23,.12,'#e5c56c');
}
function buildHotelInterior(){
let x=hotelInside.x,z=hotelInside.z;
function B(dx,y,dz,w,h,d,c,solid=false){box(x+dx,y,z+dz,w,h,d,c);if(solid)obstacles.push({x:x+dx,z:z+dz,w,d})}
B(0,-.07,0,18,.18,26,'#bca98e');
B(0,.035,-6,5,.025,11,'#806958');
B(0,.035,6,5,.025,10,'#8b7064');
B(-9,1.75,0,.25,3.5,26,'#cbb99f',true);
B(9,1.75,0,.25,3.5,26,'#cbb99f',true);
B(0,1.75,13,18,.25, .25,'#cbb99f'); 
obstacles.push({x,z:z+13,w:18,d:.25});
B(-5,1.75,-13,8,3.5,.25,'#cbb99f',true);
B(5,1.75,-13,8,3.5,.25,'#cbb99f',true);
B(0,3.25,-13,2.1,.5,.25,'#705744');
B(-5.4,1.75,0,7.2,3.5,.20,'#b09b80',true);
B(5.4,1.75,0,7.2,3.5,.20,'#b09b80',true);
B(0,3.2,0,3.6,.6,.20,'#705744');
B(0,3.57,0,18,.15,26,'#e1d3be');
for(let a of [-9,-5,4,9])B(0,3.46,a,2,.05,.65,'#ffe4a8');
// Reception, seating and bedroom furniture
B(-5, .55,-7,4,1.1,1.7,'#705540',true);B(-5,1.14,-7,4.2,.12,1.9,'#95795e');
B(5,.35,-7,3.4,.7,1.7,'#627b79',true);B(5,.73,-7.65,3.4,.65,.38,'#526c6b');
B(4, .25,8,2.8,.5,3.7,'#644d3b',true);B(4,.57,8,2.6,.27,3.5,'#e2d9c8');
B(4,.76,7.9,2.65,.17,2.3,'#79968f');B(4,.83,9.25,2.25,.25,.75,'#eee5d5');
B(6.4,.48,9,1,.96,1,'#80654b',true);B(6.4,1.18,9,.62,.45,.62,'#eac38a');
B(-6,.45,8,2,.9,3,'#80654b',true);
}
function buildMarketInterior(){
let x=1100,z=1000;
function B(dx,y,dz,w,h,d,c,solid=false){box(x+dx,y,z+dz,w,h,d,c);if(solid)obstacles.push({x:x+dx,z:z+dz,w,d})}
B(0,-.06,0,16,.18,22,'#c0b7a5');
B(-8,1.7,0,.25,3.4,22,'#b4c3bc',true);B(8,1.7,0,.25,3.4,22,'#b4c3bc',true);
B(0,1.7,11,16,3.4,.25,'#b4c3bc',true);
B(-4.8,1.7,-11,6.4,3.4,.25,'#b4c3bc',true);B(4.8,1.7,-11,6.4,3.4,.25,'#b4c3bc',true);
B(0,3.15,-11,3.2,.5,.25,'#637b72');B(0,3.48,0,16,.15,22,'#ddd5c6');
for(let a of [-5,0,5])B(0,3.35,a,2,.06,.7,'#f1e4b9');
for(let a of [-4,2]){B(-4,.75,a,3,1.5,1.1,'#697a76',true);
for(let j=0;j<5;j++)for(let k=0;k<3;k++)B(-5.1+j*.55,1.65+k*.18,a,.35,.30,.55,['#bf8e4d','#729c83','#b46550'][k]);}
B(4,.55,6,4,1.1,1.8,'#6b5140',true);B(4,1.14,6,4.2,.12,1.95,'#a58e73');
B(4,1.45,6,.7,.55,.18,'#293c45');
}
const CY=160,polar=(r,d)=>[Math.round(Math.cos(d*Math.PI/180)*r*10)/10,Math.round((CY+Math.sin(d*Math.PI/180)*r)*10)/10];
const ROADS=[...[['Mərkəz dairəsi',40],['Bağ halqası',140],['Böyük halqa',310],['Kənar yolu',450]].map(([name,r])=>({name,pts:Array.from({length:25},(_,i)=>polar(r,i*15))})),
...['Şərq pr.','Lalə küç.','Şimal pr.','Çinar küç.','Qərb pr.','Körpü küç.','Cənub pr.','Liman küç.'].map((name,i)=>({name,pts:[40,140,310,450].map(r=>polar(r,i*45))}))];
let lampList=[],stops=[];
function glow(x,y,z,w,h,d,c){let col=rgb(c),a=w/2,H=h/2,b=d/2,v=(i,j,k)=>[x+i*a,y+j*H,z+k*b];
for(let q of [[[-1,-1,-1],[1,-1,-1],[1,1,-1],[-1,1,-1]],[[-1,-1,1],[1,-1,1],[1,1,1],[-1,1,1]],[[-1,-1,-1],[-1,-1,1],[-1,1,1],[-1,1,-1]],[[1,-1,-1],[1,-1,1],[1,1,1],[1,1,-1]],[[-1,-1,-1],[1,-1,-1],[1,-1,1],[-1,-1,1]]])face(...q.map(n=>v(...n)),col,[0,3,0])}
function buildRoadExtras(){lampList=[];stops=[];
for(let r of ROADS){let run=0;for(let i=1;i<r.pts.length;i++){let [a,b]=r.pts[i-1],[c,d]=r.pts[i],L=Math.hypot(c-a,d-b),hx=(c-a)/L,hz=(d-b)/L;
for(let t=14;t<L;t+=36){let side=run++%2?1:-1,x=a+hx*t+hz*7.6*side,z=b+hz*t-hx*7.6*side;if(roadDist(x,z)<6.8)continue;
box(x,2.6,z,.16,5.2,.16,'#59646e');let X=x-hz*1.3*side,Z=z+hx*1.3*side;box((x+X)/2,5.2,(z+Z)/2,.1,.1,1.4,'#59646e',Math.atan2(X-x,Z-z));glow(X,5.08,Z,.55,.18,.55,'#ffe59a');lampList.push([X,Z])}}}
// svetoforlar
for(let [x,z] of [140,310].flatMap(r=>[0,45,90,135,180,225,270,315].map(d=>polar(r,d))))
for(let r of ROADS)for(let i=1;i<r.pts.length;i++){let [a,b]=r.pts[i-1],[c,d]=r.pts[i],L=Math.hypot(c-a,d-b);
for(let dir of [1,-1]){let hx=(c-a)/L*dir,hz=(d-b)/L*dir,sx=x-hx*9,sz=z-hz*9,u=((sx-a)*(c-a)+(sz-b)*(d-b))/(L*L);
if(u<0||u>1||Math.abs((sx-a)*hz-(sz-b)*hx)>3||stops.some(o=>Math.hypot(o.x-sx,o.z-sz)<6&&o.hx*hx+o.hz*hz>.7))continue;
let q={x:sx,z:sz,hx,hz,axis:Math.abs(hx)>Math.abs(hz)?1:0,px:sx+hz*7,pz:sz-hx*7};stops.push(q);
box(sx+hz*3,.03,sz-hx*3,5.6,.03,.4,'#f1efe6',Math.atan2(hx,hz));box(q.px,1.9,q.pz,.18,3.8,.18,'#4b555d');box(q.px,3.9,q.pz,.55,1.4,.55,'#1d252c')}}
// yol çalaları
for(let n=0,tries=0;n<80&&tries<900;tries++){let r=pick(ROADS),i=1+Math.floor(rand()*(r.pts.length-1)),[a,b]=r.pts[i-1],[c,d]=r.pts[i],t=rand(),g=Math.atan2(c-a,d-b),o=rand()<.5?2.7:-2.7;
let x=a+(c-a)*t+Math.cos(g)*o,z=b+(d-b)*t-Math.sin(g)*o;if(stops.some(q=>Math.hypot(q.x-x,q.z-z)<10)||Math.hypot(x+230,z-157)<15)continue;n++;
features.push({x,z,type:'hole',w:1.4,d:1.4});box(x,.03,z,1.8,.02,1.6,'#6b665e',g);box(x,.045,z,1.35,.02,1.15,'#14171a',g+.5)}}
function drawSignals(eye){for(let q of stops){if(Math.hypot(q.px-eye[0],q.pz-eye[2])>120)continue;let st=signalState(q.axis);
for(let [j,n] of ['red','yellow','green'].entries())glow(q.px-q.hx*.3,4.34-j*.43,q.pz-q.hz*.3,.34,.32,.34,st===n?['#ff3020','#ffd020','#20f070'][j]:'#2a2422')}}
function redAhead(o,hx,hz){return stops.find(q=>{let f=(q.x-o.x)*q.hx+(q.z-o.z)*q.hz;return q.hx*hx+q.hz*hz>.7&&f>1.5&&f<4.5&&Math.abs((q.x+q.hz*2.7-o.x)*q.hz-(q.z-q.hx*2.7-o.z)*q.hx)<4&&signalState(q.axis)!=='green'})}
let inHole=false;
function roadRules(ox,oz){
let hx=Math.sin(car.a)*Math.sign(car.v),hz=Math.cos(car.a)*Math.sign(car.v);
for(let q of stops){let a=(ox-q.x)*q.hx+(oz-q.z)*q.hz,b=(car.x-q.x)*q.hx+(car.z-q.z)*q.hz;
if(a<0&&b>=0&&q.hx*hx+q.hz*hz>.7&&Math.abs((car.x-q.x)*q.hz-(car.z-q.z)*q.hx-0)<7&&signalState(q.axis)==='red'){msg('Qırmızı işıq!');offense()}}
let hole=features.some(f=>Math.abs(car.x-f.x)<1.2&&Math.abs(car.z-f.z)<1.2);
if(hole&&!inHole&&Math.abs(car.v)>5){car.v*=.82;bounceV-=1.4;car.damage=Math.min(100,car.damage+1);msg('Çala!')}inHole=hole}
const SHORE=[[-650,-345],[-300,-375],[0,-345],[300,-380],[650,-350]];
function shoreZ(x){for(let i=1;i<SHORE.length;i++){let [a,b]=SHORE[i-1],[c,d]=SHORE[i];if(x<=c)return b+(d-b)*(x-a)/(c-a)}return -75}
function roadDist(x,z){let m=1e9;for(let r of ROADS)for(let i=1;i<r.pts.length;i++){let [a,b]=r.pts[i-1],[c,d]=r.pts[i],u=c-a,v=d-b,t=Math.max(0,Math.min(1,((x-a)*u+(z-b)*v)/(u*u+v*v)));m=Math.min(m,Math.hypot(x-a-u*t,z-b-v*t))}return m}
function build(){if(staticMesh)gl.deleteBuffer(staticMesh.b);verts=[];seed=92;obstacles=[];traffic=[];people=[];features=[];signals=[];stations=[];bounce=bounceV=tilt=0;pursuitUnit=null;heat=0;speedFlag=false;speedTime=slowTime=throttle=0;
Object.assign(hotel,{x:-100,z:176});Object.assign(market,{x:100,z:176});
box(0,-.35,0,1360,.5,1360,'#8b8f7a');
for(let x=-655;x<660;x+=10){let z=shoreZ(x),dz=Math.abs(shoreZ(x+5)-shoreZ(x-5));box(x,-.04,(z-700)/2,10,.1,z+700,'#3f7c96');box(x,.3,z,10.5,.6,2,'#d1c5ad');obstacles.push({x,z,w:10,d:dz+3})}
ROADS.forEach((r,n)=>{for(let i=1;i<r.pts.length;i++){let [a,b]=r.pts[i-1],[c,d]=r.pts[i],L=Math.hypot(c-a,d-b),g=Math.atan2(c-a,d-b),y=n*.002;
box((a+c)/2,y-.05,(b+d)/2,12,.1,L+5,'#424a53',g);
for(let t=4;t<L-3;t+=8)box(a+(c-a)*t/L,y+.012,b+(d-b)*t/L,.15,.02,3,'#e6dcae',g)}});
const spots=[[0,160,35],[-100,190,20],[100,190,20],[86,368,24],[-86,-48,24],[-360,309,24],[360,11,24],[-149,520,62],[86,-48,45]];
for(let x=-630;x<=630;x+=27)for(let z=-290;z<=630;z+=27){
let far=Math.abs(x)>330||z>330;
if(z<shoreZ(x)+28||roadDist(x,z)<19||spots.some(([a,b,r])=>Math.hypot(x-a,z-b)<r+9))continue;
if(z<shoreZ(x)+48){box(x,1.4,z,.4,2.8,.4,'#785b40');ellipsoid(x,3.6,z,2.4,2.2,2.4,'#47784b',0,8);continue}
if(far&&rand()<.28){box(x,.03,z,23,.06,23,'#5f8a4e');for(let k=0;k<3;k++){let tx=x+(rand()-.5)*18,tz=z+(rand()-.5)*18;box(tx,1.2,tz,.35,2.4,.35,'#70533c');ellipsoid(tx,3.2,tz,1.8,2,1.8,'#47784b',0,8)}continue}
let w=14+rand()*5,h=far?4+rand()*7:8+rand()*(z>80?24:13),c=pick(['#d6c29c','#cbb084','#e0d0b0','#b7b3aa']);
box(x,h/2,z,w,h,w,c);box(x,h+.25,z,w+.6,.5,w+.6,'#8a6f58');obstacles.push({x,z,w,d:w});
for(let y=2.5;y<h-1;y+=3.2){box(x,y,z,w+.08,1.4,w*.8,'#4e6e80');box(x,y,z,w*.8,1.4,w+.08,'#4e6e80')}}
const solid=(x,y,z,w,h,d,c,g=0)=>{box(x,y,z,w,h,d,c,g);if(y-h/2<2)obstacles.push({x,z,w,d})};
// mərkəz qülləsi
for(let k=0;k<6;k++)solid(0,6+k*12,160,16-k*2.2,12,16-k*2.2,k%2?'#4a93bd':'#d9e2e8');glow(0,75,160,1.2,6,1.2,'#ffe59a');
// stadion
for(let t of [-35,35])solid(-149,4,520+t,90,8,8,'#d5d8dc');for(let t of [-45,45])solid(-149+t,4,520,8,8,62,'#c3c8ce');box(-149,.05,520,76,.08,54,'#3f9150');box(-149,.11,520,.4,.02,54,'#eeeeee');
// göl
box(86,.04,-48,70,.08,70,'#6a9a55');ellipsoid(86,.1,-48,26,.08,22,'#3f86a8',0,32);obstacles.push({x:86,z:-48,w:40,d:34});
for(let k=0;k<16;k++){let a=k*Math.PI/8,x=86+Math.cos(a)*32,z=-48+Math.sin(a)*30;box(x,1.2,z,.35,2.4,.35,'#70533c');ellipsoid(x,3.2,z,1.8,2,1.8,'#47784b',0,8)}
solid(-100,7,192,14,14,10,'#b9a0c8');solid(100,2.5,192,14,5,10,'#76b7a6');
buildRoadExtras();buildStation(86,368);buildStation(-86,-48);buildStation(-360,309);buildStation(360,11);
buildHotelInterior();buildMarketInterior();staticMesh=upload();
for(let i=0;i<96;i++){let r=ROADS[i%ROADS.length],v={path:r.pts,i:1+Math.floor(rand()*(r.pts.length-1)),dir:rand()<.5?1:-1,speed:5+rand()*5,color:pick(paints),model:Math.floor(rand()*models.length),police:i%9===0};
if(v.police)v.color='#d9e3ea';let p=v.path[v.i],q=v.path[v.i-1],f=rand();v.a=Math.atan2(v.dir*(p[0]-q[0]),v.dir*(p[1]-q[1]));if(v.dir<0)v.i--;
v.x=q[0]+(p[0]-q[0])*f+Math.cos(v.a)*2.7;v.z=q[1]+(p[1]-q[1])*f-Math.sin(v.a)*2.7;
if(!traffic.some(o=>vehicleOverlap(v,o))&&Math.hypot(v.x-car.x,v.z-car.z)>15)traffic.push(v)}
for(let i=0;i<80;i++){let r=pick(ROADS),j=1+Math.floor(rand()*(r.pts.length-1)),[a,b]=r.pts[j-1],[c,d]=r.pts[j],f=rand(),g=Math.atan2(c-a,d-b);people.push({x:a+(c-a)*f+Math.cos(g)*8,z:b+(d-b)*f-Math.sin(g)*8,a:0,ang:g,hit:0})}
}
function moveBaku(t,dt){let p=t.path[t.i],q=t.path[t.i-t.dir]||p,g=Math.atan2(p[0]-q[0],p[1]-q[1]),tx=p[0]+Math.cos(g)*2.7,tz=p[1]-Math.sin(g)*2.7;
if(Math.hypot(tx-t.x,tz-t.z)<3){if(!t.path[t.i+t.dir])t.dir*=-1;t.i+=t.dir;return}
t.a=Math.atan2(tx-t.x,tz-t.z);let n={x:t.x+Math.sin(t.a)*t.speed*dt,z:t.z+Math.cos(t.a)*t.speed*dt,a:t.a};
if(redAhead(t,Math.sin(t.a),Math.cos(t.a)))return;
if(people.some(o=>pedNear(n,o))||vehicleOverlap(n,car)){t.wait=0;return}
if(traffic.some(o=>o!==t&&vehicleOverlap(n,o))){t.wait=(t.wait||0)+dt;if(t.wait<3)return}else t.wait=0;t.x=n.x;t.z=n.z}

</script>
<script>
function carMesh(x,z,a,color,conf={},model=0,dam=0,lift=0){let co=Math.cos(a),si=Math.sin(a),h=((conf.susp||3)-3)*.045+lift;
// uzunluq,en,gövdə,dam hündürlüyü,şüşə önü,şüşə arxası,dam önü,dam arxası,spoyler
const T={sedan:[4.5,1.8,.55,1.48,.20,-.30,.07,-.18,0],classic:[4.1,1.65,.55,1.55,.17,-.27,.11,-.23,0],hatch:[4.1,1.78,.56,1.52,.21,-.46,.07,-.40,0],wagon:[4.8,1.85,.57,1.52,.20,-.47,.08,-.43,0],suv:[4.7,1.98,.78,1.98,.19,-.47,.12,-.44,0],coupe:[4.35,1.85,.48,1.32,.14,-.34,-.02,-.17,1],super:[4.55,1.98,.36,1.13,.24,-.25,.03,-.13,2],ev:[4.95,1.94,.48,1.36,.26,-.40,.05,-.18,0]};
let type=['sedan','wagon','sedan','classic','coupe','coupe','suv','sedan','hatch','sedan','super','super','coupe','ev','suv','coupe','suv','hatch'][model]||'sedan';
let [L,W,H,roofY,gf,gr,rf,rr,sp]=T[type],top=.36+H;
function P(l,y,t){return [x+l*co+t*si,y+h,z-l*si+t*co]}
function B(l,y,t,w,hh,d,c){box(x+l*co+t*si,y+h,z-l*si+t*co,w,hh,d,c,a)}
box(x,.035,z,W+.15,.012,L+.1,'#30363b',a);
B(0,.36+H/2,0,W,H,L*.86,color);
for(let s of [-1,1]){B(0,.34+H*.38,s*L*.465,W*.94,H*.7,L*.07,color);B(0,.33,s*L*.49,W*.96,.16,.1,'#2a3036')}
let base=[P(-W*.45,top,L*gr),P(W*.45,top,L*gr),P(W*.45,top,L*gf),P(-W*.45,top,L*gf)],roof=[P(-W*.37,roofY,L*rr),P(W*.37,roofY,L*rr),P(W*.37,roofY,L*rf),P(-W*.37,roofY,L*rf)];
let glass=rgb('#2c4759');for(let k=0;k<4;k++){let m=(k+1)%4;face(base[k],base[m],roof[m],roof[k],glass,[0,.6,k===0?-1:1])}
face(...roof,rgb(color),[0,1,0]);
for(let s of [-1,1]){B(s*W*.41,(top+roofY)/2,L*(rf+rr)/2,.06,roofY-top,.1,color);B(s*(W/2+.1),top+.08,L*gf-.15,.2,.12,.22,color);
B(s*W*.34,top-.14,L*.5,W*.22,type==='super'?.06:.13,.05,'#e8f6ff');B(s*W*.34,top-.14,-L*.5,W*.24,.11,.05,'#c92f2f');
for(let t of [-L*.31,L*.31]){let r=(type==='suv'?.4:.33)+(conf.rim||3)*.015,X=x+s*(W/2-.02)*co+t*si,Z=z-s*(W/2-.02)*si+t*co;let wa=a+(t>0&&Math.hypot(x-car.x,z-car.z)<.01?wheelTurn*.5:0),wc=Math.cos(wa),ws=Math.sin(wa),y0=r+.04+h;wheel(X,y0,Z,r,.26,wa,'#181b20');wheel(X+s*.14*wc,y0,Z-s*.14*ws,r*.62,.03,wa,'#59636e');let roll=(x*si+z*co)/r;for(let k=0;k<3;k++){let q=roll+k*Math.PI/3,u=Math.sin(q)*r*.6,v=Math.cos(q)*r*.6,P2=(i,j)=>[X+s*.17*wc+ws*(u*i-v*j),y0+v*i+u*j,Z-s*.17*ws+wc*(u*i-v*j)];face(P2(-1,-.1),P2(1,-.1),P2(1,.1),P2(-1,.1),rgb('#eef2f6'),[s*wc,0,-s*ws])}}}
if(type!=='ev')B(0,.34+H*.45,L*.502,W*.42,H*.35,.04,'#20272e');
if(type==='suv'){for(let s of [-1,1])B(s*W*.3,roofY+.07,L*(rf+rr)/2,.07,.07,L*.45,'#22282e')}
if(sp){B(0,top+(sp===2?.2:.07),-L*.45,W*.86,.06,.3,color);if(sp===2)for(let s of [-1,1])B(s*W*.3,top+.09,-L*.45,.07,.2,.1,'#22282e')}
if(dam>30)B(0,top+.02,L*.36,W*.7,.04,.6,'#595359')}
function person(x,z,a,c){box(x,1.1,z,.43,.64,.27,c,a);box(x,1.59,z,.29,.3,.29,'#c99d7c',a);for(let s of [-1,1]){box(x+s*.12,.48,z,.17,.58,.2,'#354254',a);box(x+s*.29,1.06,z,.14,.52,.19,'#b88e71',a)}}
function cockpit(x,z,a,color,lift=0){
let co=Math.cos(a),si=Math.sin(a);
function H(l,y,t,rx,ry,rz,c){ellipsoid(x+l*co+t*si,y+lift,z-l*si+t*co,rx,ry,rz,c,a,20)}
H(0,.91,1.94,.86,.18,1.23,color);
for(let s of [-1,1]){H(s*.68,.96,1.92,.22,.21,.99,color);H(s*.68,1.035,2.45,.12,.045,.29,'#b3c4cb')}
}
function exteriorLights(x,z,a,turn=0,warning=false,head=false,patrol=false){
let co=Math.cos(a),si=Math.sin(a);
function B(l,y,t,w,h,d,c){box(x+l*co+t*si,y,z-l*si+t*co,w,h,d,c,a)}
let blink=Math.floor(clock*2.4)%2===0;
for(let s of [-1,1]){
if(blink&&(warning||turn===s)){B(s*.75,.78,2.24,.20,.12,.08,'#ffad28');B(s*.75,.75,-2.24,.20,.13,.08,'#ff9b24')}
if(head){B(s*.57,.74,2.25,.40,.19,.08,'#eefaff')}
}
if(patrol){for(let s of [-1,1]){B(s*.91,.65,0,.045,.18,3.1,'#285eae');B(s*.92,.80,-.35,.035,.055,.75,'#244a80')}
B(0,1.58,0,.90,.14,.30,'#28333c');B(-.28,1.69,0,.36,.16,.27,blink?'#398dff':'#204875');B(.28,1.69,0,.36,.16,.27,blink?'#842924':'#ff3930')}
}
// Rear-view mirrors use separate camera views rendered to textures.
let mirrorTargets=null,mirrorProg=null,quadBuffer=null,mirrorFrame=0;
function initMirrors(){
mirrorProg=gl.createProgram();
gl.attachShader(mirrorProg,shader(gl.VERTEX_SHADER,`attribute vec2 pos;varying vec2 uv;void main(){uv=pos*.5+.5;gl_Position=vec4(pos,0.,1.);}`));
gl.attachShader(mirrorProg,shader(gl.FRAGMENT_SHADER,`precision mediump float;uniform sampler2D tex;varying vec2 uv;void main(){gl_FragColor=texture2D(tex,uv);}`));
gl.linkProgram(mirrorProg);quadBuffer=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,quadBuffer);
gl.bufferData(gl.ARRAY_BUFFER,new Float32Array([-1,-1,1,-1,-1,1,1,1]),gl.STATIC_DRAW);
mirrorTargets=[0,1,2].map(()=>{let tex=gl.createTexture(),fb=gl.createFramebuffer(),depth=gl.createRenderbuffer();
gl.bindTexture(gl.TEXTURE_2D,tex);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,256,96,0,gl.RGBA,gl.UNSIGNED_BYTE,null);
for(let [p,v] of [[gl.TEXTURE_MIN_FILTER,gl.LINEAR],[gl.TEXTURE_MAG_FILTER,gl.LINEAR],[gl.TEXTURE_WRAP_S,gl.CLAMP_TO_EDGE],[gl.TEXTURE_WRAP_T,gl.CLAMP_TO_EDGE]])gl.texParameteri(gl.TEXTURE_2D,p,v);
gl.bindFramebuffer(gl.FRAMEBUFFER,fb);gl.framebufferTexture2D(gl.FRAMEBUFFER,gl.COLOR_ATTACHMENT0,gl.TEXTURE_2D,tex,0);
gl.bindRenderbuffer(gl.RENDERBUFFER,depth);gl.renderbufferStorage(gl.RENDERBUFFER,gl.DEPTH_COMPONENT16,256,96);
gl.framebufferRenderbuffer(gl.FRAMEBUFFER,gl.DEPTH_ATTACHMENT,gl.RENDERBUFFER,depth);return {tex,fb}});
gl.bindFramebuffer(gl.FRAMEBUFFER,null);
}
function renderMirrors(w,h){
let visible=!walk&&cam===1&&!menuOpen;$('mirrorUI').style.display=visible?'block':'none';if(!visible)return;
if(!mirrorTargets)initMirrors();
let s=Math.sin(car.a),c=Math.cos(car.a);
if(mirrorFrame++%4===0||mirrorFrame===1){
gl.useProgram(prog);
for(let i=0;i<3;i++){
let side=[0,-1,1][i],eye=[car.x-s*2.65+side*c*1.1,2.05,car.z-c*2.65-side*s*1.1];
let dir=norm([-s+side*c*.22,0,-c-side*s*.22]),right=norm(cross([0,1,0],dir)),up=norm(cross(dir,right));
gl.bindFramebuffer(gl.FRAMEBUFFER,mirrorTargets[i].fb);gl.viewport(0,0,256,96);gl.enable(gl.DEPTH_TEST);
gl.clearColor(...envSky,1);gl.clear(gl.COLOR_BUFFER_BIT|gl.DEPTH_BUFFER_BIT);
for(let [n,v] of Object.entries({eye,rightV:right,upV:up,forwardV:dir}))gl.uniform3fv(uniforms[n],v);
gl.uniform1f(uniforms.aspect,-256/96);draw(staticMesh);draw(dynamic);
}}
gl.bindFramebuffer(gl.FRAMEBUFFER,null);gl.useProgram(mirrorProg);gl.disable(gl.DEPTH_TEST);
gl.bindBuffer(gl.ARRAY_BUFFER,quadBuffer);let p=gl.getAttribLocation(mirrorProg,'pos');gl.enableVertexAttribArray(p);gl.vertexAttribPointer(p,2,gl.FLOAT,false,0,0);
gl.activeTexture(gl.TEXTURE0);gl.uniform1i(gl.getUniformLocation(mirrorProg,'tex'),0);
let rect=canvas.getBoundingClientRect();
['mirrorCenter','mirrorLeft','mirrorRight'].forEach((id,i)=>{let r=$(id).getBoundingClientRect(),sx=w/rect.width,sy=h/rect.height;
gl.viewport(Math.round((r.left-rect.left)*sx),Math.round(h-(r.bottom-rect.top)*sy),Math.round(r.width*sx),Math.round(r.height*sy));
gl.bindTexture(gl.TEXTURE_2D,mirrorTargets[i].tex);gl.drawArrays(gl.TRIANGLE_STRIP,0,4)});
gl.viewport(0,0,w,h);gl.enable(gl.DEPTH_TEST);gl.useProgram(prog);
}
build();
function sync(){let c=configs[+$('vehicle').value];$('paint').value=c.paint;for(let k of ['engine','susp','rim'])$(k).value=c[k]}
sync();$('vehicle').onchange=sync;
for(let k of ['paint','engine','susp','rim'])$(k).oninput=()=>configs[+$('vehicle').value][k]=k==='paint'?$(k).value:+$(k).value;
function msg(s){$('notice').textContent=s;$('notice').style.display='block';clearTimeout(msg.timer);msg.timer=setTimeout(()=>$('notice').style.display='none',2200)}
$('city').onchange=()=>{city='driving';car={x:-230,z:157.3,a:Math.PI/2,v:0,damage:0};walk=false;indoors=false;cam=0;race=null;build();msg('Yeni şəhər')};
function camera(){cam=(cam+1)%4;msg(['Arxa kamera','Salon kamerası','Yuxarı kamera','Sərbəst kamera: sürüşdür və yaxınlaşdır'][cam])}
function toggleTune(){$('panel').style.display=$('panel').style.display==='block'?'none':'block'}
function exitCar(){if(!walk){if(Math.abs(car.v)>2){msg('Əvvəl maşını saxla');return}walk=true;px=car.x+2.2*Math.cos(car.a);pz=car.z-2.2*Math.sin(car.a);look=car.a;pitch=0;msg('Piyada rejimi')}else if(Math.hypot(px-car.x,pz-car.z)<5){walk=false;msg('Maşına mindin')}else msg('Maşına yaxınlaş')}
$('cam').onclick=camera;$('tune').onclick=toggleTune;$('close').onclick=toggleTune;$('exit').onclick=contextAction;
function settings(){settingsOpen=!settingsOpen;$('top').style.display=settingsOpen?'flex':'none';$('quickControls').style.display=settingsOpen?'flex':'none';
if(settingsOpen)$('quickControls').style.top=($('top').getBoundingClientRect().bottom+8)+'px';
if(!settingsOpen&&document.activeElement instanceof HTMLElement)document.activeElement.blur()}
$('settingsBtn').onclick=settings;
function setIndicator(n){indicator=indicator===n?0:n;hazards=false}
function setHazard(){hazards=!hazards;indicator=0}
function setLights(){lights=!lights}
$('leftSignal').onclick=()=>setIndicator(-1);$('rightSignal').onclick=()=>setIndicator(1);
$('hazard').onclick=setHazard;$('headlights').onclick=setLights;
$('mapBtn').onclick=()=>{mapBig=!mapBig};
$('mapView').onclick=e=>{if(mapBig){let r=$('mapView').getBoundingClientRect(),mx=(e.clientX-r.left)/r.width*240,my=(e.clientY-r.top)/r.height*240;
let n=raceStarts.findIndex(s=>Math.hypot(mx-(120+s.x*240/690),my-(120-s.z*240/690))<9);
if(n>=0){gpsTarget=null;navTrack=n;msg('Yarış '+(n+1)+' xəritədə seçildi');return}}
mapBig=!mapBig};
$('soundBtn').onclick=()=>{soundOn=!soundOn;$('soundBtn').textContent='Səs: '+(soundOn?'açıq':'bağlı');if(soundOn)startAudio()};
let particles=[],flash=0,audioCtx=null,rainGain=null,motorFilter=null,motorHarm=null,exhaustGain=null,noiseBuffer=null,lastCrash=-10,lastPunch=-10;
function startAudio(){try{audioCtx??=new (window.AudioContext||window.webkitAudioContext)();
if(audioCtx.state==='suspended')audioCtx.resume();
if(!engineOsc){engineOsc=audioCtx.createOscillator();engineGain=audioCtx.createGain();let filter=motorFilter=audioCtx.createBiquadFilter();
engineOsc.type='sawtooth';filter.type='lowpass';filter.frequency.value=180;engineGain.gain.value=0;
engineOsc.connect(filter);filter.connect(engineGain);engineGain.connect(audioCtx.destination);engineOsc.start();
motorHarm=audioCtx.createOscillator();let harmonicLevel=audioCtx.createGain();motorHarm.type='triangle';harmonicLevel.gain.value=.28;
motorHarm.connect(harmonicLevel);harmonicLevel.connect(filter);motorHarm.start();
sirenOsc=audioCtx.createOscillator();sirenGain=audioCtx.createGain();sirenOsc.type='sine';sirenGain.gain.value=0;
sirenOsc.connect(sirenGain);sirenGain.connect(audioCtx.destination);sirenOsc.start();
let buffer=noiseBuffer=audioCtx.createBuffer(1,audioCtx.sampleRate*2,audioCtx.sampleRate),data=buffer.getChannelData(0);
for(let i=0;i<data.length;i++)data[i]=Math.random()*2-1;
let noise=audioCtx.createBufferSource(),filter2=audioCtx.createBiquadFilter();noise.buffer=buffer;noise.loop=true;
filter2.type='lowpass';filter2.frequency.value=1100;rainGain=audioCtx.createGain();rainGain.gain.value=0;
noise.connect(filter2);filter2.connect(rainGain);rainGain.connect(audioCtx.destination);noise.start();
let exhaust=audioCtx.createBufferSource(),band=audioCtx.createBiquadFilter();exhaust.buffer=buffer;exhaust.loop=true;
band.type='bandpass';band.frequency.value=115;band.Q.value=.8;exhaustGain=audioCtx.createGain();exhaustGain.gain.value=0;
exhaust.connect(band);band.connect(exhaustGain);exhaustGain.connect(audioCtx.destination);exhaust.start()}}catch(e){}}
function updateAudio(){if(!audioCtx||!engineOsc||!engineGain)return;let t=audioCtx.currentTime,on=soundOn&&!menuOpen&&!phoneOpen&&!hotelOpen;
let v=Math.abs(car.v),gear=[8,17,29,42,60].findIndex(n=>v<n);if(gear<0)gear=4;
let lo=[0,8,17,29,42][gear],hi=[8,17,29,42,60][gear],rpm=Math.min(1,(v-lo)/(hi-lo));
let hz=27+Math.max(0,rpm)*62+(+$('vehicle').value%3)*3+throttle*9;
engineOsc.frequency.setTargetAtTime(hz,t,.10);
if(motorHarm)motorHarm.frequency.setTargetAtTime(hz*2,t,.10);
if(motorFilter)motorFilter.frequency.setTargetAtTime(130+rpm*230+throttle*310,t,.15);
engineGain.gain.setTargetAtTime(on&&!walk&&engineOn?.022+throttle*.021:0,t,.10);
if(exhaustGain)exhaustGain.gain.setTargetAtTime(on&&!walk?.008+throttle*.022:0,t,.12);
sirenOsc.frequency.setTargetAtTime(630+190*Math.sin(clock*8),t,.04);
sirenGain.gain.setTargetAtTime(on&&heat?.018:0,t,.1);
if(rainGain)rainGain.gain.setTargetAtTime(on?rainAmt*.045:0,t,.3);
let tick=Math.floor(clock*2);if(on&&(indicator||hazards)&&tick!==lastTick&&tick%2===0){
let o=audioCtx.createOscillator(),g=audioCtx.createGain();o.frequency.value=750;g.gain.setValueAtTime(.035,t);g.gain.exponentialRampToValueAtTime(.001,t+.045);o.connect(g);g.connect(audioCtx.destination);o.start(t);o.stop(t+.05)}lastTick=tick}
function impact(x,z){for(let i=0;i<12;i++){let a=Math.random()*Math.PI*2,v=.5+Math.random()*2;
particles.push({x,z,y:1.15,vx:Math.cos(a)*v,vz:Math.sin(a)*v,vy:Math.random()*2,life:.22+Math.random()*.22})}
flash=.22;
try{if(!soundOn)return;audioCtx??=new (window.AudioContext||window.webkitAudioContext)();if(audioCtx.state==='suspended')audioCtx.resume();
let osc=audioCtx.createOscillator(),gain=audioCtx.createGain(),t=audioCtx.currentTime;
osc.type='triangle';osc.frequency.setValueAtTime(130,t);osc.frequency.exponentialRampToValueAtTime(45,t+.09);
gain.gain.setValueAtTime(.07,t);gain.gain.exponentialRampToValueAtTime(.001,t+.1);osc.connect(gain);gain.connect(audioCtx.destination);osc.start(t);osc.stop(t+.11)}catch(e){}
}
function vehicleCrashSound(speed){
if(!soundOn||!audioCtx||!noiseBuffer||clock-lastCrash<.65)return;lastCrash=clock;
try{let t=audioCtx.currentTime,src=audioCtx.createBufferSource(),filter=audioCtx.createBiquadFilter(),g=audioCtx.createGain();
src.buffer=noiseBuffer;filter.type='bandpass';filter.frequency.value=440;filter.Q.value=.65;
g.gain.setValueAtTime(Math.min(.18,.045+speed*.004),t);g.gain.exponentialRampToValueAtTime(.001,t+.32);
src.connect(filter);filter.connect(g);g.connect(audioCtx.destination);src.start(t);src.stop(t+.33);
let o=audioCtx.createOscillator(),v=audioCtx.createGain();o.type='triangle';o.frequency.setValueAtTime(100,t);o.frequency.exponentialRampToValueAtTime(32,t+.18);
v.gain.setValueAtTime(.10,t);v.gain.exponentialRampToValueAtTime(.001,t+.2);o.connect(v);v.connect(audioCtx.destination);o.start(t);o.stop(t+.21)}catch(e){}
}
function interact(){if(!walk||indoors){if(!walk)msg('Əvvəl maşından düş');return}
if(clock-lastPunch<.35)return;lastPunch=clock;
let hand=$('punchView');hand.classList.remove('swing');void hand.offsetWidth;hand.classList.add('swing');
let p=people.find(p=>{let dx=p.x-px,dz=p.z-pz,d=Math.hypot(dx,dz);return d<2.3&&(dx*Math.sin(look)+dz*Math.cos(look))>d*.45});
if(p){impact(p.x,p.z);p.hit=3;p.health=(p.health??30)-10;p.x+=Math.sin(look)*.4;p.z+=Math.cos(look)*.4;if(p.health<=0){p.hit=0;p.ang=look+Math.PI;msg('NPC uzaqlaşır');p.health=30}else msg('NPC cavab verir!')}}
$('punchView').addEventListener('animationend',()=>$('punchView').classList.remove('swing'));
addEventListener('keydown',e=>{
if(marketOpen){if(e.code==='Escape'&&!e.repeat){marketOpen=false;$('marketDialog').style.display='none'}return}
if(phoneOpen){if(!e.repeat&&(e.code==='KeyF'||e.code==='Escape')){e.preventDefault();closePhone()}
else if(!e.repeat&&phonePage==='toki'&&(e.code==='ArrowDown'||e.code==='ArrowUp')){e.preventDefault();tokiIndex=(tokiIndex+(e.code==='ArrowDown'?1:tokiPosts.length-1))%tokiPosts.length;renderPhone()}return}
if(e.code==='KeyF'&&!e.repeat&&!menuOpen&&!hotelOpen&&!['INPUT','SELECT'].includes(document.activeElement.tagName)){e.preventDefault();openPhone();return}
if(e.code==='Escape'&&!e.repeat){if(hotelOpen){hotelOpen=false;$('hotelDialog').style.display='none'}else if($('panel').style.display==='block')toggleTune();else if(settingsOpen)settings();else if(menuOpen&&started)closeMenu();else openMenu();return}
if(hotelOpen||menuOpen||['INPUT','SELECT'].includes(document.activeElement.tagName))return;if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space'].includes(e.code))e.preventDefault();keys[e.code]=true;if(!e.repeat){if(e.code==='KeyI')toggleEngine();if(e.code==='KeyC')camera();if(e.code==='KeyT')toggleTune();if(e.code==='KeyE')contextAction();if(e.code==='KeyU')refuel();if(e.code==='KeyG')cycleWipers();if(e.code==='KeyB')flashHighBeams();if(e.code==='KeyZ')setIndicator(-1);if(e.code==='KeyX')setIndicator(1);if(e.code==='KeyV')setHazard();if(e.code==='KeyL')setLights();if(e.code==='KeyM')mapBig=!mapBig;if(e.code==='KeyK')cycleWipers()}});
addEventListener('keyup',e=>keys[e.code]=false);addEventListener('blur',()=>keys={});
let dragging=false,fYaw=0,fPitch=.35,fDist=11;canvas.addEventListener('wheel',e=>{if(cam===3){e.preventDefault();fDist=Math.max(5,Math.min(60,fDist*(e.deltaY>0?1.12:.89)))}},{passive:false});canvas.addEventListener('pointerdown',e=>{if(e.button!==0)return;dragging=true;canvas.setPointerCapture(e.pointerId);if(walk&&!menuOpen&&!phoneOpen&&!hotelOpen)interact()});canvas.addEventListener('pointerup',()=>dragging=false);canvas.addEventListener('pointercancel',()=>dragging=false);canvas.addEventListener('pointermove',e=>{if(dragging&&!walk&&cam===3){fYaw+=e.movementX*.006;fPitch=Math.max(.05,Math.min(1.45,fPitch+e.movementY*.005))}if(dragging&&walk){look+=e.movementX*.004;pitch=Math.max(-1,Math.min(1,pitch-e.movementY*.004))}});
document.querySelectorAll('[data-key]').forEach(b=>{b.onpointerdown=e=>{e.preventDefault();b.setPointerCapture(e.pointerId);keys[b.dataset.key]=true};b.onpointerup=b.onpointercancel=b.onlostpointercapture=()=>keys[b.dataset.key]=false});
document.querySelectorAll('[data-mobile]').forEach(b=>b.onclick=()=>{let target=$(b.dataset.mobile);if(target&&target.onclick)target.onclick()});
const routes=[140,310].map(r=>[135,90,45,0,315,270,225,180].map(d=>polar(r,d)));const oldRoutes=[[[3,34],[34,39],[39,8],[8,3],[3,5]].map(([x,z])=>[x-42,z+42]),[[3,76],[-34,81],[-39,8],[-8,3],[3,5]].map(([x,z])=>[x+84,z])];
let route=routes[0],track=0,saveTimer=0;
function startRace(which=0){if(menuOpen||indoors)return;let s=raceStarts[which];
let d=Math.hypot(car.x-s.x,car.z-s.z);
if(walk||d>7){gpsTarget=null;navTrack=which;msg('Yarış başlanğıcına get · '+Math.round(d)+' m');return}
if(Math.abs(car.v)>1){msg('Başlamaq üçün dayan');return}
track=which;navTrack=-1;gpsTarget=null;route=routes[track];race={index:0,time:0};msg('Yarış başladı! Sarı işarələri izlə.')}
function pumpDistance(x,z){let d=Infinity;for(let s of stations)for(let p of s.pumps)d=Math.min(d,Math.hypot(p.x-x,p.z-z));return d}
function contextAction(){let x=walk?px:car.x,z=walk?pz:car.z;
if(marketOpen)return;
if(indoors==='market'){
if(Math.hypot(x-1100,z-989)<3){indoors=false;walk=true;px=market.x;pz=market.z;look=-Math.PI/2;pitch=0;msg('Marketdən çıxdın');return}
if(Math.hypot(x-1104,z-1006)<4){marketOpen=true;keys={};$('marketDialog').style.display='grid';return}
msg('Kassaya və ya çıxışa yaxınlaş');return
}
if(indoors){
if(Math.hypot(x-1000,z-988.5)<3){indoors=false;walk=true;px=hotel.x;pz=hotel.z;look=-Math.PI/2;pitch=0;msg('Hoteldən çıxdın');return}
if(Math.hypot(x-1004,z-1008)<4){hotelOpen=true;keys={};$('hotelDialog').style.display='grid';return}
msg('Çarpayıya və ya çıxışa yaxınlaş');return
}
if(!walk&&pumpDistance(x,z)<4.5&&Math.abs(car.v)<1){refuel();return}
if(Math.hypot(x-market.x,z-market.z)<6&&Math.abs(car.v)<1){
indoors='market';walk=true;px=1100;pz=990.5;look=0;pitch=0;keys={};msg('Marketə daxil oldun');return}
if(Math.hypot(x-hotel.x,z-hotel.z)<8&&Math.abs(car.v)<1){
indoors=true;walk=true;px=1000;pz=990.5;look=0;pitch=0;keys={};msg('Hotelə daxil oldun · çarpayı üçün E');return}
if(!walk&&Math.abs(car.v)<1){let n=raceStarts.findIndex(s=>Math.hypot(s.x-x,s.z-z)<7);if(n>=0){startRace(n);return}}
exitCar()}
$('actionBtn').onclick=contextAction;
$('marketClose').onclick=()=>{marketOpen=false;$('marketDialog').style.display='none'};
$('buyFuel').onclick=()=>{if(money<30||fuel>40){$('marketMessage').textContent='Pul çatmır və ya çəndə yer azdır.';return}
money-=30;fuel+=10;saveGame();$('marketMessage').textContent='10 L yanacaq alındı.'};
$('buyRepair').onclick=()=>{if(money<120||car.damage<=0){$('marketMessage').textContent='Pul çatmır və ya maşın sağlamdır.';return}
money-=120;car.damage=0;saveGame();$('marketMessage').textContent='Maşın təmir edildi.'};
$('hotelCancel').onclick=()=>{hotelOpen=false;$('hotelDialog').style.display='none'};
$('hotelSleep').onclick=()=>{if(money<60){$('hotelSleep').textContent='Pul çatmır';return}money-=60;worldMinutes=480;hotelOpen=false;$('hotelDialog').style.display='none';$('hotelSleep').textContent='Otaq götür';saveGame();msg('Səhər oldu · −60 ₼')};
function refuel(){let near=pumpDistance(car.x,car.z)<4.5;
if(walk||!near||Math.abs(car.v)>1){msg('Yanacaqdoldurma məntəqəsində dayan');return}
if(fuel>=49.95){msg('Çən doludur');return}
let amount=Math.min(50-fuel,money/3);if(amount<.1){msg('Yanacaq üçün pul çatmır');return}
fuel=Math.min(50,fuel+amount);money=Math.max(0,Math.round((money-amount*3)*100)/100);saveGame();msg('Yanacaq dolduruldu')}
$('refuel').onclick=refuel;
function openMenu(){menuOpen=true;keys={};if(settingsOpen)settings();$('mainMenu').style.display='grid';$('menuCity').value=$('city').value;$('menuCar').value=$('vehicle').value;$('menuMoney').textContent='Balans · '+Math.floor(money)+' ₼';$('resumeGame').hidden=!started}
function closeMenu(){menuOpen=false;$('mainMenu').style.display='none';$('panel').style.display='none';keys={}}
$('roadService').onclick=()=>{let cost=Math.min(100,money);money-=cost;fuel=Math.max(fuel,2);
let s=stations.reduce((a,b)=>Math.hypot(b.x-car.x,b.z-car.z)<Math.hypot(a.x-car.x,a.z-car.z)?b:a);
car={x:s.x-8,z:s.z,a:0,v:0,damage:car.damage};traffic=traffic.filter(t=>!vehicleOverlap(t,car));walk=false;indoors=false;race=null;saveGame();started=true;closeMenu();msg('Yol yardımı gəldi')};
models.forEach((m,i)=>$('menuCar').add(new Option(m,i)));
$('menuBtn').onclick=openMenu;$('resumeGame').onclick=closeMenu;
$('menuCar').onchange=()=>{$('vehicle').value=$('menuCar').value;sync()};
$('menuTune').onclick=toggleTune;
$('startGame').onclick=()=>{let changed=city!==$('menuCity').value;
$('city').value=$('menuCity').value;if(changed)$('city').onchange();
$('vehicle').value=$('menuCar').value;sync();started=true;cam=1;startAudio();closeMenu();
if($('menuMode').value==='race')startRace(+$('menuTrack').value);else{navTrack=-1;gpsTarget=null;if(race){race=null;msg('Sərbəst sürüş')}}};
function hitBuilding(x,z,r){return obstacles.some(o=>Math.abs(x-o.x)<o.w/2+r&&Math.abs(z-o.z)<o.d/2+r)}
function offense(){if(policeCooldown>0||heat)return false;
let patrol=traffic.filter(t=>t.police&&Math.hypot(t.x-car.x,t.z-car.z)<80).sort((a,b)=>Math.hypot(a.x-car.x,a.z-car.z)-Math.hypot(b.x-car.x,b.z-car.z))[0];
if(!patrol)return false;
fines.push({amount:100,paid:false,reason:'Yol qaydasının pozulması'});saveGame();pursuitUnit=patrol;heat=1;offenseTime=0;policeCooldown=60;msg('Polis təqibi');return true}
function wrapAngle(a){return Math.atan2(Math.sin(a),Math.cos(a))}
function signalState(axis){let phase=clock%24,slot=axis?(phase+12)%24:phase;return slot<9?'green':slot<11?'yellow':'red'}
function roadHeight(x,z){let h=0;for(let f of features){
let dx=x-f.x,dz=z-f.z;
if(f.type==='bump'){let along=f.axis?dx:dz,across=f.axis?dz:dx;if(Math.abs(along)<.75&&Math.abs(across)<5.7)h+=.105*(1+Math.cos(along/.75*Math.PI))/2}
else if(f.type==='hole'&&Math.abs(dx)<.52&&Math.abs(dz)<.56)h-=.08*(1-Math.max(Math.abs(dx)/.52,Math.abs(dz)/.56));
else if(f.type==='patch'&&Math.abs(dx)<.9&&Math.abs(dz)<1.1)h+=.018;
}return h}
function suspension(dt,conf){let s=Math.sin(car.a),c=Math.cos(car.a),heights=[];
for(let t of [-1.25,1.25])for(let l of [-.82,.82])heights.push(roadHeight(car.x+t*s+l*c,car.z+t*c-l*s));
let target=heights.reduce((a,b)=>a+b,0)/4;
let stiffness=90+(conf.susp||3)*12;
for(let i=0;i<4;i++){let sub=dt/4;bounceV+=(stiffness*(target-bounce)-12*bounceV)*sub;bounce+=bounceV*sub}
let want=(heights[2]+heights[3]-heights[0]-heights[1])*.24;
tilt+=(want-tilt)*Math.min(1,dt*12);
}
function step(dt){selectorTime=Math.max(0,selectorTime-dt);let k=(...ks)=>ks.some(n=>keys[n]),conf=configs[+$('vehicle').value];
let steering=(k('KeyD','ArrowRight')?1:0)-(k('KeyA','ArrowLeft')?1:0);
steerAngle+=(steering-steerAngle)*Math.min(1,dt*8);
policeCooldown=Math.max(0,policeCooldown-dt);offenseTime+=dt;
if(heat&&offenseTime>45){heat=0;pursuitUnit=null;policeCooldown=Math.max(policeCooldown,60);msg('Təqib dayandı')}
if(walk){let f=(k('KeyW','ArrowUp')?1:0)-(k('KeyS','ArrowDown')?1:0),s=(k('KeyD','ArrowRight')?1:0)-(k('KeyA','ArrowLeft')?1:0);let nx=px+(Math.sin(look)*f+Math.cos(look)*s)*4*dt,nz=pz+(Math.cos(look)*f-Math.sin(look)*s)*4*dt;if(!hitBuilding(nx,nz,.3)){px=nx;pz=nz}}
else{let gas=engineOn&&k('KeyW','ArrowUp'),brake=k('KeyS','ArrowDown');
let model=+$('vehicle').value,maxSpeed=maxSpeeds[model]+conf.engine*3;
throttle=Math.max(0,Math.min(1,throttle+dt*(gas&&!brake&&fuel>0?.20:-1.6)));
let drive=gear==='D'?1:gear==='R'?-1:0,toZero=r=>car.v-=Math.sign(car.v)*Math.min(Math.abs(car.v),dt*r);
if(!drive)toZero(gear==='P'?20:9);
else if(brake)toZero(15);
else if(car.v*drive<0)toZero(12);
else if(gas&&fuel>0)car.v+=drive*dt*(3+conf.engine*.7)*throttle*(1-.5*Math.pow(Math.min(1,Math.abs(car.v)/maxSpeed),2));
else car.v*=Math.pow(.965,dt*60);
car.v=Math.max(-7,Math.min(maxSpeed,car.v));let steer=(k('KeyD','ArrowRight')?1:0)-(k('KeyA','ArrowLeft')?1:0);car.a+=steer*Math.min(Math.abs(car.v)/5,1)*Math.sign(car.v)*dt*1.7;
let nx=car.x+Math.sin(car.a)*car.v*dt,nz=car.z+Math.cos(car.a)*car.v*dt;
let ped=Math.abs(car.v)>.3&&people.find(p=>pedNear({x:nx,z:nz,a:car.a},p));
if(ped){let side=(ped.x-car.x)*Math.cos(car.a)-(ped.z-car.z)*Math.sin(car.a)<0?-1:1;ped.x+=side*Math.cos(car.a)*1.6;ped.z-=side*Math.sin(car.a)*1.6;if(Math.abs(car.v)>3)offense();car.v=0;nx=car.x;nz=car.z;msg('Ehtiyatlı ol: piyada!')}
let candidate={x:nx,z:nz,a:car.a};
let hit=hitBuilding(nx,nz,1)||traffic.some(t=>vehicleOverlap(candidate,t));
if(hit){if(Math.abs(car.v)>2)vehicleCrashSound(Math.abs(car.v));if(Math.abs(car.v)>6)offense();car.damage=Math.min(100,car.damage+Math.abs(car.v)*.7);car.v*=-.24;if(Math.abs(car.v)>1)msg('Toqquşma')}else{
let axis=Math.abs(Math.sin(car.a))>Math.abs(Math.cos(car.a))?1:0;
let old=axis?car.x:car.z,now=axis?nx:nz,dir=Math.sign(now-old);
let line=Math.round((now+dir*7.8)/42)*42-dir*7.8;

let ox=car.x,oz=car.z;car.x=nx;car.z=nz;roadRules(ox,oz);fuel=Math.max(0,fuel-Math.abs(car.v)*dt*.006)}
if(Math.abs(car.v)*3.6>55){slowTime=0;speedTime+=dt;
if(speedTime>8&&!speedFlag&&offense())speedFlag=true
}else{speedTime=0;if(Math.abs(car.v)*3.6<50){slowTime+=dt;if(slowTime>12)speedFlag=false}}
if(indicator&&Math.abs(steerAngle)>.6&&Math.sign(steerAngle)===indicator)indicatorArmed=true;
if(indicatorArmed&&Math.abs(steerAngle)<.12){indicator=0;indicatorArmed=false}
suspension(dt,conf)}
car.x=Math.max(-650,Math.min(650,car.x));car.z=Math.max(-335,Math.min(650,car.z));
for(let t of traffic){if(t!==pursuitUnit||!heat||walk){t.pursuing=false;moveBaku(t,dt);continue}let along=t.axis?t.z:t.x,phase=signalState(t.axis?0:1),near=along-Math.round(along/42)*42;
if(t===pursuitUnit&&heat>0&&!walk){let dx=car.x-t.x,dz=car.z-t.z,dist=Math.hypot(dx,dz);
t.pursuing=true;let target=Math.atan2(dx,dz),turn=wrapAngle(target-t.a);
let a=t.a+Math.max(-dt*1.5,Math.min(dt*1.5,turn)),targetSpeed=dist<7?0:Math.min(32,7+dist*.17);
t.chaseSpeed=Math.max(0,(t.chaseSpeed||0)+Math.max(-dt*6,Math.min(dt*2.5,targetSpeed-(t.chaseSpeed||0))));
let speed=t.chaseSpeed;
let next={x:t.x+Math.sin(a)*speed*dt,z:t.z+Math.cos(a)*speed*dt,a};
if(!hitBuilding(next.x,next.z,1.1)&&!vehicleOverlap(next,car)&&!traffic.some(o=>o!==t&&vehicleOverlap(next,o))){t.x=next.x;t.z=next.z;t.a=a}
if(false){t.stopTime=(t.stopTime||0)+dt;if(t.stopTime>3){heat=0;pursuitUnit=null;policeCooldown=60;saveGame();msg('Cərimə telefonun Cərimələr bölməsindədir')}}else t.stopTime=0;
continue}
if(t.pursuing){t.pursuing=false;t.returning=true;t.stopTime=0}
if(t.returning){
let gx=Math.round(t.x/42)*42,gz=Math.round(t.z/42)*42,axis=Math.abs(t.x-gx)<Math.abs(t.z-gz);
let dir=axis?(Math.cos(t.a)>=0?1:-1):(Math.sin(t.a)>=0?1:-1);
let tx=axis?gx+dir*2.7:t.x+dir*10,tz=axis?t.z+dir*10:gz-dir*2.7;
let target=Math.atan2(tx-t.x,tz-t.z),a=t.a+Math.max(-dt*1.5,Math.min(dt*1.5,wrapAngle(target-t.a)));
let next={x:t.x+Math.sin(a)*dt*5,z:t.z+Math.cos(a)*dt*5,a};
if(!hitBuilding(next.x,next.z,1.1)&&!vehicleOverlap(next,car)&&!traffic.some(o=>o!==t&&vehicleOverlap(next,o))){t.x=next.x;t.z=next.z;t.a=a}
if(Math.hypot(tx-t.x,tz-t.z)<11&&Math.abs(wrapAngle(target-a))<.12){
t.returning=false;t.axis=axis;t.dir=dir;t.k=axis?gx:gz;t.a=axis?(dir>0?0:Math.PI):(dir>0?Math.PI/2:-Math.PI/2)}
continue}
let waiting=phase!=='green'&&((t.dir>0&&near> -11&&near< -7)||(t.dir<0&&near<11&&near>7));
let nx=t.x+Math.sin(t.a)*t.speed*dt,nz=t.z+Math.cos(t.a)*t.speed*dt;
let next={x:nx,z:nz,a:t.a};
if(waiting||people.some(p=>pedNear(next,p))||vehicleOverlap(next,car)||traffic.some(o=>o!==t&&vehicleOverlap(next,o))){continue}
if((t.axis&&(nz>212||nz< -330))||(!t.axis&&Math.abs(nx)>330)){if(t.axis)next.z=nz>212?-329:210;else next.x=-Math.sign(nx)*329;if(vehicleOverlap(next,car)||traffic.some(o=>o!==t&&vehicleOverlap(next,o)))continue}
t.x=next.x;t.z=next.z;}
for(let p of people){if(p.hit>0){p.hit-=dt;let x=walk?px:car.x,z=walk?pz:car.z;let a=Math.atan2(x-p.x,z-p.z);p.x+=Math.sin(a)*dt*2;p.z+=Math.cos(a)*dt*2;if(walk&&Math.hypot(x-p.x,z-p.z)<1&&contact<=0){impact(px,pz);contact=2;msg('NPC sənə zərbə vurdu')}}else{let nx=p.x+Math.sin(p.ang)*dt*.65,nz=p.z+Math.cos(p.ang)*dt*.65;if(hitBuilding(nx,nz,.4)||rand()<dt*.3)p.ang=rand()*6.28;else{p.x=nx;p.z=nz}}}contact-=dt;
if(race&&!indoors){race.time+=dt;if(!walk&&Math.hypot(car.x-route[race.index][0],car.z-route[race.index][1])<5){
race.index++;if(race.index>=route.length){let prize=track?900:500;money+=prize;race=null;saveGame();msg('Yarış bitdi! +'+prize+' ₼')}else msg('Növbəti işarə')}}
if(gpsTarget&&!gpsTarget.job&&!indoors&&Math.hypot((walk?px:car.x)-gpsTarget.x,(walk?pz:car.z)-gpsTarget.z)<8){msg(gpsTarget.name+' məntəqəsinə çatdın');gpsTarget=null}
updateJob();saveTimer+=dt;if(saveTimer>3){saveTimer=0;saveGame()}
}
const weatherOptions={
clear:{rain:0,fog:0,cloud:0},cloud:{rain:0,fog:.12,cloud:1},
rain:{rain:1,fog:.35,cloud:1},fog:{rain:0,fog:1,cloud:.7}
};
let weatherManual='auto',envLight=[1,1,1],envFog=.009,wetness=0,weatherPaint=0;
const drops=Array.from({length:150},()=>({x:Math.random(),y:Math.random(),v:.6+Math.random()*.8}));
function updateWeather(dt){
if(!menuOpen&&!hotelOpen&&!phoneOpen&&!marketOpen){worldMinutes=(worldMinutes+dt*3)%1440;weatherAge+=dt;
if(weatherManual==='auto'&&weatherAge>weatherNext){
let choices=Object.keys(weatherOptions).filter(k=>k!==weatherType);
weatherType=choices[Math.floor(Math.random()*choices.length)];weatherTarget=weatherOptions[weatherType];
weatherAge=0;weatherNext=45+Math.random()*40;
}}
let ease=Math.min(1,dt*.12);
rainAmt+=(weatherTarget.rain-rainAmt)*ease;fogAmt+=(weatherTarget.fog-fogAmt)*ease;cloudAmt+=(weatherTarget.cloud-cloudAmt)*ease;
let sun=Math.cos((worldMinutes-780)/1440*Math.PI*2),day=Math.max(0,Math.min(1,(sun+.12)*1.65));
let bright=.22+.78*day,over=1-cloudAmt*.24;
envLight=[bright*over*(.88+.12*day),bright*over*(.94+.06*day),Math.min(1,(bright+.06*(1-day))*over)];
let mix=(a,b,t)=>a.map((v,i)=>v+(b[i]-v)*t);
envSky=mix([.035,.055,.115],[.65,.79,.87],day);
envSky=mix(envSky,[.48*bright,.55*bright,.62*bright],Math.min(.8,cloudAmt*.7+fogAmt*.2));
envFog=.009+fogAmt*.035+rainAmt*.008;wetness=rainAmt;
weatherPaint-=dt;if(weatherPaint<=0){weatherPaint=.3;
let css=a=>'rgb('+a.map(v=>Math.round(v*255)).join(',')+')';
canvas.style.background='linear-gradient(180deg,'+css(envSky.map(v=>v*.70))+' 0%,'+css(envSky)+' 68%,#657580 100%)';
let hours=Math.floor(worldMinutes/60),mins=Math.floor(worldMinutes%60);
$('worldStatus').textContent=String(hours).padStart(2,'0')+':'+String(mins).padStart(2,'0')+' · '+({clear:'Açıq',cloud:'Buludlu',rain:'Yağışlı',fog:'Dumanlı'})[weatherType];
}
let wipe=wiperMode===1||(wiperMode===0&&rainAmt>.12);
$('wiperView').style.display=!walk&&cam===1&&wipe?'block':'none';$('wiperView').classList.toggle('on',wipe);
$('wiperBtn').textContent='Silən: '+['avtomatik','açıq','bağlı'][wiperMode];
$('wiperBtn').classList.toggle('active',wipe);
let cv=$('weatherView'),ctx=cv.getContext('2d'),w=innerWidth,h=innerHeight;
if(cv.width!==w||cv.height!==h){cv.width=w;cv.height=h}
ctx.clearRect(0,0,w,h);
if(rainAmt>.015){ctx.strokeStyle='rgba(192,220,237,'+(.12+rainAmt*.24)+')';ctx.lineWidth=1;ctx.beginPath();
let count=Math.floor(drops.length*rainAmt);
for(let i=0;i<count;i++){let p=drops[i];p.y+=dt*p.v*.8;p.x-=dt*.15*p.v;if(p.y>1){p.y=0;p.x=Math.random()}if(p.x<0)p.x=1;
let x=p.x*w,y=p.y*h;
if(wipe&&cam===1&&!walk&&y>h*.32&&Math.sin(clock*4.2)>0&&Math.abs(x-w*.5)<w*.32)continue;
ctx.moveTo(x,y);ctx.lineTo(x-7*p.v,y+21*p.v)}
ctx.stroke();}
}
let selectorTime=0;
function flashHighBeams(){if(!walk&&!menuOpen&&!phoneOpen&&!indoors)selectorTime=.8}
function highBeamActive(){return selectorTime>.55||(selectorTime>.15&&selectorTime<.36)}
$('flashBtn').onclick=flashHighBeams;
function toggleEngine(){
if(walk||menuOpen||phoneOpen||indoors)return;
if(engineOn&&Math.abs(car.v)>2){msg('Əvvəl maşını saxla');return}
if(!engineOn&&fuel<=0){msg('Yanacaq yoxdur');return}
engineOn=!engineOn;if(!engineOn)throttle=0;
$('engineBtn').textContent=engineOn?'🔑 Söndür':'🔑 Xodla';
$('engineBtn').classList.toggle('active',engineOn);
if(soundOn){startAudio();if(audioCtx){let t=audioCtx.currentTime,o=audioCtx.createOscillator(),g=audioCtx.createGain(),f=audioCtx.createBiquadFilter();
o.type='sawtooth';f.type='lowpass';f.frequency.value=240;
o.frequency.setValueAtTime(40,t);o.frequency.linearRampToValueAtTime(engineOn?110:22,t+.5);if(engineOn)o.frequency.exponentialRampToValueAtTime(55,t+.9);
g.gain.setValueAtTime(.001,t);g.gain.linearRampToValueAtTime(.06,t+.05);g.gain.exponentialRampToValueAtTime(.001,t+.95);
o.connect(f);f.connect(g);g.connect(audioCtx.destination);o.start(t);o.stop(t+1);o.onended=()=>{o.disconnect();f.disconnect();g.disconnect()};
}}
msg(engineOn?'Mühərrik işə düşdü':'Mühərrik söndü');
}
$('engineBtn').onclick=toggleEngine;
function cycleWipers(){wiperMode=(wiperMode+1)%3}
$('wiperBtn').onclick=cycleWipers;
function projectLabels(eye,dir,right,up,aspect){
for(let id of ['cityGateLabel','hotelLabel','marketLabel','marketExitLabel','marketDeskLabel','raceLabel0','raceLabel1','fuelWorldLabel','hotelExitLabel','bedLabel'])$(id).style.display='none';
let nearest=stations.reduce((best,s)=>!best||Math.hypot(s.x-eye[0],s.z-eye[2])<Math.hypot(best.x-eye[0],best.z-eye[2])?s:best,null);
let labels=indoors==='market'?[['marketExitLabel',1100,2.4,989],['marketDeskLabel',1104,1.8,1006]]:indoors?[['hotelExitLabel',1000,2.4,987.5],['bedLabel',1004,1.6,1008]]:[['cityGateLabel',0,60,160],['hotelLabel',hotel.x,4.8,hotel.z],['marketLabel',market.x,4.2,market.z],...raceStarts.map((s,i)=>['raceLabel'+i,s.x,3.8,s.z]),...(nearest?[['fuelWorldLabel',nearest.x,5.2,nearest.z]]:[])];
for(let [id,x,y,z] of labels){
let d=[x-eye[0],y-eye[1],z-eye[2]],dot=(a,b)=>a[0]*b[0]+a[1]*b[1]+a[2]*b[2],depth=dot(d,dir),el=$(id);
let nx=dot(d,right)*1.38/aspect/depth,ny=dot(d,up)*1.38/depth;
let show=!menuOpen&&depth>1&&depth<95&&Math.abs(nx)<.98&&Math.abs(ny)<.9;
el.style.display=show?'block':'none';if(show){el.style.left=(nx*.5+.5)*100+'%';el.style.top=(.5-ny*.5)*100+'%'}
}}

</script>
<script>
let mapTimer=0;
function drawMap(dt){mapTimer-=dt;if(mapTimer>0)return;mapTimer=.12;
let el=$('mapView'),ctx=el.getContext('2d');el.classList.toggle('big',mapBig);
ctx.setTransform(2,0,0,2,0,0);
let N=240,range=mapBig?660:80,scale=N/(range*2),cx=mapBig?0:walk?px:car.x,cz=mapBig?170:walk?pz:car.z;
drawStreets(ctx,N,scale,cx,cz);
let X=x=>N/2+(x-cx)*scale,Y=z=>N/2-(z-cz)*scale;
for(let s of stations){ctx.fillStyle='#54dbad';ctx.fillRect(X(s.x)-2.5,Y(s.z)-2.5,5,5)}
ctx.fillStyle='#d7a8ff';ctx.fillRect(X(hotel.x)-3,Y(hotel.z)-3,6,6);
ctx.fillStyle='#5ed4bd';ctx.fillRect(X(market.x)-3,Y(market.z)-3,6,6);
for(let [i,s] of raceStarts.entries()){ctx.fillStyle=i===navTrack?'#fff1a0':'#f8b74d';ctx.beginPath();ctx.arc(X(s.x),Y(s.z),3.5,0,Math.PI*2);ctx.fill()}
if((navTrack>=0||gpsTarget)&&!race){let s=gpsTarget||raceStarts[navTrack],p=walk?{x:px,z:pz}:car;

ctx.strokeStyle='#f4c65a';ctx.lineWidth=1.7;ctx.beginPath();ctx.moveTo(X(p.x),Y(p.z));
ctx.lineTo(X(s.x),Y(s.z));ctx.stroke()}
for(let t of traffic){ctx.fillStyle=t.police?'#69a9ff':'#a4b1bb';ctx.fillRect(X(t.x)-1.8,Y(t.z)-1.8,3.6,3.6)}
if(race){let [x,z]=route[race.index];ctx.fillStyle='#ffce55';ctx.beginPath();ctx.arc(X(x),Y(z),4,0,Math.PI*2);ctx.fill()}
ctx.save();ctx.translate(X(walk?px:car.x),Y(walk?pz:car.z));ctx.rotate(walk?look:car.a);ctx.fillStyle='#fff0a1';ctx.beginPath();ctx.moveTo(0,-8);ctx.lineTo(5,6);ctx.lineTo(0,3);ctx.lineTo(-5,6);ctx.closePath();ctx.fill();ctx.restore();
ctx.fillStyle='#14212b';ctx.font='11px system-ui';ctx.fillText(mapBig?'Şəhər xəritəsi · M':'Xəritə · M',8,15);
if(mapBig){ctx.font='8px system-ui';ctx.fillStyle='#14212b';ctx.fillText('● Yarış   ■ Hotel   ■ Yanacaq',8,232)}
}

</script>
<script>
let dynamic=null;
let interiorArt=null,wheelArt=null;
function makeInteriorArt(){
let surface=(w,h)=>{let c=document.createElement('canvas');c.width=w;c.height=h;return c};
let base=surface(1600,1000),wheelLayer=surface(720,720),grain=surface(96,96);
let g=grain.getContext('2d'),im=g.createImageData(96,96),seed=53;
for(let i=0;i<im.data.length;i+=4){seed=(seed*1664525+1013904223)>>>0;let v=seed>>>24;im.data[i]=im.data[i+1]=im.data[i+2]=v;im.data[i+3]=30}g.putImageData(im,0,0);
function linear(ctx,x,y,X,Y,stops){let v=ctx.createLinearGradient(x,y,X,Y);for(let [p,c] of stops)v.addColorStop(p,c);return v}
function radial(ctx,x,y,r,stops){let v=ctx.createRadialGradient(x,y,0,x,y,r);for(let [p,c] of stops)v.addColorStop(p,c);return v}
function shape(ctx,fn,fill,stroke=null,width=1){ctx.beginPath();fn(ctx);if(fill){ctx.fillStyle=fill;ctx.fill()}if(stroke){ctx.strokeStyle=stroke;ctx.lineWidth=width;ctx.stroke()}}
function poly(ctx,pts,fill,stroke=null,width=1){shape(ctx,p=>{p.moveTo(...pts[0]);for(let q of pts.slice(1))p.lineTo(...q);p.closePath()},fill,stroke,width)}
function ellipse(ctx,x,y,rx,ry,fill,stroke=null,width=1){shape(ctx,p=>p.ellipse(x,y,rx,ry,0,0,Math.PI*2),fill,stroke,width)}
function texture(ctx,fn){ctx.save();ctx.beginPath();fn(ctx);ctx.clip();ctx.globalAlpha=.38;ctx.fillStyle=ctx.createPattern(grain,'repeat');ctx.fillRect(0,0,1600,1000);ctx.restore()}
let b=base.getContext('2d');
// A-pillar, door sill and windshield seal
let pillar=p=>{p.moveTo(-25,65);p.bezierCurveTo(65,165,205,435,345,687);p.lineTo(279,744);p.bezierCurveTo(157,480,50,307,-35,215);p.closePath()};
shape(b,pillar,linear(b,0,250,315,620,[[0,'#171c21'],[.23,'#444a50'],[.42,'#252a30'],[.8,'#171a20'],[1,'#4d5259']]));
texture(b,pillar);
shape(b,p=>{p.moveTo(0,120);p.bezierCurveTo(98,252,202,484,299,683)},null,'#12171d',8);
shape(b,p=>{p.moveTo(0,625);p.lineTo(260,681);p.lineTo(420,1000);p.lineTo(0,1000);p.closePath()},linear(b,0,640,310,940,[[0,'#25282d'],[.3,'#51535a'],[.55,'#30343b'],[1,'#151a20']]));
shape(b,p=>{p.moveTo(0,700);p.quadraticCurveTo(133,716,254,780)},null,'#777c80',3);
// Curved dash pad and lower fascia
let dash=p=>{p.moveTo(-10,700);p.bezierCurveTo(180,666,330,678,466,654);p.bezierCurveTo(710,618,900,640,1080,658);p.bezierCurveTo(1270,670,1430,650,1610,687);p.lineTo(1610,1010);p.lineTo(-10,1010);p.closePath()};
shape(b,dash,linear(b,0,640,0,1000,[[0,'#64676b'],[.10,'#44484c'],[.28,'#303339'],[.55,'#24272e'],[1,'#14181f']]));
texture(b,dash);
shape(b,p=>{p.moveTo(260,696);p.bezierCurveTo(600,641,800,638,1090,676);p.bezierCurveTo(1330,699,1450,664,1600,704)},null,'#181c22',10);
shape(b,p=>{p.moveTo(270,705);p.bezierCurveTo(610,651,820,649,1090,684);p.bezierCurveTo(1320,710,1460,674,1600,713)},null,'#73777a',2);
b.save();b.setLineDash([3,6]);shape(b,p=>{p.moveTo(325,722);p.bezierCurveTo(630,665,855,671,1080,704);p.bezierCurveTo(1300,726,1450,694,1600,731)},null,'#858585',1.5);b.restore();
// Instrument binnacle, without a speedometer
shape(b,p=>{p.moveTo(465,846);p.bezierCurveTo(479,709,574,682,756,685);p.bezierCurveTo(926,687,1005,741,1024,855);p.closePath()},linear(b,0,682,0,856,[[0,'#5c6167'],[.13,'#252a31'],[.37,'#151b22'],[1,'#0b1118']]),'#22262c',5);
shape(b,p=>{p.moveTo(511,825);p.bezierCurveTo(545,735,631,711,761,714);p.bezierCurveTo(890,718,969,754,986,828)},null,'#53616b',2);
for(let j=0;j<39;j++){let u=Math.PI*1.12+j/38*Math.PI*.76,x=751+229*Math.cos(u),y=843+123*Math.sin(u);
let X=751+(j%4===0?211:220)*Math.cos(u),Y=843+(j%4===0?111:117)*Math.sin(u);
shape(b,p=>{p.moveTo(x,y);p.lineTo(X,Y)},null,j>32?'#d5664e':'#afbcc1',j%4===0?3:1.5)}
for(let j=0;j<5;j++)poly(b,[[527+j*12,804],[535+j*12,804],[535+j*12,810],[527+j*12,810]],j<3?'#65bfa5':'#37444c');
function vent(x,y,r){
ellipse(b,x,y,r+6,r+6,linear(b,x-r,y-r,x+r,y+r,[[0,'#a3a9ad'],[.22,'#424950'],[.48,'#161b20'],[.8,'#777f85'],[1,'#242a30']]),'#1d2228',3);
ellipse(b,x,y,r,r,radial(b,x-r*.25,y-r*.3,r*1.7,[[0,'#46505a'],[.42,'#1c242c'],[1,'#0a1016']]),'#959da2',2);
for(let j=0;j<10;j++){let a=j*Math.PI/5;
shape(b,p=>{p.moveTo(x+Math.cos(a)*r*.20,y+Math.sin(a)*r*.20);p.quadraticCurveTo(x+Math.cos(a+.2)*r*.7,y+Math.sin(a+.2)*r*.7,x+Math.cos(a+.10)*r*.91,y+Math.sin(a+.10)*r*.91);p.lineTo(x+Math.cos(a+.29)*r*.91,y+Math.sin(a+.29)*r*.91);p.lineTo(x+Math.cos(a+.24)*r*.2,y+Math.sin(a+.24)*r*.2);p.closePath()},linear(b,x-r,y-r,x+r,y+r,[[0,'#89939b'],[.4,'#303942'],[.7,'#626e76'],[1,'#1a222a']]))}
ellipse(b,x,y,r*.23,r*.23,'#252d35','#8b969e',2);
}
vent(390,839,48);vent(1085,793,42);vent(1573,789,42);
// Passenger-side console, inset navigation display and climate controls
shape(b,p=>{p.moveTo(1140,721);p.quadraticCurveTo(1320,705,1503,733);p.lineTo(1533,1000);p.lineTo(1110,1000);p.closePath()},linear(b,1100,720,1520,980,[[0,'#4a5159'],[.16,'#262c34'],[.7,'#151b23'],[1,'#39424b']]),'#171c22',5);
shape(b,p=>{p.roundRect(1152,746,342,181,17)},'#10161d','#76838c',4);
shape(b,p=>{p.roundRect(1163,758,320,155,10)},linear(b,1163,758,1483,913,[[0,'#233a46'],[1,'#11252d']]));
b.save();b.beginPath();b.roundRect(1163,758,320,155,10);b.clip();
poly(b,[[1163,890],[1220,856],[1260,862],[1310,820],[1350,826],[1390,758],[1163,758]],'#304a43');
for(let j=0;j<10;j++)shape(b,p=>{p.moveTo(1160+j*39,758);p.lineTo(1190+j*39,913)},null,'#405561',2);
for(let j=0;j<6;j++)shape(b,p=>{p.moveTo(1163,767+j*29);p.lineTo(1483,754+j*29)},null,'#3e525c',2);
shape(b,p=>{p.moveTo(1322,910);p.bezierCurveTo(1290,862,1374,854,1350,818);p.quadraticCurveTo(1328,787,1380,758)},null,'#e88855',5);
poly(b,[[1321,862],[1331,879],[1312,876]],'#e8f1ef');b.restore();
for(let j=0;j<5;j++){let x=1183+j*69;ellipse(b,x,957,21,21,radial(b,x-7,949,36,[[0,'#717b83'],[.5,'#303840'],[1,'#111820']]),'#74808a',2);shape(b,p=>{p.moveTo(x,941);p.lineTo(x,947)},null,j===2?'#df6452':'#b8c3c8',2)}
// Speaker grille at the foot of the pillar
ellipse(b,228,692,37,26,'#292f35','#6b7379',3);
b.save();b.beginPath();b.ellipse(228,692,31,21,0,0,Math.PI*2);b.clip();
for(let j=0;j<10;j++)for(let k=0;k<14;k++)ellipse(b,196+k*5+(j%2)*2,670+j*5,1.1,1.1,'#151a20');b.restore();
// Steering wheel is drawn separately so it can turn.
let w=wheelLayer.getContext('2d');w.translate(360,360);
let leather=linear(w,-260,-250,240,260,[[0,'#75777a'],[.17,'#42464b'],[.39,'#272b31'],[.66,'#3c4045'],[1,'#171b21']]);
function wheelPath(p){p.moveTo(-238,20);p.bezierCurveTo(-245,-155,-154,-242,0,-244);p.bezierCurveTo(156,-242,245,-154,238,20);p.bezierCurveTo(233,175,155,243,0,245);p.bezierCurveTo(-155,243,-233,175,-238,20);p.closePath()}
w.lineJoin='round';shape(w,wheelPath,null,'#171c21',57);shape(w,wheelPath,null,leather,48);
w.save();w.globalAlpha=.14;shape(w,wheelPath,null,w.createPattern(grain,'repeat'),42);w.restore();
w.save();w.setLineDash([3,5]);shape(w,p=>p.ellipse(0,0,216,222,0,0,Math.PI*2),null,'#828386',1.5);w.restore();
for(let s of [-1,1]){
poly(w,[[s*25,0],[s*173,-30],[s*225,-8],[s*204,42],[s*89,65]],linear(w,0,-40,0,80,[[0,'#a1a7aa'],[.22,'#60696f'],[.56,'#323a42'],[1,'#858d92']]),'#292f35',4);
poly(w,[[s*110,3],[s*181,-11],[s*192,18],[s*124,35]],'#22282e','#68727a',2);
for(let j=0;j<3;j++){let x=s*(127+j*20);shape(w,p=>{p.moveTo(x-4,9);p.lineTo(x+4,9)},null,'#adb7bd',2)}
}
poly(w,[[-50,60],[-28,196],[28,196],[50,60]],linear(w,-48,0,48,0,[[0,'#90999f'],[.35,'#353e46'],[.7,'#4e5860'],[1,'#a1a8ab']]),'#292f35',3);
shape(w,p=>{p.moveTo(-93,8);p.quadraticCurveTo(-76,-47,0,-53);p.quadraticCurveTo(76,-47,93,8);p.lineTo(72,80);p.quadraticCurveTo(0,115,-72,80);p.closePath()},linear(w,0,-55,0,103,[[0,'#575b60'],[.24,'#3b3e43'],[.75,'#292d33'],[1,'#171d24']]),'#20252b',4);
poly(w,[[-15,22],[15,22],[0,43]],'#919a9d','#21282e',2);
poly(w,[[-9,25],[9,25],[0,37]],'#ad6a42');
// Gloved hands wrap around the rim
for(let s of [-1,1]){
w.save();w.scale(s,1);
shape(w,p=>{p.moveTo(173,-48);p.bezierCurveTo(195,-79,234,-83,256,-45);p.bezierCurveTo(276,-4,278,39,302,91);p.lineTo(339,183);p.lineTo(255,212);p.bezierCurveTo(220,147,193,109,180,69);p.bezierCurveTo(163,30,158,-13,173,-48);p.closePath()},linear(w,160,-65,310,155,[[0,'#74797d'],[.18,'#4e555b'],[.46,'#353c43'],[.78,'#242b33'],[1,'#485159']]),'#20262d',3);
for(let j=0;j<4;j++){let y=-45+j*23;
shape(w,p=>{p.moveTo(176,y);p.bezierCurveTo(184,y-13,200,y-16,219,y-7);p.quadraticCurveTo(232,y+3,219,y+12);p.lineTo(187,y+15);p.quadraticCurveTo(173,y+12,176,y);p.closePath()},linear(w,0,y-14,0,y+16,[[0,'#666e74'],[.35,'#4b535b'],[1,'#30373e']]),'#2d343b',2);
}
shape(w,p=>{p.moveTo(185,54);p.quadraticCurveTo(157,26,163,-8);p.quadraticCurveTo(170,-22,181,-9);p.lineTo(198,20);p.quadraticCurveTo(206,43,185,54);p.closePath()},linear(w,160,0,202,52,[[0,'#687177'],[1,'#30373f']]),'#30363d',2);
w.restore();
}
return {base,wheelLayer};
}
function drawInteriorView(){
let el=$('interiorView'),visible=!walk&&cam===1;
el.style.display=visible?'block':'none';if(!visible)return;
if(!interiorArt)interiorArt=makeInteriorArt();
let dpr=Math.min(devicePixelRatio||1,1.5),w=Math.round(innerWidth*dpr),h=Math.round(innerHeight*dpr);
if(el.width!==w||el.height!==h){el.width=w;el.height=h}
let ctx=el.getContext('2d');ctx.setTransform(w/1600,0,0,h/1000,0,0);ctx.clearRect(0,0,1600,1000);
ctx.drawImage(interiorArt.base,0,0);drawCarNavigation(ctx);ctx.save();ctx.translate(770,893+Math.max(-3,Math.min(3,bounce*35)));
ctx.rotate(steerAngle*2.7);ctx.drawImage(interiorArt.wheelLayer,-360,-360);ctx.restore();
}

const callContacts=[
{name:'Otel resepsiyonu',lines:['Yeni şəhər hotelinə xoş gəlmisən.','Hotel şəhərin mərkəzindədir. Çarpayıya yaxınlaşıb E ilə gecələyə bilərsən.']},
{name:'Yarış təşkilatçısı',lines:['İki yarış yolumuz var.','Yarışlar bölməsindən birini seç və başlanğıca sür.']},
{name:'Yanacaq xidməti',lines:['Yanacaq məntəqələri xəritədə yaşıl göstərilir.','Nasosun yanında dayanıb E və ya U bas.']}
];
const tokiPosts=[
{caption:'@cityride · Şəhər gəzintisi #MarinaCity',sky:['#86b6d4','#e1d8c3'],road:'#41484e',build:'#a4b2bc'},
{caption:'@parkway · Park yolu #Gəzinti',sky:['#83bfd0','#dfdfbd'],road:'#4c5556',build:'#718b65'},
{caption:'@nightshift · Gecə sürüşü #Gecə',sky:['#17263f','#695876'],road:'#303744',build:'#47536a'},
{caption:'@garage · Avtomobil klubu #Maşınlar',sky:['#a7bcd0','#d5c4aa'],road:'#4a4c50',build:'#988b80'}
];
let phoneCall=0,callLine=0,tokiIndex=0,tokiLikes=new Set(),tokiComments={};
try{let v=JSON.parse(localStorage.getItem('tokiSocial')||'{}');tokiComments=v.comments||{};tokiLikes=new Set(v.likes||[])}catch(e){}
function saveSocial(){try{localStorage.setItem('tokiSocial',JSON.stringify({comments:tokiComments,likes:[...tokiLikes]}))}catch(e){}}
function phoneTone(){if(!soundOn)return;startAudio();if(!audioCtx)return;
let o=audioCtx.createOscillator(),g=audioCtx.createGain(),t=audioCtx.currentTime;
o.frequency.value=620;g.gain.setValueAtTime(.035,t);g.gain.exponentialRampToValueAtTime(.001,t+.16);o.connect(g);g.connect(audioCtx.destination);o.start(t);o.stop(t+.17)}
function drawToki(ms){
let el=$('tokiCanvas');if(!el)return;let c=el.getContext('2d'),p=tokiPosts[tokiIndex],t=ms*.00022;
let sky=c.createLinearGradient(0,0,0,215);sky.addColorStop(0,p.sky[0]);sky.addColorStop(1,p.sky[1]);c.fillStyle=sky;c.fillRect(0,0,300,390);
function polygon(points,col){c.beginPath();c.moveTo(...points[0]);for(let q of points.slice(1))c.lineTo(...q);c.closePath();c.fillStyle=col;c.fill()}
for(let j=0;j<13;j++){let x=j*26-12,h=22+((j*37+tokiIndex*17)%61);c.fillStyle=p.build;c.fillRect(x,204-h,22,h);
c.fillStyle=tokiIndex===2?'#eac779':'#607985';for(let y=209-h;y<195;y+=9)for(let q=0;q<3;q++)c.fillRect(x+3+q*6,y,3,4)}
polygon([[130,199],[170,199],[300,390],[0,390]],p.road);
polygon([[128,199],[132,199],[12,390],[0,390]],'#a7a396');polygon([[168,199],[172,199],[300,390],[288,390]],'#a7a396');
for(let j=0;j<12;j++){let u=(j/12+t)%1,y=199+u*u*191,w=1+u*4;polygon([[149-w/2,y],[149+w/2,y],[151+w/2,y+2+u*14],[149-w/2,y+2+u*14]],'#e4d7ab')}
if(tokiIndex===1){for(let side of [-1,1])for(let j=0;j<8;j++){let u=(j/8+t)%1,y=202+u*u*180,x=150+side*(22+u*145);c.fillStyle='#49643e';c.beginPath();c.arc(x,y-8,3+u*13,0,Math.PI*2);c.fill()}}
let paint=['#c75043','#3979ba','#a8b6c1','#dfad41'][tokiIndex];
polygon([[105,326],[114,298],[182,298],[196,326],[193,352],[108,352]],paint);
polygon([[120,300],[131,285],[170,285],[182,300]],'#263f50');
c.fillStyle='#202831';c.fillRect(106,342,89,10);c.fillStyle='#e35b47';c.fillRect(110,332,22,5);c.fillRect(168,332,22,5);
c.fillStyle='#ffffffbb';c.font='bold 13px system-ui';c.fillText('Tokitok',12,22);
}
function drawCarNavigation(c){
c.save();c.beginPath();c.roundRect(1164,759,318,153,9);c.clip();
c.fillStyle='#1c3038';c.fillRect(1164,759,318,153);
c.save();c.translate(1323,833);c.rotate(-car.a);c.scale(1.05,1.05);c.translate(-car.x,car.z);
for(let i=-8;i<8;i++)for(let j=-8;j<8;j++){let x=i*42+21,z=j*42+21;
c.fillStyle=parkLot(i,j)?'#42684f':stationLot(i,j)?'#477e74':'#344a51';c.fillRect(x-14,-z-14,28,28)}
c.fillStyle='#586972';for(let i=-8;i<=8;i++){let k=i*42;c.fillRect(k-6,-350,12,700);c.fillRect(-350,-k-6,700,12)}
c.fillStyle='#39758d';c.fillRect(-350,-350,700,133);
c.strokeStyle='#859197';c.lineWidth=.5;c.setLineDash([2,3]);c.beginPath();
for(let i=-8;i<=8;i++){let k=i*42;c.moveTo(k,-350);c.lineTo(k,350);c.moveTo(-350,k);c.lineTo(350,k)}c.stroke();c.setLineDash([]);
let target=race?route[race.index]:gpsTarget?[gpsTarget.x,gpsTarget.z]:navTrack>=0?[raceStarts[navTrack].x,raceStarts[navTrack].z]:null;
if(target){let [x,z]=target,gx=Math.round(car.x/42)*42,gz=Math.round(z/42)*42;
c.strokeStyle='#ef9d58';c.lineWidth=2.7;c.beginPath();c.moveTo(car.x,-car.z);c.lineTo(gx,-car.z);c.lineTo(gx,-gz);c.lineTo(x,-gz);c.lineTo(x,-z);c.stroke()}
c.restore();
c.fillStyle='#eef8ff';c.beginPath();c.moveTo(1323,820);c.lineTo(1330,841);c.lineTo(1323,837);c.lineTo(1316,841);c.closePath();c.fill();
c.fillStyle='#15262cdd';c.fillRect(1164,889,318,23);c.fillStyle='#c9e2e8';c.font='14px system-ui';
c.fillText(race?'Yarış · növbəti nöqtə':gpsTarget?gpsTarget.name:navTrack>=0?'Yarış '+(navTrack+1):'Yeni şəhər',1174,905);c.restore();
}
function openPhone(){if(!started||menuOpen||hotelOpen||marketOpen)return;phoneOpen=true;phonePage='home';keys={};$('phoneOverlay').style.display='block';renderPhone()}
function closePhone(){phoneOpen=false;keys={};$('phoneOverlay').style.display='none'}
function renderPhone(){
let hours=Math.floor(worldMinutes/60),mins=Math.floor(worldMinutes%60);
$('phoneTime').textContent=String(hours).padStart(2,'0')+':'+String(mins).padStart(2,'0');
let screen=$('phoneScreen');
if(phonePage==='home')screen.innerHTML='<h2>Telefon</h2><p>Driving Empire · Yeni şəhər</p>'+
'<div class="appGrid"><button data-app="calls"><b>☎</b>Zənglər</button><button data-app="toki"><b>♪</b>Tokitok</button>'+
'<button data-app="map"><b>🗺</b>Xəritə</button>'+
'<button data-app="fines"><b>🧾</b>Cərimələr</button><button data-app="wallet"><b>₼</b>Balans</button><button data-app="tools"><b>⚙</b>Ayarlar</button></div>';
if(phonePage==='calls')screen.innerHTML='<h2>Zənglər</h2><p>Oyun kontaktları</p><div class="phoneList">'+callContacts.map((c,i)=>'<button data-call="'+i+'">☎ '+c.name+'</button>').join('')+'</div>';
if(phonePage==='callActive'){let c=callContacts[phoneCall];screen.innerHTML='<h2>'+c.name+'</h2><p>● Zəng açıqdır</p><p>'+c.lines[callLine]+'</p><div class="phoneList"><button data-phone="reply">Məlumat al</button><button data-phone="hang">Zəngi bitir</button></div>'}
if(phonePage==='toki'){screen.innerHTML='<h2>Tokitok</h2><div class="tokiVideo"><canvas id="tokiCanvas" width="300" height="390"></canvas><div class="tokiActions"><button data-phone="like">♥</button><button data-phone="comments">💬</button></div></div><p>'+tokiPosts[tokiIndex].caption+'</p><div class="phoneList"><button data-phone="like">'+(tokiLikes.has(tokiIndex)?'♥ Bəyənildi':'♡ Bəyən')+'</button><button data-phone="next">Növbəti video ↓</button></div>';drawToki(0);
let canvas=$('tokiCanvas'),startY=0;canvas.ontouchstart=e=>startY=e.touches[0].clientY;canvas.ontouchend=e=>{let d=startY-e.changedTouches[0].clientY;if(Math.abs(d)>30){tokiIndex=(tokiIndex+(d>0?1:tokiPosts.length-1))%tokiPosts.length;renderPhone()}}}
if(phonePage==='comments'){
screen.innerHTML='<h2>Şərhlər</h2><div id="commentList"></div><form id="commentForm"><input id="commentText" maxlength="200" placeholder="Şərh yaz" required><button>Göndər</button></form><button id="backToki">Videoya qayıt</button>';
let list=$('commentList');for(let text of (tokiComments[tokiIndex]||[])){let line=document.createElement('p');line.textContent=text;list.appendChild(line)}
$('commentForm').onsubmit=e=>{e.preventDefault();let text=$('commentText').value.trim();if(!text)return;(tokiComments[tokiIndex]??=[]).push(text);saveSocial();renderPhone()};
$('backToki').onclick=()=>{phonePage='toki';renderPhone()};
}
if(phonePage==='races')screen.innerHTML='<h2>Yarışlar</h2><p>Yarış seç, xəritədə istiqaməti izlə. Başlanğıcda dayanıb E bas.</p>'+
'<div class="phoneList">'+raceStarts.map((s,i)=>'<button data-track="'+i+'">Yarış '+(i+1)+' · '+(i?900:500)+' ₼<small>'+Math.round(Math.hypot(s.x-car.x,s.z-car.z))+' m</small></button>').join('')+'</div>';
if(phonePage==='fines'){
screen.innerHTML='<h2>Cərimələr</h2><p>Ödənilməmiş cərimələri özün ödəyə bilərsən.</p><div class="phoneList"></div>';
let list=screen.querySelector('.phoneList');
if(!fines.length)list.textContent='Cərimə yoxdur.';
fines.forEach((f,i)=>{let b=document.createElement('button');b.textContent=f.reason+' · '+f.amount+' ₼ · '+(f.paid?'Ödənilib':'Ödə');b.disabled=!!f.paid;b.onclick=()=>{if(money<f.amount){msg('Balans kifayət etmir');return}if(!f.paid){money-=f.amount;f.paid=true;saveGame();renderPhone();msg('Cərimə ödənildi')}};list.appendChild(b)});
}
if(phonePage==='wallet')screen.innerHTML='<h2>Balans</h2><p style="font-size:30px;color:#82dbbd">'+Math.floor(money)+' ₼</p><p>Yanacaq · '+fuel.toFixed(1)+' / 50 L</p><p>Zədə · '+Math.round(car.damage)+'%</p>';
if(phonePage==='tools')screen.innerHTML='<h2>Ayarlar</h2><div class="phoneList"><button data-tool="sound">Səs · '+(soundOn?'açıq':'bağlı')+'</button>'+
'<button data-tool="time">Gündüz / gecə</button><button data-tool="wipe">Şüşəsilən</button></div>';
if(phonePage==='map'){screen.innerHTML='<h2>Xəritə</h2><canvas id="phoneMapCanvas" width="300" height="300"></canvas><p>🟢 Yanacaq · 🟣 Hotel · ◆ Market</p><div class="phoneList"><button data-phone="hotelNav">Hotelə yol</button><button data-phone="fuelNav">Yaxın yanacağa yol</button><button data-phone="marketNav">Marketə yol</button></div>';drawPhoneMap()}
}
function drawPhoneMap(){
let c=$('phoneMapCanvas').getContext('2d'),s=300/690,X=x=>150+x*s,Y=z=>150-z*s;
c.fillStyle='#263d47';c.fillRect(0,0,300,300);c.fillStyle='#647982';
for(let i=-8;i<=8;i++){let t=i*42;c.fillRect(X(t-6),0,12*s,300);c.fillRect(0,Y(t+6),300,12*s)}
c.fillStyle='#39758d';c.fillRect(0,0,300,Math.max(0,Y(217)));
for(let i=-8;i<8;i++)for(let j=-8;j<8;j++)if(parkLot(i,j)){c.fillStyle='#507a57';c.fillRect(X(i*42+6.5),Y(j*42+35.5),29*s,29*s)}
c.fillStyle='#85928f';for(let o of obstacles)if(Math.abs(o.x)<350&&Math.abs(o.z)<350)c.fillRect(X(o.x-o.w/2),Y(o.z+o.d/2),o.w*s,o.d*s);
function dot(x,z,col,r){c.fillStyle=col;c.beginPath();c.arc(X(x),Y(z),r,0,Math.PI*2);c.fill()}
for(let p of stations)dot(p.x,p.z,'#52d9ab',2);
dot(hotel.x,hotel.z,'#d19bff',3);for(let p of raceStarts)dot(p.x,p.z,'#ffc44d',4);
dot(market.x,market.z,'#5ed4bd',3);
dot(indoors?hotel.x:walk?px:car.x,indoors?hotel.z:walk?pz:car.z,'#fff2a5',4);
}
$('phoneScreen').onclick=e=>{let b=e.target.closest('button');if(!b)return;
if(b.dataset.call!==undefined){phoneCall=+b.dataset.call;callLine=0;phonePage='callActive';phoneTone();renderPhone();return}
if(b.dataset.phone){let a=b.dataset.phone;
if(a==='hotelNav'||a==='fuelNav'||a==='marketNav'){let p=a==='hotelNav'?hotel:a==='marketNav'?market:stations.reduce((v,s)=>Math.hypot(s.x-car.x,s.z-car.z)<Math.hypot(v.x-car.x,v.z-car.z)?s:v,stations[0]);
gpsTarget={x:p.x,z:p.z,name:a==='hotelNav'?'Hotel':a==='marketNav'?'Market':'Yanacaq'};navTrack=-1;closePhone();msg(gpsTarget.name+' üçün yol seçildi');return}
if(a==='comments'){phonePage='comments';renderPhone();return}
if(a==='reply')callLine=(callLine+1)%callContacts[phoneCall].lines.length;
if(a==='hang'){phonePage='calls';phoneTone()}
if(a==='like'){if(tokiLikes.has(tokiIndex))tokiLikes.delete(tokiIndex);else tokiLikes.add(tokiIndex);saveSocial()}
if(a==='next')tokiIndex=(tokiIndex+1)%tokiPosts.length;
renderPhone();return}
if(b.dataset.app){phonePage=b.dataset.app;renderPhone();return}
if(b.dataset.track!==undefined){gpsTarget=null;navTrack=+b.dataset.track;closePhone();msg('Yarış '+(navTrack+1)+' xəritədə seçildi');return}
if(b.dataset.tool){if(b.dataset.tool==='sound')$('soundBtn').onclick();if(b.dataset.tool==='time')$('timeBtn').onclick();if(b.dataset.tool==='wipe')cycleWipers();renderPhone()}
};
$('phoneBtn').onclick=openPhone;$('phoneClose').onclick=closePhone;
$('phoneHome').onclick=()=>{phonePage='home';renderPhone()};
$('phoneOverlay').onclick=e=>{if(e.target===$('phoneOverlay'))closePhone()};

function frame(ms){document.body.classList.toggle('mobilePlaying',started&&!menuOpen&&!phoneOpen&&!hotelOpen&&!marketOpen);let dt=Math.min(.05,(ms-last)/1000||.016);last=ms;if(!menuOpen&&!hotelOpen&&!phoneOpen&&!marketOpen){clock+=dt;step(dt)}
if(phoneOpen&&phonePage==='toki')drawToki(ms);
updateWeather(dt);
gl.useProgram(prog);
let near=lampList.slice().sort((a,b)=>Math.hypot(a[0]-car.x,a[1]-car.z)-Math.hypot(b[0]-car.x,b[1]-car.z)).slice(0,16);if(walk)near=lampList.slice().sort((a,b)=>Math.hypot(a[0]-px,a[1]-pz)-Math.hypot(b[0]-px,b[1]-pz)).slice(0,16);gl.uniform2fv(gl.getUniformLocation(prog,'lamps[0]'),new Float32Array(near.flat()));
gl.uniform3fv(lampUniforms[0],[car.x,1,car.z]);gl.uniform3fv(lampUniforms[1],[Math.sin(car.a),0,Math.cos(car.a)]);gl.uniform1f(lampUniforms[2],!menuOpen?(highBeamActive()?2.8:lights?1:0):0);
gl.uniform3fv(envUniforms[0],indoors?[1,.95,.85]:envLight);gl.uniform3fv(envUniforms[1],envSky);gl.uniform1f(envUniforms[2],indoors?.001:envFog);gl.uniform1f(envUniforms[3],indoors?0:wetness);
let dpr=Math.min(devicePixelRatio||1,1.5),w=Math.round(innerWidth*dpr),h=Math.round(innerHeight*dpr);if(canvas.width!==w||canvas.height!==h){canvas.width=w;canvas.height=h;gl.viewport(0,0,w,h)}
let eye,dir;if(walk){eye=[px,1.65,pz];dir=[Math.sin(look)*Math.cos(pitch),Math.sin(pitch),Math.cos(look)*Math.cos(pitch)]}
else{let s=Math.sin(car.a),c=Math.cos(car.a);if(cam===3){let y=car.a+fYaw,d=fDist*Math.cos(fPitch);eye=[car.x-Math.sin(y)*d,1+fDist*Math.sin(fPitch),car.z-Math.cos(y)*d];dir=norm([car.x-eye[0],1-eye[1],car.z-eye[2]])}else if(cam===1){eye=[car.x+s*.05-.38*c,1.43+bounce,car.z+c*.05+.38*s];dir=norm([s,-.10+tilt,c])}else if(cam===2){eye=[car.x-s*8,10+bounce*.35,car.z-c*8];dir=norm([s*8,-8,c*8])}else{eye=[car.x-s*6,2.7+bounce*.65,car.z-c*6];dir=norm([s*7,-1.6+tilt*2,c*7])}}
let right=norm(cross([0,1,0],dir)),up=norm(cross(dir,right));
projectLabels(eye,dir,right,up,w/h);
$('driveBar').style.display=started&&!menuOpen?'flex':'none';
gl.clearColor(...envSky,0);gl.clear(gl.COLOR_BUFFER_BIT|gl.DEPTH_BUFFER_BIT);
for(let [n,v] of Object.entries({eye,rightV:right,upV:up,forwardV:dir}))gl.uniform3fv(uniforms[n],v);gl.uniform1f(uniforms.aspect,w/h);
draw(staticMesh);verts=[];
if(walk||cam!==1){let idx=+$('vehicle').value;carMesh(car.x,car.z,car.a,configs[idx].paint,configs[idx],idx,car.damage,bounce);exteriorLights(car.x,car.z,car.a,indicator,hazards,lights)}
else cockpit(car.x,car.z,car.a,configs[+$('vehicle').value].paint,bounce);
for(let p of particles){p.life-=dt;p.x+=p.vx*dt;p.z+=p.vz*dt;p.y+=p.vy*dt;p.vy-=5*dt;
let r=Math.max(.008,p.life*.09);box(p.x,p.y,p.z,r,r,r,'#e6c18a')}
particles=particles.filter(p=>p.life>0);flash=Math.max(0,flash-dt);
$('impactFlash').style.opacity=walk?Math.min(.65,flash*3):0;
for(let [i,p] of raceStarts.entries()){
let c=i===navTrack?'#ffe270':'#eaa73c';
for(let s of [-1,1]){box(p.x+s*3.3,1.65,p.z,.18,3.3,.18,c);box(p.x+s*3.3,.13,p.z,.65,.23,.65,'#4b5159')}
box(p.x,3.3,p.z,6.8,.22,.22,c);box(p.x,.04,p.z,6.5,.025,.45,c);
}
if(job){let t=job.target;box(t.x,3,t.z,.25,6,.25,'#35e08a');box(t.x,6.3,t.z,1.3,1.3,1.3,'#35e08a')}
if(race){let [x,z]=route[race.index];for(let s of [-1,1]){
box(x+s*3.2,1.7,z,.22,3.4,.22,'#ffc54c');
box(x+s*3.2,3.2,z,.45,.4,.45,'#ffdf77')}
box(x,3.5,z,6.6,.22,.22,'#ffc54c');
}
$('wallet').textContent='Pul: '+Math.floor(money)+' ₼';
$('fuelLabel').textContent='Yanacaq: '+fuel.toFixed(1)+' / 50 L';
$('fuelFill').style.width=(fuel/50*100)+'%';$('fuelFill').style.background=fuel<8?'#f16b4e':'#51c7a2';
let nearStation=!walk&&pumpDistance(car.x,car.z)<4.5;
$('refuel').hidden=!nearStation;let pos=walk?{x:px,z:pz}:car,nearHotel=Math.hypot(pos.x-hotel.x,pos.z-hotel.z)<8;
let nearbyRace=raceStarts.findIndex(s=>Math.hypot(pos.x-s.x,pos.z-s.z)<7);
$('actionBtn').textContent=indoors==='market'?(Math.hypot(px-1100,pz-989)<3?'E · Çıxış':'E · Kassa'):indoors?(Math.hypot(px-1000,pz-988.5)<3?'E · Çıxış':Math.hypot(px-1004,pz-1008)<4?'E · Gecələ':'E · Qarşılıqlı əlaqə'):nearStation?'E · Yanacaq doldur':Math.hypot(pos.x-market.x,pos.z-market.z)<6?'E · Marketə gir':nearHotel?'E · Hotelə gir':nearbyRace>=0&&!walk?'E · Yarışa başla':walk?'E · Min':'E · Düş';
$('raceInfo').textContent=race?'Yarış · '+race.index+'/'+route.length+' · '+race.time.toFixed(1)+' s':gpsTarget?gpsTarget.name+' · '+Math.round(Math.hypot(pos.x-gpsTarget.x,pos.z-gpsTarget.z))+' m':navTrack>=0?'Yarış '+(navTrack+1)+' · '+Math.round(Math.hypot(pos.x-raceStarts[navTrack].x,pos.z-raceStarts[navTrack].z))+' m':fuel<.1?'Yanacaq bitib. Menyudan yol yardımı seç.':'';
$('roadService').hidden=!started;
for(let q of signals){if(Math.hypot(q.x-eye[0],q.z-eye[2])>85)continue;
for(let [dx,dz,axis] of [[6.5,-7,0],[-6.5,7,0],[-7,-6.5,1],[7,6.5,1]]){
let state=signalState(axis);
for(let side of [-1,1])for(let [j,name] of ['red','yellow','green'].entries()){
let col=state===name?({red:'#ff3325',yellow:'#ffd12b',green:'#32ef79'})[name]:({red:'#542422',yellow:'#554a24',green:'#204734'})[name];
box(q.x+dx+(axis?side*.17:0),3.96-j*.39,q.z+dz+(axis?0:side*.17),axis?.05:.33,.28,axis?.33:.05,col);
}}}
for(let t of traffic){if(Math.hypot(t.x-eye[0],t.z-eye[2])<95){carMesh(t.x,t.z,t.a,t.color,{},t.model);if(t.police)exteriorLights(t.x,t.z,t.a,0,false,false,true)}}
for(let p of people){if(Math.hypot(p.x-eye[0],p.z-eye[2])<65)person(p.x,p.z,p.ang,p.hit>0?'#a44939':'#557995')}
drawSignals(eye);if(dynamic)gl.deleteBuffer(dynamic.b);dynamic=upload();draw(dynamic);
renderMirrors(w,h);drawInteriorView();let hideMap=indoors||(!walk&&cam===1);
$('mapView').style.display=hideMap?'none':'block';$('weatherView').style.display=indoors?'none':'block';if(!hideMap)drawMap(dt);updateAudio();
for(let [id,on] of [['leftSignal',indicator===-1],['rightSignal',indicator===1],['hazard',hazards],['headlights',lights],['flashBtn',highBeamActive()]])$(id).classList.toggle('active',on);
$('speed').innerHTML=walk?'Piyada':Math.round(Math.abs(car.v)*3.6)+' <small>km/saat</small>';
$('status').textContent=indoors==='market'?'Market · Gəzinti':indoors?'Hotel · Gəzinti':'Yeni şəhər · '+(walk?'Gəzinti':['Arxa kamera','Salon','Yuxarı kamera','Sərbəst kamera'][cam]);
$('damage').textContent='Zədə: '+Math.round(car.damage)+'%'+(heat?' · Polis təqibi':'')+(hazards?' · ⚠':indicator===-1?' · ◀':indicator===1?' · ▶':'');requestAnimationFrame(frame)}
for(let id of ['leftSignal','rightSignal','hazard','headlights','flashBtn','wiperBtn'])$('driveBar').appendChild($(id));
$('leftSignal').textContent='◀ Sol';$('rightSignal').textContent='Sağ ▶';
$('weatherSelect').onchange=()=>{weatherManual=$('weatherSelect').value;weatherAge=0;
if(weatherManual!=='auto'){weatherType=weatherManual;weatherTarget=weatherOptions[weatherType]}};
$('timeBtn').onclick=()=>{worldMinutes=worldMinutes>=1080||worldMinutes<360?840:1320;saveGame()};
openMenu();requestAnimationFrame(frame);

</script>

<script>
// Qaraj, gizli sandıqlar, vaxtlı sifarişlər
const price=[3000,3500,3800,0,5000,4500,4200,1500,800,1000,9000,10000,6500,7000,8000,6000,4000,1200];
let ek={owned:[3],found:[],streak:0};
try{let o=JSON.parse(localStorage.getItem('yeniSeherEk'));if(o&&Array.isArray(o.owned))ek=o;else if(localStorage.getItem('bakiSurucuSave'))ek.owned.push(+$('vehicle').value)}catch(e){}
const keep=()=>{try{localStorage.setItem('yeniSeherEk',JSON.stringify(ek))}catch(e){}};
if(!ek.owned.includes(+$('vehicle').value)){$('vehicle').value=3;sync()}
const chests=Array.from({length:15},(_,i)=>{let r=ROADS[(i*5+2)%ROADS.length],j=1+i%(r.pts.length-1),[a,b]=r.pts[j-1],[c,d]=r.pts[j],t=.3+(i%4)*.13;return {x:a+(c-a)*t,z:b+(d-b)*t}});
function carMenu(){let i=+$('menuCar').value,has=ek.owned.includes(i);$('startGame').textContent=has?'BAŞLA':'AL · '+price[i]+' ₼';$('menuMoney').textContent='Balans · '+Math.floor(money)+' ₼ · Sandıq '+ek.found.length+'/15'}
$('menuCar').onchange=()=>{let i=+$('menuCar').value;if(ek.owned.includes(i)){$('vehicle').value=i;sync()}carMenu()};
const start0=$('startGame').onclick;
$('startGame').onclick=()=>{let i=+$('menuCar').value;if(!ek.owned.includes(i)){if(money<price[i]){msg('Pul çatmır: '+price[i]+' ₼ lazımdır');return}money-=price[i];ek.owned.push(i);keep();$('vehicle').value=i;sync();saveGame();carMenu();return}start0()};
$('vehicle').onchange=()=>{if(!ek.owned.includes(+$('vehicle').value)){$('vehicle').value=$('menuCar').value=3;msg('Bu maşını əvvəl menyudan al')}sync()};
const open0=openMenu;openMenu=function(){open0();carMenu()};$('menuBtn').onclick=openMenu;carMenu();
const job0=updateJob;updateJob=function(){
let j=job,was=j&&j.loaded;job0();
if(j&&!was&&j.loaded){let t=j.drop;j.end=clock+20+Math.hypot(t.x-car.x,t.z-car.z)/9}
if(j&&was&&!job){if(clock<=j.end){ek.streak=Math.min(5,ek.streak+1);let b=Math.round(j.pay*(.3+ek.streak*.1));money+=b;msg('Vaxtında! Əlavə +'+b+' ₼ · seriya '+ek.streak)}else{ek.streak=0;msg('Gecikdin, seriya sıfırlandı')}keep();saveGame()}
chests.forEach((c,i)=>{if(!ek.found.includes(i)&&!walk&&Math.hypot(car.x-c.x,car.z-c.z)<3){ek.found.push(i);let p=ek.found.length===15?2000:150;money+=p;keep();saveGame();msg('Sandıq tapdın! +'+p+' ₼')}})};
const draw0=drawSignals;drawSignals=function(eye){draw0(eye);
chests.forEach((c,i)=>{if(!ek.found.includes(i)&&Math.hypot(c.x-eye[0],c.z-eye[2])<90){glow(c.x,.8+Math.sin(clock*3)*.15,c.z,.9,.7,.9,'#ffb21f');glow(c.x,1.2+Math.sin(clock*3)*.15,c.z,1,.15,1,'#7a4a20')}});
if(job&&job.loaded){let s=Math.ceil(job.end-clock);$('raceInfo').textContent=job.target.name+' · '+(s>0?s+' san':'gecikirsən')}};
</script>
<script>
// Nömrə nişanı və polis saxlaması
const countries={AZ:'10-AA-001',TR:'34 ABC 123',RU:'А123ВС 77',GE:'AA-001-AA',DE:'B AB 1234',US:'7ABC123',AE:'A 12345',GB:'AB12 CDE',UA:'AA 1234 BB',KZ:'123 ABC 02'};
let plate={c:'AZ',n:'10-AA-001'};
try{let o=JSON.parse(localStorage.getItem('yeniSeherNomre'));if(o&&countries[o.c])plate={c:o.c,n:String(o.n).slice(0,12)}}catch(e){}
const el=(tag,css,text='')=>{let e=document.createElement(tag);e.style.cssText=css;e.textContent=text;return e};
const tagCss='background:#fff;color:#111;border:2px solid #111;border-left:10px solid #1556b0;border-radius:4px;font:700 14px monospace;padding:1px 6px;white-space:nowrap;';
const carTag=el('div','position:absolute;z-index:4;display:none;pointer-events:none;transform:translate(-50%,-50%);'+tagCss);
const sel=el('select','width:100%'),inp=el('input','width:100%;padding:8px;margin-top:5px;text-transform:uppercase');inp.maxLength=12;
for(let c in countries){let o=el('option','',c);o.value=c;sel.appendChild(o)}
sel.value=plate.c;inp.value=plate.n;
function savePlate(){plate={c:sel.value,n:inp.value.trim().toUpperCase()||countries[sel.value]};try{localStorage.setItem('yeniSeherNomre',JSON.stringify(plate))}catch(e){}}
sel.onchange=()=>{inp.value=countries[sel.value];savePlate()};inp.oninput=savePlate;
const row=el('label','display:block;margin:10px 0','Nömrə (ölkə və yazı)');row.appendChild(sel);row.appendChild(inp);
$('startGame').parentNode.parentNode.insertBefore(row,$('startGame').parentNode);
const box2=el('div','position:absolute;z-index:9;display:none;top:120px;left:50%;transform:translateX(-50%);width:min(360px,92vw);background:#101c2cf5;border:2px solid #4d8fe0;border-radius:14px;padding:14px;text-align:center');
document.body.appendChild(carTag);document.body.appendChild(box2);
let police={state:'',since:0};
function say(t){try{if(!soundOn)return;let u=new SpeechSynthesisUtterance(t);u.lang='tr-TR';speechSynthesis.cancel();speechSynthesis.speak(u)}catch(e){}}
function panel(text,buttons){box2.textContent='';box2.appendChild(el('p','margin:0 0 10px',text));for(let [name,fn] of buttons){let b=el('button','margin:3px',name);b.onclick=fn;box2.appendChild(b)}box2.style.display='block'}
function hidePanel(){box2.style.display='none'}
function endStop(t){police.state='';heat=0;pursuitUnit=null;policeCooldown=30;hidePanel();saveGame();msg(t)}
function askDocs(){police.state='docs';let left=['Sürücülük vəsiqəsi','Texniki pasport','Sığorta'];
const next=()=>panel('Polis: '+plate.n.replace(/-/g,' ')+', sənədlərinizi verin.',left.map(d=>[d,()=>{left=left.filter(x=>x!==d);left.length?next():endStop('Sənədlər qaydasındadır. Cərimə telefondadır. Yaxşı yol!')}]));next()}
function shout(){police.said=clock;let t=plate.n.replace(/-/g,' ')+', qaçma, saxla! Söz deyirəm!';say(t);msg('🚓 '+t)}
const off0=offense;offense=function(){if(!off0())return false;police={state:'ask',since:clock};
let t=plate.n.replace(/-/g,' ')+', saxla!';say(t.replace(/([A-Z])(?=[A-Z])/g,'$1 '));
panel('🚓 Polis: '+t,[['Saxla',()=>{police={state:'stop',since:clock};hidePanel();msg('Kənara çəkirsən...')}],['Qaç',()=>{police={state:'run',since:clock};hidePanel();shout();}]]);return true};
const job1=updateJob;updateJob=function(){job1();let s=police.state;if(!s)return;
if(!heat&&s!=='docs'){police.state='';hidePanel();msg('Polis izini itirdi');return}
let p=pursuitUnit,dist=p?Math.hypot(p.x-car.x,p.z-car.z):999;
if(s==='ask'&&clock-police.since>8){police={state:'run',since:clock};hidePanel()}
else if(s==='stop'||s==='docs'){offenseTime=0;car.v*=.93;if(Math.abs(car.v)<.5)car.v=0;if(s==='stop'&&!car.v&&(dist<12||clock-police.since>6))askDocs()}
else if(s==='run'){if(clock-(police.said||0)>6)shout();if(dist>100&&clock-police.since>6)endStop('Qaçdın! Polis səni itirdi');
else if(dist<8&&Math.abs(car.v)<1&&clock-police.since>3){fines.push({amount:200,paid:false,reason:'Polisdən qaçmaq'});askDocs()}}};
const lab0=projectLabels;projectLabels=function(eye,dir,right,up,aspect){lab0(eye,dir,right,up,aspect);
let fx=Math.sin(car.a),fz=Math.cos(car.a),side=(eye[0]-car.x)*fx+(eye[2]-car.z)*fz<0?-1:1;
let d=[car.x+fx*side*2.4-eye[0],.75-eye[1],car.z+fz*side*2.4-eye[2]],dot=v=>d[0]*v[0]+d[1]*v[1]+d[2]*v[2],z=dot(dir),nx=dot(right)*1.38/aspect/z,ny=dot(up)*1.38/z;
let show=!menuOpen&&!phoneOpen&&!indoors&&(walk||cam!==1)&&z>1&&z<40&&Math.abs(nx)<1&&Math.abs(ny)<1;
show=false;carTag.style.display='none';if(show){carTag.textContent=plate.c+' '+plate.n;carTag.style.left=(nx*.5+.5)*100+'%';carTag.style.top=(.5-ny*.5)*100+'%';carTag.style.fontSize=Math.max(6,Math.min(18,90/z))+'px'}};
</script>
<script>
// Nömrə maşının üzərində (ön və arxa)
let plateKey='',plateDots=[];
function plateBitmap(){let key=plate.c+plate.n;if(key===plateKey)return;plateKey=key;plateDots=[];
let c=document.createElement('canvas');c.width=96;c.height=22;let g=c.getContext('2d');
g.fillStyle='#000';g.textBaseline='middle';g.textAlign='center';g.font='bold 9px monospace';g.fillText(plate.c,7,12);
g.font='bold 15px monospace';g.fillText(plate.n,55,12,78);
let d=g.getImageData(0,0,96,22).data;for(let y=0;y<22;y++)for(let x=0;x<96;x++)if(d[(y*96+x)*4+3]>110)plateDots.push([x,y])}
const lengths=[4.5,4.8,4.5,4.1,4.35,4.35,4.7,4.5,4.1,4.5,4.55,4.55,4.35,4.95,4.7,4.35,4.7,4.1];
function drawPlate(){plateBitmap();
let m=+$('vehicle').value,L=lengths[m]||4.5,co=Math.cos(car.a),si=Math.sin(car.a),y0=.58+((configs[m]?.susp||3)-3)*.045,W=1.08,H=.26,ink=rgb('#101010'),white=rgb('#f4f4f0'),blue=rgb('#3d78d8');
for(let end of [-1,1]){let f=end*(L/2+.07);
// u: nömrəyə baxanda soldan sağa
const P=(u,v,lift)=>{let lat=-end*u,fw=f+end*lift;return [car.x+lat*co+fw*si,y0+v,car.z-lat*si+fw*co]};
const quad=(u,v,w,h,col,lift)=>face(P(u,v,lift),P(u+w,v,lift),P(u+w,v+h,lift),P(u,v+h,lift),col,[0,3,0]);
quad(-W/2-.025,-H/2-.025,W+.05,H+.05,ink,0);quad(-W/2,-H/2,W,H,white,.006);quad(-W/2,-H/2,W*14/96,H,blue,.012);
for(let [x,y] of plateDots)quad(-W/2+x*W/96,H/2-(y+1)*H/22,W/96,H/22,x<14?white:ink,.018)}}
const draw2=drawSignals;drawSignals=function(eye){draw2(eye);if(!indoors)drawPlate()};
</script>
<script>
// Yanacaq: bas - dolur, yenə bas - dayanır
let pumping=false,pumpTime=0,wheelTurn=0;
function stopPump(t){pumping=false;$('refuel').textContent='Yanacaq doldur (U)';saveGame();if(t)msg(t)}
refuel=function(){if(pumping){stopPump('Dayandı: '+fuel.toFixed(1)+' L');return}
if(walk||pumpDistance(car.x,car.z)>=4.5||Math.abs(car.v)>1){msg('Yanacaqdoldurma məntəqəsində dayan');return}
if(fuel>=49.95){msg('Çən doludur');return}if(money<1){msg('Pul çatmır');return}
pumping=true;pumpTime=clock;$('refuel').textContent='Dayandır (U)';msg('Dolur...')};
$('refuel').onclick=()=>refuel();
const job3=updateJob;updateJob=function(){job3();
let want=(keys.KeyD||keys.ArrowRight?1:0)-(keys.KeyA||keys.ArrowLeft?1:0);wheelTurn+=(want-wheelTurn)*.2;
if(!pumping)return;let dt=Math.max(0,Math.min(.1,clock-pumpTime));pumpTime=clock;
if(walk||Math.abs(car.v)>1||pumpDistance(car.x,car.z)>=4.5){stopPump('Doldurma dayandı');return}
let l=Math.min(dt*8,50-fuel,money/3);fuel+=l;money=Math.max(0,money-l*3);
if(fuel>=49.99)stopPump('Çən doldu');else if(money<.05)stopPump('Pul bitdi')};
// Göstəricilər
const css=document.createElement('style');css.textContent='#speed{display:none}#wallet{position:absolute;top:64px;right:12px;z-index:5;background:#0b1825ed;color:#ffe59a;padding:8px 14px;border-radius:10px;font-weight:700}#sideSpeed{position:absolute;left:10px;top:45%;transform:translateY(-50%);z-index:5;background:#0b1825ed;color:#e1f8ff;padding:10px 16px;border-radius:14px;font:700 30px system-ui;pointer-events:none;text-align:center}';
document.body.appendChild(css);
const side=document.createElement('div');side.id='sideSpeed';document.body.appendChild(side);
const dashFuel=document.createElement('div');$('dashReadout').appendChild(dashFuel);
document.body.appendChild($('wallet'));
const lab3=projectLabels;projectLabels=function(...a){lab3(...a);let inside=cam===1&&!walk;
side.style.display=inside||walk||menuOpen||phoneOpen||indoors?'none':'block';side.textContent=Math.round(Math.abs(car.v)*3.6)+' km/s';
dashFuel.textContent='⛽ '+fuel.toFixed(1)+' L';
$('fuelLabel').style.display=$('fuelFill').parentNode.style.display=inside?'none':''};
</script>
<script>
// Ekran düzülüşü: pul, saat, sürət, yanacaq
chests.length=0;
const menu1=carMenu;carMenu=function(){menu1();$('menuMoney').textContent='Balans · '+Math.floor(money)+' ₼'};carMenu();
const css2=document.createElement('style');css2.textContent='#damage,#worldStatus,#fuelLabel,.fuelBar{display:none!important}#wallet{position:fixed!important;top:max(12px,env(safe-area-inset-top))!important;left:12px!important;right:auto!important;bottom:auto!important;margin:0!important;z-index:20}#settingsBtn{top:60px}#top{top:105px}#mapClock{position:absolute;z-index:5;background:#0b1825ed;color:#e1f8ff;padding:3px 9px;border-radius:8px;font:700 12px system-ui;white-space:nowrap;pointer-events:none}#sideSpeed small{display:block;font-size:15px;margin-top:6px;color:#8fe3c8}';
document.body.appendChild(css2);
const mapClock=document.createElement('div');mapClock.id='mapClock';document.body.appendChild(mapClock);
const lab4=projectLabels;projectLabels=function(...a){lab4(...a);
if(side.style.display!=='none'){side.textContent=Math.round(Math.abs(car.v)*3.6)+' km/s';let f=document.createElement('small');f.textContent='⛽ '+fuel.toFixed(1)+' L';side.appendChild(f)}
let r=$('mapView').getBoundingClientRect();mapClock.style.display=menuOpen||phoneOpen||!r.width?'none':'block';mapClock.textContent=$('worldStatus').textContent;mapClock.style.left=r.left+'px';mapClock.style.top=(r.top-26)+'px'};
</script>
<script>
// Ayarlarda "Kontrol" bölməsi
const ctl=document.createElement('div');ctl.style.cssText='width:100%;display:flex;flex-wrap:wrap;gap:6px;border-top:1px solid #52677d;padding-top:8px';
const ctlTitle=document.createElement('b');ctlTitle.textContent='Kontrol';ctlTitle.style.width='100%';ctl.appendChild(ctlTitle);$('top').appendChild(ctl);
const css3=document.createElement('style');css3.textContent='#city,#menuCity,label[for=menuCity],label[for=city],#driveBar,#mobileTools{display:none!important}';document.body.appendChild(css3);
const cityBox=$('menuCity')&&$('menuCity').closest('label');if(cityBox)cityBox.style.display='none';
addEventListener('DOMContentLoaded',()=>{for(let b of Array.from($('driveBar').children))ctl.appendChild(b)});
</script>
<script>
// Kontrol: açılan bölmə və düymələrin izahı
const ctlBody=document.createElement('div');ctlBody.style.cssText='display:none;width:100%;flex-wrap:wrap;gap:6px';
const ctlOpen=document.createElement('button');ctlOpen.textContent='🎮 Kontrol ▾';ctlOpen.style.width='100%';
ctlOpen.onclick=()=>{ctlBody.style.display=ctlBody.style.display==='none'?'flex':'none'};
ctlTitle.remove();ctl.appendChild(ctlOpen);ctl.appendChild(ctlBody);
const keyList=document.createElement('div');keyList.style.cssText='width:100%;display:grid;grid-template-columns:auto 1fr;gap:3px 12px;font-size:13px;margin-bottom:6px';
for(let [k,t] of [['W / ↑','Qaz'],['S / ↓','Əyləc'],['A D / ← →','Sükan'],['I','Mühərriki xodla / söndür'],['C','Kameranı dəyiş'],['E','Maşından düş / min'],['F','Telefon'],['U','Yanacaq doldur / dayandır'],['J','Sifariş götür / ləğv et'],['T','Tüninq'],['M','Xəritəni böyüt'],['Z / X','Sol / sağ dönmə işığı'],['V','Qəza işığı'],['L','Faralar'],['B','Selektor'],['G','Silgəclər'],['Esc','Menyu']]){
for(let [text,css] of [[k,'font-weight:700;color:#ffe59a'],[t,'']]){let c=document.createElement('span');c.textContent=text;c.style.cssText=css;keyList.appendChild(c)}}
ctlBody.appendChild(keyList);
addEventListener('DOMContentLoaded',()=>{for(let b of Array.from(ctl.children))if(b!==ctlOpen&&b!==ctlBody)ctlBody.appendChild(b)});
</script>
<script>
// Kontrol açıq olanda xəritə, səs, hava və gecə/gündüz gizlənir
const hideList=[$('mapBtn'),$('soundBtn'),$('weatherSelect').closest('label'),$('timeBtn')];
const toggle0=ctlOpen.onclick;
ctlOpen.onclick=()=>{toggle0();let open=ctlBody.style.display!=='none';
for(let e of hideList)e.style.display=open?'none':'';
ctlOpen.textContent=open?'🎮 Kontrol ▴':'🎮 Kontrol ▾';
$('quickControls').style.top=($('top').getBoundingClientRect().bottom+8)+'px'};
</script>
<script>
// Sürətlər qutusu: 1-D, 2-R, 3-N, 4-P
const gearBox=document.createElement('div');gearBox.style.cssText='position:absolute;right:10px;top:45%;transform:translateY(-50%);z-index:6;display:none;flex-direction:column;gap:5px;background:#0b1825d9;padding:6px;border-radius:12px';
const gearButtons={};
function setGear(g){if(gear===g)return;gear=g;throttle=0;paintGear();msg({D:'D · irəli',R:'R · geri',N:'N · neytral',P:'P · park'}[g])}
function paintGear(){for(let g in gearButtons)gearButtons[g].style.background=g===gear?'#c58b1e':'#24384f'}
for(let g of ['D','R','N','P']){let b=document.createElement('button');b.textContent=g;b.style.cssText='width:40px;height:36px;padding:0;font-weight:800';b.onclick=()=>setGear(g);gearButtons[g]=b;gearBox.appendChild(b)}
document.body.appendChild(gearBox);paintGear();
addEventListener('keydown',e=>{let g={Digit1:'D',Digit2:'R',Digit3:'N',Digit4:'P',Numpad1:'D',Numpad2:'R',Numpad3:'N',Numpad4:'P'}[e.code];if(g&&!menuOpen&&!phoneOpen&&!['INPUT','SELECT'].includes(e.target&&e.target.tagName))setGear(g)});
const lab5=projectLabels;projectLabels=function(...a){lab5(...a);gearBox.style.display=walk||menuOpen||phoneOpen||indoors?'none':'flex'};
for(let [k,t] of [['1','D · irəli'],['2','R · geri'],['3','N · neytral'],['4','P · park']])for(let [text,css] of [[k,'font-weight:700;color:#ffe59a'],[t,'']]){let c=document.createElement('span');c.textContent=text;c.style.cssText=css;keyList.appendChild(c)}
</script>
<script>
// Siqnal: Q və ya 📢 düyməsi (basılı saxla)
let horn=null;
function hornOn(){if(horn||menuOpen||phoneOpen||walk||indoors)return;
for(let p of people){let dx=p.x-car.x,dz=p.z-car.z,f=dx*Math.sin(car.a)+dz*Math.cos(car.a),s=dx*Math.cos(car.a)-dz*Math.sin(car.a);if(f>0&&f<14&&Math.abs(s)<3){let d=s<0?-2.5:2.5;p.x+=Math.cos(car.a)*d;p.z-=Math.sin(car.a)*d}}
if(!soundOn)return;
try{let C=window.AudioContext||window.webkitAudioContext,ac=hornOn.ac||(hornOn.ac=new C());ac.resume();let g=ac.createGain();g.gain.value=.12;g.connect(ac.destination);
horn={g,o:[405,510].map(f=>{let o=ac.createOscillator();o.type='sawtooth';o.frequency.value=f;o.connect(g);o.start();return o})}}catch(e){}}
function hornOff(){if(!horn)return;for(let o of horn.o)o.stop();horn.g.disconnect();horn=null}
const hornBtn=document.createElement('button');hornBtn.textContent='📢';hornBtn.setAttribute('aria-label','Siqnal');hornBtn.style.cssText='width:40px;height:40px;padding:0;font-size:20px;touch-action:none';
hornBtn.onpointerdown=e=>{e.preventDefault();hornBtn.setPointerCapture(e.pointerId);hornOn()};hornBtn.onpointerup=hornBtn.onpointercancel=hornBtn.onlostpointercapture=hornOff;
gearBox.appendChild(hornBtn);
addEventListener('keydown',e=>{if(e.code==='KeyQ'&&!e.repeat&&!['INPUT','SELECT'].includes(e.target&&e.target.tagName))hornOn()});
addEventListener('keyup',e=>{if(e.code==='KeyQ')hornOff()});addEventListener('blur',hornOff);
for(let [text,css] of [['Q','font-weight:700;color:#ffe59a'],['Siqnal','']]){let c=document.createElement('span');c.textContent=text;c.style.cssText=css;keyList.appendChild(c)}
</script>
<script>
// Böyük ayrıca siqnal düyməsi
hornBtn.textContent='📢 SİQNAL (Q)';
hornBtn.style.cssText='position:absolute;left:50%;bottom:max(16px,env(safe-area-inset-bottom));transform:translateX(-50%);z-index:9;padding:14px 22px;font-size:16px;font-weight:800;background:#c58b1e;color:#111;border:2px solid #ffe59a;border-radius:30px;touch-action:none;user-select:none;white-space:nowrap';
document.body.appendChild(hornBtn);
const lab6=projectLabels;projectLabels=function(...a){lab6(...a);hornBtn.style.display=walk||menuOpen||phoneOpen||indoors?'none':'block'};
</script>
<script>
// Market: məhsullar, çanta və "gir" düyməsi
const goods=[['🍞 Çörək',1],['💧 Su',1],['🥛 Süd',2],['🍎 Alma',3],['🍫 Şokolad',2],['🧃 Şirə',3],['🥪 Sendviç',5],['☕ Qəhvə',4]];
let bag={};try{bag=JSON.parse(localStorage.getItem('yeniSeherCanta'))||{}}catch(e){}
const make=(tag,text,css='')=>{let e=document.createElement(tag);e.textContent=text;e.style.cssText=css;return e};
const list=$('marketClose').parentNode,shelf=make('div','','display:grid;grid-template-columns:1fr 1fr;gap:6px'),bagBox=make('div','','display:flex;flex-wrap:wrap;gap:5px;align-items:center');
list.parentNode.style.cssText+=';max-height:85vh;overflow:auto';
list.insertBefore(shelf,$('marketClose'));list.insertBefore(bagBox,$('marketClose'));
function saveBag(){try{localStorage.setItem('yeniSeherCanta',JSON.stringify(bag))}catch(e){}}
function paintBag(){bagBox.textContent='';bagBox.appendChild(make('b','Çanta (toxun və istifadə et):','width:100%'));
for(let [name] of goods){if(!bag[name])continue;let b=make('button',name+' ×'+bag[name]);b.onclick=()=>{
if(name.includes('Qəhvə')){if(!(job&&job.loaded)){$('marketMessage').textContent='Qəhvəni vaxtlı sifariş zamanı iç.';return}job.end+=20}
bag[name]--;saveBag();paintBag();$('marketMessage').textContent=name+' istifadə olundu'+(name.includes('Qəhvə')?': +20 san':'')+'.'};bagBox.appendChild(b)}}
for(let [name,cost] of goods){let b=make('button',name+' · '+cost+' ₼');b.onclick=()=>{if(money<cost){$('marketMessage').textContent='Pul çatmır.';return}money-=cost;bag[name]=(bag[name]||0)+1;saveBag();saveGame();paintBag();$('marketMessage').textContent=name+' alındı. Balans: '+Math.floor(money)+' ₼'};shelf.appendChild(b)}
paintBag();
const goBtn=make('button','','position:absolute;left:50%;bottom:90px;transform:translateX(-50%);z-index:9;display:none;padding:12px 18px;font-weight:800;border-radius:24px;white-space:nowrap');
goBtn.onclick=contextAction;document.body.appendChild(goBtn);
const lab7=projectLabels;projectLabels=function(...a){lab7(...a);let x=walk?px:car.x,z=walk?pz:car.z,t='';
if(indoors==='market'){if(Math.hypot(x-1104,z-1006)<4)t='🛒 Alış-veriş (E)';else if(Math.hypot(x-1100,z-989)<3)t='🚪 Marketdən çıx (E)'}
else if(!indoors&&Math.hypot(x-market.x,z-market.z)<6&&(walk||Math.abs(car.v)<1))t='🛒 Marketə gir (E)';
goBtn.textContent=t;goBtn.style.display=t&&!menuOpen&&!phoneOpen&&!marketOpen?'block':'none'};
</script>
<script>
// Pul göstəricisi alt paneldən çıxarılır
document.body.appendChild($('wallet'));
</script>
</html
