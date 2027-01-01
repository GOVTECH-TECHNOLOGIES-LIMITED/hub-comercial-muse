# Instalação — Hub Comercial no Muse

## Pré-requisitos

- Uma conta no Muse (muse.ai ou app).
- Nenhuma ferramenta paga é exigida para começar: o fluxo funciona no orgânico e com os recursos que você já tiver conectados (e-mail, redes sociais, planilha/CRM). Conecte só o que for usar, um de cada vez, conferindo custo/plano antes. Conectores, permissões e limites variam por conta/plano; automação externa só deve ser prometida depois de conectada e testada.

## Passo a passo

### 1. Copie a skill

Coloque a pasta `hub-comercial/` (com `SKILL.md` dentro) na área de skills personalizadas do seu Muse, por exemplo:

```
~/workspace/custom-skills/hub-comercial/SKILL.md
```

Se você recebeu o pacote como arquivo `.zip`, descompacte e copie a pasta `hub-comercial/` inteira, incluindo `examples/` e `references/`.

### 2. Peça a instalação

No chat com seu Muse, diga:

> “Instale a skill Hub Comercial que está em custom-skills/hub-comercial e crie meu espaço Hub Comercial.”

O Muse deve confirmar a skill, criar o espaço/página do Hub e mostrar onde você encontra tudo depois.

### 3. Cadastre o primeiro produto pelo link

Cole o link da página do produto no Hub e clique em **Ler link e criar plano**. O Hub lê a página, cadastra nome, oferta, público, preço, prova e CTA quando estiverem disponíveis, julga a prontidão e gera o plano.

- Se a página não abrir ou faltar dado essencial, o Hub deve registrar a falha e pedir só o complemento necessário.
- Para atualizar depois, use **Atualizar pelo link**: o mesmo produto é relido e atualizado sem duplicar.
- Informe também custo de entrega, margem e orçamento máximo de teste — ou “só orgânico” — quando a página não trouxer essas informações.

### 4. Julgamento, plano e execução

Você recebe nota de prontidão, riscos, contas de equilíbrio e um plano de preparação/captação/follow-up/medição.

Ao clicar em **Executar plano**, o Hub deve responder imediatamente, registrar a tentativa, mostrar etapas/progresso e acionar o agente. O agente responde no chat com o plano, a ordem das etapas e os limites de aprovação/gasto, podendo dividir o trabalho em frentes com relatórios. Se algo falhar, o erro aparece com botão de tentar novamente.

Nada é publicado, gasto ou enviado externamente antes da sua aprovação da peça/ação exata.

### 5. Execute dentro das aprovações

- Orgânico primeiro, ou teste pago pequeno dentro do teto que você aprovou.
- Cada peça (post, e-mail, anúncio) é mostrada antes de ir ao ar.
- Leads entram no CRM por SKU, com score, segmento, status e data de follow-up.
- Pagamento pendente, renovação, follow-up vencido e fonte desatualizada geram alerta.
- Venda só conta quando recebida e conciliada.

### 6. Rotina

- **Coleta dinâmica**: programe a atualização, atualize ao abrir se a fonte estiver antiga e use o botão manual quando precisar; confira sempre a idade de cada fonte.
- **Diário**: conferir leads novos, follow-ups vencidos, gasto contra o teto.
- **Semanal**: fechar números (gasto, leads, CPL, testes, vendas conciliadas), cortar o que não gira e definir a próxima ação.

Use o [`CHECKLIST.md`](CHECKLIST.md) como roteiro.

## Segurança e privacidade

- Esta skill é só o método: não contém dados, leads, chaves ou números de nenhuma operação.
- Nunca cole senhas, tokens ou chaves de API no chat. Use os fluxos seguros de conexão do Muse.
- Ao compartilhar sua versão com outra pessoa, compartilhe a skill limpa — nunca seu Hub com leads e números.
