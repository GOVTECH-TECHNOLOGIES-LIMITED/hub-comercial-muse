<p align="center">
  <img src="assets/banner.svg" alt="Hub Comercial — GovTech" width="100%">
</p>

<p align="center">
  <img alt="Versão" src="https://img.shields.io/badge/vers%C3%A3o-1.1.0-092E5C?style=for-the-badge">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-0F7A4D?style=for-the-badge">
  <img alt="Muse Skill" src="https://img.shields.io/badge/Muse%20Code-skill-2DD4BF?style=for-the-badge&labelColor=04182E">
  <img alt="Sem dados pessoais" src="https://img.shields.io/badge/dados%20pessoais-nenhum-7CF2A4?style=for-the-badge&labelColor=063B2E">
</p>

# Hub Comercial — Skill para Muse

Um método prático para transformar um assistente de IA em um **time de captação e vendas**: você cola o link de um produto, o Hub lê a página, cadastra, julga se vale a pena vender e monta o plano. Ao clicar em **Executar plano**, o agente responde no chat com etapas, ordem e limites, trabalha em várias frentes com relatórios e acompanha leads, follow-up e receita conciliada — com orçamento pago aprovado ou só no orgânico.

> Não é um painel de estatísticas. É um fluxo de decisão: **julgar → preparar → testar controlado → medir → decidir com número.**

<p align="center">
  <a href="#-como-funciona"><strong>Como funciona</strong></a> ·
  <a href="#-instala%C3%A7%C3%A3o-r%C3%A1pida"><strong>Instalação</strong></a> ·
  <a href="GUIA_CONFIGURACAO.md"><strong>Guia de configuração</strong></a> ·
  <a href="#-contribua-e-d%C3%AA-uma-estrela"><strong>Contribua</strong></a>
</p>

---

## ▶️ Vídeo: instalação e configuração em 57 segundos

<p align="center">
  <a href="assets/hub-comercial-demo.mp4">
    <img src="assets/hub-comercial-demo-poster.jpg" alt="Assista ao vídeo demonstrativo do Hub Comercial — instalação e configuração no Muse" width="100%">
  </a>
</p>

<p align="center">
  <strong><a href="assets/hub-comercial-demo.mp4">▶ Clique para assistir ao vídeo demonstrativo (MP4, narrado em pt-BR)</a></strong>
</p>

> ⭐ **Clique e dê uma estrela no repositório.** Com **100 estrelas**, lançamos mais ferramentas GovTech para Muse. Sem dados, sem chaves: só método aberto.

## 🧭 Como funciona

```mermaid
flowchart LR
    A["🔗 Colar link do produto<br/>cadastro automático"] --> B{"⚖️ Vale a pena vender?"}
    B -->|"Não vale agora"| C["🔧 Ajustar oferta, prova,<br/>checkout ou margem"]
    C --> B
    B -->|"Vale / vale com ajustes"| D["🛠️ Preparar funil<br/>oferta • criativo • e-mail • follow-up"]
    D --> E["👀 Plano mostrado<br/>ao dono"]
    E -->|"Aprovado"| F["🚀 Executar plano<br/>feedback • progresso • retry"]
    E -->|"Ajustar / cortar"| D
    F --> G["📈 Medir<br/>leads • CPL • checkout • venda conciliada"]
    G --> H{"💰 Decidir com número"}
    H -->|"Converte"| I["🔁 Reforçar canal"]
    H -->|"Não gira"| J["✂️ Cortar ou trocar produto"]
    I --> F
    J --> A

    click A "GUIA_CONFIGURACAO.md" "Guia de configuração"
    click D "CHECKLIST.md" "Checklist"
    click G "hub-comercial/references/metricas-e-status.md" "Métricas e status"

    classDef navy fill:#092E5C,color:#fff,stroke:#2DD4BF,stroke-width:2px;
    classDef green fill:#063B2E,color:#fff,stroke:#7CF2A4,stroke-width:2px;
    classDef decision fill:#04182E,color:#7CF2A4,stroke:#7CF2A4,stroke-width:2px;
    class A,D,E,F,G,I navy;
    class C,J green;
    class B,H decision;
```

> No GitHub, o diagrama acima é renderizado e os nós principais são clicáveis para o guia, checklist e métricas.

## ✨ O que esta skill faz

