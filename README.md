# 📦 Documentação — Cadastro de produtos

Obbservação: README e parte do código (JavaScript) feito com a ajuda do ChatGPT.

## 1. Objetivo do projeto

Sistema simples de cadastro e gerenciamento de produtos utilizando HTML, CSS e JavaScript.

O projeto permite:
- Cadastrar produtos.
- Exibir produtos na página.
- Aumentar ou diminuir a quantidade em estoque.
- Salvar os produtos no `localStorage`.
- Recuperar os produtos após atualizar a página.

---

## 2. Estrutura HTML

### `#inputs`

Seção responsável pelos campos de entrada de dados.

| Elemento | ID | Função |
|---|---|---|
| Input | `nomeProduto` | Nome do produto |
| Input | `valorProduto` | Preço do produto |
| Input | `quantidadeProduto` | Quantidade inicial |
| Button | `addProduct` | Aciona o cadastro |

### `#estoqueContainer`

Container responsável por receber dinamicamente os produtos cadastrados.

Cada produto é representado por uma `section` com a classe `.estoque`.

---

## 3. Estrutura CSS

O CSS é responsável pela aparência da aplicação.

Principais seletores:

- `*`: aplica configurações gerais aos elementos.
- `body`: define o fundo e a organização geral da página.
- `#inputs`: organiza os campos de entrada.
- `.estoque`: organiza os dados dos produtos utilizando CSS Grid.
- `.acoes`: organiza os botões de quantidade.
- `.mais` e `.menos`: personalizam os botões de incremento e decremento.

---

## 4. JavaScript

### 4.1 — Array de produtos

`const produtos` contém os cinco produtos iniciais do sistema.

Cada produto é representado por um objeto com três propriedades:

- `name`: nome.
- `price`: preço.
- `quantify`: quantidade.

Exemplo:

```js
{
    name: 'Caderno escolar',
    price: 'R$7,35',
    quantify: '10'
}
```

### 4.2 — Seleção de elementos HTML

O método `document.getElementById()` seleciona elementos HTML através de seus IDs.

As referências são armazenadas em constantes para serem utilizadas posteriormente.

### 4.3 — Função `Adicionar()`

Responsável pelo cadastro de novos produtos.

Etapas:

1. Obtém os valores dos inputs utilizando `.value`.
2. Cria uma estrutura HTML utilizando template literals (crases).
3. Insere o novo produto no início do container.
4. Adiciona o objeto ao array `produtosAtuais` utilizando `.unshift()`.
5. Atualiza os dados no `localStorage` utilizando `localStorage.setItem()` e `JSON.stringify()`.

### 4.4 — Evento de clique

O método `.addEventListener()` registra eventos nos elementos.

O botão `addProduct` recebe um evento `click` que executa a função `Adicionar()`.

Também existe um evento de clique registrado no `document.body`, responsável pelos botões `+1` e `-1`.

### 4.5 — Event Delegation

O projeto utiliza delegação de eventos.

Em vez de registrar um evento individual em cada botão de quantidade, o evento é registrado no `body`.

Isso funciona graças à propagação de eventos (event bubbling).

Métodos utilizados:

| Método/propriedade | Função |
|---|---|
| `event.target` | Identifica o elemento que recebeu o clique. |
| `.closest()` | Procura o elemento correspondente ao seletor entre o próprio elemento e seus ancestrais. |
| `.querySelectorAll()` | Seleciona todos os elementos correspondentes ao seletor. |
| `.matches()` | Verifica se um elemento corresponde a um seletor CSS. |

### 4.6 — Controle de quantidade

O código utiliza `Number()` para converter o conteúdo do parágrafo em número.

- `.mais`: incrementa a quantidade em 1.
- `.menos`: decrementa a quantidade em 1, desde que ela seja maior que zero.

### 4.7 — LocalStorage

O `localStorage` permite armazenar dados no navegador, mantendo-os mesmo após atualizar ou fechar a página.

Métodos utilizados:

| Método | Função |
|---|---|
| `localStorage.getItem()` | Recupera um valor armazenado. |
| `localStorage.setItem()` | Salva ou atualiza um valor. |
| `JSON.stringify()` | Converte um objeto ou array em texto JSON. |
| `JSON.parse()` | Converte um texto JSON em objeto ou array JavaScript. |

O sistema verifica se já existem dados salvos.

- Se existirem, recupera os produtos.
- Se não existirem, utiliza o array inicial `produtos` e salva seus dados.

### 4.8 — Renderização dos produtos

O método `.forEach()` percorre o array `produtosAtuais`.

Para cada produto:

1. Cria uma estrutura HTML com template literals.
2. Insere essa estrutura no `estoqueContainer`.

O método `insertAdjacentHTML()` é utilizado para inserir HTML em posições específicas.

Posições utilizadas:

- `afterbegin`: insere dentro do elemento, antes do primeiro filho.
- `beforeend`: insere dentro do elemento, depois do último filho.

---

## 5. Métodos e conceitos para consultar

| Recurso | Categoria |
|---|---|
| `getElementById()` | Método |
| `.addEventListener()` | Método |
| `.insertAdjacentHTML()` | Método |
| `.closest()` | Método |
| `.querySelectorAll()` | Método |
| `.matches()` | Método |
| `.forEach()` | Método |
| `.push()` | Método de array |
| `.unshift()` | Método de array |
| `.value` | Propriedade |
| `.textContent` | Propriedade |
| `.target` | Propriedade do evento |
| `.length` | Propriedade |
| `JSON.stringify()` | Método |
| `JSON.parse()` | Método |

---

## 6. Observações sobre a versão atual

**Persistência da quantidade:** atualmente, os botões `+1` e `-1` alteram o conteúdo exibido na página, mas não atualizam o array nem o `localStorage`. Portanto, essas alterações são perdidas após atualizar a página.

**Validação dos inputs:** ainda não existe validação para impedir campos vazios ou valores inválidos.

**Inserção de HTML:** os dados dos inputs são inseridos diretamente em uma string HTML. Em uma versão mais segura, é interessante estudar `textContent` para inserir textos sem interpretá-los como HTML.

---

## 7. Conclusão

O projeto reúne conceitos fundamentais de JavaScript, principalmente manipulação do DOM, eventos, arrays, objetos, funções, template literals e armazenamento local.

É um projeto de prática e aprendizado, que pode ser expandido futuramente.
