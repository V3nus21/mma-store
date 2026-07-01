<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Loja MMA</title>

<style>

body{
	background:
	radial-gradient(circle at top left,
	rgba(225,6,0,.15),
	transparent 35%),
	radial-gradient(circle at bottom right,
	rgba(225,6,0,.08),
	transparent 40%),
	#0b0b0b;

	color:white;
}
body::before{
	content: "";
	position: fixed;

	top: 0;
	left: 0;

	width: 100%;
	height: 100%

	background-size: 700px;

	background-repeat: repeat;

	background-position: center;

	opacity: .14;

	pointer-events: none;

	z-index: -1;
}
h1{
	color: white;
	text-align: center;
	font-size: 52px;
	font-weight: 900;
	text-transform: uppercase;
	text-shadow: 0 0 10px rgba(225, 6, 0, 0.6);
	letter-spacing: 2px;
	animation: aparecerTitulo 0.8s  ease-out;
	background: linear-gradient(90deg, #0a0a0a ,#1a1a1a, #0a0a0a);
	padding: 25px;
	border-top: 1px solid #E10600;
	margin: 10px 0;
	border-bottom: 1px solid #E10600;
}
button{
	background-color: #E10600;
	font-weight: bold;
	color: white;
	border: none;
	padding: 12px;
	border-radius: 8px;
	cursor: pointer;
	transition: 0.3s;
	width: 100%;
	box-shadow: 0 0 15px rgba(225, 6, 0, 0.5);
	font-size: 12px;
	text-transform: uppercase;
	letter-spacing: 0.5px;


}
button:hover{
	background-color: #ff2a2a;
	transform: scale(1.03);
}
button:active{
	transform: scale(0.97);
}

.produto{
background:
linear-gradient(rgba(255,255,255,.04), rgba(255,255,255,.04)) padding-box,

linear-gradient(135deg,
rgba(255,255,255,.3),
rgba(225,6,0,.8)) border-box;

border: 1px solid transparent;
	padding: 18px;
	border: 1px solid  rgba(255, 255, 255, 0.05);
	width: 210px;
	min-height: 380px;
	display: flex;
	flex-direction: column;
	justify-content: space-between;
	box-shadow: 0 8px 20px  rgba(0, 0, 0, 0.6);
	transition: transform 0.3s, box-shadow 0.3s;
	text-align: center;
	border: 1px  solid  #2a2a2a;
	border-radius: 10px;
	position: relative;
	overflow: hidden;
}

.produto::before{
	content: "";
	position: absolute;

	top: 0;
	left: -100%;

	width: 60%;
	height: 100%;

	background: linear-gradient(
	90deg,
	transparent,
	rgba(255,255,255,.2),
	transparent
	);

	transform: skewX(-25deg);

	animation: shine 5s infinite;
}
.produto:hover::before{
	animation: shine 1s ease;
}

.produtos{
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
	gap: 25px;
	flex-wrap: wrap;
	justify-content: center;
	padding: 20px;
	max-width: 1200px;
	margin: 0 auto;	
}

.produto:hover{
	transform: translateY(-6px);
	box-shadow: 0 15px 35px rgba(225, 6, 0, 0.25);
	border: 1px solid  #E10600;
}


.preco-antigo{
	color: #888;
	text-decoration: line-through;
	font-size: 16px;
	opacity: 0.6;

}

.preco{
	color: #ff2a2a;
	font-size: 24px;
	font-weight: 900;
}

.desconto{
	background-color: #E10600;
	font-weight: bold;
	color: white;
	width: 80px;
	padding: 8px;
	border-radius: 10px;
	margin: auto;
	font-size: 14px;

}

.imagem-produto{
	width: 100%;
	height: 200px;
	object-fit: cover;
	border-radius: 15px;
	margin-bottom: 15px;
	transition: 0.3s;
}
.imagem-produto:hover{
	transform: scale(1.05);
}


.subtitulo{
	text-align: center;
	color: lightgray;
	font-size: 16px;
	margin top: 10px;
	animation: aparecer 2s;
	opacity: 0.8;
	letter-spacing: 0.5px;

}

.linha{
	width: 250px;
	border: 2px  solid #E10600;
	border-radius: 20px;
	box-shadow: 0 0 15px #E10600;
}


.nome-produto{
	color: #ffffff;
	font-size: 17px;
	font-weight: 600;
	letter-spacing: 0.3px;
	margin: 10px 0;
}
.mensagem{
	position: fixed;
	bottom: 20px;
	left: 50%;
	transform: translateX(-50%);
	background-color: #E10600;
	color: white;
	padding: 12px 20px;
	border-radius: 10px;
	opacity: 0;
	transition: 0.3s;
	pointer-events: none;
}
.fav{
	position: absolute;
	top: 10px;
	right: 10px;
	background: rgba(225, 225, 225, 0.9);
	border: none;
	border-radius: 50%;
	width: 36px;
	height: 36px;
	display: flex;
	align-items: center;
	justify-content: center;
	cursor: pointer;
	font-size: 16px;
	box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
	transition: 0.25s;

}
.fav.ativo{
	background: #E10600;
	color: white;
	transform: scale(1.1);
	box-shadow: 0 0 12px rgba(225, 6, 0, 0.6);
}
.fav:hover{
	transform: scale(1.1);
}
.carrinho{
	position: fixed;
	top: 20px;
	right: 20px;
	background: rgba(15, 15, 15, 0.85);
	backdrop-filter: blur(10px);
	border: 1px solid rgba(225, 6, 0, 0.4);
	padding: 12px 16px;
	border-radius: 12px;
	color: white;
	font-weight: bold;
	font-size: 14px;
	display: flex;
	align-items: center;
	gap: 8px;
	box-shadow: 0 10px 25px rgba(0,0,0,0.5);
	z-index: 999;
	transition: 0.3s ease;
}

.off{
	color: #E10600;
	font-weight: 900;
	text-shadow: 
	0 0 5px #E10600,
	0 0 15px #E10600,
	0 0 25px rgba(225, 6, 0, 0.6);
	padding: 0 10px;

}
.banner{
	position: relative;
	width: 100%;
	height: 320px;
	overflow: hidden;
	border-radius: 15px;
	margin-bottom: 20px;
	box-shadow: 0 10px  25px rgba(0, 0, 0, 0.6);
}

.banner img{
	width: 100%;
	height: 100%;
	object-fit: cover;
	transition: 0.4s;

}
.banner img:hover{
	transform: scale(1.05);
}
.banner::after{
	content: "";
	position: relative;
	inset: 0;
	background: linear-gradient(to right, rgba(0, 0, 0, 0.6), transparent);
}
.particulas{
	position: fixed;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	z-index: -1;
	overflow: hidden;
}
.particulas::before,
.particulas::after{
	content: "";
	position: absolute;
	width: 200%;
	height: 200%;
	background-image: radial-gradient(rgba(225, 6, 0, 0.2) 1px, transparent 1px);
	background-size: 50px 50px;
	animation: moverFundo 20s linear infinite;
	opacity: 10;
}
*{
	box-sizing: border-box;
}
.hero{
	max-width: 1200px;
	margin: 0 auto 30px;
	text-align: center;
}
.hero .banner{
	border-radius: 18px;
	overflow: hidden;
	margin-bottom: 20px;
}

#lista-carrinho{
	font-size: 12px;
	font-weight: normal;
	margin-top: 5px;
	color: #ddd;
	max-width: 180px;
}
.item-carrinho button{
	width: 22px;
	height: 22px;
	padding: 0;
	margin-left: 8px;
	border: none;
	border-radius: 50%;
	background: #E10600;
	color: white;
	font-size: 12px;
	cursor: pointer;
}
.carrinho-btn{
	position: fixed;
	top: 20px;
	right: 20px;
	background: #E10600;
	padding: 10px 14px;
	border-radius: 50px;
	cursor: pointer;
	font-weight: bold;
	z-index: 1000;
}
.carrinho-lateral{
	position: fixed;
	top: 0;
	right: -320px;
	width: 300px;
	height: 100vh;
	background: #111;
	box-shadow: -10px 0 25px rgba(0,0,0,0.5);
	padding: 20px;
	transition: 0.3s ease;
	z-index: 999;
	display: flex;
	flex-direction: column;
	gap: 10px;
}
.carrinho-lateral.ativo{
	right: 0;
}
.carrinho-header button{
	width: 30px;
	height: 30px;
	padding: 0;
	border-radius: 50%;
	background: #E10600;
	color: white;
	font-weight: bold;
	font-size: 14px;
	cursor: pointer;
}

