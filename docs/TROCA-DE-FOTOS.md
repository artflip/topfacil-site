# Troca das fotos ilustrativas por fotos reais

As imagens atuais do site são ilustrativas e precisam continuar identificadas como referência até a troca.

## Imagens atuais

- `/assets/dormitorio-referencia.webp` — foto 1 da home e imagem do diálogo de ampliação.
- `/assets/quarto-referencia.webp` — foto 2 da home.
- `/assets/estrutura-completa.webp` — imagem de compartilhamento (`og:image`) e dados estruturados.

Os avisos visíveis na home são:

- "Fotos ilustrativas de referência. Serão substituídas por fotos reais das acomodações."
- "Imagem ilustrativa. Não representa a acomodação TopFácil."

Manter esses avisos enquanto qualquer imagem ilustrativa estiver publicada.

## Pasta e nomes sugeridos para as fotos reais

Criar a pasta `/assets/fotos-reais/` e salvar as fotos em WebP, com largura entre 1200 e 1600 px e tamanho preferencial abaixo de 300 KB:

- `fachada.webp`
- `quarto-padrao.webp`
- `quarto-grande-1a-1b.webp`
- `banheiro-coletivo.webp`
- `cozinha-copa.webp`
- `area-comum.webp`

Fotografar somente o que o hóspede vai encontrar de verdade: quarto montado, banheiro coletivo, cozinha/copa, fachada e áreas comuns. Não mostrar itens não confirmados (suíte, refeitório, lavanderia ou segurança 24h).

## Passos da troca

1. Montar o quarto modelo e gravar fotos em horizontal e vertical.
2. Exportar as fotos em WebP com os nomes acima.
3. Atualizar os caminhos `src` em `index.html` (fotos, diálogo e `og:image`).
4. Atualizar os textos alternativos (`alt`) para descrever as fotos reais.
5. Atualizar a legenda para "Fotos reais das acomodações TopFácil." somente depois que todas as fotos exibidas forem reais.
6. Remover a frase de imagem ilustrativa do diálogo somente depois da troca completa.
7. Atualizar também a ficha do Google e o Instagram com o mesmo material, mantendo a coerência entre os canais.