| Capacidade | Resultado |
|---|---|
| 🔗 **Cadastra pelo link** | Lê a página, extrai oferta/preço/prova/CTA e atualiza sem duplicar |
| ⚖️ **Julga o produto** | Nota de prontidão, riscos e contas de equilíbrio antes de gastar |
| ▶️ **Executa com feedback** | Clique responde na hora; progresso, erro e tentar novamente ficam visíveis |
| 🤖 **Várias frentes** | Agentes separados para isca, prova, oferta, captação e CRM, com relatórios |
| 🗂️ **CRM por SKU** | Segmentos, score, follow-up datado, pagamento pendente e renovação |
| 🔄 **Coleta dinâmica** | Atualização programada/ao abrir/manual, com idade e estado de cada fonte |
| 🛠️ **Monta o funil** | Oferta, página, criativo, e-mail, direct/automação, follow-up e medição |
| 🎯 **Opera canais** | Pago dentro de teto aprovado; sem teto, só orgânico |
| 👥 **Acompanha leads** | Captado → acesso → teste → checkout → cliente, com follow-up datado |
| 💰 **Conta receita real** | Só recebida e conciliada; lead/clique/teste não são venda |
| 🚨 **Alerta** | Orçamento, CPL alto, follow-up vencido, produto sem canal, fonte parcial |

## 🚫 O que ela não faz

- Não gasta mídia, não publica e não envia em massa sem aprovação da peça exata.
- Não promete automação externa sem conector conectado, permissão válida e teste na peça/sistema exato. Conectores, limites e permissões variam por conta e plano.
- Não promete desconto ou resultado sem prova.
- Não inventa número onde a fonte está parcial.
- Não traz dados de ninguém: é só o método. Seus produtos, leads e números ficam na sua operação.

## 🚀 Instalação rápida

1. Copie a pasta `hub-comercial/` para as skills do seu Muse (ex.: `~/workspace/custom-skills/hub-comercial/`), mantendo `SKILL.md` na raiz.
2. Peça ao seu Muse:

   ```text
   Instale a skill Hub Comercial e crie meu espaço Hub Comercial.
   ```

3. Cole o link da página do produto. O Hub lê, cadastra, julga e gera o plano; use **Atualizar pelo link** para reler sem duplicar.
4. Clique em **Executar plano** e confira no chat etapas, ordem, limites de aprovação/gasto e progresso. Aprove antes de qualquer gasto, publicação ou envio externo.

📘 Passo a passo completo: [`GUIA_CONFIGURACAO.md`](GUIA_CONFIGURACAO.md) · [`INSTALACAO.md`](INSTALACAO.md) · Exemplo: [`exemplo-produto-generico.md`](hub-comercial/examples/exemplo-produto-generico.md)

## 🗂️ Estrutura do pacote

```text
hub-comercial/
├── README.md
├── GUIA_CONFIGURACAO.md
├── INSTALACAO.md
├── CHECKLIST.md
├── CHANGELOG.md
├── LICENSE
├── assets/
│   ├── banner.svg
│   ├── hub-comercial-demo.mp4
│   └── hub-comercial-demo-poster.jpg
└── hub-comercial/
    ├── SKILL.md
    ├── examples/
    │   └── exemplo-produto-generico.md
    └── references/
        ├── automacoes-e-execucao.md
        └── metricas-e-status.md
```

## 🛡️ Princípios

1. Produto só entra depois de julgamento.
2. Receita só conta recebida e conciliada.
3. Mídia paga só dentro de teto aprovado. Sem teto, orgânico.
4. Mostrar a peça exata e pedir aprovação antes de publicar, gastar ou enviar em massa.
5. Número sem fonte é marcado como parcial — nunca inventado.
6. Segredos nunca no chat nem no repositório; só fluxos seguros de conexão.
7. Automação só é prometida depois de conectada e testada; falha aparece com motivo e retry, nunca some em silêncio.
8. Alertas destacam follow-up vencido, pagamento pendente, fonte desatualizada, orçamento e risco de qualidade da lista.

## ⭐ Contribua e dê uma estrela

**Clique e dê uma estrela no repositório.** Com **100 estrelas**, lançamos mais ferramentas GovTech para Muse.

Se este método ajudou sua operação, compartilhe com quem vende com IA. Sugestões via issues/pull requests são bem-vindas — sem dados pessoais, leads, chaves ou números de operações reais, só método e exemplos genéricos.

## 📄 Licença

MIT — veja [`LICENSE`](LICENSE). Use, copie, adapte e redistribua mantendo o aviso de copyright. Sem garantia de resultado comercial: a skill organiza o processo; venda depende de produto, oferta e execução.

<p align="center"><strong>GovTech • Hub Comercial • método aberto para vender com decisão e número</strong></p>