@keyframes aparecerTitulo{
	from{
		opacity: 0;
		transform: translateY(-20px);


	}
	to{
		opacity: 1;
		transform: translateY(0);

	}
}

@keyframes moverFundo{
	from{ 
	transform: translate(0,0);
}
to{
	transform: translate(-50px, -50px);
}
}

@keyframes shine{
	from{
		left:-100%
	}
	to{
		left:200%;
	}
}


@media (max-width: 768px) {

    .produtos{
        gap: 15px;
        padding: 10px;
    }

    .produto{
        width: 45%;
    }

    h1{
        font-size: 35px;
    }

    .subtitulo{
        font-size: 16px;
    }

    .imagem-produto{
        height: 150px;
    }
}


}




</style>





</head>
<body>
	<div class="carrinho-btn" onclick="abrirCarrinho()">
	🛒 <span id="contador">0</span>
</div>

<div id="carrinho-lateral" class="carrinho-lateral">

	<div class="carrinho-header">
		<h3>Seu Carrinho</h3>
		<button onclick="fecharCarrinho()">X</button>
	</div>

	<div id="lista-carrinho"></div>

	<div id="total">Total: R$ 0,00</div>

</div>
	<div class="particulas"></div>

<div class="hero">

<div class="banner">
	<img src="baner.png" alt="Promoções MMA">
