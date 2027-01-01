# Changelog

Todas as mudanças relevantes deste pacote são registradas aqui. Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/); versionamento semântico.

## [1.1.0] — 2027-01-01

### Adicionado

- Cadastro automático de produto pelo link da página, com leitura de oferta, preço, prova e CTA.
- Botão **Atualizar pelo link** para reler a página, refazer julgamento/plano e atualizar o mesmo produto sem duplicar.
- **Executar plano** com resposta imediata ao clique, registro da tentativa, etapas em execução, barra de progresso, erro visível e botão de tentar novamente/reativar agente.
- Agente acionado pelo Hub respondendo no chat com plano, ordem das etapas, limites de aprovação/gasto e progresso até o resultado.
- Execução em várias frentes com relatórios separados: isca, prova/números, oferta/venda, captação e CRM/fechamento.
- CRM por SKU com segmentos dinâmicos, score, follow-up datado, pagamento pendente, renovações e motivo de perda.
- Coleta dinâmica programada, ao abrir quando a fonte estiver antiga e por atualização manual, sempre mostrando idade/estado da fonte.
- Alertas de follow-up vencido, pagamento pendente, orçamento, qualidade de lista e fonte parcial/desatualizada.

### Segurança e limites

- Gates explícitos: publicar, enviar externamente ou gastar exige aprovação da peça/ação exata e orçamento aprovado.
- Receita só conta recebida e conciliada.
- Automação externa não é prometida sem conector conectado, permissão válida e teste; conectores e limites variam por conta/plano.
- Pacote continua limpo: nenhum dado privado, lead, chave, número ou operação real incluído.

## [1.0.1] — 2027-01-01

### Adicionado

- README visual GovTech (azul-marinho/verde), banner SVG, badges e diagrama Mermaid clicável.
- `GUIA_CONFIGURACAO.md` — passo a passo de instalação e configuração no Muse.

### Segurança

- Revisão de limpeza: nenhum dado pessoal, chave, token ou marca de operação real no pacote.

## [1.0.0] — 2027-01-01

### Adicionado

- `hub-comercial/SKILL.md` — método completo do Hub Comercial como time de captação e vendas:
  - princípios (julgamento antes de gastar, receita só conciliada, teto aprovado, aprovação da peça exata);
  - funil de preparação em 6 passos (cadastro → julgamento → preparação → plano aprovado → teste controlado → decisão com número);
  - canais pagos, orgânicos, marketplace e e-mail, com regras de teto, margem e autenticação;
  - acompanhamento de leads com status mínimo e follow-up datado;
  - equipe por função com KPI por função;
  - configurações explícitas (cupom com validade, metas CPL/CAC/ROAS, estado real das conexões).
- `README.md` — visão geral, o que faz / o que não faz e estrutura do pacote.
- `INSTALACAO.md` — passo a passo de instalação no Muse e primeiro uso.
- `CHECKLIST.md` — preparação, lançamento, rotina diária, fechamento semanal e regras inegociáveis.
- `hub-comercial/examples/exemplo-produto-generico.md` — exemplo fictício completo, do cadastro ao fechamento.
- `hub-comercial/references/metricas-e-status.md` — definições de métricas e status de lead.
- `LICENSE` — MIT.

### Notas

- Pacote limpo: nenhum dado pessoal, lead, chave ou número de operação real. Só método e exemplo genérico.
