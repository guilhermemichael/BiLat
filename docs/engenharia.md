# Engenharia de requisitos e qualidade

[← Voltar ao projeto](../README.md)

Esta síntese apresenta exemplos dos requisitos e regras definidos no trabalho acadêmico, para leitura independente da documentação integral.

## Requisitos funcionais selecionados

| ID | Perfil | Capacidade prevista |
|---|---|---|
| RF05 | Voluntário | Completar competências, disponibilidade e documentação para candidaturas |
| RF10 | Voluntário | Consultar missões ativas, concluídas e horas validadas |
| RF11 | Voluntário | Acompanhar atividades nas quatro colunas do Kanban |
| RF13 | Voluntário | Receber recomendações de missões abertas com match mínimo de 50% |
| RF15 | Voluntário | Candidatar-se com validação das condições e prevenção de duplicidade |
| RF16 | Voluntário | Formalizar termo de adesão com registro de integridade |
| RF22–23 | Voluntário | Mover tarefas e anexar evidências técnicas |
| RF29–30 | Voluntário | Consultar certificados validados e autenticidade por código/QR |
| RF33 | Voluntário | Avaliar a missão de forma registrada |
| RF50 | Instituição | Publicar missão com duração de 4 a 40 horas |
| RF51 | Instituição | Acompanhar e validar entregas |
| RFS01 | Sistema | Calcular a compatibilidade |
| RFS05 | Sistema | Gerenciar a transição das atividades do Kanban |

## Requisitos não funcionais e metas de qualidade

Os valores abaixo são metas especificadas para uma futura implementação. Não constituem resultados de testes de carga do protótipo.

| Área | Meta proposta |
|---|---|
| Desempenho | Respostas e recomendações em até 2 s (P95) |
| Escalabilidade | 500 usuários simultâneos |
| Disponibilidade | ≥ 99,5% |
| Segurança | HTTPS/HSTS, controle de acesso por perfil, registros de integridade |
| Privacidade | Tratamento de dados alinhado à LGPD |
| Acessibilidade | WCAG 2.1 AA como objetivo |
| Continuidade | Backups e recuperação planejados |

## Regras de negócio

- **RN03:** documentação obrigatória validada antes de publicar ou candidatar-se.
- **RN04:** recomendações para missões abertas com compatibilidade ≥ 50%, considerando os cinco vetores.
- **RN05:** missão de 4 a 40 h, escopo, prazo, modalidade e entregáveis definidos.
- **RN06:** prevenção de candidatura duplicada ou incompatível com disponibilidade.
- **RN07:** o voluntário encaminha atividades para validação; a instituição conclui após análise.
- **RN08:** evidência técnica obrigatória para solicitar validação, nos formatos previstos e até 5 MB por arquivo.
- **RN09:** apenas horas de missões validadas e concluídas integram o histórico oficial.
- **RN10:** Impact XP condicionado à validação de entrega e avaliação bilateral, com regras de reputação.
- **RN11:** certificado liberado após conclusão e avaliação, com hash SHA-256 e QR Code para consulta pública.
- **RN12:** termo de adesão formalizado pelas partes antes do vínculo de voluntariado, com registro de integridade.

## Rastreabilidade

O método IRON utilizado no trabalho relaciona requisitos funcionais, requisitos de dados, requisitos de execução e restrições não funcionais.

| Ação | Restrição | Dados | Execução |
|---|---|---|---|
| RF13 — recomendar missão | RNF02 — match ≤ 2 s P95 | RD02 — relacionamentos de competência, missão, disponibilidade | RE02 — motor de cálculo de compatibilidade |

## Cenários de aceite propostos

| Cenário | Resultado esperado |
|---|---|
| Carga de missão fora de [4, 40] h | Publicação bloqueada e orientação exibida |
| Candidatura duplicada ou com conflito de horário | Operação rejeitada com justificativa |
| Tarefa sem evidência enviada | Transição para validação impedida |
| Entrega aprovada pela instituição | Status concluído após validação |
| Consulta pública de um certificado | Exibição de resultado verificável de acordo com a política de dados |

A implementação e os testes de segurança, performance, acessibilidade e integração estão previstos para etapas futuras.
