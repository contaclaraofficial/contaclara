# contaclara
O Conta Clara reúne calculadoras gratuitas e guias práticos para quem quer entender melhor o próprio dinheiro. Simule juros compostos, parcelas de financiamento e metas de poupança, e aprenda sobre reserva de emergência, renda fixa, orçamento e dívidas, com explicações diretas e um glossário de termos financeiros.
[Conta Clara_ calculadoras e guias de finanças pessoais.html](https://github.com/user-attachments/files/36400157/Conta.Clara_.calculadoras.e.guias.de.financas.pessoais.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Conta Clara: calculadoras e guias de finanças pessoais</title>
<meta name="claude:search" content="Site em português de finanças pessoais chamado Conta Clara. Traz calculadoras de juros compostos, parcela de financiamento e meta de poupança, além de guias curtos sobre reserva de emergência e dívidas. Visual limpo em tons de roxo, com glossário financeiro, checklist e animações suaves ao rolar a página. Parecido com blogs e portais de educação financeira.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700&family=Unbounded:wght@500;700&family=Source+Serif+4:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#F5F2FB; --surface:#FFFFFF; --ink:#231B3D; --muted:#675C84; --line:#DDD5EE;
  --accent:#6D3FD1; --accent-ink:#FFFFFF; --gold:#A78BFA; --gold-soft:#EDE5FB;
  --display:"Unbounded","Trebuchet MS",system-ui,sans-serif;
  --head:"Bricolage Grotesque","Trebuchet MS",system-ui,sans-serif;
  --body:"Source Serif 4",Georgia,"Times New Roman",serif;
  color-scheme:light;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#150F26; --surface:#1E1636; --ink:#EDE7FA; --muted:#B2A6D0; --line:#33274F;
    --accent:#A98BFF; --accent-ink:#1A0F36; --gold:#7C5CD6; --gold-soft:#2A1F4A; color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#150F26; --surface:#1E1636; --ink:#EDE7FA; --muted:#B2A6D0; --line:#33274F;
  --accent:#A98BFF; --accent-ink:#1A0F36; --gold:#7C5CD6; --gold-soft:#2A1F4A; color-scheme:dark;
}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:18px/1.65 var(--body)}
h1,h2,h3{font-family:var(--display);line-height:1.2;margin:0 0 .6em;letter-spacing:-.02em}
a{color:var(--accent)}
:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
.wrap{max-width:1040px;margin:0 auto;padding:0 20px}
header.top{border-bottom:1px solid var(--line);background:var(--surface)}
header.top .wrap{display:flex;align-items:center;justify-content:space-between;gap:16px;padding-top:14px;padding-bottom:14px;flex-wrap:wrap}
.logo{font:700 1.15rem var(--display);color:var(--ink);text-decoration:none}
.masthead{background:#24174F;color:#FFFFFF;border-bottom:6px solid #A78BFA;padding:36px 0 32px}
.brand{font:700 clamp(2.6rem,11vw,5.5rem)/1 var(--display);margin:0;letter-spacing:-.04em}
.brand span{color:#C9B8FF}
.tagline{margin:12px 0 0;font:500 1.1rem var(--head)}
.gloss{display:grid;gap:12px;grid-template-columns:1fr 1fr}
.gloss div{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:14px 18px}
.gloss dt{font:700 1rem var(--head);color:var(--accent)}
.gloss dd{margin:4px 0 0;font-size:.95rem}
.check{margin:0;padding-left:1.2em}
.check li{margin-bottom:.4em}
@keyframes up{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:none}}
.brand{animation:up .8s ease both}
.tagline{animation:up .8s .15s ease both}
.hero>div:first-child{animation:up .8s .3s ease both}
.hero>.card{animation:up .8s .45s ease both}
.bar i{transition:width .5s ease}
nav a{position:relative}
nav a::after{content:"";position:absolute;left:0;right:0;bottom:-4px;height:2px;background:var(--accent);transform:scaleX(0);transform-origin:left;transition:transform .25s ease}
nav a:hover::after,nav a:focus-visible::after{transform:scaleX(1)}
input,select{transition:border-color .2s ease,box-shadow .2s ease}
input:focus,select:focus{border-color:var(--accent);box-shadow:0 0 0 3px var(--gold-soft);outline:none}
details.art[open]>p{animation:up .4s ease both}
.rv{opacity:0;transform:translateY(20px);transition:opacity .6s ease,transform .6s ease,box-shadow .25s ease,border-color .25s ease}
.rv.in{opacity:1;transform:none}
.card.in:hover,.gloss div.in:hover{transform:translateY(-3px);box-shadow:0 12px 26px rgba(36,23,79,.14);border-color:var(--gold)}
details.art.in:hover{border-color:var(--gold)}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important;scroll-behavior:auto!important}.rv{opacity:1;transform:none}}
.logo span{color:var(--accent)}
nav a{font:500 .95rem var(--head);color:var(--ink);text-decoration:none;margin-left:18px}
nav a:hover{color:var(--accent)}
.hero{padding:48px 0 28px;display:grid;grid-template-columns:1fr 1.05fr;gap:36px;align-items:start}
.hero h1{font-size:clamp(1.5rem,3.4vw,2.2rem)}
.hero p.lead{color:var(--muted);max-width:44ch}
.card{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:22px}
.card h2,.card h3{font-size:1.02rem}
.grid{display:grid;gap:14px;grid-template-columns:1fr 1fr}
label{display:block;font:500 .85rem var(--head);color:var(--muted);margin-bottom:4px}
input,select{width:100%;font:1rem var(--head);padding:10px 12px;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--ink)}
.result{margin-top:18px;padding-top:16px;border-top:1px dashed var(--line)}
.big{font:700 2.1rem var(--head);color:var(--accent);line-height:1.1}
.small{font-size:.9rem;color:var(--muted)}
.bar{display:flex;height:14px;border-radius:7px;overflow:hidden;margin:12px 0 6px;background:var(--line)}
.bar i{display:block;height:100%}
.bar .a{background:var(--ink)}
.bar .b{background:var(--gold)}
.legend{display:flex;gap:16px;font:500 .8rem var(--head);color:var(--muted);flex-wrap:wrap}
.legend b{display:inline-block;width:10px;height:10px;border-radius:2px;margin-right:6px}
.ad{margin:28px auto;min-height:100px;max-width:728px;display:flex;align-items:center;justify-content:center;border:1px dashed var(--line);border-radius:8px;color:var(--muted);font:500 .8rem var(--head);text-align:center;padding:10px}
section{padding:24px 0}
section>h2{font-size:1.4rem;margin-bottom:.8em}
.tools{display:grid;gap:20px;grid-template-columns:1fr 1fr}
.row{display:flex;justify-content:space-between;gap:12px;padding:6px 0;border-bottom:1px solid var(--line);font:500 .95rem var(--head)}
.row:last-child{border:0}
details.art{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:16px 20px;margin-bottom:12px}
details.art summary{font:700 1.1rem var(--head);cursor:pointer}
details.art p{margin:.8em 0 0}
.note{background:var(--gold-soft);border-left:4px solid var(--gold);padding:14px 18px;border-radius:6px;font-size:.95rem}
footer{border-top:1px solid var(--line);margin-top:30px;padding:28px 0 40px;font-size:.95rem;color:var(--muted)}
footer h3{color:var(--ink);font-size:1.05rem}
.cols{display:grid;gap:24px;grid-template-columns:1fr 1fr}
@media (max-width:780px){
  .hero,.tools,.cols,.gloss{grid-template-columns:1fr}
  nav a{margin:0 14px 0 0}
  body{font-size:17px}
}
</style>
</head>
<body>
<header class="top">
  <div class="wrap">
    <a class="logo" href="#topo">Conta<span>Clara</span></a>
    <nav aria-label="Principal">
      <a href="#calculadoras">Calculadoras</a>
      <a href="#guias">Guias</a>
      <a href="#glossario">Glossário</a>
      <a href="#privacidade">Privacidade</a>
    </nav>
  </div>
