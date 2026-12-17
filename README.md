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

## Publicação

Para publicar, aponte a hospedagem (por exemplo, Netlify) para a pasta `site/`.
O DNS do domínio fica no Registro.br. Não altere os registros MX e TXT: o e-mail é do Google Workspace.
