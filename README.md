# 💰 Miniguia de Estudos — Educação Financeira Pessoal (NotebookLM)

Projeto desenvolvido para o desafio da **DIO**: usar o NotebookLM como ferramenta de aprendizagem ativa, construindo um Caderno Temático sobre um assunto financeiro introdutório, com curadoria de fontes, engenharia de prompts e um miniguia de estudo final.

---

## 🎯 Contexto e Objetivos

**Assunto escolhido:** Educação Financeira Pessoal — fundamentos de orçamento doméstico, poupança, uso do crédito e primeiros passos em investimentos.

**Por que esse tema?** É a base para qualquer decisão financeira mais avançada (investir, financiar um bem, planejar aposentadoria) e é um assunto com excelente material aberto e gratuito produzido por órgãos oficiais brasileiros (Banco Central e CVM), o que facilita a curadoria de fontes confiáveis.

**Objetivos de estudo:**
- Entender os conceitos centrais de orçamento pessoal (receitas, despesas, reserva de emergência).
- Compreender como funciona o crédito (juros, CET, endividamento) e como usá-lo de forma consciente.
- Diferenciar poupança de investimento e entender o papel da taxa Selic nesse contexto.
- Construir um vocabulário financeiro básico (glossário) para ler notícias e produtos financeiros com mais autonomia.
- Gerar um conjunto de prompts reutilizáveis para revisar o tema periodicamente no NotebookLM.

---

## 🗂️ Curadoria de Fontes

Fontes abertas (texto/PDF) selecionadas e carregadas no NotebookLM:

