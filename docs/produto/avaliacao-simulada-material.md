# Avaliação simulada pelo agente: Material de Apoio e Assistente

> **Não é teste com usuário real.** Registro de um teste executado por um agente (Claude) no navegador, com persona e cenário criados pelo próprio agente. Não há falas nem reações de pessoas. **Não conta** para a entrega "telas testadas com 2 ou mais usuários" do checkpoint 03, que segue em [teste-prototipo.md](teste-prototipo.md).
>
> **Origem:** registro trazido pelo POD de outra sessão com o agente, em 2026-12-09. Nesta sessão, as falhas 1 e 5 foram conferidas no código do front (commit `281cbc8`); as demais vêm do registro original.

- **Data:** 09/12/2026
- **Executado por:** Claude (agente), por automação no navegador, em `localhost:3000`
- **Funcionalidade:** *Novo com IA* › etapa *Material de Apoio* (envio de arquivos para a IA ler) e *Assistente*
- **IA:** simulada (dados mock, sem API)

## Cenário

- **Persona fictícia:** analista de Compras que precisa decidir a compra de 20 notebooks.
- **Material enviado:** 2 propostas de fornecedores (PDF), uma planilha de comparação de preços (XLSX) e um vídeo de review (MP4, 25 MB).
- **Critérios no campo de anotações:** orçamento de até R$ 90 mil e entrega em até 15 dias.
- **Tarefa:** obter da IA uma comparação das propostas e uma recomendação.

## Execução

| Passo | Resultado | Status |
|---|---|---|
| Preencher a etapa Básico e avançar | Abriu "2. Material de Apoio" | ✅ OK |
| Enviar os 4 arquivos | Aceitos; progresso de envio e leitura exibidos | ✅ OK |
| Tentar avançar durante a leitura | Botão bloqueado ("Aguardando leitura...") | ✅ OK |
| Consultar "O que a IA entendeu" | Resumos sem relação com a tarefa: PDFs → "8 atividades, 3 regras de aprovação"; planilha → "Colunas: Etapa, Responsável, SLA" | ❌ Falha |
| Comparar as 2 propostas | A IA deu resumo idêntico para A e B | ❌ Falha |
| Uso das anotações (orçamento e prazo) | Exibidas na revisão, mas não usadas em nenhum resultado | 🟡 Parcial |
| Gerar o resultado final | Gerou um fluxo BPMN, não uma recomendação de compra | ❌ Falha |
| Perguntar no Assistente e anexar arquivo | Botão de anexo sem ação; resposta genérica de demonstração | ❌ Falha |
| Erros no console | Nenhum | ✅ OK |

## Problemas encontrados (heurísticas de Nielsen)

| # | Problema | Heurística | Severidade | Conferido no código |
|---|---|---|---|---|
| 1 | O resumo da IA não reflete o conteúdo do arquivo: o mock é fixo por tipo | 2. Correspondência com o mundo real | Alta: quebra a confiança na IA | ✅ `src/mocks/anexos.ts` (`mockResumoPorTipo`) |
| 2 | Arquivos diferentes recebem o mesmo resumo; não dá para distinguir as fontes | 1. Visibilidade do status | Alta | Consequência do #1 |
| 3 | Os critérios digitados nas anotações não influenciam o resultado | 7. Eficiência e flexibilidade | Média | Não conferido |
| 4 | A tarefa pede uma decisão e o fluxo entrega um diagrama BPMN | 2. Correspondência com o mundo real | Alta *para esse tipo de tarefa* | Comportamento esperado (ver leitura abaixo) |
| 5 | O anexo no Assistente não funciona: o botão existe, mas não faz nada | 5. Prevenção de erros (*affordance* falsa) | Média | ✅ `assistente/ChatComposer`: `IconButton` sem `onClick` |

## Pontos positivos observados

- O feedback de envio e leitura é claro: porcentagem, etapa da leitura e status por arquivo.
- O bloqueio do avanço enquanto a IA lê evita estado inconsistente.
- Arquivos inválidos são recusados com mensagem específica, sem bloquear os válidos.
- Remover um arquivo oferece "Desfazer".

## Leitura para o produto

- **O cenário está fora do escopo do Fundamenta.** O produto transforma a descrição de um processo em BPMN ([PRD](prd.md)); ele não compara propostas nem recomenda compras. Por isso, o problema #4 mostra uma tarefa inadequada ao produto, e não uma falha dele. Um teste útil da etapa Material usaria um POP, uma planilha de etapas ou a gravação de uma reunião que descreve um processo.
- **Os problemas #1 e #2 são do mock**, e não do desenho da tela. Eles viram critério para a IA real: o resumo de cada arquivo precisa refletir o conteúdo dele. É um candidato a caso do eval (`/evals/`) e a critério de aceite da US-02.
- **O problema #3** (anotações ignoradas) também vale para a IA real: o texto de contexto precisa entrar no prompt de geração.
- **O problema #5 está fora do MVP:** o Assistente é *Won't* no [MoSCoW](moscow.md). Basta remover ou desabilitar o botão no protótipo para não induzir ao erro.
- **Pontos positivos:** o padrão de feedback da etapa Material (progresso, bloqueio, desfazer) deve ser mantido no MVP.

## Limitações

- Persona e cenário criados pelo agente; nenhuma reação real foi observada.
- A IA é simulada; os problemas 1 e 2 vêm do mock e podem mudar com a IA real.
- Continua faltando o teste com 2 usuários reais do checkpoint 03.
