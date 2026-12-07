# MVTEECH01 | Soluções Digitais

Site de apresentação de serviços (sites, programas sob medida, jogos, aplicativos e soluções digitais) de Miguel Vinicius.

## Estrutura

```
mvteech01-site/
├── index.html        # o site inteiro (HTML, CSS e JavaScript)
├── robots.txt        # permite que o Google leia o site
├── .nojekyll         # necessário para o GitHub Pages
└── assets/
    ├── images/       # coloque aqui capturas de tela dos projetos
    └── videos/       # coloque aqui vídeos curtos (MP4)
```

## Como colocar no ar com GitHub Pages

1. Crie um repositório no GitHub (por exemplo `mvteech01`).
2. Envie todos os arquivos desta pasta, mantendo a estrutura acima.
3. No repositório, abra **Settings > Pages**.
4. Em **Source**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
5. Salve. Em poucos minutos o site abre em `https://SEU-USUARIO.github.io/mvteech01/`.

### Domínio próprio (opcional)

Registre o domínio (por exemplo no Registro.br) e, em **Settings > Pages > Custom domain**, informe o endereço. Depois siga as instruções de DNS que o GitHub mostrar.

## Atenção antes de divulgar

- A área **Adm** (link "Adm" apagado no rodapé) tem login e senha dentro do código. Ela só edita a cópia do navegador de quem entrar e não altera o site para os visitantes. Troque a senha ou remova o painel na versão pública.
- Dados de contato (WhatsApp 61 99350-8151, e-mail mvteech@gmail.com, Instagram @mvteech01) estão no `index.html`. Procure por esses valores para alterar.
- Os "modelos de demonstração" são ilustrativos. Troque por projetos reais quando tiver capturas e vídeos.
- Para a imagem de pré-visualização ao compartilhar o link (WhatsApp, Instagram), adicione uma meta `og:image` com o endereço final do site.
