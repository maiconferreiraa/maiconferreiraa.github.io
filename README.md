# Maicon Ferreira — Portfólio

**Engenheiro de Controle e Automação · Fundador da [Home Automation Technology (HAT)](https://www.homeautotech.com.br/)** — Lagoa Santa/MG

Desenvolvo automação residencial e predial, segurança eletrônica com IA e sistemas web/SaaS sob medida para pequenas empresas. Cuido do projeto inteiro: levantamento com o cliente, hardware, software, nuvem, pagamentos e suporte.

> Este repositório é uma **vitrine**: telas, fotos, arquitetura e resultados.
> O código-fonte dos sistemas é proprietário e não está publicado aqui.

🌐 **Versão em site:** https://maiconferreiraa.github.io

---

## Sumário

| Área | Projetos |
|---|---|
| 🏠 Automação e segurança | [Sentinel — portaria de condomínio](#sentinel--controle-de-portão-de-condomínio) · [Central de Segurança HAT](#central-de-segurança-hat) · [HAT Home](#hat-home--central-de-automação-com-marca-própria) · [Câmera com IA](#câmera-com-ia--detecção-de-entregas) · [Projetos de automação residencial](#projetos-de-automação-residencial-hat) |
| 💼 SaaS e sistemas de gestão | [Fala Orça](#fala-orça--proposta-comercial-por-voz) · [Sistema para barbearia](#sistema-de-agenda-e-assinaturas-para-barbearia) · [Sistema para clínica de psicologia](#sistema-para-clínica-de-psicologia) · [Ajudante Integrador](#ajudante-integrador) |
| 🤖 Robôs e automação de marketing | [Respostas automáticas no Instagram](#respostas-automáticas-no-instagram) |

**Tecnologias:** Python · JavaScript/TypeScript · React · Flutter · Node.js · Flask/aiohttp · Cloudflare (Pages, Workers, D1) · Firebase · SQLite · Docker · Home Assistant · MQTT/Zigbee/Matter · YOLO (visão computacional) · WhatsApp/Instagram/Telegram APIs · Mercado Pago/InfinitePay

---

## 🏠 Automação e segurança

### Sentinel — controle de portão de condomínio

<img src="img/sentinel/hat.jpg" width="160" align="right">

Sistema instalado em um condomínio residencial que controla a **entrada e saída de veículos** pelo WhatsApp e por um painel web, rodando num PC local na portaria.

- Moradores autorizados abrem o portão por mensagem; administradores gerenciam acessos com **validade** (ex.: visitantes por 24 h)
- Acionamento por **relés de rede** (pulso de ~1 s), com reconexão automática
- Registro de todos os eventos e painel web para a administração
- Acesso remoto para suporte, atualização empacotada e instalação automatizada (Docker)
- Módulo de **auditoria de CFTV** que gera laudos de câmeras e gravadores

```mermaid
flowchart LR
  M[Morador / Admin] -->|WhatsApp ou painel| S[Sentinel<br/>PC da portaria]
  S -->|rede local| R1[Relé entrada]
  S -->|rede local| R2[Relé saída]
  R1 --> P1[Portão]
  R2 --> P2[Portão]
  S --> L[(Registro de eventos)]
```

**Stack:** Python · Docker · relés IP · WhatsApp · painel web

---

### Central de Segurança HAT

Painel único para a HAT **monitorar várias casas de clientes** ao mesmo tempo: CFTV câmera por câmera (sinal, gravação, HDs), automação (luzes, cortinas, clima, fechaduras, alarmes) e saúde dos equipamentos.

- Agente leve instalado na casa do cliente lê gravadores **Intelbras/Hikvision** e o **Home Assistant**, e envia só o resumo para a nuvem (senhas dos equipamentos nunca saem da casa)
- Painel na nuvem com acesso da HAT (admin) e do cliente (somente os próprios projetos)
- Histórico de estabilidade de 24 h, eventos de queda/retorno e relatórios
- Simulador de gravadores para testes, incluindo modo "caos" que derruba e volta equipamentos

```mermaid
flowchart LR
  subgraph Casa do cliente
    DVR[Gravadores<br/>Intelbras/Hikvision] --> A[Agente HAT]
    HA[Home Assistant] --> A
  end
  A -->|resumo a cada 5 min| N[Nuvem HAT<br/>Cloudflare]
  N --> P[Painel HAT<br/>e do cliente]
```

**Stack:** Cloudflare Pages + D1 · Node.js · JavaScript puro (SPA)

---

### HAT Home — central de automação com marca própria

<img src="img/casa-inteligente/consumo.jpg" width="420" align="right">

Produto da HAT: uma **central de automação** num mini PC na casa do cliente, com app próprio (PWA) com a marca HAT. Vendido como pacote com mensalidade ou vitalício.

- App com cômodos, fotos, cenas e avisos; o cliente adiciona aparelhos sozinho (Wi-Fi, **Zigbee**, **Matter**) com assistente guiado
- Agente HAT: licença, backup e "sinal de vida" de cada central
- Nuvem HAT para acompanhar todas as centrais instaladas
- Painéis de **consumo de energia** por aparelho (geladeira, máquina de lavar…)

**Stack:** Python (aiohttp) · Home Assistant · Docker · MQTT/Zigbee2MQTT · Matter · PWA

<br clear="right">

---

### Câmera com IA — detecção de entregas

<img src="img/camera-ia/treino.jpg" width="380" align="right">

Monitoramento de câmera de segurança com **visão computacional**: detecta pessoa, moto, carro, itens de entrega (mochila/bolsa) e uso de **capacete**, e avisa na hora pelo Telegram.

- Leitura contínua da câmera RTSP em thread separada (o alerta nunca sai atrasado)
- Modelo **YOLO11** nano (roda em CPU fraca) + modelo próprio treinado para capacete
- Dataset rotulado e treinado por mim (imagem ao lado: lote de treino)

**Stack:** Python · YOLO11 (Ultralytics) · OpenCV · Telegram Bot API

<br clear="right">

---

### Projetos de automação residencial (HAT)

| | | |
|---|---|---|
| <img src="img/homeautotech/hero-sala.jpg"> | <img src="img/homeautotech/projeto-adega.jpg"> | <img src="img/homeautotech/projeto-cozinha.jpg"> |

Iluminação por cenas, cortinas motorizadas, sensores, alertas em tablet, adega, cozinha e salas integradas. Também desenvolvi o **site institucional** da empresa: https://www.homeautotech.com.br/ e dashboards personalizados no Home Assistant para clientes.

---

## 💼 SaaS e sistemas de gestão

### Fala Orça — proposta comercial por voz

| | |
|---|---|
| <img src="img/fala-orca/home-1280.jpg"> | <img src="img/fala-orca/criar-1280.jpg"> |
| <img src="img/fala-orca/p-1280.jpg"> | <img src="img/fala-orca/aprovado.jpg" width="220"> |

SaaS para prestadores de serviço (eletricistas, encanadores, pintores…): **o profissional fala o serviço e a IA monta a proposta**, pronta para mandar pelo WhatsApp. O cliente aprova pelo link e paga o sinal no Pix.

- Contas com equipe, catálogo, clientes, relatórios, recibo/contrato/OS
- Link curto da proposta, página pública da empresa, notificações push
- Assinaturas com **Mercado Pago**, verificação por código no WhatsApp (API oficial Meta)
- Testes automatizados de ponta a ponta e de acessibilidade

🌐 https://fala-orca.pages.dev

**Stack:** Cloudflare Pages + Functions + D1 + KV · IA de transcrição · Mercado Pago · Web Push

---

### Sistema de agenda e assinaturas para barbearia

| | | |
|---|---|---|
| <img src="img/barbearia/owner-dashboard.jpg"> | <img src="img/barbearia/owner-agenda.jpg"> | <img src="img/barbearia/owner-plans.jpg"> |
| <img src="img/barbearia/client-agendar.jpg" width="200"> | <img src="img/barbearia/client-planos.jpg" width="200"> | <img src="img/barbearia/owner-subscriptions.jpg"> |

App instalável (computador e celular) com **agenda online, planos mensais e cobrança recorrente**, sincronizado em tempo real.

- Cliente agenda horário e assina plano pelo celular
- Mensalidade por Pix ou cartão (**InfinitePay**), confirmação automática por webhook e régua de cobrança diária
- Notificações no app, push no celular e WhatsApp
- Custo de infraestrutura zero (planos gratuitos de Firebase e Cloudflare)

**Stack:** React · Vite · TypeScript · Tailwind · Firebase · Cloudflare Workers · InfinitePay

---

### Sistema para clínica de psicologia

| | |
|---|---|
| <img src="img/psicologia/agenda.jpg"> | <img src="img/psicologia/financeiro.jpg"> |

Sistema completo para consultório: agenda, pacientes, **prontuário e evolução**, documentos (contratos, declarações), anexos e financeiro com relatório para o contador e dados para nota fiscal. Lembretes automáticos e resumo diário. Versão desktop com instalador para Windows.

*(Nomes de pacientes borrados — dados de demonstração.)*

**Stack:** Python · Flask · SQLite · instalador Windows · Google Drive e Planilhas

---

### Ajudante Integrador

<img src="img/ajudante-integrador/capa.jpg" width="520">

SaaS para integradores de automação: lança os dispositivos de cada cômodo uma vez e o sistema entrega **memorial descritivo, roteiro técnico, lista de compras e orçamento em PDF** com a marca do integrador.

**Stack:** Python · Flask · Cloudflare · geração de PDF

---

## 🤖 Robôs e automação de marketing

### Respostas automáticas no Instagram

| | | |
|---|---|---|
| <img src="img/insta-respostas/03_inicio.jpg"> | <img src="img/insta-respostas/05_lista_crop.jpg"> | <img src="img/insta-respostas/07_historico.jpg"> |

Quando alguém comenta uma palavra-chave num post, o robô **responde no Direct com o link** certo, dá boas-vindas a novos seguidores e registra o histórico. Duas versões: em nuvem (mensalidade) e **instalável** para Windows/Mac/Linux, vendida na Kiwify com ativação online.

**Stack:** Node.js · API oficial do Instagram · Cloudflare D1 · SQLite

---

## Contato

- 🌐 [homeautotech.com.br](https://www.homeautotech.com.br/)
- 💼 LinkedIn: *(adicionar link)*
- 🐙 GitHub: [@maiconferreiraa](https://github.com/maiconferreiraa)
