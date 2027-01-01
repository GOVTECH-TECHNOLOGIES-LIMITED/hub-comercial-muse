# Guia de configuração no Muse — passo a passo

> Tempo estimado: 10–20 minutos. Sem ferramenta paga obrigatória. Nunca cole senha, token ou chave no chat — conexões usam os fluxos seguros do Muse.

## 1. Instale a skill

1. Baixe/clone este repositório.
2. Copie a pasta `hub-comercial/` para as skills do seu Muse, por exemplo `~/workspace/custom-skills/hub-comercial/`, mantendo `SKILL.md` na raiz dessa pasta.
3. No chat do seu Muse, peça:

```text
Instale a skill Hub Comercial e crie meu espaço Hub Comercial.
```

## 2. Crie seu espaço

Peça um espaço simples e recuperável, com estas seções:

- Visão geral e “Precisa de você agora”
- Produtos por link, julgamento de prontidão e atualização sem duplicar
- Executar plano com feedback, progresso, erro e retry
- Canais (pago com teto / orgânico)
- CRM por SKU, segmentos, leads e follow-up com data
- E-mails, campanhas, site e coleta dinâmica com idade das fontes
- Alertas, vendas conciliadas e próximas ações

## 3. Cadastre o primeiro produto pelo link

Cole o link da página do produto no Hub e clique em **Ler link e criar plano**. O Hub lê a página e cadastra oferta, público, preço, prova e CTA quando disponíveis.

Se faltar informação que a página não mostra, complemente só o necessário:

```text
Custo de entrega:
Margem alvo:
Orçamento máximo de teste ou só orgânico:
```

Depois de alterar a página, use **Atualizar pelo link** para reler e atualizar o mesmo produto sem duplicar. Se a leitura falhar, o motivo deve aparecer nas próximas ações.

## 4. Julgue antes de gastar

Peça:

```text
Julgue se vale a pena vender. Dê nota de prontidão, riscos,
quantas vendas pagam o orçamento e o que falta ajustar.
```

Vereditos possíveis: **vale**, **vale com ajustes** ou **não vale agora**. Não avance para mídia paga com checkout, prova ou margem não conferidos.

## 5. Configure canais e teto

- **Orgânico primeiro** quando não houver orçamento aprovado: conteúdo, direct, e-mail para base com consentimento e parcerias.
- **Pago só com teto explícito**: valor total, período, meta de custo por lead (CPL) e regra de pausa.
- Marketplace: só com margem depois de tarifa, frete, imposto e devolução.
- E-mail: domínio autenticado, descadastro e leitura de bounce/suprimido.

## 6. Aprove e execute o plano

Antes de publicar, gastar ou enviar em massa, o Muse deve mostrar a peça exata, canal, orçamento contra o teto, cadência e próximo passo. Aprove, ajuste ou corte.

Ao clicar em **Executar plano**, o Hub responde imediatamente, registra a tentativa, coloca etapas em execução e mostra progresso. O agente acionado responde no chat com plano, ordem, limites de aprovação/gasto e andamento. O trabalho pode ser dividido em frentes — isca, prova/números, oferta/venda, captação e CRM — cada uma com relatório. Falha não some: aparece o erro e o botão de tentar novamente/reativar agente.

## 7. Acompanhe leads e receita

Status mínimo do lead:

`captado → acesso enviado → abriu → clicou → teste ativo → checkout → cliente → perdido`

Organize o CRM por SKU e segmentos como leads quentes, follow-up de hoje/atrasados, pagamento pendente e renovações próximas. Registre score, origem, consentimento, próximo follow-up com data e motivo de perda. Receita só conta **recebida e conciliada**; lead, clique, pedido pendente e teste não são venda.

## 8. Rotina

- **Coleta dinâmica:** atualização programada, ao abrir se a fonte estiver antiga e manual pelo botão; idade/estado de cada fonte sempre visíveis.
- **Diária:** leads novos, follow-ups vencidos, pagamento pendente, orçamento/CPL, perguntas de clientes e alertas.
- **Semanal:** vendas conciliadas, CAC, ROAS, produto que não gira sai, produto que converte ganha reforço.
- **Sempre:** número sem fonte verificável é marcado como parcial, nunca inventado.

## Segurança e privacidade

- Não inclua dados pessoais, leads, chaves ou números de operações reais em issues, exemplos ou contribuições públicas.
- Segredos ficam nos fluxos seguros de conexão, nunca no chat nem no repositório.
- Cada pessoa instala sua própria cópia; compartilhar a skill não dá acesso ao Hub de ninguém.
- Conectores, permissões e limites variam por conta/plano. Não prometa automação externa sem conexão ativa e teste no sistema/peça exata.
