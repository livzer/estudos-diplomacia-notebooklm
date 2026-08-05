# 🌐 Estudos para Diplomacia com NotebookLM (`estudos-diplomacia-notebooklm`)

> Repositório criado como parte do desafio prático da **DIO (Digital Innovation One)** para demonstração de aprendizagem ativa, curadoria de fontes e engenharia de prompts aplicadas ao estudo preparatório para o **Concurso de Admissão à Carreira Diplomática (CACD)** utilizando o **NotebookLM**.

---

## 🎯 Contexto e Objetivos

O Concurso de Admissão à Carreira Diplomática (CACD) exige o domínio profundo de uma extensa carga conceitual e bibliográfica, abrangendo disciplinas como Política Internacional, História do Brasil, Direito Internacional Público, Economia e Línguas.

Este projeto tem como objetivo utilizar o **NotebookLM** como um assistente de estudo ativo para:
1. **Sintetizar e cruzar informações** de manuais acadêmicos, tratados e documentos oficiais da diplomacia brasileira.
2. **Otimizar a revisão conceitual** através da extração rápida de tópicos recorrentes na prova.
3. **Gerar resumos e materiais de fixação** orientados pelo edital, garantindo precisão e fidelidade às fontes selecionadas.

---

## 📚 Curadoria de Fontes

Para garantir a confiabilidade das análises geradas pela inteligência artificial, foram selecionadas **5 fontes abertas de referência oficial e acadêmica** para carregamento no NotebookLM:

1. **Manual do Candidato — Política Internacional (FUNAG)**  
   *Descrição:* Obra de referência editada pela Fundação Alexandre de Gusmão sobre a evolução da Política Externa Brasileira (PEB).  
   *Formato:* PDF / Texto aberto  
2. **Carta das Nações Unidas (1945)**  
   *Descrição:* Texto fundador do Direito Internacional Contemporâneo e estrutura do Sistema ONU.  
   *Formato:* Documento Oficial / Texto  
3. **Constituição da República Federativa do Brasil de 1988 — Artigo 4º**  
   *Descrição:* Dispositivo constitucional que rege os princípios das Relações Internacionais do Brasil.  
   *Formato:* Legislação / Texto  
4. **Manual do Candidato — História do Brasil (FUNAG)**  
   *Descrição:* Síntese histórica focada nos processos políticos, econômicos e diplomáticos desde o Império até a República.  
   *Formato:* PDF / Texto aberto  
5. **Convenção de Viena sobre o Direito dos Tratados (1969)**  
   *Descrição:* Norma central sobre a celebração, vigência, interpretação e nulidade de tratados internacionais.  
   *Formato:* Tratado Internacional / Texto  

---

## 💡 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Nesta seção, registramos as abordagens testadas, os desafios enfrentados na extração de respostas de qualidade e as adaptações na formulação de perguntas estratégicas.

### 🔍 Testes e Variações de Prompts

#### Teste 1: Síntese de Princípios Constitucionais
* **Prompt Inicial (Ingênuo):**  
  > *"O que o Brasil defende nas relações internacionais?"*  
  * **Resultado:** Resposta genérica e pouco útil para estilo de cobrança de banca examinadora (IADES/Cebraspe).
* **Prompt Otimizado (Estratégico):**  
  > *"Com base no Artigo 4º da CF/88 e no Manual de Política Internacional das fontes fornecidas, liste os 10 princípios orientadores das Relações Internacionais do Brasil. Para cada princípio, forneça uma breve explicação conceitual e um exemplo histórico de aplicação pela diplomacia brasileira."*  
  * **Resultado:** Resposta estruturada com precisão doutrinária e exemplos históricos (ex: autodeterminação dos povos e não intervenção).

#### Teste 2: Comparativo Teórico de Direito Internacional
* **Prompt Aplicado:**  
  > *"Compare os conceitos de 'Jus Cogens' e 'Rebus Sic Stantibus' presentes nas fontes de Direito Internacional. Estruture em formato de tabela comparativa com: Definição, Aplicação na Convenção de Viena e Exemplo."*  
  * **Resultado:** Excelente tabela comparativa, ideal para revisão rápida do Terceiro Anexo / discursivas do CACD.

