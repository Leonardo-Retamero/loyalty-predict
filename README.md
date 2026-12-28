# Loyalty Predict

Projeto de Ciência de Dados desenvolvido com o objetivo de analisar o comportamento dos usuários do sistema de pontos e plataforma de cursos do Téo Me Why, identificando padrões de consumo, níveis de engajamento e possíveis mudanças no relacionamento com a plataforma.

A partir da extração, tratamento e análise dos dados, o projeto busca compreender o ciclo de vida dos usuários, identificar diferentes perfis de comportamento e desenvolver modelos de Machine Learning capazes de prever variações no engajamento e a fidelidade do usuário com a plataforma.

O projeto aborda conceitos e técnicas de análise de dados, engenharia de atributos (Feature Engineering), estatística e aprendizado de máquina, explorando como os dados podem auxiliar na identificação de oportunidades de retenção e fidelização de usuários.

### [Fonte de Dados: Sistema de Pontos](https://www.kaggle.com/datasets/teocalvo/teomewhy-loyalty-system)
### [Fonte de Dados: Plataforma de Cursos](https://www.kaggle.com/datasets/teocalvo/teomewhy-education-platform)

---

### Ciclo de Vida dos Usuários

A classificação do ciclo de vida tem como objetivo identificar o nível de atividade e o comportamento dos usuários com base na recência de suas transações.

Para isso, são consideradas três métricas:

- **Idade:** quantidade de dias desde a primeira transação do usuário.
- **Recência:** quantidade de dias desde a última transação.
- **Recência anterior:** quantidade de dias desde a penúltima transação.

A partir dessas métricas, os usuários são classificados em sete estágios:

| Ciclo de vida | Critério | Descrição |
|---|---|---|
| **01 - Novato** | Idade ≤ 7 dias | Usuário com pouco tempo de base, ainda nos primeiros dias de interação com a plataforma. |
| **02 - Fiel** | Recência ≤ 7 dias e intervalo entre as duas últimas ativações ≤ 14 dias | Usuário que apresenta atividade recente e recorrência nas interações. |
| **02 - Reconquistado** | Recência ≤ 7 dias e intervalo entre as duas últimas ativações entre 15 e 27 dias | Usuário que voltou a interagir após um período maior de inatividade. |
| **02 - Renascido** | Recência ≤ 7 dias e intervalo entre as duas últimas ativações > 27 dias | Usuário que retornou à plataforma após um longo período sem atividade. |
| **03 - Turista** | Recência entre 8 e 14 dias | Usuário que está há alguns dias sem realizar transações, indicando uma possível redução no engajamento. |
| **04 - Afastado** | Recência entre 15 e 28 dias | Usuário com um período maior de inatividade, indicando um possível afastamento da plataforma. |
| **05 - Zumbi** | Recência > 28 dias | Usuário que apresenta um longo período sem realizar transações, caracterizando um nível elevado de inatividade. |

A classificação permite acompanhar a evolução dos usuários, identificar possíveis sinais de perda de engajamento e reconhecer aqueles que retornaram à plataforma após períodos de inatividade.

---

### Segmentação por frequência e pontuação

Além do ciclo de vida, a consulta também realiza uma segmentação dos usuários considerando a frequência de ativação e a quantidade de pontos positivos acumulados nos últimos 28 dias.

Essa classificação gera sete clusters:

### Clusters de Frequência e Pontuação

| Cluster | Frequência (dias ativos) | Pontos positivos | Interpretação |
|---|---|---|---|
| **00 - Observador** | Menos de 5 | Sem requisito mínimo | Usuário com baixa frequência de atividade. |
| **01 - Irregular** | Até 10 | Abaixo de 750 | Usuário com baixa frequência e baixo acúmulo de pontos. |
| **11 - Indeciso** | Até 10 | De 750 a 1.499 | Usuário com menor frequência, mas com acúmulo intermediário de pontos. |
| **12 - Hyper** | Até 10 | A partir de 1.500 | Usuário com menor frequência, mas elevado acúmulo de pontos. |
| **20 - Potencial** | Mais de 10 | Abaixo de 750 | Usuário com alta frequência de atividade, mas menor acúmulo de pontos. |
| **21 - Esforçado** | Mais de 10 | De 750 a 1.499 | Usuário com alta frequência e acúmulo intermediário de pontos. |
| **22 - Eficiente** | Mais de 10 | A partir de 1.500 | Usuário com alta frequência e elevado acúmulo de pontos. |

A segmentação permite analisar diferentes combinações entre frequência de atividade e acúmulo de pontos, identificando perfis distintos de comportamento dos usuários.

---

### Perguntas de Negócio

