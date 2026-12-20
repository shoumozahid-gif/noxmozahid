<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080d18">
<title>NOX Sensi Studio</title>
<style>
:root{--bg:#080d18;--panel:#111b2c;--panel2:#17243a;--line:#263650;--text:#eef4ff;--muted:#9fb0c9;--cyan:#36e0d0;--blue:#5b8cff;--gold:#ffc857}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 80% 0%,#142a48 0,transparent 35%),var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Noto Sans Bengali",sans-serif}
.wrap{max-width:760px;margin:auto;padding:20px 15px 44px}.hero{padding:25px 20px;border:1px solid #29405d;border-radius:22px;background:linear-gradient(135deg,#14243c,#101726 65%,#12333c);box-shadow:0 16px 45px #0006}
.logo{font-size:12px;letter-spacing:3px;color:var(--cyan);font-weight:800}.hero h1{font-size:clamp(27px,7vw,42px);margin:8px 0 5px}.hero p{margin:0;color:var(--muted);line-height:1.6}.tag{display:inline-block;margin-top:15px;border:1px solid #2e7776;color:#a4fff3;padding:6px 10px;border-radius:99px;font-size:12px}
.card{margin-top:16px;padding:18px;border:1px solid var(--line);border-radius:18px;background:linear-gradient(180deg,var(--panel),#0e1726)}
h2{font-size:18px;margin:0 0 14px}.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.field{min-width:0}.field.full{grid-column:1/-1}label{display:block;font-size:13px;color:#c7d5e9;margin-bottom:7px}input,select{width:100%;background:#0a1322;color:var(--text);border:1px solid #344864;border-radius:11px;padding:12px;font:inherit;outline:none}input:focus,select:focus{border-color:var(--cyan)}.hint{font-size:11px;color:var(--muted);margin-top:5px}.btn{width:100%;border:0;border-radius:12px;padding:14px;margin-top:15px;background:linear-gradient(90deg,var(--cyan),#5e9dff);color:#06121c;font-weight:900;font-size:15px}
.results{display:none}.resultgrid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.result{background:var(--panel2);border:1px solid #2b405d;padding:13px;border-radius:13px}.result small{display:block;color:var(--muted);font-size:12px}.result strong{display:block;font-size:25px;margin-top:4px;color:var(--cyan);font-variant-numeric:tabular-nums}.notice{font-size:12px;color:#c1cde0;line-height:1.6;border-left:3px solid var(--gold);padding:9px 11px;background:#29241455;border-radius:7px;margin-top:13px}
.actions{display:flex;gap:10px;flex-wrap:wrap}.actions button{flex:1;min-width:130px;background:#1b2d47;color:var(--text);border:1px solid #385273;border-radius:10px;padding:11px;font-weight:700}
footer{text-align:center;color:#8192aa;font-size:11px;margin-top:20px;line-height:1.7}
@media(max-width:440px){.grid{grid-template-columns:1fr}.field.full{grid-column:auto}.wrap{padding:13px 11px 35px}.card{padding:15px}}
</style>
</head>
<body>
<main class="wrap">
<section class="hero">
 <div class="logo">NOX GAMING TOOLS</div>
 <h1>NOX Sensi Studio</h1>
 <p>তোমার ফোনের RAM ও মডেল অনুযায়ী Free Fire-এর জন্য একটি শুরু করার মতো sensitivity profile তৈরি করো।</p>
 <span class="tag">MOBILE FRIENDLY • SHAREABLE • FREE</span>
</section>
<section class="card">
 <h2>📱 তোমার ফোনের তথ্য</h2>
 <div class="grid">
  <div class="field full"><label for="phone">মোবাইলের নাম / মডেল</label><input id="phone" placeholder="যেমন: Samsung A12 / Redmi 9"></div>
  <div class="field"><label for="ram">RAM</label><select id="ram"><option value="2">2 GB</option><option value="3">3 GB</option><option value="4" selected>4 GB</option><option value="6">6 GB</option><option value="8">8 GB</option><option value="12">12 GB</option></select></div>
  <div class="field"><label for="version">গেম আপডেট</label><input id="version" placeholder="যেমন: OB update"></div>
  <div class="field"><label for="style">খেলার ধরন</label><select id="style"><option value="steady">Steady / Control</option><option value="drag" selected>Drag Headshot Practice</option><option value="rush">Rush / Fast Movement</option></select></div>
  <div class="field"><label for="screen">স্ক্রিন</label><select id="screen"><option value="60">60 Hz / সাধারণ</option><option value="90">90 Hz</option><option value="120">120 Hz</option><option value="unknown">জানি না</option></select></div>
  <div class="field"><label for="fire">Fire button size</label><input id="fire" type="range" min="35" max="70" value="50" oninput="fireVal.textContent=this.value+'%'"><div class="hint">নির্বাচিত: <b id="fireVal">50%</b></div></div>
  <div class="field"><label for="dpi">বর্তমান DPI (ঐচ্ছিক)</label><input id="dpi" type="number" min="320" max="800" placeholder="না জানলে ফাঁকা রাখো"><div class="hint">DPI না বদলালেও হবে।</div></div>
 </div>
 <button class="btn" onclick="makeProfile()">আমার সেটিংস তৈরি করো</button>
</section>
<section class="card results" id="results">
 <h2>🎯 তোমার প্রস্তাবিত সেটিংস</h2>
 <div class="resultgrid" id="resultgrid"></div>
 <div class="notice" id="note"></div>
 <div class="actions"><button onclick="copyProfile()">📋 কপি করো</button><button onclick="shareProfile()">↗ বন্ধুদের পাঠাও</button></div>
</section>
<footer>NOX Sensi Studio • এটি একটি fan-made settings guide, official Garena tool নয়।<br>সেটিংস ফোন, গেম আপডেট ও ব্যক্তিগত অভ্যাস অনুযায়ী বদলাতে পারে। DPI পরিবর্তন বাধ্যতামূলক নয়।</footer>
</main>
<script>
let currentText='';
function makeProfile(){
 const ram=Number(document.getElementById('ram').value), style=document.getElementById('style').value;
 const phone=document.getElementById('phone').value.trim()||'ফোনের মডেল দেওয়া হয়নি';
 const ver=document.getElementById('version').value.trim()||'সর্বশেষ ইনস্টল করা আপডেট';
 const screen=document.getElementById('screen').value;
 const fire=Number(document.getElementById('fire').value);
 const low=ram<=3, mid=ram<=4;
 let base=low?{general:170,red:165,scope2:155,scope4:145,sniper:90,free:150}:mid?{general:180,red:175,scope2:165,scope4:155,sniper:95,free:160}:{general:190,red:185,scope2:175,scope4:165,sniper:100,free:170};
 if(style==='steady'){base.general-=15;base.red-=15;base.scope2-=12;base.scope4-=10;base.free-=10}
 if(style==='rush'){base.general+=5;base.red+=5;base.free+=5}
 if(screen==='120'){base.general=Math.min(200,base.general+3);base.red=Math.min(200,base.red+3)}
 if(screen==='90'){base.general=Math.min(200,base.general+2);base.red=Math.min(200,base.red+2)}
 const fireSize=fire;
 const givenDpi=Number(document.getElementById('dpi').value);
 const dpiAdvice=givenDpi>=320&&givenDpi<=800?givenDpi+' (তোমার দেওয়া বর্তমান DPI; বদলানোর দরকার নেই)':'ফোনের ডিফল্ট DPI রাখো';
 const rows=[['General',base.general],['Red Dot',base.red],['2x Scope',base.scope2],['4x Scope',base.scope4],['Sniper Scope',base.sniper],['Free Look',base.free],['Fire Button',fireSize+'%'],['DPI পরামর্শ',dpiAdvice]];
 document.getElementById('resultgrid').innerHTML=rows.map(r=>`<div class="result"><small>${r[0]}</small><strong style="font-size:${typeof r[1]==='number'?25:16}px">${r[1]}</strong></div>`).join('');
 const note=`ডিভাইস: ${phone} • RAM: ${ram} GB • গেম: ${ver}. এগুলো শুরুর প্রস্তাব, নিশ্চিত headshot বা জয়ের গ্যারান্টি নয়। Training Ground-এ অল্প অল্প করে পরীক্ষা করে নিজের আরামের মতো ঠিক করো। DPI/Developer options না বুঝে পরিবর্তন কোরো না।`;
 document.getElementById('note').textContent=note;
 currentText=`NOX Sensi Studio\nফোন: ${phone}\nRAM: ${ram} GB\nগেম: ${ver}\n`+rows.map(r=>r[0]+': '+r[1]).join('\n')+'\n'+note;
 document.getElementById('results').style.display='block';
 document.getElementById('results').scrollIntoView({behavior:'smooth'});
}
function copyProfile(){if(!currentText)return; if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(currentText).then(()=>alert('সেটিংস কপি হয়েছে!')).catch(()=>fallbackCopy())}else fallbackCopy()}
function fallbackCopy(){let t=document.createElement('textarea');t.value=currentText;document.body.appendChild(t);t.select();document.execCommand('copy');t.remove();alert('সেটিংস কপি হয়েছে!')}
function shareProfile(){if(!currentText)return;if(navigator.share){navigator.share({title:'NOX Sensi Studio',text:currentText}).catch(()=>{})}else copyProfile()}
</script>
</body>
</html>
