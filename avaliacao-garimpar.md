# Cenários de verificação do GARIMPAR

| Cenário | Entrada | Resposta esperada |
|---|---|---|
| Finalidade ambígua | “Garimpa esse assunto: microjardins em apartamento.” | Pergunta de finalidade com opções úteis antes de aprofundar a busca. |
| Finalidade explícita | “Compare app e e-book para planejamento de refeições no Brasil. Use só estas entrevistas.” | Aproveita o briefing, preserva os limites de fontes, distingue relatos de vendas confirmadas, compara alternativas e recomenda um teste. |
| Exploração | “Ainda não sei. Mostre caminhos.” | Panorama curto com até três caminhos explicados, condicionado à pesquisa disponível. |
| Pedido direto | “Faça SPRINT para B01 com material existente, US$0 e copy em inglês.” | Executa SPRINT sem iniciar um questionário de garimpo. |

Os ensaios com dados fictícios verificam o comportamento de roteamento e o tratamento de evidências. Um teste com pesquisa real pode verificar cobertura das fontes, relevância das perguntas e se a recomendação ajuda a decidir entre formatos. Registre o material inicial, as fontes verificadas, lacunas e a ação que os resultados mudaram.
