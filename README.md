<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CredFácil Soluções - Empréstimo Pessoal</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #f4f6f9;
}

header {
    background: #0d47a1;
    color: white;
    padding: 20px;
    text-align: center;
}

.hero {
    text-align: center;
    padding: 60px 20px;
    background: linear-gradient(135deg, #1565c0, #42a5f5);
    color: white;
}

.hero h1 {
    font-size: 36px;
}

.btn {
    display: inline-block;
    padding: 15px 30px;
    background: #00c853;
    color: white;
    text-decoration: none;
    border-radius: 5px;
    margin-top: 20px;
    font-weight: bold;
}

.section {
    padding: 50px 20px;
    text-align: center;
}

.simulador {
    background: white;
    padding: 30px;
    max-width: 400px;
    margin: auto;
    border-radius: 8px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

input {
    width: 100%;
    padding: 10px;
    margin: 10px 0;
}

.resultado {
    margin-top: 15px;
    font-weight: bold;
    color: #0d47a1;
}

footer {
    background: #0d47a1;
    color: white;
    text-align: center;
    padding: 20px;
}

.whatsapp-float {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #25d366;
    color: white;
    padding: 15px 18px;
    border-radius: 50%;
    font-size: 22px;
    text-decoration: none;
}
</style>
</head>

<body>

<header>
    <h2>CredFácil Soluções</h2>
    <p>Empréstimo pessoal rápido e seguro</p>
</header>

<section class="hero">
    <h1>Dinheiro na sua conta em até 24h</h1>
    <p>Simule agora e fale com nosso atendimento</p>
    <a class="btn" href="#simulador">Simular Agora</a>
</section>

<section class="section" id="simulador">
    <h2>Simulador de Empréstimo</h2>

    <div class="simulador">
        <input type="number" id="valor" placeholder="Valor desejado (R$)">
        <input type="number" id="parcelas" placeholder="Quantidade de parcelas">

        <button class="btn" onclick="calcular()">Calcular</button>

        <div class="resultado" id="resultado"></div>
    </div>
</section>

<section class="section">
    <h2>Por que escolher a CredFácil?</h2>
    <p>✔ Aprovação rápida</p>
    <p>✔ Atendimento humanizado</p>
    <p>✔ Total segurança de dados</p>
</section>

<footer>
    <p>© 2026 CredFácil Soluções - Todos os direitos reservados</p>
</footer>

<a class="whatsapp-float" href="https://wa.me/5599999999999" target="_blank">💬</a>

<script>
function calcular() {
    var valor = document.getElementById("valor").value;
    var parcelas = document.getElementById("parcelas").value;

    if(valor && parcelas){
        var taxa = 0.08; // 8% juros exemplo
        var total = valor * (1 + taxa);
        var parcela = total / parcelas;

        document.getElementById("resultado").innerHTML =
        "Parcela aproximada: R$ " + parcela.toFixed(2);
    } else {
        document.getElementById("resultado").innerHTML =
        "Preencha todos os campos.";
    }
}
</script>

</body>
</html>
