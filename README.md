# Sergio Priolli Advocacia · priolli.adv.br

Landing page do Dr. Sergio Priolli (Direito Imobiliário e Civil · OAB/SP 200.110).

## Estrutura

- `site/`: o site pronto para publicar (HTML único, sem build).
  - `index.html`: página completa (CSS e JS embutidos).
  - `assets/`: foto tratada, logo com fundo transparente, favicon e imagem de compartilhamento.
- `Imagens/`: arquivos originais (logo e foto).
- `comparativo-fontes.html`: teste das fontes de título (escolhida: Newsreader).

## Rodar localmente

```powershell
python -m http.server 5517 --directory site
```

Abra http://localhost:5517 (no celular, na mesma rede: http://IP-DO-PC:5517).

## Conceito visual

"A Matrícula": as seções são registros de cartório (R.1, AV.2…), e o número da matrícula é a OAB dele (200.110).
Preto e marfim do logo, com um único acento em vermelho-lacre. Títulos em Newsreader, texto em IBM Plex Sans, rótulos em IBM Plex Mono.

## Publicação (como está no ar)

1. **GitHub Pages:** todo push na `main` que altere `site/` publica sozinho em
   https://alexriberti-ai.github.io/PriolliADV/ (veja `.github/workflows/pages.yml`).
2. **Wix (priolli.adv.br):** o domínio continua no plano Wix. Em Configurações → Código personalizado há dois trechos em "Body - início", em todas as páginas:
   - **Site Priolli (landing page):** um iframe em tela cheia com o endereço do GitHub Pages. Esconde a página do Wix (`#SITE_CONTAINER{display:none}`), deixa o `body` fixo e usa `width:1px;min-width:100%` para o iPhone não alargar o iframe.
   - **Site Priolli (ajuste celular):** troca a largura fixa de 320px que o Wix usa no celular por `width=device-width, initial-scale=1, maximum-scale=1`. Sem isso, o iPhone fica com zoom e a página balança para os lados.
3. O título e a descrição que aparecem no Google e no WhatsApp ficam no Wix: Marketing → SEO → Páginas principais → HOME.

Para atualizar o site, basta enviar a alteração para o GitHub. O Wix não precisa ser mexido.
O DNS do domínio fica no Registro.br. Não altere os registros MX e TXT: o e-mail é do Google Workspace.
