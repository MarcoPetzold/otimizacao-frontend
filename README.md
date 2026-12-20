# Otimização do front-end de um sistema interno

Estudo de caso de dezembro de 2026. O código é privado; aqui estão o ponto de partida, o que fiz em cada etapa e os números medidos.

## Resumo

- A soma do código das telas da minha área caiu **49%** (de 9.912 para 5.092 KB). A tela do funil caiu **85%**.
- As telas principais passaram a fazer **21% menos requisições por minuto** ao banco.
- **Nenhuma tela mudou de desenho** e **não houve migration de banco**.
- O trabalho foi feito em **6 etapas**, cada uma medida antes e depois e entregue separada.

## Resultado em números

| O que mudou | Antes | Depois | Diferença |
|---|---|---|---|
| Soma das telas da área | 9.912 KB | 5.092 KB | −49% |
| Funil | 1.264 KB | 195 KB | −85% |
| Oportunidades | 1.691 KB | 314 KB | −81% |
| Carteira e Leads | 1.301 KB | 324 KB | −75% |
| Uma tela leve (só a camada de dados fatiada) | 253 KB | 118 KB | −53% |
| Clique para abrir a ficha de uma empresa | 864 KB | 653 KB | −24% |
| Requisições por minuto nas telas principais | | | −21% (medido) |
| Bytes por leitura na tabela principal | 7,1 MB | 5,6 MB | −22% (estimado) |
| Maior arquivo dividido | 991 linhas | 486 linhas | −51% |
| Arquivos acima de 650 linhas | 19 | 16 | −3 |

Os tamanhos em KB são do código JavaScript que cada tela baixa, medido no pacote montado.

## Contexto

- **Sistema:** sistema interno de uma empresa do mercado financeiro, feito em casa por um time pequeno.
- **Stack:** React 19, TypeScript, Vite 8 (Rolldown), TanStack Router e TanStack Query, Tailwind v4 e Supabase (Postgres, PostgREST e Edge Functions).
- **Minha área:** sou o responsável pela área de Pessoa Jurídica, que reúne carteira de empresas, leads, funil, agenda de reuniões, abertura de conta e câmbio.
- **Tamanho:** o pacote inteiro do site tem cerca de 13,6 MB em cerca de 1.000 arquivos JS.

## Ponto de partida

- **Uma camada de dados num arquivo só:** um único arquivo de 3.848 linhas guardava todas as consultas da área e era importado por 125 arquivos. Qualquer tela que precisasse de uma consulta levava o arquivo inteiro.
- **A ficha da empresa vinha junto com as listas:** a ficha era carregada mesmo por quem só queria ver uma lista.
- **Leituras largas:** 20 listas buscavam todas as colunas das tabelas com `select('*')`.
- **Polling espalhado:** 45 constantes de intervalo de atualização estavam espalhadas em 43 arquivos.
- **Arquivos grandes:** 19 arquivos tinham mais de 650 linhas.

## As 6 etapas

### Etapa 0: linha de base e travas automáticas

**O que fiz:** antes de mexer em qualquer coisa, escrevi scripts que medem três coisas:
- o peso de cada tela, pelo grafo de imports;
- o tamanho de cada arquivo;
- as fronteiras entre módulos (quem pode importar quem).

Depois transformei essas medidas em **travas**: cada tela ganhou um orçamento de peso, e nenhum arquivo grande pode crescer. Se alguém piorar o que foi ganho, a verificação falha.

**Por que primeiro:** sem linha de base não dá para provar o ganho; sem trava o ganho se perde no próximo mês.

### Etapa 1: código morto

**O que fiz:** usei o grafo de imports para achar exports que nenhum arquivo importava, e removi.

**Por que antes de dividir:** cada linha morta removida é uma linha a menos para reorganizar na etapa seguinte.

### Etapa 2: fatiar a camada de dados

**O que fiz:** dividi o arquivo de 3.848 linhas em **39 módulos, um por assunto** e reapontei os **125 arquivos** que o importavam.

**Resultado:** cada tela passou a baixar só as consultas que usa. As telas leves ficaram de 17% a 53% menores; uma delas caiu de 253 para 118 KB.

### Etapa 3: ficha da empresa sob demanda

**O que fiz:** tirei a ficha da empresa do pacote das listas (code splitting).
- A ficha passou a carregar por `import()` dinâmico, com `Suspense` mostrando o carregamento.
- Para o clique continuar rápido, a ficha é **baixada antecipadamente no tempo ocioso do navegador**, depois que a lista já apareceu.