</div>

<h1>
MEGA OFERTAS <span class="off">-30%</span>
</h1>


<p class="subtitulo">
	Equipamentos de treino com desconto por tempo limitado
</p>
<hr class="linha">
</div>
 <div class="produtos">
 		<div class="produto">
 		<button class="fav" onclick="favoritar(this)">❤️</button>
 		<img src="mmaluva.webp" class="imagem-produto">
 		<p class="desconto">30% OFF</p>
 		<h2 class="nome-produto">Luvas de MMA</h2>
 		<p class="preco-antigo">R$199,90</p>
 		<p class="preco">R$ 149,90</p>

 		<button onclick="comprar(this,'Luvas de MMA',149.90)">Comprar</button>

 	</div>
 	
 	
 	<div class="produto">
 		<button class="fav" onclick="favoritar(this)">❤️</button>
 		<img src="luva.webp" class="imagem-produto">
 		<p class="desconto">30% OFF</p>
 		<h2 class="nome-produto">Luvas de Boxe</h2>
 		<p class="preco-antigo">R$249,90</p>
 		<p class="preco">R$ 199,90</p>

 		<button onclick="comprar(this,'Luvas de Boxe',199.90)">Comprar</button>

 	</div>

 	
 	<div class="produto">
 		<button class="fav" onclick="favoritar(this)">❤️</button>
 		<img src="bandagem.jpg" class="imagem-produto">
 		<p class="desconto">30% OFF</p>
 		<h2 class="nome-produto">Bandagem</h2>
 		<p class="preco-antigo">R$39,90</p>
 		<p class="preco">R$ 29,90</p>

 		<button onclick="comprar(this,'Bandagem',29.90)">Comprar</button>

 	</div>

 	
 	<div class="produto">
 		<button class="fav" onclick="favoritar(this)">❤️</button>
 		<img src="boca.jpg" class="imagem-produto">
 		<p class="desconto">30% OFF</p>
 		<h2 class="nome-produto">Protetor Bucal</h2>
 		<p class="preco-antigo">R$59,90</p>
 		<p class="preco">R$ 39,90</p>

 		<button onclick="comprar(this,'Protetor Bucal',39.90)">Comprar</button>
 	</div>
 
 	
 	<div class="produto">
 		<button class="fav" onclick="favoritar(this)">❤️</button>
 		<img src="canela.jpg" class="imagem-produto">
 		<p class="desconto">30% OFF</p>
 		<h2 class="nome-produto">Caneleira</h2>
 		<p class="preco-antigo">R$119,90</p>
 		<p class="preco">R$ 89,90</p>

 		<button onclick="comprar(this,'Caneleira',89.90)">Comprar</button>
 	</div>

 	
 	<div class="produto">
 		<button class="fav" onclick="favoritar(this)">❤️</button>
 		<img src="pancada.webp" class="imagem-produto">
 		<p class="desconto">30% OFF</p>
 		<h2 class="nome-produto">Saco</h2>
 		<p class="preco-antigo">R$399,90</p>
 		<p class="preco">R$ 299,90</p>

 		<button onclick="comprar(this,'Saco',299.90)">Comprar</button>
 	</div>

