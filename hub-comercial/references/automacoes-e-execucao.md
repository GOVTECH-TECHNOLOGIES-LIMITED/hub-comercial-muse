# Referência — automações e execução

Método genérico das automações do Hub Comercial: cadastro por link, execução de plano com feedback, trabalho em frentes, CRM por SKU, coleta dinâmica e alertas. Sem dados de nenhuma operação específica — adapte nomes, campos e canais ao seu produto.

## 1. Cadastro de produto colando o link

### Entrada

- Campo principal: URL da página do produto.
- Opcionais: modo de captação (orgânico, pago com teto, marketplace) e orçamento mensal.
- Validação imediata: link inválido mostra erro claro no formulário (“cole o link da página do produto, começando com https://”), sem cadastrar nada.

### Leitura e extração

Ao enviar o link, o hub lê a página pública e extrai, quando existirem:

| Campo | De onde vem |
|---|---|
| Nome do produto | Título/hero da página |
| Marca | Identidade exibida na página |
| Preço(s) e planos | Seção de preços/checkout exibido |
| Promessa | Headline e subtítulo |
| Público | Para quem a página fala |
| Prova | Números verificáveis, depoimentos, demonstração |
| Teste/demonstração | Oferta de entrada gratuita ou isca |
| Cupom vigente | Somente com validade visível; cupom vencido não é prometido |
| Canais sugeridos | Inferidos do formato da oferta (conteúdo, e-mail, marketplace, anúncio) |

### Regras

- **Sem duplicar**: reimportar o mesmo link (mesmo com barra final ou parâmetro de rastreio) atualiza o produto existente. O botão “Atualizar pelo link” relê a página, refaz julgamento e plano e preserva histórico, leads e vendas.
- **Falha registrada**: página que não abre, bloqueio de leitura ou campo essencial ausente vira próxima ação com o motivo — nunca campo preenchido com chute.
- **O que a página não diz** é conferido à parte antes de escalar: custo de entrega, margem, vendedor legal, gateway/conciliação, prazo e forma de entrega, cancelamento/reembolso publicado.
- **Número divergente não entra em peça**: se a página mostrar o mesmo número com valores diferentes em seções diferentes, o número fica fora de qualquer material até ser reconciliado numa fonte única.

## 2. Julgamento e geração do plano

1. **Nota de prontidão (0–100)**: dor, público, preço, prova, página, checkout, custo/margem e canal. Veredito: vale / vale com ajustes / não vale agora, com a lista do que falta.
2. **Contas**: margem por venda, vendas mínimas para pagar o orçamento de teste, meta de leads e conversão necessária.
3. **Plano gerado automaticamente** a partir do julgamento, em etapas agrupadas:
   - **Preparação**: isca/teste de entrada, prova e credibilidade, oferta e checkout conferidos, medição instrumentada.
   - **Captação**: canais orgânicos e/ou pagos dentro do teto, peças com CTA único, links rastreáveis onde são clicáveis.
   - **Follow-up**: cadência, textos aprovados, recuperação de checkout/pagamento pendente.
   - **Medição**: eventos de clique, cadastro, teste, checkout e compra; fechamento diário/semanal.
4. Cada etapa tem responsável, prazo, critério de conclusão e estado (`pendente`, `em execução`, `concluída`, `bloqueada` com motivo).

## 3. Botão “Executar plano”

### Comportamento obrigatório

| Momento | O que acontece |
|---|---|
| Clique | Resposta imediata na tela: confirmação visual, botão em estado de execução |
| Registro | Tentativa numerada, com horário e chave única por execução |
| Etapas | Etapas abertas marcadas “em execução”, ordem e barra de progresso visíveis |
| Agente | Ativado com o plano, as etapas na ordem e os limites (orçamento, aprovação, publicação, envio) |
| Chat | O agente responde no chat mostrando o plano que será executado e o que depende de aprovação |
| Andamento | Progresso e resultado gravados etapa a etapa no hub |
| Erro | Erro exibido no cartão com botão “Tentar novamente / Reativar agente” |
| Clique duplicado | Registrado como nova tentativa ou bloqueado com aviso — nunca some sem resposta |

### Regras

- Se o produto ainda não tiver julgamento/plano, o clique primeiro julga e gera o plano, depois executa.
- Executar não é publicar/gastar/enviar: etapas que cruzam limite de aprovação param e pedem o “pode” do dono com a peça/versão exata.
- Agendamento não é execução: etapa agendada só vira concluída depois de verificar que realmente aconteceu, sem duplicar.
- O estado exibido é o estado real gravado; tela bonita com dado de teste não conta como funcionando.

## 4. Trabalho em várias frentes/agentes

Para planos com mais de uma frente independente, executar em paralelo:

1. **Dividir** o plano em frentes com entregável próprio — exemplos: isca/teste de entrada; prova e reconciliação de números; oferta e caminho até o checkout; captação e conteúdo; CRM, follow-up e fechamento.
2. **Briefing fechado** por frente: objetivo, contexto confirmado, limites (não publicar, não enviar, não gastar), arquivo/relatório esperado.
3. **Relatório por frente**: o que foi feito, evidência (arquivo, leitura, verificação), bloqueios e próxima ação. Progresso sem entregável não é relatório.
4. **Consolidação**: um documento único com estado de cada frente, bloqueios que travam a venda, decisões do dono e sequência recomendada até a primeira venda conciliada.
5. **Decisão agrupada**: apresentar o pacote consolidado uma vez, com recomendação, em vez de pingar perguntas soltas por frente.

## 5. CRM por SKU

### Estrutura

- **SKU por produto/plano** (ex.: `PRODUTO-ENTRADA`, `PRODUTO-MENSAL`, `PRODUTO-ANUAL`). Pipeline pode ser único quando o plano do CRM limita a um; a separação é por SKU e filtro.
- **Estágios com critério objetivo**: prospecção (lead qualificado) → proposta (oferta enviada/checkout iniciado) → contrato (pedido aguardando pagamento) → execução (pagamento recebido e conciliado + entrega) → finalizado; perdido sempre com motivo.
- **Regra de ouro**: receita só nos estágios de pagamento conciliado. Probabilidade de estágio é previsão, nunca receita.

### Propriedades mínimas

- Contato: origem do lead, base legal, opt-out, produto/SKU de interesse, score, status do lead, próximo follow-up, consentimento por canal de mensagem.
- Negócio: SKU, canal, campanha/UTM, valor recebido, data do pagamento, status de conciliação, motivo de perda, entrega realizada em, renovação em (recorrência).
- Campos do nicho conforme a venda: prazo/urgência declarada, problema principal, tamanho/segmento da empresa.
- Padronizar valores internos (SKU, status) — texto livre com grafia diferente faz o lead sumir dos filtros.

### Segmentos dinâmicos

- **Leads quentes**: score alto, sem opt-out.
- **Follow-up de hoje**: status ativo e próximo follow-up vencido ou de hoje — conferir se o limite de data do filtro inclui o dia atual.
- **Pagamento pendente**: pedido criado sem conciliação.
- **Renovações próximas**: renovação dentro da janela definida, incluindo hoje.
- Segmento vazio antes do primeiro lead é esperado; vazio com lead existindo é filtro quebrado.

### Score e follow-up

- **Score 0–100** por sinais de urgência/intenção (prazo próximo, problema declarado, já compra da categoria, pediu teste/material, clicou na oferta). Bounce/opt-out bloqueia e zera.
- **Faixas com ação**: quente (ex.: ≥ 70) atendimento rápido no mesmo dia útil; morno (40–69) cadência; frio (< 40) só conteúdo orgânico.
- **Cadência** com textos aprovados e valor novo a cada toque (ex.: D0, D1, D3, D7), máximo de um toque ativo por dia, parar na primeira resposta e sempre em opt-out/bounce.
- **Pagamento pendente**: toque de ajuda no mesmo dia, oferecendo suporte e avisando para não pagar duas vezes.
- **Canal de mensagem/alerta** só com suporte real do produto e consentimento registrado do destinatário. Não presumir nenhum canal — se o produto não tem aquele canal, ele não aparece em peça, texto de follow-up nem promessa de alerta.

## 6. Coleta dinâmica, idade das fontes e erro honesto

- **Quando coleta**: rotina diária em horário fixo, ao abrir o hub se a última coleta passar do limite de idade definido (ex.: 6 horas) e por botão “Atualizar agora”.
- **O que coleta**: somente leitura das fontes conectadas — anúncios, e-mail, analytics, CRM, marketplace, redes sociais — cada uma com estado próprio.
- **Idade visível**: cada seção mostra fonte e horário da coleta. Dado velho é rotulado; comparação entre fontes declara período e cobertura de cada uma.
- **Erro honesto**: fonte que não abre (sessão expirada, permissão, limite de plano, erro da plataforma) mostra o motivo e marca o número como indisponível. Nunca inventar, nunca exibir dado de teste/sandbox como real, nunca chamar coleta pendente de resultado.
- **Verificação de novidade**: a tela pode verificar periodicamente se há coleta nova e atualizar sem recarregar manualmente.

## 7. Alertas

Alertar com ação, não com ruído:

- Pedido aguardando pagamento ou envio; pagamento pendente além do prazo curto definido.
- Pergunta/comentário de interessado sem resposta; reclamação aberta.
- Lead quente sem atendimento dentro do SLA; follow-up vencido.
- Orçamento perto do teto; CPL/CAC acima da meta; campanha gastando sem resultado.
- Bounce acima do limite definido (ex.: 3%): parar a onda, validar a lista, só retomar limpa.
- Produto sem canal ativo; cupom vencendo/vencido ainda prometido em peça.
- Fonte de dados desatualizada ou em erro; automação prometida sem entrega confirmada na peça exata.

## 8. Limites de aprovação, gasto, publicação/envio e receita

- **Aprovação**: peça, texto, lista e versão exatos mostrados antes de publicar ou enviar. Aprovação geral não cobre versão não vista; mudança de assunto não aprova a peça anterior.
- **Gasto**: teto total aprovado antes de qualquer mídia; otimizar dentro do teto; elevar orçamento exige nova aprovação. Sem envelope, captação é orgânica.
- **Publicação/envio**: só nos canais e contas confirmados; automação de comentário/direct só prometida onde foi testada e confirmada naquela peça; envio só para base com consentimento/base legal, descadastro visível e trava de qualidade.
- **Preço/checkout**: conferir preço, destino do botão e entrega no dia de cada publicação; não alterar preço/checkout sem aprovação.
- **Receita**: só conta recebida e conciliada no fechamento. Lead, clique, teste, checkout iniciado e pedido pendente são funil, não venda.
- **Fechamento**: diário e semanal com gasto, leads, testes, pedidos, pagamentos conciliados, reembolsos, bloqueios e próxima ação única por frente.
