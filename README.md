IntelliHub/
│
├── index.html
├── login.html
├── styles.css
├── main.js
└── assets/
    ├── ai-dashboard.jpg
    ├── productivity.jpg
    ├── marketing.jpg
    └── nutrition.jpg
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>IntelliHub - Sua IA multifuncional</title>
  <link rel="stylesheet" href="styles.css" />
  <script defer src="main.js"></script>
</head>
<body>
  <header>
    <div class="logo">🤖 IntelliHub</div>
    <nav>
      <a href="#features">Funcionalidades</a>
      <a href="#pricing">Planos</a>
      <a href="#demo">Demo</a>
      <a href="login.html" class="btn">Área do Cliente</a>
    </nav>
  </header>

  <section class="hero">
    <div class="hero-text">
      <h1>Potencialize sua produtividade com IA</h1>
      <p>Assistente inteligente para <b>marketing, nutrição, texto, imagem e muito mais.</b></p>
      <a href="#pricing" class="cta">Comece Agora</a>
    </div>
    <img src="assets/ai-dashboard.jpg" alt="Painel IA">
  </section>

  <section id="features" class="features">
    <h2>O que o IntelliHub faz?</h2>
    <div class="grid">
      <div><img src="assets/productivity.jpg"><h3>Produtividade</h3><p>Organize suas tarefas e maximize seu tempo.</p></div>
      <div><img src="assets/marketing.jpg"><h3>Marketing</h3><p>Crie campanhas e textos poderosos com IA.</p></div>
      <div><img src="assets/nutrition.jpg"><h3>Nutrição</h3><p>Monte planos alimentares personalizados.</p></div>
    </div>
  </section>

  <section id="pricing" class="pricing">
    <h2>Planos e Preços</h2>
    <div class="plans">
      <div class="plan">
        <h3>Gratuito</h3>
        <p>Ideal para testar</p>
        <h4>R$0/mês</h4>
        <button>Começar</button>
      </div>
      <div class="plan highlight">
        <h3>Pro</h3>
        <p>Para profissionais</p>
        <h4>R$49/mês</h4>
        <button>Assinar</button>
      </div>
      <div class="plan">
        <h3>Empresarial</h3>
        <p>Para equipes</p>
        <h4>R$149/mês</h4>
        <button>Entrar em Contato</button>
      </div>
    </div>
  </section>

  <section id="demo" class="demo">
    <h2>Experimente a Demo</h2>
    <p>Teste o poder da IA agora mesmo.</p>
    <a href="#" class="cta">Ver Demo</a>
  </section>

  <footer>
    <p>© 2025 IntelliHub. Todos os direitos reservados.</p>
    <p>🌎 English version available soon.</p>
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Login - IntelliHub</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body class="login-page">
  <div class="login-container">
    <h1>Área do Cliente</h1>
    <form name="login" method="POST" data-netlify="true">
      <input type="hidden" name="form-name" value="login">
      <input type="email" name="email" placeholder="Seu e-mail" required>
      <input type="password" name="senha" placeholder="Sua senha" required>
      <button type="submit">Entrar</button>
    </form>
    <p><a href="index.html">Voltar ao site</a></p>
  </div>
</body>
</html>
* { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }

body {
  background: #0b0b0f;
  color: #f2f2f2;
  line-height: 1.6;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background: #111;
  border-bottom: 1px solid #222;
}

.logo { font-weight: 700; font-size: 1.4rem; color: #4da6ff; }

nav a {
  color: #ddd;
  margin-left: 20px;
  text-decoration: none;
}

nav .btn {
  background: #4da6ff;
  padding: 8px 16px;
  border-radius: 6px;
  color: white;
}

.hero {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 4rem 2rem;
  flex-wrap: wrap;
}

.hero img {
  width: 50%;
  border-radius: 10px;
}

.cta {
  display: inline-block;
  margin-top: 20px;
  padding: 12px 24px;
  background: #4da6ff;
  color: #fff;
  border-radius: 6px;
  text-decoration: none;
}

.features, .pricing, .demo {
  text-align: center;
  padding: 4rem 2rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.grid img {
  width: 100%;
  border-radius: 8px;
}

.plans {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 2rem;
  margin-top: 2rem;
}

.plan {
  background: #1a1a1f;
  padding: 2rem;
  border-radius: 10px;
  width: 250px;
}

.plan.highlight {
  border: 2px solid #4da6ff;
}

button {
  background: #4da6ff;
  border: none;
  color: white;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
}

.login-page {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background: #0b0b0f;
}

.login-container {
  background: #1a1a1f;
  padding: 2rem;
  border-radius: 10px;
  width: 300px;
  text-align: center;
}

.login-container input {
  width: 100%;
  padding: 10px;
  margin: 8px 0;
  border-radius: 6px;
  border: none;
  background: #222;
  color: #eee;
}
document.addEventListener("DOMContentLoaded", () => {
  console.log("🚀 IntelliHub carregado com sucesso!");
});
ai-dashboard.jpg
productivity.jpg
marketing.jpg
nutrition.jpg
cd IntelliHub
git init
git add .
git commit -m "🚀 IntelliHub - initial commit"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/IntelliHub.git
git push -u origin main

