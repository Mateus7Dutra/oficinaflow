<div align="center">

# 🔧 OficinaFlow

**Sistema de Gestão de Oficinas Mecânicas Orientado a Processos de Negócio (BPMN 2.0)**

[![Acesse Online](https://img.shields.io/badge/Deploy_Vercel-oficinaflow--five.vercel.app-0F2942?style=for-the-badge&logo=vercel&logoColor=F59E0B)](https://oficinaflow-five.vercel.app/)
[![React](https://img.shields.io/badge/React-19-0F2942?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-0F2942?style=for-the-badge&logo=typescript&logoColor=3178C6)](https://www.typescriptlang.org/)
[![PWA](https://img.shields.io/badge/PWA-Responsivo_(PC_%26_Mobile)-F59E0B?style=for-the-badge)](https://oficinaflow-five.vercel.app/)

🔗 **Aplicação em Produção:** **[https://oficinaflow-five.vercel.app/](https://oficinaflow-five.vercel.app/)**

</div>

---

## 📋 Sobre o Projeto

O **OficinaFlow** é uma aplicação web responsiva (**PWA — Progressive Web App**) desenvolvida para gerenciar o ciclo operacional completo de uma oficina mecânica segundo a notação **BPMN 2.0**, integrando **6 atores**, **13 telas dedicadas (`S01` a `S13`)**, **21 regras de negócio (`RN01` a `RN21`)** e uma **máquina de estados rigorosa** com **trilha de auditoria imutável**.

O sistema cobre ponta a ponta os macroprocessos **P1 a P6**:

```mermaid
flowchart LR
    P1["P1 · Agendamento\n(S02 / S03)"] --> P2["P2 · Recebimento e OS\n(S04 / S05)"]
    P2 --> P3["P3 · Diagnóstico e Orçamento\n(S06 / S07)"]
    P3 --> P4["P4 · Autorização\n(S08 / S09)"]
    P4 --> P5["P5 · Compra de Peças\n(S10 / S11)"]
    P5 --> P6["P6 · Execução, Qualidade e Entrega\n(S12 / S13)"]
```

---

## 👥 Perfis de Acesso e Mapa de Telas (`S01` a `S13`)

Na tela inicial (**`S01`**), é possível selecionar qualquer um dos **6 perfis** (ou alternar rapidamente pelo seletor no cabeçalho superior durante a avaliação):

| Tela | Título | Perfil Responsável | Processo BPMN |
| :--- | :--- | :--- | :--- |
| **`S01`** | Login, seleção de perfil e consentimento LGPD | Todos | Acesso |
| **`S02`** | Novo agendamento e meus agendamentos | **Cliente** *(Marina Souza — MS)* | P1 · Agendamento |
| **`S03`** | Agenda da oficina (Grade dos 4 Boxes) | **Atendente** *(Bruna Lima — BL)* | P1 · Agendamento |
| **`S04`** | Check-in, diagrama interativo de avarias e vistoria | **Atendente** *(Bruna Lima — BL)* | P2 · Recebimento e OS |
| **`S05`** | Termo de recebimento e linha do tempo da OS | **Cliente** *(Marina Souza — MS)* | P2 · Recebimento e OS |
| **`S06`** | Diagnóstico técnico da OS (Scanner OBD-II) | **Mecânico** *(Carlos Pereira — CP)* | P3 · Diagnóstico e Orçamento |
| **`S07`** | Montagem e emissão do orçamento | **Atendente** *(Bruna Lima — BL)* | P3 · Diagnóstico e Orçamento |
| **`S08`** | Aprovação, negociação ou recusa do orçamento | **Cliente** *(Marina Souza — MS)* | P4 · Autorização |
| **`S09`** | Aprovações pendentes (Descontos &gt; 10% e Compras &gt; R\$ 1.500) | **Gestor** *(Henrique Alves — HA)* | Governança / Alçadas |
| **`S10`** | Cotações, mapa comparativo e conferência de NF-e | **Compras e Estoque** *(Rafael Gomes — RG)* | P5 · Compra de Peças |
| **`S11`** | Portal do fornecedor (cotação, NF-e, despacho e troca) | **Fornecedor** *(AutoPeças Capixaba — AC)* | P5 · Compra de Peças |
| **`S12`** | Execução, serviços adicionais e controle de qualidade | **Mecânico** *(Carlos Pereira — CP)* | P6 · Execução e Qualidade |
| **`S13`** | Cobrança (PIX/Cartão), termo de entrega e encerramento | **Cliente / Atendente** | P6 · Pagamento e Entrega |

---

## ⚙️ Regras de Negócio e Máquina de Estados (`RN01`–`RN21`)

Todas as transições de estado são validadas em [`src/engine/stateMachine.ts`](src/engine/stateMachine.ts) e bloqueadas com alertas explicativos caso violem o fluxo BPMN:

- **P1 · Capacidade e Protocolo (`RN01`–`RN03`):** 4 boxes com limite de 1 veículo por box/horário; geração automática de protocolo único (`AG-YYYY-XXXX`) e agendamento de lembrete 24h antes.
- **P2 · Recebimento e Vistoria (`RN04`–`RN06`):** Nenhuma OS (`OS-YYYY-XXXX`) é aberta sem assinatura eletrônica do Termo de Recebimento; avarias exigem foto obrigatória; contestação do cliente gera laço de ajuste e reemissão.
- **P3 · Diagnóstico e Orçamento (`RN07`–`RN09`):** Orçamento liberado apenas após estimativa de horas pelo mecânico e consulta de estoque/preço/prazo das peças; diagnóstico inconclusivo encerra a OS sem reparo; validade automática de 5 dias corridos.
- **P4 · Alçadas e Autorização (`RN10`–`RN13`):** Descontos até 10% ficam na alçada do Atendente; descontos acima de 10% exigem aprovação do Gestor; aceite grava timestamp e canal; recusa ou expiração encerra a OS sem execução.
- **P5 · Compras e Estoque (`RN14`–`RN17`):** Compras acima de R\$ 1.500,00 exigem aprovação do Gestor antes da emissão ao fornecedor; entrada no estoque exige conferência contra pedido e NF-e; peças recebidas são reservadas automaticamente à OS de origem.
- **P6 · Execução, Qualidade e Entrega (`RN18`–`RN21`):** Serviços adicionais descobertos na execução ficam bloqueados até autorização do cliente; cobrança só é liberada após aprovação obrigatória no checklist de qualidade; encerramento exige pagamento validado no gateway, assinatura do termo de entrega e emissão simulada de NF-e alimentando o histórico do veículo.

---

## 🧪 Roteiro Sugerido para Avaliação (Cenário Pré-Carregado)

O sistema inicia populado com o caso de demonstração da cliente **Marina Souza** (`Honda Civic 2018 · Placa RTA-4F21 · 41.870 km`):

1. **Cliente (`S02`):** Visualize o agendamento confirmado `AG-2026-0187` (Box 2) e aceite/recuse a proposta alternativa `AG-2026-0192` (`Sex 20/11 às 14:00`).
2. **Cliente (`S08`):** Analise o orçamento `ORC-2026-0412` (`R$ 1.276,90`) da **`OS-2026-0412`**. Você pode aprovar diretamente ou negociar um desconto acima de 10% para acionar a alçada do Gestor.
3. **Gestor (`S09`):** Aprove ou mantenha o pedido de **desconto de 12%** (margem cai de `34%` para `26%`) e aprove a compra **`PC-2026-088` / `COT-2026-231`** de `R$ 2.340,00`.
4. **Fornecedor (`S11`) e Compras (`S10`):** No Portal do Fornecedor, envie o despacho/NF-e ou reenvie a peça divergente; em Compras, dê entrada no item conforme (`ABS-CIV18-DD`) para reservá-lo à OS e liberar a execução.
5. **Mecânico (`S12`):** Aponte horas/peças, teste o bloqueio de serviço adicional (`RN18`), preencha o **Controle de Qualidade obrigatório (`RN19`)** e aprove o laudo final.
6. **Atendente / Cliente (`S13`):** Valide o pagamento via **PIX** ou **Cartão** (`R$ 1.334,90` com o fluido DOT4 autorizado), colete a assinatura do Termo de Entrega e encerre a OS com emissão de NF-e e atualização do histórico do veículo.
7. **Trilha de Auditoria:** Clique em **Auditoria** (no cabeçalho ou menu lateral) a qualquer momento para inspecionar todos os eventos (`quem`, `quando`, `canal`, `regra` e `transição BPMN`) ou clique em **Reiniciar Demo** para restaurar os dados iniciais.

---

## 🛠️ Arquitetura e Estrutura de Pastas

- **Frontend:** React 19 + TypeScript + Tailwind CSS 3 + Lucide Icons
- **Build & Tooling:** Vite 8 + Oxlint
- **PWA & Deploy:** Service Worker (`public/sw.js`), Web App Manifest (`public/manifest.webmanifest`) e configuração SPA/headers (`vercel.json`)

```text
OficinaFlow/
├── public/
│   ├── icon.svg
│   ├── manifest.webmanifest
│   └── sw.js
├── src/
│   ├── components/
│   │   ├── AuditDrawer.tsx       # Gaveta da trilha de auditoria e botão Reiniciar Demo
│   │   ├── Layout.tsx            # Sidebar responsiva, header, troca rápida de perfil e rodapé
│   │   └── ToastContainer.tsx    # Feedback visual de ações e bloqueios de regras
│   ├── context/
│   │   └── OficinaContext.tsx    # Estado global BPMN e persistência em localStorage
│   ├── data/
│   │   └── seedData.ts           # Dados iniciais completos (Marina Souza / OS-2026-0412)
│   ├── engine/
│   │   └── stateMachine.ts       # Máquina de estados e validações RN01–RN21
│   ├── screens/
│   │   ├── S01Login.tsx          # Login e seleção dos 6 perfis + LGPD
│   │   ├── S02ClienteAgendamento.tsx
│   │   ├── S03AtendenteAgenda.tsx
│   │   ├── S04AtendenteCheckin.tsx
│   │   ├── S05ClienteTermo.tsx
│   │   ├── S06MecanicoDiagnostico.tsx
│   │   ├── S07AtendenteOrcamento.tsx
│   │   ├── S08ClienteOrcamento.tsx
│   │   ├── S09GestorAprovacoes.tsx
│   │   ├── S10ComprasCotacoes.tsx
│   │   ├── S11FornecedorPortal.tsx
│   │   ├── S12MecanicoExecucao.tsx
│   │   └── S13CobrancaEntrega.tsx
│   └── types/
│       └── oficina.ts            # Tipagem estrita de entidades e estados BPMN
├── index.html
├── package.json
└── vercel.json
```

---

## 💻 Como Executar Localmente

```bash
# 1. Clonar o repositório
git clone https://github.com/Mateus7Dutra/oficinaflow.git
cd oficinaflow

# 2. Instalar dependências
npm install

# 3. Iniciar servidor de desenvolvimento
npm run dev

# 4. Gerar build de produção (TypeScript + Vite)
npm run build
```
