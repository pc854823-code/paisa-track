
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#16864a">
<title>PaisaTrack – लेन-देन डायरी</title>
<style>
:root{--saffron:#f28c28;--green:#16864a;--ink:#17212b;--muted:#687386;--bg:#f4f6f8;--card:#fff;--line:#e5e9ef}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:Arial,"Noto Sans Devanagari",sans-serif}
header{background:linear-gradient(110deg,#fff1e2 0%,#fff 48%,#e8f6ed 100%);padding:20px 16px 16px;border-bottom:3px solid var(--green)}
.head-row{display:flex;align-items:center;justify-content:space-between;gap:10px}
h1{margin:0;font-size:25px}header p{margin:6px 0 0;color:var(--muted);font-size:14px}
main{max-width:760px;margin:auto;padding:14px}
.language{width:auto;min-height:42px;padding:7px 10px;font-size:14px}
.summary{display:grid;grid-template-columns:repeat(3,1fr);gap:9px;margin-bottom:14px}
.stat{background:var(--card);border:1px solid var(--line);border-radius:13px;padding:12px 9px;min-width:0}
.stat small{display:block;color:var(--muted);font-size:12px;margin-bottom:7px}
.stat strong{font-size:clamp(15px,4vw,20px);overflow-wrap:anywhere}
.income strong{color:var(--green)}.expense strong{color:#c64c42}.balance strong{color:#2459a6}
.panel{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:15px;margin-bottom:14px;box-shadow:0 2px 8px #14243a08}
h2{font-size:18px;margin:0 0 13px}
.tabs{display:flex;gap:8px;margin-bottom:13px}.tabs button{flex:1}
button{border:0;border-radius:10px;padding:11px 13px;font-size:14px;font-weight:700;cursor:pointer}
button:active{transform:scale(.985)}
.tab{background:#edf0f4;color:#394555}.tab.active.in{background:#e3f4e9;color:#14743e}.tab.active.out{background:#fff0ed;color:#b63e35}
label{display:block;font-size:13px;font-weight:700;margin:10px 0 5px}
input,select{width:100%;padding:13px;border:1px solid #cbd5e1;border-radius:11px;font-size:16px;background:#fff;color:var(--ink);min-height:48px}
input[type=date]{display:block;width:100%;min-width:0;min-height:54px;appearance:auto;-webkit-appearance:auto;color-scheme:light;cursor:pointer;touch-action:manipulation;padding:12px;font-size:16px}
.date-wrap{display:grid;grid-template-columns:1fr auto;gap:6px;align-items:stretch}
.date-open{background:linear-gradient(135deg,#eaf2ff,#d8e7ff);color:#244b91;border:1px solid #bfd3f8;padding:8px 10px;font-size:12px;white-space:nowrap}
input:focus,select:focus{outline:3px solid #f6b65b55;border-color:#ed982f}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.primary{width:100%;margin-top:14px;background:linear-gradient(100deg,#13834a,#21a765);color:white;box-shadow:0 3px 8px #16864a35}
.primary.outbtn{background:#c64c42}
.secondary{width:100%;margin-top:9px;background:#687386;color:white}
.transfer-btn{width:100%;background:linear-gradient(110deg,#13834a,#21a765);color:#fff;border:1px solid #13834a;box-shadow:0 2px 7px #16864a30}
.notice{font-size:12px;color:var(--muted);line-height:1.5;margin-top:9px}
.entry{display:flex;align-items:center;gap:10px;border:1px solid var(--line);border-radius:11px;padding:11px;margin-top:9px}
.entry .info{flex:1;min-width:0}.entry .name{font-weight:700;overflow-wrap:anywhere}
.entry .meta{font-size:12px;color:var(--muted);margin-top:4px;line-height:1.5}
.amount{font-weight:800;white-space:nowrap}.amount.in{color:var(--green)}.amount.out{color:#c64c42}
.entry-actions{display:flex;gap:5px;margin-top:7px}.entry-actions button{padding:7px 9px;font-size:12px;background:#edf0f4;color:#354052}
.entry-actions .del{background:#fff0ed;color:#b63e35}
.empty{text-align:center;color:var(--muted);padding:22px 8px;font-size:14px}
.search{margin-bottom:10px}
footer{text-align:center;color:#7a8491;font-size:12px;padding:14px 8px 22px}
.hidden{display:none!important}
.modal-layer{position:fixed;inset:0;background:#10182799;z-index:9999;display:flex;align-items:center;justify-content:center;padding:20px}
.modal-card{width:min(100%,360px);background:#fff;border-radius:18px;padding:21px;text-align:center;box-shadow:0 16px 55px #0004}
.modal-card h2{margin:0 0 9px}.modal-card p{color:#596579;line-height:1.5;margin:0 0 16px}
.modal-actions{display:flex;gap:9px;flex-wrap:wrap}.modal-actions button{flex:1;min-width:100px;min-height:44px;background:#edf1f6;color:#344054}
.modal-actions .danger{background:linear-gradient(100deg,#d94a3e,#b92f28);color:#fff}
.modal-actions .good{background:linear-gradient(100deg,#13834a,#21a765);color:#fff}
@media(max-width:430px){.summary{gap:6px}.stat{padding:10px 7px}.stat small{font-size:11px}.row{grid-template-columns:1fr}.entry{flex-wrap:wrap}.entry .info{min-width:55%}}
</style>
</head>
<body>
<header><div class="head-row"><div><h1>PaisaTrack</h1><p data-i18n="tagline">आपकी आसान लेन-देन डायरी</p></div>
<select id="languageSelect" class="language" aria-label="Language"><option value="hi">हिंदी</option><option value="en">English</option></select></div></header>
<main>
<section class="summary">
<div class="stat income"><small data-i18n="income">कुल लेन (आया)</small><strong id="totalIn">₹0</strong></div>
<div class="stat expense"><small data-i18n="expense">कुल खर्च (गया)</small><strong id="totalOut">₹0</strong></div>
<div class="stat balance"><small data-i18n="balance">बाकी बैलेंस</small><strong id="balance">₹0</strong></div>
</section>
<section class="panel">
<h2 id="formTitle">नई एंट्री जोड़ें</h2>
<div class="tabs">
<button type="button" class="tab active in" id="inTab">＋ लेन (पैसा आया)</button>
<button type="button" class="tab" id="outTab">− खर्च (पैसा गया)</button>
</div>
<form id="entryForm">
<div class="row">
<div><label for="amount" data-i18n="amount">रकम (₹) *</label><input id="amount" type="number" min="0.01" step="0.01" inputmode="decimal" placeholder="जैसे 500" required></div>
<div><label for="date" data-i18n="date">तारीख *</label><div class="date-wrap"><input id="date" type="date" required><button type="button" class="date-open" id="openDate">📅 तारीख चुनें</button></div></div>
</div>
<label for="person" data-i18n="person">किससे / किसको *</label><input id="person" type="text" maxlength="70" placeholder="नाम लिखें" required>
<label for="note" data-i18n="note">विवरण (वैकल्पिक)</label><input id="note" type="text" maxlength="120" placeholder="जैसे वेतन, सामान, उधार">
<button class="primary" id="saveBtn" type="submit">एंट्री सेव करें</button>
<button class="secondary hidden" id="cancelEdit" type="button">एडिट रद्द करें</button>
</form>
</section>
<section class="panel">
<h2 data-i18n="entries">हिसाब की एंट्री</h2>
<input class="search" id="search" type="search" placeholder="नाम या विवरण खोजें..." aria-label="Search">
<div id="entries"></div>
</section>
<section class="panel">
<h2 data-i18n="transferHeading">डेटा ट्रांसफर</h2>
<button type="button" class="transfer-btn" id="transferButton" data-i18n="transferButton">⇄ Data Transfer</button>
<p class="notice" data-i18n="transferNote">इस बटन से दूसरे फोन में डेटा भेजें या दूसरे फोन से डेटा लें।</p>
</section>
<input id="restoreFile" class="hidden" type="file" accept=".json,application/json">
<footer>© PaisaTrack. All rights reserved.</footer>
</main>

<div id="confirmLayer" class="modal-layer hidden" role="dialog" aria-modal="true" aria-labelledby="confirmTitle">
<div class="modal-card"><h2 id="confirmTitle">डिलीट की पुष्टि</h2><p id="confirmMessage">क्या आप यह एंट्री डिलीट करना चाहते हैं?</p>
<div class="modal-actions"><button type="button" id="confirmCancel">Cancel</button><button type="button" class="danger" id="confirmOK">OK, Delete</button></div></div></div>

<div id="transferLayer" class="modal-layer hidden" role="dialog" aria-modal="true" aria-labelledby="transferTitle">
<div class="modal-card"><h2 id="transferTitle">डेटा ट्रांसफर</h2><p id="transferMessage">डेटा भेजें या दूसरे फोन से लें।</p>
<div class="modal-actions"><button type="button" class="good" id="sendData">डेटा भेजें</button><button type="button" class="good" id="receiveData">डेटा लें</button><button type="button" id="transferClose">बंद करें</button></div></div></div>

<div id="restoreLayer" class="modal-layer hidden" role="dialog" aria-modal="true" aria-labelledby="restoreTitle">
<div class="modal-card"><h2 id="restoreTitle">Restore की पुष्टि</h2><p id="restoreMessage">Backup से मौजूदा हिसाब बदल जाएगा। जारी रखें?</p>
<div class="modal-actions"><button type="button" id="restoreCancel">Cancel</button><button type="button" class="good" id="restoreOK">Restore</button></div></div></div>

<script>
'use strict';
const STORAGE_KEY='paisatrack_ledger_v2';
let records=[];
let currentType='in';
let editingId=null;
let pendingDeleteId=null;
let pendingRestoreRecords=null;
let currentLanguage='hi';

const T={
hi:{
tagline:'आपकी आसान लेन-देन डायरी',income:'कुल लेन (आया)',expense:'कुल खर्च (गया)',balance:'बाकी बैलेंस',
newEntry:'नई एंट्री जोड़ें',incomeTab:'＋ लेन (पैसा आया)',expenseTab:'− खर्च (पैसा गया)',
amount:'रकम (₹) *',date:'तारीख *',chooseDate:'📅 तारीख चुनें',person:'किससे / किसको *',
note:'विवरण (वैकल्पिक)',save:'एंट्री सेव करें',cancelEdit:'एडिट रद्द करें',
entries:'हिसाब की एंट्री',search:'नाम या विवरण खोजें...',transferHeading:'डेटा ट्रांसफर',
transferButton:'⇄ Data Transfer',transferNote:'एक फोन से डेटा भेजें या दूसरे फोन से Backup फाइल लें।',
transferTitle:'डेटा ट्रांसफर',transferMessage:'डेटा भेजें या दूसरे फोन से लें।',sendData:'डेटा भेजें',receiveData:'डेटा लें',close:'बंद करें',
empty:'अभी कोई एंट्री नहीं है। ऊपर से पहली एंट्री जोड़ें।',edit:'Edit',delete:'Delete',
incomeType:'लेन',expenseType:'खर्च',editTitle:'एंट्री एडिट करें',saveChanges:'बदलाव सेव करें',
deleteTitle:'डिलीट की पुष्टि',deleteConfirm:'क्या यह एंट्री हमेशा के लिए डिलीट करनी है?',
cancel:'Cancel',okDelete:'OK, Delete',amountError:'कृपया सही रकम लिखें।',requiredError:'नाम और तारीख भरें।',
notFound:'यह एंट्री नहीं मिली।',badBackup:'यह Backup फाइल सही नहीं है या पढ़ी नहीं जा सकी।',
restoreTitle:'Restore की पुष्टि',restorePrompt:'Backup से मौजूदा हिसाब बदल जाएगा। जारी रखें?',
restoreSuccess:'Backup सफलतापूर्वक Restore हो गया।',readError:'फाइल पढ़ने में समस्या आई।',
noData:'भेजने के लिए अभी कोई एंट्री नहीं है।',shareFallback:'शेयर उपलब्ध नहीं है। Backup फाइल डाउनलोड कर दी गई है। इसे दूसरे फोन में भेजें।',
sendReady:'डेटा शेयर करने के लिए तैयार है।',restoreCount:'एंट्री Restore होंगी। इससे अभी का हिसाब बदल जाएगा। जारी रखें?'
},
en:{
tagline:'Your simple transaction diary',income:'Total Income',expense:'Total Expense',balance:'Current Balance',
newEntry:'Add New Entry',incomeTab:'＋ Income (Money In)',expenseTab:'− Expense (Money Out)',
amount:'Amount (₹) *',date:'Date *',chooseDate:'📅 Choose date',person:'From / To *',
note:'Details (optional)',save:'Save Entry',cancelEdit:'Cancel Edit',
entries:'Transaction Entries',search:'Search name or details...',transferHeading:'Data Transfer',
transferButton:'⇄ Data Transfer',transferNote:'Send data from this phone or receive a backup file on another phone.',
transferTitle:'Data Transfer',transferMessage:'Send data or receive it from another phone.',sendData:'Send Data',receiveData:'Receive Data',close:'Close',
empty:'No entries yet. Add your first entry above.',edit:'Edit',delete:'Delete',
incomeType:'Income',expenseType:'Expense',editTitle:'Edit Entry',saveChanges:'Save Changes',
deleteTitle:'Confirm Delete',deleteConfirm:'Permanently delete this entry?',
cancel:'Cancel',okDelete:'OK, Delete',amountError:'Please enter a valid amount.',requiredError:'Please enter name and date.',
notFound:'Entry not found.',badBackup:'This backup file is invalid or could not be read.',
restoreTitle:'Confirm Restore',restorePrompt:'Restoring will replace the current ledger. Continue?',
restoreSuccess:'Backup restored successfully.',readError:'There was a problem reading the file.',
noData:'There are no entries to send yet.',shareFallback:'Sharing is unavailable. A backup file has been downloaded. Send it to the other phone.',
sendReady:'Data is ready to share.',restoreCount:'entries will be restored and replace the current data. Continue?'
}
};
const $=id=>document.getElementById(id);
function tr(k){return T[currentLanguage][k]||T.hi[k]||k;}
function todayLocal(){const d=new Date();return [d.getFullYear(),String(d.getMonth()+1).padStart(2,'0'),String(d.getDate()).padStart(2,'0')].join('-');}
function money(n){return '₹'+Number(n||0).toLocaleString('en-IN',{maximumFractionDigits:2});}
function makeId(){return 'pt-'+Date.now().toString(36)+'-'+Math.random().toString(36).slice(2,10);}
function saveData(){try{localStorage.setItem(STORAGE_KEY,JSON.stringify(records));return true;}catch(e){alert(currentLanguage==='en'?'Could not save data. Check phone storage.':'डेटा सेव नहीं हुआ। फोन की स्टोरेज जांचें।');return false;}}
function loadData(){
 try{
  const raw=localStorage.getItem(STORAGE_KEY);
  if(!raw){records=[];return;}
  const parsed=JSON.parse(raw);
  if(!Array.isArray(parsed))throw new Error('bad data');
  records=parsed.filter(validRecord).map((x,i)=>({...x,id:String(x.id||makeId()),createdAt:Number(x.createdAt)||i}));
 }catch(e){records=[];alert(currentLanguage==='en'?'Saved data could not be read.':'सेव किया डेटा पढ़ा नहीं जा सका।');}
}
function validRecord(x){
 return !!x&&typeof x==='object'&&['in','out'].includes(x.type)&&Number.isFinite(Number(x.amount))&&Number(x.amount)>0&&String(x.person||'').trim().length>0&&/^\d{4}-\d{2}-\d{2}$/.test(String(x.date||''));
}
function applyLanguage(lang){
 currentLanguage=lang==='en'?'en':'hi';document.documentElement.lang=currentLanguage;
 document.querySelectorAll('[data-i18n]').forEach(el=>{const k=el.dataset.i18n;if(T[currentLanguage][k])el.textContent=tr(k);});
 $('inTab').textContent=tr('incomeTab');$('outTab').textContent=tr('expenseTab');
 $('openDate').textContent=tr('chooseDate');$('person').placeholder=currentLanguage==='en'?'Enter name':'नाम लिखें';
 $('note').placeholder=currentLanguage==='en'?'e.g. Salary, items, loan':'जैसे वेतन, सामान, उधार';
 $('amount').placeholder=currentLanguage==='en'?'e.g. 500':'जैसे 500';$('search').placeholder=tr('search');
 $('cancelEdit').textContent=tr('cancelEdit');$('confirmCancel').textContent=tr('cancel');
 $('confirmOK').textContent=tr('okDelete');$('transferTitle').textContent=tr('transferTitle');
 $('transferMessage').textContent=tr('transferMessage');$('sendData').textContent=tr('sendData');
 $('receiveData').textContent=tr('receiveData');$('transferClose').textContent=tr('close');
 $('restoreTitle').textContent=tr('restoreTitle');$('restoreCancel').textContent=tr('cancel');
 $('restoreOK').textContent='Restore';if(!editingId)$('formTitle').textContent=tr('newEntry');
 $('saveBtn').textContent=editingId?tr('saveChanges'):tr('save');renderEntries();
}
function setType(type){
 currentType=type;$('inTab').classList.toggle('active',type==='in');$('outTab').classList.toggle('active',type==='out');
 $('inTab').classList.toggle('in',type==='in');$('outTab').classList.toggle('out',type==='out');
 $('saveBtn').classList.toggle('outbtn',type==='out');
}
function updateSummary(){
 const inc=records.filter(x=>x.type==='in').reduce((s,x)=>s+Number(x.amount),0);
 const out=records.filter(x=>x.type==='out').reduce((s,x)=>s+Number(x.amount),0);
 $('totalIn').textContent=money(inc);$('totalOut').textContent=money(out);$('balance').textContent=money(inc-out);
}
function escapeHTML(v){return String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function renderEntries(){
 const q=$('search').value.trim().toLowerCase();
 const list=records.filter(x=>(String(x.person)+' '+String(x.note||'')).toLowerCase().includes(q))
 .sort((a,b)=>b.date.localeCompare(a.date)||(Number(b.createdAt)||0)-(Number(a.createdAt)||0));
 if(!list.length){$('entries').innerHTML='<div class="empty">'+tr('empty')+'</div>';return;}
 $('entries').innerHTML=list.map(x=>`<div class="entry"><div class="info">
 <div class="name">${escapeHTML(x.person)}</div>
 <div class="meta">${escapeHTML(x.date)}${x.note?' · '+escapeHTML(x.note):''} · ${x.type==='in'?tr('incomeType'):tr('expenseType')}</div>
 <div class="entry-actions"><button type="button" data-edit="${escapeHTML(x.id)}">${tr('edit')}</button><button type="button" class="del" data-delete="${escapeHTML(x.id)}">${tr('delete')}</button></div>
 </div><div class="amount ${x.type}">${x.type==='in'?'+':'−'}${money(x.amount)}</div></div>`).join('');
}
function renderAll(){updateSummary();renderEntries();}
function resetForm(){
 editingId=null;$('entryForm').reset();$('formTitle').textContent=tr('newEntry');
 $('saveBtn').textContent=tr('save');$('cancelEdit').classList.add('hidden');
 $('date').value=todayLocal();setType('in');
}
$('inTab').addEventListener('click',()=>setType('in'));
$('outTab').addEventListener('click',()=>setType('out'));
$('cancelEdit').addEventListener('click',resetForm);
$('search').addEventListener('input',renderEntries);
$('entries').addEventListener('click',e=>{
 const edit=e.target.closest('[data-edit]');const del=e.target.closest('[data-delete]');
 if(edit)editEntry(edit.dataset.edit);if(del)askDelete(del.dataset.delete);
});
$('entryForm').addEventListener('submit',e=>{
 e.preventDefault();
 const amount=Number($('amount').value),person=$('person').value.trim(),date=$('date').value;
 if(!Number.isFinite(amount)||amount<=0){alert(tr('amountError'));return;}
 if(!person||!date){alert(tr('requiredError'));return;}
 const data={type:currentType,amount,person,date,note:$('note').value.trim()};
 if(editingId){
  const i=records.findIndex(x=>x.id===editingId);if(i<0){alert(tr('notFound'));resetForm();return;}
  records[i]={...records[i],...data};
 }else{records.push({...data,id:makeId(),createdAt:Date.now()});}
 if(saveData()){resetForm();renderAll();}
});
function editEntry(id){
 const x=records.find(r=>r.id===id);if(!x)return;
 editingId=id;setType(x.type);$('amount').value=x.amount;$('person').value=x.person;
 $('date').value=x.date;$('note').value=x.note||'';$('formTitle').textContent=tr('editTitle');
 $('saveBtn').textContent=tr('saveChanges');$('cancelEdit').classList.remove('hidden');
 $('amount').scrollIntoView({behavior:'smooth',block:'center'});
}
function askDelete(id){
 const x=records.find(r=>r.id===id);if(!x)return;pendingDeleteId=id;
 $('confirmTitle').textContent=tr('deleteTitle');
 $('confirmMessage').textContent=tr('deleteConfirm')+' ('+x.person+' · '+money(x.amount)+')';
 $('confirmLayer').classList.remove('hidden');
}
function closeDelete(){pendingDeleteId=null;$('confirmLayer').classList.add('hidden');}
$('confirmCancel').addEventListener('click',closeDelete);
$('confirmOK').addEventListener('click',()=>{
 if(!pendingDeleteId)return;
 const id=pendingDeleteId;records=records.filter(r=>r.id!==id);
 if(editingId===id)resetForm();
 if(saveData())renderAll();closeDelete();
});
$('transferButton').addEventListener('click',()=>$('transferLayer').classList.remove('hidden'));
$('transferClose').addEventListener('click',()=>$('transferLayer').classList.add('hidden'));
function makeBackup(){return {app:'PaisaTrack',version:2,createdAt:new Date().toISOString(),records};}
function downloadBackup(){
 const blob=new Blob([JSON.stringify(makeBackup(),null,2)],{type:'application/json'});
 const url=URL.createObjectURL(blob);const a=document.createElement('a');
 a.href=url;a.download='PaisaTrack-Backup.json';document.body.appendChild(a);a.click();a.remove();
 setTimeout(()=>URL.revokeObjectURL(url),1000);
}
$('sendData').addEventListener('click',async()=>{
 $('transferLayer').classList.add('hidden');
 if(!records.length){alert(tr('noData'));return;}
 const json=JSON.stringify(makeBackup(),null,2);
 try{
  const file=new File([json],'PaisaTrack-Backup.json',{type:'application/json'});
  if(navigator.share&&(!navigator.canShare||navigator.canShare({files:[file]}))){
   await navigator.share({title:'PaisaTrack Data',text:'PaisaTrack transaction data',files:[file]});return;
  }
 }catch(err){if(err&&err.name==='AbortError')return;}
 downloadBackup();alert(tr('shareFallback'));
});
$('receiveData').addEventListener('click',()=>{
 $('transferLayer').classList.add('hidden');$('restoreFile').click();
});
$('restoreFile').addEventListener('change',e=>{
 const file=e.target.files&&e.target.files[0];if(!file)return;
 const reader=new FileReader();
 reader.onload=()=>{
  try{
   const obj=JSON.parse(reader.result);const incoming=Array.isArray(obj)?obj:obj.records;
   if(!Array.isArray(incoming)||incoming.some(x=>!validRecord(x)))throw new Error('invalid');
   pendingRestoreRecords=incoming.map((x,i)=>({...x,id:String(x.id||makeId()),amount:Number(x.amount),person:String(x.person).trim(),note:String(x.note||''),createdAt:Number(x.createdAt)||Date.now()+i}));
   $('restoreMessage').textContent=pendingRestoreRecords.length+' '+tr('restoreCount');
   $('restoreLayer').classList.remove('hidden');
  }catch(err){alert(tr('badBackup'));}
  finally{e.target.value='';}
 };
 reader.onerror=()=>{alert(tr('readError'));e.target.value='';};
 reader.readAsText(file);
});
$('restoreCancel').addEventListener('click',()=>{$('restoreLayer').classList.add('hidden');pendingRestoreRecords=null;});
$('restoreOK').addEventListener('click',()=>{
 if(!pendingRestoreRecords)return;
 const previous=records;records=pendingRestoreRecords;pendingRestoreRecords=null;
 if(saveData()){resetForm();renderAll();alert(tr('restoreSuccess'));}
 else records=previous;
 $('restoreLayer').classList.add('hidden');
});
function openDatePicker(){
 const f=$('date');
 try{if(typeof f.showPicker==='function'){f.showPicker();return;}}catch(err){}
 f.focus();f.click();
}
$('openDate').addEventListener('click',openDatePicker);
$('languageSelect').addEventListener('change',e=>applyLanguage(e.target.value));
loadData();$('date').value=todayLocal();applyLanguage('hi');renderAll();
</script>
</body>
</html>
