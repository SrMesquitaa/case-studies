# Case Studies

Documentação técnica de projetos reais em produção cujo código é privado (dado de negócio/cliente). Cada arquivo descreve o problema, a arquitetura, as decisões de engenharia e o resultado — sem expor código-fonte.

## Projetos

- [vendas-form](./vendas-form.md) — plataforma de gestão de leads e vendas para o time comercial de uma revenda de planos de saúde. Migração de fonte de dados (BigQuery → Postgres) sob produção viva, redesign de UI sem downtime, onboarding de features guiado.
- [Monitor de Operações — Grafana + Prometheus](./monitor-grafana-prometheus.md) — observabilidade centralizada pra serviços e jobs de ETL: decisão de arquitetura, modelo de 3 camadas com Pushgateway, e um incidente real de corrupção silenciosa de script resolvido via backup + patch cirúrgico.