**Resultado:** foi a etapa de maior ganho.
- Carteira e Leads: 1.301 → 324 KB (−75%).
- Funil: 1.264 → 195 KB (−85%).
- Oportunidades: 1.691 → 314 KB (−81%).
- Soma das telas: 9.912 → 5.092 KB (−49%).

### Etapa 4: leitura enxuta do banco

**O que fiz:**
- **Colunas nomeadas:** as 20 listas trocaram `select('*')` por colunas nomeadas, escritas por um helper tipado. O TypeScript recusa coluna a mais ou a menos em relação ao que a tela usa.
- **Polling num lugar só:** as 45 constantes de intervalo, espalhadas em 43 arquivos, viraram um único módulo.
- **Intervalos revistos:** 10 leituras de cadastro passaram de 1 para 5 minutos de intervalo.

**Resultado:** −21% de requisições por minuto nas telas principais (medido) e cerca de −22% de bytes por leitura na tabela principal, de 7,1 para 5,6 MB (estimado).

### Etapa 5: arquivos grandes e o clique na ficha

**O que fiz:**
- **Ficha em partes:** três partes da ficha passaram a carregar só quando o usuário as abre.
- **Arquivos grandes divididos:** dividi cinco arquivos grandes **só mudando o código de endereço**, sem alterar nenhuma lógica, o que deixa a revisão simples.

**Resultado:**
- O clique numa empresa caiu de 864 para 653 KB (−24%).
- O maior arquivo foi de 991 para 486 linhas.
- Arquivos acima de 650 linhas caíram de 19 para 16.

## Como medi

- **Sempre no pacote montado** (`vite build`), nunca por estimativa. A única exceção, os bytes por leitura, está marcada como estimada na tabela.
- **Peso por tela:** soma do JavaScript que a rota precisa, seguindo o grafo de imports.
- **Requisições:** contadas por minuto nas telas principais, antes e depois da etapa 4.

## Como garanti que nada quebrou

- **Teste de mutação nas travas:** planto um defeito de propósito e confiro que a trava acusa. Foram 23 mutantes só na última etapa.
- **Teste de fumaça em Chrome headless:** importa todos os arquivos do pacote montado, na ordem de uso real, e falha se algum quebrar.
- **Cerca de 1.100 scripts de verificação** do repositório rodados antes e depois, comparando o resultado e o texto de saída de cada um.
- **`tsc`, lint e Prettier** em todos os arquivos tocados.
- **Duas branches por entrega:** uma correção direto na produção e uma gêmea na branch da semana. Antes de subir, simulei o merge futuro com `git merge-tree` para contar os conflitos.

## Como trabalhei

Conduzi o trabalho com um assistente de código por IA (Claude Code). Eu defini o plano, a ordem e as prioridades, e aprovei cada etapa antes da entrega.

## O que eu levo disso

- **Otimização sem número não conta.** Toda etapa começou e terminou com uma medição no pacote real.
- **Ganho sem trava se perde.** Os orçamentos de peso impedem que o código volte a engordar.
- **O maior ganho veio de carregar menos, não de escrever código mais rápido.** Tirar a ficha das listas foi a mudança que mais reduziu o peso das telas.
- **Etapas pequenas e separadas** deixam cada mudança fácil de revisar e de desfazer.

---

<details>
<summary><b>English version</b></summary>

# Front-end optimization of an internal system

Case study from December 2026. The code is private; this covers the starting point, what I did at each stage and the measured numbers.

## Summary

- The combined code of my area's screens dropped **49%** (from 9,912 to 5,092 KB). The sales funnel screen dropped **85%**.
- The main screens now make **21% fewer requests per minute** to the database.
- **No screen changed visually** and **no database migration was needed**.
- The work was done in **6 stages**, each measured before and after and shipped separately.

## Results

| What changed | Before | After | Difference |
|---|---|---|---|
| Combined screens in the area | 9,912 KB | 5,092 KB | −49% |
| Sales funnel | 1,264 KB | 195 KB | −85% |
| Opportunities | 1,691 KB | 314 KB | −81% |
| Portfolio and Leads | 1,301 KB | 324 KB | −75% |
| A light screen (data layer split only) | 253 KB | 118 KB | −53% |
| Click to open a company's record | 864 KB | 653 KB | −24% |
| Requests per minute on the main screens | | | −21% (measured) |
| Bytes per read on the main table | 7.1 MB | 5.6 MB | −22% (estimated) |
| Largest file split | 991 lines | 486 lines | −51% |
| Files over 650 lines | 19 | 16 | −3 |

KB sizes are the JavaScript each screen downloads, measured on the production build.

## Context

