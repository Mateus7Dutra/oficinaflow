<div align="center">

# 🔧 OficinaFlow

**Sistema Web de Gestão para Oficinas Mecânicas (PC & Celular)**

[![Acessar Sistema](https://img.shields.io/badge/Acessar_Online-oficinaflow--five.vercel.app-0F2942?style=for-the-badge&logo=vercel&logoColor=F59E0B)](https://oficinaflow-five.vercel.app/)
[![React](https://img.shields.io/badge/React-19-0F2942?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-0F2942?style=for-the-badge&logo=typescript&logoColor=3178C6)](https://www.typescriptlang.org/)
[![PWA](https://img.shields.io/badge/PWA-Responsivo-F59E0B?style=for-the-badge)](https://oficinaflow-five.vercel.app/)

🌐 **Link de Acesso:** **[https://oficinaflow-five.vercel.app/](https://oficinaflow-five.vercel.app/)**

</div>

---

## ✨ Sobre o Projeto

O **OficinaFlow** é uma aplicação web responsiva (**PWA**) desenvolvida para organizar todo o atendimento de uma oficina mecânica, do agendamento do cliente até a entrega do veículo e emissão de nota fiscal.

O sistema conta com **6 perfis de acesso**, **13 telas interativas**, validações automáticas de regras do negócio e um histórico completo de auditoria de todas as ações realizadas.

---

## 👥 Perfis e Telas do Sistema

Na tela inicial, basta escolher um perfil para testar (ou alternar rapidamente pelo menu no topo da tela):

| Perfil | O que faz no sistema | Telas |
| :--- | :--- | :--- |
| **Cliente** *(Marina Souza)* | Solicita agendamentos, assina termo de vistoria, aprova orçamentos e realiza pagamento | `S02`, `S05`, `S08`, `S13` |
| **Atendente** *(Bruna Lima)* | Gerencia a agenda dos 4 boxes, faz check-in com fotos, monta orçamentos e entrega o veículo | `S03`, `S04`, `S07`, `S13` |
| **Mecânico** *(Carlos Pereira)* | Registra diagnóstico com scanner OBD, executa serviços e aprova o controle de qualidade | `S06`, `S12` |
| **Compras e Estoque** *(Rafael Gomes)* | Reserva peças, compara cotações de fornecedores e confere notas fiscais na entrada | `S10` |
| **Gestor** *(Henrique Alves)* | Aprova ou recusa descontos acima de 10% e compras acima de R\$ 1.500,00 | `S09` |
| **Fornecedor** *(AutoPeças Capixaba)* | Envia cotações, informa despacho/NF-e e atende solicitações de troca | `S11` |

---

## 🛡️ Principais Controles do Sistema

- **Agenda organizada:** 4 boxes com controle de 1 veículo por horário e lembrete automático 24h antes.
- **Vistoria transparente:** check-in com diagrama interativo do veículo, foto obrigatória por avaria e assinatura eletrônica do cliente.
- **Orçamento e alçadas:** validade de 5 dias, garantia de 90 dias e aprovação do Gestor para descontos acima de 10% ou compras acima de R\$ 1.500,00.
- **Qualidade e entrega:** liberação para pagamento somente após checklist de qualidade aprovado, validação via PIX/Cartão e registro automático no histórico do veículo.
- **Trilha de Auditoria:** botão **Auditoria** disponível a qualquer momento para visualizar quem fez cada ação, quando e por qual canal (com opção **Reiniciar Demo**).

---

## 🧪 Roteiro Rápido para Teste

O sistema já vem carregado com um cenário pronto (**Marina Souza — Honda Civic 2018 · `RTA-4F21`**):

1. Acesse **[oficinaflow-five.vercel.app](https://oficinaflow-five.vercel.app/)** e entre como **Cliente**.
2. Em **Meus Agendamentos**, veja os protocolos `AG-2026-0187` e `AG-2026-0192` (com proposta de nova data).
3. Em **Aprovação de Orçamento**, aprove o orçamento `ORC-2026-0412` (ou peça um desconto para testar a aprovação do **Gestor**).
4. Troque para **Compras e Estoque** no topo, dê entrada na peça em estoque e reserve para a OS.
5. Troque para **Mecânico**, finalize o **Controle de Qualidade** e depois vá para **Atendente** validar o pagamento e encerrar a OS.

---

## 🛠️ Tecnologias Utilizadas

- **Interface:** React 19 + TypeScript + Tailwind CSS + Lucide Icons
- **Build e PWA:** Vite 8 + Web App Manifest + Service Worker
- **Hospedagem:** Vercel

---

## 💻 Como Rodar Localmente

```bash
git clone https://github.com/Mateus7Dutra/oficinaflow.git
cd oficinaflow
npm install
npm run dev
```
