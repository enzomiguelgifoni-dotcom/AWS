# Gestão Financeira no Amazon EC2
O Amazon EC2 atua como o pilar de processamento da nuvem, porém demanda uma tática de **Right Sizing** (ajuste de escala) para assegurar a saúde financeira da operação.

### Modalidades de Aquisição
* **On-Demand (Sob Demanda):** Sem obrigatoriedade de permanência; tarifação baseada no uso por segundo ou hora. Recomendado para demandas temporárias ou de baixa previsibilidade.
* **Instâncias Reservadas (RI):** Acordo de fidelidade de 1 a 3 anos para configurações determinadas, proporcionando abatimentos de até 75%.
* **Savings Plans:** Garantem economias similares às Reservadas, contudo permitem trocar de família de instância ou região com mais liberdade, vinculados a um compromisso de consumo fixo (USD/hora).
* **Instâncias Spot:** Aproveitam o excedente de hardware da AWS com reduções de preço de até 90%. Perfeitas para processos que suportam interrupções (cargas de trabalho resilientes).

**Sugestão de Monitoramento:** Empregue o **AWS Compute Optimizer**. Ele utiliza inteligência artificial para examinar padrões de uso e sugerir o aumento ou a redução dos recursos das suas máquinas virtuais.

---

### Ecossistema de Contêineres
Tecnologias de contêiner asseguram a portabilidade da aplicação em múltiplos cenários. A AWS disponibiliza três rotas fundamentais:

* **Amazon ECS (Elastic Container Service):** Ferramenta própria da AWS para orquestração, com alta capacidade de expansão e integração nativa com o restante do ecossistema.
* **Amazon EKS (Elastic Kubernetes Service):** Plataforma gerenciada para operar Kubernetes, voltada para quem prioriza padrões de mercado e *open source*.
* **AWS Fargate:** Solução de computação *Serverless* para contêineres. Nele, a responsabilidade de administrar servidores EC2 é eliminada; a AWS assume a gestão de todo o hardware e provisionamento.

---

### Fundamentos do AWS Lambda
O Lambda é o expoente do conceito **Serverless** (Sem Servidor), permitindo que a equipe de desenvolvimento se dedique apenas à lógica da aplicação.

* **Ativação por Eventos:** A execução ocorre somente quando disparada por gatilhos específicos, como novos arquivos no S3, atualizações no banco de dados DynamoDB ou chamadas via API Gateway.
* **Benefícios:** Ajuste de escala imediato e faturamento restrito ao período de processamento; não há gastos se o código estiver inativo.
* **Restrição:** Voltado para operações rápidas, possuindo um tempo limite de processamento de até 15 minutos.

---

### Visão Geral do AWS Elastic Beanstalk
Classificado como **PaaS** (Plataforma como Serviço), representa a maneira mais ágil de colocar sistemas web no ar.

* **Automatização:** Ao enviar o código (seja em Java, Python, .NET, entre outros), o Beanstalk configura sozinho o balanceamento de tráfego, o escalonamento automático e a verificação de saúde do sistema.
* **Soberania:** Ao contrário de outros modelos automatizados, o usuário preserva o acesso completo às configurações de rede e instâncias EC2, caso ajustes finos sejam necessários.

---

### Comparativo de Decisão Arquitetural
A escolha da tecnologia ideal reside na balança entre a autonomia desejada e a velocidade de entrega:

1.  **EC2 (IaaS):** Domínio absoluto sobre a rede e o sistema operacional.
2.  **Elastic Beanstalk (PaaS):** Agilidade na publicação com suporte simplificado à infraestrutura.
3.  **AWS Lambda (FaaS):** Concentração total no código, eliminando qualquer preocupação com servidores.
4.  **Fargate:** O meio-termo ideal para gerir microsserviços e contêineres sem a complexidade de gerenciar máquinas virtuais.