</header>

<main id="topo">
<div class="masthead"><div class="wrap"><p class="brand">Conta<span>Clara</span></p><p class="tagline">Finanças pessoais sem enrolação: calculadoras, guias e glossário.</p></div></div>
<div class="wrap">
  <div class="hero">
    <div>
      <h1>Veja quanto o seu dinheiro pode render com o tempo.</h1>
      <p class="lead">Calculadoras gratuitas e guias diretos para organizar dívidas, montar reserva e planejar investimentos, sem jargão.</p>
    </div>
    <div class="card" id="juros">
      <h2>Calculadora de juros compostos</h2>
      <div class="grid">
        <div><label for="j-ini">Valor inicial (R$)</label><input id="j-ini" type="number" min="0" step="any" value="1000"></div>
        <div><label for="j-apo">Aporte mensal (R$)</label><input id="j-apo" type="number" min="0" step="any" value="300"></div>
        <div><label for="j-tax">Taxa de juros (%)</label><input id="j-tax" type="number" min="0" step="any" value="10"></div>
        <div><label for="j-tip">Taxa por</label><select id="j-tip"><option value="a">ano</option><option value="m">mês</option></select></div>
        <div style="grid-column:1/-1"><label for="j-mes">Período (meses)</label><input id="j-mes" type="number" min="1" max="600" step="1" value="60"></div>
      </div>
      <div class="result" aria-live="polite">
        <div class="small">Valor acumulado</div>
        <div class="big" id="j-total">–</div>
        <div class="bar" aria-hidden="true"><i class="a" id="j-bi"></i><i class="b" id="j-bj"></i></div>
        <div class="legend"><span><b style="background:var(--ink)"></b>Total investido: <span id="j-inv">–</span></span><span><b style="background:var(--gold)"></b>Juros: <span id="j-jur">–</span></span></div>
      </div>
    </div>
  </div>

  <section id="calculadoras">
    <h2>Mais calculadoras</h2>
    <div class="tools">
      <div class="card">
        <h3>Parcela de financiamento</h3>
        <div class="grid">
          <div style="grid-column:1/-1"><label for="p-val">Valor financiado (R$)</label><input id="p-val" type="number" min="0" step="any" value="20000"></div>
          <div><label for="p-tax">Juros ao mês (%)</label><input id="p-tax" type="number" min="0" step="any" value="1.5"></div>
          <div><label for="p-mes">Parcelas</label><input id="p-mes" type="number" min="1" step="1" value="36"></div>
        </div>
        <div class="result" aria-live="polite">
          <div class="row"><span>Parcela mensal</span><strong id="p-par">–</strong></div>
          <div class="row"><span>Total pago</span><strong id="p-tot">–</strong></div>
          <div class="row"><span>Juros pagos</span><strong id="p-jur">–</strong></div>
        </div>
      </div>
      <div class="card">
        <h3>Quanto guardar por mês para uma meta</h3>
        <div class="grid">
          <div style="grid-column:1/-1"><label for="m-val">Meta (R$)</label><input id="m-val" type="number" min="0" step="any" value="30000"></div>
          <div><label for="m-tax">Rendimento ao mês (%)</label><input id="m-tax" type="number" min="0" step="any" value="0.8"></div>
          <div><label for="m-mes">Prazo (meses)</label><input id="m-mes" type="number" min="1" step="1" value="24"></div>
        </div>
        <div class="result" aria-live="polite">
          <div class="small">Guardar por mês</div>
          <div class="big" id="m-apo">–</div>
          <div class="small" id="m-obs"></div>
        </div>
      </div>
    </div>
  </section>

  <section id="guias">
    <h2>Guias rápidos</h2>
    <details class="art" open>
      <summary>Como montar uma reserva de emergência</summary>
      <p>A reserva de emergência é o dinheiro separado para imprevistos, como perda de renda, problema de saúde ou conserto urgente. Uma referência comum é juntar de três a seis meses do seu custo de vida mensal. Quem tem renda variável costuma preferir um prazo maior.</p>
      <p>Comece somando suas despesas essenciais: moradia, alimentação, transporte, contas e saúde. Multiplique pelo número de meses que quer cobrir e use a calculadora de meta acima para descobrir quanto guardar por mês. O dinheiro deve ficar em uma aplicação segura e com liquidez diária, para que você possa resgatar quando precisar.</p>
    </details>
    <details class="art">
      <summary>Juros compostos: por que o tempo pesa mais que o valor</summary>
      <p>Nos juros compostos, o rendimento de cada período é somado ao saldo, e o período seguinte rende sobre o valor já acrescido. Por isso o crescimento acelera com o passar do tempo.</p>
      <p>Na prática, aportes regulares e prazos longos costumam fazer mais diferença do que tentar acertar a melhor taxa. Experimente na calculadora acima: mantenha o aporte e aumente o prazo, e observe como a parte dos juros cresce em relação ao total investido.</p>
    </details>
    <details class="art">
      <summary>Como sair do rotativo do cartão de crédito</summary>
      <p>O rotativo é uma das modalidades de crédito mais caras do mercado. Quando só dá para pagar o mínimo da fatura, o saldo restante passa a render juros altos e a dívida cresce rápido.</p>
      <p>Os caminhos mais comuns são parcelar a fatura, negociar diretamente com o banco ou trocar a dívida por um crédito com juros menores. Compare sempre o custo total antes de decidir: a calculadora de parcela ajuda a ver quanto você pagaria de juros em cada opção.</p>
    </details>
    <details class="art">
      <summary>Regra 50/30/20: uma forma simples de organizar o orçamento</summary>
      <p>Essa regra sugere dividir a renda líquida em três partes: cerca de 50% para necessidades (moradia, alimentação, transporte, saúde), 30% para desejos (lazer, assinaturas, compras) e 20% para o futuro (reserva, investimentos e quitação de dívidas).</p>
      <p>Os percentuais são uma referência, não uma lei. Quem tem aluguel alto ou dívidas pode precisar de outra divisão no começo. O importante é enxergar para onde o dinheiro vai e definir quanto fica separado antes de gastar.</p>
    </details>
    <details class="art">
      <summary>Primeiros passos na renda fixa</summary>
      <p>Na renda fixa, as regras de remuneração são definidas na hora da aplicação: pode ser uma taxa prefixada, um percentual do CDI ou a variação da inflação mais uma taxa. Exemplos comuns são o Tesouro Direto, CDBs, LCIs e LCAs.</p>
      <p>Antes de escolher, observe três pontos: a liquidez (quando você pode resgatar), o prazo e a tributação, que costuma diminuir conforme o tempo de aplicação. Verifique também a garantia do emissor e se o título é coberto pelo Fundo Garantidor de Créditos (FGC).</p>
    </details>
    <details class="art">
      <summary>Inflação: por que guardar dinheiro parado perde valor</summary>
      <p>A inflação é o aumento geral dos preços. Quando ela sobe, a mesma quantia compra menos coisas. Dinheiro parado em casa ou em uma conta sem rendimento perde poder de compra com o tempo.</p>
      <p>Por isso, ao comparar aplicações, vale olhar o rendimento depois dos impostos e em relação à inflação, o chamado ganho real. É ele que mostra se o seu dinheiro realmente cresceu.</p>
    </details>
    <details class="art">
      <summary>Como controlar os gastos no dia a dia</summary>
      <p>Anote tudo por um mês, em uma planilha ou aplicativo, e separe os gastos fixos dos variáveis. Em geral, as maiores surpresas aparecem nas pequenas despesas recorrentes, como assinaturas esquecidas, delivery e taxas bancárias.</p>
      <p>Defina um limite semanal para os gastos variáveis e faça a transferência para a reserva logo que receber o salário. Automatizar essa transferência evita depender de força de vontade.</p>
    </details>
    <details class="art">
      <summary>Aposentadoria: por onde começar</summary>
      <p>A renda na aposentadoria costuma vir de três fontes: o INSS, a previdência privada e os investimentos que você constrói por conta própria. Entenda quanto o INSS tende a pagar no seu caso e estime a diferença para o padrão de vida que você deseja.</p>
      <p>Quanto mais cedo você começa, menos precisa guardar por mês, graças aos juros compostos. Simule na calculadora acima diferentes prazos para ver o efeito de começar agora ou daqui a dez anos.</p>
    </details>
  </section>

  <section>
    <h2>Checklist antes de investir ou contratar crédito</h2>
    <div class="card">
      <ul class="check">
        <li>Tenho reserva de emergência separada e de fácil resgate?</li>
        <li>Entendi como o dinheiro rende ou quanto a dívida custa por mês?</li>
        <li>Comparei o custo efetivo total (CET) ou o rendimento líquido de pelo menos três opções?</li>
        <li>Sei quando poderei resgatar ou quitar sem pagar penalidade?</li>
        <li>A instituição é autorizada pelo Banco Central ou pela CVM?</li>
        <li>Desconfiei de promessas de retorno garantido muito acima do mercado?</li>
      </ul>
    </div>
  </section>

  <section id="glossario">
    <h2>Glossário financeiro</h2>
    <dl class="gloss">
      <div><dt>Selic</dt><dd>Taxa básica de juros da economia, definida pelo Banco Central. Influencia o custo do crédito e o rendimento da renda fixa.</dd></div>
      <div><dt>CDI</dt><dd>Taxa de referência do mercado financeiro, muito próxima da Selic. Muitos investimentos rendem um percentual dela.</dd></div>
      <div><dt>IPCA</dt><dd>Índice oficial de inflação no Brasil, medido pelo IBGE.</dd></div>
      <div><dt>Liquidez</dt><dd>Rapidez com que você transforma um investimento em dinheiro sem perder valor.</dd></div>
      <div><dt>CET</dt><dd>Custo Efetivo Total: soma de juros, tarifas, seguros e impostos de um empréstimo. Use para comparar ofertas.</dd></div>
      <div><dt>Renda fixa</dt><dd>Aplicações com regra de remuneração definida no momento da compra.</dd></div>
      <div><dt>Renda variável</dt><dd>Aplicações sem rendimento definido, como ações e fundos imobiliários. Podem render mais, mas também perder valor.</dd></div>
      <div><dt>Diversificação</dt><dd>Distribuir o dinheiro em diferentes tipos de ativos para reduzir o risco de depender de apenas um.</dd></div>
      <div><dt>Juros simples</dt><dd>Juros calculados sempre sobre o valor inicial, sem acumular sobre os juros anteriores.</dd></div>
      <div><dt>Juros compostos</dt><dd>Juros calculados sobre o saldo já acrescido dos juros dos períodos anteriores.</dd></div>
    </dl>
  </section>

  <div class="note">As informações deste site têm caráter educativo e não constituem recomendação de investimento, de crédito ou de consultoria financeira. Os resultados das calculadoras são simulações e não garantem rendimentos reais.</div>
