# Evidências de discovery

> Entrega do checkpoint 02. Objetivo: testar as **premissas de maior risco** da [hipótese de valor](hipotese.md) com pessoas reais, **antes** de construir.
>
> Evidências reunidas no checkpoint 02. As premissas sem dado de usuário estão marcadas como inconclusivas.

## Status do discovery

| Etapa | Tipo de evidência | Status |
|---|---|---|
| 1. Proto-personas | Hipóteses do POD, a validar | ✅ Feito |
| 2. Análise de concorrentes | Pesquisa secundária (desk research) | ✅ Feito |
| 3. Entrevistas com usuários | Pesquisa primária: 5 participantes (E1–E5) | ✅ Feito: P3 e P4 validadas; P1 e P2 vão para o teste do protótipo |
| 4. Protótipo Fundamenta como artefato de teste | Protótipo navegável (base do checkpoint 03) | ✅ Pronto para teste |

## 1. Proto-personas *(hipóteses, ainda não validadas)*

> Proto-personas registram **o que o POD acredita** sobre os usuários antes das entrevistas. As entrevistas confirmam ou derrubam cada ponto.

| | **Ana, analista de processos** *(primeira adepta)* | **Rafael, profissional de RPA** | **Marta, gestora de PME** |
|---|---|---|---|
| **Contexto** | Escritório de processos de uma empresa média ou grande; usa Bizagi ou Visio | Time de automação; recebe pedidos para "robotizar" processos | Dona ou gerente de operações; não tem equipe de BPM |
| **Tarefa principal** | Levantar processos em entrevistas e desenhar o BPMN | Entender o processo antes de automatizar | Documentar "como se faz" para treinar a equipe |
| **Dor que acreditamos existir** | Horas redesenhando diagramas a partir de anotações; documentação desatualizada logo depois | Ninguém sabe dizer quais atividades são manuais nem em que sistema acontecem | Não domina BPMN; os processos ficam na cabeça das pessoas |
| **Ganho esperado com o Fundamenta** | Rascunho do BPMN em minutos para revisar | Lista de atividades manuais com sistema e responsável | Processo documentado sem aprender a notação |
| **O que precisamos confirmar** | Tempo real gasto por processo (P3); se editaria o BPMN gerado (P2) | Se a análise de trabalho manual seria útil (P4) | Se consegue descrever o processo em texto (P1) |

## 2. Análise de concorrentes *(pesquisa secundária)*

> Comparação qualitativa feita pelo POD a partir da proposta pública de cada ferramenta. Não substitui a conversa com usuários.

| Alternativa | O que faz bem | Lacuna que o Fundamenta explora |
|---|---|---|
| **Bizagi Modeler** | Modelagem BPMN completa e gratuita, muito usada em escritórios de processos | Exige domínio da notação; o desenho é manual |
| **Camunda Modeler** | Padrão técnico de BPMN/DMN voltado à execução | Feito para desenvolvedores, não para quem só documenta |
| **SAP Signavio** | Suíte corporativa de gestão e mineração de processos | Custo e complexidade altos para empresas médias e PMEs |
| **Visio / Lucidchart / Draw.io / Miro** | Diagramas fáceis e conhecidos | Não entendem o processo: sem vínculo com pessoas e sistemas, sem análise |
| **Planilhas e documentos** | Custo zero, todo mundo sabe usar | Fragmentados, desatualizados e impossíveis de consultar |

**Leitura do POD:** as ferramentas se dividem entre *notação poderosa, mas difícil* (Bizagi, Camunda, Signavio) e *fácil, mas burra* (Visio, Miro, planilhas). O espaço do Fundamenta é **fácil de criar (descrever em texto) e inteligente depois (vínculos e análise com IA)**. As entrevistas precisam confirmar se essa lacuna dói o bastante para alguém trocar de ferramenta.

## 3. Entrevistas com usuários

### Premissas testadas

