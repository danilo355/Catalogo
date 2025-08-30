<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Catálogo Online</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f4f4f4; }
    header { background: #222; color: #fff; padding: 15px; text-align: center; }
    .container { padding: 20px; }
    .produto { background: #fff; padding: 15px; margin: 10px; border-radius: 10px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); display: inline-block; width: 200px; vertical-align: top; }
    .produto h3 { margin: 0; }
    .produto button { background: #222; color: #fff; border: none; padding: 8px; margin-top: 8px; border-radius: 5px; cursor: pointer; }
    #carrinho { background: #fff; padding: 15px; margin: 10px 0; border-radius: 10px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); }
    #whatsapp-btn { position: fixed; bottom: 20px; right: 20px; background: #25D366; color: white; padding: 15px; border-radius: 50%; font-size: 22px; cursor: pointer; text-decoration: none; }
    #admin-area { display: none; }
  </style>
</head>
<body>
  <header>
    <h1>Catálogo Online</h1>
    <button onclick="abrirLogin()">Área do Admin</button>
  </header>

  <div class="container" id="cliente-area">
    <h2>Produtos</h2>
    <div id="produtos"></div>

    <div id="carrinho">
      <h2>Carrinho</h2>
      <ul id="itens-carrinho"></ul>
    </div>
  </div>

  <div class="container" id="admin-area">
    <h2>Área do Administrador</h2>
    <input type="text" id="nomeProduto" placeholder="Nome do produto">
    <input type="text" id="precoProduto" placeholder="Preço">
    <button onclick="adicionarProduto()">Adicionar Produto</button>
    <ul id="listaAdmin"></ul>
  </div>

  <a id="whatsapp-btn" href="https://wa.me/5511913262623" target="_blank">💬</a>

  <script>
    let produtos = JSON.parse(localStorage.getItem("produtos")) || [
      { nome: "Camisa", preco: "49,90" },
      { nome: "Calça", preco: "89,90" }
    ];

    let carrinho = [];

    function renderizarProdutos() {
      const container = document.getElementById("produtos");
      container.innerHTML = "";
      produtos.forEach((p, i) => {
        container.innerHTML += `<div class='produto'>
          <h3>${p.nome}</h3>
          <p>R$ ${p.preco}</p>
          <button onclick="adicionarCarrinho(${i})">Adicionar ao Carrinho</button>
        </div>`;
      });
      atualizarAdmin();
    }

    function adicionarCarrinho(i) {
      carrinho.push(produtos[i]);
      atualizarCarrinho();
    }

    function atualizarCarrinho() {
      const lista = document.getElementById("itens-carrinho");
      lista.innerHTML = "";
      carrinho.forEach((item) => {
        lista.innerHTML += `<li>${item.nome} - R$ ${item.preco}</li>`;
      });
    }

    function abrirLogin() {
      let senha = prompt("Digite a senha de administrador:");
      if (senha === "Nathan2304") {
        document.getElementById("admin-area").style.display = "block";
      } else {
        alert("Senha incorreta!");
      }
    }

    function adicionarProduto() {
      let nome = document.getElementById("nomeProduto").value;
      let preco = document.getElementById("precoProduto").value;
      if (nome && preco) {
        produtos.push({ nome, preco });
        localStorage.setItem("produtos", JSON.stringify(produtos));
        renderizarProdutos();
      }
    }

    function atualizarAdmin() {
      const lista = document.getElementById("listaAdmin");
      lista.innerHTML = "";
      produtos.forEach((p, i) => {
        lista.innerHTML += `<li>${p.nome} - R$ ${p.preco}</li>`;
      });
    }

    renderizarProdutos();
  </script>
</body>
</html>
