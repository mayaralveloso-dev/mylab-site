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
- New Black nos títulos (sempre em maiúsculas), Owners no corpo.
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
  `CONFIG.precisa`). No fim abre `wa.me` com as respostas na mensagem. Nada é guardado nem enviado a servidor.
  Sem JavaScript, o `href` leva direto ao WhatsApp.
- Fontes em teste (04/12/2026): a Mayara avalia trocar o corpo para Mozilla Text (aberta, OFL) ou Britanica (paga,
  Monotype) e pôr os subtítulos em Coftein (paga, Burntilldead). O painel de teste só existe na prévia do Claude
  (blocos `TESTE:INICIO`/`TESTE:FIM` do código-fonte, que a montagem tira do site publicado). Fonte paga só entra
  no site com licença de web e o arquivo enviado por ela.
- Não reintroduzir fotos em arco ("formato de janela"): a Mayara pediu retângulo de cantos arredondados.
