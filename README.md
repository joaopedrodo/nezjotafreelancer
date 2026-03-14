<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Nezjota Freelancer</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box}
body{margin:0;font-family:'Poppins',sans-serif;background:#f5f7fb;color:#333}

header{
background:linear-gradient(135deg,#111,#2b2b2b);
color:#fff;
padding:70px 20px;
text-align:center;
}

header h1{font-size:40px;margin-bottom:10px}
header p{opacity:.9}

nav{
background:#000;
padding:12px;
text-align:center;
position:sticky;
top:0
}

nav a{
color:#fff;
margin:0 15px;
text-decoration:none;
font-weight:600;
font-size:14px
}

nav a:hover{opacity:.7}

section{
max-width:1100px;
margin:auto;
padding:60px 20px
}

h2{
text-align:center;
margin-bottom:40px;
font-size:28px
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
gap:25px
}

.card{
background:#fff;
padding:25px;
border-radius:14px;
box-shadow:0 10px 25px rgba(0,0,0,0.08);
transition:.3s
}

.card:hover{
transform:translateY(-6px);
box-shadow:0 15px 35px rgba(0,0,0,0.12)
}

.card h3{margin-top:0}

.portfolio-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
gap:20px
}

.portfolio-item{
background:#fff;
padding:20px;
border-radius:12px;
box-shadow:0 8px 20px rgba(0,0,0,0.08)
}

.btn{
display:inline-block;
background:#0066ff;
color:#fff;
padding:12px 22px;
border-radius:8px;
text-decoration:none;
margin-top:15px;
font-weight:600
}

.btn:hover{background:#004ecc}

.contact-box{
text-align:center;
background:#fff;
padding:40px;
border-radius:14px;
box-shadow:0 10px 25px rgba(0,0,0,0.08)
}

footer{
background:#111;
color:#fff;
text-align:center;
padding:25px;
margin-top:60px
}
</style>
</head>
<body>

<header>
<h1>Nezjota Freelancer</h1>
<p>Assistência Virtual • Data Entry • Internet Research</p>
<a class="btn" href="#contato">Contratar Agora</a>
</header>

<nav>
<a href="#sobre">Sobre</a>
<a href="#servicos">Serviços</a>
<a href="#portfolio">Portfólio</a>
<a href="#contato">Contato</a>
</nav>

<section id="sobre">
<h2>Sobre Mim</h2>
<p style="text-align:center;max-width:700px;margin:auto">
Sou freelancer especializado em tarefas digitais e assistência virtual. Ajudo empresas e empreendedores a economizar tempo organizando dados, realizando pesquisas online e executando tarefas administrativas simples com eficiência e atenção aos detalhes.
</p>
</section>

<section id="servicos">
<h2>Meus Serviços</h2>
<div class="cards">

<div class="card">
<h3>Assistência Virtual</h3>
<p>Ajudo empresas e profissionais com tarefas administrativas e organização digital.</p>
</div>

<div class="card">
<h3>Data Entry</h3>
<p>Entrada de dados, digitação e organização de informações em planilhas e documentos.</p>
</div>

<div class="card">
<h3>Internet Research</h3>
<p>Pesquisa de informações, coleta de dados e análise básica de conteúdos online.</p>
</div>

<div class="card">
<h3>Organização de Planilhas</h3>
<p>Criação e organização de planilhas para melhor gestão de informações.</p>
</div>

</div>
</section>

<section id="portfolio">
<h2>Portfólio</h2>
<div class="portfolio-grid">

<div class="portfolio-item">
<h3>Projeto de Organização de Dados</h3>
<p>Estruturação e organização de planilhas para gestão de contatos e informações.</p>
</div>

<div class="portfolio-item">
<h3>Pesquisa de Mercado</h3>
<p>Coleta de informações e contatos de empresas para prospecção de clientes.</p>
</div>

<div class="portfolio-item">
<h3>Suporte Administrativo</h3>
<p>Auxílio em tarefas digitais e organização de documentos online.</p>
</div>

</div>
</section>

<section id="contato">
<h2>33991383366</h2>
<div class="contact-box">
<p>Interessado em trabalhar comigo?</p>
<p>Entre em contato para discutir seu projeto.</p>
<p>Email: joaopedrodossantossouza160@gmail.com</p>
<a class="btn" href="#">Enviar Mensagem</a>
</div>
</section>

<footer>
<p>© 2026 Nezjota Freelancer — Todos os direitos reservados</p>
</footer>

</body>
</html>
