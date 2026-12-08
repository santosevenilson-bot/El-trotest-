<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0b1220">
<title>EletroTest PRO | Simulador elétrico</title>
<style>
:root{--bg:#080e19;--panel:#111c2d;--panel2:#16243a;--line:#263b56;--cyan:#20d9f5;--green:#39e69a;--yellow:#ffd166;--red:#ff647c;--muted:#9db0c8}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 80% 0%,#10243a 0,#080e19 42%);color:#edf7ff;font-family:Arial,sans-serif;min-height:100vh}
header{height:70px;display:flex;align-items:center;justify-content:space-between;padding:0 22px;border-bottom:1px solid #203149;background:#0b1422ee;position:sticky;top:0;z-index:5}
.brand{font-weight:800;letter-spacing:1px;font-size:20px}.brand span{color:var(--cyan)}.tag{color:var(--muted);font-size:12px}
.menu{display:flex;gap:8px;flex-wrap:wrap}.menu button,.btn{border:1px solid #29425e;background:#142238;color:#eaf8ff;border-radius:9px;padding:10px 13px;cursor:pointer;font-weight:700}.menu button.active,.btn.primary{background:var(--cyan);color:#04121b;border-color:var(--cyan)}button:hover{filter:brightness(1.12)}
main{max-width:1250px;margin:auto;padding:22px}.hero{padding:26px;border:1px solid #23415c;border-radius:18px;background:linear-gradient(120deg,#10283b,#111a2b 65%,#102d36);margin-bottom:18px}
h1{margin:0 0 8px;font-size:clamp(25px,4vw,38px)}h1 em{font-style:normal;color:var(--cyan)}p{color:var(--muted);line-height:1.5;margin:7px 0}
.notice{border:1px solid #725a24;background:#2b2415;color:#ffe6a4;padding:12px 14px;border-radius:10px;font-size:13px;margin-top:15px}
.layout{display:grid;grid-template-columns:260px 1fr;gap:16px}.panel{background:#101b2b;border:1px solid #23364f;border-radius:15px;padding:16px;min-width:0}
h2{font-size:18px;margin:0 0 13px}h3{font-size:14px;color:#cde6f6;margin:15px 0 8px}
.field{width:100%;padding:11px;border-radius:9px;border:1px solid #30445e;background:#0b1422;color:white;margin:5px 0 12px}
.palette{display:grid;gap:8px}.part{padding:11px;border-radius:10px;border:1px solid #2a405a;background:#142238;color:#eaf7ff;text-align:left;cursor:pointer}.part small{display:block;color:var(--muted);margin-top:4px;font-weight:400}
.workspace-head{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:12px}
.board{position:relative;min-height:380px;border:1px dashed #3b5978;border-radius:13px;background-color:#0a1422;background-image:linear-gradient(#17273a 1px,transparent 1px),linear-gradient(90deg,#17273a 1px,transparent 1px);background-size:24px 24px;overflow:hidden;padding:18px}
.hint{font-size:12px;color:var(--muted);margin:0 0 12px}
.component{position:relative;display:inline-block;vertical-align:top;width:145px;min-height:100px;background:#172a40;border:1px solid #3a5875;border-radius:12px;padding:12px;margin:12px;text-align:center;box-shadow:0 7px 18px #0005}
.component.selected{outline:2px solid var(--cyan)}.symbol{font-size:28px;margin:4px}.component strong{display:block;font-size:13px}.component small{color:var(--muted);font-size:11px}
.terminals{display:flex;justify-content:space-around;margin-top:12px;gap:8px}.terminal{width:22px;height:22px;border-radius:50%;border:2px solid #d9efff;background:#243c55;color:white;font-size:9px;display:grid;place-items:center;cursor:pointer;padding:0}.terminal.connected{background:var(--green);border-color:var(--green);color:#042116}
.wire{height:3px;background:var(--green);margin:7px auto;width:70%;border-radius:5px}
.status{padding:12px;border-radius:10px;background:#0b1524;border:1px solid #263d57;margin-top:12px;font-size:13px;line-height:1.5}
.status.good{border-color:#1f7959;color:#9af5c8}.status.warn{border-color:#80652c;color:#ffe2a0}.status.bad{border-color:#804052;color:#ffb2bf}
.steps{display:flex;gap:7px;flex-wrap:wrap;margin:12px 0}.step{font-size:11px;padding:7px 9px;border-radius:20px;background:#1a2a40;color:#9db0c8}.step.done{background:#123e34;color:#8cf2c1}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:13px}.result{font-weight:700;color:var(--cyan)}.hidden{display:none}
footer{text-align:center;color:#70849c;font-size:11px;padding:25px}
@media(max-width:800px){.layout{grid-template-columns:1fr}header{height:auto;padding:14px;align-items:flex-start;gap:10px;flex-direction:column}.menu{width:100%}.menu button{flex:1}.board{min-height:330px}.component{width:125px;margin:7px}}
</style>
</head>
<body>
<header>
 <div><div class="brand">ELETROTEST <span>PRO</span></div><div class="tag">Laboratório virtual de aprendizagem elétrica</div></div>
 <nav class="menu">
  <button class="active" data-view="sim" onclick="showView('sim',this)">Simulador</button>
  <button data-view="learn" onclick="showView('learn',this)">Aprender</button>
  <button data-view="report" onclick="showView('report',this)">Relatório</button>
 </nav>
</header>
<main>
<section class="hero">
 <h1>Monte. Conecte. <em>Teste.</em></h1>
 <p>Um ambiente de simulação didática para explorar circuitos residenciais e comandos industriais, identificar conexões e conferir a lógica do circuito.</p>
 <div class="notice"><strong>Ambiente exclusivamente virtual.</strong> As simulações não autorizam nem substituem intervenções em instalações reais. Não use este aplicativo como procedimento de montagem, energização ou certificação. Serviços reais exigem profissional qualificado, desenergização, bloqueio, verificação de ausência de tensão e cumprimento da NR-10 e normas aplicáveis.</div>
</section>

<section id="view-sim">
 <div class="layout">
  <aside class="panel">
   <h2>Configurar simulação</h2>
   <label for="area">Área</label>
   <select id="area" class="field" onchange="changeArea()"><option value="res">Residencial</option><option value="ind">Industrial</option></select>
   <label for="exercise">Exercício</label>
   <select id="exercise" class="field" onchange="loadExercise()"></select>
   <h3>Componentes disponíveis</h3>
   <div id="palette" class="palette"></div>
   <div class="status warn">Toque em um componente para adicioná-lo ao quadro. Depois, conecte os terminais clicando em dois pontos de conexão.</div>
  </aside>
  <div class="panel">
   <div class="workspace-head"><div><h2 id="boardTitle">Quadro de simulação</h2><p class="hint">As conexões são apenas representações visuais e lógicas.</p></div><span class="result" id="wireCount">0 conexões</span></div>
   <div class="board" id="board"><p class="hint">Adicione componentes pela lista ao lado para começar.</p></div>
   <div class="actions">
    <button class="btn primary" onclick="runTest()">▶ Verificar circuito</button>
    <button class="btn" onclick="undoWire()">Desfazer conexão</button>
    <button class="btn" onclick="resetBoard()">Limpar quadro</button>
   </div>
   <div id="feedback" class="status">Selecione um exercício e monte o circuito virtual.</div>
   <div class="steps" id="steps"></div>
  </div>
 </div>
</section>

<section id="view-learn" class="hidden">
 <div class="panel">
  <h2>Aprender — conceitos básicos</h2>
  <div class="layout">
   <div><h3>Residencial</h3><p><b>Circuito de iluminação:</b> representação didática de uma fonte, comando e carga luminosa.</p><p><b>Tomada:</b> conceito de circuito terminal e identificação de condutores. A simulação não ensina a executar ligação real.</p><p><b>Proteção:</b> disjuntores e dispositivos diferenciais têm funções distintas e devem ser dimensionados por profissional habilitado.</p></div>
   <div><h3>Industrial</h3><p><b>Comando:</b> lógica de controle que comanda uma carga por meio de dispositivos apropriados.</p><p><b>Contator:</b> dispositivo eletromecânico de manobra, representado aqui como bloco lógico.</p><p><b>Relé de sobrecarga:</b> dispositivo de proteção do motor, cuja seleção e ajuste dependem do projeto.</p></div>
  </div>
  <div class="notice">Conteúdo introdutório. Para instalações e manutenção reais, consulte profissional qualificado, documentação do fabricante e normas técnicas vigentes.</div>
 </div>
</section>

<section id="view-report" class="hidden">
 <div class="panel">
  <h2>Relatório da simulação</h2>
  <p id="reportText">Nenhuma simulação verificada ainda.</p>
  <button class="btn" onclick="downloadReport()">Baixar relatório .txt</button>
 </div>
</section>
</main>
<footer>EletroTest PRO • Protótipo educacional • Não substitui treinamento, projeto ou avaliação profissional.</footer>

<script>
const catalog={
 res:[
  {id:"fonte",name:"Fonte didática",icon:"🔌",desc:"Alimentação abstrata de baixa tensão"},
  {id:"interruptor",name:"Interruptor",icon:"🎚️",desc:"Comando liga/desliga"},
  {id:"lampada",name:"Lâmpada",icon:"💡",desc:"Carga luminosa"},
  {id:"tomada",name:"Tomada (modelo)",icon:"▣",desc:"Representação conceitual"},
  {id:"protecao",name:"Proteção",icon:"🛡️",desc:"Bloco de proteção"}
 ],
 ind:[
  {id:"comando",name:"Comando",icon:"🎛️",desc:"Sinal de controle didático"},
  {id:"contator",name:"Contator",icon:"▤",desc:"Elemento de manobra lógico"},
  {id:"rele",name:"Relé de sobrecarga",icon:"◈",desc:"Bloco de proteção do motor"},
  {id:"motor",name:"Motor (modelo)",icon:"⚙️",desc:"Carga industrial simulada"},
  {id:"fonte",name:"Fonte didática",icon:"🔌",desc:"Alimentação abstrata"}
 ]
};
const exercises={
 res:[
  {id:"lamp",name:"Circuito conceitual de iluminação",required:["fonte","interruptor","lampada"],steps:["Adicionar os três blocos ao quadro","Criar conexões entre os blocos","Executar a verificação lógica"],note:"Exercício conceitual: a simulação verifica apenas a presença e a interligação dos blocos, não representa um esquema executivo."},
  {id:"tom",name:"Reconhecimento de circuito de tomada",required:["fonte","protecao","tomada"],steps:["Adicionar fonte, proteção e tomada-modelo","Conectar os três blocos","Executar a verificação lógica"],note:"Modelo de reconhecimento. Não fornece orientação de ligação física nem dimensionamento."}
 ],
 ind:[
  {id:"motor",name:"Lógica de comando de motor",required:["fonte","comando","contator","rele","motor"],steps:["Adicionar os cinco blocos","Conectar os blocos da lógica didática","Executar a verificação"],note:"Modelo lógico simplificado. Não representa circuito de força ou comando pronto para montagem."}
 ]
};
let parts=[],wires=[],pending=null,lastReport="Nenhuma simulação verificada ainda.";
function showView(id,btn){document.querySelectorAll("main section[id^='view-']").forEach(s=>s.classList.add("hidden"));document.getElementById("view-"+id).classList.remove("hidden");document.querySelectorAll(".menu button").forEach(b=>b.classList.remove("active"));if(btn)btn.classList.add("active")}
function changeArea(){loadExercise()}
function loadExercise(){const area=document.getElementById("area").value;const ex=document.getElementById("exercise");ex.innerHTML=exercises[area].map(x=>`<option value="${x.id}">${x.name}</option>`).join("");renderPalette();resetBoard();document.getElementById("boardTitle").textContent=area==="res"?"Bancada residencial — modelo didático":"Bancada industrial — modelo didático"}
function renderPalette(){const area=document.getElementById("area").value;document.getElementById("palette").innerHTML=catalog[area].map(c=>`<button class="part" onclick="addPart('${c.id}')">${c.icon} ${c.name}<small>${c.desc}</small></button>`).join("")}
function addPart(id){const c=[...catalog.res,...catalog.ind].find(x=>x.id===id);const n=parts.filter(p=>p.id===id).length+1;parts.push({uid:Date.now()+Math.random(),id,name:c.name,icon:c.icon,label:c.name+(n>1?" "+n:"")});renderBoard()}
function renderBoard(){const b=document.getElementById("board");if(!parts.length){b.innerHTML='<p class="hint">Adicione componentes pela lista ao lado para começar.</p>'}else{b.innerHTML=parts.map(p=>`<div class="component"><div class="symbol">${p.icon}</div><strong>${p.label}</strong><small>Bloco virtual</small><div class="terminals"><button class="terminal" title="Terminal A" onclick="tapTerminal('${p.uid}','A')">A</button><button class="terminal" title="Terminal B" onclick="tapTerminal('${p.uid}','B')">B</button></div></div>`).join("")}
 document.getElementById("wireCount").textContent=wires.length+" conexões";document.getElementById("steps").innerHTML=exercises[document.getElementById("area").value].find(e=>e.id===document.getElementById("exercise").value).steps.map((s,i)=>`<span class="step ${i===0&&parts.length?'done':''}">${i+1}. ${s}</span>`).join("")}
function tapTerminal(uid,terminal){const key=uid+":"+terminal;if(!pending){pending=key;document.getElementById("feedback").className="status warn";document.getElementById("feedback").textContent="Primeiro terminal selecionado. Agora selecione outro terminal para criar uma conexão virtual.";return}
 if(pending===key){pending=null;return}
 if(wires.some(w=>(w.a===pending&&w.b===key)||(w.a===key&&w.b===pending))){pending=null;return}
 wires.push({a:pending,b:key});pending=null;renderBoard();document.getElementById("feedback").className="status";document.getElementById("feedback").textContent="Conexão virtual adicionada. Continue ou verifique o circuito."}
function undoWire(){wires.pop();renderBoard()}
function resetBoard(){parts=[];wires=[];pending=null;renderBoard();document.getElementById("feedback").className="status";document.getElementById("feedback").textContent="Quadro limpo. Adicione os blocos do exercício."}
function runTest(){const area=document.getElementById("area").value;const ex=exercises[area].find(e=>e.id===document.getElementById("exercise").value);const present=[...new Set(parts.map(p=>p.id))];const missing=ex.required.filter(id=>!present.includes(id));const enough=wires.length>=ex.required.length-1;let ok=!missing.length&&enough;
 let msg=ok?"Estrutura mínima presente. A simulação didática foi concluída.":"Simulação incompleta.";
 if(missing.length)msg+=" Blocos ausentes: "+missing.join(", ")+".";
 if(!enough)msg+=" Crie mais conexões virtuais entre os terminais.";
 msg+=" "+ex.note;
 document.getElementById("feedback").className="status "+(ok?"good":"warn");document.getElementById("feedback").textContent=msg;
 lastReport="ELETROTEST PRO — RELATÓRIO DE SIMULAÇÃO\nExercício: "+ex.name+"\nÁrea: "+(area==="res"?"Residencial":"Industrial")+"\nBlocos adicionados: "+parts.map(p=>p.label).join(", ")+"\nConexões virtuais: "+wires.length+"\nResultado: "+(ok?"Estrutura mínima presente":"Incompleto")+"\nObservação: "+ex.note+"\n\nEste relatório não certifica instalação real.";
 document.getElementById("reportText").textContent=lastReport;
}
function downloadReport(){const blob=new Blob([lastReport],{type:"text/plain;charset=utf-8"});const url=URL.createObjectURL(blob);const a=document.createElement("a");a.href=url;a.download="relatorio-eletrotest.txt";a.click();URL.revokeObjectURL(url)}
loadExercise();
</script>
</body>
</html>
