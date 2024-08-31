# 1. Planejamento das Comunicações

| TIPO DE COMUNICAÇÃO                                     | FORMATO                   | FREQUÊNCIA            | MÉTODO DE COMUNICAÇÃO                               | PÚBLICO ALVO                        |
|---------------------------------------------------------|---------------------------|-----------------------|----------------------------------------------------|-------------------------------------|
| **Relatórios de status do projeto**                     | Texto/Documentos          | Semanal               | Teams                                               | Desenvolvedores do Projeto  |
| **Atualizações sobre o progresso do desenvolvimento**   | Reuniões/Relatórios       | Semanal               | Reuniões presenciais ou virtuais (Teams)            | Desenvolvedores do Projeto                 |
| **Comunicados sobre alterações nos requisitos ou no cronograma** | Mensagens de Texto/Documentos | Conforme necessário | Teams/Whatsapp                                      | Equipe de Desenvolvimento e Gestão                      |
| **Discussão sobre o andamento do projeto e definição de etapas futuras** | Reuniões                  | Semanal ou conforme necessário | Reuniões presenciais ou virtuais (Teams) | Equipe de Desenvolvimento e Gestão  |
| **Dúvidas e Entregas**                                  | Mensagens de Texto/Documentos | Semanal               | Teams/Whatsapp                                      | Equipe de Desenvolvimento e Gestão                      |
| **Feedback dos usuários sobre a usabilidade da plataforma** | Relatórios/Reuniões       | Conforme necessário   | Reuniões presenciais ou virtuais (Teams)            | Equipe de Desenvolvimento e Gestão  |
| **Realização de testes dos entregáveis**                | Relatórios/Reuniões       | Semanal               | Teams/Whatsapp                                      | Equipe de Gestão                    |



## Regras:
* Atualização Regular: Todos os membros da equipe devem enviar atualizações de status semanais pelo teams até o final do expediente de sexta-feira. Isso garantirá que todos estejam cientes do progresso do projeto e possam identificar rapidamente quaisquer problemas ou preocupações.

* Documentação Centralizada: Toda a documentação relacionada ao projeto, incluindo atas de reuniões, planos de projeto e relatórios de status, deve ser armazenada em um local centralizado (teams), acessível a todos os membros da equipe. Isso facilitará o acesso às informações importantes e garantirá que todos estejam trabalhando com base nos mesmos dados atualizados.

* Duração das reuniões remotas: As reuniões realizadas remotamente não devem ultrapassar a duração de 1 hora.


# 2. Riscos

## 2.1 Análise qualitativa dos riscos

| Número do Risco | Categoria   | Descrição                                                                                                                                                  | Probabilidade | Severidade | Nível de Controle | Significância | Estratégia | Plano de Ação |
|-----------------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|------------|-------------------|---------------|------------|----------------|
| 1               | Técnico     | Possíveis atrasos durante o desenvolvimento devido a fatores inesperados como problemas técnicos, falta de recursos, dificuldades na integração de sistemas ou mudanças e acréscimos de requisitos. | 4             | 4          |  2               |   10            | Mitigar    | Implementar um plano de contingência com recursos extras e prazos flexíveis.                     |
| 2               | Técnico     | Vazamento de Dados: Ataques cibernéticos ou falhas de segurança podem resultar no vazamento de dados dos usuários, comprometendo a confiança na plataforma e afetando negativamente a reputação do projeto.          | 2             | 5          |  4               | 11              | Prevenir   | Reforçar medidas de segurança, como criptografia de dados e auditorias de segurança regulares.             |
| 3               | Comercial   | Baixa Adoção da Plataforma: Se os usuários não adotarem a plataforma como esperado, o projeto pode enfrentar dificuldades para gerar receita e se tornar financeiramente viável.          | 4             | 5          |  1               |  10             | Mitigar    | Realizar campanhas de marketing direcionadas e oferecer incentivos para os primeiros usuários.                   |
| 4               | Externo     | Concorrência: A concorrência de outras plataformas similares pode afetar a capacidade do projeto de atrair e reter usuários, exigindo estratégias de diferenciação e marketing eficazes.                                   | 2             | 3          |  1               | 6              | Aceitar    | Desenvolver estratégias de diferenciação e investir em marketing digital.                        |
| 5               | Comercial   | O projeto pode depender de parcerias com fornecedores de utensílios que realizam as vendas dentro da plataforma, tornando a empresa vulnerável a problemas financeiros.                            | 4             | 4          | 3                |  11             | Mitigar    | Diversificar as parcerias e criar contratos e vínculos sólidos para reduzir os riscos financeiros.                  |
| 6               | Comercial   | Feedback Negativo dos Usuários: Opiniões negativas dos usuários sobre a qualidade das receitas, dos produtos ou da experiência do usuário podem afetar a reputação da plataforma e sua capacidade de atrair novos clientes.                                     | 3             | 3          | 2                |  8             | Aceitar    | Implementar um sistema robusto de feedback e responder rapidamente às preocupações dos usuários.                |
| 7               | Gestão      | Investimentos iniciais podem ser maiores que o previsto.                                                                      | 2             | 2          |   4              |  8             | Mitigar    | Realizar análises financeiras detalhadas e revisões regulares do orçamento do projeto.                         |
| 8               | Gestão      | Testes inadequados levando a erros de produção.                                                                                                 | 2             | 4          |   5              |  11             | Prevenir   | Reforçar os processos de teste e implementar revisões de código por pares.                                  |
| 9               | Externo      | Saída de algum desenvolvedor.                                                                                               | 1             | 4          |   1              |  6             | Mitigar   | Redistribuir as tarefas e redefinir prazos para realização das tarefas que o desenvolvedor que saiu estava fazendo.                                  |
| 10               | Gestão      | Falha de comunicação na equipe.                                                                                                | 3             | 4          |   3              |  10             | Mitigar   | Realizar uma reunião além do plano de comunicação para tirar dúvidas e entender os problemas.                                  |




