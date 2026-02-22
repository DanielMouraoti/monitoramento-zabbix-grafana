## 📸 Demonstração do Ambiente

### 1. Monitoramento no Zabbix
Abaixo, a prova de que o **Zabbix Server** está comunicando corretamente com o **Zabbix Agent 2** instalado no Windows.

<img src="./Hosts Zabbix.png" alt="Status dos Hosts" width="900">

* **Visualização do Host 'Meu-Windows'**: O status **ZBX em verde** confirma a disponibilidade e a coleta ativa via rede Bridge no IP `192.168.15.14`.
* **Gestão de Incidentes**: O sistema já identifica problemas em tempo real, como serviços do Windows interrompidos.

---

### 2. Painel de Dados no Zabbix
Central administrativa do Zabbix (v7.4.7), onde os dados brutos são processados antes do envio ao Grafana.

<img src="./Dashboard Zabbix.png" alt="Dashboard do Zabbix" width="900">

* **Status Global**: Monitoramento centralizado com mapa de geolocalização e widgets de integridade do servidor.

---

### 3. Dashboard Final no Grafana (Observabilidade)
O resultado final com o layout 2x2, otimizado para uma leitura rápida da saúde da infraestrutura.

<img src="./Dashboard-Grafana.png" alt="Dashboard Final Grafana" width="900">

* **Análise de Recursos**: Monitoramento simultâneo de CPU, RAM e Tráfego de Rede via interface Wireless.
* **Alerta Crítico de Disco**: A ocupação do **Disco C:** é exibida em **red (82.3%)**, pois ultrapassou o limite de segurança de **80%** configurado para manutenção preventiva.