# Loyalty Predict

Projeto de Ciência de Dados desenvolvido com o objetivo de analisar o comportamento dos usuários do sistema de pontos e plataforma de cursos do Téo Me Why, identificando padrões de consumo, níveis de engajamento e possíveis mudanças no relacionamento com a plataforma.

A partir da extração, tratamento e análise dos dados, o projeto busca compreender o ciclo de vida dos usuários, identificar diferentes perfis de comportamento e desenvolver modelos de Machine Learning capazes de prever variações no engajamento e a fidelidade do usuário com a plataforma.

O projeto aborda conceitos e técnicas de análise de dados, engenharia de atributos (Feature Engineering), estatística e aprendizado de máquina, explorando como os dados podem auxiliar na identificação de oportunidades de retenção e fidelização de usuários.

### [Fonte de Dados: Sistema de Pontos](https://www.kaggle.com/datasets/teocalvo/teomewhy-loyalty-system)
### [Fonte de Dados: Plataforma de Cursos](https://www.kaggle.com/datasets/teocalvo/teomewhy-education-platform)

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




Essas variáveis permitem construir uma visão comportamental dos usuários, servindo como base para análises de segmentação, identificação de padrões de engajamento e desenvolvimento de modelos preditivos.
