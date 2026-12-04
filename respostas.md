# Atividade 1 — Caça ao fetch

**Nome:** PREENCHA AQUI SEU NOME

Abra os arquivos `frontend/js/listar_jogos.js`, `frontend/js/cadastrar_jogo.js` e `frontend/js/plataformas.js`, que já funcionam, e responda abaixo (escreva depois de cada seta).

1. Em qual arquivo e função o jogo é **excluído**? Qual é o `method`?
   → Nos três arquivos analisados não há exclusão: em `listar_jogos.js` a
   coluna de ações é criada vazia, sem botão de excluir. A exclusão
   aparece no laboratório (`lab.js`, passo 5), com o method `DELETE`.

2. Em qual arquivo está o `fetch` que busca a lista de jogos do catálogo? Qual é a rota?
   → Em `listar_jogos.js`, dentro da função `buscar(rota)`, chamada por
   `carregarJogos()`. A rota é `/jogos/` (URL completa: `API_URL + "/jogos/"`).
   A mesma função também busca `/plataformas/` para mostrar o nome da plataforma.

3. No `cadastrar_jogo.js`, qual linha decide se o fetch será POST ou PUT?
   → `const metodo = id ? "PUT" : "POST";`. Se existe `id` na URL (?id=3)
   é edição (PUT); se não existe, é cadastro (POST). A linha logo acima,
   `const url = id ? ... : ...`, escolhe a URL do mesmo jeito.

4. Qual trecho envia os dados do formulário para a API? Quais são os três itens obrigatórios?
   → O `fetch(url, { method, headers, body: JSON.stringify(dados) })` no
   evento `submit` do formulário, enviando o objeto `dados`. Os três itens
   obrigatórios (os que a função `validar()` exige) são: título, preço
   (maior que zero) e plataforma. O gênero é opcional.

5. Onde está definido o endereço base da API (`127.0.0.1:8000`)?
   → No arquivo `js/config.js`, na constante `API_URL`. Os outros arquivos
   .js usam essa constante, então se a porta mudar só ele precisa ser alterado.

6. O que aparece na tela quando a API está desligada? Em qual trecho isso é decidido?
   → Aparece uma mensagem de erro: "Não consegui falar com a API. Ela está
   ligada?" (em `listar_jogos.js`: "Não foi possível carregar os jogos. A
   API está rodando?"). Isso é decidido no bloco `catch` do `try/catch`,
   porque o `fetch` lança erro quando não consegue conectar.

7. No `plataformas.js`, qual é a diferença entre o `fetch` que lista e o que cadastra?
   → O que lista é um GET simples: `fetch(API_URL + "/plataformas/")`, sem
   method, headers nem body, e só lê a resposta com `.json()`. O que
   cadastra usa `method: "POST"`, `headers` com `Content-Type: application/json`
   e `body: JSON.stringify({ nome: nome })`, e ainda confere `resposta.ok`
   (se der erro, como nome repetido (409), mostra o `detail` da API).