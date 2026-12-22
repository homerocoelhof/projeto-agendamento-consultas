# Etapa 1 - Identificação de Riscos

A identificação abaixo considera o contexto atual do projeto, a dependência da integração externa e a capacidade da equipe.

| ID | Risco | Descrição breve | Contexto de ocorrência |
|---|---|---|---|
| R1 | Instabilidade da integração com prontuário | Falhas na comunicação com o sistema externo podem impedir o envio ou recebimento de dados clínicos. | Mudanças no sistema externo, API sem documentação clara e ambiente crítico de testes. |
| R2 | Mudanças frequentes nos requisitos de agendamento | Novas validações e regras de negócio podem alterar fluxos já planejados ou implementados. | Solicitações de stakeholders durante uma fase intermediária do desenvolvimento. |
| R3 | Sobrecarga da equipe | A capacidade de 4 desenvolvedores e 1 tester pode não ser suficiente para a demanda acumulada. | Aumento de trabalho, retrabalho e estimativas inicialmente subestimadas. |
| R4 | Retrabalho técnico | Reversão ou adaptação de funcionalidades já implementadas pode consumir esforço adicional. | Alteração tardia de regras, decisão técnica insuficiente ou falha na integração. |
| R5 | Atraso no cronograma | Entregas previstas podem não ser concluídas dentro dos prazos acordados. | Dependências externas críticas, mudanças de requisitos e tempo insuficiente de testes. |
| R6 | Defeitos no agendamento | Consultas podem ser cadastradas incorretamente, duplicadas ou com horários indisponíveis. | Regras de validação incompletas, conflitos de agenda ou dados inconsistentes. |
| R7 | Falhas de segurança e privacidade | Dados sensíveis podem ser expostos ou utilizados sem autorização. | Comunicação inadequada com prontuário, logs excessivos ou controles de acesso insuficientes. |
| R8 | Qualidade insuficiente por prazo | Testes podem ser reduzidos ou realizados de forma incompleta. | Pressão por entrega, carga elevada e redução da janela de homologação. |
| R9 | Dependência excessiva de fornecedor externo | O projeto pode ficar bloqueado por indisponibilidade ou decisões do sistema externo. | Falta de documentação, acesso limitado ao suporte e mudanças fora do controle da equipe. |
| R10 | Comunicação insuficiente com stakeholders | Decisões podem ser atrasadas ou divergentes entre áreas. | Mudanças de prioridade sem alinhamento formal sobre prazo, escopo e impacto. |

## Riscos derivados do contexto crítico

Os riscos R1, R5 e R9 estão diretamente ligados à integração externa e são os mais críticos. R2 e R10 podem ampliar R4 e R5, enquanto R3 intensifica R8 e R6.
