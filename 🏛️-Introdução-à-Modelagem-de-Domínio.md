Nesta seção, damos os primeiros passos no estudo da Modelagem de Domínio, compreendendo seu papel essencial no desenvolvimento de sistemas e no entendimento de problemas do mundo real. O objetivo aqui é construir uma base sólida sobre o que é modelar, por que modelamos e como modelos podem ser utilizados para representar situações complexas de maneira estruturada e compreensível.

A modelagem de domínio não se limita à construção de diagramas — ela envolve observar, abstrair e comunicar aspectos relevantes de um domínio com clareza. Nesta introdução, discutimos os propósitos da modelagem e como ela se relaciona com os modelos computacionais e conceituais. As atividades abaixo foram propostas para estimular a reflexão e aplicar os conceitos iniciais:

# ⚖️ Propósitos da Modelagem 

## 🧩 Exemplos de Modelos Gerais 

**1 - Tente lembrar de modelos que você já tenha visto, usado e ou experimentado. Indique ao menos três mais relevantes.**
> Manequim, triângulo, imagem dos músculos humanos.

**2 - Comente brevemente seu propósito e utilidade.**
> Um manequim serve como modelo de um corpo para ajudar a imaginar como moldar roupas. Um triângulo representa um modelo de forma geométrica. Por fim, uma imagem dos músculos humanos simula como seria um corpo por dentro e serve como modelo para estudos.

**3 - Indique como tais modelos ajudaram a compreender com maior clareza os sistemas, processos ou conceitos envolvidos, destacando as vantagens e desvantagens dessas representações.**
> Os modelos apresentados ajudam a simplificar e entender melhor conceitos complexos, o manequim facilita a criação de roupas sem precisar de uma pessoa real, economiza tempo e material, mas não representa todas as variações corporais. Já o triângulo torna conceitos matemáticos mais claros é simples porém abstrato e pode ser difícil relacionar com o mundo real. A imagem dos músculos mostra a anatomia interna do corpo para estudos, permitindo uma visualização detalhada, entretanto, pode não representar todas as variações reais. Esses modelos são úteis porque destacam o essencial, mas sempre simplificam a realidade.

## 💻 Representando Modelos Computacionais 

**1 - Considerando um segundo algoritmo de ordenação (quick sort), revise o algoritmo e tente explica-lo usando diferentes perspectivas e representações:**

**a) Linguagem Natural:** 
> O quick sort funciona selecionando um elemento (chamado pivô) e dividindo o array de forma que todos os elementos menores que o pivô fiquem à sua esquerda, e todos os maiores à sua direita. Este processo é aplicado recursivamente às sublistas menores até que o array esteja completamente ordenado.

**b)Diagrama livres:**
> ![image](https://github.com/user-attachments/assets/f01a6d9b-75f9-429b-a92d-3af6fc329a9b)

**c)Pseudo-código ou código:** 
> Função quickSort(array, início, fim):
>     se início < fim:
>         índicePivo ← particionar(array, início, fim)
>         quickSort(array, início, índicePivo - 1)
>         quickSort(array, índicePivo + 1, fim)

> Função particionar(array, início, fim):
>     pivô ← array[fim]
>     i ← início - 1
>     para j de início até fim - 1:
>         se array[j] < pivô:
>             i ← i + 1
>             trocar array[i] com array[j]
>     trocar array[i + 1] com array[fim]
>     retornar i + 1

**d)Diagrama formal (UML, DFD)**

**2 - Compare as explicações dadas em cada perspectiva quanto a clareza e facilidade de entendimento, tipo de público alvo, curva de aprendizado necessária para criar e compreender, recursos disponíveis para representação e contexto de aplicação (quando seria utilizada?).**
> A explicação em linguagem natural é a mais fácil de entender, pois usa palavras simples e não exige conhecimento técnico. É ideal para iniciantes que estão começando a aprender sobre algoritmos.Os diagramas livres também são relativamente fáceis, já que apresentam o algoritmo de forma visual. São bons para quem tem perfil mais visual, mas exigem alguma interpretação do fluxo.O pseudocódigo é mais técnico, exigindo noções básicas de lógica de programação. Ele é intermediário: mais difícil que texto ou imagem, mas ainda acessível para estudantes da área.A representação em código já é mais difícil, pois exige conhecimento da linguagem de programação usada. É voltada a quem já tem prática com programação.Por fim, os diagramas formais (como UML e DFD) são os mais complexos. Exigem domínio de notações técnicas e são mais usados em contextos profissionais.

## 🧠 Por que Modelar?

**1 - Selecione ao menos três modelos entre os exemplos vistos anteriormente e comente sobre como se adequam aos propósitos da modelagem, considerando as finalidades de Entendimento, Comunicação, Análise, Projeto e Documentação.**
> O manequim é útil para o projeto de roupas e facilita a comunicação entre profissionais da moda, ao representar o corpo humano de forma prática. O triângulo contribui para o entendimento e análise de conceitos geométricos, sendo bastante usado no ensino. Já a imagem dos músculos humanos apoia o entendimento da anatomia e serve como forma de comunicação em contextos educacionais e científicos. Cada modelo foca em destacar aspectos relevantes da realidade para facilitar o aprendizado ou o desenvolvimento de soluções.

**2 - Sugira representações alternativas que poderiam melhorar ou complementar alguma falha ou fraqueza dessas representações.**
> Em vez de um manequim fixo, o uso de tabelas de medidas detalhadas e croquis técnicos pode oferecer mais flexibilidade e precisão para diferentes tipos de corpo. Para o triângulo, desenhos com régua e transferidor, ou até animações simples em vídeos didáticos, podem tornar o conceito mais palpável. No caso da imagem dos músculos, atlas anatômicos com recortes em camadas, livros com sobreposições transparentes ou vídeos explicativos são boas alternativas para explorar o corpo humano com mais profundidade, sem depender de recursos tecnológicos avançados.

## 🧮 Conceitos Básicos

**Reflita sobre o seu próprio modelo mental em relação ao funcionamento deste tipo de aplicação:**
**1. Considere um cenário de uso, desde o pedido até a efetivação da entrega. Tente descrever brevemente o seu entendimento.**

**2. Descreva:**

**a) Atores envolvidos na aplicação;**

**b) Produtos e artefatos produzidos e manipulados;**

**c) Ações e operações permitidas;**

**d) Os relacionamentos entre todos esses elementos.**

**3 - Com base nos exemplos vistos e nas reflexões anteriores, crie um diagrama ilustrativo que represente este modelo mental.**

**4 - Se possível, compare-o com o modelo criado por outro estudante. Identifique as similaridades e diferenças.**