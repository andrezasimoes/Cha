# Chá de casa nova — Andreza Simões

Lista de presentes online do chá de casa nova da Andreza.

**Site:** https://andrezasimoes.github.io/Casa_Nova_Andreza_Simoes/

Os convidados veem as sugestões de presente, escolhem um item e confirmam com o próprio nome. O item fica reservado na hora, para ninguém repetir.

---

## Como funciona

1. O convidado abre o link e navega pelos itens. Dá para filtrar por ambiente, faixa de valor e situação (disponíveis ou já escolhidos).
2. Toca em **Quero dar este**, digita o nome e confirma.
3. A escolha vai para uma planilha Google, e a página marca o item como **Já escolhido** para todos.
4. Se quiser, o convidado avisa a Andreza pelo WhatsApp com uma mensagem pronta.

Quem visita o site **não vê** quem vai dar cada presente. Os nomes ficam só na planilha.

---

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | A página completa: visual, lista de itens e funcionamento |
| `fotos/` | Fotos dos produtos, uma por item, com o código como nome |
| `planilha_apps_script.gs` | Código que liga a página à planilha Google (fica no Apps Script, não precisa estar aqui) |
| `README.md` | Este arquivo |

---

## O que editar no `index.html`

No GitHub, abra o `index.html`, toque no lápis (editar) e procure o bloco **O QUE EDITAR**, perto do começo do código:

```js
const WHATS = "556293190916";   // WhatsApp da Andreza: 55 + DDD + número, só dígitos
const PLANILHA = "";            // link do App da Web do Apps Script (termina em /exec)
const TAKEN = [];               // só é usado se PLANILHA estiver vazio
```

Depois de editar, salve com **Commit changes**. O site atualiza em 1 a 2 minutos.

---

## Códigos dos itens e fotos

Cada item tem um código. Para pôr foto num item, salve a imagem na pasta `fotos/` com o código como nome, por exemplo `fotos/c1.jpg`. Os formatos aceitos são `.jpg`, `.jpeg`, `.png` e `.webp`. Item sem foto mostra uma ilustração lilás.

| Código | Item | Código | Item |
|---|---|---|---|
| c1 | Jogo de panelas antiaderentes | m1 | Aparelho de jantar |
| c2 | Frigideira antiaderente | m2 | Faqueiro |
| c3 | Jogo de facas com cepo | m3 | Taças |
| c4 | Tábuas de corte | m4 | Copos de vidro |
| c5 | Potes herméticos de vidro | m5 | Jogo americano |
| c6 | Utensílios de silicone | m6 | Travessas de servir |
| c7 | Refratários de vidro | m7 | Xícaras de café |
| c8 | Escorredor de louça | m8 | Jarra de vidro |
| c9 | Lixeira inox com pedal | b1 | Jogo de lençol |
| c10 | Panos de prato | b2 | Edredom ou manta de cama |
| e1 | Air fryer | b3 | Travesseiros |
| e2 | Liquidificador | b4 | Jogo de toalhas |
| e3 | Cafeteira | b5 | Tapete de banheiro |
| e4 | Chaleira elétrica | b6 | Kit para bancada |
| e5 | Sanduicheira | e7 | Ferro de passar |
| e6 | Mixer | e8 | Aspirador vertical |

**Dicas para as fotos:** fundo branco ou claro, de preferência na horizontal, até uns 300 KB cada, nome em minúsculo. Fotos de qualquer tamanho aparecem inteiras dentro do cartão.

---

## Planilha de presentes (configuração única)

1. Crie uma planilha em branco no Google Sheets, de preferência na conta da Andreza.
2. Vá em **Extensões → Apps Script**, apague o conteúdo, cole o código de `planilha_apps_script.gs` e salve.
3. Clique em **Implantar → Nova implantação**, escolha o tipo **App da Web**, com:
   - Executar como: **Eu**
   - Quem pode acessar: **Qualquer pessoa**
4. Clique em **Implantar** e autorize. Se aparecer "app não verificado", clique em **Avançado → Acessar**.
5. Copie o link que termina em `/exec` e cole em `const PLANILHA = "..."` no `index.html`.
6. Teste: reserve um item com o nome "Teste", confira a linha na planilha e depois apague essa linha.

A planilha cria sozinha a aba **Presentes**, com as colunas: Data, Código, Presente e Quem vai dar.

---

## No dia a dia

- **Ver quem vai dar o quê:** abra a planilha.
- **Ver o que ainda está livre:** no site, use o filtro **Mostrar → Disponíveis**.
- **Liberar um item** (desistência ou teste): apague a linha dele na planilha.
- **Adicionar ou remover itens:** edite a lista `ITEMS` no `index.html`. Cada linha segue o formato:
  ```js
  ["código","Ambiente","Nome do item","Detalhe",faixa,vaquinha]
  ```
  `faixa` vai de 1 a 4 (1 = até R$ 50 · 2 = R$ 50 a 150 · 3 = R$ 150 a 400 · 4 = acima de R$ 400). Para marcar como bom para vaquinha, coloque `1` no fim; se não, deixe sem esse último valor.

---

## Ao subir arquivos no GitHub

- O arquivo da página precisa se chamar exatamente `index.html`. Se o computador baixar como `index (1).html`, renomeie antes de subir.
- Depois de arrastar os arquivos, sempre clique em **Commit changes** no fim da página. Sem isso, nada é salvo.
