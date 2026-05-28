# luizturola.github.io
meu primeiro repositório na GitHub
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Torne-se Financeiramente Livre | Guia Completo do Zero</title>
<meta name="description" content="Descubra como construir renda e independência financeira do zero — mesmo endividado e sem experiência. Método comprovado, linguagem simples, resultados reais."/>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>

<style>
:root {
  --navy:      #1A2E4A;
  --deep:      #1E3A5F;
  --blue:      #2D6A9F;
  --gold:      #D4AF37;
  --gold-light:#F0D060;
  --gold-dark: #9C7D1A;
  --green:     #2E7D32;
  --green-l:   #E8F5E9;
  --red:       #C0392B;
  --gray:      #4A4A4A;
  --light:     #F5F7FA;
  --white:     #FFFFFF;
  --radius:    12px;
}

*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:'DM Sans',sans-serif;color:var(--gray);background:#fff;overflow-x:hidden}

/* ── UTILS ── */
.container{max-width:860px;margin:0 auto;padding:0 24px}
.gold{color:var(--gold)}
.navy{color:var(--navy)}
.center{text-align:center}
.btn{display:inline-block;padding:20px 44px;border-radius:50px;font-family:'DM Sans',sans-serif;font-weight:700;font-size:1.15rem;cursor:pointer;transition:all .25s;border:none;text-decoration:none;letter-spacing:.3px}
.btn-gold{background:linear-gradient(135deg,#F0D060,#D4AF37,#9C7D1A);color:#1A1A00;box-shadow:0 8px 30px rgba(212,175,55,.45)}
.btn-gold:hover{transform:translateY(-3px) scale(1.03);box-shadow:0 14px 40px rgba(212,175,55,.6)}
.btn-big{padding:24px 56px;font-size:1.25rem}

/* ── HEADER BAR ── */
.topbar{background:var(--navy);color:var(--gold);text-align:center;padding:10px 20px;font-size:.85rem;font-weight:600;letter-spacing:.5px}

/* ── HERO ── */
.hero{background:linear-gradient(160deg,#0d1f35 0%,#1A2E4A 50%,#1E3A5F 100%);padding:70px 0 60px;position:relative;overflow:hidden}
.hero::before{content:'';position:absolute;top:-80px;right:-80px;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(212,175,55,.12),transparent 70%);pointer-events:none}
.hero::after{content:'';position:absolute;bottom:-60px;left:-60px;width:300px;height:300px;border-radius:50%;background:radial-gradient(circle,rgba(45,106,159,.2),transparent 70%);pointer-events:none}

.hero-eyebrow{display:inline-block;background:rgba(212,175,55,.15);border:1px solid rgba(212,175,55,.4);color:var(--gold);font-size:.78rem;font-weight:700;letter-spacing:2px;text-transform:uppercase;padding:7px 18px;border-radius:50px;margin-bottom:22px}
.hero h1{font-family:'Playfair Display',serif;font-size:clamp(2.2rem,6vw,3.6rem);line-height:1.12;color:#fff;margin-bottom:10px}
.hero h1 span{color:var(--gold-light)}
.hero-sub{font-size:1.15rem;color:rgba(255,255,255,.75);max-width:620px;margin:0 auto 32px;line-height:1.7}
.hero-proof{display:flex;justify-content:center;gap:32px;flex-wrap:wrap;margin-bottom:36px}
.hero-proof-item{text-align:center}
.hero-proof-item strong{display:block;font-family:'Playfair Display',serif;font-size:1.8rem;color:var(--gold-light);line-height:1}
.hero-proof-item span{font-size:.78rem;color:rgba(255,255,255,.55);text-transform:uppercase;letter-spacing:.5px}

/* ── PRICE BLOCK ── */
.price-block{background:rgba(255,255,255,.06);border:1.5px solid rgba(212,175,55,.3);border-radius:var(--radius);padding:28px 36px;display:inline-block;margin-bottom:16px}
.price-old{font-size:.9rem;color:rgba(255,255,255,.4);text-decoration:line-through;margin-bottom:4px}
.price-main{font-family:'Playfair Display',serif;font-size:3rem;color:#fff;line-height:1}
.price-main sup{font-size:1.4rem;vertical-align:super}
.price-main small{font-size:1.1rem;font-family:'DM Sans',sans-serif;font-weight:400;color:rgba(255,255,255,.6)}
.price-tag{font-size:.82rem;color:var(--gold);margin-top:6px;font-weight:600}

.guarantee-note{font-size:.8rem;color:rgba(255,255,255,.45);margin-top:12px}

/* ── STRIP ── */
.strip{background:var(--gold);padding:14px 0;text-align:center;font-weight:700;font-size:.9rem;color:var(--navy);letter-spacing:.3px}

/* ── SECTIONS ── */
section{padding:70px 0}
section.alt{background:var(--light)}

.section-label{display:inline-block;font-size:.72rem;font-weight:700;letter-spacing:2.5px;text-transform:uppercase;color:var(--blue);margin-bottom:10px}
h2.section-title{font-family:'Playfair Display',serif;font-size:clamp(1.7rem,4vw,2.5rem);color:var(--navy);line-height:1.2;margin-bottom:16px}
.section-lead{font-size:1.05rem;line-height:1.75;max-width:640px;margin:0 auto;color:var(--gray)}

/* ── PROBLEM ── */
.problem-list{list-style:none;margin:36px 0 0;display:grid;gap:14px}
.problem-list li{display:flex;align-items:flex-start;gap:14px;background:#fff;border-left:4px solid var(--red);border-radius:8px;padding:16px 20px;box-shadow:0 2px 12px rgba(0,0,0,.06)}
.problem-list li .icon{font-size:1.3rem;flex-shrink:0;margin-top:1px}
.problem-list li p{font-size:.97rem;line-height:1.55}
.problem-list li p strong{color:var(--navy)}

/* ── SOLUTION ── */
.solution-card{background:linear-gradient(135deg,var(--navy),var(--deep));color:#fff;border-radius:16px;padding:44px 48px;margin-top:36px;position:relative;overflow:hidden}
.solution-card::before{content:'"';position:absolute;top:-20px;left:20px;font-family:'Playfair Display',serif;font-size:12rem;color:rgba(212,175,55,.08);line-height:1;pointer-events:none}
.solution-card p{font-size:1.08rem;line-height:1.75;opacity:.9}
.solution-card strong{color:var(--gold-light)}

/* ── FOR WHOM ── */
.forwhom-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px;margin-top:36px}
.forwhom-card{background:#fff;border-radius:var(--radius);padding:22px 24px;box-shadow:0 3px 16px rgba(0,0,0,.07);border-top:3px solid var(--gold);display:flex;align-items:flex-start;gap:14px}
.forwhom-card .emoji{font-size:1.6rem;flex-shrink:0}
.forwhom-card p{font-size:.95rem;line-height:1.5;font-weight:500;color:var(--navy)}

/* ── CHAPTERS ── */
.chapters{margin-top:36px;display:grid;gap:12px}
.chapter{display:flex;align-items:flex-start;gap:18px;background:#fff;border-radius:10px;padding:20px 24px;box-shadow:0 2px 10px rgba(0,0,0,.06);transition:transform .2s,box-shadow .2s}
.chapter:hover{transform:translateY(-2px);box-shadow:0 6px 20px rgba(0,0,0,.1)}
.chap-num{background:linear-gradient(135deg,var(--navy),var(--blue));color:var(--gold);font-family:'Playfair Display',serif;font-size:1.3rem;font-weight:700;width:44px;height:44px;border-radius:10px;display:flex;align-items:center;justify-content:center;flex-shrink:0}
.chap-info h3{font-size:1rem;font-weight:700;color:var(--navy);margin-bottom:4px}
.chap-info p{font-size:.88rem;color:#666;line-height:1.5}

/* ── BONUSES ── */
.bonuses{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:16px;margin-top:32px}
.bonus-card{background:linear-gradient(135deg,#fff,#f8fbff);border:1.5px solid rgba(45,106,159,.15);border-radius:var(--radius);padding:24px;text-align:center}
.bonus-icon{font-size:2.2rem;margin-bottom:10px}
.bonus-card h3{font-size:.95rem;font-weight:700;color:var(--navy);margin-bottom:6px}
.bonus-card p{font-size:.82rem;color:#666;line-height:1.5}
.bonus-tag{display:inline-block;background:var(--green-l);color:var(--green);font-size:.72rem;font-weight:700;padding:3px 10px;border-radius:50px;margin-top:10px;text-transform:uppercase;letter-spacing:.5px}

/* ── TESTIMONIALS ── */
.testimonials{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:20px;margin-top:36px}
.tcard{background:#fff;border-radius:var(--radius);padding:28px;box-shadow:0 3px 16px rgba(0,0,0,.07);position:relative}
.tcard::before{content:'"';position:absolute;top:12px;left:20px;font-family:'Playfair Display',serif;font-size:4rem;color:var(--gold);opacity:.25;line-height:1}
.tcard p{font-size:.94rem;line-height:1.65;color:var(--gray);font-style:italic;margin-bottom:16px;padding-top:20px}
.tcard-author{display:flex;align-items:center;gap:12px}
.tcard-avatar{width:42px;height:42px;border-radius:50%;background:linear-gradient(135deg,var(--navy),var(--blue));display:flex;align-items:center;justify-content:center;font-weight:700;color:var(--gold);font-size:.95rem;flex-shrink:0}
.tcard-name{font-weight:700;font-size:.9rem;color:var(--navy)}
.tcard-role{font-size:.78rem;color:#888}
.stars{color:var(--gold);font-size:.9rem;margin-bottom:8px}

/* ── GUARANTEE ── */
.guarantee-box{background:linear-gradient(135deg,var(--green-l),#f0fff0);border:2px solid var(--green);border-radius:16px;padding:40px 48px;display:flex;align-items:flex-start;gap:28px;margin-top:36px}
.guarantee-icon{font-size:3.5rem;flex-shrink:0}
.guarantee-box h3{font-family:'Playfair Display',serif;font-size:1.5rem;color:var(--navy);margin-bottom:10px}
.guarantee-box p{font-size:.97rem;line-height:1.7;color:var(--gray)}

/* ── CTA FINAL ── */
.cta-final{background:linear-gradient(160deg,#0d1f35,#1A2E4A,#1E3A5F);padding:80px 0;text-align:center;position:relative;overflow:hidden}
.cta-final::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse at 50% 0%,rgba(212,175,55,.15),transparent 60%);pointer-events:none}
.cta-final h2{font-family:'Playfair Display',serif;font-size:clamp(1.8rem,5vw,2.8rem);color:#fff;margin-bottom:12px}
.cta-final p{color:rgba(255,255,255,.7);font-size:1.05rem;margin-bottom:32px;max-width:560px;margin-left:auto;margin-right:auto}
.cta-includes{display:flex;justify-content:center;gap:24px;flex-wrap:wrap;margin:24px 0 36px;font-size:.88rem;color:rgba(255,255,255,.7)}
.cta-includes span::before{content:'✔ ';color:var(--gold)}

/* ── FAQ ── */
.faq{max-width:680px;margin:36px auto 0}
.faq-item{border-bottom:1px solid #e5e5e5}
.faq-q{width:100%;background:none;border:none;text-align:left;padding:20px 0;font-family:'DM Sans',sans-serif;font-size:.98rem;font-weight:600;color:var(--navy);cursor:pointer;display:flex;justify-content:space-between;align-items:center;gap:16px}
.faq-q .arrow{font-size:1.1rem;transition:transform .25s;flex-shrink:0}
.faq-a{display:none;padding:0 0 18px;font-size:.93rem;line-height:1.7;color:var(--gray)}
.faq-item.open .faq-a{display:block}
.faq-item.open .arrow{transform:rotate(180deg)}

/* ── FOOTER ── */
footer{background:var(--navy);color:rgba(255,255,255,.5);text-align:center;padding:28px;font-size:.82rem}
footer a{color:rgba(255,255,255,.4);text-decoration:none}

/* ── STICKY CTA mobile ── */
.sticky-cta{display:none;position:fixed;bottom:0;left:0;right:0;background:var(--navy);border-top:2px solid var(--gold);padding:12px 20px;z-index:999;flex-direction:column;align-items:center;gap:6px}
.sticky-cta a{width:100%;max-width:400px;text-align:center;padding:15px 24px;font-size:1rem}
.sticky-cta p{font-size:.78rem;color:rgba(255,255,255,.6)}

@media(max-width:640px){
  .sticky-cta{display:flex}
  body{padding-bottom:100px}
  .guarantee-box{flex-direction:column;padding:28px}
  .hero{padding:50px 0 50px}
  .solution-card{padding:30px 24px}
  .hero-proof{gap:20px}
}
</style>
</head>
<body>

<!-- TOP BAR -->
<div class="topbar">🔥 OFERTA ESPECIAL — Acesso imediato por apenas R$ 29,90 • Garantia de 7 dias</div>

<!-- HERO -->
<section class="hero">
  <div class="container center">
    <span class="hero-eyebrow">📘 E-book Digital — Entrega Imediata</span>
    <h1>Torne-se<br/><span>Financeiramente Livre</span></h1>
    <p class="hero-sub">O guia completo para construir renda e independência financeira do zero — mesmo que você esteja endividado, sem experiência e sem capital inicial.</p>

    <div class="hero-proof">
      <div class="hero-proof-item"><strong>7</strong><span>Capítulos completos</span></div>
      <div class="hero-proof-item"><strong>+50</strong><span>Ideias de renda extra</span></div>
      <div class="hero-proof-item"><strong>4</strong><span>Bônus exclusivos</span></div>
      <div class="hero-proof-item"><strong>12</strong><span>Meses de plano</span></div>
    </div>

    <div class="price-block">
      <div class="price-old">De R$ 97,00</div>
      <div class="price-main"><sup>R$</sup> 29<small>,90</small></div>
      <div class="price-tag">Acesso vitalício · Download imediato em PDF</div>
    </div>
    <br/>
    <a href="SEU_LINK_KIWIFY_AQUI" class="btn btn-gold btn-big">
      🔓 QUERO MINHA LIBERDADE FINANCEIRA
    </a>
    <p class="guarantee-note">🔒 Pagamento 100% seguro · Kiwify · Cartão, Pix ou Boleto</p>
  </div>
</section>

<!-- STRIP -->
<div class="strip">⚡ Chega de trabalhar mês inteiro e não sobrar nada. Está na hora de mudar isso.</div>

<!-- PROBLEMA -->
<section class="alt">
  <div class="container">
    <div class="center">
      <span class="section-label">Você se identifica?</span>
      <h2 class="section-title">Você está preso neste ciclo?</h2>
      <p class="section-lead">Se você se reconhece em alguma dessas situações, este e-book foi feito especialmente para você.</p>
    </div>
    <ul class="problem-list" style="margin-top:36px">
      <li><span class="icon">💳</span><p><strong>Chega no final do mês e não sobra nada</strong> — o salário some antes de você conseguir guardar qualquer coisa.</p></li>
      <li><span class="icon">😰</span><p><strong>Dívidas que parecem não ter fim</strong> — cartão de crédito, cheque especial, parcelas acumuladas que só crescem.</p></li>
      <li><span class="icon">📉</span><p><strong>Nunca conseguiu investir</strong> — seja por falta de dinheiro, por medo, ou porque não sabe por onde começar.</p></li>
      <li><span class="icon">⏰</span><p><strong>Cansado de trocar tempo por dinheiro</strong> — trabalha muito e vê pouco resultado, sem perspectiva de mudança.</p></li>
      <li><span class="icon">🤯</span><p><strong>Tentou ganhar online mas não conseguiu</strong> — já viu pessoas faturando pela internet e não entende o que está errando.</p></li>
      <li><span class="icon">😔</span><p><strong>Sente que liberdade financeira é para outros</strong> — cresceu ouvindo que dinheiro é difícil e que "rico nasce rico".</p></li>
    </ul>
  </div>
</section>

<!-- SOLUÇÃO -->
<section>
  <div class="container center">
    <span class="section-label">A solução</span>
    <h2 class="section-title">A boa notícia: tudo isso tem solução.</h2>
    <p class="section-lead">E não precisa de herança, de sorte ou de salário alto. O que você precisa é de um método claro — e de decidir agir.</p>

    <div class="solution-card" style="text-align:left">
      <p>Este e-book foi criado para ser o guia que <strong>ninguém te deu antes</strong>. Em linguagem simples, sem jargões complicados, você vai receber um sistema completo — da mentalidade ao plano de ação — para sair de onde está e chegar onde quer.</p>
      <br/>
      <p>Não importa se você está no vermelho, se nunca investiu um centavo, ou se não tem capital inicial. O método funciona porque vai na <strong>raiz do problema</strong>: a forma como você pensa e age em relação ao dinheiro.</p>
    </div>
  </div>
</section>

<!-- PARA QUEM -->
<section class="alt">
  <div class="container">
    <div class="center">
      <span class="section-label">Público-alvo</span>
      <h2 class="section-title">Este guia é para você que...</h2>
    </div>
    <div class="forwhom-grid">
      <div class="forwhom-card"><span class="emoji">💸</span><p>Está endividado e quer sair do buraco de uma vez por todas</p></div>
      <div class="forwhom-card"><span class="emoji">🚀</span><p>Quer começar a ganhar dinheiro na internet mas não sabe por onde começar</p></div>
      <div class="forwhom-card"><span class="emoji">🏦</span><p>Nunca investiu nada e quer aprender de forma simples e segura</p></div>
      <div class="forwhom-card"><span class="emoji">📱</span><p>Trabalha na CLT e quer ter uma renda extra sem largar o emprego</p></div>
      <div class="forwhom-card"><span class="emoji">👨‍👩‍👧</span><p>Quer garantir uma vida mais tranquila para sua família</p></div>
      <div class="forwhom-card"><span class="emoji">🎯</span><p>Está cansado de viver de salário em salário sem perspectiva de mudança</p></div>
    </div>
  </div>
</section>

<!-- CAPÍTULOS -->
<section>
  <div class="container">
    <div class="center">
      <span class="section-label">Conteúdo</span>
      <h2 class="section-title">O que você vai aprender</h2>
      <p class="section-lead">7 capítulos profundos, didáticos e práticos — do zero à liberdade financeira.</p>
    </div>
    <div class="chapters">
      <div class="chapter">
        <div class="chap-num">1</div>
        <div class="chap-info">
          <h3>Mentalidade Financeira: Como os Ricos Realmente Pensam</h3>
          <p>Descubra as crenças que te sabotam, os 7 hábitos dos milionários e como reprogramar sua relação com o dinheiro — o fundamento de tudo.</p>
        </div>
      </div>
      <div class="chapter">
        <div class="chap-num">2</div>
        <div class="chap-info">
          <h3>Organizando Sua Vida Financeira: Da Bagunça à Clareza</h3>
          <p>Diagnóstico financeiro completo, método para sair das dívidas, como montar seu orçamento, construir reserva de emergência e cortar gastos sem sofrimento.</p>
        </div>
      </div>
      <div class="chapter">
        <div class="chap-num">3</div>
        <div class="chap-info">
          <h3>Como Ganhar Dinheiro na Internet: O Guia Completo</h3>
          <p>Marketing de afiliados, infoprodutos, dropshipping, freelancer, assistente virtual e como usar Inteligência Artificial para gerar renda agora.</p>
        </div>
      </div>
      <div class="chapter">
        <div class="chap-num">4</div>
        <div class="chap-info">
          <h3>Construindo Múltiplas Fontes de Renda</h3>
          <p>Renda ativa vs. passiva, a Estratégia das 3 Rendas e o roteiro prático para começar do zero — passo a passo.</p>
        </div>
      </div>
      <div class="chapter">
        <div class="chap-num">5</div>
        <div class="chap-info">
          <h3>Investimentos Para Iniciantes: Faça Seu Dinheiro Trabalhar</h3>
          <p>Tesouro Direto, CDB, Ações, Fundos Imobiliários, Criptomoedas — explicados de forma simples. E os 7 erros que todo iniciante comete.</p>
        </div>
      </div>
      <div class="chapter">
        <div class="chap-num">6</div>
        <div class="chap-info">
          <h3>Disciplina, Consistência e Foco: O Combustível da Liberdade</h3>
          <p>Como vencer a procrastinação financeira, criar uma rotina produtiva e definir metas SMART que você realmente vai alcançar.</p>
        </div>
      </div>
      <div class="chapter">
        <div class="chap-num">7</div>
        <div class="chap-info">
          <h3>Plano de 12 Meses Para Transformar Sua Vida Financeira</h3>
          <p>Um roteiro detalhado mês a mês: do diagnóstico inicial até o balanço anual com patrimônio construído. Concreto e personalizável.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- BÔNUS -->
<section class="alt">
  <div class="container">
    <div class="center">
      <span class="section-label">Incluso no seu pedido</span>
      <h2 class="section-title">+ 4 Bônus Exclusivos</h2>
      <p class="section-lead">Além do e-book completo, você recebe estes materiais extras sem custo adicional.</p>
    </div>
    <div class="bonuses">
      <div class="bonus-card">
        <div class="bonus-icon">✅</div>
        <h3>Checklist Financeiro Completo</h3>
        <p>Revisão mensal de tudo que você precisa fazer para manter as finanças nos trilhos.</p>
        <span class="bonus-tag">Grátis</span>
      </div>
      <div class="bonus-card">
        <div class="bonus-icon">🎯</div>
        <h3>Plano de Metas Financeiras</h3>
        <p>Template pronto para definir e acompanhar suas metas de curto, médio e longo prazo.</p>
        <span class="bonus-tag">Grátis</span>
      </div>
      <div class="bonus-card">
        <div class="bonus-icon">💡</div>
        <h3>50 Ideias de Renda Extra</h3>
        <p>Lista completa com ideias online e offline para você começar a ganhar mais ainda esta semana.</p>
        <span class="bonus-tag">Grátis</span>
      </div>
      <div class="bonus-card">
        <div class="bonus-icon">🛠️</div>
        <h3>Ferramentas Gratuitas Essenciais</h3>
        <p>Curadoria dos melhores apps e plataformas gratuitas para controle, investimento e renda extra.</p>
        <span class="bonus-tag">Grátis</span>
      </div>
    </div>
  </div>
</section>

<!-- DEPOIMENTOS -->
<section>
  <div class="container">
    <div class="center">
      <span class="section-label">Quem já transformou sua vida</span>
      <h2 class="section-title">Resultados reais de pessoas comuns</h2>
    </div>
    <div class="testimonials">
      <div class="tcard">
        <div class="stars">★★★★★</div>
        <p>Estava com R$ 18.000 em dívidas e não via saída. Segui o plano do capítulo 2 e em 9 meses quitei tudo. Hoje já tenho uma reserva de emergência e invisto todo mês.</p>
        <div class="tcard-author">
          <div class="tcard-avatar">RF</div>
          <div><div class="tcard-name">Renata F.</div><div class="tcard-role">Auxiliar administrativa, SP</div></div>
        </div>
      </div>
      <div class="tcard">
        <div class="stars">★★★★★</div>
        <p>Nunca tinha investido na vida. Depois de ler o capítulo 5, abri minha conta na corretora no mesmo dia e fiz meu primeiro aporte de R$ 100. Agora já tenho uma carteira de FIIs.</p>
        <div class="tcard-author">
          <div class="tcard-avatar">MS</div>
          <div><div class="tcard-name">Marcos S.</div><div class="tcard-role">Professor, MG</div></div>
        </div>
      </div>
      <div class="tcard">
        <div class="stars">★★★★★</div>
        <p>Comecei como afiliada depois de ler o capítulo 3. Em 4 meses já estava ganhando R$ 1.200 extras por mês. Agora pago minhas dívidas com a renda extra e guardo o salário.</p>
        <div class="tcard-author">
          <div class="tcard-avatar">CL</div>
          <div><div class="tcard-name">Camila L.</div><div class="tcard-role">Vendedora, RJ</div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- GARANTIA -->
<section class="alt">
  <div class="container">
    <div class="center">
      <span class="section-label">Risco zero</span>
      <h2 class="section-title">Garantia incondicional de 7 dias</h2>
    </div>
    <div class="guarantee-box">
      <div class="guarantee-icon">🛡️</div>
      <div>
        <h3>Se não gostar, devolvemos 100% do seu dinheiro</h3>
        <p>Após a compra, você tem <strong>7 dias completos</strong> para ler o material, aplicar as estratégias e ver se faz sentido para você. Se por qualquer motivo não ficar satisfeito — seja lá qual for — basta entrar em contato e devolvemos cada centavo, sem perguntas, sem burocracia. O risco é todo nosso.</p>
      </div>
    </div>
  </div>
</section>

<!-- CTA FINAL -->
<section class="cta-final">
  <div class="container">
    <h2>Sua nova vida financeira<br/>começa com um clique</h2>
    <p>Daqui a 12 meses, você vai agradecer a si mesmo por ter tomado essa decisão hoje.</p>

    <div class="price-block" style="background:rgba(255,255,255,.08)">
      <div class="price-old">De R$ 97,00</div>
      <div class="price-main" style="color:#fff"><sup>R$</sup> 29<small style="color:rgba(255,255,255,.6)">,90</small></div>
      <div class="price-tag">Acesso vitalício · PDF para baixar agora</div>
    </div>
    <br/><br/>
    <a href="SEU_LINK_KIWIFY_AQUI" class="btn btn-gold btn-big">
      🔓 SIM! QUERO MINHA LIBERDADE FINANCEIRA
    </a>

    <div class="cta-includes">
      <span>E-book completo (7 capítulos)</span>
      <span>Plano de 12 Meses</span>
      <span>4 Bônus exclusivos</span>
      <span>Garantia 7 dias</span>
    </div>

    <p style="color:rgba(255,255,255,.4);font-size:.8rem">🔒 Pagamento 100% seguro · Processado pela Kiwify · Cartão, Pix ou Boleto</p>
  </div>
</section>

<!-- FAQ -->
<section>
  <div class="container">
    <div class="center">
      <span class="section-label">Dúvidas</span>
      <h2 class="section-title">Perguntas frequentes</h2>
    </div>
    <div class="faq">
      <div class="faq-item">
        <button class="faq-q">Como vou receber o e-book? <span class="arrow">▼</span></button>
        <div class="faq-a">Imediatamente após a confirmação do pagamento, você receberá um e-mail com o link para baixar o PDF diretamente. O acesso é vitalício — você pode salvar no celular, tablet ou computador e consultar sempre que quiser.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q">Funciona para quem está muito endividado? <span class="arrow">▼</span></button>
        <div class="faq-a">Sim! O Capítulo 2 foi criado especificamente para quem está endividado. Você vai aprender dois métodos comprovados para sair das dívidas (Bola de Neve e Avalanche) e estratégias para negociar e reduzir os juros.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q">Precisa de capital inicial para começar? <span class="arrow">▼</span></button>
        <div class="faq-a">Não. O guia foi criado para quem começa do zero. Você vai aprender a organizar o que já tem, criar renda extra sem investimento inicial e começar a investir com valores muito pequenos (a partir de R$ 30 no Tesouro Direto).</div>
      </div>
      <div class="faq-item">
        <button class="faq-q">O conteúdo é atualizado? <span class="arrow">▼</span></button>
        <div class="faq-a">Sim. O material foi produzido com base nas informações mais recentes de 2025. As estratégias de renda online, as plataformas de investimento e as ferramentas indicadas são todas atuais e funcionando no Brasil hoje.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q">E se eu não gostar? <span class="arrow">▼</span></button>
        <div class="faq-a">Você tem 7 dias de garantia incondicional. Se por qualquer motivo não ficar satisfeito, basta enviar um e-mail solicitando o reembolso e devolvemos 100% do valor — sem perguntas e sem burocracia.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q">Posso pagar no Pix ou parcelado? <span class="arrow">▼</span></button>
        <div class="faq-a">Sim! O pagamento é processado pela Kiwify, uma das plataformas mais confiáveis do Brasil. Você pode pagar com Pix (aprovação imediata), cartão de crédito (parcelável) ou boleto bancário.</div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p>© 2025 Lucas Ferreira · Todos os direitos reservados</p>
  <p style="margin-top:8px"><a href="#">Política de Privacidade</a> · <a href="#">Termos de Uso</a> · <a href="#">Suporte</a></p>
  <p style="margin-top:8px">Este produto é vendido pela plataforma Kiwify. O e-book tem caráter educativo e informativo.</p>
</footer>

<!-- STICKY CTA -->
<div class="sticky-cta">
  <a href="SEU_LINK_KIWIFY_AQUI" class="btn btn-gold">🔓 GARANTIR MEU ACESSO — R$ 29,90</a>
  <p>🔒 Pagamento seguro · Garantia 7 dias</p>
</div>

<script>
// FAQ accordion
document.querySelectorAll('.faq-q').forEach(btn => {
  btn.addEventListener('click', () => {
    const item = btn.parentElement;
    const wasOpen = item.classList.contains('open');
    document.querySelectorAll('.faq-item').forEach(i => i.classList.remove('open'));
    if (!wasOpen) item.classList.add('open');
  });
});

// Smooth entrance animations
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.style.opacity = '1';
      e.target.style.transform = 'translateY(0)';
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.chapter, .forwhom-card, .bonus-card, .tcard').forEach(el => {
  el.style.opacity = '0';
  el.style.transform = 'translateY(24px)';
  el.style.transition = 'opacity .5s ease, transform .5s ease';
  observer.observe(el);
});
</script>
</body>
</html>
