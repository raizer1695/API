# API
trabalho de api 

Documentação da API de Produtos

# Código base

const express = require('express');
const app = express();

app.use(express.json());

const express = require('express');
const app = express();

// ESSENCIAL: Middleware JSON
app.use(express.json());

// Dados em memória
let produtos = [
    { id: 1, nome: "Notebook", preco: 3500, categoria: "Informática" },
    { id: 2, nome: "Mouse", preco: 150, categoria: "Informática" }
;

let proximoId = 3; // Controla próximo ID

// POST /api/produtos - Criar novo produto
app.post('/api/produtos', (req, res) => {
    // 1. Pegar dados do body
    const { nome, preco, categoria } = req.body;
    
    // 2. Criar objeto do novo produto
    const novoProduto = {
        id: proximoId++,    // Gera ID e incrementa
        nome,
        preco,
        categoria
    };
    
    // 3. Adicionar ao array
    produtos.push(novoProduto);
    
    // 4. Retornar produto criado com status 201
    res.status(201).json(novoProduto);
});

app.listen(3000, () => console.log('🚀 API na porta 3000'));

app.listen(3000, () => console.log('🚀 API na porta 3000'));

# Endpoints

escrição: Cria um novo produto

URL: http://localhost:3000/api/produtos

# Body (JSON):

{
  "nome": "Teclado",
  "preco": 200,
  "categoria": "Informática"
}

respoosta

{
  "id": 3,
  "nome": "Teclado",
  "preco": 200,
  "categoria": "Informática"
}

# Exemplos no Postman

Criar Produto

Método: POST

URL: http://localhost:3000/api/produtos

Body: raw → JSON

{
  "nome": "Monitor",
  "preco": 1200,
  "categoria": "Informática"
}


metodos GET

  http://localhost:3000/api/produtos

  {
    "id": 1,
    "nome": "Notebook",
    "preco": 3500,
    "categoria": "Informática"
  }

busca po ID
 
  http://localhost:3000/api/produtos/1
  {
  "id": 1,
  "nome": "Notebook",
  "preco": 3500,
  "categoria": "Informática"
}

JSON
{
  "erro": "Produto não encontrado"
}



# Validações implementadas

1
{
  "nome": "Monitor",
  "preco": 1200,
  "categoria": "Informática"
}

2
{
  "nome": "Headset",
  "preco": 300,
  "categoria": "Áudio"
}

3
{
  "nome": "Cadeira Gamer",
  "preco": 900,
  "categoria": "Móveis"
}

4
{
  "nome": "Webcam",
  "preco": 180,
  "categoria": "Acessórios"
}

5
{
  "nome": "Microfone",
  "preco": 400,
  "categoria": "Áudio"
}

<img width="637" height="419" alt="Captura de tela 2026-03-19 193817" src="https://github.com/user-attachments/assets/de7d19ea-47b9-4226-b158-1f1ad0af0401" />
<img width="684" height="424" alt="Captura de tela 2026-03-19 193827" src="https://github.com/user-attachments/assets/2804da25-0d38-4e0b-a6c6-5e62f54e87ca" />
<img width="636" height="272" alt="Captura de tela 2026-03-19 193846" src="https://github.com/user-attachments/assets/67d999b5-f80c-4cb8-b3df-f26c5851f9e4" />
<img width="1536" height="710" alt="Erro de produto não encontrado (1)" src="https://github.com/user-attachments/assets/a26673be-b5eb-41d4-983d-0ef143f193df" />
<img width="555" height="205" alt="Captura de tela 2026-03-19 194009" src="https://github.com/user-attachments/assets/20889cdf-9f15-4ee5-8bae-b3719b1f8903" />
<img width="463" height="205" alt="Captura de tela 2026-03-19 194016" src="https://github.com/user-attachments/assets/cd99f1a3-9d1d-46ef-a985-8dc7d4dfd32b" />










