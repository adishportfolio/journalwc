[index.html](https://github.com/user-attachments/files/35970787/index.html)
# journalwc
orderflow journal
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Trade Journal</title>
<style>
:root{--bg:#0b1020;--panel:#141c30;--panel2:#1b2640;--text:#edf2ff;--muted:#9ba8c4;--line:#293653;--green:#28c98b;--red:#ff647c;--blue:#7aa7ff}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font:15px/1.45 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
.wrap{max-width:1100px;margin:auto;padding:24px 16px 48px}.top{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:22px}
h1{font-size:27px;margin:0;letter-spacing:-.6px}.sub{color:var(--muted);margin-top:4px;font-size:13px}
button,.btn{border:0;border-radius:10px;padding:11px 15px;background:var(--blue);color:#091225;font-weight:700;cursor:pointer}
button.secondary{background:var(--panel2);color:var(--text);border:1px solid var(--line)}button.danger{background:#492333;color:#ffdce3}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:18px}
.stat,.panel{background:var(--panel);border:1px solid var(--line);border-radius:15px;padding:16px}
.stat .label{font-size:12px;color:var(--muted)}.stat .value{font-size:24px;font-weight:750;margin-top:6px}
.green{color:var(--green)}.red{color:var(--red)}
.layout{display:grid;grid-template-columns:360px 1fr;gap:16px;align-items:start}
h2{font-size:17px;margin:0 0 14px}.field{margin-bottom:11px}label{display:block;font-size:12px;color:var(--muted);margin-bottom:5px}
input,select,textarea{width:100%;background:#0e1628;border:1px solid var(--line);border-radius:9px;padding:10px;color:var(--text);font:inherit;outline:none}
input:focus,select:focus,textarea:focus{border-color:var(--blue)}textarea{min-height:74px;resize:vertical}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.table-wrap{overflow-x:auto}table{width:100%;border-collapse:collapse;min-width:650px}th,td{text-align:left;padding:11px 9px;border-bottom:1px solid var(--line);font-size:13px;white-space:nowrap}
th{color:var(--muted);font-weight:600}.empty{color:var(--muted);text-align:center;padding:28px}
.trade-meta{color:var(--muted);font-size:11px}.pill{display:inline-block;padding:3px 8px;border-radius:20px;background:var(--panel2);font-size:11px}
.small{padding:6px 9px;font-size:12px}.foot{color:var(--muted);font-size:12px;margin-top:14px}
@media(max-width:800px){.layout{grid-template-columns:1fr}.stats{grid-template-columns:repeat(2,1fr)}}
@media(max-width:420px){.wrap{padding:18px 11px}.stat{padding:12px}.stat .value{font-size:20px}h1{font-size:23px}}
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <div><h1>📈 Trade Journal</h1><div class="sub">Track your trades. Review your decisions. Improve your process.</div></div>
    <div class="actions" style="margin:0"><button class="secondary" id="exportBtn">Export CSV</button><button class="secondary" id="exportPdfBtn">Export PDF</button><button class="secondary" id="clearBtn">Clear all</button></div>
  </header>

  <section class="stats">
    <div class="stat"><div class="label">Total trades</div><div class="value" id="total">0</div></div>
    <div class="stat"><div class="label">Net P/L</div><div class="value" id="net">$0.00</div></div>
    <div class="stat"><div class="label">Win rate</div><div class="value" id="winrate">0%</div></div>
    <div class="stat"><div class="label">Wins / Losses</div><div class="value" id="wl">0 / 0</div></div>
  </section>

  <main class="layout">
    <section class="panel">
      <h2 id="formTitle">Add a trade</h2>
      <form id="tradeForm">
        <div class="two">
          <div class="field"><label for="date">Date</label><input id="date" type="date" required></div>
          <div class="field"><label for="symbol">Symbol</label><input id="symbol" value="XAUUSD" required></div>
        </div>
        <div class="two">
          <div class="field"><label for="side">Direction</label><select id="side"><option>Buy</option><option>Sell</option></select></div>
          <div class="field"><label for="result">Result</label><select id="result"><option>Win</option><option>Loss</option><option>Break-even</option></select></div>
        </div>
        <div class="two">
          <div class="field"><label for="entry">Entry price</label><input id="entry" type="number" step="any" placeholder="e.g. 2650.50"></div>
          <div class="field"><label for="exit">Exit price</label><input id="exit" type="number" step="any" placeholder="e.g. 2655.50"></div>
        </div>
        <div class="two">
          <div class="field"><label for="lot">Lot size</label><input id="lot" type="number" step="any" min="0" placeholder="e.g. 0.01"></div>
          <div class="field"><label for="pnl">Profit / Loss ($)</label><input id="pnl" type="number" step="any" placeholder="e.g. 5 or -3" required></div>
        </div>
        <div class="field"><label for="entryType">Order Flow Entry Type</label><select id="entryType"><option>ID Candle Entry</option><option>Absorption Entry</option></select></div>
        <div class="field"><label for="notes">Mistakes / Lessons learned</label><textarea id="notes" placeholder="Why did you enter? What went well? What will you improve?"></textarea></div>
        <div class="actions"><button type="submit" id="saveBtn">Save trade</button><button type="button" class="secondary" id="cancelEdit" style="display:none">Cancel edit</button></div>
      </form>
      <div class="foot">Your journal is saved in this browser on this device. Export CSV regularly as a backup.</div>
    </section>

    <section class="panel">
      <div class="top" style="margin-bottom:8px"><h2 style="margin:0">Trade history</h2><span class="pill" id="countPill">0 records</span></div>
      <div class="table-wrap">
        <table><thead><tr><th>Date</th><th>Symbol</th><th>Side</th><th>Entry type</th><th>P/L</th><th>Notes</th><th>Action</th></tr></thead>
        <tbody id="tradeRows"><tr><td colspan="7" class="empty">No trades yet. Add your first trade.</td></tr></tbody></table>
      </div>
    </section>
  </main>
</div>
<script>
const KEY='simpleTradeJournal_v1';
let trades=JSON.parse(localStorage.getItem(KEY)||'[]'), editingId=null;
const $=id=>document.getElementById(id);
const money=n=>(n<0?'-$':'$')+Math.abs(n).toFixed(2);
function persist(){localStorage.setItem(KEY,JSON.stringify(trades));render()}
function render(){
  const total=trades.length, wins=trades.filter(t=>t.result==='Win').length, losses=trades.filter(t=>t.result==='Loss').length;
  const net=trades.reduce((s,t)=>s+Number(t.pnl||0),0);
  $('total').textContent=total;$('net').textContent=money(net);$('net').className='value '+(net>0?'green':net<0?'red':'');
  $('winrate').textContent=(total?(wins/total*100):0).toFixed(1)+'%';$('wl').textContent=wins+' / '+losses;$('countPill').textContent=total+' records';
  const rows=[...trades].sort((a,b)=>b.date.localeCompare(a.date)).map(t=>`<tr>
    <td>${esc(t.date)}</td><td><b>${esc(t.symbol)}</b></td><td>${esc(t.side)}</td><td>${esc(t.entryType || t.setup || "—")}</td>
    <td class="${t.pnl>0?'green':t.pnl<0?'red':''}">${money(Number(t.pnl))}</td>
    <td title="${esc(t.notes)}">${esc(t.notes||'—').slice(0,35)}</td>
    <td><button class="secondary small" onclick="editTrade('${t.id}')">Edit</button> <button class="danger small" onclick="deleteTrade('${t.id}')">Delete</button></td>
  </tr>`).join('');
  $('tradeRows').innerHTML=rows||'<tr><td colspan="7" class="empty">No trades yet. Add your first trade.</td></tr>';
}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function resetForm(){ $('tradeForm').reset();$('date').value=new Date().toISOString().slice(0,10);$('symbol').value='XAUUSD';editingId=null;$('formTitle').textContent='Add a trade';$('saveBtn').textContent='Save trade';$('cancelEdit').style.display='none';}
$('date').value=new Date().toISOString().slice(0,10);
$('tradeForm').addEventListener('submit',e=>{
 e.preventDefault();
 const t={id:editingId||String(Date.now()),date:$('date').value,symbol:$('symbol').value.trim().toUpperCase(),side:$('side').value,result:$('result').value,entry:$('entry').value,exit:$('exit').value,lot:$('lot').value,pnl:Number($('pnl').value),entryType:$('entryType').value,notes:$('notes').value.trim()};
 if(editingId) trades=trades.map(x=>x.id===editingId?t:x); else trades.push(t);
 persist();resetForm();
});
window.editTrade=id=>{const t=trades.find(x=>x.id===id);if(!t)return;editingId=id;for(const k of ['date','symbol','side','result','entry','exit','lot','pnl','entryType','notes'])$(k).value=(k==='entryType'?(t.entryType || 'ID Candle Entry'):t[k])??'';$('formTitle').textContent='Edit trade';$('saveBtn').textContent='Update trade';$('cancelEdit').style.display='inline-block';window.scrollTo({top:0,behavior:'smooth'})};
window.deleteTrade=id=>{if(confirm('Delete this trade?')){trades=trades.filter(t=>t.id!==id);persist();if(editingId===id)resetForm()}};
$('cancelEdit').onclick=resetForm;
$('clearBtn').onclick=()=>{if(confirm('Delete every saved trade? This cannot be undone.')){trades=[];persist();resetForm()}};

$('exportPdfBtn').onclick=()=>{
 const sorted=[...trades].sort((a,b)=>a.date.localeCompare(b.date));
 const net=trades.reduce((s,t)=>s+Number(t.pnl||0),0);
 const wins=trades.filter(t=>t.result==='Win').length;
 const losses=trades.filter(t=>t.result==='Loss').length;
 const rate=trades.length?(wins/trades.length*100):0;
 const rows=sorted.map(t=>`<tr>
   <td>${esc(t.date)}</td><td>${esc(t.symbol)}</td><td>${esc(t.side)}</td>
   <td>${esc(t.entryType||t.setup||'—')}</td><td>${esc(t.entry||'—')}</td><td>${esc(t.exit||'—')}</td>
   <td>${esc(t.lot||'—')}</td><td class="${Number(t.pnl)>=0?'pos':'neg'}">${money(Number(t.pnl))}</td>
   <td>${esc(t.notes||'—')}</td></tr>`).join('');
 const w=window.open('','_blank');
 if(!w){alert('Please allow pop-ups to export the PDF.');return;}
 w.document.write(`<!doctype html><html><head><meta charset="utf-8"><title>Trading Journal Report</title>
 <style>
 body{font-family:Arial,sans-serif;color:#172033;padding:28px}
 h1{margin:0 0 5px;font-size:24px}p{color:#586174;margin:0 0 18px}
 .summary{display:flex;gap:25px;flex-wrap:wrap;margin:18px 0 24px}
 .summary div{border:1px solid #d9deea;border-radius:8px;padding:10px 14px;min-width:100px}
 .summary b{display:block;font-size:18px;margin-top:4px}
 table{width:100%;border-collapse:collapse;font-size:10px}
 th,td{border:1px solid #d9deea;padding:7px;text-align:left;vertical-align:top}
 th{background:#edf1f8}.pos{color:#087a50}.neg{color:#c02e48}
 @page{size:landscape;margin:12mm}
 @media print{body{padding:0}}
 </style></head><body>
 <h1>Trading Journal Report</h1><p>Order Flow journal · Generated ${new Date().toLocaleString()}</p>
 <div class="summary">
 <div>Total trades<b>${trades.length}</b></div>
 <div>Net P/L<b>${money(net)}</b></div>
 <div>Win rate<b>${rate.toFixed(1)}%</b></div>
 <div>Wins / Losses<b>${wins} / ${losses}</b></div>
 </div>
 <table><thead><tr><th>Date</th><th>Symbol</th><th>Side</th><th>Entry type</th><th>Entry</th><th>Exit</th><th>Lot</th><th>P/L</th><th>Notes</th></tr></thead>
 <tbody>${rows||'<tr><td colspan="9">No trades recorded.</td></tr>'}</tbody></table>
 <script>window.onload=()=>window.print();<\/script></body></html>`);
 w.document.close();
};

$('exportBtn').onclick=()=>{
 const cols=['date','symbol','side','result','entry','exit','lot','pnl','entryType','notes'];
 const csv=[cols.join(','),...trades.map(t=>cols.map(k=>'"'+String(t[k]??'').replace(/"/g,'""')+'"').join(','))].join('\n');
 const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'}));a.download='trade-journal.csv';a.click();URL.revokeObjectURL(a.href);
};
render();
</script>
</body>
</html>
