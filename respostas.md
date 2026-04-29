# Respostas dos Exercicios - Catalogo de E-commerce (MongoDB)

---

## Exercicio 1: Criacao e Colecoes (C do CRUD)

**1. Criar o banco de dados `loja_virtual`:**
```javascript
use loja_virtual
```

**2. Criar a colecao `produtos`:**
```javascript
db.createCollection("produtos")
```

**3. Inserir um produto simples usando `insertOne()`:**
```javascript
db.produtos.insertOne({
  nome: "Smartphone Galaxy A15",
  categoria: "Eletronicos",
  preco: 1299.90,
  marca: "Samsung",
  armazenamento: "128GB",
  cor: "Azul"
})
```

**4. Inserir dois outros produtos usando `insertMany()`:**
```javascript
db.produtos.insertMany([
  {
    nome: "MongoDB na Pratica",
    categoria: "Livros",
    preco: 79.90,
    autor: "Joao Silva",
    editora: "Tech Books",
    paginas: 320
  },
  {
    nome: "Camiseta Basica",
    categoria: "Roupas",
    preco: 49.90,
    tamanho: "M",
    cor: "Preta",
    material: "Algodao"
  },
  {
    nome: "Notebook Ultra X",
    categoria: "Eletronicos",
    preco: 3899.90,
    marca: "Lenovo",
    memoria_ram: "16GB",
    processador: "Intel i7"
  },
  {
    nome: "Tenis Runner Pro",
    categoria: "Calcados",
    preco: 299.90,
    tamanho: 42,
    cor: "Branco",
    marca: "Olympikus"
  }
])
```

---

## Exercicio 2: Consultas e Filtros (R do CRUD)

**1. Listar todos os produtos:**
```javascript
db.produtos.find()
```

**2. Buscar produtos com preco superior a 100:**
```javascript
db.produtos.find({ preco: { $gt: 100 } })
```

**3. Listar apenas produtos da categoria `Eletronicos`:**
```javascript
db.produtos.find({ categoria: "Eletronicos" })
```

**4. Retornar apenas o `nome` e o `preco` dos produtos:**
```javascript
db.produtos.find({}, { nome: 1, preco: 1, _id: 0 })
```
> O `_id: 0` oculta o campo `_id`. Os campos com valor `1` sao exibidos.

---

## Exercicio 3: Atualizacao Dinamica (U do CRUD)

**1. Atualizar o preco de um produto especifico com `$set`:**
```javascript
db.produtos.updateOne(
  { nome: "Smartphone Galaxy A15" },
  { $set: { preco: 1199.90 } }
)
```

**2. Adicionar o campo `estoque` para todos os produtos com `updateMany()`:**
```javascript
db.produtos.updateMany(
  {},
  { $set: { estoque: 100 } }
)
```
> O filtro vazio `{}` faz com que a atualizacao seja aplicada a todos os documentos da colecao.

**3. Marcar produtos da categoria `Roupas` com `promocao: true`:**
```javascript
db.produtos.updateMany(
  { categoria: "Roupas" },
  { $set: { promocao: true } }
)
```

---

## Exercicio 4: Exclusao de Dados (D do CRUD)

**1. Remover um produto especifico com `deleteOne()`:**
```javascript
db.produtos.deleteOne({ nome: "Camiseta Basica" })
```

**2. Remover todos os produtos de uma categoria com `deleteMany()`:**
```javascript
db.produtos.deleteMany({ categoria: "Calcados" })
```

---

## Resumo dos Operadores Utilizados

| Operador | Descricao |
|---|---|
| `$gt` | Greater than (maior que) |
| `$set` | Define/atualiza o valor de um campo |
| `insertOne()` | Insere um unico documento |
| `insertMany()` | Insere multiplos documentos |
| `updateOne()` | Atualiza o primeiro documento que corresponde ao filtro |
| `updateMany()` | Atualiza todos os documentos que correspondem ao filtro |
| `deleteOne()` | Remove o primeiro documento que corresponde ao filtro |
| `deleteMany()` | Remove todos os documentos que correspondem ao filtro |
