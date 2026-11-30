# Portfólio pessoal — Lauro Pimentel

Portfólio de projetos de Lauro Pimentel, desenvolvedor full stack formado pela OneBitCode, estudante de Análise e Desenvolvimento de Sistemas na Faculdade Descomplica e de Engenharia de IA na DascIA.

## Acessos

- Site publicado: <https://lauro-pimentel.rhythmicmound8.chatgpt.site/>
- GitHub: <https://github.com/lauropimentel24-gb>
- LinkedIn: <https://www.linkedin.com/in/lauro-pimentelgb/>
- E-mail: <mailto:lauropimentel24@gmail.com>
- WhatsApp: <https://wa.me/5585992081784>

## Projetos apresentados

### TB Connect

Plataforma fundada por Lauro Pimentel para apoiar auditorias de campo do Grupo TB. Permite consultar procedimentos oficiais, aplicar checklists, registrar fotos sem conexão e sincronizar os dados quando a internet retorna.

Tecnologias utilizadas: Next.js, React, TypeScript, PostgreSQL, Playwright, Vitest e GitHub Actions.

### Kairós

Aplicativo instalável para organização pessoal, com tarefas, agenda, estudos, hábitos e metas. Funciona offline e permite exportação e backup dos dados.

### ATLAS Training Pro

Aplicativo para registrar treinos, acompanhar evolução por exercício e organizar fichas de alunos, com funcionamento offline e backup opcional no Supabase.

### Controle de Estoque CFS

Painel para controlar estoque e devolução de contêineres, com validação ISO 6346, relatórios de turno e modo TV.

## Tecnologias

- Next.js
- React
- TypeScript
- PostgreSQL
- Playwright
- Vitest
- HTML
- CSS
- JavaScript
- PWA
- Supabase
- GitHub Actions

## Estrutura dos arquivos

```text
lauro-pimentel/
├── .openai/
│   └── hosting.json
├── dist/
│   ├── index.html
│   ├── style.css
│   ├── scenes.css
│   ├── main.js
│   ├── scenes.js
│   ├── assets/
│   └── projetos/
└── README.md
```

O site pronto para publicação está dentro da pasta `dist`.

## Executar localmente

É possível abrir `dist/index.html` diretamente no navegador. Para evitar limitações no carregamento de arquivos, prefira iniciar um servidor local:

```bash
cd dist
python3 -m http.server 8080
```

Depois, acesse <http://localhost:8080>.

## Publicação

Como o projeto é estático, a pasta `dist` pode ser publicada no GitHub Pages, Netlify, Vercel, Cloudflare Pages ou em qualquer servidor que hospede HTML, CSS, JavaScript, imagens e vídeos.

## Acessibilidade e movimento

As animações respeitam a preferência `prefers-reduced-motion`. O conteúdo principal, links e controles continuam acessíveis quando o movimento é reduzido ou desativado.

## Backup

O pacote ZIP completo está disponível em:

<https://lauropimentel24-gb.github.io/lauropimentel24-gb/downloads/lauro-pimentel-portfolio.zip>
