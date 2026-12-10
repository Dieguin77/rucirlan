# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é

Site institucional de uma página só para o Honório (consultor multimarcas de consórcios), cujo objetivo é captar leads pelo WhatsApp. Produção: https://honorioconsorcio.com.br/. Textos, comentários e commits são em português.

## Comandos

Não há `package.json`, build, lint nem testes: são arquivos estáticos servidos como estão.

- Ver localmente: sirva a pasta com um servidor estático, por exemplo `npx serve -l 4173 .`, e abra `http://localhost:4173`. Abrir o `index.html` direto também funciona, mas os recursos externos (fontes, ícones, EmailJS) precisam de internet.
- Publicação, em dois lugares:
  - **Vercel**: serve o domínio honorioconsorcio.com.br e está ligada ao repositório pelo GitHub (projeto `honorioconsorcio`). **Todo merge ou push na `main` publica no domínio automaticamente**, e cada branch enviado ao GitHub ganha um deploy de teste (Preview), que aparece como verificação «Vercel» no PR. A CLI (`vercel deploy --prod`) também publica, mas não é o único caminho: antes de um merge, confira o que vai para o ar.
  - **GitHub Pages**: continua ativo e publica uma cópia em https://dieguin77.github.io/rucirlan/ a partir da `main` (pasta `/`). Ou seja, todo push na `main` vai ao ar nessa cópia. O `canonical` do `index.html` aponta para o domínio, então o Google indexa só o endereço principal.

## Arquitetura

- `index.html`: todo o conteúdo, dividido em `<section id="...">` (`hero`, `administradoras`, `sobre`, `modalidades`, `beneficios`, `consultoria`, `como-funciona`, `depoimentos`, `videos`, `diferenciais`, `simulacao`, `faq`), mais a chamada final (`.final-cta`, sem `id`), o rodapé e o widget flutuante do WhatsApp. Carrega por CDN as fontes Inter (Google Fonts), os ícones Phosphor (unpkg) e o SDK do EmailJS (jsDelivr).
- `style.css`: tokens de design em `:root` (vermelho da marca `--red-primary: #c8102e`, tipografia, espaçamentos, efeito vidro). Responsivo com breakpoints em 900, 768 e 480px, e respeita `prefers-reduced-motion`.
- `script.js`: JS puro, sem framework nem build (a única biblioteca é o EmailJS, carregado antes dele pelo `index.html`). Cada recurso é uma função `init*()` chamada no `DOMContentLoaded`, no fim do arquivo. As funções procuram elementos por `id` ou classe e saem em silêncio se não os acharem, então renomear um `id` no HTML quebra o comportamento sem erro no console.

### Fluxo do lead (o núcleo do site)

O formulário `#lead-form` (seção `#simulacao`) valida os campos no cliente, aplica máscara de telefone e, ao enviar:
1. chama `sendLeadEmail()`, que envia uma cópia do lead pelo EmailJS sem bloquear o fluxo, para o lead não se perder se a pessoa fechar a aba;
2. monta uma mensagem formatada e abre `https://wa.me/<número>?text=...` depois de 700ms, mostrando antes a tela `#form-success`.

As funções `trackWhatsAppClick` e `trackFormSubmit` são ganchos de GA4/Meta Pixel ainda comentados; hoje só fazem `console.info`.

O widget do WhatsApp abre sozinho uma vez por sessão (`sessionStorage` `wa_widget_shown`) depois de 4s, a não ser que a seção `#simulacao` esteja visível.

## Dados duplicados: altere em todos os lugares

- **Número do WhatsApp**: está em `CONFIG.whatsappNumber` em `script.js` **e** fixo em cerca de 17 links `wa.me/...` no `index.html`, cada um com uma mensagem pré-preenchida por modalidade. Trocar o número exige mudar todos.
- **Domínio**: `og:url`, `og:image` e `canonical` no `index.html`, além de `robots.txt` e `sitemap.xml`. Ao mudar o conteúdo, atualize o `<lastmod>` do `sitemap.xml`.
- **Chaves do EmailJS** (`CONFIG.emailjs`): são chaves públicas de cliente, feitas para ficar no navegador.

## Arquivos e deploy

- A Vercel **não lê o `.gitignore`**: o que não deve ir para produção, pelo GitHub ou pela CLI, precisa estar no `.vercelignore` (hoje: `.claude`, `README.md`, `CLAUDE.md`, `pdf.ruci` e os vídeos brutos).
- O GitHub Pages **não lê o `.vercelignore`**: publica tudo o que está versionado na `main` (inclusive `README.md`, `CLAUDE.md` e `pdf.ruci/`), menos os arquivos e pastas que começam com ponto.
- `.claude/` fica fora do Git (está no `.gitignore`) porque o repositório é público: as permissões e os caminhos locais do Claude Code não devem ser versionados.
- `videos/`: os arquivos brutos (`*.MP4`, `*.MOV`) não são versionados nem publicados; o site usa só `videos/web/depoimento-N.mp4` e os pôsteres `depoimento-N-poster.jpg`. Os vídeos foram gerados com ffmpeg (H.264, largura até 1080, `-crf 27`, `-movflags +faststart`) e os pôsteres a partir do quadro em 1s.
- `img.profi/`: fotos e logos das administradoras; as fotos do site foram reduzidas para no máximo 1280px de largura.
- `logo.ruci/` e `pdf.ruci/`: material da marca. O `og-image.jpg` (1200x630) é o logo sobre fundo `#c8102e`.
