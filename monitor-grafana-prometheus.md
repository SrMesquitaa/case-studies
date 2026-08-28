# Monitor de Operações - Grafana + Prometheus

> Case study técnico. Roda em servidor privado da empresa - este documento descreve a arquitetura, o aprendizado e um incidente real resolvido no processo.

## Contexto

Vários serviços próprios (APIs sempre-ligadas e scripts de cron de ETL) rodavam sem qualquer monitoramento centralizado - problemas só eram descobertos manualmente, sob demanda. Um deles ficou travado por 26h sem que ninguém soubesse, até ser checado à mão por acaso.

**Objetivo:** uma "parede de status" única mostrando saúde, última execução e erros de cada serviço.

## Decisão de arquitetura

Duas opções avaliadas:

1. **Grafana + Prometheus** (escolhida) - padrão de mercado pra esse caso, coleta de métricas e alertas já resolvidos, open source e self-hosted.
2. Dashboard custom lendo de uma tabela `heartbeats` - mais controle de UX, mas monitoramento de verdade (séries temporais, alertas) teria que ser construído do zero.

Trade-off aceito: curva de aprendizado de configuração (datasources, PromQL) em troca de não reinventar a parte difícil.

## Modelo mental (3 camadas)

1. **Exporters** - cada serviço expõe métricas num endpoint `/metrics`. `node_exporter` cobre saúde do servidor (CPU/RAM/disco); métricas de negócio (ex. "última execução com sucesso de um sync") vêm de exporters próprios.
2. **Prometheus** - faz scrape periódico dos exporters, guarda como série temporal.
3. **Grafana** - camada visual, lê do Prometheus como datasource.

**Caso especial - jobs batch:** um script de cron já terminou de rodar quando o Prometheus tentaria fazer scrape dele - não tem o que puxar. Solução: **Pushgateway**. O script empurra o resultado da própria execução pra lá, e o Prometheus faz scrape do Pushgateway como se fosse mais um serviço sempre-ligado. Isso resultou no utilitário standalone [`prometheus-pushgateway-helper`](https://github.com/SrMesquitaa/prometheus-pushgateway-helper).

## Instrumentação real e o incidente de corrupção silenciosa

Ao instrumentar o primeiro script de produção (um sync periódico entre dois bancos) com a função de push de métricas, uma edição manual em editor de texto **corrompeu silenciosamente** o arquivo - sem nenhum erro de sintaxe visível:

- Uma função inteira (que filtrava colunas inexistentes no destino) desapareceu do arquivo, junto da chamada dela.
- Uma constante de configuração foi trocada por engano por um valor que só existia no outro sistema, não no de origem.

**Como foi detectado:** só rodando o script de verdade contra os bancos reais - `py_compile`/sintaxe válida não garantiu que a lógica de negócio continuava intacta.

**Como foi corrigido:** em vez de continuar remendando o arquivo já corrompido, restaurado a partir de um backup feito antes de qualquer edição da sessão, e as mudanças pretendidas reaplicadas via **script de substituição de texto exata** rodado direto no servidor - muito mais confiável que colar em editor pra alterações cirúrgicas num arquivo de produção já validado.

**Lição aplicada aos scripts seguintes:** sempre backup antes de editar, preferir patch por substituição de texto a colar em editor, e sempre rodar o script de verdade depois - nunca confiar só em "não deu erro de sintaxe".

## Resultado

- Prometheus, node_exporter, Grafana e Pushgateway rodando via `systemd` (mesmo padrão dos outros serviços do servidor, sem camada de abstração escondendo o processo).
- Múltiplos jobs de cron instrumentados com o mesmo helper compartilhado, métricas fluindo ponta a ponta (push → Pushgateway → Prometheus → painel).
- Um modelo de painel Grafana replicável (Stat panel com value mapping de sucesso/falha + timestamp da última execução) usado em todos os jobs.
- Sobreviveu, sem intervenção manual, a um desligamento inesperado da máquina - a própria queda de memória apareceu no gráfico de monitoramento, provando o pipeline funcionando com dado real de um incidente de verdade.
