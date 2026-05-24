# Marketing Dream Team

Time completo de agentes especialistas em marketing para uso com **Claude Code**.

Cada agente é um especialista sênior em sua área, pronto para ser acionado como slash command diretamente no terminal.

---

## Agentes disponíveis

| Comando | Especialista | Área |
|---|---|---|
| `/dev-chef` | Estrategista Chefe | Plano estratégico, diagnóstico, orquestração do time |
| `/dev-branding` | Branding Sênior | Brand book, posicionamento, arquétipo, tom de voz, naming |
| `/dev-copy` | Copywriter Sênior | Anúncios, e-mails, páginas de venda, VSL, legendas |
| `/dev-social-midia` | Social Media Sênior | Estratégia de conteúdo, calendário editorial, roteiros |
| `/dev-criativo` | Diretor de Criação | Conceito de campanha, briefing criativo, moodboard |
| `/dev-trafego` | Gestor de Tráfego | Estratégia integrada de mídia paga, funil, escala |
| `/dev-banco-dados` | Dados & CRM | Segmentação, automação, fluxos, análise de base |
| `/dev-codigo` | MarTech Dev | Landing pages, GTM, CAPI, automações, integrações |
| `/dev-google` | Google Sênior | Google Ads, SEO, GA4, Search Console, Shopping |
| `/dev-meta` | Meta Ads Sênior | Facebook/Instagram Ads, pixel, CAPI, criativos |

---

## Instalação

### Opção 1 — Global (recomendado)
Os agentes ficam disponíveis em qualquer projeto do Claude Code:

```bash
# Clone o repo
git clone https://github.com/karlamanueladesign-hub/marketing-dream-team.git

# Copie os comandos para a pasta global do Claude Code
cp marketing-dream-team/commands/*.md ~/.claude/commands/
```

### Opção 2 — Por projeto
Para usar apenas em um projeto específico:

```bash
# Dentro da pasta do projeto
mkdir -p .claude/commands
cp /caminho/marketing-dream-team/commands/*.md .claude/commands/
```

---

## Como usar

```bash
# Acione qualquer agente com /nome-do-agente seguido da sua demanda

/dev-chef Preciso de um plano estratégico de 90 dias para lançar um novo produto

/dev-copy Crie 5 hooks para anúncio de skincare para mulheres 30-45 anos

/dev-meta Qual é a estrutura ideal de campanha para um e-commerce em crescimento?

/dev-branding Faça o posicionamento estratégico para uma marca de moda sustentável

/dev-social-midia Crie um calendário editorial de 30 dias para uma clínica de estética
```

---

## Filosofia do time

- Todos os agentes respondem em **português do Brasil**
- Nível sênior em todas as entregas — sem conteúdo genérico
- Cada agente conhece o trabalho dos outros e pode orientar quando acionar quem
- O **dev-chef** é o ponto de entrada para demandas complexas ou estratégicas

---

## Estrutura do repositório

```
marketing-dream-team/
└── commands/
    ├── dev-chef.md
    ├── dev-branding.md
    ├── dev-copy.md
    ├── dev-social-midia.md
    ├── dev-criativo.md
    ├── dev-trafego.md
    ├── dev-banco-dados.md
    ├── dev-codigo.md
    ├── dev-google.md
    └── dev-meta.md
```

---

Desenvolvido para uso com [Claude Code](https://claude.ai/code).