<div class="produto">
	<button class="fav" onclick="favoritar(this)">❤️</button>
 		<img src="kimono.jpg" class="imagem-produto">
 		<p class="desconto">30% OFF</p>
 		<h2 class="nome-produto">Kimono</h2>
 		<p class="preco-antigo">R$349,90</p>
 		<p class="preco">R$ 249,90</p>

 		<button onclick="comprar(this,'Kimono',249.90)">Comprar</button>
 	</div>

 	<div class="produto">
 		<button class="fav" onclick="favoritar(this)">❤️</button>
 		<img src="joelheira.avif" class="imagem-produto">
 		<p class="desconto">30% OFF</p>
 		<h2 class="nome-produto">Joelheira</h2>
 		<p class="preco-antigo">R$79,90</p>
 		<p class="preco">R$ 59,90</p>

 		<button onclick="comprar(this,'Joelheira',59.90)">Comprar</button>
 	</div>

 	<div class="produto">
 		<button class="fav" onclick="favoritar(this)">❤️</button>
 		<img src="corda.png" class="imagem-produto">
 		<p class="desconto">30% OFF</p>
 		<h2 class="nome-produto">Corda de pular</h2>
 		<p class="preco-antigo">R$49,90</p>
 		<p class="preco">R$ 39,90</p>

 		<button onclick="comprar(this,'Corda de pular',39.90)">Comprar</button>
 	</div>

<div id="mensagem" class="mensagem">
	Produto adicionado ao carrinho
</div>


 </div>

<script>
	let contador = 0;
	let total = 0;

function comprar(botao, nome, preco){

	contador++;
	total += preco;

	document.getElementById("contador").textContent = contador;

	document.getElementById("total").textContent =
	"Total: R$ " + total.toFixed(2);

	const lista = document.getElementById("lista-carrinho");

	lista.innerHTML += `
	<div class="item-carrinho" data-preco="${preco}">
		<span>• ${nome}</span>
		<button onclick="removerItem(this)">X</button>
	</div>
	`;

	animarParaCarrinho(botao);

}
	function removerItem(botao){

	const item = botao.parentElement;

	const preco = parseFloat(item.getAttribute("data-preco"));

	item.remove();

	contador--;
	total -= preco;

	document.getElementById("contador").textContent = contador;

	document.getElementById("total").textContent =
	"Total: R$ " + total.toFixed(2);

}

	function favoritar(botao){
		botao.classList.toggle("ativo")
	}
	function abrirCarrinho(){
	document.getElementById("carrinho-lateral").classList.add("ativo");
}

function fecharCarrinho(){
	document.getElementById("carrinho-lateral").classList.remove("ativo");
}
function animarParaCarrinho(botao){

	const img = botao.parentElement.querySelector("img");

	const clone = img.cloneNode(true);

	const rect = img.getBoundingClientRect();

	clone.style.position = "fixed";
	clone.style.left = rect.left + "px";
	clone.style.top = rect.top + "px";
	clone.style.width = "100px";
	clone.style.height = "100px";
	clone.style.transition = "all 0.8s ease";
	clone.style.zIndex = 9999;
	clone.style.borderRadius = "10px";

	document.body.appendChild(clone);

	const carrinho = document.querySelector(".carrinho-btn");

	const carrinhoRect = carrinho.getBoundingClientRect();

	setTimeout(() => {

		clone.style.left = carrinhoRect.left + "px";
		clone.style.top = carrinhoRect.top + "px";
		clone.style.width = "20px";
		clone.style.height = "20px";
		clone.style.opacity = "0.2";

	}, 10);

	setTimeout(() => {
		clone.remove();
	}, 900);

}
	
</script>

</body>
</html>
