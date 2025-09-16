# Ferramentas de Monitoramento e Suporte no Azure (AZ-900)

## 1) Introdução
Para manter workloads **estáveis, seguras e eficientes**, o Azure oferece ferramentas de **monitoramento e orientação**.  
Na **AZ-900**, você precisa saber **o que é**, **para que serve** e **quando usar** cada uma:

- **Azure Advisor (Assistente do Azure)**
- **Azure Service Health (Integridade do Serviço)**
- **Azure Resource Health (Integridade do Recurso)**
- **Azure Monitor** (inclui **Log Analytics**, **Alertas** e **Application Insights**)

---

## 2) Azure Advisor (Assistente do Azure)
**Finalidade:** oferecer **recomendações personalizadas** com base no uso real dos seus recursos para melhorar:
- **Confiabilidade (Reliability):** alta disponibilidade e resiliência.
- **Segurança (Security):** melhores práticas e endurecimento.
- **Performance (Performance):** eficiência e capacidade.
- **Custos (Cost):** redução de gastos e eliminação de ociosidade.
- **Excelência Operacional (Operational Excellence):** governança e operações consistentes.

**Como ajuda na prática**
- Sugerir desligar/resize de VMs subutilizadas.
- Recomendar **backup**, **MFA**, **Network Security Group**, **Upgrade de SKU**, etc.
- Mostrar o **Advisor Score**, um índice agregado de saúde/otimização do ambiente.

**Quando usar:** revisões periódicas de ambiente, pós-implantação e iniciativas de redução de custos.

---

## 3) Azure Service Health (Integridade do Serviço)
**Finalidade:** informar **eventos que afetam os serviços do Azure** nas regiões onde você opera.

**Componentes**
- **Service Issues:** incidentes em andamento (interrupções/degradações).
- **Planned Maintenance:** manutenções programadas com possível impacto.
- **Health Advisories:** comunicados e recomendações importantes.

**Recursos úteis**
- **Alertas personalizados** (e-mail/SMS/webhook) quando um evento impactar sua assinatura/região.
- **Histórico** de eventos para auditoria e análise.

**Quando usar:** entender impacto **global/regional** do Azure sobre seus serviços.

---

## 4) Azure Resource Health (Integridade do Recurso)
**Finalidade:** mostrar a **saúde de um recurso específico** (sua VM, seu banco, seu App).

**Estados**
- **Available** (disponível)  
- **Unavailable** (indisponível)  
- **Degraded** (degradado)  
- **Unknown** (desconhecido)

**Por que é importante?**  
Ajuda a **diferenciar** se o problema é:
- **Do Azure** (falha do serviço/região) **ou**
- **Do cliente** (configuração, rede, aplicação).

**Quando usar:** troubleshooting **pontual** de um recurso.

---

## 5) Azure Monitor (plataforma de métricas e logs)
**Finalidade:** coletar, armazenar, analisar e reagir a **métricas** e **logs** de recursos Azure, on-premises (via agentes) e outras nuvens.

### 5.1 Log Analytics
- **O que é:** repositório e engine de consulta de **logs** do Azure Monitor.
- **Consultas:** via **KQL (Kusto Query Language)** para investigar falhas, acessos, latência, etc.
- **Fontes:** VMs, PaaS (App Service, SQL), recursos de rede, diagnósticos de plataforma.

**Exemplo de uso:** investigar picos de erros HTTP 5xx em um App Service correlacionando com uso de CPU.

### 5.2 Alertas do Azure Monitor
- **O que são:** **regras** que disparam notificações/ações quando uma condição é atendida.
- **Tipos:** por **métrica** (ex.: CPU > 80%), por **log** (consulta KQL), por **atividade** (eventos de Resource Manager), **Health**, **Application Insights**, etc.
- **Ações:** e-mail, SMS, webhook, **Logic Apps**, ITSM, entre outros.

**Exemplo de uso:** enviar alerta quando a latência média de API > 300 ms por 5 minutos.

### 5.3 Application Insights
- **O que é:** monitoramento **APM** para aplicações (back-end e front-end).
- **Mede:** dependências (SQL/HTTP), **tempo de resposta**, **taxa de erro**, **rastreamentos** (traces), **distribuição de transações** (distributed tracing) e **mapa de aplicações**.
- **Suporte:** .NET, Java, Node.js, Python e outros; coleta no cliente (JS) e no servidor.

**Exemplo de uso:** identificar o endpoint mais lento, ver a query SQL causadora e a pilha de chamadas.

---

## 6) Comparativos rápidos

### 6.1 Service Health × Resource Health
| Ferramenta         | Escopo                         | Pergunta que responde                      |
|--------------------|--------------------------------|--------------------------------------------|
| **Service Health** | **Serviços do Azure** (regional/global) | “Há incidente/manutenção no Azure que me afeta?” |
| **Resource Health**| **Seu recurso específico**     | “Minha VM/app está saudável agora? Por quê?” |

### 6.2 Advisor × Monitor
| Ferramenta        | Foco                       | Resultado típico                          |
|-------------------|----------------------------|-------------------------------------------|
| **Advisor**       | **Recomendações**          | Lista de melhorias (custos, segurança, etc.) |
| **Monitor**       | **Telemetria/Observabilidade** | Métricas, logs, alertas, dashboards         |

---

## 7) Dicas finais para a AZ-900
- **Advisor:** recomenda **melhorias** (custo, segurança, performance, confiabilidade, operacional).  
- **Service Health:** status **regional/global** do Azure (incidentes e manutenções).  
- **Resource Health:** saúde **individual** do seu recurso.  
- **Azure Monitor:** **métricas & logs** + **Alertas** + **Application Insights**; **Log Analytics** com **KQL** para investigações.

