# Portfólio Salesforce — Carlos Roberto Junior

Site estático responsivo, sem dependências, sem servidor e sem build. HTML, CSS e JavaScript. Português, inglês e espanhol.

## Prévia local
Abra `index.html` no navegador. Ou execute `python -m http.server 8000` nesta pasta e abra `http://localhost:8000`.

## Personalizar
Edite `data.js`: nome, foto, e-mail, LinkedIn, GitHub, Trailhead, currículo, competências, projetos, experiência e certificações. Os campos de texto usam `tr('Português','English','Español')`. Deixe os links indisponíveis vazios: eles não aparecem. Para foto, salve `assets/foto.jpg` e altere `photo:'assets/foto.jpg'`. Para currículo, salve em `assets/curriculo.pdf` e configure `resume:'assets/curriculo.pdf'`. Para imagem de projeto, use `cover:'assets/meu-projeto.png'`. Configure `github` e `demo` por projeto quando disponíveis. TravelCorp e Biblioteca usam capturas em `assets/`. Os demais projetos usam a logo Salesforce de https://www.salesforce.com/content/dam/sfdc-docs/www/logos/logo-salesforce.svg. O favicon usa a logo pessoal em `assets/favicon.png`. Não publique dados internos de empresas, clientes ou credenciais.

Antes de publicar, revise os exemplos de projetos, tempo de experiência, dados pessoais e objetivos de certificação. Os certificados de prova não foram fornecidos; os objetivos estão identificados como tal. Adicione certificados reais apenas após obter as credenciais e seus links. O site não tem painel administrativo online; as alterações são feitas no código e publicadas por commit no GitHub.

## GitHub
1. Crie um repositório (ex.: `portfolio-salesforce`) em sua conta GitHub.
2. Envie os arquivos **de dentro** da pasta do projeto para a raiz do repositório, incluindo `assets` e `vercel.json`.
3. Se usar terminal, na pasta do projeto execute:

```bash
git init
git add .
git commit -m "Primeira versão do portfolio"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/portfolio-salesforce.git
git push -u origin main
```

## Vercel
1. Em https://vercel.com, acesse Add New > Project e importe o repositório.
2. Framework Preset: Other. Root Directory: raiz do repositório (a pasta que contém index.html).
3. Não configure Build Command nem Install Command. Se necessário, defina Output Directory como `.`. Clique Deploy.
4. A Vercel fornecerá o endereço público. Cada push na branch de produção gera uma nova publicação se a integração Git estiver habilitada.

## Estrutura
- `index.html`: estrutura do site.
- `style.css`: layout e visual.
- `data.js`: conteúdo e traduções.
- `app.js`: idiomas, filtros, detalhes e navegação mobile.
- `assets/`: imagens, favicon e documentos públicos opcionais.
- `vercel.json`: configuração de URLs.
