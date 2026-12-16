# MYLAB · site

Site da MYLAB Marketing, publicado em **https://mylab.marketing** pelo GitHub Pages.
O site publica a partir da branch `gh-pages`; a `main` guarda a mesma versão. Cada envio para a `gh-pages` vai ao ar em um ou dois minutos.

## O que tem aqui

- `index.html`: o site inteiro (texto, estilo e script em um arquivo só).
- `assets/fonts/`: New Black (títulos) e Mozilla Text (corpo, fonte aberta). A Clash Display (subtítulos e frases de efeito) não fica aqui: o site busca na Fontshare.
- `assets/video/`: vídeo da abertura. `hero-h.mp4` (deitado, computador) e `hero-v.mp4` (em pé, celular), com a imagem de espera de cada um.
- `assets/fotos/`: fotos do site (ver a lista abaixo).
- `CNAME`: o domínio do site (entra quando o DNS aponta para o GitHub). Não apagar.
- `404.html`, `robots.txt`, `sitemap.xml`: página de erro e arquivos para o Google.

## Identidade

- Sempre escala de cinza. Rosa pink `#f6006c` só como destaque.
- Toda foto entra em preto e branco e ganha cor quando o mouse passa. Nos cases, a cor aparece quando o case entra na tela.
- As cores ficam no topo do `index.html`, em "AJUSTE AS CORES DA MARCA AQUI".

## Onde mudar cada coisa (no `index.html`)

| O que | Procure por |
| --- | --- |
| WhatsApp do botão | `CONFIGURAÇÃO` |
| Perguntas do popup "Agende uma conversa" | `CONFIGURAÇÃO` (listas `equipe` e `precisa`) |
| Serviços da roda de palavras | `const SERVICOS` |
| Velocidade da roda | `PASSO` |
| Cases | `const CASES` |
| Marcas atendidas | `const CLIENTES` |
| Time | `const TIME` |

## Agende uma conversa

Os botões "Agende uma conversa" e "Contato" abrem um popup com três perguntas: nome e WhatsApp, empresa e quantidade de pessoas, o que a pessoa precisa hoje. No fim, o WhatsApp do comercial abre com as respostas escritas na mensagem. As respostas também vão para o sistema da MYLAB: quem deixa nome e WhatsApp já entra no CRM, com a etiqueta "Não completo" até terminar as perguntas. O site em si não guarda nada.

## Fotos: é só salvar com o nome certo

O site aceita `.jpg`, `.webp`, `.gif` ou `.png` e troca sozinho. Sem o arquivo, fica o fundo em gradiente.

- `assets/fotos/rio/01.jpg` até `24.jpg`: faixas de fotos depois do manifesto (760 px de altura, qualquer proporção).
- `assets/fotos/secoes/`: `time-estudio`, `silhueta`, `territorio-01-direcao`, `territorio-02-voz`, `territorio-03-forma`, `estudio-01`, `estudio-02`, `estudio-03`.
- `assets/fotos/servicos/`: fundo de cada serviço, com duas versões: `NOME.jpg` em pé (1000×1600, celular) e `NOME-h.jpg` deitada (1920×1080, computador). Ainda sem foto: `10-site`, `11-landing-page` e `12-catalogo`.
- `assets/fotos/cases/01.jpg`, `02.jpg`...: horizontais 16:9, na ordem da lista `CASES`.
- `assets/fotos/time/01.jpg`, `02.jpg`...: retratos 4:5 com o rosto no terço de cima, na ordem da lista `TIME`. Sem a foto, aparecem as iniciais. Ainda sem foto: `01` (Mayara), `04` (Wendel) e `08` (Átila).

Tamanho: até cerca de 300 KB por foto.