| # | Premissa (da hipótese) | Como testar na entrevista | Sinal de validação |
|---|---|---|---|
| P1 | Usuários conseguem descrever um processo em linguagem natural com detalhe suficiente para a IA gerar um BPMN útil | Pedir que a pessoa descreva, por escrito, um processo real em até 5 min | A descrição tem ≥ 3 etapas e cita ao menos um sistema ou responsável |
| P2 | Analistas confiam no BPMN gerado a ponto de editá-lo, em vez de refazê-lo | Mostrar um BPMN gerado por IA a partir da descrição dela e perguntar o que faria | Diz que editaria, e não refaria do zero |
| P3 | O mapeamento atual é lento e dói | Perguntar quanto tempo levou o último processo mapeado e com qual ferramenta | Relata horas/dias por processo e frustração |
| P4 | Encontrar trabalho manual e oportunidades de automação é difícil hoje | Perguntar como identificam o que automatizar | Processo manual, baseado em entrevistas ou planilhas |

### Roteiro de entrevista (30 min)

**Abertura (2 min).** Explicar que é uma pesquisa, não uma venda. Pedir permissão para anotar. Não mostrar a solução antes do bloco 4.

**1. Contexto (5 min)**
- Qual é o seu papel? Com que frequência você mapeia ou documenta processos?
- Quais ferramentas você usa hoje (Bizagi, Camunda, Visio, Miro, planilha...)?

**2. A última vez (8 min)** *(fatos do passado, não opiniões sobre o futuro)*
- Me conte a última vez que você mapeou um processo. Qual era? Quanto tempo levou, do levantamento ao diagrama final?
- De onde vieram as informações (entrevistas, documentos, reuniões)?
- O que foi mais difícil ou demorado?
- Esse diagrama ainda está atualizado hoje? Quem usa?

**3. Automação e análise (5 min)**
- Como vocês decidem quais atividades automatizar?
- Você sabe hoje quais processos usam um determinado sistema? Como descobre?

**4. Teste da descrição (8 min)** *(testa P1 e P2)*
- "Descreva, em texto livre, um processo que você conhece bem." (cronometrar)
- Mostrar o BPMN gerado pela IA a partir do texto (gerar na hora com um LLM ou preparar antes).
- "O que você faria com esse diagrama? Editaria, refaria, descartaria? O que está errado?"

**5. Fechamento (2 min)**
- Se isso existisse, o que faria você trocar a ferramenta atual? O que te impediria?
- Conhece mais alguém que mapeia processos e toparia conversar?

### Entrevistados

| # | Perfil | Empresa | Data | Formato | Entrevistadores |
|---|---|---|---|---|---|
| **E1** | Gerente de projetos, setor de TI | Confidencial | Semana de 09/11/2026 | Conversa informal | POD |
| **E2** | Analista administrativo | Confidencial | Nov/2026 | Relato coletado pelo POD | POD |
| **E3** | Assistente operacional | Confidencial | Nov/2026 | Relato coletado pelo POD | POD |
| **E4** | Analista de recursos internos | Confidencial | Nov/2026 | Relato coletado pelo POD | POD |
| **E5** | Analista de suporte interno | Confidencial | Nov/2026 | Relato coletado pelo POD | POD |

> Nomes e setores omitidos a pedido, para não expor os participantes.

### E1: Gerente de projetos de TI

> **Formato:** conversa informal, sem gravação nem roteiro estruturado. Registro feito pelo POD **de memória**. Os pontos que não foram abordados estão marcados como tal, em vez de preenchidos.

- **O que ele disse (paráfrase do POD):**
  - A área **tem processos que precisam ser mapeados**: existe uma demanda real e pendente de mapeamento.
  - Para ajudar, **a IA precisa ter uma visão dos processos**, ou seja, entender o contexto e o conjunto dos processos, não só gerar um desenho isolado.
- **Tempo para mapear / ferramenta atual:** não abordado.
- **Teste da descrição (bloco 4 do roteiro):** não realizado.

**Leitura do POD:**
- Reforça **P3** (a dor existe): há um passivo de processos a mapear.
- Reforça a **proposta de valor da base conectada**: o valor esperado da IA não é só gerar BPMN, é *ter visão* do conjunto. Isso sustenta os vínculos (US-05), a análise (US-06) e a busca (US-07), e é um sinal a favor de subir a prioridade da busca e da pergunta sobre a base (RF08).
- Não traz dado para **P1** nem para **P2**.

### E2: Analista administrativo · *solicitação de compras*