---

### ⚠️ Troubleshooting & "Cicatrizes" (Lições Aprendidas)

| Desafio Encontrado | Causa Identificada | Solução Aplicada |
| :--- | :--- | :--- |
| **Respostas vagas ou generalistas** | Prompts abertos sem delimitação de escopo ou fonte específica. | Incluir comandos diretos exigindo fundamentação restrita aos documentos anexados. |
| **Mistura de termos jurídicos** | Fontes extensas com conceitos correlatos (ex: nulidade vs. cessação de tratados). | Solicitar tabelas comparativas explícitas com colunas de "Diferenças Fundamentais". |
| **Resumos longos demais** | Ausência de limite de extensão e formato no prompt. | Fixar limite de tópicos (*bullet points*) e pedir "visão síntese para revisão de prova". |

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📌 Resumo Estruturado: Evolução da Política Externa Brasileira (PEB)

* **Período Rio Branco (1902–1912):** Fixação de fronteiras por meios diplomáticos/arbitrais; alinhamento não escrito com os Estados Unidos (deslocamento do eixo Londres–Washington) e afirmação do prestígio internacional na América Latina.
* **Política Externa Independente - PEI (1961–1964):** Pragmatismo, busca por novos mercados, não alinhamento automático na Guerra Fria, defesa do desenvolvimento econômico e autodeterminação dos povos (Governos Jânio Quadros e João Goulart).
* **Pragmatismo Responsável e Ecumênico (1974–1979):** Reconhecimento de regimes de matrizes ideológicas diversas (ex: independência de Angola), universalização das relações diplomáticas e diversificação de parceiros energéticos/comerciais (Governo Geisel).

---

### 📚 Glossário de Conceitos Fundamentais

* **Ativo Diplomático:** Recurso reputacional, normativo ou histórico que fortalece a capacidade de negociação e mediação de um Estado no cenário internacional.
* **Jus Cogens:** Normas imperativas de Direito Internacional Geral aceitas pela comunidade internacional como um todo, das quais nenhuma derrogação é permitida (Art. 53 da Convenção de Viena de 1969).
* **Multilateralismo Recíproco:** Atuação em foros multilaterais (como ONU e OMC) buscando a construção de regras universais baseadas na cooperação e na igualdade soberana entre os Estados.
* **Soft Power:** Capacidade de influenciar o comportamento de outros atores internacionais por meio da atração cultural, valores políticos e diplomacia preventiva, em contraposição ao *Hard Power* (força militar/econômica).

---

### ⚙️ Prompts Reutilizáveis para Futuras Revisões

Copie e colha os prompts abaixo no NotebookLM para gerar novos materiais de estudo:

1. **Para Simulado de Questões Certo/Errado:**
   > *"Com base no texto da fonte [Nome do Documento], elabore 5 afirmações no estilo 'Certo ou Errado' sobre o tema [Inserir Tópico]. Ao final, apresente o gabarito comentado justificando cada item com trechos da fonte."*

2. **Para Mapeamento de Tese Discursiva:**
   > *"Identifique as 3 principais teses/argumentos apresentados pelo autor no texto [Nome do Documento] a respeito de [Tópico]. Resuma cada tese em até 3 frases, destacando palavras-chave úteis para redação de prova."*

3. **Para Criação de Flashcards:**
   > *"Extraia das fontes fornecidas 10 pares de Pergunta e Resposta curta sobre [Assunto]. Garanta que as respostas foquem na definição precisa dos termos e conceitos cobrados no CACD."*

---

## 🛠️ Tecnologias Utilizadas

* [Google NotebookLM](https://notebooklm.google.com/) — Aprendizagem ativa e síntese com IA
* [GitHub](https://github.com/) — Documentação e versionamento do portfólio
* [FUNAG](https://funag.gov.br/) — Fonte de consulta bibliográfica aberta

---
