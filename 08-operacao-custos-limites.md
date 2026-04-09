# 8. Uso, Tokens, Custos e Escalabilidade

## Tokens e Consumo (Visão Prática)

- Token é a unidade de processamento de texto da IA.
- Entradas maiores e saídas maiores consomem mais processamento.
- Conversas longas com muito contexto exigem maior capacidade.

## Gestão de Custo por Plano

| Plano | Preço | Perfil |
|---|---|---|
| **Free** | R$ 0 | Uso inicial e diário leve |
| **Liz Pro** | R$ 19,90/mês | Uso frequente com melhor desempenho |
| **Liz Max** | R$ 49,90/mês | Acesso avançado, prioridade e recursos premium |

## Estimativa de Consumo (Regra Simples)

- Prompts mais objetivos reduzem consumo.
- Evitar repetição de contexto melhora eficiência.
- Separar tarefas longas em etapas aumenta previsibilidade.

## Limites de Uso e Escalabilidade

- Há limites operacionais por plano para garantir estabilidade geral.
- Em picos, recomenda-se fila, retry com backoff e alternância de versão.
- Contas com maior demanda podem operar em tiers superiores.

## Sobre API Pública

A Liz ainda está focada na plataforma atual e **em breve terá base para API pública**.