- **Como funciona hoje:** o pedido chega por e-mail ou mensagem; um responsável verifica a necessidade e encaminha para aprovação da gestão.
- **Dificuldades relatadas:** demora na aprovação; falta de acompanhamento das etapas; informações espalhadas entre e-mails e planilhas; retrabalho para localizar solicitações antigas.
- **Ponto-chave:** "nem sempre é possível identificar quem está responsável por cada etapa"; não há visão centralizada de pedidos aprovados, recusados ou pendentes.

### E3: Assistente operacional · *reembolso de despesas*

- **Como funciona hoje:** o funcionário preenche uma planilha e envia os comprovantes; um responsável confere manualmente e encaminha para aprovação; se houver erro, a solicitação volta para correção.
- **Dificuldades relatadas:** conferência manual de comprovantes; erros de preenchimento; reenvio para correção; falta de visibilidade do andamento.
- **Ponto-chave:** os funcionários precisam entrar em contato para descobrir em que etapa está o reembolso.

### E4: Analista de recursos internos · *integração de novos colaboradores*

- **Como funciona hoje:** várias pessoas executam atividades (documentos, cadastro, acessos, equipamentos), acompanhadas por mensagens e planilhas.
- **Dificuldades relatadas:** falta de padronização; dependência de comunicação manual; atrasos na liberação de acessos; dificuldade para acompanhar pendências.
- **Ponto-chave:** tarefas são esquecidas "porque não existe uma visão geral do processo"; há colaborador que começa sem todos os acessos.

### E5: Analista de suporte interno · *atendimento de solicitações de suporte*

- **Como funciona hoje:** os pedidos chegam por e-mail, mensagem ou contato direto; alguém registra manualmente, define a prioridade e encaminha.
- **Dificuldades relatadas:** vários canais de entrada; distribuição manual; falta de definição de responsáveis; dificuldade para identificar gargalos; ausência de indicadores.
- **Ponto-chave:** não há análise centralizada para saber quais problemas são mais frequentes e "quais atividades poderiam ser automatizadas".

## Síntese

| Premissa | E1 | E2 | E3 | E4 | E5 | Resultado |
|---|---|---|---|---|---|---|
| P1 descrição suficiente | — | ◐ | ◐ | ◐ | ◐ | ⚪ **Inconclusiva.** Todos descreveram o próprio processo em texto, com etapas, responsáveis e ferramentas, o que sugere viabilidade, mas a IA ainda não foi testada com esses textos |
| P2 edita em vez de refazer | — | — | — | — | — | ⚪ **Inconclusiva:** testar com o protótipo no checkpoint 03 |
| P3 a falta de processo mapeado é uma dor real | ✅ | ✅ | ✅ | ✅ | ✅ | 🟢 **Validada** (5 de 5) |
| P4 achar trabalho manual e automação é difícil | — | ✅ | ✅ | ✅ | ✅ | 🟢 **Validada** (4 de 5) |

✅ confirma · ◐ sinal indireto · — não abordado