## 2.2 Definição de Probabilidade e Impacto

| Escala | Probabilidade | Tempo | Custo | Qualidade |
|---|---|---|---|---|
| 5 - Muito Alto | >70% | >6 semanas | R$1001 - R$2000 | Impacto muito significativo sobre a funcionalidade geral |
| 4 - Alto | 51-70% | 4-5 semanas | R$601 - R$1000 | Impacto significativo sobre a funcionalidade geral |
| 3 - Médio | 31-50% | 2-4 semanas | R$401 - R$600 | Alguns impactos em áreas funcionais essenciais |
| 2 - Baixo | 11-30% | 1-2 semanas | R$201 - R$400 | Impactos secundários sobre a funcionalidade geral |
| 1 - Muito Baixo | 1-10% | <1 semana | <R$ 200 | Impacto secundário sobre áreas secundárias |
| 0 - Nulo | <1% | Sem Medição | Sem Medição | Nenhuma mudança em funcionalidade |


## 2.3 Análise quantitativa dos riscos

| Número do Risco | Descrição do Risco | Probabilidade (%) | Atraso Médio (semanas) | Atraso Provável (horas) | Custo Estimado | Margem de Contingência | Custo Total + Margem |
|-----------------|--------------------|-------------------|-------------------------|-------------------------|----------------|------------------------|----------------------|
| 1               |  Atrasos no Desenvolvimento                  | 55%                  | 3                        | 40                        | R$650               |  R$357,50                      |  R$1.007,50                    |
| 2               |  Vazamento de Dados                  |  20%                 | 1                        | 16                        | R$250               |  R$50                      | R$300                     |
| 3               | Baixa Adoção da Plataforma                   | 60%                  |  3                       |  35                       |  R$700              | R$420                       | R$1.120                     |
| 4               | Concorrência                   | 25%                  |  1                       | 12                        | R$400               | R$100                        | R$500                     |
| 5               | Dependência de Fornecedores                   | 52%                  | 4                        | 50                        | R$800               | R$416                       | R$1.216                     |
| 6               |  Feedback Negativo dos Usuários                  |  35%                 | 3                        | 45                        | R$450               | R$157,50                       | R$607,50                     |
| 7               | Investimentos Iniciais Inesperados                   | 15%                  |  1                       |  10                       |  R$220              | R$33                       | R$253                     |
| 8               | Testes Inadequados                   | 12%                  | 1                        | 8                        | R$220               | R$26,40                        | R$246,40                     |
| 9               | Saída de algum desenvolvedor                   |  5%                 |  1                       |  8                       | R$100               | R$5                       |  R$105                    |
| 10               | Falha de comunicação na equipe                   | 40%                 | 2                        | 20                       |R$450                | R$180                      | R$630                     |




