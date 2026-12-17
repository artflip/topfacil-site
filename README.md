# TopFácil Alojamentos — versão definitiva

Site institucional e de consulta da TopFácil Alojamentos em Luís Eduardo Magalhães (BA).

## Estrutura

- `/` — página inicial para o público geral (hóspedes, estudantes e trabalhadores). Galeria, acomodações, períodos, localização, consulta de estadia e cards para as duas propostas.
- `/mensal/` — página de hospedagem mensal para profissionais, estudantes e quem precisa de um quarto por mês.
- `/empresas/` — página para empresas e equipes, com solução, capacidade, transparência, perguntas frequentes e contato para proposta.
- `/guia/` — guia prático com artigos marcados com `guide: true` no front matter dos posts.
- `/blog/` — blog em Jekyll (textos em `_posts`, layouts em `_layouts` e `_includes`).
- `llms.txt` — resumo do negócio e das páginas para assistentes de IA.
- `assets/` — CSS, JavaScript, imagens e bibliotecas locais (Bootstrap e Lucide em `assets/lib`).
- `_versoes/` — arquivo das versões anteriores. Começa com `_` para não ser publicado pelo Jekyll.
- `docs/` — notas de desenvolvimento, SEO e troca de fotos.

Arquivos principais da home: `index.html`, `assets/booking-home.css`, `assets/booking-home.js`.
Arquivos principais das páginas internas: `empresas/index.html`, `mensal/index.html`, `assets/pages.css`.
Arquivos principais do guia/blog: `guia/index.html`, `_posts/`, `_layouts/blog.html`, `_layouts/post.html`, `assets/blog-v4.css`.

## Prévia local

Página inicial, `/empresas/` e `/mensal/` são HTML estático e funcionam com qualquer servidor local:

```bash
python3 -m http.server 8000
```

Depois abra `http://127.0.0.1:8000/`.

O guia, o blog e o sitemap dependem do Jekyll. Para renderizá-los:

```bash
bundle install
bundle exec jekyll serve
```

## Publicação

O site é publicado pelo GitHub Pages a partir da branch `main` na raiz do repositório, no domínio `topfacilalojamentos.com.br` (arquivo `CNAME`). O Jekyll é executado automaticamente pelo GitHub Pages.

## Observações de conteúdo

- As fotos da home são ilustrativas e estão identificadas como referência; não representam as acomodações reais.
- Tipos de quarto, banheiros e itens incluídos devem ser confirmados pela equipe antes de qualquer alteração de texto.
- Preços e disponibilidade são informados apenas no atendimento, por WhatsApp ou e-mail.