**Tempo médio para mapear um processo hoje:** não foi medido em nenhum relato. A meta "≤ 50% do tempo" do [PRD](prd.md#6-métricas-de-sucesso) continua como hipótese.

### Padrões encontrados

1. **Ninguém sabe quem é o responsável por cada etapa** (E2, E4, E5). É a dor mais repetida e é exatamente o que o vínculo atividade → responsável (US-05) resolve.
2. **Falta visão geral do processo** (E1, E2, E4). O gestor falou em "a IA precisa ter uma visão dos processos" e o E4 disse "não existe uma visão geral do processo". As duas falas sustentam o diferencial da base conectada.
3. **Processo vivendo em e-mail, mensagem e planilha** (E2, E3, E4, E5). Confirma o problema do Lean Canvas: documentação fragmentada.
4. **Trabalho manual e retrabalho** (E2, E3, E5): conferência manual, encaminhamento manual, reenvio para correção. São candidatos diretos à análise de automação (US-06).

### Surpresa: parte da dor é de **execução**, não de documentação

E2, E3 e E5 querem **acompanhar em que etapa está cada solicitação** (status, pendências, indicadores). Isso é execução e monitoramento do processo (workflow), não mapeamento. O MVP não cobre isso, e o POD decidiu **não ampliar o escopo agora**:

- O MVP resolve a **causa** relatada: o processo não está definido nem tem responsáveis claros (padrões 1 e 2).
- O acompanhamento de execução vira **hipótese para depois do MVP**. O protótipo já tem telas próximas (Aprovações e indicadores do Dashboard).
- Risco anotado: se nas próximas entrevistas a dor de execução pesar mais que a de documentação, o MoSCoW precisa ser revisto.

### O que mudou no produto

| Descoberta | Mudança |
|---|---|
| Responsável indefinido em cada etapa (E2, E4, E5) | **US-05 confirmada como Must.** Novo item Should: destacar atividades **sem responsável** ("Quais processos estão sem responsável?") |
| Falta de visão geral (E1, E4) | Busca (US-07) segue como a primeira candidata a subir de prioridade |
| Trabalho manual relatado (E2, E3, E5) | US-06 confirmada; os exemplos reais viram critérios do eval |
| Os 4 processos relatados | **Compras, reembolso, onboarding e suporte** viram casos do eval em `/evals/` e roteiros de teste do protótipo |
| Demanda por acompanhamento de execução | Registrada como hipótese pós-MVP; não entra no MoSCoW agora |

### Citações

> "Temos processos que precisamos mapear, e a IA precisa ter uma visão dos processos." *(E1, gerente de projetos de TI, paráfrase)*

> "Nem sempre é possível identificar quem está responsável por cada etapa." *(E2, analista administrativo)*

> "Algumas tarefas acabam esquecidas ou atrasadas porque não existe uma visão geral do processo." *(E4, analista de recursos internos)*

### Próximos passos (checkpoint 03)
- [ ] Testar o protótipo com pelo menos 2 dos entrevistados, usando os processos que eles mesmos relataram (valida P1 e P2)
- [ ] Medir o tempo atual de mapeamento de um processo (calibra a meta do PRD)
- [ ] Perguntar diretamente o peso da dor de execução × documentação

## 4. O protótipo Fundamenta como artefato de discovery

> Fonte: repositório [sistema-fundamenta-front](https://github.com/limberjhonathan/sistema-fundamenta-front), um beta visual com dados de exemplo construído pelo PO entre out e nov/2026. Ele **não é evidência de que os usuários querem o produto**: é o instrumento para testar isso com eles.

### O que o protótipo já materializa

| Hipótese | Onde aparece no protótipo | Premissa |
|---|---|---|
| Descrever em texto é suficiente para gerar o fluxo | *Novo com IA*: etapas Básico → Material → Estratégia → Revisão | P1 |
| Documentos de apoio (POPs, manuais) melhoram a geração | *Novo com IA › Material*: upload de arquivos para a IA ler (adicionado em 16/11) | P1 |
| O usuário revisa e ajusta, em vez de redesenhar | *Modelagem*: canvas BPMN (`bpmn-js`), paleta, painel de propriedades e alternativas | P2 |
| Vincular responsáveis e sistemas dá valor ao fluxo | *Modelagem › Painel de propriedades* | P4 |
| A IA aponta gargalos e trabalho manual | *Dashboard do gestor › Análise de gargalos*; sugestões de automação na Modelagem | P4 |

### Achado de escopo

O protótipo cobre a **visão completa** (14 telas, incluindo aprovações, portal, assistente, permissões e cotas de IA). Confrontado com as premissas de maior risco, ele mostra que **só 2 telas testam diretamente a hipótese central**: *Novo com IA* e *Modelagem*. Isso fundamentou o recorte do [MoSCoW](moscow.md): as demais telas ficam como *Won't (agora)*.

### Limitação

A IA ainda não está integrada ao protótipo (dados de exemplo). Por isso, P1 e P2 só podem ser testadas de verdade quando a geração estiver ligada, ou com um BPMN preparado antes, como prevê o roteiro (bloco 4).

### Plano de teste com o protótipo *(checkpoint 03)*

> Roteiro completo, preparação, consentimento e modelos de registro: [teste-prototipo.md](teste-prototipo.md).

| Tarefa dada ao usuário | O que medir | Premissa |
|---|---|---|
| "Cadastre um processo que você conhece usando o *Novo com IA*" | Tempo, abandono, qualidade da descrição | P1 |
| "Ajuste o exemplo gerado pela IA como faria na sua empresa" | % de elementos mantidos; se tentou refazer do zero | P2 |
| "Indique quem faz cada etapa e em qual sistema" | Conclusão sem ajuda | P4 |

