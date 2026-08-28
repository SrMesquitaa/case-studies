# vendas-form — plataforma de gestão de leads e vendas

> Case study técnico. Código-fonte é privado (dado de negócio e de clientes de uma revenda de planos de saúde) — este documento descreve a arquitetura, os problemas resolvidos e as decisões de engenharia.

## Contexto

Sistema web usado diariamente pelo time comercial (vendedores, supervisores e admin) de uma revenda de planos de saúde para: registrar vendas, gerenciar carteira de leads, atualizar status de propostas e acompanhar métricas de conversão. Em produção, atendendo o time comercial completo.

## Stack

- **Frontend/Backend:** Next.js (Pages Router), React
- **Auth:** Clerk (papéis: vendedor / supervisor / admin, controle de acesso por linha de dados)
- **Banco:** Postgres (Supabase) como fonte primária; BigQuery como espelho analítico best-effort
- **Deploy:** Vercel, domínio próprio

## Problema de arquitetura: migração de fonte de dados sob produção viva

O sistema nasceu com o BigQuery como fonte primária de dados transacionais. Isso funcionou até o BigQuery começar a sofrer falhas recorrentes de faturamento/quota — e como era a fonte primária, qualquer falha do BQ derrubava rotas de escrita em produção (registrar venda, atualizar status).

**Decisão:** inverter a relação. Postgres (Supabase) virou a fonte primária de leitura/escrita — mais adequado pra dado transacional (escrita imediata e consistente) do que um data warehouse pensado pra analytics. O BigQuery foi rebaixado a espelho *best-effort*: toda escrita tenta replicar pra lá, mas se falhar, o erro só é logado — nunca bloqueia a operação real do vendedor.

Isso foi feito em produção, incrementalmente, rota por rota (registro de venda → log de eventos → atualização de status → busca de proposta → exclusão de venda), sem downtime. Em duas rotas a migração ficou incompleta por um tempo (esquecidas apontando só pro BigQuery), o que gerou bugs sutis: buscas/exclusões de vendas recentes "não encontravam" registros que existiam de verdade — porque consultavam a fonte errada, já congelada. Corrigido rota a rota, com confirmação direta via CLI do BigQuery antes de cada fix (provar que o dado realmente não estava lá, não só assumir).

**Lição de arquitetura:** trocar a fonte primária de um sistema vivo é seguro quando dá pra fazer incremental (rota por rota) e com um fallback silencioso (nunca bloqueante) — mas exige rastrear *todas* as rotas que tocam o dado, não só as óbvias, porque é fácil esquecer uma consulta de leitura que ninguém lembrava que existia.

## Redesign de UI sem quebrar produção

Reforma visual completa (SPA de abas → rotas reais do Next.js, novos componentes de detalhe/progresso de lead, paleta de marca aplicada com disciplina) feita inteira numa branch separada e só integrada via Pull Request depois de validada — 18 commits, sem conflitos no merge. Bugs que só apareceram pós-merge em produção (cor de status não propagada, texto sem quebra de linha no mobile) foram corrigidos em ciclos rápidos e isolados.

## Onboarding de features sem depender de comunicação externa

Para avisar o time sobre as mudanças do redesign sem depender de um comunicado por fora do sistema (WhatsApp, e-mail), foi construído um tour guiado dentro da própria tela mais usada do app: popup obrigatório na entrada, dicas sequenciais amarradas a ações reais do usuário (uma dica só "passa" quando o usuário de fato clica no elemento indicado, não com um botão de pular), e expiração automática por data — pra ninguém ver um aviso de novidade requentada meses depois.

## Decisões de produto discutidas mas não implementadas às cegas

Uma feature de redistribuição automática de leads parados (baseada em dados reais de atividade: 76% dos leads em atendimento sem update há 15+ dias) chegou a ter todo o desenho de tela e regra de negócio elaborados — mas ficou deliberadamente parada até aprovação de gestão, evitando implementar uma mudança de processo que afeta a rotina de dezenas de vendedores sem validação de quem responde pelo time.

## Resultado

Sistema em produção contínua, usado pelo time comercial inteiro, com histórico de decisões arquiteturais documentado passo a passo — cada migração, cada bug e cada fix rastreados com o motivo por trás, não só o "o quê".
