\# 🚀 Monitoramento de Infraestrutura Windows: Zabbix + Grafana



\## 📋 Descrição do Projeto

Este repositório contém a implementação de um sistema de monitoramento em tempo real para ativos Windows. O objetivo é demonstrar competências em \*\*Observabilidade\*\* e \*\*Manutenção Preventiva\*\*, garantindo a saúde do hardware e rede.



\## 🛠️ Tecnologias e Infraestrutura

\* \*\*Zabbix Server 7.0\*\*: Servidor de coleta rodando em \*\*VM Ubuntu\*\*.

\* \*\*Zabbix Agent 2\*\*: Instalado em Windows para monitoramento de performance local.

\* \*\*Grafana\*\*: Painel de visualização avançada com integração via Data Source Zabbix.

\* \*\*Virtualização\*\*: Oracle VM VirtualBox configurado em rede Bridge em São Paulo, SP.



\## 📊 Painéis e Alertas Configuráveis

O dashboard foi estruturado para monitorar quatro pilares essenciais:

1\.  \*\*CPU\*\*: Uso de processamento em tempo real.

2\.  \*\*Memória RAM\*\*: Monitoramento de carga (Atualmente em ~80%).

3\.  \*\*Rede\*\*: Tráfego de Download/Upload da interface Wireless.

4\.  \*\*Disco C:\*\*: Gestão de capacidade com \*\*Alertas Visuais (Thresholds)\*\* configurados para mudar para \*\*Vermelho\*\* acima de 80% de ocupação.



\## 📸 Demonstração do Ambiente



\### 1. Monitoramento no Zabbix

Abaixo, a prova de que o \*\*Zabbix Server\*\* está comunicando corretamente com o \*\*Zabbix Agent 2\*\* instalado no Windows.



!\[Status dos Hosts](./Hosts%20Zabbix.png)



\* \*\*Visualização do Host 'Meu-Windows'\*\*: O status \*\*ZBX em verde\*\* confirma a disponibilidade e a coleta ativa via rede Bridge no IP `192.168.15.14`.

\* \*\*Gestão de Incidentes\*\*: O sistema já identifica e categoriza problemas em tempo real, como serviços do Windows interrompidos.



---



\### 2. Painel de Dados no Zabbix

Aqui vemos a central administrativa do Zabbix (v7.4.7), onde os dados brutos são processados e os gatilhos (triggers) são gerenciados antes do envio ao Grafana.



!\[Dashboard do Zabbix](./Dashboard%20Zabbix.png)



\* \*\*Status Global\*\*: Monitoramento centralizado com mapa de geolocalização e widgets de integridade do servidor.

\* \*\*Métricas de Performance\*\*: Gráficos de utilização de CPU e Memória RAM do servidor Zabbix monitorados nativamente.



---



\### 3. Dashboard Final no Grafana (Observabilidade)

O resultado final com o layout 2x2, otimizado para uma leitura rápida da saúde da infraestrutura.



!\[Dashboard Final Grafana](./Dashboard-Grafana.png)



\* \*\*Análise de Recursos\*\*: Monitoramento simultâneo de CPU, RAM e Tráfego de Rede (Download/Upload) via interface Wireless.

\* \*\*Alerta Crítico de Disco\*\*: A ocupação do \*\*Disco C:\*\* é exibida em \*\*vermelho (82.3%)\*\*, pois ultrapassou o limite de segurança (Threshold) de \*\*80%\*\* configurado para manutenção preventiva.

\## 📂 Como importar

O ficheiro `.json` incluído neste repositório pode ser importado diretamente no Grafana para replicar este dashboard.

