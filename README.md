# 📑 Engenharia de Prompts no NotebookLM: Guia de Renda Fixa

Este repositório contém a estrutura de um caderno temático desenvolvido no NotebookLM focado em **Renda Fixa (Selic e CDI)**. O objetivo é aplicar técnicas de engenharia de prompt para transformar a IA em um tutor de aprendizagem ativa.

---

## 🎯 Objetivos de Estudo
1. Compreender o mecanismo básico da Renda Fixa (como o dinheiro rende).
2. Diferenciar de forma clara os conceitos de **Taxa Selic** e **CDI**.
3. Entender a diferença prática entre investimentos **Prefixados** e **Pós-fixados**.
4. Desenvolver autonomia para analisar simulações básicas de rendimento (ex: descobrir o que significa um investimento render 100% ou 110% do CDI).

---

## 🛠️ Biblioteca de Prompts Reutilizáveis
*Copie e cole estes comandos no chat do NotebookLM após carregar as suas fontes (PDFs ou links).*

### 🚀 Prompt 1: Resumo Estruturado (Técnica: Divisão de Tarefas)
> **Contexto:** Você é um tutor acadêmico especialista em educação financeira e investimentos de Renda Fixa.
> **Instrução:** Com base exclusivamente nas fontes fornecidas neste caderno, crie um resumo estruturado sobre os conceitos iniciais de investimentos.
> **Divisão de Tarefa:**
> 1. Explique resumidamente o que é a Renda Fixa.
> 2. Detalhe a diferença prática entre um título Prefixado e um título Pós-fixado.
> 3. Explique como a Taxa Selic e o CDI influenciam o rendimento desses títulos.
> **Formato de Saída:** Organize a resposta usando títulos claros em Markdown (`##`), parágrafos curtos e objetivos. Use negrito para destacar termos essenciais.

### 🚀 Prompt 2: O Glossário Definitivo (Técnica: Few-shot Learning & Restrições)
> **Contexto:** Você é um dicionário financeiro focado em investidores iniciantes.
> **Instrução:** Extraia das fontes os principais termos técnicos e crie um glossário conceitual.
> **Exemplo (Few-shot):**
> *   **Liquidez:** É a velocidade e a facilidade com que você consegue transformar um investimento de volta em dinheiro na sua mão. Um título de "Liquidez Diária" permite o resgate no mesmo dia.
> **Restrições:** Defina apenas os termos que aparecem nas fontes (focado em termos como Selic, CDI, IPCA, Tesouro Direto, CDB). Limite cada definição a no máximo 3 frases simples e didáticas. Não utilize jargões matemáticos complexos.

### 🚀 Prompt 3: Simulador de Aprendizado (Técnica: Cadeia de Pensamento / Chain of Thought)
> **Instrução:** Com base no material de apoio, formule 3 perguntas inéditas de múltipla escolha para testar minha compreensão sobre o impacto do CDI e da Selic nos investimentos.
> **Diretriz (Chain of Thought):** Para cada pergunta criada, apresente as opções de A a D. Abaixo de cada uma, exiba o gabarito e detalhe o raciocínio passo a passo do porquê a alternativa correta está certa e por que as outras estão incorretas, ancorando-se estritamente nas fontes anexadas.

---

## 📖 Miniguia de Estudos (Resultado Esperado)

### 1. Resumo Estruturado: O Mecanismo da Renda Fixa
Na Renda Fixa, as regras de rendimento são definidas no momento da aplicação. É como um empréstimo: você empresta o seu capital para uma instituição (ao Governo no caso do Tesouro Direto, ou a um Banco no caso de um CDB) e, em tempo, recebe esse dinheiro de volta com o acréscimo de juros em uma data futura.

*   **Títulos Prefixados:** Você sabe exatamente a taxa de rentabilidade anual no dia em que investe (ex: 10% ao ano). O rendimento não muda, independentemente do cenário econômico.
*   **Títulos Pós-fixados:** O seu rendimento fica atrelado ao comportamento de um indicador financeiro (geralmente a Taxa Selic ou o CDI). Se o indicador sobe, seu dinheiro rende mais; se cai, o rendimento acompanha a queda.

### 2. Glossário de Termos Essenciais
*   **Taxa Selic:** É a taxa básica de juros da economia brasileira, definida pelo Banco Central. Ela serve como principal ferramenta para controlar a inflação e influencia todas as outras taxas de juros do país.
*   **CDI (Certificado de Depósito Interbancário):** É uma taxa de juros que os bancos cobram entre si ao emprestarem dinheiro de um dia para o outro. Na prática, ela anda colada à Taxa Selic e serve como o principal termômetro de rentabilidade para os investimentos de Renda Fixa privados.