</div>
</main>

<footer>
  <div class="wrap">
    <div class="cols">
      <div id="privacidade">
        <h3>Política de privacidade</h3>
        <p>Este site pode usar cookies e tecnologias semelhantes para exibir anúncios, inclusive do Google AdSense, que pode usar cookies para veicular anúncios com base em visitas anteriores. Você pode gerenciar a personalização de anúncios nas configurações da sua conta Google. As calculadoras funcionam no seu navegador e os valores digitados não são enviados nem armazenados por nós.</p>
      </div>
      <div>
        <h3>Sobre o Conta Clara</h3>
        <p>Um site de educação financeira criado para explicar dinheiro em linguagem simples e dar ferramentas práticas de simulação. Os conteúdos são revisados periodicamente.</p>
        <p>© 2026 Conta Clara. Todos os direitos reservados.</p>
      </div>
    </div>
  </div>
</footer>

<script>
(function(){
  var $=function(id){return document.getElementById(id)};
  var brl=function(n){return isFinite(n)?n.toLocaleString("pt-BR",{style:"currency",currency:"BRL"}):"–"};
  var num=function(id){var v=parseFloat($(id).value);return isFinite(v)&&v>=0?v:0};
  var cur={};
  var still=window.matchMedia&&matchMedia("(prefers-reduced-motion: reduce)").matches;
  function show(id,val){
    var el=$(id),from=cur[id];
    cur[id]=val;
    cancelAnimationFrame(el._raf);
    if(still||from===undefined||!isFinite(val)||!isFinite(from)){el.textContent=brl(val);return}
    var t0=null,dur=450;
    function step(t){
      if(t0===null)t0=t;
      var p=Math.min(1,(t-t0)/dur),e=1-Math.pow(1-p,3);
      el.textContent=brl(from+(val-from)*e);
      if(p<1)el._raf=requestAnimationFrame(step);
    }
    el._raf=requestAnimationFrame(step);
  }

  function juros(){
    var ini=num("j-ini"),apo=num("j-apo"),tax=num("j-tax")/100,n=Math.round(num("j-mes"));
    var m=$("j-tip").value==="a"?Math.pow(1+tax,1/12)-1:tax;
    var bal=ini;
    for(var k=0;k<n;k++){bal=bal*(1+m)+apo}
    var inv=ini+apo*n,jur=bal-inv;
    show("j-total",bal);
    show("j-inv",inv);
    show("j-jur",jur);
    var pi=bal>0?inv/bal*100:100;
    $("j-bi").style.width=pi+"%";
    $("j-bj").style.width=(100-pi)+"%";
  }
  function parcela(){
    var P=num("p-val"),i=num("p-tax")/100,n=Math.max(1,Math.round(num("p-mes")));
    var pmt=i===0?P/n:P*i/(1-Math.pow(1+i,-n));
    show("p-par",pmt);
    show("p-tot",pmt*n);
    show("p-jur",pmt*n-P);
  }
  function meta(){
    var F=num("m-val"),i=num("m-tax")/100,n=Math.max(1,Math.round(num("m-mes")));
    var a=i===0?F/n:F*i/(Math.pow(1+i,n)-1);
    show("m-apo",a);
    $("m-obs").textContent="Total depositado: "+brl(a*n)+" (o restante vem dos rendimentos).";
  }
  var groups=[[["j-ini","j-apo","j-tax","j-tip","j-mes"],juros],[["p-val","p-tax","p-mes"],parcela],[["m-val","m-tax","m-mes"],meta]];
  groups.forEach(function(g){
    g[0].forEach(function(id){$(id).addEventListener("input",g[1]);$(id).addEventListener("change",g[1])});
    g[1]();
  });
})();
(function(){
  if(!("IntersectionObserver" in window))return;
  if(window.matchMedia&&matchMedia("(prefers-reduced-motion: reduce)").matches)return;
  var els=document.querySelectorAll("section>h2,section .card,details.art,.gloss div,.note");
  els.forEach(function(e){e.classList.add("rv")});
  var io=new IntersectionObserver(function(entries){
    var d=0;
    entries.forEach(function(en){
      if(en.isIntersecting){
        var t=en.target;
        setTimeout(function(){t.classList.add("in")},d);
        d+=70;
        io.unobserve(t);
      }
    });
  },{threshold:.12,rootMargin:"0px 0px -40px 0px"});
  els.forEach(function(e){io.observe(e)});
})();
</script>
</body>
</html>
