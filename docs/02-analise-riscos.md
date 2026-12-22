# Etapa 2 - Análise Qualitativa dos Riscos

## Escala

- **Probabilidade:** Baixa = improvável; Média = possível; Alta = provável.
- **Impacto:** Baixo = requer ajuste local; Moderado = afeta esforço ou prazo parcial; Alto = compromete entrega ou experiência; Crítico = compromete o uso seguro ou a entrega essencial.

## Matriz estruturada

| ID | Risco | Probabilidade | Impacto | Prioridade | Fatores condicionantes | Impacto no projeto |
|---|---|---|---|---|---|---|
| R1 | Instabilidade da integração | Alta | Crítico | 1 | Mudanças da API, documentação incompleta, ambiente instável e suporte limitado | Interrupção do prontuário, perda de dados, bloqueio da funcionalidade crítica e atraso da entrega. |
| R2 | Mudanças frequentes de requisitos | Alta | Alto | 2 | Alterações tardias, prioridades divergentes e regras não validadas | Retrabalho, aumento de custo e mudança no planejamento. |
| R3 | Sobrecarga da equipe | Alta | Alto | 3 | Estimativas inadequadas, acúmulo de tarefas e ausência de reserva de capacidade | Atrasos, erro humano, queda de produtividade e desgaste da equipe. |
| R4 | Retrabalho técnico | Alta | Alto | 4 | Desenvolvimento sem critérios completos e baixa cobertura de testes | Esforço adicional em código já concluído e atraso de novas entregas. |
| R5 | Atraso no cronograma | Alta | Crítico | 5 | Integração instável, mudanças de escopo e capacidade insuficiente | Impacta compromisso, validação operacional e lançamento. |
| R6 | Defeitos no agendamento | Média | Crítico | 6 | Regras ambíguas, conflitos de agenda e dados inconsistentes | Consultas incorretas, insatisfação de pacientes e risco operacional. |
| R7 | Falhas de segurança e privacidade | Média | Crítico | 7 | Dados sensíveis, autenticação fraca e logs inseguros | Impacto legal, perda de confiança e interrupção do serviço. |
| R8 | Qualidade insuficiente por prazo | Média | Alto | 8 | Pressa, escopo ampliado e pouca capacidade de teste | Defeitos em produção e aumento de suporte pós-lançamento. |
| R9 | Dependência externa | Alta | Crítico | 9 | Ausência de contrato claro, SLA limitado e fornecedor com mudanças frequentes | Bloqueio parcial ou total da integração e perda de previsibilidade. |
| R10 | Comunicação insuficiente | Média | Alto | 10 | Decisões não documentadas e ausência de responsáveis claros | Requisitos conflitantes, desalinhamento de prioridades e atrasos. |

## Análise dos riscos prioritários

### R1 - Instabilidade da integração
O impacto é crítico porque a integração é essencial ao atendimento médico. A ocorrência é favorecida pela documentação incompleta e pelas mudanças externas. Se não houver controle, o atraso pode afetar o encerramento da funcionalidade e testes ponta a ponta.

### R2 - Mudanças de requisitos
Novas regras podem exigir modificações em telas, validações, APIs e testes. Quanto mais tarde forem confirmadas, maior será o retrabalho. Também podem reduzir a previsibilidade das entregas.

### R3 - Sobrecarga da equipe
Com uma equipe enxuta, a concentração de tarefas críticas pode gerar gargalo. O efeito não é apenas atraso: o aumento da carga eleva a chance de defeitos e dificulta a revisão técnica.

### R5 - Atraso no cronograma
O cronograma é condicionado pela combinação de integração, requisitos e capacidade. Cada alteração ou indisponibilidade externa pode consumir folgas inexistentes e afetar marcos de entrega.

## Indicadores de acompanhamento

- Número de falhas e indisponibilidades da integração por semana.
- Quantidade de requisitos alterados após início da implementação.
- Horas estimadas versus realizadas por entrega.
- Quantidade de defeitos encontrados pelo tester.
- Percentual de testes críticos aprovados.
- Número de decisões pendentes de stakeholders.