- **System:** an internal system for a financial services company, built in-house by a small team.
- **Stack:** React 19, TypeScript, Vite 8 (Rolldown), TanStack Router and TanStack Query, Tailwind v4 and Supabase (Postgres, PostgREST and Edge Functions).
- **My area:** I own the corporate clients area: company portfolio, leads, sales funnel, meeting scheduling, account opening and foreign exchange.
- **Size:** the whole site bundle is about 13.6 MB across about 1,000 JS files.

## Starting point

- **A single-file data layer:** one 3,848-line file held every query in the area and was imported by 125 files. Any screen that needed one query pulled in the whole file.
- **The company record shipped with the lists:** the record was loaded even by users who only wanted a list.
- **Wide reads:** 20 lists fetched every column with `select('*')`.
- **Scattered polling:** 45 refresh-interval constants were spread across 43 files.
- **Large files:** 19 files had more than 650 lines.

## The 6 stages

### Stage 0: baseline and automated guards

**What I did:** before changing anything, I wrote scripts that measure three things:
- the weight of each screen, through the import graph;
- the size of each file;
- module boundaries (who may import whom).

I then turned these measurements into **guards**: each screen got a size budget, and no large file is allowed to grow. If someone undoes a gain, the check fails.

**Why first:** without a baseline you can't prove the gain; without a guard the gain is lost the following month.

### Stage 1: dead code

**What I did:** I used the import graph to find exports no file imported, and removed them.

**Why before splitting:** every dead line removed is one less line to reorganize in the next stage.

### Stage 2: splitting the data layer

**What I did:** I split the 3,848-line file into **39 modules, one per topic** and repointed the **125 files** that imported it.

**Result:** each screen now downloads only the queries it uses. Light screens got 17% to 53% smaller; one went from 253 to 118 KB.

### Stage 3: the company record on demand

**What I did:** I moved the company record out of the lists' bundle (code splitting).
- The record now loads through a dynamic `import()`, with `Suspense` showing the loading state.
- To keep the click fast, the record is **prefetched during the browser's idle time**, after the list has rendered.

**Result:** this was the biggest win.
- Portfolio and Leads: 1,301 → 324 KB (−75%).
- Sales funnel: 1,264 → 195 KB (−85%).
- Opportunities: 1,691 → 314 KB (−81%).
- Combined screens: 9,912 → 5,092 KB (−49%).

### Stage 4: leaner database reads

**What I did:**
- **Named columns:** the 20 lists replaced `select('*')` with named columns, written through a typed helper. TypeScript rejects a column more or less than what the screen uses.
- **Polling in one place:** the 45 interval constants, spread across 43 files, became a single module.
- **Intervals reviewed:** 10 reference-data reads went from a 1-minute to a 5-minute interval.

**Result:** −21% requests per minute on the main screens (measured) and about −22% bytes per read on the main table, from 7.1 to 5.6 MB (estimated).

### Stage 5: large files and the record click

**What I did:**
- **Record in parts:** three parts of the company record now load only when the user opens them.
- **Large files split:** I split five large files **by moving code only**, without changing any logic, which keeps the review simple.

**Result:**
- Clicking a company dropped from 864 to 653 KB (−24%).
- The largest file went from 991 to 486 lines.
- Files over 650 lines dropped from 19 to 16.

## How I measured

- **Always on the production build** (`vite build`), never by estimate. The one exception, bytes per read, is marked as estimated in the table.
- **Weight per screen:** the sum of the JavaScript a route needs, following the import graph.
- **Requests:** counted per minute on the main screens, before and after stage 4.

## How I made sure nothing broke

- **Mutation testing on the guards:** I plant a defect on purpose and check that the guard catches it. 23 mutants in the last stage alone.
- **Smoke test in headless Chrome:** imports every file of the production build in real usage order, and fails if any breaks.
- **About 1,100 verification scripts** in the repository, run before and after, comparing each one's result and output text.
- **`tsc`, lint and Prettier** on every file touched.
- **Two branches per delivery:** a fix straight to production and a twin on the week's branch. Before pushing, I simulated the future merge with `git merge-tree` to count conflicts.

## How I worked

I led the work with an AI coding assistant (Claude Code). I set the plan, the order and the priorities, and approved each stage before delivery.

## Takeaways

- **Optimization without numbers doesn't count.** Every stage started and ended with a measurement on the real build.
- **A gain without a guard gets lost.** The size budgets keep the code from growing back.
- **The biggest win came from loading less, not from writing faster code.** Moving the record out of the lists cut screen weight more than any other change.
- **Small, separate stages** make each change easy to review and to roll back.

</details>
