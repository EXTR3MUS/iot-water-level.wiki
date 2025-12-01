## 🧪 Plano de Testes Funcionais e Não Funcionais

---

### 1. Testes do Sistema Embarcado (ESP32)

Estes testes garantem a correta **medição, armazenamento e transmissão bruta de dados** pelo dispositivo. O ESP32 deve apenas enviar o nível, sem se preocupar com a lógica de *Status*/Alerta.

| ID | Requisito (RF) | Componente/Foco | Descrição do Teste | Resultado Esperado |
|:---|:---|:---|:---|:---|
| **TF-01** | RF-01, RF-02 | ESP32 / Rede | **Verificar Interface e Frequência:** Monitorar o tráfego de rede para confirmar que o dispositivo possui uma interface de rede e envia dados ao Broker MQTT a cada $5$ minutos. | Uma mensagem deve ser publicada no tópico `iot/water-level` a cada **$5$ minutos**. |
| **TF-02** | RF-03 | ESP32 / Buffer | **Testar Armazenamento em Falha de Rede:** Desconectar o Wi-Fi e simular leituras por $1$ hora. Verificar o arquivo local (buffer). | O arquivo local (buffer) deve conter **$12$ medições** (1 por 5 min) após $1$ hora de leituras. |
| **TF-03** | RF-04, RF-03 | ESP32 / Reenvio | **Testar Tentativas e Envio de Buffer:** Desconectar a rede, tentar um envio (o primeiro falhará), e observar os logs. Reconectar a rede. | Deve tentar o reenvio **$5$ vezes** com **$30$ segundos** de intervalo. Após a reconexão, deve enviar todos os dados armazenados e esvaziar o buffer em caso de sucesso. |
| **TF-04** | RF-08 | ESP32 / Sensor | **Verificar Leitura do Sensor:** Simular diferentes níveis no reservatório (pote) e verificar a leitura bruta do nível no log do ESP32. | As leituras do sensor ultrassônico **HC-SR04** devem ser precisas e mudar de acordo com o nível da água. |

---

### 2. Testes dos Microserviços de Backend (Persistência e API)

| ID | Requisito (RF) | Componente/Foco | Descrição do Teste | Resultado Esperado |
|:---|:---|:---|:---|:---|
| **TF-05** | RF-10 | **Backend 1** (MQTT Client) | **Testar Persistência:** Enviar um *payload* de medição diretamente para o tópico MQTT e inspecionar o banco de dados **SQLite**. | O **Backend 1** deve consumir a mensagem, e a medição, juntamente com o *timestamp*, deve ser persistida no banco de dados **SQLite**. |
| **TF-06** | RF-10 | **Backend 2** (FastAPI) | **Testar REST API Disponibilidade:** Fazer uma chamada `GET` ao *endpoint* da API REST (ex: `/api/levels`). | O **Backend 2** deve retornar os dados mais recentes do **SQLite** (via ORM) em formato JSON, prontos para consumo pelo Frontend. |
| **TF-07** | RF-09 (Implied) | **Backend 2** (FastAPI) | **Verificar Limite de Medições na API:** Garantir que a API retorne apenas as últimas $100$ medições, conforme a especificação do Frontend (substitui a regra da última hora do RF-09, considerando o requisito de $100$ medições). | O *response* da API deve conter, no máximo, **$100$** registros de medições. |

---

### 3. Testes do Frontend (Vue.js)

| ID | Requisito (RF) | Componente/Foco | Descrição do Teste | Resultado Esperado |
|:---|:---|:---|:---|:---|
| **TF-08** | RF-09 | Frontend / Gráfico | **Verificar Plotagem da Série Temporal:** Preencher o banco de dados com dados suficientes e acessar o **Dashboard (Vue.js)**. | O Frontend deve puxar os dados via API REST e exibir um **gráfico de linhas** mostrando a série temporal (horário x nível de água em porcentagem) das **últimas 100 medições**. |
| **TF-09** | RF-05 | Frontend / Lógica | **Simular Nível "Normal" (40%):** Inserir um registro com $40\%$ no banco de dados e verificar como o Frontend o apresenta. | O Frontend deve exibir o nível de $40\%$ com o *Status* **"Normal"** (pois $35\% \le 40\% \le 80\%$ ). |
| **TF-10** | RF-06 | Frontend / Lógica | **Simular Alarme "Alerta" (25%):** Inserir um registro com $25\%$ no banco de dados. | O Frontend deve exibir o nível de $25\%$ com o *Status* de **"Alerta"** (pois $20\% \le 25\% < 35\%$ ). |
| **TF-11** | RF-07 | Frontend / Lógica | **Simular Alarme "Crítico" (10%):** Inserir um registro com $10\%$ no banco de dados. | O Frontend deve exibir o nível de $10\%$ com o *Status* **"Nível crítico: risco de falta de água"** (pois $10\% < 20\%$ ). |

---

### 4. Testes Não Funcionais (RNFs) e Restrições

| ID | Requisito (RNF/Restrição) | Componente/Foco | Descrição do Teste | Resultado Esperado |
|:---|:---|:---|:---|:---|
| **TF-12** | RNF-01 | Sistema Embarcado | **Teste de Temperatura Ambiente:** Colocar o sistema embarcado em câmaras com temperaturas extremas (de $-10^{\circ}C$ a $50^{\circ}C$) e verificar a operação. | O sistema deve funcionar perfeitamente na faixa de **$-10^{\circ}C$ a $50^{\circ}C$**. |
| **TF-13** | Restrição | Custo | **Verificar Custo de Produção:** Calcular o custo final por unidade dos componentes (ESP32, HC-SR04, etc.). | O custo total de produção por unidade deve ser menor ou igual a **R\$ 150,00**. |
| **TF-14** | Critério de Aceitação | Sistema Completo | **Teste de Longa Duração (Aceitação):** Operar o sistema completo por **$1$ hora**, monitorando todas as transações. | O sistema deve transmitir e registrar dados continuamente no Backend por **$1$ hora** sem falhas irrecuperáveis. |