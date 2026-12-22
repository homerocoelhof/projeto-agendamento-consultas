# Etapa 3 - Estratégias de Resposta aos Riscos

A tabela abaixo define respostas para os riscos mais relevantes. Estratégias de evitar, mitigar, transferir e aceitar são usadas conforme o grau de controle do projeto.

| Risco | Estratégia | Justificativa | Ações associadas |
|---|---|---|---|
| R1 - Instabilidade da integração | Mitigar | A integração não pode ser eliminada, mas seus efeitos podem ser detectados e limitados. | Criar testes de contrato; registrar respostas reais da API; documentar os comportamentos observados; implementar retries com limite; configurar monitoramento e alertas; manter ambiente de homologação. |
| R9 - Dependência externa | Transferir / Mitigar | Parte da responsabilidade pode ser contratualmente transferida ao fornecedor, enquanto o projeto também precisa preparar alternativas técnicas. | Formalizar SLA e canal de suporte; exigir changelog da API; definir versão da integração; preparar conector isolado e plano de contingência. |
| R2 - Mudanças de requisitos | Mitigar / Evitar | Mudanças podem ser necessárias, mas devem ser formalizadas antes da implementação para reduzir retrabalho. | Criar controle de versão dos requisitos; realizar refinamento quinzenal; avaliar impacto em prazo e esforço; classificar mudança como obrigatória ou posterior; registrar aprovação dos stakeholders. |
| R3 - Sobrecarga da equipe | Mitigar | O aumento de carga pode ser distribuído e controlado antes de atingir os prazos. | Repriorizar backlog; reduzir trabalho em andamento; reservar tempo diário para tarefas críticas; contratar apoio temporário, se aprovado; realocar especialista da integração. |
| R5 - Atraso no cronograma | Mitigar | A equipe pode reduzir a probabilidade e a extensão do atraso com planejamento adaptativo. | Atualizar plano semanalmente; publicar marcos com critérios de conclusão; usar entregas incrementais; negociar escopo não crítico; manter reserva de prazo para integração e testes. |
| R4 - Retrabalho técnico | Evitar / Mitigar | Eliminar requisitos implícitos e validações tardias reduz a necessidade de reimplementar. | Definir critérios de aceitação; realizar revisões técnicas; validar fluxos com stakeholders; ampliar testes automatizados. |
| R6 - Defeitos no agendamento | Mitigar | Testes e validações podem impedir inconsistências antes da entrada em produção. | Cobrir conflitos de horário e agendas médicas; validar entradas; utilizar testes automatizados e cenários de homologação. |
| R7 - Falhas de segurança e privacidade | Evitar / Mitigar | Segurança não pode ser aceita como risco residual descontrolado em dados médicos. | Aplicar mínimo privilégio; criptografar dados em trânsito e repouso; revisar logs; usar autenticação forte; realizar análise de vulnerabilidades. |
| R8 - Qualidade insuficiente por prazo | Mitigar | Cortar testes pode gerar custos maiores após o lançamento. | Priorizar testes críticos; manter automação de regressão; reservar capacidade do tester; definir critério mínimo de entrada e saída de homologação. |
| R10 - Comunicação insuficiente | Mitigar | Decisões claras reduzem divergências e tornam o impacto das mudanças previsível. | Nomear responsáveis; publicar ata de decisões; realizar reunião semanal de status; manter registros de risco e mudança. |

## Plano imediato recomendado

1. **Esta semana:** validar documentação disponível da API, mapear o conjunto mínimo necessário e estabelecer um canal formal com o fornecedor.
2. **Primeiro refinamento:** aprovar regras de agendamento, cenários críticos e critérios de aceitação.
3. **Planejamento do sprint:** separar capacidade para integração, correções e testes, limitando mudanças paralelas.
4. **Ponto semanal:** revisar os indicadores de integração, requisitos, carga da equipe e defect backlog.

## Critério para aceitar um risco

Um risco só deve ser aceito após confirmação dos stakeholders, registro do impacto residual e definição de responsável pelo monitoramento. O risco R7 não deve ser aceito como um desvio informativo sem controles mínimos de segurança.
