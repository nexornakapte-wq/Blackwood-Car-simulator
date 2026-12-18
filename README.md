<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Blackwood Car Simulator 0.6.1</title>
<style>
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#080d12;color:#f4f5f6;font-family:system-ui,Arial;touch-action:none;-webkit-tap-highlight-color:transparent}
#app{height:100%;display:flex;flex-direction:column;background:#080d12}
header{height:46px;flex:none;display:flex;align-items:center;justify-content:space-between;padding:0 14px;border-bottom:1px solid #293541;background:#0b1118;z-index:5}
.logo{font-weight:900;font-size:13px;letter-spacing:1.5px}.logo span{color:#f0ad3d}
.money{font-weight:800;color:#9ee6a8;font-size:15px}
#scene{position:relative;flex:1;min-height:0;overflow:hidden;background:#101820;display:flex;align-items:center;justify-content:center}
canvas{display:block;width:100%;height:100%;image-rendering:pixelated}
.panel{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:min(92%,440px);max-height:94%;overflow:auto;background:linear-gradient(145deg,rgba(15,24,32,.98),rgba(8,13,19,.98));border:1px solid #59636b;border-top:3px solid #e5a63e;padding:16px;box-shadow:0 18px 55px #000b;z-index:10}
h1{font-size:21px;margin:0 0 6px;font-weight:900}
p{color:#b8c3ce;font-size:12.5px;line-height:1.4;margin:6px 0}
.eyebrow{font-size:10px;font-weight:800;letter-spacing:3px;color:#e9aa42;margin-bottom:6px}
#menu h1{font-size:clamp(24px,7vw,34px);line-height:1.05}
#menu h1 span{color:#e8a43b}
.tagline{color:#aeb9c3;font-size:12px;letter-spacing:1px;margin:6px 0 12px}
.menu-car{height:62px;margin:0 0 12px;background:linear-gradient(#17242b,#101920);border:1px solid #34434d;display:grid;place-items:center}
.menu-car b{font-size:36px;filter:drop-shadow(0 6px 3px #000)}
button{border:1px solid transparent;border-radius:3px;padding:11px 10px;font-weight:800;letter-spacing:.4px;background:#e7a83d;color:#111820;font-size:13px;cursor:pointer;touch-action:manipulation;-webkit-tap-highlight-color:transparent;user-select:none;font-family:inherit}
button:active,button.is-pressed{background:#ffd16d!important;color:#111!important;border-color:#fff!important;transform:scale(.97);box-shadow:0 0 0 2px #e7a83d66}
button.secondary{background:#1a2731;border-color:#465560;color:#e8edf0}
.menu-buttons,.grid2{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.menu-buttons{grid-template-columns:1fr}
.full{grid-column:1/-1}
.hidden{display:none!important}
.shop-btn{display:flex;flex-direction:column;align-items:flex-start;gap:2px;text-align:left;padding:9px}
.shop-btn b{font-size:12px}
.shop-btn small{color:#9fb0bd;font-size:10px;font-weight:600}
.shop-btn span{color:#f0c268;font-size:11px;margin-top:2px}
#bottom{flex:none;padding:6px 9px 8px;background:#0b1118;border-top:1px solid #293541}
#status{display:flex;justify-content:space-between;gap:4px;flex-wrap:wrap;font-size:11px;font-weight:800;color:#d7e0e8;margin-bottom:4px}
.bars{display:grid;grid-template-columns:1fr 1fr;gap:6px;margin-bottom:5px}
.bars small{display:block;font-size:8.5px;letter-spacing:1px;color:#8fa0ae;margin-bottom:2px;font-weight:700}
.bar{height:6px;background:#29343d;border-radius:5px;overflow:hidden}
.bar i{display:block;height:100%;width:100%;background:#8bd38d}
.bar.blue i{background:#58c6ff}
.controls{display:flex;justify-content:space-between;align-items:center;gap:7px}
.pad,.pedals{display:flex;gap:6px}
.ctrl{width:54px;height:46px;border-radius:4px;background:#1d2a35;color:white;border:1px solid #526170;font-size:17px;touch-action:none;padding:3px;user-select:none}
.ctrl.gas{background:#e7a83d;color:#111820;border-color:#ffd16d}
.pedals .ctrl{width:60px;font-size:11px;font-weight:900}
.extra{display:flex;gap:4px;margin-top:5px}
.extra .ctrl{flex:1;min-width:0;height:32px;font-size:9.5px;padding:2px;font-weight:800}
#hint{font-size:9.5px;color:#8996a3;text-align:center;margin-top:4px}
#err{display:none;position:fixed;left:6px;right:6px;top:6px;z-index:99;background:#3a1111;border:1px solid #ff6b6b;color:#ffd6d6;font:11px monospace;padding:8px;white-space:pre-wrap}
@media(max-height:640px){header{height:40px}.ctrl{height:39px;width:46px}.pedals .ctrl{width:52px}.panel{padding:12px}.extra .ctrl{height:28px}}
</style>
</head>
<body>
<div id="err"></div>
<div id="app">
<header><div class="logo">BLACKWOOD <span>GARAGE</span></div><div class="money" id="money">$ 2,500</div></header>
<div id="scene">
<canvas id="game" width="420" height="640"></canvas>

<div class="panel" id="menu">
 <div class="eyebrow">PIXEL DRIVING EXPERIENCE</div>
 <h1>BLACKWOOD<br><span>CAR SIMULATOR</span></h1>
 <div class="tagline">BUILD IT · FIX IT · DRIVE IT</div>
 <div class="menu-car"><b>🚘</b></div>
 <div class="menu-buttons">
  <button id="newGame">НОВАЯ ИГРА　›</button>
  <button class="secondary" id="continueBtn">ПРОДОЛЖИТЬ　›</button>
  <button class="secondary" id="openGarage">BLACKWOOD GARAGE</button>
 </div>
 <p>Версия 0.6.1 · мобильная сборка · прогресс сохраняется</p>
</div>

<div class="panel hidden" id="garage">
 <h1>BLACKWOOD GARAGE</h1>
 <p id="carInfo">Volkswagen Passat B5+ · Седан · 190 км/ч</p>
 <div class="grid2">
  <button id="driveBtn" class="full">ВЫЕХАТЬ НА ДОРОГУ</button>
  <button id="repairBtn" class="secondary">РЕМОНТ $500</button>
  <button id="refuelBtn" class="secondary">БЕНЗИН $250</button>
  <button id="paintBtn" class="secondary">СМЕНИТЬ ЦВЕТ $200</button>
  <button id="tuneBtn" class="secondary">ТЮНИНГ</button>
  <button id="buyCarBtn" class="secondary full">МАГАЗИН АВТОМОБИЛЕЙ</button>
  <button id="missionBtn" class="secondary">ЗАКАЗ: ДОСТАВКА</button>
  <button id="backBtn" class="secondary">В МЕНЮ</button>
 </div>
 <p id="garageMsg">Состояние автомобиля: отличное</p>
</div>

<div class="panel hidden" id="tuning">
 <h1>ТЮНИНГ</h1>
 <p id="tuneInfo">Улучшай характеристики своей машины</p>
 <div class="grid2" id="tuneList"></div>
 <button id="tuneBack" class="secondary full" style="margin-top:8px;width:100%">НАЗАД В ГАРАЖ</button>
</div>

<div class="panel hidden" id="shop">
 <h1>АВТОСАЛОН</h1>
 <p>Покупай машины с разными характеристиками</p>
 <div id="shopList" class="grid2"></div>
 <p id="shopMsg"></p>
 <button id="shopBack" class="secondary full" style="margin-top:4px;width:100%">НАЗАД В ГАРАЖ</button>
</div>

<div class="panel hidden" id="pause">
 <h1>ПАУЗА</h1>
 <p>Поездка приостановлена</p>
 <div class="grid2">
  <button id="resumeBtn">ПРОДОЛЖИТЬ</button>
  <button id="pauseGarage" class="secondary">В ГАРАЖ</button>
  <button id="weatherBtn" class="secondary">ПОГОДА: СУХО</button>
  <button id="daynightBtn" class="secondary">ВРЕМЯ: ДЕНЬ</button>
  <button id="soundBtn" class="secondary full">ЗВУК: ВКЛ</button>
 </div>
</div>
</div>

<div id="bottom" class="hidden">
 <div id="status">
  <span id="speed">0 км/ч</span>
  <span id="rpm">850 RPM</span>
  <span id="gear">ПЕРЕД. N</span>
  <span id="condition">Кузов 100%</span>
 </div>
 <div class="bars">
  <div><small>ТОПЛИВО</small><div class="bar"><i id="fuelBar"></i></div></div>
  <div><small>НИТРО</small><div class="bar blue"><i id="nitroBar"></i></div></div>
 </div>
 <div class="controls">
  <div class="pad">
   <button class="ctrl" data-control="left">◀</button>
   <button class="ctrl" data-control="right">▶</button>
  </div>
  <div class="pedals">
   <button class="ctrl" data-control="brake">ТОРМОЗ</button>
   <button class="ctrl gas" data-control="gas">ГАЗ</button>
  </div>
 </div>
 <div class="extra">
  <button class="ctrl" data-control="handbrake">РУЧНИК</button>
  <button class="ctrl" data-control="nitro">N₂O</button>
  <button class="ctrl" id="lightsBtn">ФАРЫ</button>
  <button class="ctrl" id="hornBtn">ГУДОК</button>
  <button class="ctrl" id="pauseBtn">ПАУЗА</button>
 </div>
 <div id="hint">WASD / стрелки · L фары · H гудок · P пауза · объезжай трафик</div>
</div>
</div>

<script>
(function(){
'use strict';
var $ = function(id){ return document.getElementById(id); };
var canvas = $('game');
var g = canvas.getContext('2d');
g.imageSmoothingEnabled = false;

var COLORS = ['#d8dce0','#315b9a','#a83c35','#252a30','#477b55','#d5b15d','#c96f2e','#7d5a9e'];
var CARS = [
 {name:'Volkswagen Passat B5+',cls:'Седан',price:0,max:190,acc:105,handling:1,fuel:1,cargo:1,color:0},
 {name:'City Hatchback',cls:'Хэтчбек',price:3500,max:160,acc:102,handling:1.18,fuel:0.78,cargo:1,color:1},
 {name:'Blackwood SUV',cls:'Внедорожник',price:7500,max:175,acc:88,handling:0.86,fuel:1.28,cargo:1.15,color:4},
 {name:'Sport Coupe',cls:'Спорткар',price:12000,max:250,acc:160,handling:1.12,fuel:1.45,cargo:1,color:2},
 {name:'Cargo Van',cls:'Фургон',price:5000,max:150,acc:82,handling:0.9,fuel:1.15,cargo:1.3,color:5}
];
var UPGRADES = [
 {key:'engine',name:'Двигатель',desc:'+15% мощности',base:800},
 {key:'tires',name:'Шины',desc:'+12% управляемости',base:500},
 {key:'brakes',name:'Тормоза',desc:'+16% торможения',base:450},
 {key:'tank',name:'Топливная система',desc:'−9% расхода',base:550},
 {key:'armor',name:'Броня кузова',desc:'−12% урона',base:700}
];
var MAX_UPG = 3;
var SAVE_KEY = 'bwcar_save_v6';

function num(v,d){ v = Number(v); return isFinite(v) ? v : d; }
function clamp(v,a,b){ return Math.max(a, Math.min(b, v)); }

function defaultState(){
 return {
  money:2500, condition:100, fuel:100, nitro:100,
  car:0, owned:[0],
  paint:CARS.map(function(c){ return c.color; }),
  upg:{engine:0,tires:0,brakes:0,tank:0,armor:0},
  mission:null, lights:false, night:false, rain:false, sound:true, odo:0
 };
}
var state = defaultState();

var W = 420, H = 640, carScreenY = 450;
var ROAD_L = 56, ROAD_R = 364, ROAD_W = 308;
var LANES = [125,210,295];
var PX_PER_M = 6.2;
var KMH_TO_PX = PX_PER_M / 3.6;

var scene = 'menu', paused = false;
var car = {x:210, a:-Math.PI/2, v:0, lean:0};
var keys = {left:false,right:false,gas:false,brake:false,handbrake:false,nitro:false};
var traffic = [], particles = [], shake = 0, banner = null;
var time = 0, roadScroll = 0, spawnTimer = 1;
var fuelWarned = false, nitroActive = false, rpmNow = 850;
var last = performance.now(), accTime = 0;

function activeCar(){ return CARS[state.car] || CARS[0]; }
function carColor(){ return COLORS[(state.paint[state.car] || 0) % COLORS.length]; }
function repairCost(){ return Math.max(40, Math.round((100 - state.condition) * 6)); }
function fuelCost(){ return Math.max(25, Math.round((100 - state.fuel) * 2.6)); }

function showError(e){
 var box = $('err');
 if(!box) return;
 box.style.display = 'block';
 box.textContent = 'ОШИБКА: ' + (e && e.message ? e.message : e);
}

// ---------- SAVE / LOAD ----------
function save(){
 try{ localStorage.setItem(SAVE_KEY, JSON.stringify(state)); }catch(e){}
}
function load(){
 var raw = null;
 try{ raw = localStorage.getItem(SAVE_KEY) || localStorage.getItem('bwcar_save_v5'); }catch(e){ return; }
 if(!raw) return;
 var s = null;
 try{ s = JSON.parse(raw); }catch(e){ return; }
 if(!s || typeof s !== 'object') return;

 var st = defaultState();
 st.money = Math.max(0, num(s.money, 2500));
 st.condition = clamp(num(s.condition, 100), 0, 100);
 st.fuel = clamp(num(s.fuel, 100), 0, 100);
 st.nitro = clamp(num(s.nitro, 100), 0, 100);
 st.odo = Math.max(0, num(s.odo, 0));
 st.car = (typeof s.car === 'number' && CARS[s.car]) ? s.car : 0;

 st.owned = [0];
 if(Array.isArray(s.owned)){
  for(var i=0;i<s.owned.length;i++){
   var idx = s.owned[i];
   if(typeof idx === 'number' && CARS[idx] && st.owned.indexOf(idx) < 0) st.owned.push(idx);
  }
 }
 if(st.owned.indexOf(0) < 0) st.owned.unshift(0);

 st.paint = CARS.map(function(c){ return c.color; });
 if(typeof s.paint === 'number') st.paint[0] = s.paint;
 else if(Array.isArray(s.paint)){
  for(var j=0;j<s.paint.length && j<st.paint.length;j++){
   if(typeof s.paint[j] === 'number') st.paint[j] = s.paint[j];
  }
 }

 st.upg = {engine:0,tires:0,brakes:0,tank:0,armor:0};
 if(s.upg && typeof s.upg === 'object'){
  for(var k in st.upg){
   if(Object.prototype.hasOwnProperty.call(st.upg,k)){
    st.upg[k] = clamp(num(s.upg[k],0), 0, MAX_UPG);
   }
  }
 }else if(typeof s.engine === 'number'){
  st.upg.engine = clamp(num(s.engine,0), 0, MAX_UPG);
 }

 if(s.mission && typeof s.mission === 'object' &&
    isFinite(s.mission.rem) && isFinite(s.mission.time) &&
    isFinite(s.mission.timeLimit) && isFinite(s.mission.reward)){
  st.mission = {
   rem: Math.max(0, num(s.mission.rem,0)),
   time: Math.max(0, num(s.mission.time,0)),
   timeLimit: Math.max(1, num(s.mission.timeLimit,1)),
   reward: Math.max(0, num(s.mission.reward,0))
  };
 }

 st.lights = !!s.lights;
 st.night = !!s.night;
 st.rain = !!s.rain;
 if(typeof s.sound === 'boolean') st.sound = s.sound;

 state = st;
}

// ---------- UI ----------
function updateUI(){
 var spec = activeCar();
 $('money').textContent = '$ ' + Math.floor(state.money).toLocaleString('en-US');
 $('condition').textContent = 'Кузов ' + Math.round(state.condition) + '%';
 $('fuelBar').style.width = state.fuel + '%';
 $('nitroBar').style.width = state.nitro + '%';
 $('carInfo').textContent = spec.name + ' · ' + spec.cls + ' · ' + spec.max + ' км/ч · пробег ' + state.odo.toFixed(1) + ' км';

 $('repairBtn').textContent = state.condition >= 99.5 ? 'РЕМОНТ НЕ НУЖЕН' : ('РЕМОНТ $' + repairCost());
 $('refuelBtn').textContent = state.fuel >= 99.5 ? 'БАК ПОЛНЫЙ' : ('БЕНЗИН $' + fuelCost());
 $('missionBtn').textContent = state.mission ? ('ЗАКАЗ: ' + Math.max(0, Math.round(state.mission.rem)) + ' м') : 'ЗАКАЗ: ДОСТАВКА';
 $('weatherBtn').textContent = 'ПОГОДА: ' + (state.rain ? 'ДОЖДЬ' : 'СУХО');
 $('daynightBtn').textContent = 'ВРЕМЯ: ' + (state.night ? 'НОЧЬ' : 'ДЕНЬ');
 $('soundBtn').textContent = 'ЗВУК: ' + (state.sound ? 'ВКЛ' : 'ВЫКЛ');
 $('lightsBtn').classList.toggle('is-pressed', state.lights);
}
function message(s){ $('garageMsg').textContent = s; }

// ---------- AUDIO ----------
var audio = {
 ac:null, osc:null, gain:null, filter:null,
 init:function(){
  if(this.ac) return;
  try{
   var AC = window.AudioContext || window.webkitAudioContext;
   if(!AC) return;
   this.ac = new AC();
   var o = this.ac.createOscillator();
   o.type = 'sawtooth';
   o.frequency.value = 50;
   var f = this.ac.createBiquadFilter();
   f.type = 'lowpass';
   f.frequency.value = 400;
   var gn = this.ac.createGain();
   gn.gain.value = 0;
   o.connect(f); f.connect(gn); gn.connect(this.ac.destination);
   o.start();
   this.osc = o; this.filter = f; this.gain = gn;
  }catch(e){ this.ac = null; }
 },
 resume:function(){
  try{ if(this.ac && this.ac.state === 'suspended') this.ac.resume(); }catch(e){}
 },
 silence:function(){
  try{ if(this.gain) this.gain.gain.value = 0; }catch(e){}
 },
 engine:function(rpm, throttle, nit){
  if(!this.ac || !this.osc) return;
  try{
   var on = state.sound && scene === 'drive' && !paused;
   var f = 32 + (rpm / 7000) * 150 + (nit ? 25 : 0);
   this.osc.frequency.value = f;
   this.filter.frequency.value = 300 + rpm * 0.12 + throttle * 250;
   this.gain.gain.value = on ? (0.012 + throttle * 0.022 + (nit ? 0.01 : 0)) : 0;
  }catch(e){}
 },
 horn:function(){
  if(!state.sound) return;
  this.init(); this.resume();
  if(!this.ac) return;
  try{
   var t = this.ac.currentTime;
   var freqs = [220,277];
   for(var i=0;i<freqs.length;i++){
    var o = this.ac.createOscillator();
    var gn = this.ac.createGain();
    o.type = 'square';
    o.frequency.value = freqs[i];
    gn.gain.setValueAtTime(0.0001, t);
    gn.gain.exponentialRampToValueAtTime(0.06, t + 0.01);
    gn.gain.exponentialRampToValueAtTime(0.0001, t + 0.28);
    o.connect(gn); gn.connect(this.ac.destination);
    o.start(t); o.stop(t + 0.3);
   }
  }catch(e){}
 },
 crash:function(power){
  if(!state.sound) return;
  this.init(); this.resume();
  if(!this.ac) return;
  try{
   var dur = 0.18 + Math.min(0.25, power * 0.004);
   var buf = this.ac.createBuffer(1, Math.floor(this.ac.sampleRate * dur), this.ac.sampleRate);
   var d = buf.getChannelData(0);
   for(var i=0;i<d.length;i++) d[i] = (Math.random() * 2 - 1) * (1 - i / d.length);
   var src = this.ac.createBufferSource();
   src.buffer = buf;
   var f = this.ac.createBiquadFilter();
   f.type = 'lowpass'; f.frequency.value = 600 + power * 15;
   var gn = this.ac.createGain();
   gn.gain.value = Math.min(0.28, 0.08 + power * 0.004);
   src.connect(f); f.connect(gn); gn.connect(this.ac.destination);
   src.start();
  }catch(e){}
 },
 chime:function(ok){
  if(!state.sound) return;
  this.init(); this.resume();
  if(!this.ac) return;
  try{
   var t = this.ac.currentTime;
   var notes = ok ? [523,659,784] : [330,247];
   for(var i=0;i<notes.length;i++){
    var o = this.ac.createOscillator();
    var gn = this.ac.createGain();
    o.type = 'triangle';
    o.frequency.value = notes[i];
    gn.gain.setValueAtTime(0.0001, t + i * 0.11);
    gn.gain.exponentialRampToValueAtTime(0.07, t + i * 0.11 + 0.02);
    gn.gain.exponentialRampToValueAtTime(0.0001, t + i * 0.11 + 0.3);
    o.connect(gn); gn.connect(this.ac.destination);
    o.start(t + i * 0.11); o.stop(t + i * 0.11 + 0.32);
   }
  }catch(e){}
 }
};

// ---------- DRAW ----------
function rect(x,y,w,h,c){
 g.fillStyle = c;
 g.fillRect(Math.round(x), Math.round(y), Math.round(w), Math.round(h));
}
function txt(s,x,y,c,size,align){
 g.fillStyle = c || '#fff';
 g.font = (size || 10) + 'px monospace';
 g.textAlign = align || 'left';
 g.fillText(s, Math.round(x), Math.round(y));
 g.textAlign = 'left';
}
function repeatY(base, spacing, fn){
 var off = ((base + roadScroll) % spacing + spacing) % spacing;
 for(var y = off - spacing; y < H + spacing; y += spacing) fn(y);
}

function drawCar(x,y,a,color,scale,damage){
 g.save();
 g.translate(x,y);
 g.rotate(a);
 g.scale(scale,scale);
 g.fillStyle = 'rgba(0,0,0,.28)';
 g.fillRect(-14,-9,28,18);
 g.fillStyle = '#14181c';
 g.fillRect(-11,-12,7,5); g.fillRect(5,-12,7,5);
 g.fillRect(-11,8,7,5); g.fillRect(5,8,7,5);
 g.fillStyle = color || '#d8dce0';
 g.fillRect(-14,-8,29,16);
 g.fillRect(-11,-10,23,20);
 g.fillStyle = 'rgba(0,0,0,.18)';
 g.fillRect(-14,3,29,5);
 g.fillStyle = '#2a3d4d';
 g.fillRect(-7,-6,10,12);
 g.fillStyle = '#84aec0';
 g.fillRect(-5,-5,7,10);
 g.fillStyle = '#fff2b0';
 g.fillRect(11,-6,3,4); g.fillRect(11,2,3,4);
 g.fillStyle = '#d94b43';
 g.fillRect(-15,-6,2,4); g.fillRect(-15,2,2,4);
 if(damage < 75){
  g.fillStyle = '#b8c0c4';
  g.fillRect(-8,-7,4,2); g.fillRect(3,5,5,2);
 }
 if(damage < 35){
  g.strokeStyle = '#d9e4e8'; g.lineWidth = 1;
  g.beginPath(); g.moveTo(-5,-6); g.lineTo(1,0); g.lineTo(-2,6); g.stroke();
 }
 g.restore();
}

function drawTree(x,y,night){
 rect(x-2,y+6,4,9, night ? '#3b2f22' : '#5a4632');
 rect(x-8,y-4,16,12, night ? '#1f3d26' : '#2f5b33');
 rect(x-5,y-8,10,8, night ? '#26492d' : '#3a6b3d');
}
function drawHouse(x,y,night){
 var w = 44, h = 36;
 rect(x,y,w,h, night ? '#3a403f' : '#8a8372');
 rect(x-3,y-6,w+6,8, night ? '#42342c' : '#6b4a3a');
 rect(x+6,y+8,9,9, night ? '#f0d27a' : '#5e7684');
 rect(x+w-17,y+8,9,9, night ? '#f0d27a' : '#5e7684');
 rect(x+w/2-4,y+h-13,8,13, night ? '#2c2620' : '#5a4632');
}
function drawLamp(x,y,night){
 rect(x-1,y,2,24,'#39424a');
 rect(x-5,y-3,10,4,'#5f6a72');
 if(night){
  var grd = g.createRadialGradient(x,y+2,2,x,y+2,44);
  grd.addColorStop(0,'rgba(255,225,150,.35)');
  grd.addColorStop(1,'rgba(255,225,150,0)');
  g.fillStyle = grd;
  g.beginPath(); g.arc(x,y+2,44,0,6.283); g.fill();
  rect(x-3,y-2,6,3,'#ffe9a8');
 }
}

function drawMissionMarker(){
 var m = state.mission;
 if(!m) return;
 var ty = carScreenY - m.rem * PX_PER_M;
 if(ty < -30 || ty > H + 30) return;
 var pulse = 0.5 + 0.5 * Math.sin(time * 6);
 rect(ROAD_L+2, ty-18, ROAD_W-4, 36, 'rgba(120,235,150,' + (0.16 + 0.14*pulse) + ')');
 g.strokeStyle = 'rgba(160,250,185,.9)';
 g.lineWidth = 2;
 g.strokeRect(ROAD_L+4, ty-18, ROAD_W-8, 36);
 var cells = 10, cw = (ROAD_W - 28) / cells;
 for(var i=0;i<cells;i++){
  g.fillStyle = i % 2 ? '#d9f7e0' : '#2c7a48';
  g.fillRect(ROAD_L+14+i*cw, ty-18, cw, 5);
  g.fillRect(ROAD_L+14+i*cw, ty+13, cw, 5);
 }
 txt('ЦЕЛЬ', W/2, ty+4, '#e6fff0', 10, 'center');
}

function drawParticles(){
 for(var i=0;i<particles.length;i++){
  var p = particles[i];
  var a = clamp(p.life / p.max, 0, 1);
  if(p.type === 'spark'){
   rect(p.x, p.y, 2, 2, 'rgba(255,200,90,' + a + ')');
  }else if(p.type === 'nitro'){
   rect(p.x-2, p.y, 4, 7, 'rgba(110,210,255,' + (a*0.9) + ')');
  }else{
   g.fillStyle = 'rgba(175,180,185,' + (a*0.32) + ')';
   g.beginPath();
   g.arc(p.x, p.y, p.size * (1.5 - a*0.6), 0, 6.283);
   g.fill();
  }
 }
}

function drawWorld(){
 var night = state.night;
 g.save();
 if(shake > 0.2){
  g.translate((Math.random()-0.5)*shake, (Math.random()-0.5)*shake);
 }

 rect(0,0,W,H, night ? '#1b2a23' : '#4f7248');

 repeatY(0,52,function(y){
  rect(0,y+8,ROAD_L-4,20, night ? '#22352b' : '#456940');
  rect(ROAD_R+4,y+30,W-ROAD_R-4,20, night ? '#22352b' : '#456940');
 });
 repeatY(12,96,function(y){
  drawTree(18,y,night); drawTree(36,y+46,night);
  drawTree(W-18,y+24,night); drawTree(W-36,y+70,night);
 });
 repeatY(30,280,function(y){
  drawHouse(2,y,night);
  drawHouse(W-46,y+140,night);
 });
 repeatY(0,190,function(y){
  drawLamp(ROAD_L-10,y,night);
  drawLamp(ROAD_R+10,y+95,night);
 });

 rect(ROAD_L-8,0,8,H, night ? '#8d886f' : '#d2c9a8');
 rect(ROAD_R,0,8,H, night ? '#8d886f' : '#d2c9a8');
 rect(ROAD_L,0,ROAD_W,H, night ? '#33383c' : '#4b5155');

 repeatY(5,130,function(y){
  rect(ROAD_L+16,y,ROAD_W-32,4, night ? '#2e3336' : '#52585c');
  rect(ROAD_L+30,y+62,ROAD_W-60,3, night ? '#2f3437' : '#50565a');
 });

 rect(ROAD_L+5,0,3,H,'rgba(230,225,200,.5)');
 rect(ROAD_R-8,0,3,H,'rgba(230,225,200,.5)');

 var per = 54;
 var off = ((roadScroll % per) + per) % per;
 for(var y = off - per; y < H + per; y += per){
  rect(166,y,4,26,'#d9cf8e');
  rect(251,y+27,3,22,'#c9cdc7');
 }

 for(var i=0;i<traffic.length;i++){
  var t = traffic[i];
  drawCar(t.x,t.y,t.angle,t.color,t.scale,100);
 }

 if(night) rect(0,0,W,H,'rgba(8,16,40,.32)');

 drawMissionMarker();

 if(state.lights){
  var gy = carScreenY - 16;
  var alpha = night ? 0.34 : 0.10;
  var grad = g.createLinearGradient(0,gy,0,gy-190);
  grad.addColorStop(0,'rgba(255,236,170,' + alpha + ')');
  grad.addColorStop(1,'rgba(255,236,170,0)');
  g.fillStyle = grad;
  g.beginPath();
  g.moveTo(car.x-10, gy);
  g.lineTo(car.x-52, gy-190);
  g.lineTo(car.x+52, gy-190);
  g.lineTo(car.x+10, gy);
  g.closePath();
  g.fill();
 }

 drawParticles();
 drawCar(car.x, carScreenY, car.a, carColor(), 1.35, state.condition);

 if(state.rain){
  g.strokeStyle = 'rgba(185,210,235,.32)';
  g.lineWidth = 1;
  for(var r=0;r<44;r++){
   var rx = (r*97 + time*130) % W;
   var ry = (r*53 + time*390) % H;
   g.beginPath(); g.moveTo(rx,ry); g.lineTo(rx-5,ry+11); g.stroke();
  }
  rect(0,0,W,H,'rgba(25,45,65,.14)');
 }

 g.restore();

 drawMinimap();
 drawMissionHUD();
 drawBanner();
}

function drawMinimap(){
 var x = 8, y = 8, w = 52, h = 82;
 rect(x,y,w,h,'rgba(10,16,22,.85)');
 g.strokeStyle = '#3b4a55';
 g.lineWidth = 1;
 g.strokeRect(x+0.5,y+0.5,w-1,h-1);
 rect(x+w/2-8,y+5,16,h-10,'#4b5155');
 for(var i=0;i<6;i++) rect(x+w/2-0.5, y+9+i*11, 1, 5, '#d9cf8e');

 for(var t=0;t<traffic.length;t++){
  var tr = traffic[t];
  var rel = (carScreenY - tr.y) / PX_PER_M;
  if(rel > -20 && rel < 550){
   var fy = clamp((rel + 20) / 570, 0, 1);
   var my = (y + h - 16) - fy * (h - 26);
   var lx = x + w/2 - 8 + ((tr.x - ROAD_L) / ROAD_W) * 16;
   rect(lx-1.5, my-2, 3, 4, tr.v < 0 ? '#e0705c' : '#a8b4bd');
  }
 }

 if(state.mission){
  var range = 600;
  var f = state.mission.rem / range;
  if(f <= 1){
   var mm = (y + h - 16) - Math.max(0, f) * (h - 26);
   rect(x+w/2-4, mm-3, 8, 6, '#7df09a');
   g.strokeStyle = '#2c7a48';
   g.strokeRect(x+w/2-4.5, mm-3.5, 9, 7);
  }else{
   g.fillStyle = '#7df09a';
   g.beginPath();
   g.moveTo(x+w/2, y+4);
   g.lineTo(x+w/2-4, y+10);
   g.lineTo(x+w/2+4, y+10);
   g.closePath();
   g.fill();
  }
 }

 rect(x+w/2-2, y+h-20, 4, 8, '#e7a83d');
 txt('MAP', x+5, y+15, '#cfd8e0', 7);
}

function pad2(n){ return n < 10 ? '0' + n : '' + n; }

function drawMissionHUD(){
 var m = state.mission;
 if(!m) return;
 var rem = Math.max(0, Math.round(m.rem));
 var tsec = Math.max(0, m.time);
 var mm = Math.floor(tsec / 60);
 var ss = pad2(Math.floor(tsec % 60));
 var label = 'ДОСТАВКА  ' + rem + ' м  ·  ' + mm + ':' + ss;
 g.font = '11px monospace';
 var w = g.measureText(label).width + 24;
 var bx = (W - w) / 2, by = 8;
 rect(bx,by,w,30,'rgba(8,14,20,.82)');
 g.strokeStyle = '#e7a83d';
 g.lineWidth = 1;
 g.strokeRect(bx+0.5, by+0.5, w-1, 29);
 txt(label, W/2, by+15, '#fff', 11, 'center');
 var p = clamp(m.time / m.timeLimit, 0, 1);
 rect(bx+10, by+21, w-20, 4, '#26323c');
 rect(bx+10, by+21, (w-20) * p, 4, p < 0.25 ? '#e05a4a' : '#e7a83d');

 var ty = carScreenY - m.rem * PX_PER_M;
 if(ty < -20){
  var ay = by + 48 + Math.sin(time * 5) * 3;
  g.fillStyle = '#9ee6a8';
  g.beginPath();
  g.moveTo(W/2, ay-10);
  g.lineTo(W/2-9, ay+5);
  g.lineTo(W/2+9, ay+5);
  g.closePath();
  g.fill();
 }
}

function bannerMsg(text,color,dur){
 banner = {text:text, color:color || '#fff', t:dur || 2.5, max:dur || 2.5};
}
function drawBanner(){
 if(!banner || banner.t <= 0) return;
 var a = Math.min(1, banner.t / 0.4);
 var w = Math.min(W-20, banner.text.length * 7.4 + 28);
 var y = Math.round(H * 0.22);
 g.globalAlpha = a;
 rect((W-w)/2, y, w, 30, 'rgba(8,14,20,.86)');
 g.strokeStyle = banner.color;
 g.lineWidth = 1;
 g.strokeRect((W-w)/2+0.5, y+0.5, w-1, 29);
 txt(banner.text, W/2, y+20, banner.color, 11, 'center');
 g.globalAlpha = 1;
}

function drawMenu(){
 rect(0,0,W,H,'#111b22');
 for(var y=0;y<H;y+=20){
  for(var x=0;x<W;x+=20){
   if(((x/20) + (y/20)) % 2 === 0) rect(x,y,19,19,'#142129');
  }
 }
 rect(0,H*0.72,W,H*0.28,'#202a2e');
 txt('BLACKWOOD GARAGE', W/2, 42, '#e9b04d', 14, 'center');
 drawCar(W/2, H*0.58, -Math.PI/2, carColor(), 3.2, state.condition);
}

function drawGarage(){
 rect(0,0,W,H,'#3d4b40');
 for(var y=0;y<H;y+=32){
  for(var x=0;x<W;x+=32){
   rect(x,y,31,31, (((x/32)|0) + ((y/32)|0)) % 2 ? '#59645c' : '#626c63');
  }
 }
 var gy = Math.max(10, H/2 - 140);
 rect(W/2-190, gy, 380, 280, '#252d35');
 rect(W/2-183, gy+7, 366, 266, '#7a817b');
 rect(W/2-183, gy+7, 366, 30, '#3c454b');
 rect(W/2-183, gy+243, 366, 30, '#3c454b');
 rect(W/2-68, gy+44, 136, 172, '#b7b9ad');
 rect(W/2-60, gy+52, 120, 156, '#343a3d');
 for(var lx = W/2-56; lx < W/2+60; lx += 16){
  rect(lx, gy+56, 1, 148, '#41494b');
 }
 drawCar(W/2, gy+134, -Math.PI/2, carColor(), 2.3, state.condition);
 txt('BLACKWOOD MOTOR WORKS', W/2, gy+270, '#fff', 10, 'center');
}

function render(){
 g.clearRect(0,0,W,H);
 if(scene === 'drive') drawWorld();
 else if(scene === 'menu') drawMenu();
 else drawGarage();
}

// ---------- GAME ----------
function spawnSmoke(x,y){
 particles.push({x:x, y:y, vx:(Math.random()-0.5)*22, vy:-8 - Math.random()*18, life:0.5 + Math.random()*0.35, max:0.85, type:'smoke', size:4 + Math.random()*4});
}
function spawnSparks(x,y,power){
 var count = Math.min(16, 6 + Math.round(power * 0.3));
 for(var i=0;i<count;i++){
  particles.push({x:x, y:y, vx:(Math.random()-0.5)*170, vy:(Math.random()-0.6)*130, life:0.22 + Math.random()*0.3, max:0.5, type:'spark', size:2});
 }
}
function scrape(dt){
 var armor = (state.upg && state.upg.armor) ? state.upg.armor : 0;
 state.condition = Math.max(0, state.condition - 2.2 * dt * (1 - armor * 0.1));
 shake = Math.max(shake, 2.2);
 if(Math.random() < dt * 25){
  var side = car.x < ROAD_L + 40 ? ROAD_L + 6 : ROAD_R - 6;
  spawnSparks(side, carScreenY + (Math.random()-0.5)*20, 18);
 }
}

function spawnTraffic(){
 var oncoming = Math.random() < 0.38;
 var x, v, angle;
 if(oncoming){
  x = LANES[0];
  v = -(45 + Math.random()*40);
  angle = Math.PI/2;
 }else{
  x = Math.random() < 0.5 ? LANES[1] : LANES[2];
  v = 30 + Math.random()*55;
  angle = -Math.PI/2;
 }
 for(var i=0;i<traffic.length;i++){
  if(Math.abs(traffic[i].x - x) < 42 && traffic[i].y < 110) return;
 }
 var colors = ['#b53e35','#d4d7d9','#477b55','#d2a64b','#3b5a8a','#8a4a8f'];
 traffic.push({
  x:x, y:-70, v:v, angle:angle,
  color:colors[Math.floor(Math.random()*colors.length)],
  scale: Math.random() < 0.18 ? 1.12 : 0.95
 });
}

function collideTraffic(){
 var armor = (state.upg && state.upg.armor) ? state.upg.armor : 0;
 for(var i=traffic.length-1; i>=0; i--){
  var t = traffic[i];
  if(Math.abs(t.x - car.x) < 24 && Math.abs(t.y - carScreenY) < 32){
   var rel = Math.abs(car.v - t.v);
   var dmg = Math.min(34, Math.max(4, rel * 0.15)) * (1 - armor * 0.12);
   state.condition = Math.max(0, state.condition - dmg);
   car.v = Math.max(0, Math.min(car.v, Math.abs(t.v) * 0.35));
   var side = (car.x < t.x) ? -1 : 1;
   car.x = clamp(car.x + side * 14, ROAD_L + 18, ROAD_R - 18);
   shake = Math.min(14, 5 + rel * 0.08);
   spawnSparks((car.x + t.x)/2, (carScreenY + t.y)/2, rel);
   audio.crash(rel);
   traffic.splice(i,1);
   bannerMsg('АВАРИЯ! −' + Math.round(dmg) + '% кузова', '#ff7a6e', 1.8);
   if(navigator.vibrate){ try{ navigator.vibrate(70); }catch(e){} }
   save();
   updateUI();
  }
 }
}

function acceptMission(){
 if(state.mission){
  state.mission = null;
  message('Заказ отменён');
  save(); updateUI();
  return;
 }
 var dist = 1400 + Math.round(Math.random() * 1300);
 var timeLimit = Math.round(dist * 0.085 + 25);
 var cargo = activeCar().cargo || 1;
 var reward = Math.round((dist / 1000 * 380 + 220) * cargo);
 state.mission = {dist:dist, rem:dist, time:timeLimit, timeLimit:timeLimit, reward:reward};
 message('Доставка: ' + (dist/1000).toFixed(1) + ' км · время ' + Math.floor(timeLimit/60) + ':' + pad2(timeLimit % 60) + ' · ~$' + reward);
 save(); updateUI();
}

function missionSuccess(){
 var m = state.mission;
 if(!m) return;
 var bonus = Math.round(m.time * 0.8 + state.condition * 2);
 var pay = Math.round(m.reward + bonus);
 state.money += pay;
 state.mission = null;
 bannerMsg('ДОСТАВКА ВЫПОЛНЕНА · +$' + pay, '#9ee6a8', 3.2);
 audio.chime(true);
 save(); updateUI();
}

function update(dt){
 if(scene !== 'drive' || paused) return;
 time += dt;

 var spec = activeCar();
 var upg = state.upg || {engine:0,tires:0,brakes:0,tank:0,armor:0};
 var wet = state.rain ? 0.82 : 1;
 var eff = 0.35 + 0.65 * (state.condition / 100);

 var throttle = 0;
 nitroActive = false;

 if(keys.gas && state.fuel > 0){
  throttle = 1;
  var pwr = spec.acc * 0.155 * (1 + upg.engine * 0.15) * eff;
  var accel = pwr * (1 - Math.pow(Math.min(1, car.v / spec.max), 1.5));
  if(keys.nitro && state.nitro > 1){
   accel *= 1.8;
   nitroActive = true;
   state.nitro = Math.max(0, state.nitro - 24 * dt);
  }
  car.v += accel * wet * dt;
 }else{
  car.v -= (8 + car.v * 0.055) * dt;
 }
 if(!nitroActive) state.nitro = Math.min(100, state.nitro + 3.2 * dt);
 if(keys.brake) car.v -= 115 * (1 + upg.brakes * 0.16) * (state.rain ? 0.75 : 1) * dt;
 if(keys.handbrake) car.v -= 70 * dt;
 car.v -= car.v * 0.018 * dt;
 if(car.v < 0) car.v = 0;

 if(state.fuel > 0){
  var cons = (0.05 + car.v * 0.0011 + (throttle ? 0.015 : 0)) * spec.fuel * (1 - upg.tank * 0.09);
  state.fuel = Math.max(0, state.fuel - cons * dt);
  if(state.fuel > 5) fuelWarned = false;
 }else{
  if(!fuelWarned){
   fuelWarned = true;
   bannerMsg('БЕНЗИН ЗАКОНЧИЛСЯ!', '#ff8b6e', 2.6);
  }
  car.v = Math.max(0, car.v - 40 * dt);
 }

 var steer = (keys.left ? -1 : 0) + (keys.right ? 1 : 0);
 var speedFactor = Math.min(1, 0.15 + car.v / 55);
 var grip = state.rain ? 0.82 : 1;
 var steerPwr = (95 + car.v * 0.9) * spec.handling * (1 + upg.tires * 0.12) * grip * speedFactor;
 if(steer !== 0){
  car.x += steer * steerPwr * dt * (keys.handbrake ? 1.35 : 1);
  car.lean += (steer * Math.min(1, car.v / 70) - car.lean) * Math.min(1, dt * 6);
 }else{
  car.lean += (0 - car.lean) * Math.min(1, dt * 7);
 }
 car.a = -Math.PI/2 + car.lean * 0.16;

 var minX = ROAD_L + 18, maxX = ROAD_R - 18;
 if(car.x < minX){
  car.x = minX;
  if(car.v > 18 && steer < 0) scrape(dt);
 }
 if(car.x > maxX){
  car.x = maxX;
  if(car.v > 18 && steer > 0) scrape(dt);
 }

 var movePx = car.v * KMH_TO_PX * dt;
 roadScroll = (roadScroll + movePx) % 100000;
 state.odo += car.v * dt / 3600;

 if(state.mission){
  var m = state.mission;
  m.time -= dt;
  m.rem -= car.v * dt / 3.6;
  if(m.rem <= 0){
   missionSuccess();
  }else if(m.time <= 0){
   state.mission = null;
   bannerMsg('ВРЕМЯ ВЫШЛО · ЗАКАЗ ПРОВАЛЕН', '#ff7a6e', 2.6);
   audio.chime(false);
   save(); updateUI();
  }
 }

 for(var ti=0; ti<traffic.length; ti++){
  var tr = traffic[ti];
  tr.y += (car.v - tr.v) * KMH_TO_PX * dt;
 }
 spawnTimer -= dt;
 if(spawnTimer <= 0 && traffic.length < 7){
  spawnTimer = 0.75 + Math.random() * 0.85;
  spawnTraffic();
 }
 collideTraffic();
 traffic = traffic.filter(function(t){ return t.y > -90 && t.y < H + 90; });

 if(keys.handbrake && car.v > 30 && Math.random() < dt * 28){
  spawnSmoke(car.x - 9, carScreenY + 15);
  spawnSmoke(car.x + 9, carScreenY + 15);
 }
 if(state.condition < 35 && Math.random() < dt * 10){
  particles.push({x:car.x + (Math.random()-0.5)*8, y:carScreenY-14, vx:(Math.random()-0.5)*10, vy:-20 - Math.random()*18, life:0.8, max:0.8, type:'smoke', size:5});
 }
 if(nitroActive){
  particles.push({x:car.x + (Math.random()-0.5)*6, y:carScreenY+20, vx:0, vy:25, life:0.2, max:0.2, type:'nitro', size:4});
 }

 for(var pi=0; pi<particles.length; pi++){
  var p = particles[pi];
  p.life -= dt;
  p.x += p.vx * dt;
  p.y += p.vy * dt + movePx * 0.55;
  if(p.type === 'spark') p.vy += 240 * dt;
 }
 particles = particles.filter(function(p){ return p.life > 0; });
 if(particles.length > 160) particles.splice(0, particles.length - 160);

 shake = Math.max(0, shake - 32 * dt);
 if(banner && banner.t > 0) banner.t -= dt;

 var gear = 0;
 if(car.v >= 0.8){
  var fr = car.v / spec.max;
  gear = fr < 0.17 ? 1 : fr < 0.35 ? 2 : fr < 0.55 ? 3 : fr < 0.77 ? 4 : 5;
 }else{
  gear = throttle ? 1 : 0;
 }

 var rpm;
 if(gear === 0){
  rpm = 850 + (throttle ? 500 : 0);
 }else{
  var bounds = [0.17, 0.35, 0.55, 0.77];
  var lo = gear === 1 ? 0 : spec.max * bounds[gear - 2];
  var hi = gear === 5 ? spec.max * 1.02 : spec.max * bounds[gear - 1];
  var fr2 = clamp((car.v - lo) / (hi - lo), 0, 1);
  rpm = 1200 + fr2 * 4700 + (throttle ? 150 : 0) + (nitroActive ? 250 : 0);
 }
 rpmNow = Math.round(Math.min(6900, rpm));

 $('speed').textContent = Math.round(car.v) + ' км/ч';
 $('rpm').textContent = rpmNow + ' RPM';
 $('gear').textContent = 'ПЕРЕД. ' + (gear === 0 ? 'N' : gear);
 $('condition').textContent = 'Кузов ' + Math.round(state.condition) + '%';
 $('fuelBar').style.width = state.fuel + '%';
 $('nitroBar').style.width = state.nitro + '%';

 audio.engine(rpmNow, throttle, nitroActive);
}

// ---------- LOOP / RESIZE ----------
function resize(){
 var el = $('scene');
 if(!el) return;
 var r = el.getBoundingClientRect();
 if(!r.width || !r.height) return;
 W = 420;
 H = clamp(Math.round(W * r.height / r.width), 240, 1000);
 if(canvas.width !== W || canvas.height !== H){
  canvas.width = W;
  canvas.height = H;
  g.imageSmoothingEnabled = false;
 }
 carScreenY = Math.round(H * 0.70);
}

function loop(t){
 var dt = (t - last) / 1000;
 if(!isFinite(dt) || dt < 0) dt = 0;
 if(dt > 0.05) dt = 0.05;
 last = t;
 accTime += dt;
 var steps = 0;
 while(accTime >= 1/30 && steps < 4){
  update(1/30);
  accTime -= 1/30;
  steps++;
 }
 if(accTime > 0.2) accTime = 0;
 render();
 requestAnimationFrame(loop);
}

// ---------- PANELS ----------
var PANELS = ['menu','garage','tuning','shop','pause'];
function showPanel(name){
 for(var i=0;i<PANELS.length;i++){
  var el = $(PANELS[i]);
  if(el) el.classList.toggle('hidden', PANELS[i] !== name);
 }
}
function releaseAll(){
 for(var k in keys) keys[k] = false;
 var pressed = document.querySelectorAll('.ctrl.is-pressed');
 for(var i=0;i<pressed.length;i++) pressed[i].classList.remove('is-pressed');
 var lb = $('lightsBtn');
 if(lb) lb.classList.toggle('is-pressed', state.lights);
}

function goMenu(){
 scene = 'menu'; paused = false;
 releaseAll(); audio.silence();
 showPanel('menu');
 $('bottom').classList.add('hidden');
 updateUI();
}
function goGarage(){
 scene = 'garage'; paused = false;
 releaseAll(); audio.silence();
 showPanel('garage');
 $('bottom').classList.add('hidden');
 updateUI();
}
function goTuning(msg){
 scene = 'tuning'; paused = false;
 releaseAll(); audio.silence();
 buildTuning(msg);
 showPanel('tuning');
 $('bottom').classList.add('hidden');
 updateUI();
}
function goShop(msg){
 scene = 'shop'; paused = false;
 releaseAll(); audio.silence();
 buildShop(msg);
 showPanel('shop');
 $('bottom').classList.add('hidden');
 updateUI();
}
function goDrive(){
 scene = 'drive'; paused = false;
 releaseAll();
 car = {x:210, a:-Math.PI/2, v:0, lean:0};
 traffic = []; particles = []; shake = 0; roadScroll = 0;
 spawnTimer = 1.2; banner = null; fuelWarned = false;
 showPanel(null);
 $('bottom').classList.remove('hidden');
 last = performance.now();
 accTime = 0;
 resize();
 updateUI();
}
function pauseGame(){
 if(scene !== 'drive' || paused) return;
 paused = true;
 releaseAll(); audio.silence();
 showPanel('pause');
 $('bottom').classList.add('hidden');
 updateUI();
}
function resumeGame(){
 if(!paused) return;
 paused = false;
 showPanel(null);
 $('bottom').classList.remove('hidden');
 last = performance.now();
 accTime = 0;
 resize();
}

// ---------- SHOP / TUNING ----------
function buildShop(msg){
 var list = $('shopList');
 list.innerHTML = '';
 for(var i=0;i<CARS.length;i++){
  (function(idx){
   var c = CARS[idx];
   var owned = state.owned.indexOf(idx) >= 0;
   var b = document.createElement('button');
   b.className = 'secondary shop-btn';
   var status = owned ? (state.car === idx ? '✔ ВЫБРАНА' : 'ВЫБРАТЬ') : ('$' + c.price.toLocaleString('en-US'));
   b.innerHTML = '<b>' + c.name + '</b><small>' + c.cls + ' · ' + c.max + ' км/ч · расход ×' + c.fuel + (c.cargo > 1 ? ' · груз ×' + c.cargo : '') + '</small><span>' + status + '</span>';
   b.onclick = function(){
    if(owned){
     state.car = idx;
     save(); updateUI();
     message('Выбран автомобиль: ' + c.name);
     goGarage();
    }else if(state.money >= c.price){
     state.money -= c.price;
     state.owned.push(idx);
     state.car = idx;
     save(); updateUI();
     message('Куплен автомобиль: ' + c.name);
     goGarage();
    }else{
     $('shopMsg').textContent = 'Недостаточно денег · нужно $' + c.price.toLocaleString('en-US');
    }
   };
   list.appendChild(b);
  })(i);
 }
 $('shopMsg').textContent = msg || '';
}

function buildTuning(msg){
 var list = $('tuneList');
 list.innerHTML = '';
 for(var i=0;i<UPGRADES.length;i++){
  (function(u){
   var lvl = state.upg[u.key] || 0;
   var maxed = lvl >= MAX_UPG;
   var cost = u.base * (lvl + 1);
   var b = document.createElement('button');
   b.className = 'secondary shop-btn';
   b.innerHTML = '<b>' + u.name + ' · ур. ' + lvl + '/' + MAX_UPG + '</b><small>' + u.desc + '</small><span>' + (maxed ? 'МАКС. УРОВЕНЬ' : ('$' + cost)) + '</span>';
   b.onclick = function(){
    if(maxed){ buildTuning('Максимальный уровень уже достигнут'); return; }
    if(state.money < cost){ buildTuning('Недостаточно денег · нужно $' + cost); return; }
    state.money -= cost;
    state.upg[u.key] = lvl + 1;
    save(); updateUI();
    buildTuning(u.name + ' улучшен до уровня ' + (lvl + 1));
   };
   list.appendChild(b);
  })(UPGRADES[i]);
 }
 $('tuneInfo').textContent = msg || ('Доступно: $' + Math.floor(state.money).toLocaleString('en-US') + ' · улучшения машины');
}

// ---------- INPUT ----------
function bindControl(el,key){
 function on(e){
  e.preventDefault();
  keys[key] = true;
  el.classList.add('is-pressed');
  try{ if(el.setPointerCapture && e.pointerId != null) el.setPointerCapture(e.pointerId); }catch(_){}
  audio.init(); audio.resume();
 }
 function off(e){
  e.preventDefault();
  keys[key] = false;
  el.classList.remove('is-pressed');
 }
 el.addEventListener('pointerdown', on);
 el.addEventListener('pointerup', off);
 el.addEventListener('pointercancel', off);
 el.addEventListener('pointerleave', off);
 el.addEventListener('lostpointercapture', off);
}
var ctrls = document.querySelectorAll('[data-control]');
for(var ci=0; ci<ctrls.length; ci++){
 bindControl(ctrls[ci], ctrls[ci].getAttribute('data-control'));
}

var keyMap = {
 'arrowleft':'left', 'a':'left', 'ф':'left',
 'arrowright':'right', 'd':'right', 'в':'right',
 'arrowup':'gas', 'w':'gas', 'ц':'gas',
 'arrowdown':'brake', 's':'brake', 'ы':'brake',
 ' ':'handbrake', 'shift':'nitro'
};

window.addEventListener('keydown', function(e){
 var k = (e.key || '').toLowerCase();
 if(k === 'l' || k === 'д'){ toggleLights(); return; }
 if(k === 'h' || k === 'р'){ audio.init(); audio.resume(); audio.horn(); return; }
 if(k === 'p' || k === 'з' || k === 'escape'){
  if(scene === 'drive'){ if(paused) resumeGame(); else pauseGame(); }
  return;
 }
 var m = keyMap[k];
 if(m){
  e.preventDefault();
  keys[m] = true;
  audio.init(); audio.resume();
 }
}, false);

window.addEventListener('keyup', function(e){
 var k = (e.key || '').toLowerCase();
 var m = keyMap[k];
 if(m) keys[m] = false;
}, false);

window.addEventListener('blur', function(){
 releaseAll();
 audio.silence();
});
document.addEventListener('visibilitychange', function(){
 if(document.hidden){ releaseAll(); audio.silence(); }
});

function toggleLights(){
 state.lights = !state.lights;
 $('lightsBtn').classList.toggle('is-pressed', state.lights);
 save();
}

// ---------- BUTTONS ----------
function bindButtons(){
 $('newGame').onclick = function(){
  state = defaultState();
  save(); updateUI();
  message('Новая игра начата · возьми заказ или просто катайся');
  goGarage();
 };
 $('continueBtn').onclick = function(){
  load(); updateUI();
  goGarage();
 };
 $('openGarage').onclick = function(){ goGarage(); };
 $('driveBtn').onclick = function(){ goDrive(); };
 $('backBtn').onclick = function(){ goMenu(); };

 $('repairBtn').onclick = function(){
  if(state.condition >= 99.5){ message('Кузов в идеальном состоянии'); return; }
  var c = repairCost();
  if(state.money < c){ message('Недостаточно денег · нужно $' + c); return; }
  state.money -= c;
  state.condition = 100;
  message('Автомобиль отремонтирован');
  save(); updateUI();
 };
 $('refuelBtn').onclick = function(){
  if(state.fuel >= 99.5){ message('Бак уже полный'); return; }
  var c = fuelCost();
  if(state.money < c){ message('Недостаточно денег · нужно $' + c); return; }
  state.money -= c;
  state.fuel = 100;
  message('Бак заправлен до полного');
  save(); updateUI();
 };
 $('paintBtn').onclick = function(){
  if(state.money < 200){ message('Недостаточно денег · нужно $200'); return; }
  state.money -= 200;
  state.paint[state.car] = (state.paint[state.car] + 1) % COLORS.length;
  message('Цвет кузова изменён');
  save(); updateUI();
 };
 $('tuneBtn').onclick = function(){ goTuning(); };
 $('buyCarBtn').onclick = function(){ goShop(); };
 $('missionBtn').onclick = function(){ acceptMission(); };
 $('shopBack').onclick = function(){ goGarage(); };
 $('tuneBack').onclick = function(){ goGarage(); };

 $('pauseBtn').onclick = function(){ pauseGame(); };
 $('resumeBtn').onclick = function(){ resumeGame(); };
 $('pauseGarage').onclick = function(){
  paused = false; save(); goGarage();
 };
 $('weatherBtn').onclick = function(){
  state.rain = !state.rain;
  save(); updateUI();
 };
 $('daynightBtn').onclick = function(){
  state.night = !state.night;
  state.lights = state.night;
  save(); updateUI();
 };
 $('soundBtn').onclick = function(){
  state.sound = !state.sound;
  if(!state.sound) audio.silence();
  else { audio.init(); audio.resume(); }
  updateUI(); save();
 };
 $('lightsBtn').onclick = function(){ toggleLights(); };
 $('hornBtn').onclick = function(){
  audio.init(); audio.resume(); audio.horn();
 };

 window.addEventListener('pointerdown', function(){
  audio.init(); audio.resume();
 }, true);
}

// ---------- BOOT ----------
function boot(){
 resize();
 load();
 bindButtons();
 updateUI();

 window.addEventListener('resize', function(){
  resize();
  render();
 });
 setTimeout(function(){
  resize();
  render();
 }, 80);

 goMenu();
 requestAnimationFrame(loop);
}

window.addEventListener('error', function(ev){
 showError(ev.error || ev.message || 'Неизвестная ошибка');
});

try{
 boot();
}catch(e){
 showError(e);
}
})();
</script>
</body>
</html>
