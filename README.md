# 7 Minutos com Deus

Devocional interativo guiado: busca uma passagem bíblica, gera reflexão e orações com IA,
e conduz a pessoa por 5 etapas ao longo de 7 minutos (oração inicial, leitura, reflexão,
aplicação prática, oração final), com um visual de "amanhecer" que acompanha o progresso.

## Como rodar localmente

Não precisa de build nem instalação — é um único arquivo HTML autocontido.

1. Abra `index.html` diretamente no navegador (duplo clique), **ou**
2. Sirva com um servidor local simples:
   ```bash
   python3 -m http.server 8000
   ```
   e acesse http://localhost:8000

## Dependências externas (via internet, no navegador)

- **Bolls Bible API** (`bolls.life`) — busca o versículo do dia
- **Anthropic API** (`api.anthropic.com`) — gera reflexão e orações

Nenhuma chave de API é necessária no código-fonte para uso dentro do ambiente Claude —
mas se for hospedar fora do claude.ai, você vai precisar de um backend próprio para
proxear as chamadas à API da Anthropic com sua chave (nunca exponha a chave no frontend).

## Estrutura

```
7-minutos-com-deus/
├── index.html      # app completo (HTML + CSS + JS)
├── src/             # reservado para futura separação de código
├── assets/          # reservado para imagens/ícones futuros
└── README.md
```

## Próximos passos possíveis

- Trocar a tradução bíblica (hoje: ACF)
- Focar em um livro ou plano temático específico
- Salvar histórico dos devocionais já feitos
- Publicar (GitHub Pages, Vercel, Netlify) com backend próprio para a API da Anthropic
