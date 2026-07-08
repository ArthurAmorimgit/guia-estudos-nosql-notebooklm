# 🗄️ Caderno Temático: Fundamentos de Bancos de Dados NoSQL

## 🎯 Contexto e Objetivos
Este repositório foi desenvolvido como parte de um desafio prático na DIO para explorar o uso da Inteligência Artificial como uma ferramenta de aprendizagem ativa. O foco central do estudo é compreender os **Fundamentos de Bancos de Dados NoSQL (Not Only SQL)**, investigando quando e por que utilizar essas tecnologias em substituição ou complemento aos bancos de dados relacionais tradicionais.

O objetivo principal foi mapear a arquitetura NoSQL, diferenciar os principais tipos de modelagem de dados, entender as implicações do Teorema CAP em sistemas distribuídos e estruturar um guia prático de referência utilizando o **NotebookLM (Google)** como assistente de curadoria e organização de conhecimento.

## 📚 Curadoria de Fontes
Para garantir o rigor técnico e alimentar o NotebookLM com dados altamente precisos, foram selecionadas as seguintes 5 fontes de referência:

1. **AWS - O que é NoSQL?**  
   *Link:* [https://aws.amazon.com/pt/nosql/](https://aws.amazon.com/pt/nosql/)  
   *Contribuição:* Definição de conceitos de desempenho, escalabilidade horizontal e flexibilidade de esquemas para cargas de trabalho modernas.
2. **MongoDB - O que é NoSQL?**  
   *Link:* [https://www.mongodb.com/pt-br/resources/basics/databases/nosql-explained](https://www.mongodb.com/pt-br/resources/basics/databases/nosql-explained)  
   *Contribuição:* Panorama histórico, evolução das necessidades de dados no desenvolvimento de softwares modernos e as razões por trás da adoção do NoSQL.
3. **Medium (Nelson Miranda) - Entendendo o MongoDB: Uma introdução aos bancos de dados NoSQL**  
   *Link:* [https://medium.com/@nelson.miranda_40644/entendendo-o-mongodb-uma-introdução-aos-bancos-de-dados-nosql-c5850dd6cf6b](https://medium.com/@nelson.miranda_40644/entendendo-o-mongodb-uma-introdução-aos-bancos-de-dados-nosql-c5850dd6cf6b)  
   *Contribuição:* Visão prática de arquitetura baseada em documentos (BSON/JSON), agrupamento em coleções e vantagens na manipulação dinâmica de esquemas.
4. **IBM - O que é o Teorema CAP?**  
   *Link:* [https://www.ibm.com/br-pt/think/topics/cap-theorem](https://www.ibm.com/br-pt/think/topics/cap-theorem)  
   *Contribuição:* Fundamentação teórica indispensável sobre o trade-off entre Consistência, Disponibilidade e Tolerância a Partições em redes distribuídas.
5. **Redis - O que é NoSQL?**  
   *Link:* [https://redis.io/nosql/what-is-nosql/](https://redis-io.translate.goog/nosql/what-is-nosql/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc&_x_tr_hist=true)  
   *Contribuição:* Perspectiva técnica sobre o funcionamento e otimização de bancos de dados não-relacionais, com ênfase no alto desempenho e armazenamento em memória.

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
Durante o uso do NotebookLM, o maior desafio foi evitar respostas genéricas baseadas no conhecimento prévio geral da IA e forçá-la a analisar estritamente os artigos carregados. Veja a evolução dos testes:

* **Tentativa 1 (Resultado Superficial):**  
  * *Prompt:* `"Quais são as desvantagens do NoSQL?"`  
  * *Problema:* A IA listou pontos comuns da internet (como falta de profissionais), sem se aprofundar nas restrições distribuídas abordadas nos artigos técnicos.
* **Tentativa 2 (Ajuste e Refinamento com "Cicatriz" Corrigida):**  
  * *Prompt:* `"Atue como um Engenheiro de Dados Sênior. Cruzando as informações do artigo da IBM sobre o Teorema CAP e o guia da AWS, explique por que um banco NoSQL focado em alta disponibilidade (AP) sacrifica a consistência imediata em um cenário de falha de rede (partição)."`  
  * *Resultado (Sucesso):* A IA detalhou como a replicação assíncrona funciona nesses cenários, gerando uma resposta rica que conecta a teoria à prática de grandes provedores de nuvem.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📌 Resumos Estruturados (Síntese das Fontes)
* **Flexibilidade de Esquema (Schema-less):** Conforme destacado pela AWS e MongoDB, os bancos NoSQL eliminam a necessidade de tabelas rígidas pré-definidas. Os dados podem ser inseridos de forma livre (dinâmica), o que acelera o desenvolvimento de sistemas onde o formato do dado muda constantemente.
* **Escalabilidade Horizontal:** Diferente dos bancos SQL tradicionais (que exigem servidores cada vez mais caros para escalar verticalmente), o NoSQL é nativamente desenhado para escalar horizontalmente (adicionando servidores comuns em cluster), dividindo a carga de forma distribuída.
* **Os Modelos Principais Estudados:**
  1. *Documentos (Ex: MongoDB):* Armasena dados em estruturas parecidas com JSON/BSON, mapeando perfeitamente objetos de código para persistência (conforme explicado no Medium).
  2. *Chave-Valor (Ex: Redis):* O modelo mais simples e rápido, onde cada registro é um par único de chave e valor acessado em milissegundos, com alto foco em memória.
  3. *Família de Colunas e Grafos:* Soluções otimizadas para consultas massivas de leitura linear e relacionamentos complexos em rede, respectivamente.
* **O Limite Teórico (Teorema CAP - IBM):** Qualquer banco NoSQL distribuído está sujeito às regras do CAP. Diante de uma divisão de rede inevitável (Partição), os arquitetos precisam escolher se o sistema priorizará responder dados desatualizados temporariamente mas continuar online (Disponibilidade) ou bloquear requisições até que todos os servidores se sincronizem (Consistência).

### 📕 Glossário de Termos
* **BSON (Binary JSON):** Formato de serialização binária usado no MongoDB para estender o formato JSON, fornecendo maior velocidade e suporte a tipos de dados adicionais (mencionado na leitura do Medium).
* **Partição (Teorema CAP):** Uma quebra de comunicação ou atraso físico entre dois ou mais servidores dentro de um cluster distribuído.
* **Consistência Eventual:** Modelo onde o dado escrito em um nó não se reflete instantaneamente em todos os outros, mas há a garantia de que todos os nós se equalizarão após algum tempo se novas atualizações não ocorrerem.
* **Armazenamento em Memória (In-Memory):** Técnica fortemente associada ao Redis onde os dados ativos ficam na memória RAM para velocidade extrema, usando o disco apenas para persistência secundária.

### 🔄 Prompts Reutilizáveis para Revisão Futura
Insira estes comandos no seu NotebookLM para simulações e aprofundamento do tema:
1. `"Com base no artigo da IBM, crie um cenário de falha de mundo real em um e-commerce e me pergunte se eu deveria escolher uma arquitetura CP ou AP para lidar com o carrinho de compras."`
2. `"Analisando o texto do Medium e o da MongoDB, compare as vantagens de usar coleções no MongoDB em vez de tabelas tradicionais com JOINs em SQL."`
3. `"Gere um resumo em formato bullet-points destacando os principais casos de uso onde o banco Chave-Valor se sobressai, baseando-se estritamente no conteúdo extraído do site do Redis."`