| # | Fonte | Instituição | Link |
|---|-------|-------------|------|
| 1 | Caderno de Educação Financeira — Gestão de Finanças Pessoais | Banco Central do Brasil (BCB) | [PDF](https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Cuidando_do_seu_dinheiro_Gestao_de_Financas_Pessoais/caderno_cidadania_financeira.pdf) |
| 2 | Glossário Simplificado de Termos Financeiros | Banco Central do Brasil (BCB) | [PDF](https://www.bcb.gov.br/pre/pef/port/glossario_cidadania_financeira.pdf) |
| 3 | Portal do Investidor — Publicações Educacionais | CVM / Governo Federal | [Página](https://www.gov.br/investidor/pt-br/educacional/publicacoes-educacionais/livros-cvm) |
| 4 | Cadernos e Guias do Investidor | CVM | [Página](https://conteudo.cvm.gov.br/menu/investidor/publicacoes/cadernos_guias.html) |
| 5 | O que é cidadania financeira? Definição, papel dos atores e possíveis ações | Banco Central do Brasil (BCB) | [PDF](https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Informacoes_gerais/conceito_cidadania_financeira.pdf) |

> **Critério de curadoria:** priorizei fontes institucionais/oficiais (BCB e CVM), gratuitas, em português, com linguagem acessível para quem está começando — evitando conteúdo de corretoras ou influenciadores, que costuma ter viés comercial.

---

## ✅ Validação da Curadoria (resumo automático do NotebookLM)

Ao carregar as 5 fontes, pedi ao NotebookLM um resumo geral do notebook para checar se a curadoria fazia sentido antes de começar os testes de prompt. Resposta real, sobre a fonte 2 (Glossário Simplificado de Termos Financeiros):

> *"Este Glossário Simplificado de Termos Financeiros, publicado pelo Banco Central do Brasil em 2013, funciona como uma ferramenta de educação financeira para o cidadão. O documento apresenta definições didáticas de mais de cem termos, siglas e expressões comuns ao mercado financeiro, utilizando uma linguagem acessível e cotidiana. Seu conteúdo abrange conceitos essenciais como crédito, investimentos, consórcios e tarifas bancárias, oferecendo exemplos práticos de uso para cada verbete. O objetivo central da obra é promover a autonomia do consumidor, auxiliando-o a compreender melhor os produtos e serviços bancários para tomar decisões mais seguras. Embora esclarecedor, o material ressalta que suas definições simplificadas não substituem normas legais ou regulamentações oficiais vigentes."*

**Por que isso importa:** o resumo confirmou que a fonte tem exatamente o escopo esperado (glossário prático, com exemplos de uso) e já sinalizou uma limitação relevante — as definições são simplificadas e não substituem normas oficiais. Isso me ajudou a calibrar os prompts seguintes para pedir sempre a citação da fonte, já que o próprio material se declara não normativo.

---

## 🧪 Engenharia de Prompts e "Cicatrizes"

Aqui documento as perguntas estratégicas que usei no NotebookLM, variações testadas e as dificuldades encontradas no caminho.

### Prompt 1 — Mapeamento inicial do conteúdo
**Prompt usado:**
> "Com base nas fontes carregadas, liste os 5 conceitos mais importantes sobre gestão de finanças pessoais, em ordem de prioridade para quem nunca estudou o assunto."

**Resultado:** Boa resposta inicial, mas genérica — listou conceitos meio óbvios (orçamento, poupança) sem aprofundar a relação entre eles.

**Ajuste (variação 2):**
> "Com base nas fontes carregadas, explique a relação entre orçamento pessoal, reserva de emergência e uso do crédito — mostrando por que a ordem de prioridade importa."

**Resultado:** Resposta bem mais estruturada e citando diretamente o Caderno do BCB. **Aprendizado:** pedir *relação entre conceitos* gera respostas mais ricas do que pedir listas soltas.

---

### Prompt 2 — Diferenciação de conceitos parecidos
**Prompt usado:**
> "Qual a diferença entre poupança e investimento, segundo as fontes? Dê um exemplo prático de cada."

**Dificuldade encontrada:** a primeira resposta misturou "poupança" (o hábito) com "Caderneta de Poupança" (o produto financeiro específico) — ambiguidade típica do português.

**Correção:**
> "Diferencie: (a) poupança como hábito financeiro, (b) Caderneta de Poupança como produto de investimento. Use apenas as fontes carregadas e cite de qual documento vem cada definição."

**Resultado:** resposta precisa, com a origem de cada definição indicada. **Aprendizado:** quando um termo tem duplo sentido, é melhor desambiguar explicitamente no prompt em vez de confiar que a IA vai perceber sozinha.

---

### Prompt 3 — Geração de glossário
**Prompt usado:**
> "Crie um glossário com 10 termos financeiros essenciais presentes nas fontes, com definição em linguagem simples (máximo 2 linhas por termo)."

**Resultado:** ótimo aproveitamento do Glossário Simplificado do BCB, já que essa é a fonte "nativa" para esse tipo de pedido. **Observação:** quando a fonte já tem o formato pronto (glossário), o NotebookLM praticamente cura e organiza — o ganho está mais na síntese do que na criação.

---

### Prompt 4 — Teste de "raciocínio aplicado"
**Prompt usado:**
> "Se uma pessoa recebe R$ 3.000 por mês e não tem reserva de emergência, qual seria, segundo as fontes, a ordem de prioridade das primeiras decisões financeiras que ela deveria tomar?"

**Dificuldade:** na primeira tentativa a resposta saiu **genérica demais**, parecendo conselho de senso comum e não algo embasado nas fontes.

**Correção:**
> "Responda à pergunta anterior citando explicitamente qual trecho/capítulo de qual fonte embasa cada passo da ordem de prioridade sugerida."

**Resultado:** forçar a citação da fonte reduziu a "alucinação de bom senso" e trouxe uma resposta mais rastreável. **Aprendizado principal do projeto:** sempre que uma resposta parecer "genérica", pedir citação explícita da fonte é o melhor teste de qualidade.

---

## 📘 Miniguia de Estudo (Entrega Final)

### 🔹 Resumo Estruturado

**1. Orçamento pessoal**
Ferramenta de registro de receitas e despesas que permite enxergar para onde o dinheiro está indo e evitar gastar mais do que se ganha. É o primeiro passo antes de qualquer decisão de crédito ou investimento.

**2. Reserva de emergência**
Valor guardado com alta liquidez (fácil de resgatar) para cobrir imprevistos (perda de renda, despesas médicas, etc.), evitando que a pessoa precise recorrer a crédito caro em momentos de aperto.

**3. Crédito consciente**
Uso do crédito (cartão, empréstimo, financiamento) exige entender juros e o Custo Efetivo Total (CET). Crédito não é "dinheiro extra" — é dívida futura, e deve ser avaliado pelo impacto no orçamento dos próximos meses.

**4. Poupança x Investimento**
Poupar é o hábito de guardar parte da renda; investir é aplicar esse valor guardado em produtos financeiros (Caderneta de Poupança, Tesouro Direto, fundos, ações, etc.) buscando rentabilidade. Nem toda poupança é investimento eficiente — a Caderneta de Poupança, por exemplo, costuma render menos que outras opções de baixo risco.

**5. Perfil de investidor**
Antes de investir, é importante entender o próprio perfil de risco (conservador, moderado, arrojado), pois não existe "melhor investimento" universal — existe o mais adequado a cada objetivo e tolerância a risco.

---

### 🔹 Glossário

| Termo | Definição simples |
|---|---|
| **Orçamento doméstico** | Planejamento de receitas e despesas de um período (geralmente mensal). |
| **Reserva de emergência** | Valor guardado para imprevistos, com fácil acesso (alta liquidez). |
| **CET (Custo Efetivo Total)** | Todos os custos de uma operação de crédito somados (juros + taxas + tarifas). |
| **Selic** | Taxa básica de juros da economia brasileira, usada como referência para outras taxas. |
| **Caderneta de Poupança** | Produto de investimento tradicional, com liquidez diária e rentabilidade atrelada à Selic/TR. |
| **Liquidez** | Facilidade e velocidade para transformar um investimento em dinheiro disponível. |
| **Perfil de investidor** | Classificação da tolerância a risco de quem investe (conservador, moderado, arrojado). |
| **Inadimplência** | Situação de não pagamento de uma dívida na data combinada. |
| **Juros compostos** | Juros calculados sobre o valor original mais os juros já acumulados. |
| **Consumo consciente** | Prática de consumir de forma planejada, evitando compras por impulso. |

---

### 🔹 Prompts Reutilizáveis (para futuras revisões)

1. "Resuma em até 5 bullet points o capítulo sobre [tema] presente nas fontes."

2. "Crie 5 perguntas de revisão (estilo quiz) sobre [conceito], baseadas apenas nas fontes carregadas."

3. "Explique [termo financeiro] como se eu tivesse acabado de começar a estudar
   o assunto, citando a fonte de onde veio a definição."

4. "Compare os conceitos de [conceito A] e [conceito B] segundo as fontes,
   destacando em que situação prática cada um se aplica."

5. "Com base nas fontes, monte um checklist de decisões financeiras
   em ordem de prioridade para a situação: [descrever situação hipotética]."

6. "Se uma resposta anterior pareceu genérica, refaça citando explicitamente
   o trecho ou capítulo da fonte que embasa cada afirmação."

---

## 🚀 Como usar este repositório

1. Baixe/acesse as fontes listadas na seção **Curadoria de Fontes**.
2. Faça upload delas em um novo Notebook no [NotebookLM](https://notebooklm.google.com/).
3. Use os **Prompts Reutilizáveis** para revisar o conteúdo periodicamente.
4. Sinta-se à vontade para adaptar este miniguia para outros temas financeiros (ex: previdência, tributação de investimentos, mercado de capitais).

---

## 📄 Licença

Este material é de uso educacional, produzido para o desafio de projeto da [DIO](https://www.dio.me/). As fontes citadas pertencem às respectivas instituições (Banco Central do Brasil e CVM) e são de acesso público e gratuito.
