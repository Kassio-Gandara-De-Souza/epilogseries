# EpiLogSeries

PWA mobile-first que calcula quanto tempo da sua vida você passou assistindo séries e animes, com resenhas, clubes e tradução automática das resenhas para o português.

> Projeto pessoal, desenvolvido por mim do início ao fim (novembro de 2026).
> Este repositório é uma **vitrine**: o código-fonte completo é privado e pode ser apresentado em entrevista.

## O problema

Apps de acompanhamento de séries contam episódios, mas não respondem uma pergunta simples: *quanto tempo eu já gastei nisso?* E quando registram, fazem isso só no nível da série, sem distinguir temporadas, episódios ou maratonas repetidas.

## O que o app faz

- Busca séries e animes na base do **TMDB** e monta a biblioteca do usuário.
- Registra o que foi assistido em três níveis: **série, temporada e episódio**, com nota e re-watch independentes em cada um.
- Calcula o **tempo de vida** gasto com base na duração real de cada episódio.
- Atualiza o status da obra sozinho: "assistindo" a partir do primeiro episódio e "concluída" ao chegar em 100%.
- Resenhas e clubes entre usuários, com **tradução automática das resenhas** para o português.
- Login social (Google e GitHub) e funcionamento como app instalável no celular (PWA).

## Arquitetura

```
Celular / navegador (PWA - Next.js)
        │
        ├── Supabase Auth ──── login Google / GitHub
        ├── Supabase Postgres ─ biblioteca, notas, resenhas (RLS por usuário)
        ├── API TMDB ───────── catálogo, temporadas, duração dos episódios
        └── API Gemini ─────── tradução das resenhas (com modelo reserva)
```

## O que eu fiz

- **Modelagem do banco** em quatro camadas (perfil, obra, temporada, episódio), com Row Level Security para cada usuário só acessar os próprios dados.
- **Regras de negócio** do cálculo de tempo e do status automático das obras.
- **Integração com o TMDB**, guardando a duração dos episódios para o cálculo não depender de novas chamadas.
- **Tradução com LLM:** integrei a API do Gemini para traduzir resenhas inteiras de uma vez, com instruções próprias, tempo limite e troca para um modelo reserva quando o principal fica sem cota.
- **PWA**: app instalável, com cache da interface e página offline.
- Usei ferramentas de IA como apoio no desenvolvimento; as decisões de produto, arquitetura e regras de negócio foram minhas.

## Tecnologias

Next.js (App Router) · TypeScript · Tailwind CSS · Supabase (Postgres, Auth, RLS) · TMDB API · Gemini API · PWA

## Contato

Kassio Gândara de Souza · [LinkedIn](https://www.linkedin.com/in/kassiogandara) · [Portfólio](https://kassio-souza.vercel.app)
