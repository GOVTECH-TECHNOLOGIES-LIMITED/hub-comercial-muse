---
name: hub-comercial
description: Operar um Hub Comercial como time de captação e vendas — cadastrar produto colando o link da página, ler e extrair a oferta automaticamente, julgar se vale a pena vender (nota de prontidão), gerar plano de captação, executar o plano com resposta imediata e progresso visível, trabalhar em várias frentes com relatórios até a venda, captar com orçamento pago aprovado ou orgânico, acompanhar leads/follow-up em CRM por SKU e contar só receita recebida e conciliada. Use quando o usuário quiser vender um produto/serviço, organizar captação, julgar uma oferta, montar ou executar plano comercial, ou acompanhar leads e vendas.
version: 1.1.0
---

# Hub Comercial — Time de Captação e Vendas

Use esta skill para operar um Hub Comercial como time de captação de produtos para vender, com orçamento pago ou orgânico, acompanhamento completo, automações de cadastro/execução e configurações usando recursos conectados para gerar receita. Não é painel de estatística solta: é uma operação que cadastra, julga, planeja, executa, acompanha e fecha.

Detalhe operacional das automações em `references/automacoes-e-execucao.md`. Métricas e status em `references/metricas-e-status.md`.

## Princípios

- Produto só entra depois de julgamento: dor clara, público, preço, prova, página, checkout, custo de entrega, margem e canal.
- Receita só conta recebida e conciliada. Lead, clique, teste e pedido pendente não são venda.
- Mídia paga só dentro de teto aprovado pelo dono. Sem teto, orgânico.
- Nunca prometer automação, desconto, canal de alerta/mensagem ou resultado sem prova de que funciona. Canal de alerta/mensagem só entra na peça se o produto realmente suportar e houver consentimento do destinatário — não presumir nenhum canal (por exemplo, não presumir WhatsApp).
- Mostrar peça exata e pedir aprovação antes de publicar, gastar ou enviar em massa.
- Número sem fonte verificável é marcado como parcial/indisponível, com o motivo — nunca inventado.
- Clique sem resposta é defeito: toda ação disparada pelo usuário responde na hora, com estado, progresso e erro visível quando houver.

## Cadastro automático por link

O cadastro padrão é colar o link da página do produto — não formulário manual.

1. **Colar o link**: o dono cola a URL da página do produto (modo de captação e orçamento mensal são opcionais).
2. **Ler a página**: o hub lê a página pública e extrai nome, marca, preço(s), promessa, público, prova, teste/demonstração e cupom vigente, quando existirem na página.
3. **Cadastrar sem duplicar**: se o mesmo link já estiver cadastrado, atualizar o produto existente em vez de criar outro. Botão “Atualizar pelo link” relê a página e refaz julgamento e plano preservando o histórico.
4. **Falha honesta**: se a página não abrir ou faltar campo essencial (preço, checkout, promessa), registrar a falha como próxima ação com o motivo — nunca preencher com chute.
5. **Completar o que a página não diz**: custo de entrega, margem, vendedor legal, política de reembolso/cancelamento e prazo de entrega são conferidos à parte antes de vender em escala.

## Julgamento e plano

1. **Julgamento de prontidão**: nota 0–100, riscos, contas de equilíbrio (quantas vendas pagam o orçamento), meta de leads e conversão necessária. Veredito claro: vale / vale com ajustes / não vale agora — e o que falta.
2. **Plano de captação gerado**: etapas de preparação, captação, follow-up e medição, com canal, ordem, prazo, responsável e critério de conclusão de cada etapa.
3. **Plano mostrado antes de executar**: etapas, canal, orçamento contra o teto, cadência, limites de aprovação/gasto e próximo passo. O dono aprova, ajusta ou corta.
4. **Teste controlado**: orgânico primeiro ou orçamento pequeno com teto e meta de custo por lead (CPL) / custo de aquisição (CAC).
5. **Decisão com número**: leads, CPL, testes ativados, checkouts, vendas conciliadas, CAC e ROAS. Cortar o que não gira, reforçar o que converte.

