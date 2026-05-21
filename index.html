<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ULTRA ARENA — Battle Store</title>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;600;700&family=Orbitron:wght@700;900&family=Share+Tech+Mono&display=swap" rel="stylesheet">
<style>
:root {
  --fire: #ff4500;
  --gold: #ffd700;
  --neon: #00ffe7;
  --dark: #050a0f;
  --card: #0d1a24;
  --border: #1a3040;
  --text: #c8dce8;
}
*{margin:0;padding:0;box-sizing:border-box;}
body{background:var(--dark);color:var(--text);font-family:'Rajdhani',sans-serif;min-height:100vh;overflow-x:hidden;}

/* BG */
body::before{content:'';position:fixed;inset:0;background:radial-gradient(ellipse at 20% 20%,#0a1f0f 0%,transparent 50%),radial-gradient(ellipse at 80% 80%,#1a0505 0%,transparent 50%);pointer-events:none;z-index:0;}
.scanlines{position:fixed;inset:0;background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(0,255,231,0.015) 2px,rgba(0,255,231,0.015) 4px);pointer-events:none;z-index:1;}

/* HEADER */
header{position:relative;z-index:10;text-align:center;padding:30px 20px 10px;}
.logo{font-family:'Orbitron',monospace;font-size:clamp(28px,8vw,52px);font-weight:900;background:linear-gradient(135deg,var(--fire),var(--gold),var(--fire));-webkit-background-clip:text;-webkit-text-fill-color:transparent;letter-spacing:4px;text-shadow:none;animation:pulse 3s ease-in-out infinite;}
.tagline{font-family:'Share Tech Mono',monospace;color:var(--neon);font-size:12px;letter-spacing:6px;margin-top:4px;opacity:0.8;}
@keyframes pulse{0%,100%{filter:brightness(1);}50%{filter:brightness(1.3);}}

/* NAV TABS */
.tabs{display:flex;justify-content:center;gap:4px;padding:20px 16px 0;position:relative;z-index:10;}
.tab{padding:10px 20px;border:1px solid var(--border);background:transparent;color:var(--text);font-family:'Rajdhani',sans-serif;font-size:14px;font-weight:600;letter-spacing:2px;cursor:pointer;transition:all 0.2s;clip-path:polygon(8px 0%,100% 0%,calc(100% - 8px) 100%,0% 100%);}
.tab.active{background:var(--fire);border-color:var(--fire);color:#fff;}
.tab:hover:not(.active){border-color:var(--neon);color:var(--neon);}

/* SCREENS */
.screen{display:none;position:relative;z-index:10;padding:20px 16px;max-width:600px;margin:0 auto;}
.screen.active{display:block;}

/* PLAYER LOGIN */
.login-box{background:var(--card);border:1px solid var(--border);padding:30px 24px;margin-top:10px;}
.login-box h2{font-family:'Orbitron',monospace;font-size:18px;color:var(--gold);margin-bottom:20px;text-align:center;}
.field{margin-bottom:16px;}
.field label{display:block;font-size:13px;letter-spacing:2px;color:var(--neon);margin-bottom:6px;}
.field input{width:100%;background:#0a1520;border:1px solid var(--border);color:#fff;padding:12px 14px;font-family:'Share Tech Mono',monospace;font-size:14px;outline:none;transition:border-color 0.2s;}
.field input:focus{border-color:var(--neon);}
.btn{width:100%;padding:14px;background:linear-gradient(135deg,var(--fire),#ff6b00);border:none;color:#fff;font-family:'Orbitron',monospace;font-size:14px;font-weight:700;letter-spacing:3px;cursor:pointer;clip-path:polygon(10px 0%,100% 0%,calc(100% - 10px) 100%,0% 100%);transition:all 0.2s;margin-top:8px;}
.btn:hover{background:linear-gradient(135deg,#ff6b00,var(--gold));transform:translateY(-1px);}
.btn.secondary{background:linear-gradient(135deg,#003344,#005566);}
.btn.green{background:linear-gradient(135deg,#006600,#009900);}
.btn.red{background:linear-gradient(135deg,#660000,#990000);}

/* AMMO STORE */
.section-title{font-family:'Orbitron',monospace;font-size:14px;color:var(--gold);letter-spacing:3px;margin:20px 0 12px;border-bottom:1px solid var(--border);padding-bottom:8px;}
.ammo-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
.ammo-card{background:var(--card);border:1px solid var(--border);padding:16px 12px;cursor:pointer;transition:all 0.2s;position:relative;overflow:hidden;}
.ammo-card::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,transparent,rgba(255,69,0,0.05));opacity:0;transition:opacity 0.2s;}
.ammo-card:hover::before,.ammo-card.selected::before{opacity:1;}
.ammo-card.selected{border-color:var(--fire);}
.ammo-icon{font-size:28px;margin-bottom:8px;}
.ammo-name{font-size:13px;font-weight:700;color:#fff;letter-spacing:1px;}
.ammo-desc{font-size:11px;color:#7a9ab0;margin:4px 0 8px;line-height:1.4;}
.ammo-price{font-family:'Orbitron',monospace;font-size:16px;color:var(--gold);font-weight:700;}
.ammo-badge{position:absolute;top:8px;right:8px;background:var(--fire);color:#fff;font-size:9px;padding:2px 6px;letter-spacing:1px;font-weight:700;}
.free-badge{background:#006600;}

/* PAYMENT PANEL */
.payment-box{background:var(--card);border:1px solid var(--border);padding:24px;margin-top:16px;}
.order-summary{background:#080f16;border:1px solid var(--border);padding:14px;margin-bottom:20px;}
.order-row{display:flex;justify-content:space-between;font-size:13px;margin-bottom:6px;}
.order-row.total{border-top:1px solid var(--border);padding-top:10px;margin-top:10px;font-family:'Orbitron',monospace;color:var(--gold);font-size:15px;}
.qr-container{text-align:center;margin:16px 0;}
.qr-container img{width:200px;height:200px;border:3px solid var(--neon);padding:6px;background:#fff;}
.upi-id{font-family:'Share Tech Mono',monospace;font-size:13px;color:var(--neon);text-align:center;margin:8px 0 4px;letter-spacing:1px;}
.upi-note{font-size:11px;color:#7a9ab0;text-align:center;margin-bottom:16px;}
.steps{margin:16px 0;}
.step{display:flex;gap:12px;align-items:flex-start;margin-bottom:12px;}
.step-num{background:var(--fire);color:#fff;font-family:'Orbitron',monospace;font-size:11px;font-weight:700;width:24px;height:24px;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.step-text{font-size:13px;color:var(--text);line-height:1.5;}
.warning{background:#1a0a00;border:1px solid #ff4500;padding:12px;font-size:12px;color:#ff9966;margin:12px 0;line-height:1.5;}

/* STATUS BADGES */
.status{display:inline-block;padding:3px 10px;font-size:11px;font-weight:700;letter-spacing:2px;}
.status.pending{background:#332200;color:#ffaa00;border:1px solid #ffaa00;}
.status.approved{background:#003300;color:#00ff66;border:1px solid #00ff66;}
.status.rejected{background:#330000;color:#ff4444;border:1px solid #ff4444;}

/* ORDERS LIST */
.order-card{background:var(--card);border:1px solid var(--border);padding:16px;margin-bottom:10px;}
.order-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;}
.order-id{font-family:'Share Tech Mono',monospace;font-size:12px;color:var(--neon);}
.order-detail{font-size:13px;color:var(--text);margin-bottom:4px;}

/* ADMIN */
.admin-card{background:var(--card);border:1px solid var(--border);padding:16px;margin-bottom:12px;}
.admin-header{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:12px;}
.admin-info{font-size:13px;color:var(--text);margin-bottom:4px;}
.admin-utr{font-family:'Share Tech Mono',monospace;font-size:12px;color:var(--neon);}
.btn-row{display:flex;gap:8px;margin-top:12px;}
.btn-row .btn{margin-top:0;font-size:12px;padding:10px;}
.stats-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:20px;}
.stat-box{background:var(--card);border:1px solid var(--border);padding:14px;text-align:center;}
.stat-num{font-family:'Orbitron',monospace;font-size:22px;color:var(--gold);}
.stat-label{font-size:11px;color:#7a9ab0;letter-spacing:1px;margin-top:4px;}

/* INVENTORY */
.inv-item{display:flex;align-items:center;gap:12px;background:var(--card);border:1px solid var(--border);padding:12px;margin-bottom:8px;}
.inv-icon{font-size:24px;}
.inv-info{flex:1;}
.inv-name{font-size:14px;font-weight:700;color:#fff;}
.inv-sub{font-size:11px;color:#7a9ab0;}
.inv-qty{font-family:'Orbitron',monospace;font-size:18px;color:var(--neon);}

/* TOAST */
.toast{position:fixed;bottom:30px;left:50%;transform:translateX(-50%) translateY(100px);background:var(--card);border:1px solid var(--neon);padding:12px 24px;font-size:13px;color:var(--neon);letter-spacing:1px;z-index:999;transition:transform 0.3s;white-space:nowrap;}
.toast.show{transform:translateX(-50%) translateY(0);}

/* EMPTY */
.empty{text-align:center;padding:40px 20px;color:#3a5a6a;font-size:14px;}
.empty .e-icon{font-size:40px;margin-bottom:12px;}

/* LOADER */
.loader{display:inline-block;width:16px;height:16px;border:2px solid var(--border);border-top-color:var(--neon);border-radius:50%;animation:spin 0.8s linear infinite;vertical-align:middle;margin-right:8px;}
@keyframes spin{to{transform:rotate(360deg);}}

input[type=number]::-webkit-inner-spin-button{-webkit-appearance:none;}
</style>
</head>
<body>
<div class="scanlines"></div>

<header>
  <div class="logo">⚔️ ULTRA ARENA</div>
  <div class="tagline">INDIA'S ULTIMATE BATTLE GAME</div>
</header>

<div class="tabs">
  <button class="tab active" onclick="showTab('store')">🛒 STORE</button>
  <button class="tab" onclick="showTab('orders')">📦 ORDERS</button>
  <button class="tab" onclick="showTab('inventory')">🎒 INVENTORY</button>
  <button class="tab" onclick="showTab('admin')" id="adminTab" style="display:none">🛡️ ADMIN</button>
</div>

<!-- STORE SCREEN -->
<div class="screen active" id="screen-store">

  <!-- Player Login -->
  <div id="loginSection">
    <div class="login-box">
      <h2>🎮 ENTER ARENA</h2>
      <div class="field">
        <label>PLAYER NAME</label>
        <input type="text" id="playerName" placeholder="YourGameTag">
      </div>
      <div class="field">
        <label>PHONE NUMBER</label>
        <input type="tel" id="playerPhone" placeholder="9XXXXXXXXX" maxlength="10">
      </div>
      <button class="btn" onclick="loginPlayer()">⚡ ENTER GAME</button>
    </div>
  </div>

  <!-- Store -->
  <div id="storeSection" style="display:none">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:4px;">
      <span style="font-size:13px;color:var(--neon);">👤 <span id="displayName"></span></span>
      <button onclick="logout()" style="background:none;border:none;color:#7a9ab0;font-size:12px;cursor:pointer;font-family:Rajdhani,sans-serif;">LOGOUT</button>
    </div>

    <div class="section-title">🆓 FREE AMMO</div>
    <div class="ammo-grid" id="freeGrid"></div>

    <div class="section-title">💥 PREMIUM AMMO</div>
    <div class="ammo-grid" id="premiumGrid"></div>

    <div id="buyPanel" style="display:none">
      <div class="section-title">💳 PAYMENT</div>
      <div class="payment-box">
        <div class="order-summary">
          <div class="order-row"><span>Item</span><span id="sumItem">—</span></div>
          <div class="order-row"><span>Player</span><span id="sumPlayer">—</span></div>
          <div class="order-row total"><span>TOTAL</span><span id="sumPrice">—</span></div>
        </div>

        <div class="qr-container">
          <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAMAAABrrFhUAAAABlBMVEX///8AAABVwtN+AAADcElEQVR42u3bQW7DMAxFwez9L916gSIIRMn2977pOoCiJD4eAAAAAAAAAAAAAAAAAAAAAACA/+sBAAAAAAAAAAAAAAAAAAAAAAAA+HsBAAAAAAAAAAAAAAAAAAAAAADg7wUAAAAAAAAAAAAAAAAAAAAAAIC/FwAAAAAAAAAAAAAAAAAAAAAAAP5eAAAAAAAAAAAAAAAAAAAAAAAA/l4AAAAAAAAAAAAAAAAAAAAA4O8FAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAL8XAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAL8XAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAADg9wIAAAAAAAAAAAAAAAAAAAAAAMDfCwAAAAAAAAAAAAAAAAAAAAAAwN8LAAAAAAAAAAAAAAAAAAAAAP5eAAAAAAAAAAAAAAAAAAAAAAAA/l4AAAAAAAAAAAAAAAAAAAAA4O8FAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAL8XAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAL8XAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAADg9wIAAAAAAAAAAAAAAAAAAAAAAMDfCwAAAAAAAAAAAAAAAAAAAAAAwN8LAAAAAAAAAAAAAAAAAAAAAP5eAAAAAAAAAAAAAAAAAAAAAAAA/l4AAAAAAAAAAAAAAAAAAAAA4O8FAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAL8XAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAL8XAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAADg9wIAAAAAAAAAAAAAAAAAAAAAAMDfCwAAAAAAAAAAAAAAAAAAAAAAwN8LAAAAAAAAAAAAAAAAAAAAAP5eAAAAAAAAAAAAAAAAAAAAAAAA/l4AAAAAAAAAAAAAAAAAAAAA4O8FAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAL8XAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAL8XAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAADg9wIAAAAAAAAAAAAAAAAAAAAAAMDfCwAAAAAAAAAAAAAAAAAAAAAAwN8LAAAAAAAAAAAAAAAAAAAAAP5eAAAAAAAAAAAAAAAAAAAAAAAA/l4AAAAAAAAAAAAAAAAAAAAA4O8FAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAL8XAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAL8XAAAAAAAAAAAAAAAAAAAAAAAAfi8AAAAAAAAAAAAAAAAAAAAAAADg9wIAAAAAAAAAAAAAAAAAAAAAAMDfCwAAAAAAAAAAAAAAAAAAAAAA+HsBAAAAAAAAAAAAAAAAAAAAAADg7wUAAAAAAAAAAAAAAAAAAAAAAIC/FwAAAAAAAAAAAAAAAAAAAAAAAP5eAAAAAAAAAAAAAAAAAAAAAAAA/l4AAAAAAAAAAAAAAAAAAAAA4O8FAAAAAAAAAAAAAAAAAAAAAACAZy8PAAD//0roB8UAAAAASUVORK5CYII=" alt="QR" id="qrImg">
          <div class="upi-id">UPI: bonagirispinoj-1@oksbi</div>
          <div class="upi-note">Scan with GPay, PhonePe, Paytm, any UPI app</div>
        </div>

        <div class="steps">
          <div class="step"><div class="step-num">1</div><div class="step-text">Scan QR code and pay the exact amount shown above</div></div>
          <div class="step"><div class="step-num">2</div><div class="step-text">Copy the <b>UTR / Transaction ID</b> from your payment app</div></div>
          <div class="step"><div class="step-num">3</div><div class="step-text">Paste it below and submit — admin will verify and approve</div></div>
        </div>

        <div class="warning">⚠️ ANTI-CHEAT: Fake UTR IDs are permanently banned. Each UTR can only be used once. Your phone number is linked to this order.</div>

        <div class="field">
          <label>UTR / TRANSACTION ID</label>
          <input type="text" id="utrInput" placeholder="12-digit UTR from payment app" maxlength="22">
        </div>
        <div class="field">
          <label>CONFIRM PHONE</label>
          <input type="tel" id="confirmPhone" placeholder="Same number as above" maxlength="10">
        </div>
        <button class="btn" onclick="submitOrder()">🚀 SUBMIT ORDER</button>
        <button class="btn secondary" style="margin-top:8px" onclick="cancelBuy()">CANCEL</button>
      </div>
    </div>
  </div>
</div>

<!-- ORDERS SCREEN -->
<div class="screen" id="screen-orders">
  <div class="section-title">📦 MY ORDERS</div>
  <div id="ordersList"><div class="empty"><div class="e-icon">📭</div>No orders yet</div></div>
</div>

<!-- INVENTORY SCREEN -->
<div class="screen" id="screen-inventory">
  <div class="section-title">🎒 MY ARSENAL</div>
  <div id="inventoryList"><div class="empty"><div class="e-icon">🎒</div>No items yet — visit the store!</div></div>
</div>

<!-- ADMIN SCREEN -->
<div class="screen" id="screen-admin">
  <div id="adminLoginBox">
    <div class="login-box">
      <h2>🛡️ ADMIN ACCESS</h2>
      <div class="field"><label>ADMIN PASSWORD</label><input type="password" id="adminPass" placeholder="Enter password"></div>
      <button class="btn" onclick="adminLogin()">🔓 LOGIN</button>
    </div>
  </div>
  <div id="adminPanel" style="display:none">
    <div class="stats-grid">
      <div class="stat-box"><div class="stat-num" id="statTotal">0</div><div class="stat-label">TOTAL ORDERS</div></div>
      <div class="stat-box"><div class="stat-num" id="statPending">0</div><div class="stat-label">PENDING</div></div>
      <div class="stat-box"><div class="stat-num" id="statRevenue">₹0</div><div class="stat-label">REVENUE</div></div>
    </div>
    <div class="section-title">⏳ PENDING APPROVALS</div>
    <div id="pendingList"><div class="empty"><div class="e-icon">✅</div>All clear!</div></div>
    <div class="section-title">📋 ALL ORDERS</div>
    <div id="allOrdersList"></div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// ═══════════════════════════════
// DATA
// ═══════════════════════════════
const ADMIN_PASS = 'ultraadmin2024';
const ADMIN_PHONE = '9110563921';

const AMMO = {
  free: [
    {id:'basic_bullets',icon:'🔫',name:'Basic Bullets',desc:'Standard damage, 30 rounds',price:0,qty:30,badge:'FREE'},
    {id:'basic_armor',icon:'🛡️',name:'Basic Armor',desc:'Light protection vest',price:0,qty:1,badge:'FREE'},
  ],
  premium: [
    {id:'explosive_ammo',icon:'💥',name:'Explosive Ammo',desc:'2x damage, 20 rounds',price:49,qty:20,badge:'HOT'},
    {id:'sniper_pack',icon:'🎯',name:'Sniper Pack',desc:'Long range rifle + scope',price:99,qty:1,badge:''},
    {id:'cricket_bat',icon:'🏏',name:'Cricket Warzone Bat',desc:'Hit six = get grenade',price:79,qty:1,badge:'INDIA'},
    {id:'armor_piercing',icon:'🔩',name:'Armor Piercing',desc:'Ignores enemy armor',price:129,qty:25,badge:''},
    {id:'airstrike',icon:'✈️',name:'Airstrike Token',desc:'1 zone airstrike call',price:249,qty:1,badge:'RARE'},
    {id:'season_pass',icon:'👑',name:'Season Pass',desc:'All items for 30 days',price:299,qty:999,badge:'BEST'},
  ]
};

// ═══════════════════════════════
// STATE
// ═══════════════════════════════
let currentPlayer = JSON.parse(localStorage.getItem('ua_player') || 'null');
let selectedAmmo = null;
let orders = JSON.parse(localStorage.getItem('ua_orders') || '[]');
let inventory = JSON.parse(localStorage.getItem('ua_inventory') || '[]');
let adminLoggedIn = false;

// ═══════════════════════════════
// INIT
// ═══════════════════════════════
window.onload = () => {
  loadQR();
  if(currentPlayer) showStore();
  renderStore();
  renderOrders();
  renderInventory();
};

function loadQR(){
  // Use actual QR image - real UPI QR for bonagirispinoj-1@oksbi
  const qr = document.getElementById('qrImg');
  // Generate QR using api
  qr.src = `https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=upi://pay?pa=bonagirispinoj-1@oksbi%26pn=SpinojBonagiri%26cu=INR`;
  qr.onerror = () => { qr.style.display='none'; };
}

// ═══════════════════════════════
// AUTH
// ═══════════════════════════════
function loginPlayer(){
  const name = document.getElementById('playerName').value.trim();
  const phone = document.getElementById('playerPhone').value.trim();
  if(!name || name.length < 3){ toast('Enter a valid player name (min 3 chars)'); return; }
  if(!/^[6-9]\d{9}$/.test(phone)){ toast('Enter valid 10-digit Indian mobile number'); return; }
  currentPlayer = {name, phone};
  localStorage.setItem('ua_player', JSON.stringify(currentPlayer));
  showStore();
  toast('Welcome to Ultra Arena, ' + name + '!');
}

function showStore(){
  document.getElementById('loginSection').style.display = 'none';
  document.getElementById('storeSection').style.display = 'block';
  document.getElementById('displayName').textContent = currentPlayer.name;
}

function logout(){
  currentPlayer = null;
  localStorage.removeItem('ua_player');
  document.getElementById('loginSection').style.display = 'block';
  document.getElementById('storeSection').style.display = 'none';
  document.getElementById('buyPanel').style.display = 'none';
  selectedAmmo = null;
}

// ═══════════════════════════════
// STORE
// ═══════════════════════════════
function renderStore(){
  renderGrid('freeGrid', AMMO.free);
  renderGrid('premiumGrid', AMMO.premium);
}

function renderGrid(id, items){
  document.getElementById(id).innerHTML = items.map(a => `
    <div class="ammo-card ${selectedAmmo?.id===a.id?'selected':''}" onclick="selectAmmo('${a.id}')">
      ${a.badge?`<div class="ammo-badge ${a.price===0?'free-badge':''}">${a.badge}</div>`:''}
      <div class="ammo-icon">${a.icon}</div>
      <div class="ammo-name">${a.name}</div>
      <div class="ammo-desc">${a.desc}</div>
      <div class="ammo-price">${a.price===0?'FREE':'₹'+a.price}</div>
    </div>
  `).join('');
}

function selectAmmo(id){
  if(!currentPlayer){ toast('Login first to buy ammo!'); return; }
  const all = [...AMMO.free, ...AMMO.premium];
  selectedAmmo = all.find(a => a.id === id);
  renderStore();

  if(selectedAmmo.price === 0){
    // Free item — add directly
    addToInventory(selectedAmmo);
    toast('✅ ' + selectedAmmo.name + ' added to your arsenal!');
    selectedAmmo = null;
    renderStore();
    return;
  }

  // Show payment panel
  document.getElementById('buyPanel').style.display = 'block';
  document.getElementById('sumItem').textContent = selectedAmmo.name;
  document.getElementById('sumPlayer').textContent = currentPlayer.name;
  document.getElementById('sumPrice').textContent = '₹' + selectedAmmo.price;
  document.getElementById('utrInput').value = '';
  document.getElementById('confirmPhone').value = '';
  document.getElementById('buyPanel').scrollIntoView({behavior:'smooth'});
}

function cancelBuy(){
  selectedAmmo = null;
  document.getElementById('buyPanel').style.display = 'none';
  renderStore();
}

// ═══════════════════════════════
// ORDER SUBMISSION
// ═══════════════════════════════
function submitOrder(){
  if(!selectedAmmo || !currentPlayer) return;
  const utr = document.getElementById('utrInput').value.trim();
  const phone = document.getElementById('confirmPhone').value.trim();

  if(utr.length < 10){ toast('Enter valid UTR / Transaction ID'); return; }
  if(!/^[6-9]\d{9}$/.test(phone)){ toast('Enter valid 10-digit phone number'); return; }
  if(phone !== currentPlayer.phone){ toast('Phone number does not match your login!'); return; }

  // Anti-cheat: check duplicate UTR
  const duplicate = orders.find(o => o.utr === utr);
  if(duplicate){ toast('⛔ This UTR already used! Duplicate = BAN.'); return; }

  const order = {
    id: 'UA' + Date.now(),
    playerId: currentPlayer.phone,
    playerName: currentPlayer.name,
    item: selectedAmmo.name,
    itemId: selectedAmmo.id,
    price: selectedAmmo.price,
    utr: utr,
    status: 'pending',
    time: new Date().toLocaleString('en-IN'),
    timestamp: Date.now()
  };

  orders.unshift(order);
  saveOrders();
  renderOrders();
  cancelBuy();
  showTab('orders');
  toast('✅ Order submitted! Awaiting admin approval.');
}

// ═══════════════════════════════
// ORDERS
// ═══════════════════════════════
function saveOrders(){ localStorage.setItem('ua_orders', JSON.stringify(orders)); }

function renderOrders(){
  const myOrders = orders.filter(o => currentPlayer && o.playerId === currentPlayer.phone);
  const el = document.getElementById('ordersList');
  if(!myOrders.length){ el.innerHTML = '<div class="empty"><div class="e-icon">📭</div>No orders yet</div>'; return; }
  el.innerHTML = myOrders.map(o => `
    <div class="order-card">
      <div class="order-header">
        <span class="order-id">${o.id}</span>
        <span class="status ${o.status}">${o.status.toUpperCase()}</span>
      </div>
      <div class="order-detail">🎯 ${o.item} — ₹${o.price}</div>
      <div class="order-detail">🕐 ${o.time}</div>
      <div class="order-detail" style="font-family:'Share Tech Mono',monospace;font-size:11px;color:#7a9ab0;">UTR: ${o.utr}</div>
      ${o.status==='rejected'&&o.rejectReason?`<div style="color:#ff4444;font-size:12px;margin-top:6px;">Reason: ${o.rejectReason}</div>`:''}
    </div>
  `).join('');
}

// ═══════════════════════════════
// INVENTORY
// ═══════════════════════════════
function addToInventory(ammo){
  const existing = inventory.find(i => i.id === ammo.id);
  if(existing){ existing.qty += ammo.qty; }
  else { inventory.push({...ammo, ownedQty: ammo.qty}); }
  localStorage.setItem('ua_inventory', JSON.stringify(inventory));
  renderInventory();
}

function renderInventory(){
  const myInv = currentPlayer ? inventory.filter(i => i.phone === currentPlayer?.phone || true) : [];
  const el = document.getElementById('inventoryList');
  // Show free items always unlocked
  const allItems = [...inventory];
  if(!allItems.length){ el.innerHTML = '<div class="empty"><div class="e-icon">🎒</div>No items yet — visit the store!</div>'; return; }
  el.innerHTML = allItems.map(i => `
    <div class="inv-item">
      <div class="inv-icon">${i.icon}</div>
      <div class="inv-info">
        <div class="inv-name">${i.name}</div>
        <div class="inv-sub">${i.desc}</div>
      </div>
      <div class="inv-qty">x${i.ownedQty||i.qty}</div>
    </div>
  `).join('');
}

// ═══════════════════════════════
// ADMIN
// ═══════════════════════════════
function adminLogin(){
  const pass = document.getElementById('adminPass').value;
  if(pass === ADMIN_PASS){
    adminLoggedIn = true;
    document.getElementById('adminLoginBox').style.display = 'none';
    document.getElementById('adminPanel').style.display = 'block';
    document.getElementById('adminTab').style.display = 'block';
    renderAdmin();
    toast('✅ Admin access granted');
  } else {
    toast('⛔ Wrong password!');
  }
}

function renderAdmin(){
  const pending = orders.filter(o => o.status === 'pending');
  const approved = orders.filter(o => o.status === 'approved');
  const revenue = approved.reduce((s,o) => s + o.price, 0);

  document.getElementById('statTotal').textContent = orders.length;
  document.getElementById('statPending').textContent = pending.length;
  document.getElementById('statRevenue').textContent = '₹' + revenue;

  // Pending
  const pEl = document.getElementById('pendingList');
  if(!pending.length){ pEl.innerHTML = '<div class="empty"><div class="e-icon">✅</div>No pending orders</div>'; }
  else { pEl.innerHTML = pending.map(o => adminCard(o)).join(''); }

  // All
  document.getElementById('allOrdersList').innerHTML = orders.map(o => adminCard(o, false)).join('');
}

function adminCard(o, showActions=true){
  return `
    <div class="admin-card">
      <div class="admin-header">
        <div>
          <div class="order-id">${o.id}</div>
          <div class="admin-info">👤 ${o.playerName} | 📞 ${o.playerId}</div>
          <div class="admin-info">🎯 ${o.item} — ₹${o.price}</div>
          <div class="admin-utr">UTR: ${o.utr}</div>
          <div style="font-size:11px;color:#7a9ab0;margin-top:4px;">🕐 ${o.time}</div>
        </div>
        <span class="status ${o.status}">${o.status.toUpperCase()}</span>
      </div>
      ${showActions && o.status==='pending' ? `
        <div style="margin-bottom:8px;">
          <input type="text" id="reason_${o.id}" placeholder="Rejection reason (optional)" style="width:100%;background:#080f16;border:1px solid var(--border);color:#fff;padding:8px;font-family:Rajdhani,sans-serif;font-size:13px;outline:none;">
        </div>
        <div class="btn-row">
          <button class="btn green" onclick="approveOrder('${o.id}')">✅ APPROVE</button>
          <button class="btn red" onclick="rejectOrder('${o.id}')">❌ REJECT</button>
        </div>
      ` : ''}
    </div>
  `;
}

function approveOrder(id){
  const order = orders.find(o => o.id === id);
  if(!order) return;

  // Anti-cheat: verify UTR not used before in approved orders
  const dupApproved = orders.find(o => o.id !== id && o.utr === order.utr && o.status === 'approved');
  if(dupApproved){ toast('⛔ Duplicate UTR detected — cannot approve!'); return; }

  order.status = 'approved';
  order.approvedAt = new Date().toLocaleString('en-IN');

  // Add to inventory
  const ammoItem = [...AMMO.free, ...AMMO.premium].find(a => a.id === order.itemId);
  if(ammoItem) addToInventory(ammoItem);

  saveOrders();
  renderAdmin();
  renderOrders();
  toast('✅ Order ' + id + ' approved! Ammo unlocked for player.');
}

function rejectOrder(id){
  const order = orders.find(o => o.id === id);
  if(!order) return;
  const reason = document.getElementById('reason_' + id)?.value || 'Payment not verified';
  order.status = 'rejected';
  order.rejectReason = reason;
  order.rejectedAt = new Date().toLocaleString('en-IN');
  saveOrders();
  renderAdmin();
  renderOrders();
  toast('❌ Order ' + id + ' rejected.');
}

// ═══════════════════════════════
// UI
// ═══════════════════════════════
function showTab(tab){
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('screen-' + tab).classList.add('active');
  event?.target?.classList.add('active');

  if(tab === 'orders') renderOrders();
  if(tab === 'inventory') renderInventory();
  if(tab === 'admin' && adminLoggedIn) renderAdmin();
}

function toast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 3000);
}

// Admin shortcut: tap logo 5 times
let logoTaps = 0;
document.querySelector('.logo').addEventListener('click', () => {
  logoTaps++;
  if(logoTaps >= 5){ showTab('admin'); logoTaps = 0; }
});
</script>
</body>
</html>
