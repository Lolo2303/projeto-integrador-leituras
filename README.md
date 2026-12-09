# Lista de Leituras Literárias — Projeto Integrador Final

Página estática desenvolvida para o Projeto Integrador Final do curso **Fundamentos de Git e GitHub (CEFET-MG)**. O site reúne uma lista de leituras para 2027 com obras clássicas (*Gabriela, Cravo e Canela*, *O Crime do Padre Amaro* e *Os Sofrimentos do Jovem Werther*), apresentando autor, movimento literário e um resumo de cada livro.

Além do conteúdo, o repositório documenta a prática dos fluxos de trabalho com Git e GitHub: commits semânticos, branches, Pull Requests, Issues e publicação com GitHub Pages.

## Site publicado

https://lolo2303.github.io/projeto-integrador-leituras/

## Tecnologias utilizadas

- HTML5
- CSS3 (Grid e Flexbox)
- Git e GitHub
- GitHub Pages

## Pré-requisitos

- Navegador web atualizado (Chrome, Firefox, Edge etc.)
- Git instalado, caso deseje clonar o repositório localmente

## Estrutura do projeto

```
projeto-integrador-leituras/
├── index.html      # página principal com o catálogo de livros
├── css/
│   └── style.css   # estilos visuais e layout responsivo
├── README.md       # documentação do projeto
└── reflexao.md     # análise crítica do aprendizado
```

## Como executar / visualizar

**Opção 1 — Online:** acesse o link do site publicado acima.

**Opção 2 — Localmente:**

1. Clone o repositório:
   ```bash
   git clone https://github.com/Lolo2303/projeto-integrador-leituras.git
   ```
2. Entre na pasta do projeto:
   ```bash
   cd projeto-integrador-leituras
   ```
3. Abra o arquivo `index.html` no navegador.

## Fluxo de trabalho utilizado

- **Commits** no padrão Conventional Commits (`feat`, `fix`, `docs`, `style`, `chore`).
- **Branches** separadas por tipo de tarefa: `feat/lista-livros`, `style/layout-cards` e `docs/documentacao-reflexao`.
- **Pull Requests** com revisão técnica antes do merge na `main`.
- **Issues** vinculadas aos PRs e encerradas automaticamente com `Closes #N`.

## Autoria

Desenvolvido por **Lourença** ([@Lolo2303](https://github.com/Lolo2303)) — Curso Fundamentos de Git e GitHub, CEFET-MG.