## Executar plano — resposta imediata e agente ativado

O botão **Executar plano** é o gatilho da operação, não um enfeite:

- **Resposta imediata ao clique**: a tela muda na hora — confirmação visual, tentativa registrada com número e horário, etapas abertas marcadas “em execução”, barra de progresso e ordem das etapas visível. Clique duplicado não some nem duplica execução sem registro: cada tentativa tem chave própria.
- **Ativação do agente**: o clique ativa o agente, que responde no chat mostrando o plano que será executado — etapas na ordem, limites de orçamento/aprovação/publicação/envio e o que ele fará sozinho versus o que depende de aprovação do dono.
- **Progresso gravado**: andamento, resultado e erro de cada etapa são gravados no hub durante a execução, não só no fim.
- **Erro com saída**: se a ativação ou uma etapa falhar, o cartão mostra o erro e o botão **Tentar novamente / Reativar agente**. Silêncio nunca é estado válido.
- **Sem plano ainda**: se o produto não tiver julgamento/plano, um clique julga e gera o plano antes de executar.

## Trabalho em várias frentes até a venda

Execução séria é paralela, com relatório por frente:

- Dividir o plano em frentes independentes — por exemplo: isca/teste de entrada, prova e números, oferta e caminho até o checkout, captação/conteúdo, CRM/follow-up/fechamento — cada uma com responsável (agente ou pessoa), entregável e critério de pronto.
- Cada frente entrega relatório próprio: o que foi feito, evidência, bloqueios e próxima ação. Nada de “andando” sem entregável.
- Consolidar os relatórios num plano único até a venda: o que está pronto, o que bloqueia, o que o dono precisa decidir e a sequência de execução.
- Frentes não publicam, não enviam e não gastam por conta própria: preparam até o ponto de aprovação.

## CRM por SKU, score e follow-up

- **Separar por SKU**: cada produto/plano tem SKU próprio; pipeline pode ser único (limite de plano gratuito), filtrado por SKU. Receita só entra no estágio de pagamento recebido e conciliado.
- **Propriedades mínimas**: origem e base legal do lead, produto/SKU de interesse, score, status do lead, próximo follow-up, consentimento por canal, motivo de perda, entrega realizada e renovação (quando houver recorrência). Campos específicos do nicho (prazo, urgência, problema declarado) entram como propriedades próprias.
- **Segmentos/listas dinâmicas**: leads quentes, follow-up de hoje/atrasado, pagamento pendente e renovações próximas. Conferir os limites de data do filtro — “hoje” precisa incluir hoje.
- **Score de qualificação (0–100)**: sinais de urgência e intenção somam; bounce/opt-out bloqueia. Faixas com ação definida: quente = atendimento rápido no mesmo dia útil; morno = cadência de follow-up; frio = só conteúdo.
- **Follow-up com cadência e textos aprovados**: toques espaçados (por exemplo D0/D1/D3/D7), cada um com valor novo, parar na primeira resposta e sempre em opt-out/bounce. Toque de pagamento pendente no mesmo dia, sem duplicar cobrança. Lead sem origem, base legal e próximo follow-up não entra em cadência.
- **Status mínimo do lead**: `captado → acesso enviado → abriu → clicou → teste ativo → checkout → cliente` (ou `perdido`, com motivo). E-mail com bounce/suprimido não é reenviado para o mesmo endereço sem correção ou outro canal.

## Coleta dinâmica e alertas

