<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Space Shooter</title>
<style>
:root{--bg:#e9ecf5;--fg:#1b2033;--muted:#5d667f;--card:#fff;--bd:#d5d9e8;--accent:#4f7cff;--gold:#c98a00;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#070a14;--fg:#eef1fb;--muted:#9aa4c2;--card:#141a30;--bd:#28304d;--accent:#6f93ff;--gold:#ffd84a}}
:root[data-theme="dark"]{--bg:#070a14;--fg:#eef1fb;--muted:#9aa4c2;--card:#141a30;--bd:#28304d;--accent:#6f93ff;--gold:#ffd84a}
*{box-sizing:border-box}
html,body{margin:0;height:100%;background:var(--bg);color:var(--fg);font-family:system-ui,-apple-system,"Segoe UI",sans-serif}
body{display:flex;align-items:center;justify-content:center;padding:8px 12px;overflow:hidden}
#wrap{position:relative;width:min(calc(100vw - 24px),calc((100vh - 32px)*0.6),520px);aspect-ratio:3/5}
#c{width:100%;height:100%;display:block;background:#0a0f20;border-radius:14px;touch-action:none}
.ov{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;padding:12px;overflow:auto}
.card{background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:18px;text-align:center;box-shadow:0 8px 30px rgba(0,0,0,.4);width:100%;max-height:100%;overflow:auto}
.card h1{margin:0 0 6px;font-size:1.45rem}.card h2{margin:0;font-size:1.2rem}
.card p{margin:6px 0;color:var(--muted);font-size:.88rem;line-height:1.45}
.btn{display:block;width:100%;margin-top:10px;border:0;border-radius:12px;background:var(--accent);color:#fff;font-size:1.02rem;font-weight:700;padding:12px;cursor:pointer}
.btn.sec{background:transparent;color:var(--fg);border:1px solid var(--bd)}
.btn:disabled{opacity:.45;cursor:default}
#mp{background:#0a0f20;border-radius:14px;margin:6px auto}
.top{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px}
.top b{color:var(--gold)}
.ship{display:flex;align-items:center;gap:10px;text-align:left;border:1px solid var(--bd);border-radius:12px;padding:8px;margin-top:8px}
.ship canvas{background:#0a0f20;border-radius:10px;flex:none;width:64px;height:64px}
.inf{flex:1;min-width:0}.inf small{display:block;color:var(--muted);font-size:.7rem;line-height:1.3;margin:2px 0 4px}
.br{display:flex;align-items:center;gap:6px;font-size:.66rem;color:var(--muted)}.br span{width:42px}
.br u{flex:1;height:5px;background:var(--bd);border-radius:3px;overflow:hidden;text-decoration:none}.br i{display:block;height:100%;background:var(--accent)}
.sm{width:auto;margin:0;padding:9px 12px;font-size:.85rem;flex:none}
.buy{background:var(--gold);color:#1b1500}
.inf small.sp{color:var(--gold)}
#gres p{margin:3px 0;font-size:.85rem;color:var(--fg)}
.lock canvas{opacity:.5}
#gs{position:absolute;right:52px;bottom:6px;z-index:5;border:0;background:rgba(255,255,255,.12);color:#fff;border-radius:10px;font-size:.9rem;font-weight:700;padding:5px 9px;cursor:pointer}
#mt{position:absolute;right:8px;bottom:6px;z-index:5;border:0;background:rgba(255,255,255,.12);color:#fff;border-radius:10px;font-size:1rem;padding:4px 8px;cursor:pointer}
.card{background:linear-gradient(165deg,var(--card),var(--bg));box-shadow:0 10px 40px rgba(0,0,0,.5),0 0 24px rgba(111,147,255,.12)}
.card h1{background:linear-gradient(90deg,#6fd0ff,#c08bff,#ff8bd5);-webkit-background-clip:text;background-clip:text;color:transparent}
.btn{background:linear-gradient(180deg,#7a9cff,#3f62e0);box-shadow:0 4px 14px rgba(79,124,255,.35);transition:transform .08s,filter .15s}
.btn:active{transform:scale(.97)}.btn.sec{background:transparent;box-shadow:none}
.buy{background:linear-gradient(180deg,#ffe066,#e0a000)}
.ship{background:rgba(127,140,190,.08)}
#c{box-shadow:0 0 30px rgba(80,110,255,.25);border:1px solid rgba(120,150,255,.25)}
#ab{position:absolute;right:8px;bottom:46px;z-index:6;width:76px;height:76px;border-radius:50%;border:2px solid rgba(255,255,255,.4);background:radial-gradient(circle at 35% 30%,#c79bff,#4a2a8a);color:#fff;display:none;flex-direction:column;align-items:center;justify-content:center;gap:1px;cursor:pointer;touch-action:manipulation;user-select:none;-webkit-tap-highlight-color:transparent;padding:0}
#ab.rdy{animation:pulse 1.1s infinite}
#ab.off{filter:grayscale(1) brightness(.5)}
#ab .ic{font-size:25px;line-height:1}#ab .nm{font-size:8.5px;font-weight:700;line-height:1.1}
#ab .pp{display:flex;gap:3px;margin-top:2px}
#ab .pp i{width:9px;height:9px;border-radius:50%;background:rgba(255,255,255,.2);border:1px solid rgba(255,255,255,.5)}
#ab .pp i.on{background:#ff5bf0;border-color:#fff;box-shadow:0 0 6px #ff5bf0}
#qm{position:absolute;right:96px;bottom:6px;z-index:5;border:0;background:rgba(255,255,255,.12);color:#fff;border-radius:10px;font-size:.85rem;font-weight:700;padding:5px 9px;cursor:pointer;display:none}
.ur{display:flex;justify-content:space-between;align-items:center;gap:6px;font-size:.78rem;margin-top:5px}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(199,155,255,.8)}70%{box-shadow:0 0 0 16px rgba(199,155,255,0)}100%{box-shadow:0 0 0 0 rgba(199,155,255,0)}}
</style>
</head>
<body>
<div id="wrap">
<canvas id="c" width="360" height="600"></canvas>
<button id="gs">⏩ 1x</button>
<button id="mt">🔊</button>
<button id="ab"></button>
<button id="qm">🏠 Menu</button>
<div class="ov" id="menu"><div class="card">
<h1>🚀 Space Shooter</h1>
<canvas id="mp" width="96" height="96"></canvas>
<p id="mi"></p>
<small id="acc" style="display:block;text-align:center;opacity:.7;font-size:.72rem;margin:2px 0 6px"></small>
<button class="btn" id="play">▶ Play</button>
<small style="display:block;text-align:center;opacity:.65;font-size:.72rem;margin:-2px 0 4px">🔑 Mau kode? Tanya yang kasih game ini</small>
<button class="btn sec" id="shopb">🛒 Shop</button>
<button class="btn sec" id="gachab">🎰 Gacha</button>
<button class="btn sec" id="lgachab" style="border-color:#c98a00;color:var(--gold)">💎 Luxury Gacha</button>
<button class="btn sec" id="eshopb">🔒 Elite Shop</button>
<button class="btn sec" id="upgb">⬆ Upgrade Pesawat</button>
<button class="btn sec" id="lbb">🏆 Leaderboard</button>
<button class="btn sec" id="hangb">🚀 Semua Pesawat</button>
<div style="display:flex;gap:8px;margin-top:10px"><input id="code" type="text" placeholder="Masukkan kode" autocomplete="off" autocapitalize="off" spellcheck="false" style="flex:1;min-width:0;border:1px solid var(--bd);border-radius:12px;background:var(--bg);color:var(--fg);font-size:.95rem;padding:10px"><button class="btn sec sm" id="redeem">🎁 Redeem</button></div>
<p id="rmsg" style="min-height:1.2em"></p>
<p>Geser jari untuk bergerak, tembakan otomatis. Tiap 1000 skor dapat 10 koin. Musuh punya 5% peluang menjatuhkan koin (20 koin, 40 di Hard), boss pasti menjatuhkan 3 koin. Ability dipakai lewat tombol (atau Spasi/E); isi ulang dengan drop 🔋 dari musuh (chance kecil, boss pasti).</p>
</div></div>
<div class="ov" id="modes" style="display:none"><div class="card">
<h2>Pilih Mode</h2>
<button class="btn" id="mEasy">♾ Endless Easy</button>
<p>Mode biasa. Boss berdarah persentase dan muncul tiap kelipatan skor.</p>
<button class="btn" id="mHard" style="background:#d6405e">☠ Endless Hard</button>
<p>Darah musuh 10x lipat dan terus naik seiring waktu. Boss pertama 5.000 darah (x2 tiap boss), muncul di skor 1k, 2k, 4k, 8k dst. Koin drop 40.</p>
<button class="btn" id="mNight" style="background:#5a1fa8">💀 Nightmare</button>
<p>Darah musuh 30x lipat dan naik sangat cepat, musuh lebih cepat dan lebih sering menembak. Boss pertama 50.000 darah (x3 tiap boss). Koin drop 80.</p>
<button class="btn" id="mStory" style="background:#2a8a5a">📖 Story Mode (5 bab, pesawat khusus)</button>
<button class="btn" id="mBoss" style="background:#8a4a10">👹 Boss Only (boss terus-menerus)</button>
<button class="btn" id="mLb" style="background:#a01030">☠☠ Leaderboard (lebih susah)</button>
<button class="btn sec" id="mBack">← Kembali</button>
</div></div>
<div class="ov" id="shop" style="display:none"><div class="card">
<div class="top"><h2>🛒 Shop</h2><b id="coins"></b></div>
<div id="list"></div>
<button class="btn sec" id="back">← Kembali</button>
</div></div>
<div class="ov" id="gacha" style="display:none"><div class="card">
<div class="top"><h2>🎰 Gacha</h2><b id="gcoins"></b></div>
<p id="gboost"></p>
<p id="grates"></p>
<button class="btn buy" id="g1">Tarik x1 · 🪙 30</button>
<button class="btn buy" id="g10">Tarik x10 · 🪙 270</button>
<div id="gres"></div>
<button class="btn sec" id="gback">← Kembali</button>
</div></div>
<div class="ov" id="lgacha" style="display:none"><div class="card">
<div class="top"><h2>💎 Luxury Gacha</h2><b id="lcoins"></b></div>
<p id="lboost"></p><p id="lrates"></p>
<button class="btn buy" id="l1">Tarik x1 · 🪙 1.000</button>
<button class="btn buy" id="l10">Tarik x10 · 🪙 9.000</button>
<div id="lres"></div>
<button class="btn sec" id="lback">← Kembali</button>
</div></div>
<div class="ov" id="eshop" style="display:none"><div class="card">
<div class="top"><h2>👑 Elite Shop</h2><b id="ecoins"></b></div>
<p>Pesawat OP khusus. Terbuka setelah mencapai skor 10.000 di Nightmare.</p>
<div id="elist"></div>
<button class="btn sec" id="eback">← Kembali</button>
</div></div>
<div class="ov" id="upg" style="display:none"><div class="card">
<div class="top"><h2>⬆ Upgrade</h2><b id="ucoins"></b></div>
<p>Tingkatkan pesawat milikmu. Crit Damage tanpa batas (harga x2 terus). Evolusi (bentuk berubah + bonus) saat Crit Chance Lv10, Damage Lv20, atau Crit Damage Lv10 tercapai.</p>
<div id="ulist"></div>
<button class="btn sec" id="uback">← Kembali</button>
</div></div>
<div class="ov" id="lb" style="display:none"><div class="card">
<h2>🏆 Leaderboard</h2>
<p>Mode ☠☠ Leaderboard: skor ≥ 1.000 tercatat. Skor terbaik tiap pemain.</p><div style="display:flex;gap:6px;margin:6px 0"><button class="btn sm" id="lbt1">☠☠ Leaderboard</button><button class="btn sm" id="lbt2">👹 Boss Only</button></div><p id="lbst" style="font-size:.8rem"></p>
<div style="display:flex;gap:6px"><input id="lbname" maxlength="14" placeholder="Nama pemain" style="flex:1"><button class="btn sm" id="lbsave">Simpan</button></div>
<div id="lblist"></div>
<button class="btn sec" id="lbback">← Kembali</button>
</div></div>
<div class="ov" id="hangar" style="display:none"><div class="card">
<div class="top"><h2>🚀 Semua Pesawat</h2></div>
<div id="hlist"></div>
<button class="btn sec" id="hback">← Kembali</button>
</div></div>
<div class="ov" id="over" style="display:none"><div class="card">
<h1>Game Over</h1>
<p id="ot"></p>
<button class="btn" id="again">Main lagi</button>
<button class="btn sec" id="tomenu">Menu</button>
</div></div>
</div>
<script>
var cv=document.getElementById('c'),ctx=cv.getContext('2d'),W=360,H=600,S=null,state='menu',keys={};
var AC_MAX=3,GT=0,SPD_MAX=6,DMG_MAX=5,BUL_MAX=3,ac=null,muted=false,lastS={},gmode='easy',gspeed=1;
var SHIPS=[
{id:'std',name:'Starter',price:0,hp:3,dmg:1,fire:380,mode:'laser',ldmg:4,desc:'Pesawat standar. MAX: mode laser (damage 4).'},
{id:'fal',name:'Falcon',price:20,hp:3,dmg:2,fire:300,mode:'laser',ldmg:8,desc:'Damage dan kecepatan tembak awal lebih tinggi. MAX: laser damage 8.'},
{id:'aeg',name:'Aegis',price:60,hp:5,dmg:1,fire:340,mode:'orbit',desc:'Nyawa 5. MAX: 3 bilah orbit yang menebas musuh dan memblok peluru.'},
{id:'mis',name:'Missile',price:100,hp:4,dmg:2,fire:520,mode:'close',desc:'Rudal auto-aim, hanya menembak saat ada musuh. MAX: tembakan jarak dekat (damage 1, sangat cepat).'},
{id:'lan',name:'Lancer',price:120,hp:3,dmg:20,fire:1000,mode:'none',desc:'Laser dari awal (damage 20, tembak tiap 1 dtk), hanya saat ada musuh. Musuh bisa menjatuhkan 3 upgrade laser khusus.'},
{id:'nov',name:'Nova',price:90,hp:3,dmg:1,fire:400,mode:'nova',bul0:3,bmax:5,desc:'Tembakan menyebar 3 arah (sampai 5). MAX: ledakan peluru ke segala arah tiap 2,5 dtk.'},
{id:'car',name:'Carrier',price:180,hp:4,dmg:1,fire:450,mode:'none',desc:'Memanggil pesawat Starter pendamping dengan stat acak. Shield 10 HP, isi ulang tiap beberapa detik. Upgrade: pendamping, recharge, damage.'},
{id:'pha',name:'Phantom',price:250,hp:3,dmg:2,fire:420,mode:'phase',desc:'Peluru menembus semua musuh. MAX: fase kebal 2,5 dtk tiap 7 dtk.'}
];
var COL={std:['#6fd0ff','#1c4f8a'],fal:['#ffd84a','#8a5a00'],aeg:['#5de08a','#14663a'],mis:['#ff7a5c','#7a2418'],lan:['#b57bff','#4a2a8a'],nov:['#ff6bd5','#7a1f64'],car:['#8fe0d0','#1c6a5e'],pha:['#c8d0e0','#3a4258'],gla:['#9fe8ff','#2a6a8a'],sun:['#ffb347','#8a3a00'],rea:['#d6405e','#3a0a1a'],for:['#ffd84a','#7a5a00'],sto:['#8fa8ff','#2a2f7a']};
SHIPS.push(
{id:'gla',name:'Glacier',g:1,hp:4,dmg:2,fire:340,mode:'freeze',desc:'MAX: Zero Mutlak, membekukan semua musuh 2,5 dtk tiap 8 dtk.'},
{id:'sun',name:'Sunbird',g:1,hp:4,dmg:2,fire:360,mode:'sun',desc:'MAX: Matahari, ledakan ke seluruh layar (damage 6) tiap 6 dtk.'},
{id:'rea',name:'Reaper',g:1,hp:3,dmg:3,fire:380,mode:'rage',desc:'MAX: Amukan, damage +4 dan tembakan 30% lebih cepat.'},
{id:'for',name:'Fortune',g:1,hp:4,dmg:2,fire:360,mode:'gold',desc:'MAX: poin dari tiap musuh x2.'},
{id:'sto',name:'Storm',g:1,hp:4,dmg:2,fire:340,mode:'storm',desc:'MAX: tiap 3 dtk, 3 petir menyambar musuh acak (damage 6).'}
);

SHIPS.push(
{id:'com',ab:{t:'rapid',cd:11},name:'Comet',price:1100,hp:3,dmg:3,dstep:1,fire:300,mode:'over',desc:'Tembakan cepat, cocok untuk pemula. MAX: Overdrive, damage +50% dan tembakan 30% lebih cepat.'},
{id:'ran',ab:{t:'nova',cd:10},name:'Ranger',price:1250,hp:4,dmg:3,dstep:1,fire:360,bul0:2,bmax:4,mode:'multi',desc:'Mulai dengan 2 peluru (sampai 4). MAX: +2 peluru ekstra.'},
{id:'bul',ab:{t:'shield',cd:14,n:3},name:'Bulwark',price:1400,hp:6,dmg:5,dstep:2,fire:420,shd:3,mode:'heal',desc:'Nyawa 6 dan shield 3 di awal. MAX: pulihkan 1 nyawa tiap 10 dtk.'},
{id:'spa',ab:{t:'barrage',cd:10,n:6,k:2},name:'Sparrow',price:1600,hp:3,dmg:5,dstep:2,fire:330,homing:true,mode:'phase',desc:'Peluru mengejar musuh. MAX: fase kebal 2,5 dtk tiap 7 dtk.'},
{id:'jav',ab:{t:'laser',cd:11},name:'Javelin',price:1850,hp:3,dmg:3,dstep:1,fire:480,pierce:true,mode:'over',desc:'Tombak yang menembus semua musuh. MAX: Overdrive.'},
{id:'emb',ab:{t:'blast',cd:12},name:'Ember',price:2100,hp:4,dmg:7,dstep:2,fire:380,splash:40,mode:'sun',desc:'Peluru meledak kecil di sekitar target. MAX: Matahari, ledakan ke seluruh layar tiap 6 dtk.'},
{id:'was',ab:{t:'lightning',cd:9,n:5},name:'Wasp',price:2400,hp:3,dmg:6,dstep:2,fire:280,bul0:2,bmax:3,fan:0.1,mode:'storm',desc:'Sangat cepat, tembakan menyebar tipis. MAX: Badai, petir menyambar musuh acak.'},
{id:'see',ab:{t:'barrage',cd:9,n:8,k:1.5},name:'Seeker',price:2600,hp:4,dmg:20,fire:1000,mode:'none',desc:'Rudal auto-aim (damage 20, tembak tiap 1 dtk), hanya menembak saat ada musuh. Upgrade drop 5%: Lv1 dmg 15 · 0,4 dtk, Lv2 dmg 50 · 0,2 dtk, Lv3 dmg 150 · 0,15 dtk + ledakan.'},
{id:'van',ab:{t:'bomb',cd:12},name:'Vanguard',price:3000,hp:5,dmg:8,dstep:3,fire:400,bul0:2,bmax:4,mode:'bomb',desc:'Pesawat tempur seimbang. MAX: bom tiap 6 dtk menghapus peluru musuh dan melukai semua musuh.'},
{id:'vip',ab:{t:'overcharge',cd:12},name:'Viper',price:3500,hp:3,dmg:5,dstep:1,fire:350,crit:0.2,mode:'over',desc:'20% peluang tembakan kritis (damage x3). MAX: Overdrive.'},
{id:'tem',ab:{t:'lightning',cd:8,n:7},name:'Tempest',price:4200,hp:4,dmg:7,dstep:3,fire:340,bul0:3,bmax:5,fan:0.12,mode:'storm',desc:'Tembakan kipas 3 sampai 5 arah. MAX: Badai petir.'},
{id:'war',ab:{t:'invuln',cd:14},name:'Warden',price:5000,hp:7,dmg:14,dstep:5,fire:400,shd:5,shR:10,mode:'heal',desc:'Shield 5 yang isi ulang tiap 10 dtk. MAX: pulihkan 1 nyawa tiap 10 dtk.'},
{id:'pri',ab:{t:'laser',cd:10},name:'Prism',price:6000,hp:4,dmg:7,dstep:2,fire:330,pierce:true,homing:true,mode:'multi',desc:'Peluru menembus dan mengejar musuh. MAX: +2 peluru ekstra.'},
{id:'har',ab:{t:'blast',cd:11},name:'Harbinger',price:7500,hp:4,dmg:22,dstep:4,fire:420,splash:55,mode:'bomb',desc:'Peluru meledak area luas (50% damage). MAX: bom periodik.'},
{id:'ecl',ab:{t:'freeze',cd:12},name:'Eclipse',price:9500,hp:4,dmg:18,dstep:4,fire:360,pierce:true,crit:0.15,mode:'phase',desc:'Peluru menembus, 15% kritis. MAX: fase kebal berkala.'},
{id:'beh',ab:{t:'repair',cd:16},name:'Behemoth',price:12000,hp:8,dmg:22,dstep:5,fire:450,bul0:2,bmax:4,splash:40,shd:4,shR:12,mode:'heal',desc:'Tank bersenjata berat: nyawa 8, shield 4, peluru meledak. MAX: regenerasi nyawa.'},
{id:'val',ab:{t:'barrage',cd:8,n:10,k:2},name:'Valkyrie',price:15000,hp:5,dmg:13,dstep:3,fire:300,bul0:2,bmax:4,homing:true,mode:'over',desc:'Peluru ganda yang mengejar musuh dengan tembakan cepat. MAX: Overdrive.'},
{id:'obs',ab:{t:'bomb',cd:10},name:'Obsidian',price:19000,hp:5,dmg:28,dstep:6,fire:340,pierce:true,crit:0.25,mode:'bomb',desc:'Menembus dan 25% kritis. MAX: bom periodik.'},
{id:'aur',ab:{t:'freeze',cd:10},name:'Aurora',price:24000,hp:6,dmg:30,dstep:6,fire:320,bul0:3,bmax:5,fan:0.1,pierce:true,homing:true,mode:'freeze',desc:'Kipas peluru yang menembus dan mengejar. MAX: Zero Mutlak, membekukan musuh.'},
{id:'tyr',ab:{t:'blast',cd:9},name:'Tyrant',price:32000,hp:8,dmg:63,dstep:11,fire:380,splash:60,crit:0.2,shd:5,shR:8,mode:'sun',desc:'Ledakan besar, kritis 20%, shield 5 isi ulang cepat. MAX: Matahari.'},
{id:'sin',ab:{t:'blackhole',cd:12},name:'Singularity',price:45000,hp:6,dmg:15,dstep:3,fire:280,bul0:3,bmax:5,fan:0.08,pierce:true,homing:true,crit:0.3,mode:'over',desc:'Pesawat pamungkas: tiga peluru menembus, mengejar, 30% kritis. MAX: Overdrive.'}
);
COL.com=['#7fe8ff','#17508a'];COL.ran=['#9bf06a','#2a6a1c'];COL.bul=['#c7a46a','#5a4020'];COL.spa=['#ffe28a','#8a6a1a'];COL.jav=['#e8f4ff','#3a5a8a'];COL.emb=['#ff9a4a','#8a2a10'];COL.was=['#f0e24a','#5a5a10'];COL.see=['#ff5ac8','#5a1a6a'];
COL.van=['#6aa8ff','#1a2f7a'];COL.vip=['#7aff9a','#0a5a2a'];COL.tem=['#b8a0ff','#35247a'];COL.war=['#8ad0ff','#1a4a6a'];COL.pri=['#ff9bf0','#6a1a6a'];COL.har=['#ff6a4a','#6a1408'];
COL.ecl=['#9a8aff','#1a1038'];COL.beh=['#a0b0c0','#2a3a4a'];COL.val=['#ffd070','#8a3a1a'];COL.obs=['#6a7a9a','#0a0f1a'];COL.aur=['#7affd8','#1a6a8a'];COL.tyr=['#ff5a5a','#5a0a0a'];COL.sin=['#d0a0ff','#12062a'];
var PL={
com:{a:'s',h:[[0,-22],[5,-8],[10,2],[20,16],[8,12],[0,18]]},
ran:{a:'p',h:[[0,-20],[8,-8],[10,4],[18,14],[10,16],[0,12]]},
bul:{a:'c',h:[[0,-16],[12,-12],[18,0],[16,14],[8,18],[0,16]]},
spa:{a:'s',h:[[0,-22],[4,-6],[20,-10],[14,6],[6,10],[0,18]]},
jav:{a:'s',h:[[0,-28],[3,-10],[8,4],[14,16],[4,12],[0,18]]},
emb:{a:'c',h:[[0,-20],[10,-10],[14,2],[20,12],[8,10],[0,18]]},
was:{a:'s',h:[[0,-20],[6,-10],[22,-4],[10,4],[8,14],[0,10]]},
see:{a:'m',h:[[0,-22],[7,-8],[9,6],[20,14],[8,14],[0,18]]},
van:{a:'p',h:[[0,-24],[8,-12],[10,0],[22,10],[20,16],[8,12],[0,16]]},
vip:{a:'s',h:[[0,-26],[5,-12],[18,-2],[8,6],[12,16],[0,10]]},
tem:{a:'c',h:[[0,-18],[10,-14],[20,-6],[14,6],[18,14],[6,10],[0,16]]},
war:{a:'p',h:[[0,-18],[14,-10],[20,2],[14,16],[0,20]]},
pri:{a:'c',h:[[0,-24],[10,-6],[16,6],[8,18],[0,12]]},
har:{a:'m',h:[[0,-22],[8,-14],[24,-2],[22,14],[10,10],[0,18]]},
ecl:{a:'s',h:[[0,-24],[6,-10],[20,0],[10,6],[16,18],[0,10]]},
beh:{a:'p',h:[[0,-18],[16,-14],[24,0],[20,16],[8,18],[0,14]]},
val:{a:'s',h:[[0,-22],[4,-12],[12,-16],[22,-2],[10,4],[6,18],[0,12]]},
obs:{a:'c',h:[[0,-26],[8,-8],[14,-12],[12,6],[18,16],[0,12]]},
aur:{a:'s',h:[[0,-24],[6,-12],[20,-18],[16,0],[22,14],[8,10],[0,18]]},
tyr:{a:'m',h:[[0,-20],[12,-16],[24,-8],[20,8],[14,18],[0,14]]},
sin:{a:'c',h:[[0,-26],[6,-14],[18,-14],[24,0],[14,8],[18,18],[0,12]]}
};
var SX={
std:{sp:'Mode laser MAX bisa mendapat drop Ledakan dan Laser Ganda.',dr:{s:.15,d:.10,b:.05,e:.04,l:.01}},
fal:{sp:'Damage dan kecepatan tembak awal lebih tinggi; laser MAX damage 8.',dr:{s:.12,d:.08,b:.05,e:.04,l:.01}},
aeg:{sp:'Nyawa terbanyak (5) dan bilah orbit yang memblok peluru musuh.',dr:{s:.15,d:.10,b:.06}},
mis:{sp:'Rudal auto-aim yang hanya menembak saat ada musuh; MAX menambah tembakan jarak dekat.',dr:{s:.12,d:.10,b:.07}},
lan:{sp:'Laser sejak 
