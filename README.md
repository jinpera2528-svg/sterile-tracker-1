sterile-tracker.html[sterile-tracker 2.html](https://github.com/user-attachments/files/26507931/sterile-tracker.2.html)
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ระบบติดตามเซ็ตเครื่องมือผ่าตัด</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@400;600&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Sarabun',sans-serif;background:#f5f5f5;color:#1a1a1a;min-height:100vh}
.app{max-width:980px;margin:0 auto;padding:1.5rem 1rem 3rem}
h1{font-size:22px;font-weight:600}
.sub{font-size:13px;color:#888;margin-top:3px;margin-bottom:1.2rem}
.dash{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:1.2rem}
.dash-card{background:#fff;border:1px solid #e8e8e8;border-radius:12px;padding:16px;display:flex;flex-direction:column;gap:6px}
.dash-card.hl-red{border-color:#e74c3c;background:#fdecea}
.dash-card.hl-yellow{border-color:#f0b429;background:#fef9e7}
.dash-card.hl-green{border-color:#82e0aa;background:#eafaf1}
.d-icon{width:34px;height:34px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:16px}
.d-icon.gray{background:#f5f5f5}.d-icon.red{background:#fdecea}.d-icon.yellow{background:#fef9e7}.d-icon.green{background:#eafaf1}
.d-val{font-size:32px;font-weight:700;line-height:1}
.d-val.red{color:#c0392b}.d-val.yellow{color:#d68910}.d-val.green{color:#27ae60}
.d-lbl{font-size:12px;color:#888}.d-sub{font-size:11px;color:#aaa}
.prog-wrap{background:#fff;border:1px solid #e8e8e8;border-radius:12px;padding:14px 16px;margin-bottom:1.2rem}
.prog-lbl{display:flex;justify-content:space-between;font-size:12px;color:#888;margin-bottom:6px}
.prog-bar{height:8px;border-radius:999px;background:#f0f0f0;overflow:hidden;display:flex;gap:2px}
.bseg{height:100%;border-radius:999px;transition:width .4s}
.prog-leg{display:flex;gap:14px;flex-wrap:wrap;margin-top:8px}
.pl{display:flex;align-items:center;gap:5px;font-size:11px;color:#888}
.pldot{width:8px;height:8px;border-radius:50%}
.alerts{margin-bottom:10px}
.abox{border-radius:8px;padding:12px 14px;margin-bottom:8px;font-size:13px}
.abox.danger{background:#fdecea;border:1px solid #e74c3c;color:#7b241c}
.abox.warn{background:#fef9e7;border:1px solid #f0b429;color:#7d6608}
.atitle{font-weight:600;margin-bottom:3px}
.std-sec{background:#fff;border:1px solid #e8e8e8;border-radius:12px;margin-bottom:1rem;overflow:hidden}
.std-hd{padding:12px 16px;border-bottom:1px solid #f0f0f0;font-size:14px;font-weight:600}
.std-cards{display:grid;grid-template-columns:1fr 1fr;gap:10px;padding:12px 16px}
.std-card{border-radius:8px;padding:12px 14px;display:flex;align-items:center;gap:12px}
.std-card.cloth{background:#eafaf1;border:1px solid #82e0aa}
.std-card.seal{background:#eaf4fb;border:1px solid #85c1e9}
.sico{font-size:22px}.sname{font-size:13px;font-weight:600}.sdesc{font-size:12px;color:#666;margin-top:2px}
.card{background:#fff;border:1px solid #e8e8e8;border-radius:12px;margin-bottom:1rem;overflow:hidden}
.card-hd{padding:12px 16px;border-bottom:1px solid #f0f0f0;font-size:14px;font-weight:600}
.form-area{padding:12px 16px}
.frow1{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:10px}
.frow2{display:grid;grid-template-columns:1fr 1fr auto;gap:10px;align-items:end}
.field label{display:block;font-size:11px;color:#888;margin-bottom:4px}
.field input,.field select{width:100%;padding:7px 10px;border:1px solid #ddd;border-radius:8px;font-size:13px;font-family:'Sarabun',sans-serif;background:#fff;color:#1a1a1a}
.field input:focus,.field select:focus{outline:none;border-color:#4a90d9}
.nwrap{position:relative}
.ninp{width:100%;padding:7px 30px 7px 10px;border:1px solid #ddd;border-radius:8px;font-size:13px;font-family:'Sarabun',sans-serif;background:#fff}
.ninp:focus{outline:none;border-color:#4a90d9}
.narr{position:absolute;right:10px;top:50%;transform:translateY(-50%);pointer-events:none;color:#aaa;font-size:11px}
.ddlist{position:absolute;top:calc(100% + 4px);left:0;right:0;background:#fff;border:1px solid #ddd;border-radius:8px;z-index:300;max-height:230px;overflow-y:auto;display:none;box-shadow:0 4px 12px rgba(0,0,0,0.12)}
.ddi{padding:7px 12px;font-size:13px;cursor:pointer}
.ddi:hover,.ddi.hi{background:#f5f5f5}
.ddg{padding:5px 12px 3px;font-size:10px;color:#aaa;font-weight:600;cursor:default;background:#fafafa;border-top:1px solid #f0f0f0;text-transform:uppercase;letter-spacing:.05em}
.ddg:first-child{border-top:none}
.exp-hint{font-size:11px;color:#888;margin-top:3px;min-height:15px}
.btn-add{background:#1a1a1a;color:#fff;border:none;border-radius:8px;padding:8px 18px;font-size:13px;cursor:pointer;font-family:'Sarabun',sans-serif;white-space:nowrap}
.btn-add:hover{background:#333}
.fbar{display:flex;gap:7px;padding:9px 16px;border-bottom:1px solid #f0f0f0;flex-wrap:wrap}
.fbtn{padding:3px 12px;border-radius:999px;font-size:12px;cursor:pointer;border:1px solid #ddd;background:#fff;color:#888;font-family:'Sarabun',sans-serif}
.fbtn.active{background:#1a1a1a;color:#fff;border-color:#1a1a1a}
table{width:100%;border-collapse:collapse;font-size:13px}
thead{background:#fafafa}
th{padding:8px 12px;text-align:left;font-weight:600;font-size:11px;color:#888;border-bottom:1px solid #f0f0f0}
td{padding:7px 12px;border-top:1px solid #f5f5f5;vertical-align:middle}
.badge{display:inline-block;padding:2px 9px;border-radius:999px;font-size:11px;font-weight:600}
.bexp{background:#fdecea;color:#c0392b}.bsoon{background:#fef9e7;color:#d68910}
.bok{background:#eafaf1;color:#27ae60}.bnd{background:#f5f5f5;color:#aaa}
.bcloth{background:#eafaf1;color:#1e8449;font-size:10px}.bseal{background:#eaf4fb;color:#1a5276;font-size:10px}
.dexp{color:#c0392b;font-weight:600;font-size:12px}.dsoon{color:#d68910;font-weight:600;font-size:12px}
.dok{color:#27ae60;font-size:12px}.dnd{color:#aaa;font-size:12px}

/* date input in table — native date input, styled cleanly */
.date-inp{
  padding:5px 8px;
  border:1px solid #ddd;
  border-radius:7px;
  font-size:12px;
  font-family:'Sarabun',sans-serif;
  background:#fff;
  color:#1a1a1a;
  width:140px;
  cursor:pointer;
}
.date-inp:focus{outline:none;border-color:#4a90d9}
.date-inp.has-val{border-color:#82e0aa;background:#f9fffc}
.date-inp.expired{border-color:#e74c3c;background:#fff9f9}

.btn-del{background:none;border:none;cursor:pointer;color:#ccc;font-size:13px;padding:2px 5px;border-radius:4px}
.btn-del:hover{background:#fdecea;color:#c0392b}
.btn-rs{background:#fff;border:1px solid #ddd;border-radius:7px;font-size:11px;padding:3px 9px;cursor:pointer;color:#888;font-family:'Sarabun',sans-serif}
.btn-rs:hover{background:#eaf4fb;color:#1a5276;border-color:#85c1e9}
.legend{display:flex;gap:14px;flex-wrap:wrap;padding:9px 16px;font-size:11px;color:#aaa;border-top:1px solid #f0f0f0}
.legend-item{display:flex;align-items:center;gap:4px}
.dot{width:7px;height:7px;border-radius:50%}
.dok2{background:#27ae60}.dsoon2{background:#d68910}.dexp2{background:#c0392b}
.empty-msg{padding:28px;text-align:center;color:#aaa;font-size:13px}

/* TAB NAVIGATION */
.tabs{display:flex;gap:0;margin-bottom:1.5rem;border-bottom:2px solid #e8e8e8}
.tab-btn{padding:10px 24px;font-size:14px;font-weight:600;font-family:'Sarabun',sans-serif;background:none;border:none;cursor:pointer;color:#888;border-bottom:2px solid transparent;margin-bottom:-2px;transition:color .2s}
.tab-btn.active{color:#1a1a1a;border-bottom-color:#1a1a1a}
.tab-btn:hover{color:#333}
.page{display:none}.page.active{display:block}

/* PAGE 2 */
.p2-header{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:10px;margin-bottom:1.2rem}
.p2-header h2{font-size:18px;font-weight:600}
.month-sel{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.month-sel label{font-size:12px;color:#888}
.msel{padding:6px 10px;border:1px solid #ddd;border-radius:8px;font-size:13px;font-family:'Sarabun',sans-serif;background:#fff;cursor:pointer}
.p2-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:1.2rem}
.p2-stat{background:#fff;border:1px solid #e8e8e8;border-radius:12px;padding:14px}
.p2-stat-lbl{font-size:11px;color:#888;margin-bottom:4px}
.p2-stat-val{font-size:26px;font-weight:700}
.p2-stat-val.yellow{color:#d68910}
.p2-stat-val.red{color:#c0392b}
.p2-stat-val.total{color:#1a1a1a}
.chart-card{background:#fff;border:1px solid #e8e8e8;border-radius:12px;padding:16px;margin-bottom:1rem}
.chart-hd{font-size:14px;font-weight:600;margin-bottom:4px}
.chart-sub{font-size:12px;color:#888;margin-bottom:14px}
.chart-wrap{position:relative;width:100%;height:320px}
.chart-wrap-tall{position:relative;width:100%;height:420px}
.yr-tabs{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:1rem}
.yr-btn{padding:3px 12px;border-radius:999px;font-size:12px;cursor:pointer;border:1px solid #ddd;background:#fff;color:#888;font-family:'Sarabun',sans-serif}
.yr-btn.active{background:#1a1a1a;color:#fff;border-color:#1a1a1a}
.legend2{display:flex;gap:16px;flex-wrap:wrap;margin-top:10px;font-size:12px;color:#555}
.leg2-item{display:flex;align-items:center;gap:6px}
.leg2-dot{width:12px;height:12px;border-radius:3px;flex-shrink:0}
.rs-table-wrap{overflow-x:auto}
.rs-table{width:100%;border-collapse:collapse;font-size:12px}
.rs-table th{padding:7px 10px;text-align:left;font-weight:600;font-size:11px;color:#888;border-bottom:1px solid #f0f0f0;background:#fafafa;white-space:nowrap}
.rs-table td{padding:7px 10px;border-top:1px solid #f5f5f5;vertical-align:middle}
.rs-table tr:hover td{background:#fafffe}
.cnt-soon{display:inline-block;background:#fef9e7;color:#d68910;font-weight:700;padding:1px 8px;border-radius:999px;font-size:12px}
.cnt-exp{display:inline-block;background:#fdecea;color:#c0392b;font-weight:700;padding:1px 8px;border-radius:999px;font-size:12px}
.cnt-total{display:inline-block;background:#f0f0f0;color:#333;font-weight:700;padding:1px 8px;border-radius:999px;font-size:12px}

@media(max-width:650px){
  .dash{grid-template-columns:repeat(2,1fr)}
  .frow1,.frow2{grid-template-columns:1fr}
  .std-cards{grid-template-columns:1fr}
  .date-inp{width:120px}
}
</style>
</head>
<body>
<div class="app">

  <!-- TABS -->
  <div class="tabs">
    <button class="tab-btn active" onclick="switchPage('p1',this)">📋 หน้า 1 — ติดตามเซ็ตเครื่องมือ</button>
    <button class="tab-btn" onclick="switchPage('p2',this)">📊 หน้า 2 — Dashboard Re-Sterile</button>
  </div>

  <!-- PAGE 1 -->
  <div id="p1" class="page active">

  <h1>ระบบติดตามเซ็ตเครื่องมือผ่าตัด</h1>
  <div class="sub" id="today-lbl"></div>

  <div class="dash">
    <div class="dash-card"><div class="d-icon gray">🗂</div><div class="d-val" id="s-total">0</div><div class="d-lbl">เซ็ตทั้งหมด</div></div>
    <div class="dash-card" id="card-exp"><div class="d-icon red">⚠</div><div class="d-val red" id="s-expired">0</div><div class="d-lbl">หมดอายุแล้ว</div><div class="d-sub">ต้องส่ง Re-Sterile ทันที</div></div>
    <div class="dash-card" id="card-soon"><div class="d-icon yellow">🔔</div><div class="d-val yellow" id="s-soon">0</div><div class="d-lbl">ใกล้หมดอายุ</div><div class="d-sub">เหลือไม่เกิน 2 วัน</div></div>
    <div class="dash-card" id="card-ok"><div class="d-icon green">✓</div><div class="d-val green" id="s-ok">0</div><div class="d-lbl">ปลอดภัย</div><div class="d-sub">เหลือ 3 วันขึ้นไป</div></div>
  </div>

  <div class="prog-wrap">
    <div class="prog-lbl"><span>สัดส่วนสถานะเซ็ตทั้งหมด</span><span id="prog-pct"></span></div>
    <div class="prog-bar">
      <div class="bseg" id="br" style="width:0%;background:#e74c3c"></div>
      <div class="bseg" id="by" style="width:0%;background:#f0b429"></div>
      <div class="bseg" id="bg" style="width:0%;background:#27ae60"></div>
      <div class="bseg" id="bgr" style="width:100%;background:#e0e0e0"></div>
    </div>
    <div class="prog-leg">
      <div class="pl"><div class="pldot" style="background:#e74c3c"></div>หมดอายุ</div>
      <div class="pl"><div class="pldot" style="background:#f0b429"></div>ใกล้หมด</div>
      <div class="pl"><div class="pldot" style="background:#27ae60"></div>ปลอดภัย</div>
      <div class="pl"><div class="pldot" style="background:#e0e0e0"></div>ยังไม่กรอกวันที่</div>
    </div>
  </div>

  <div class="alerts" id="alerts"></div>

  <div class="std-sec">
    <div class="std-hd">มาตรฐานอายุการใช้งาน Sterile</div>
    <div class="std-cards">
      <div class="std-card cloth"><div class="sico">🧵</div><div><div class="sname">ห่อด้วยผ้า 2 ชั้น</div><div class="sdesc">อายุการใช้งาน 14 วัน นับจากวันที่ทำ Sterile</div></div></div>
      <div class="std-card seal"><div class="sico">📦</div><div><div class="sname">ซองซีล (Sealed Pouch)</div><div class="sdesc">อายุการใช้งาน 1 ปี (365 วัน) นับจากวันที่ทำ Sterile</div></div></div>
    </div>
  </div>

  <div class="card">
    <div class="card-hd">เพิ่มเซ็ตเครื่องมือ</div>
    <div class="form-area">
      <div class="frow1">
        <div class="field">
          <label>ชื่อเซ็ต / ป้ายเครื่องมือ</label>
          <div class="nwrap" id="nwrap">
            <input type="text" class="ninp" id="inp-name" placeholder="คลิกเลือก หรือพิมพ์ชื่อเซ็ต" autocomplete="off"
              oninput="filterDD()" onfocus="openDD()" onkeydown="handleKey(event)">
            <span class="narr">▾</span>
            <div class="ddlist" id="ddlist"></div>
          </div>
        </div>
        <div class="field">
          <label>ประเภทการห่อ</label>
          <select id="inp-pack" onchange="updateHint()">
            <option value="cloth">ผ้า 2 ชั้น (14 วัน)</option>
            <option value="seal">ซองซีล (1 ปี)</option>
          </select>
        </div>
      </div>
      <div class="frow2">
        <div class="field">
          <label>วันที่ทำ Sterile</label>
          <input type="date" id="inp-sterile" onchange="updateHint()">
          <div class="exp-hint" id="exp-hint">— เลือกวันที่ทำ Sterile เพื่อคำนวณวันหมดอายุ</div>
        </div>
        <div></div>
        <button class="btn-add" onclick="addSet()">+ เพิ่มเซ็ต</button>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-hd">รายการเซ็ตเครื่องมือทั้งหมด</div>
    <div class="fbar">
      <button class="fbtn active" onclick="setFilter('all',this)">ทั้งหมด</button>
      <button class="fbtn" onclick="setFilter('expired',this)">หมดอายุ</button>
      <button class="fbtn" onclick="setFilter('soon',this)">ใกล้หมด</button>
      <button class="fbtn" onclick="setFilter('ok',this)">ปลอดภัย</button>
      <button class="fbtn" onclick="setFilter('nodate',this)">ยังไม่กรอกวันที่</button>
    </div>
    <div style="overflow-x:auto">
      <table>
        <thead><tr>
          <th>#</th>
          <th>ชื่อเซ็ต</th>
          <th>การห่อ</th>
          <th>วันทำ Sterile (dd/mm/yyyy)</th>
          <th>วันหมดอายุ</th>
          <th>สถานะ</th>
          <th>คงเหลือ</th>
          <th>Re-Sterile</th>
          <th></th>
        </tr></thead>
        <tbody id="tbody"></tbody>
      </table>
      <div class="empty-msg" id="empty-msg" style="display:none">ไม่มีข้อมูล</div>
    </div>
    <div class="legend">
      <div class="legend-item"><div class="dot dok2"></div> ปลอดภัย: เหลือ 3+ วัน</div>
      <div class="legend-item"><div class="dot dsoon2"></div> ใกล้หมด: เหลือ 0–2 วัน</div>
      <div class="legend-item"><div class="dot dexp2"></div> หมดอายุ: เกินวันที่กำหนด</div>
    </div>
  </div>
</div>

<script>
const TODAY=new Date();TODAY.setHours(0,0,0,0);
document.getElementById('today-lbl').textContent='วันที่: '+TODAY.toLocaleDateString('th-TH',{year:'numeric',month:'long',day:'numeric'});

// dd/mm/yyyy ค.ศ.
function toIntl(iso){
  if(!iso)return'';
  const d=new Date(iso);
  return String(d.getDate()).padStart(2,'0')+'/'+String(d.getMonth()+1).padStart(2,'0')+'/'+d.getFullYear();
}
function fmtDate(iso){return iso?toIntl(iso):'—';}

const ENG=['Appendix','Cosgrove 13 ชิ้น','IMA retractor','Micro 18 ชิ้น','Micro 22 ชิ้น','Minor','Open heart สีเขียว','Open heart สีส้ม','Thoracotomy CV ม่วง','Thoracotomy หัวใจชมพู','Thoracotomy หัวใจดำ','Tray เปล่า','VATS 15 ชิ้น'];
const TH=['ชั้นชามรูปไต','สวนปัสสาวะ'];
const ALL=[...ENG,...TH];
let hiIdx=-1;
function buildDD(q){
  const L=document.getElementById('ddlist'),ql=q.trim().toLowerCase();
  const me=ENG.filter(n=>!ql||n.toLowerCase().includes(ql));
  const mt=TH.filter(n=>!ql||n.toLowerCase().includes(ql));
  let h='';
  if(me.length){h+='<div class="ddg">A – Z</div>';me.forEach(n=>{h+=`<div class="ddi" onmousedown="sel('${n.replace(/'/g,"\\'")}')">  ${n}</div>`;});}
  if(mt.length){h+='<div class="ddg">ก – ฮ</div>';mt.forEach(n=>{h+=`<div class="ddi" onmousedown="sel('${n.replace(/'/g,"\\'")}')">  ${n}</div>`;});}
  if(!me.length&&!mt.length&&ql)h='<div class="ddi" style="color:#aaa;cursor:default">ไม่พบ — พิมพ์ชื่อเองได้เลย</div>';
  L.innerHTML=h;hiIdx=-1;
}
function openDD(){buildDD(document.getElementById('inp-name').value);document.getElementById('ddlist').style.display='block';}
function filterDD(){buildDD(document.getElementById('inp-name').value);document.getElementById('ddlist').style.display='block';hiIdx=-1;}
function sel(n){document.getElementById('inp-name').value=n;document.getElementById('ddlist').style.display='none';}
function closeDD(){document.getElementById('ddlist').style.display='none';}
function handleKey(e){
  const it=document.querySelectorAll('#ddlist .ddi:not(.ddg)');
  if(e.key==='ArrowDown'){e.preventDefault();hiIdx=Math.min(hiIdx+1,it.length-1);}
  else if(e.key==='ArrowUp'){e.preventDefault();hiIdx=Math.max(hiIdx-1,0);}
  else if(e.key==='Enter'){if(hiIdx>=0&&it[hiIdx]){sel(it[hiIdx].textContent.trim());return;}closeDD();return;}
  else if(e.key==='Escape'){closeDD();return;}
  it.forEach((el,i)=>el.classList.toggle('hi',i===hiIdx));
  if(hiIdx>=0&&it[hiIdx])it[hiIdx].scrollIntoView({block:'nearest'});
}
document.addEventListener('click',e=>{if(!document.getElementById('nwrap').contains(e.target))closeDD();});

function calcExp(s,p){const d=new Date(s);p==='cloth'?d.setDate(d.getDate()+14):d.setFullYear(d.getFullYear()+1);return d.toISOString().slice(0,10);}

let sets=JSON.parse(localStorage.getItem('sterile_v13')||'null');
if(!sets){sets=ALL.map((n,i)=>({id:i+1,name:n,pack:'cloth',sterile:'',exp:''}));save();}
let filter='all';
function save(){localStorage.setItem('sterile_v13',JSON.stringify(sets));}
function getDiff(exp){const d=new Date(exp);d.setHours(0,0,0,0);return Math.round((d-TODAY)/86400000);}
function getStatus(s){if(!s.sterile)return'nodate';const d=getDiff(s.exp);return d<0?'expired':d<=2?'soon':'ok';}

function updateHint(){
  const st=document.getElementById('inp-sterile').value,p=document.getElementById('inp-pack').value;
  const h=document.getElementById('exp-hint');
  h.textContent=st?'วันหมดอายุ: '+fmtDate(calcExp(st,p)):'— เลือกวันที่ทำ Sterile เพื่อคำนวณวันหมดอายุ';
}

// เมื่อ date input ในตารางเปลี่ยนค่า
function onDateChange(id,val){
  const s=sets.find(x=>x.id===id);if(!s)return;
  s.sterile=val;
  s.exp=val?calcExp(val,s.pack):'';
  save();render();
}

function render(){
  let exp=0,soon=0,ok=0,nd=0;
  sets.forEach(s=>{const st=getStatus(s);if(st==='expired')exp++;else if(st==='soon')soon++;else if(st==='ok')ok++;else nd++;});
  const tot=sets.length;
  document.getElementById('s-total').textContent=tot;
  document.getElementById('s-expired').textContent=exp;
  document.getElementById('s-soon').textContent=soon;
  document.getElementById('s-ok').textContent=ok;
  document.getElementById('card-exp').className='dash-card'+(exp>0?' hl-red':'');
  document.getElementById('card-soon').className='dash-card'+(soon>0?' hl-yellow':'');
  document.getElementById('card-ok').className='dash-card'+(ok>0&&exp===0&&soon===0?' hl-green':'');
  if(tot>0){
    const pct=n=>((n/tot)*100).toFixed(1)+'%';
    document.getElementById('br').style.width=pct(exp);
    document.getElementById('by').style.width=pct(soon);
    document.getElementById('bg').style.width=pct(ok);
    document.getElementById('bgr').style.width=pct(nd);
    document.getElementById('prog-pct').textContent=`ปลอดภัย ${ok} / ${tot} เซ็ต`;
  }
  let ah='';
  if(exp>0){ah+=`<div class="abox danger"><div class="atitle">⚠ หมดอายุแล้ว ${exp} รายการ — ต้องส่ง Re-Sterile ทันที!</div>`;sets.filter(s=>getStatus(s)==='expired').forEach(s=>{ah+=`<div style="margin-top:3px">• ${s.name} หมดอายุเมื่อ ${fmtDate(s.exp)}</div>`;});ah+='</div>';}
  if(soon>0){ah+=`<div class="abox warn"><div class="atitle">🔔 ใกล้หมดอายุ ${soon} รายการ — เหลือไม่เกิน 2 วัน</div>`;sets.filter(s=>getStatus(s)==='soon').forEach(s=>{const d=getDiff(s.exp);ah+=`<div style="margin-top:3px">• ${s.name} — ${d===0?'วันนี้เป็นวันสุดท้าย':'เหลือ '+d+' วัน'} (${fmtDate(s.exp)})</div>`;});ah+='</div>';}
  if(nd>0){ah+=`<div class="abox warn"><div class="atitle">📋 ยังไม่ได้กรอกวันทำ Sterile จำนวน ${nd} รายการ</div><div style="margin-top:3px">คลิกช่องวันที่ในตารางเพื่อเลือกวันได้เลย</div></div>`;}
  document.getElementById('alerts').innerHTML=ah;

  let filtered=sets;
  if(filter==='nodate')filtered=sets.filter(s=>getStatus(s)==='nodate');
  else if(filter!=='all')filtered=sets.filter(s=>getStatus(s)===filter);
  const em=document.getElementById('empty-msg');
  if(!filtered.length){document.getElementById('tbody').innerHTML='';em.style.display='';return;}
  em.style.display='none';

  document.getElementById('tbody').innerHTML=filtered.map(s=>{
    const st=getStatus(s),idx=sets.indexOf(s)+1;
    const badge=st==='expired'?'<span class="badge bexp">หมดอายุ</span>':st==='soon'?'<span class="badge bsoon">ใกล้หมด</span>':st==='ok'?'<span class="badge bok">ปลอดภัย</span>':'<span class="badge bnd">ยังไม่กรอก</span>';
    let days='<span class="dnd">—</span>';
    if(s.sterile){const d=getDiff(s.exp);days=st==='expired'?`<span class="dexp">เกินมา ${Math.abs(d)} วัน</span>`:d===0?`<span class="dsoon">วันนี้สุดท้าย</span>`:st==='soon'?`<span class="dsoon">เหลือ ${d} วัน</span>`:`<span class="dok">เหลือ ${d} วัน</span>`;}
    const pb=s.pack==='cloth'?'<span class="badge bcloth">ผ้า 2 ชั้น</span>':'<span class="badge bseal">ซองซีล</span>';
    const expTxt=`<span style="font-size:12px">${fmtDate(s.exp)}</span>`;
    const rsBtn=s.sterile?`<button class="btn-rs" onclick="clearRS(${s.id})">Re-Sterile</button>`:`<span style="color:#aaa;font-size:12px">—</span>`;
    // คลาสสำหรับ date input
    const dc=s.sterile?(st==='expired'?'date-inp expired':'date-inp has-val'):'date-inp';
    return`<tr>
      <td style="color:#aaa;font-size:12px">${idx}</td>
      <td style="font-weight:600">${s.name}</td>
      <td>${pb}</td>
      <td>
        <input type="date" class="${dc}" value="${s.sterile||''}"
          onchange="onDateChange(${s.id},this.value)"
          title="คลิกเพื่อเลือกวันที่ทำ Sterile">
        ${s.sterile?`<div style="font-size:10px;color:#888;margin-top:2px">${toIntl(s.sterile)}</div>`:''}
      </td>
      <td>${expTxt}</td>
      <td>${badge}</td>
      <td>${days}</td>
      <td>${rsBtn}</td>
      <td><button class="btn-del" onclick="delSet(${s.id})">✕</button></td>
    </tr>`;
  }).join('');
}

function addSet(){
  const n=document.getElementById('inp-name').value.trim();
  const p=document.getElementById('inp-pack').value;
  const st=document.getElementById('inp-sterile').value;
  if(!n){alert('กรุณากรอกหรือเลือกชื่อเซ็ต');return;}
  sets.push({id:Date.now(),name:n,pack:p,sterile:st,exp:st?calcExp(st,p):''});
  save();render();
  document.getElementById('inp-name').value='';
  document.getElementById('inp-sterile').value='';
  updateHint();
}
function delSet(id){if(!confirm('ยืนยันการลบเซ็ตนี้?'))return;sets=sets.filter(s=>s.id!==id);save();render();}
function setFilter(f,btn){filter=f;document.querySelectorAll('.fbtn').forEach(b=>b.classList.remove('active'));btn.classList.add('active');render();}

// บันทึกประวัติ Re-Sterile เมื่อกด clearRS
function clearRS(id){
  const s=sets.find(x=>x.id===id);if(!s)return;
  const st=getStatus(s);
  if(s.sterile&&(st==='expired'||st==='soon')){
    const now=new Date();
    const rec={id:s.id,name:s.name,date:now.toISOString().slice(0,10),year:now.getFullYear(),month:now.getMonth(),trigger:st};
    let hist=JSON.parse(localStorage.getItem('rs_history')||'[]');
    hist.push(rec);
    localStorage.setItem('rs_history',JSON.stringify(hist));
  }
  s.sterile='';s.exp='';save();render();
}

render();
</script>

<!-- ===== PAGE 2 HTML ===== -->
</div><!-- /page1 -->

<div id="p2" class="page">
  <div class="p2-header">
    <div>
      <h2>Dashboard Re-Sterile รายเดือน</h2>
      <div style="font-size:12px;color:#888;margin-top:2px">นับจากการแจ้งเตือนสีเหลือง (ใกล้หมด) และสีแดง (หมดอายุ)</div>
    </div>
    <div class="month-sel">
      <label>ปี:</label>
      <select class="msel" id="sel-year" onchange="renderP2()"></select>
      <label>เดือน:</label>
      <select class="msel" id="sel-month" onchange="renderP2()">
        <option value="all">ทั้งปี</option>
        <option value="0">ม.ค.</option><option value="1">ก.พ.</option>
        <option value="2">มี.ค.</option><option value="3">เม.ย.</option>
        <option value="4">พ.ค.</option><option value="5">มิ.ย.</option>
        <option value="6">ก.ค.</option><option value="7">ส.ค.</option>
        <option value="8">ก.ย.</option><option value="9">ต.ค.</option>
        <option value="10">พ.ย.</option><option value="11">ธ.ค.</option>
      </select>
      <button class="yr-btn" onclick="clearHistory()" style="background:#fdecea;color:#c0392b;border-color:#e74c3c;margin-left:8px">🗑 ล้างประวัติ</button>
    </div>
  </div>

  <div class="p2-stats">
    <div class="p2-stat"><div class="p2-stat-lbl">Re-Sterile ทั้งหมด (ช่วงที่เลือก)</div><div class="p2-stat-val total" id="p2-total">0</div></div>
    <div class="p2-stat"><div class="p2-stat-lbl">🟡 จากการแจ้งเตือนสีเหลือง</div><div class="p2-stat-val yellow" id="p2-soon">0</div></div>
    <div class="p2-stat"><div class="p2-stat-lbl">🔴 จากการแจ้งเตือนสีแดง</div><div class="p2-stat-val red" id="p2-exp">0</div></div>
  </div>

  <div class="chart-card">
    <div class="chart-hd">จำนวน Re-Sterile รายเดือน 12 เดือน</div>
    <div class="chart-sub">แท่งสีเหลือง = ใกล้หมดอายุ &nbsp;|&nbsp; แท่งสีแดง = หมดอายุแล้ว</div>
    <div class="yr-tabs" id="yr-tabs"></div>
    <div class="chart-wrap"><canvas id="chart-monthly"></canvas></div>
    <div class="legend2">
      <div class="leg2-item"><div class="leg2-dot" style="background:#f0b429"></div>ใกล้หมดอายุ (0–2 วัน)</div>
      <div class="leg2-item"><div class="leg2-dot" style="background:#e74c3c"></div>หมดอายุแล้ว</div>
    </div>
  </div>

  <div class="chart-card">
    <div class="chart-hd">จำนวน Re-Sterile แยกตามเซ็ตเครื่องมือ</div>
    <div class="chart-sub" id="chart2-sub"></div>
    <div class="chart-wrap-tall"><canvas id="chart-byset"></canvas></div>
    <div class="legend2">
      <div class="leg2-item"><div class="leg2-dot" style="background:#f0b429"></div>ใกล้หมดอายุ</div>
      <div class="leg2-item"><div class="leg2-dot" style="background:#e74c3c"></div>หมดอายุแล้ว</div>
    </div>
  </div>

  <div class="chart-card">
    <div class="chart-hd">ตารางสรุป Re-Sterile แต่ละเซ็ต</div>
    <div class="chart-sub" id="tbl-sub"></div>
    <div class="rs-table-wrap">
      <table class="rs-table">
        <thead><tr>
          <th>#</th><th>ชื่อเซ็ต</th>
          <th style="text-align:center">🟡 ใกล้หมด</th>
          <th style="text-align:center">🔴 หมดอายุ</th>
          <th style="text-align:center">รวม</th>
        </tr></thead>
        <tbody id="rs-tbody"></tbody>
      </table>
    </div>
  </div>
</div><!-- /page2 -->

</div><!-- /app -->

<script>
// ===== TAB SWITCH =====
function switchPage(id,btn){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  btn.classList.add('active');
  if(id==='p2') initP2();
}

// ===== PAGE 2 LOGIC =====
const MONTHS_TH=['ม.ค.','ก.พ.','มี.ค.','เม.ย.','พ.ค.','มิ.ย.','ก.ค.','ส.ค.','ก.ย.','ต.ค.','พ.ย.','ธ.ค.'];
let chartMonthly=null, chartBySet=null;
let p2Inited=false;

function getHistory(){return JSON.parse(localStorage.getItem('rs_history')||'[]');}
function clearHistory(){if(!confirm('ล้างประวัติ Re-Sterile ทั้งหมด?'))return;localStorage.removeItem('rs_history');renderP2();}

function initP2(){
  if(!p2Inited){
    // สร้างตัวเลือกปี
    const hist=getHistory();
    const years=new Set();
    hist.forEach(r=>years.add(r.year));
    const curY=new Date().getFullYear();
    for(let y=curY-2;y<=curY+1;y++)years.add(y);
    const sel=document.getElementById('sel-year');
    sel.innerHTML='';
    [...years].sort((a,b)=>b-a).forEach(y=>{
      const o=document.createElement('option');
      o.value=y;o.textContent=y;
      if(y===curY)o.selected=true;
      sel.appendChild(o);
    });
    // yr-tabs
    renderYrTabs();
    p2Inited=true;
  }
  renderP2();
}

function renderYrTabs(){
  const hist=getHistory();
  const years=new Set();
  hist.forEach(r=>years.add(r.year));
  const curY=new Date().getFullYear();
  for(let y=curY-1;y<=curY;y++)years.add(y);
  const sel=document.getElementById('sel-year');
  const curVal=parseInt(sel.value)||curY;
  const tabs=document.getElementById('yr-tabs');
  tabs.innerHTML=[...years].sort((a,b)=>a-b).map(y=>
    `<button class="yr-btn${y===curVal?' active':''}" onclick="selYear(${y})">${y}</button>`
  ).join('');
}

function selYear(y){
  document.getElementById('sel-year').value=y;
  document.querySelectorAll('#yr-tabs .yr-btn').forEach(b=>{
    b.classList.toggle('active',parseInt(b.textContent)===y);
  });
  renderP2();
}

function renderP2(){
  const hist=getHistory();
  const selYear=parseInt(document.getElementById('sel-year').value)||new Date().getFullYear();
  const selMonth=document.getElementById('sel-month').value;

  // กรองตามช่วงที่เลือก
  let filtered=hist.filter(r=>r.year===selYear);
  if(selMonth!=='all') filtered=filtered.filter(r=>r.month===parseInt(selMonth));

  // stats
  const tSoon=filtered.filter(r=>r.trigger==='soon').length;
  const tExp=filtered.filter(r=>r.trigger==='expired').length;
  document.getElementById('p2-total').textContent=filtered.length;
  document.getElementById('p2-soon').textContent=tSoon;
  document.getElementById('p2-exp').textContent=tExp;

  const rangeLabel=selMonth==='all'?`ปี ${selYear}`:`${MONTHS_TH[parseInt(selMonth)]} ${selYear}`;
  document.getElementById('chart2-sub').textContent=rangeLabel;
  document.getElementById('tbl-sub').textContent=rangeLabel;

  // --- Chart 1: รายเดือน 12 เดือน ---
  const yearHist=hist.filter(r=>r.year===selYear);
  const mSoon=Array(12).fill(0), mExp=Array(12).fill(0);
  yearHist.forEach(r=>{
    if(r.trigger==='soon')mSoon[r.month]++;
    else if(r.trigger==='expired')mExp[r.month]++;
  });

  if(chartMonthly){chartMonthly.destroy();}
  const ctx1=document.getElementById('chart-monthly').getContext('2d');
  chartMonthly=new Chart(ctx1,{
    type:'bar',
    data:{
      labels:MONTHS_TH,
      datasets:[
        {label:'ใกล้หมดอายุ',data:mSoon,backgroundColor:'#f0b429',borderRadius:4,borderSkipped:false},
        {label:'หมดอายุแล้ว',data:mExp,backgroundColor:'#e74c3c',borderRadius:4,borderSkipped:false}
      ]
    },
    options:{
      responsive:true,maintainAspectRatio:false,
      plugins:{legend:{display:false},tooltip:{callbacks:{title:t=>`${t[0].label} ${selYear}`}}},
      scales:{
        x:{grid:{display:false},ticks:{font:{family:'Sarabun',size:12}}},
        y:{beginAtZero:true,ticks:{stepSize:1,font:{family:'Sarabun',size:11}},grid:{color:'#f0f0f0'}}
      }
    }
  });

  // --- Chart 2: รายเซ็ต ---
  const ALL_NAMES=[...new Set([...ALL,...hist.map(r=>r.name)])];
  const bySoon={}, byExp={};
  ALL_NAMES.forEach(n=>{bySoon[n]=0;byExp[n]=0;});
  filtered.forEach(r=>{
    if(!bySoon[r.name])bySoon[r.name]=0;
    if(!byExp[r.name])byExp[r.name]=0;
    if(r.trigger==='soon')bySoon[r.name]++;
    else if(r.trigger==='expired')byExp[r.name]++;
  });
  // เรียงตาม total มากสุด แสดงเฉพาะที่มีข้อมูล หรือทุกเซ็ตถ้าทั้งหมด 0
  let names=ALL_NAMES.filter(n=>(bySoon[n]||0)+(byExp[n]||0)>0);
  if(!names.length) names=ALL;
  names.sort((a,b)=>((bySoon[b]||0)+(byExp[b]||0))-((bySoon[a]||0)+(byExp[a]||0)));

  if(chartBySet){chartBySet.destroy();}
  const ctx2=document.getElementById('chart-byset').getContext('2d');
  chartBySet=new Chart(ctx2,{
    type:'bar',
    data:{
      labels:names,
      datasets:[
        {label:'ใกล้หมดอายุ',data:names.map(n=>bySoon[n]||0),backgroundColor:'#f0b429',borderRadius:4,borderSkipped:false},
        {label:'หมดอายุแล้ว',data:names.map(n=>byExp[n]||0),backgroundColor:'#e74c3c',borderRadius:4,borderSkipped:false}
      ]
    },
    options:{
      indexAxis:'y',
      responsive:true,maintainAspectRatio:false,
      plugins:{legend:{display:false},tooltip:{callbacks:{title:t=>[t[0].label]}}},
      scales:{
        x:{beginAtZero:true,ticks:{stepSize:1,font:{family:'Sarabun',size:11}},grid:{color:'#f0f0f0'}},
        y:{grid:{display:false},ticks:{font:{family:'Sarabun',size:12}}}
      }
    }
  });

  // --- ตาราง ---
  const tbody=document.getElementById('rs-tbody');
  if(!names.length||names.every(n=>!(bySoon[n]||0)&&!(byExp[n]||0))){
    tbody.innerHTML='<tr><td colspan="5" style="text-align:center;color:#aaa;padding:20px">ยังไม่มีข้อมูล Re-Sterile ในช่วงนี้</td></tr>';
    return;
  }
  tbody.innerHTML=names.map((n,i)=>{
    const s=bySoon[n]||0,e=byExp[n]||0,t=s+e;
    return`<tr>
      <td style="color:#aaa">${i+1}</td>
      <td style="font-weight:600">${n}</td>
      <td style="text-align:center">${s>0?`<span class="cnt-soon">${s}</span>`:'<span style="color:#ccc">0</span>'}</td>
      <td style="text-align:center">${e>0?`<span class="cnt-exp">${e}</span>`:'<span style="color:#ccc">0</span>'}</td>
      <td style="text-align:center">${t>0?`<span class="cnt-total">${t}</span>`:'<span style="color:#ccc">0</span>'}</td>
    </tr>`;
  }).join('');
}
</script>
</body>
</html>
