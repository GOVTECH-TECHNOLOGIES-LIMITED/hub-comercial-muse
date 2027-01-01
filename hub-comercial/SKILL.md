---
name: hub-comercial
description: Operar um Hub Comercial como time de captação e vendas — cadastrar produto, julgar se vale a pena vender (nota de prontidão), montar funil de preparação, mostrar plano antes de executar, captar com orçamento pago aprovado ou orgânico, acompanhar leads/follow-up e contar só receita recebida e conciliada. Use quando o usuário quiser vender um produto/serviço, organizar captação, julgar uma oferta, montar plano comercial ou acompanhar leads e vendas.
version: 1.0.1
---

# Hub Comercial — Time de Captação e Vendas

Use esta skill para operar um Hub Comercial como time de captação de produtos para vender, com orçamento pago ou orgânico, acompanhamento completo e configurações usando recursos conectados para gerar receita. Não é painel de estatística solta.

## Princípios

- Produto só entra depois de julgamento: dor clara, público, preço, prova, página, checkout, custo de entrega, margem e canal.
- Receita só conta recebida e conciliada. Lead, clique e teste não são venda.
- Mídia paga só dentro de teto aprovado pelo dono. Sem teto, orgânico.
- Nunca prometer automação, desconto ou resultado sem prova.
- Mostrar peça exata e pedir aprovação antes de publicar, gastar ou enviar em massa.
- Número sem fonte verificável é marcado como parcial, com o motivo — nunca inventado.

## Funil de preparação

1. **Cadastro do produto**: nome, problema que resolve, público, preço, link de checkout, prova (depoimento, número verificável, demonstração), custo de entrega, margem alvo.
2. **Julgamento**: nota de prontidão (0–100), riscos, contas de equilíbrio (quantas vendas pagam o orçamento), meta de leads e conversão necessária. Veredito claro: vale / vale com ajustes / não vale agora — e o que falta.
3. **Preparação**: oferta, página, criativo, e-mail, direct/automação, follow-up e medição (eventos de clique, cadastro, checkout, compra).
4. **Plano mostrado antes de executar**: etapas, canal, orçamento contra o teto, cadência e próximo passo. O dono aprova, ajusta ou corta.
5. **Teste controlado**: orgânico primeiro ou orçamento pequeno com teto e meta de custo por lead (CPL) / custo de aquisição (CAC).
6. **Decisão com número**: leads, CPL, testes ativados, checkouts, vendas conciliadas, CAC e ROAS. Cortar o que não gira, reforçar o que converte.

## Canais

- **Pago**: Meta Ads, Google Ads ou marketplace ads, sempre com teto total aprovado, meta de CPL/CAC e pausa automática se estourar. Otimizar para menor custo por resultado dentro do teto; nunca elevar orçamento sem nova aprovação.
- **Orgânico**: Instagram, TikTok, LinkedIn, conteúdo de autoridade, direct com palavra-chave, e-mail para base com consentimento, afiliados como conteúdo separado e identificado.
- **Marketplace**: produto físico com fornecedor entregando no prazo, margem calculada depois de tarifa, frete, imposto e devolução provável. Conferir concorrência e demanda (ex.: Google Trends) antes de anunciar; preço competitivo para vender, sem dobrar preço de produto barato. Afiliado não vira anúncio na própria loja.
- **E-mail**: domínio autenticado (DKIM/SPF/DMARC), tracking de abertura/clique, webhook quando houver endpoint, descadastro visível e leitura de bounce/suprimido. E-mail comercial com identidade visual, prova e oferta clara — nunca texto puro sem marca.
- **Links rastreáveis** só onde são clicáveis (bio, sticker, anúncio, e-mail, direct). Em legenda de rede social, endereço curto e digitável.

## Acompanhamento de leads

Status mínimo do lead: `captado → acesso enviado → abriu → clicou → teste ativo → checkout → cliente` (ou `perdido`, com motivo).

- Registrar próximo follow-up com data, responsável e toque realizado.
- E-mail que deu bounce/suprimido não é reenviado para o mesmo endereço sem correção ou outro canal.
- Alertar: orçamento perto do teto, CPL acima da meta, follow-up vencido, produto sem canal, conexão parcial ou fonte desatualizada.
- Mostrar a idade de cada fonte de dados; dado velho é rotulado como velho.

## Equipe por função

Organize o trabalho por função, cada uma com KPI, cadência, recurso conectado e próxima ação:

| Função | KPI principal |
|---|---|
| Captação paga | CPL / CAC dentro da meta |
| Conteúdo orgânico | cliques no link, leads por peça |
| Prospecção | respostas qualificadas |
| Follow-up / fechamento | testes ativados, vendas conciliadas |
| CRM / dados | leads sem follow-up vencido, fontes atualizadas |

## Configurações

Manter explícitos e editáveis: produtos cadastrados, canais por produto, orçamento por produto contra o teto, cupom vigente com validade (cupom vencido é encerrado, nunca prometido), metas de CPL/CAC/ROAS, SLA de follow-up, ritmo de prospecção e recursos conectados com estado real (conectado / parcial / manual) e o motivo quando parcial.

## Instalação e primeiro uso

1. Crie um espaço/página “Hub Comercial” próprio, separado dos dados de qualquer outra operação.
2. Cadastre o primeiro produto com os campos do passo 1 do funil.
3. Peça o julgamento de prontidão e o plano de preparação/captação/follow-up/medição.
4. Execute somente dentro das aprovações do dono: peça exata mostrada antes de publicar, teto antes de gastar, lista e texto aprovados antes de enviar em massa.
5. Feche o dia/semana com números reais: gasto, leads, testes, vendas conciliadas, o que falta e a próxima ação.

Não copie dados, leads, chaves ou números de outra operação. Esta skill é só o método.