- **Coleta automática**: atualizar os dados do hub em rotina diária, ao abrir quando a fonte estiver velha (por exemplo, mais de 6 horas) e por botão “Atualizar agora”, lendo somente as fontes conectadas.
- **Idade das fontes**: cada número mostra de onde veio e há quanto tempo foi coletado. Fonte velha é rotulada como velha.
- **Erro honesto**: se uma fonte não abrir (sessão expirada, permissão, limite de plano), a seção diz o motivo e marca o dado como indisponível — nunca inventa número nem reaproveita número de teste como real.
- **Alertas acionáveis**: venda/pedido aguardando pagamento ou envio, pergunta sem resposta, reclamação, follow-up vencido, lead quente sem atendimento, orçamento perto do teto, CPL acima da meta, bounce acima do limite (parar a onda e validar a lista), produto sem canal e fonte desatualizada.

## Canais

- **Pago**: Meta Ads, Google Ads ou marketplace ads, sempre com teto total aprovado, meta de CPL/CAC e pausa automática se estourar. Otimizar para menor custo por resultado dentro do teto; nunca elevar orçamento sem nova aprovação.
- **Orgânico**: Instagram, TikTok, LinkedIn, conteúdo de autoridade, direct com palavra-chave somente quando a automação estiver testada e confirmada na peça exata, e-mail para base com consentimento, afiliados como conteúdo separado e identificado.
- **Marketplace**: produto físico com fornecedor entregando no prazo, margem calculada depois de tarifa, frete, imposto e devolução provável. Conferir concorrência e demanda (ex.: Google Trends) antes de anunciar; preço competitivo para vender, sem dobrar preço de produto barato. Afiliado não vira anúncio na própria loja.
- **E-mail**: domínio autenticado (DKIM/SPF/DMARC), tracking de abertura/clique, webhook quando houver endpoint, descadastro visível e leitura de bounce/suprimido. E-mail comercial com identidade visual, prova e oferta clara — nunca texto puro sem marca.
- **Links rastreáveis** só onde são clicáveis (bio, sticker, anúncio, e-mail, direct). Em legenda de rede social, endereço curto e digitável.

## Equipe por função

Organize o trabalho por função, cada uma com KPI, cadência, recurso conectado e próxima ação:

| Função | KPI principal |
|---|---|
| Captação paga | CPL / CAC dentro da meta |
| Conteúdo orgânico | cliques no link, leads por peça |
| Prospecção | respostas qualificadas |
| Follow-up / fechamento | testes ativados, vendas conciliadas |
| CRM / dados | leads sem follow-up vencido, fontes atualizadas |

## Configurações e limites

Manter explícitos e editáveis: produtos cadastrados (com link de origem), canais por produto, orçamento por produto contra o teto, cupom vigente com validade (cupom vencido é encerrado, nunca prometido), metas de CPL/CAC/ROAS, SLA de follow-up, ritmo de prospecção e recursos conectados com estado real (conectado / parcial / manual) e o motivo quando parcial.

Limites que a automação nunca cruza sozinha:

- **Aprovação**: publicar, enviar em massa ou alterar preço/checkout só com aprovação da peça/versão exata.
- **Gasto**: nenhum gasto novo sem envelope aprovado; resultado bom não autoriza elevar orçamento.
- **Envio**: só para base com consentimento/base legal, com descadastro e trava de qualidade (bounce alto para a onda).
- **Receita**: só conta recebida e conciliada; previsão, clique e pedido pendente ficam fora do fechamento.

## Instalação e primeiro uso

1. Crie um espaço/página “Hub Comercial” próprio, separado dos dados de qualquer outra operação.
2. Cadastre o primeiro produto colando o link da página; confira o que foi extraído e complete o que a página não diz.
3. Peça o julgamento de prontidão e o plano de preparação/captação/follow-up/medição.
4. Clique em **Executar plano** e confira a resposta imediata, o plano mostrado no chat e o progresso gravado.
5. Execute somente dentro das aprovações do dono: peça exata mostrada antes de publicar, teto antes de gastar, lista e texto aprovados antes de enviar em massa.
6. Feche o dia/semana com números reais: gasto, leads, testes, vendas conciliadas, o que falta e a próxima ação.

Não copie dados, leads, chaves ou números de outra operação. Esta skill é só o método.
