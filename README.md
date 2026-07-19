# PaimLearningMachine Blog

Blog pessoal construído com [Hugo](https://gohugo.io/) e o tema [Hextra](https://github.com/imfing/hextra), publicado automaticamente no GitHub Pages via GitHub Actions.

## Stack

- **Gerador de site estático:** Hugo (extended)
- **Tema:** Hextra, importado como módulo Go
- **Deploy:** GitHub Actions → GitHub Pages

## Rodando localmente

Pré-requisitos: [Hugo extended](https://gohugo.io/installation/) e [Go](https://go.dev/dl/) instalados.

```bash
git clone https://github.com/joaorpaimf/PaimLearningMachine
cd PaimLearningMachine
hugo server -D
```

O site fica disponível em `http://localhost:1313`.

## Estrutura

```
.
├── content/           # páginas e posts em Markdown
├── hugo.yaml           # configuração do site
└── .github/workflows/  # workflow de build e deploy automático
```

## Deploy

Todo push na branch `main` dispara o workflow em `.github/workflows/pages.yaml`, que builda o site com Hugo e publica no GitHub Pages automaticamente.

## Licença

Ver [LICENSE](./LICENSE).
