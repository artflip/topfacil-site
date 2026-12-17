# Troca das fotos ilustrativas por fotos reais

## Status atual

A fachada já usa fotos reais no site. As fotos dos quartos ainda são ilustrativas e precisam continuar identificadas como referência até a troca.

### Fotos reais já publicadas

- `/assets/fotos-reais/fachada-frontal.webp` — foto real principal da home, no topo da galeria. Origem: `fotos-selecionadas/01-fachada-frontal-home-google.jpg`. WebP 1166×656, cerca de 68 KB.
- `/assets/fotos-reais/fachada-diagonal.webp` — foto real do topo da página `/empresas/`. Origem: `fotos-selecionadas/02-fachada-diagonal-empresas.jpg`. WebP 1166×656, cerca de 83 KB.
- `fotos-selecionadas/03-bandeira-vertical-instagram.jpg` — não vai para o site; é só para rede social. A pasta `fotos-selecionadas/` fica fora do site publicado.

As fotos de fachada atuais mostram as bandeiras com a mensagem "inauguração em breve". Elas devem ser refeitas depois da abertura do alojamento, sem essa mensagem, e substituídas na home, em `/empresas/`, na imagem de compartilhamento (`og:image`), no Google e no Instagram.

### Imagens ainda ilustrativas

- `/assets/dormitorio-referencia.webp` — foto ilustrativa da home e do diálogo de ampliação.
- `/assets/quarto-referencia.webp` — foto ilustrativa da home.
- `/assets/estrutura-completa.webp` — imagem antiga de compartilhamento, não usada nas páginas atualizadas.

Os avisos visíveis na home são:

- "Foto principal: fachada real da TopFácil Alojamentos. As fotos dos quartos são ilustrativas de referência e serão substituídas por fotos reais das acomodações."
- No diálogo de ampliação, a nota "Imagem ilustrativa. Não representa a acomodação TopFácil." aparece apenas nas fotos ilustrativas dos quartos.

Manter esses avisos enquanto qualquer foto ilustrativa de quarto ou área interna estiver publicada.

## Próximas fotos reais

Salvar em `/assets/fotos-reais/` como WebP, com largura entre 1200 e 1600 px e tamanho preferencial abaixo de 300 KB:

- `quarto-padrao.webp`
- `quarto-grande-1a-1b.webp`
- `banheiro-coletivo.webp`
- `cozinha-copa.webp`
- `area-comum.webp`

Fotografar somente o que o hóspede vai encontrar de verdade: quarto montado, banheiro coletivo, cozinha/copa e áreas comuns. Não mostrar itens não confirmados (suíte, refeitório, lavanderia ou segurança 24h).

## Passos da troca

1. Montar o quarto modelo e gravar fotos em horizontal e vertical.
2. Exportar as fotos em WebP com os nomes acima.
3. Atualizar os caminhos `src` em `index.html` (fotos dos quartos e diálogo de ampliação).
4. Atualizar os textos alternativos (`alt`) e as notas do diálogo para descrever as fotos reais.
5. Remover a frase sobre fotos ilustrativas da legenda e do diálogo somente depois que todas as fotos de quartos e áreas internas forem reais.
6. Depois da abertura, refazer as fotos de fachada sem a bandeira "inauguração em breve" e atualizar home, `/empresas/`, `og:image`, dados estruturados, Google e Instagram.
