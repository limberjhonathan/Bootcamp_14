# Teste do protótipo com usuários

> Entrega do checkpoint 03: **telas testadas com 2 ou mais usuários**. Continua o [discovery](discovery.md#plano-de-teste-com-o-protótipo-checkpoint-03).
>
> **Quem preenche o quê.** O agente preparou o roteiro e os modelos de registro, seguindo o fluxo que o protótipo já tem. As sessões, as observações, as falas e os números são **do POD** (regra "Evidência de discovery é humana" do [AGENTS.md](../../AGENTS.md)). Até o POD registrar as sessões, os campos de resultado ficam vazios.

## Status

| Etapa | Status |
|---|---|
| Roteiro e modelos de registro | ✅ Preparado |
| Roteiro curto (15 min) com ficha individual | ✅ [teste-prototipo-curto.md](teste-prototipo-curto.md), preparado pelo POD |
| Sessão com participante T1 | ✅ Realizada em 2026-12-02, roteiro curto ([registro](#t1-assistente-administrativa-escritório-de-contabilidade)) |
| Sessão com participante T2 | ✅ Realizada em 2026-12-09, por chamada; registro a partir do relato verbal do POD ([registro](#t2-desenvolvedor-colega-de-trabalho-do-pod)) |
| Síntese e atualização de P1, P2 e P4 no [discovery.md](discovery.md) | ⚪ Depois dos registros |
| Avaliação simulada pelo agente (complementar, sem usuários) | ✅ [avaliacao-simulada-material.md](avaliacao-simulada-material.md) |

## 1. O que o teste precisa responder

| # | Pergunta | Premissa | Sinal de validação | Sinal de invalidação |
|---|---|---|---|---|
| Q1 | A pessoa consegue descrever um processo nas telas do *Novo com IA* sem ajuda? | P1 | Conclui o formulário; a descrição tem ≥ 3 etapas e cita ao menos um responsável ou sistema | Abandona, pede ajuda mais de uma vez ou escreve menos de 3 etapas |
| Q2 | Diante de um BPMN "gerado pela IA", ela edita ou refaz? | P2 | Mantém a maior parte dos elementos e ajusta o que discorda | Apaga a maior parte ou diz que preferiria desenhar do zero |
| Q3 | Ela entende onde ficam o responsável e o sistema de cada etapa? | P4 | Preenche o sistema em ≥ 3 atividades e entende que o responsável é a raia, sem ajuda | Não encontra onde preencher ou acha que não serve para nada |
| Q4 | Quanto tempo leva hoje para mapear um processo? | Meta do PRD | Resposta com número e fonte (ex.: "2 dias, o último foi o de compras") | Sem resposta: a meta continua como hipótese |
| Q5 | O que dói mais: documentar o processo ou acompanhar a execução? | Risco do MoSCoW | Documentação pesa igual ou mais | Execução pesa claramente mais: revisar o MoSCoW |

## 2. Formato: o fluxo do próprio protótipo

O teste usa o protótipo exatamente como ele está, sem preparação especial:

1. **Novo com IA:** a pessoa preenche as etapas Básico → Material → Estratégia → Revisão e clica em **Gerar Processo**.
2. A tela de geração simula a IA ("Analisando requisitos...", "Finalizando modelo BPMN...").
3. **Modelagem:** abre o processo de exemplo **Solicitação de Crédito Imobiliário**. São 10 elementos (início, 7 atividades, 1 decisão e fim) em 3 raias: Cliente, Analista de Crédito e Sistema de Crédito. O campo *Sistema* já vem preenchido em 2 atividades.

**Limitação importante:** a IA não está ligada, então o diagrama da Modelagem **não corresponde ao que a pessoa descreveu**. Por isso:

- Na tarefa 2, apresente o diagrama de forma honesta: *"Este é um exemplo de processo que a IA gerou."* Não diga que ele foi gerado a partir do texto da pessoa.
- **O que isso valida:** a usabilidade das telas (Q1 e Q3) e a reação a um rascunho feito por IA (Q2, em parte).
- **O que isso não valida:** se a IA gera um BPMN fiel à descrição. Isso fica para o eval (`/evals/`) e para um novo teste quando a US-02 estiver pronta.

### Hipóteses a observar *(não validadas)*

> Vieram de cenários simulados preparados pelo POD com apoio de IA, **sem participantes reais**. Não são resultado de teste: servem só para o facilitador saber o que observar nas sessões reais.

| # | Hipótese | Onde observar | Pergunta ligada |
|---|---|---|---|
| H1 | A pessoa espera que o diagrama da Modelagem reflita o que ela descreveu e se frustra com o exemplo fixo | Passagem de *Gerar Processo* para *Modelagem* | Q2 |
| H2 | Os campos "Gatilho" (Estratégia), "Responsável (raia)" e "Sistema" não são autoexplicativos | Tarefas 1 e 3 | Q1, Q3 |
| H3 | O preenchimento duplicado incomoda: sistemas citados na Estratégia não aparecem no campo *Sistema* da Modelagem | Tarefa 3 | Q3 |
| H4 | Não fica claro quando a leitura dos anexos termina e por que o botão está bloqueado | Etapa *Material de Apoio* | Q1 |

## 3. Participantes

- **Mínimo:** 2 pessoas. **Ideal:** 3 a 5.
- **Prioridade:** quem já foi ouvido no discovery (E2–E5), porque já temos o contexto.
- **Evitar:** pessoas do próprio POD ou que já viram o protótipo.

| # | Perfil | Já participou? (E1–E5) | Data | Formato (presencial/remoto) | Facilitador | Observador |
|---|---|---|---|---|---|---|
| T1 | | | | | | |
| T2 | | | | | | |
| T3 *(opcional)* | | | | | | |

> Nomes omitidos, como no discovery. Use só o código T1, T2...

## 4. Preparação (antes de cada sessão)

1. Rode o protótipo: no repositório `sistema-fundamenta-front`, `npm install` e `npm run dev`. Abra `http://localhost:3000`.
2. Garanta que a Modelagem mostra o exemplo original. Se alguém salvou um diagrama antes, abra `/modelagem` e use **Restaurar exemplo** no menu do cabeçalho.
3. Feche abas e notificações. Deixe o cronômetro e o [modelo de registro](#7-registro-por-participante) abertos.
4. Peça o consentimento (seção 5) antes de começar.
5. **Ao final de cada sessão**, baixe o diagrama editado em *Modelagem › Baixar .bpmn*, guarde como `T<n>-final.bpmn` e depois use **Restaurar exemplo** de novo. O arquivo baixado é a evidência de Q2.

## 5. Consentimento (falar antes de começar)

> "Estamos testando um protótipo, não você. Não existe resposta errada: se algo for confuso, a culpa é do protótipo. Vou pedir que você pense em voz alta enquanto usa. Posso anotar o que você disser e fazer uma gravação da tela? Seu nome não vai aparecer em nenhum documento. Você pode parar quando quiser."

- [ ] Concordou com anotações
- [ ] Concordou com gravação da tela *(opcional)*

## 6. Roteiro da sessão (35 min)

**0. Abertura (3 min).** Consentimento. "Você vai usar uma ferramenta que transforma a descrição de um processo em um diagrama. Vou te dar algumas tarefas."

**1. Contexto rápido (5 min)** *(responde Q4 e Q5; perguntas sobre fatos passados)*
- "Pense na última vez que alguém documentou um processo onde você trabalha. Qual processo? Quanto tempo levou, do levantamento ao documento final?"
- "Hoje, o que te dá mais trabalho: saber **como** o processo deve ser feito ou saber **em que etapa** está cada pedido?"

**2. Tarefa 1: descrever um processo (8 min)** *(Q1, telas Novo com IA)*
- Fala: *"Cadastre, usando a opção Novo com IA, um processo que você conhece bem no seu trabalho. Faça como faria de verdade."*
- Iniciar o cronômetro no clique em *Novo com IA*. Pará-lo no clique em **Gerar Processo**.
- Não ajude. Se a pessoa travar por mais de 1 minuto, pergunte "O que você esperava ver aqui?" e anote como ajuda.
- Guarde o texto que a pessoa escreveu (foto ou cópia), porque ele vira caso de teste do eval.

**3. Tarefa 2: revisar o diagrama (8 min)** *(Q2, tela Modelagem)*
- A tela abre o exemplo de crédito imobiliário.
- Fala: *"Este é um exemplo de processo que a IA gerou. Imagine que ele é da sua empresa: ajuste o que você mudaria."*
- Observe: ela edita (renomeia, move, cria, apaga) ou diz que faria do zero? Ela usa a validação e as sugestões da IA?
- Ao final: *"De 1 a 5, quanto deste diagrama você aproveitaria?"* e *"Se a IA gerasse o seu processo assim, você editaria ou desenharia de novo?"*

**4. Tarefa 3: responsáveis e sistemas (6 min)** *(Q3, painel de propriedades)*
- Fala: *"Indique quem faz cada etapa e em qual sistema ela acontece."*
- Como funciona no protótipo: o **responsável é a raia** onde a atividade está (o painel mostra "Responsável (raia)", mas não deixa editar). Para trocar o responsável, a pessoa precisa mover a atividade ou criar uma raia. O **sistema** é um campo de texto no painel (seção *Execução*). Ele já vem preenchido em *Analisar documentação* e *Consultar score de crédito*.
- Conte, **na hora**, em quantas atividades ela preencheu o sistema e se ela entendeu que o responsável vem da raia. O campo *Sistema* fica só na memória da página: ele não vai para o `.bpmn` baixado e se perde ao recarregar.
- Observe também se ela procura um campo "Responsável" para digitar. Isso é um sinal para a US-05.

**5. Fechamento (3 min)**
- "O que foi mais útil? O que mais te atrapalhou?"
- "Se isso existisse no seu trabalho, o que faria você usar? O que te impediria?"

**6. Explicação final (2 min).** "A IA ainda não está ligada: o diagrama foi um exemplo fixo, não veio da sua descrição. Queríamos ver como você usa as telas e reage a um rascunho. Obrigado!"

## 7. Registro por participante

> Copie o bloco abaixo para cada participante (T1, T2...) e preencha **durante** a sessão. Registre o que a pessoa fez e disse, não a sua interpretação. Use aspas só para falas literais.

```markdown
### T<n>: <perfil>

- **Data / formato / facilitador:**
- **Consentimento:** anotações [ ] · gravação [ ]

**Contexto (Q4, Q5)**
- Último processo documentado e tempo gasto:
- Documentação × acompanhamento da execução:

**Tarefa 1: descrever (Q1)**
- Processo escolhido:
- Concluiu? sim / não · Tempo: __ min · Ajudas: __
- Nº de etapas na descrição: __ · Citou responsável ou sistema? sim / não
- Onde travou:

**Tarefa 2: revisar (Q2)**
- Elementos do exemplo mantidos: __ de 10 · Apagados: __ · Criados: __ · Renomeados: __
- Usou a validação ou as sugestões da IA? sim / não
- Nota de aproveitamento (1–5): __ · Editaria ou refaria?
- Arquivo final salvo como: `T<n>-final.bpmn`

**Tarefa 3: vincular (Q3)**
- Atividades com sistema preenchido: __ · Entendeu que o responsável é a raia? sim / não · Ajudas: __
- Procurou um campo "Responsável" para digitar? sim / não

**Falas marcantes**
> "..."

**Observações do facilitador**
-
```

### T1: assistente administrativa, escritório de contabilidade

> Registro feito pelo POD com a [ficha do roteiro curto](teste-prototipo-curto.md#ficha-de-registro-individual) e passado ao agente em 2026-12-09. O agente só transcreveu e organizou o texto, sem acrescentar dados.

- **Participou do discovery:** não
- **Data:** 2026-12-02
- **Formato:** remoto (Meet), com a tela compartilhada. **O facilitador operava a tela** seguindo as instruções da participante.

**Tarefa 1: Novo com IA**
- **Preencheu sozinha?** Quase toda: precisou de 1 orientação.
- **Processo escolhido:** "Fechamento mensal de clientes".
- **Descrição:** 4 etapas; citou o sistema Domínio.
- **Dificuldades:**
  - Perguntou se o campo **Gatilho** era o que dava início ao processo *(H2)*.
  - Na etapa **Material de Apoio**, procurou a opção de anexar por cerca de 40 s até perguntar onde clicar.
- **Anexos:** não anexou nenhum arquivo, então a H4 **não foi avaliada**.

**Tarefa 2: Modelagem**
- **Compreendeu o diagrama?** Não reconheceu o processo. Sobre a raia "Analista de Crédito", disse que parecia coisa de banco, sem relação com o trabalho dela. Riu da situação *(H1)*.
- **Ajustes:**
  - Renomeou uma tarefa.
  - Tentou excluir uma raia e desistiu no meio.
  - Teve dificuldade com outras alterações.
- **Nota de aproveitamento:** 2/5.
- **Responsável e raia:** não entendeu a relação. Tentou editar duas vezes pelo campo "Responsável (raia)" *(H2)*.
- **Campo Sistema:** entendeu para que serve e preencheu "Domínio" em uma atividade.
- **Sentiu falta de:** arrastar as caixas para pôr as atividades na ordem que quer.

**Perguntas finais**
- **Tempo atual para documentar processos:** não informado. Ela não costuma documentar: os processos ficam na memória de quem executa.
- **Maior dificuldade:** a documentação.
- **Principal ponto positivo:** o passo a passo inicial é simples e fácil de seguir.
- **Principal ponto de melhoria:** esperava ver no diagrama exatamente o processo que descreveu.

**Fala marcante**
> "Eu escrevi uma coisa e apareceu outra."

**Observações do avaliador**
- Estranhou o diagrama de crédito e riu *(H1)*.
- Ficou cerca de 10 s parada na tela de revisão antes de avançar.
- Não anexou arquivo, então a H4 não foi avaliada.

**Status da sessão:** realizada.

### T2: desenvolvedor, colega de trabalho do POD

> Relato verbal do POD ao agente em 2026-12-09, no mesmo dia da sessão, sem ficha preenchida durante o teste. O agente registrou só o que o POD contou. O que não foi informado está marcado assim.
>
> **Limites desta sessão:** o perfil (desenvolvedor) não é o público-alvo principal (analista ou gestor de processos), e a nota foi dada fora da escala de 1 a 5. Pese esses resultados com cuidado na síntese.

- **Participou do discovery:** não
- **Data:** 2026-12-09
- **Formato:** remoto, por chamada
- **Quem operava a tela:** não informado
- **Já tinha visto o protótipo?** Não informado

**Tarefa 1: Novo com IA**
- **Processo escolhido:** não informado
- **Material de apoio:** segundo o POD, enviar os itens no layout "levantou todos os requisitos e até mais". Não foi informado se anexou um arquivo, nem qual, então a H4 **não foi avaliada**.
- **Dificuldades e ajudas:** não informadas

**Tarefa 2: Modelagem**
- **Reação ao diagrama de exemplo (crédito):** não informada *(H1 sem dado)*
- **Ajustes, responsável/raia e campo Sistema:** não informados *(H2 e H3 sem dado)*
- **Nota de aproveitamento:** disse "nota 10" e "perfeito", fora da escala de 1 a 5. Registrado como avaliação máxima.

**Impressão geral (relato do POD)**
- Disse que "sentiu firmeza no processo".

**Perguntas finais:** tempo para documentar, documentação × execução, ponto positivo e ponto de melhoria não informados.

**Status da sessão:** realizada.

## 8. Síntese *(preencher depois dos registros)*

| Pergunta | T1 | T2 | T3 | Resultado |
|---|---|---|---|---|
| Q1 descreve sem ajuda (P1) | Quase: 1 ajuda; dúvida no Gatilho; travou ~40 s no anexo | Não informado; "sentiu firmeza no processo" | | Sem conclusão: só a T1 tem dado observado |
| Q2 edita em vez de refazer (P2) | Renomeou 1 tarefa e desistiu de excluir uma raia; nota 2/5; não reconheceu o exemplo | "Nota 10", fora da escala; edições não informadas | | Divergente (2/5 × máxima); não validado |
| Q3 vincula sem ajuda (P4) | Sistema: sim (Domínio). Responsável/raia: não entendeu | Não informado | | Sem conclusão |
| Q4 tempo atual de mapeamento | Não documenta (fica na memória) | Não informado | | Sem número; meta de tempo continua hipótese |
| Q5 documentação × execução | Documentação | Não informado | | 1 resposta: documentação |

> **Leitura:** 2 sessões realizadas, cumprindo o mínimo do checkpoint. Só a T1 tem observação detalhada; a T2 foi registrada a partir de um relato verbal resumido, com outro perfil (desenvolvedor). Nenhuma premissa (P1, P2, P4) está validada. O sinal mais forte é a H1 na T1 ("Eu escrevi uma coisa e apareceu outra.").

**Problemas de usabilidade encontrados (T1 e T2)**

| # | Tela | Problema | Quantos participantes | Gravidade | O que muda |
|---|---|---|---|---|---|
| 1 | Modelagem | O diagrama de exemplo não corresponde ao processo descrito (H1) | 1 (T1) | Alta | Resolvido no MVP pela geração real (US-02); até lá, avisar que é um exemplo |
| 2 | Modelagem | Responsável = raia não é intuitivo; tentou editar pelo campo "Responsável (raia)" (H2) | 1 (T1) | Média | Rever o campo na US-05 |
| 3 | Novo com IA › Material de Apoio | Opção de anexar difícil de achar (~40 s) | 1 (T1) | Média | Dar mais destaque ao botão de anexo |
| 4 | Novo com IA › Estratégia | Dúvida sobre o significado de "Gatilho" (H2) | 1 (T1) | Baixa | Texto de ajuda no campo |
| 5 | Modelagem | Quer arrastar as caixas para reordenar e teve dificuldade para excluir uma raia | 1 (T1) | Média | Avaliar na história de edição |


**O que muda no produto:** *(MoSCoW, histórias e metas do PRD afetadas)*
