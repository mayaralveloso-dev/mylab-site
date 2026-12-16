# Site da MYLAB (mylab.marketing)

Site institucional da MYLAB Marketing. Estático, sem build: `index.html` é o site inteiro (HTML, CSS e JS num arquivo).

## Publicação
- GitHub Pages, a partir da branch **`gh-pages`** (o Pages foi ligado sozinho quando essa branch subiu, em 03/12/2026).
  A `main` é a branch padrão e guarda a mesma árvore: enviar sempre para as duas
  (`git push origin main main:gh-pages`).
- Domínio: `mylab.marketing` (arquivo `CNAME`). Registro na Hostinger, **DNS servido pela Cloudflare**
  (conta do contato@mylabmarketing.com.br, em dash.cloudflare.com › mylab.marketing › DNS › Registros;
  na Wix o domínio só aparece como apontamento antigo, lá não há registro nenhum para mexer).
  Raiz: quatro registros A para o GitHub Pages (185.199.108.153, .109.153, .110.153, .111.153);
  `www`: CNAME para `mayaralveloso-dev.github.io`. Todos em "Somente DNS" (nuvem cinza): com o proxy
  da Cloudflare ligado o GitHub não consegue emitir o certificado.
- HTTPS: o GitHub só pede o certificado quando o domínio é gravado com o DNS já certo. Se o cadeado não
  vier, trocar o `CNAME` para `www.mylab.marketing`, publicar, voltar para `mylab.marketing` e publicar
  de novo (foi o que destravou em 03/12/2026). "Enforce HTTPS" fica em Settings › Pages do repositório.
- O sistema da MYLAB mora em `app.`, `you.` e `proposta.mylab.marketing` (Lovable, repositório
  `mylab-portal-do-cliente`). **Nunca mexer nesses registros** ao cuidar do site.
- Sem o domínio, o endereço é `https://mayaralveloso-dev.github.io/mylab-site/`. Todos os caminhos do
  `index.html` são relativos, para funcionar nos dois.

## Regras da marca
- Sempre escala de cinza; rosa pink `#f6006c` só como destaque. Gradiente em momentos estratégicos.
- Fontes (decisão da Mayara em 04/12/2026): **New Black** nos títulos (sempre em maiúsculas); **Clash Display**
  nos subtítulos (Medium, a linha abaixo de cada título e o "Clareza criativa." da abertura) e nas frases de
  efeito (Bold: "Avesso a marcas mornas", frases de fecho, faixa que corre, "Criamos marcas que duram");
  **Mozilla Text** no corpo, com as letras um pouco mais juntas (`letter-spacing:-.01em` no `body`).
- "MYLAB" sempre em maiúsculas.
- Textos sem gerúndio, frases curtas, poucas exclamações, sem tom motivacional genérico.

## Como o index.html funciona
- Listas editáveis no fim do arquivo: `CONFIG` (WhatsApp), `SERVICOS`, `CASES`, `CLIENTES`, `TIME`.
- Fotos entram só pelo nome do arquivo em `assets/fotos/` (ver README). Sem o arquivo, fica o gradiente.
  No time, sem retrato aparecem as iniciais.
- `<body class="publico">` esconde os avisos internos ("falta a foto", "rascunho · revisar"). A prévia de
  trabalho (artefato do Claude) roda sem essa classe, para os avisos aparecerem.
- Serviços: roda de palavras presa na tela (`#svTrack`, `PASSO`); o fundo troca de foto e a palavra do
  centro tem 100% de opacidade. Cada serviço tem foto em pé (`NOME.jpg`) e deitada (`NOME-h.jpg`).
- Fundo: gradiente fluido em WebGL (`canvas#g`), fixo atrás do site inteiro.
- Conversa: todo elemento com `data-whats` abre o popup `#conv` (três passos; opções em `CONFIG.equipe` e
  `CONFIG.precisa`). No fim abre `wa.me` com as respostas na mensagem e, no mesmo clique, manda as respostas para o
  sistema da MYLAB (`CONFIG.registro` = `https://app.mylab.marketing/api/contato`, repositório `mylab-portal-do-cliente`,
  SQL 266), que vira pedido de orçamento "pelo Site" e avisa Mayara e Geovani no Hoje (09/12/2026). O envio é
  `text/plain` (`sendBeacon`, senão `fetch` com `keepalive`) e nunca segura o WhatsApp: se falhar, nada muda para quem
  preencheu. Desde 16/12/2026 (SQL 283) o contato vai também ao sair do primeiro passo (`completo: false`): quem deu
  nome e WhatsApp e não terminou entra no CRM com a etiqueta "Não completo", e o envio final completa o mesmo pedido.
  O campo escondido `xcampo` é isca de robô (vai como `site` no envio; o nome antigo, `site`, o preenchimento
  automático do celular podia completar). O site em si não guarda nada. O atalho "Prefiro falar direto no WhatsApp"
  saiu em 16/12/2026, a pedido da Mayara; a pergunta 3 é um checklist (`.opc.lista`).
  Sem JavaScript, o `href` leva direto ao WhatsApp.
- De onde vem cada fonte: New Black e Mozilla Text (aberta, OFL) ficam em `assets/fonts/`. A Clash Display vem do
  endereço da Fontshare (`api.fontshare.com`, no `<head>`), que é quem distribui a fonte; se ela não carregar, o
  texto cai na New Black. Variáveis no CSS: `--display`, `--clash`, `--body`, `--sub-esc` (tamanho dos subtítulos)
  e `--ef-esc` (tamanho das frases de efeito). A prévia do Claude leva a Clash embutida, porque lá só entra folha
  de estilo do Google Fonts.
- Testadas e não escolhidas em 04/12/2026: Coftein, Britanica e Heliuk (pagas; pedem licença de web) e a Owners,
  que saiu do corpo.
- Não reintroduzir fotos em arco ("formato de janela"): a Mayara pediu retângulo de cantos arredondados.