A etapa de engenharia de atributos tem como objetivo transformar os dados transacionais em variáveis que permitam compreender o comportamento dos usuários, identificar padrões de engajamento e acompanhar sua evolução ao longo do tempo. As features foram desenvolvidas considerando diferentes janelas temporais: últimos 7, 14, 28 e 56 dias, além do histórico completo do usuário.

### 1. Frequência e atividade

- Quantas transações por dia o usuário realizou.
- Quantidade de dias ativos por usuário.
- Quantidade de transações dos usuários por período do dia (manhã, tarde e noite).
- Percentual de dias ativos nos últimos 28 dias (ativação no MAU).
- Há quanto tempo o usuário está presente na base.

### 2. Pontuação e movimentação

- Quantidade de pontos dos usuários (positivo, negativo e saldo).
- Como evoluiu a movimentação de pontos nas diferentes janelas temporais.

### 3. Engajamento e comportamento de acesso

- Quantas horas o usuário permaneceu ativo na plataforma.
- Qual é o intervalo médio, em dias, entre suas ativações.
- Em quais períodos do dia o usuário concentra suas transações.
- Qual é a distribuição percentual das transações entre manhã, tarde e noite.

### 4. Preferências de consumo

- Quais tipos de produtos e funcionalidades o usuário mais utiliza.
- Qual é a participação de cada categoria de produto no histórico de transações.
- Qual é a proporção de transações relacionadas a funcionalidades como ChatMessage, Airflow Lover, RPG e Churn Model.

### 5. Ciclo de vida e evolução dos usuários

- O usuário já passou pelo estágio Zumbi em algum momento do seu histórico.
- Qual era o estágio do ciclo de vida do usuário há 28 dias.
- Qual é o estágio atual do ciclo de vida do usuário.
- Qual é a proporção de tempo que o usuário permaneceu em cada estágio do ciclo de vida.
- Como a frequência atual do usuário se compara à frequência média dos usuários pertencentes ao mesmo estágio do ciclo de vida.

### 6. Educação e desenvolvimento de habilidades

- Quantos cursos o usuário concluiu na plataforma.
- Quantos cursos foram iniciados, mas ainda não concluídos.
- Qual é o percentual de conclusão de cada curso.
- Quais cursos o usuário iniciou e quais concluiu.
- Quantos dias se passaram desde a última interação do usuário com as plataformas educacionais.
- Quais cursos apresentam a maior quantidade de usuários concluintes.
- Quais cursos apresentam os maiores percentuais de conclusão.
- Qual é o nível atual das habilidades dos usuários em relação à senioridade esperada para cada competência.

Essas variáveis permitem construir uma visão comportamental dos usuários, servindo como base para análises de segmentação, identificação de padrões de engajamento e desenvolvimento de modelos preditivos.

---

### Principais insights

### 1. Previsão de fidelização — Machine Learning

> 178 clientes apresentaram probabilidade superior a 50% de fidelização, segundo o modelo de Machine Learning.

> A probabilidade média estimada pelo modelo foi de 29,71%, considerando os clientes analisados.

### 2. Comportamento dos clientes

> Os clientes apresentam um intervalo médio de 19,81 dias entre transações.

> A média de atividade acumulada é de aproximadamente 12 horas por cliente.

> Os clientes possuem, em média, 352,88 dias de cadastro na plataforma, indicando o tempo médio de permanência na base.

### 3. Ciclo de vida dos clientes

> O segmento ZUMBI concentra a maior quantidade de clientes, com 2.634 registros. Esse grupo representa usuários com mais de 28 dias sem realizar transações, indicando um possível problema de retenção.

> Em seguida, aparecem os segmentos FIEL (211) e AFASTADO (150), representando, respectivamente, clientes ativos e clientes que apresentam sinais de afastamento da plataforma devido ao período de inatividade.

> Os segmentos RECONQUISTADO (24) e RENASCIDO (52) representam clientes que voltaram a realizar transações após períodos de inatividade.

### 4. Cursos e engajamento

> Os cursos github-2025 (193 conclusões) e python-2025 (120 conclusões) lideram o ranking de cursos completos, indicando maior volume de conclusões nesses conteúdos.

> Aproximadamente 50,92% dos cursos iniciados foram concluídos, enquanto a outra parcela não chegou à conclusão.

### 5. Padrões de transação

> O período da manhã concentra aproximadamente 87,04% das transações, sendo o período de maior atividade dos clientes.

> O período da Noite representa 10,20% e tarde 2,77%, demonstrando uma concentração expressiva das transações no período da manhã.

### 6. Segmentação comportamental

> O cluster OBSERVADOR (681 clientes) representa o maior grupo, formado por usuários com baixa frequência de atividade.

> Logo em seguida aparece o cluster ESFORÇADO (647 clientes), composto por usuários com maior frequência de atividade e acúmulo intermediário de pontos.
