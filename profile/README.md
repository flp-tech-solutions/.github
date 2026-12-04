<div align="center">

<a href="https://yoppi.com.br"><img src="banner.svg" alt="Yoppi · FLP Tech Solutions: software que trabalha pelo seu negócio" width="100%"></a>

<br>

[![Site](https://img.shields.io/badge/yoppi.com.br-site-6366f1?style=for-the-badge)](https://yoppi.com.br)
[![Produtos no ar](https://img.shields.io/badge/produtos_no_ar-6-34d399?style=for-the-badge)](#-produtos)
[![Open source](https://img.shields.io/badge/open_source-yoppi--scanner-0ea5e9?style=for-the-badge&logo=github)](https://github.com/flp-tech-solutions/yoppi-scanner)
[![WhatsApp](https://img.shields.io/badge/fale_com_a_gente-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5492233453201)

</div>

## 👋 Olá, somos a Yoppi

A **FLP Tech Solutions** é a empresa por trás da **[Yoppi](https://yoppi.com.br)**, fundada e liderada por
**Felipe Marcos** ([@flpmarcos](https://github.com/flpmarcos)). Criamos produtos SaaS e software sob medida
para empresas brasileiras: do atendimento com IA ao faturamento de convênios, sempre com dados reais, segurança desde
o primeiro commit e deploy contínuo.

<div align="center">
  <img src="ecosystem.svg" alt="Ecossistema Yoppi: Flow, Gestão, Academy, Health, Insights e Scanner, todos no ar" width="100%">
</div>

## 🚀 Produtos

> Clique em cada produto para ver o que ele faz.

<details>
<summary><b>💬 Yoppi Flow</b> · atendimento por WhatsApp, chat, e-mail e telefone, com IA · <a href="https://flow.yoppi.com.br">flow.yoppi.com.br</a></summary>

- Todos os canais numa tela só, com filas e distribuição automática
- IA que resolve sozinha com base no conhecimento da empresa e aprende com a equipe
- Painéis de fila, tempo de resposta e satisfação em tempo real
- É também a central de suporte dos outros produtos Yoppi

</details>

<details>
<summary><b>📊 Yoppi Gestão</b> · clientes, pipeline, horas e recebíveis · <a href="https://gestao.yoppi.com.br">gestao.yoppi.com.br</a></summary>

- CRM com pipeline de vendas em kanban
- Timesheet integrado ao faturamento
- Controle de recebíveis e cobranças, agenda sincronizada

</details>

<details>
<summary><b>🎓 Yoppi Academy</b> · sua escola online com a sua marca · <a href="https://academy.yoppi.com.br">academy.yoppi.com.br</a></summary>

- Cursos, trilhas e comunidades com a identidade visual da sua escola
- Lembrete diário de estudo pelo WhatsApp
- Vídeos, jornadas de estudo e pesquisa de satisfação (NPS)

</details>

<details>
<summary><b>🩺 Yoppi Health</b> · glosa, TISS e o plano de saúde · <a href="https://health.yoppi.com.br">health.yoppi.com.br</a></summary>

- Para clínicas e hospitais: recurso de glosa com o motivo oficial e os prazos da ANS
- Validador de XML TISS (3.03 a 4.03) e tabela TUSS grátis
- Para empresas e RH: auditoria da fatura do plano e do reajuste

</details>

<details>
<summary><b>📈 Yoppi Insights</b> · pergunte aos dados da sua empresa em português · <a href="https://insights.yoppi.com.br">insights.yoppi.com.br</a></summary>

- "Qual foi a receita líquida por mês?" vira consulta, gráfico e resposta em segundos
- SQL visível para conferir e painéis que se atualizam sem IA
- Agente para Windows, Linux, Raspberry Pi, Mac e Docker: o banco do cliente não fica exposto na internet

</details>

<details>
<summary><b>🌍 Yoppi Scanner</b> · o planeta ao vivo e a segurança do seu site · <a href="https://scanner.yoppi.com.br">scanner.yoppi.com.br</a> · <b>open source</b></summary>

- Globo 3D com terremotos, voos, satélites, quedas de internet e ciberataques, cada dado com a fonte
- 21 verificações passivas com nota de A a F, incluindo a troca de chaves **pós-quântica**
- Linha de comando para integração contínua e servidor MCP para assistentes de IA

</details>

## 🔗 Como tudo se conecta

```mermaid
flowchart TB
    Scanner["🌍 Scanner"] -- "assistente com IA" --> Flow["💬 Flow"]
    Flow -- "suporte e alertas" --> Academy["🎓 Academy"]
    Flow -- "WhatsApp: lembretes de estudo" --> Academy
    Flow <-- "API configurável (CRM)" --> Gestao["📊 Gestão"]
    Flow -- "suporte" --> Health["🩺 Health"]
    Health -- "dados de glosa a cada 6 h" --> Insights["📈 Insights"]
    Insights -- "perguntas em português" --> Health
```

Cada produto vive sozinho, com seu próprio banco e deploy. Eles se falam só por APIs com chave, nunca por acoplamento.

## 🌟 Open source

<table>
<tr>
<td width="55%">
<a href="https://github.com/flp-tech-solutions/yoppi-scanner"><img src="https://raw.githubusercontent.com/flp-tech-solutions/yoppi-scanner/main/docs/images/demo.gif" alt="Yoppi Scanner em ação"></a>
</td>
<td>

### [yoppi-scanner](https://github.com/flp-tech-solutions/yoppi-scanner)

O planeta ao vivo num globo 3D e a segurança do seu site em 21 verificações passivas, inclusive se o servidor já
usa criptografia **pós-quântica** (X25519MLKEM768).

`MIT` · `Node 24` · `CLI` · `MCP` · `sem chave de API`

**[⭐ Dê uma estrela](https://github.com/flp-tech-solutions/yoppi-scanner)** · [Usar online](https://scanner.yoppi.com.br)

</td>
</tr>
</table>

Também aberto: **[yoppi-finflow](https://github.com/flp-tech-solutions/yoppi-finflow)**, um ERP financeiro em .NET 10 +
PostgreSQL para estudar de verdade: contas a pagar e receber, aprovação por alçada, conciliação, contabilidade por
partida dobrada, CNAB, chat em tempo real e IA.

## 🛠️ Sob medida

Além dos produtos, a Yoppi desenvolve e cuida de sistemas para outras empresas:

| | |
|---|---|
| 💻 **Desenvolvimento sob medida**, do MVP ao sistema complexo | 🔧 **Manutenção evolutiva** sem parar o negócio |
| 🚢 **DevOps e deploy contínuo** | 🛡️ **Segurança de aplicações** |
| 📡 **Monitoramento 24/7** com alertas | ⚙️ **Automação de processos** e **integrações entre sistemas** |

## 🧰 Stack

<p>
<img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET">
<img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular">
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare">
<img src="https://img.shields.io/badge/IA-Groq_·_OpenAI_·_Gemini-6366f1?style=flat-square" alt="IA">
</p>

<details>
<summary>🇺🇸 <b>English</b></summary>

**FLP Tech Solutions** is the company behind **[Yoppi](https://yoppi.com.br)**, founded and led by **Felipe Marcos**
([@flpmarcos](https://github.com/flpmarcos)). We build SaaS products and custom software for Brazilian businesses:
AI customer service (Flow), CRM and finance (Gestão), branded online schools (Academy), health-insurance billing and
claim denials (Health), conversational BI (Insights) and a live world globe with website security scanning (Scanner,
[open source](https://github.com/flp-tech-solutions/yoppi-scanner)).

</details>

<div align="center">
<br>
<sub>Feito no Brasil 🇧🇷 por <a href="https://github.com/flpmarcos">Felipe Marcos</a> e pela <a href="https://yoppi.com.br">Yoppi</a></sub>
</div>
