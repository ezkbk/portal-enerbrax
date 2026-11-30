# Portal Enerbrax — Runbook de Manutenção

> Este arquivo é lido automaticamente pelo Claude/Cowork ao abrir esta pasta.
> Explica **o que é o portal, como atualizar os números, como gerenciar clientes e logins,
> e como publicar com segurança**. Serve para a pessoa responsável e para o Claude dela.

> **⚠️ Desde 30/11/2026, o `index.html` é o portal v2: não tem dado nem senha no arquivo.**
> Os dados, os clientes e os logins ficam no Firestore e são administrados pela **Central → Portais de clientes**
> (atualização mensal pela aba "Atualizar mês"). As seções 3 a 6 abaixo descrevem o modelo antigo e ficam só como
> histórico. **Não volte a colar `CLIENTS_DB` ou `USERS` no arquivo.** O `v2.html` agora só redireciona para a raiz.
> Para voltar ao modelo antigo: `git revert` do commit da virada (o portal antigo, com os dados, está no histórico do Git).

---

## 1. O que é / onde fica

- **Portal Enerbrax**: portal de energia que o **cliente** acessa para ver o próprio consumo,
  custos (livre × cativo), economia e custo médio por unidade e por mês.
- **Repositório GitHub**: `ezkbk/portal-enerbrax` (branch `main`).
- **No ar (Netlify)**: https://portalenerbrax.netlify.app/ — **publica sozinho a cada push**.
- **Sem backend e sem build.** Tudo (dados + código) vive dentro do `index.html`.

## 2. Arquivos da pasta

| Arquivo | O que é | Publicar? |
|---|---|---|
| `index.html` | O portal no ar, com os clientes reais embutidos | **Sim** (é o que vai pro ar) |
| `index_DEMO.html` | Versão anonimizada (login `demo` / `demo2026`, "Cliente Demonstração") para enviar como amostra | Sim, é inofensivo |
| `_PORTAL_COMPLETO_todos_clientes.html` | Cópia de trabalho com **todos** os clientes juntos | **NÃO** sem necessidade — concentra dados de todo mundo |

## 3. Estrutura de dados dentro do index.html

Dois objetos no `<script>` principal:

### `CLIENTS_DB[chaveCliente]`
```
{
  displayName: "Anjo Tintas",
  units: [
    { id:"u1", name:"Unidade 1 e 3", color:"#00B4D0", data:[
        { label:"Jan/25", mwh, dist, forn, ccee, livre, cativo, eco, eco_pct, cm },
        ... um objeto por mês ...
    ]},
    ... outras unidades ...
  ]
}
```
Campos de cada mês: `mwh` (consumo), `dist` (custo distribuição R$), `forn` (custo fornecimento R$),
`ccee` (R$), `livre` (custo total no mercado livre R$), `cativo` (quanto seria no cativo R$),
`eco` (economia R$ = cativo − livre), `eco_pct` (economia em fração, ex.: 0.25 = 25%),
`cm` (custo médio R$/MWh).

### `USERS`
```
{
  "admin": { pass:"...", role:"admin" },
  "anjo":  { pass:"...", role:"client", client:"anjo" }   // client aponta para a chave em CLIENTS_DB
}
```
Login do cliente: `role:"client"` + `client` igual à chave em `CLIENTS_DB`. O `admin` vê todos.

## 4. Atualização mensal (o mais comum)

Para cada unidade do cliente, acrescentar **um objeto de mês** no fim do array `data` daquela unidade,
com os campos da seção 3. Confira que `eco = cativo − livre` e que `eco_pct = eco / cativo` batem com a
planilha de origem. Mantenha a ordem cronológica dos meses.

## 5. Adicionar um cliente novo

1. Criar uma entrada em `CLIENTS_DB["novachave"]` com `displayName` e as `units` (cada uma com seu `data`).
2. Criar o login em `USERS["usuario"] = { pass:"...", role:"client", client:"novachave" }`.
3. Validar (seção 7) e publicar.

## 6. Modelo de segurança — leia antes de prometer sigilo ao cliente

**O login é client-side e os dados ficam no arquivo.** As senhas estão em `USERS` e os números em
`CLIENTS_DB`, dentro do `index.html` que o Netlify entrega. Quem souber a URL e olhar o código-fonte
vê a estrutura. A tela de login é uma conveniência, **não** uma barreira de verdade:

- Não trate este portal como sigiloso entre clientes no estado atual.
- Para enviar amostra, use **`index_DEMO.html`** (já anonimizado), nunca o `index.html` real.
- **Evolução planejada (v2):** mover autenticação para Firebase Auth e os dados para o Firestore
  (como a Central já faz), com regra que entrega a cada cliente só o que é dele. Enquanto isso não
  acontece, pese o que se publica aqui.

## 7. Validar antes de publicar

- Sintaxe do `<script>` (sem erro de JS).
- Abrir o portal, logar como o cliente alterado e conferir se os gráficos e totais batem com a planilha.
- Conferir que nenhum cliente sumiu e que o `index_DEMO.html` continua anonimizado.

## 8. Publicar

GitHub Desktop → resumo curto → **Commit** → **Push**. O Netlify republica em 1–2 min. Conferir no link.

> Regra de ouro: é um portal que o **cliente** vê. Número errado publicado é visível na hora — na dúvida,
> conferir antes de dar push.

---

## 9. v2 — dados no Firestore (em paralelo ao index.html)

O `v2.html` é o mesmo portal com uma diferença: **não tem dado nem senha no arquivo**. O login é pelo Firebase,
e cada cliente recebe só o documento dele (`portais/enerbrax/clientes/{cliente}`). Os dados, os clientes e os
acessos são administrados pela **Central → Portais de clientes**. Detalhes em
`central-c102/_docs/PORTAIS_V2.md`.

- Até a virada, o `index.html` continua sendo o portal no ar. Mudança de layout feita nele precisa ser repetida no
  `v2.html`.
- Na virada, o `v2.html` passa a ser o `index.html`. A partir daí, as seções 3 a 5 deste runbook (dados no
  arquivo) deixam de valer: os dados passam a entrar pela Central.
- **Atualização mensal no v2:** Central → Portais de clientes → **Atualizar mês**. Solte a planilha de alimentação
  do cliente, confira os meses novos e alterados e grave.
