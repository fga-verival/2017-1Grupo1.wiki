## Sumário

<sub>[1. Processo: Planejar](#1-processo-planejar)</sub><br>
<sub>[2. Processo: Preparar](#2-processo-preparar)</sub><br>
<sub>[3. Processo: Manter Requisitos](#3-processo-manter-requisitos)</sub><br>
<sub>[4. Processo: Manter Código-Fonte](#4-processo-manter-c%C3%B3digo-fonte)</sub><br>
<sub>[5. Processo: Rastrear](#5-processo-rastrear)</sub><br>
<sub>[6. Processo: Apresentar](#6-processo-apresentar)</sub><br>
<sub>[7. Papéis](#7-pap%C3%A9is)</sub><br>
<sub>[8. Artefatos](#8-artefatos)</sub><br>

## Siglas

| Siglas | Significado |
|--------|-------------|
| ER | Engenharia de Requisitos |
| ESW | Engenharia de _Software_ |
| GPP | Gestão de Projetos |
| GPP | Gestão de Portifólios e Projetos de _Software_ |
| MDS | Métodos de Desenvolvimento de _Software_ |
| RUP | _Rational Unified Process_ |
| UnB | Universidade de Brasília |
| V&V | Verificação & Validação de _Software_ |
| XP | _eXtreme Programming_ |

## Referências Bibliográficas

1. [Bartié, Alexandre. Garantia de Qualidade de _Software_. (2002) _Gulf Professional Publishing_](https://www.saraiva.com.br/garantia-de-qualidade-de-software-117097.html?pac_id=123134)
1. [Falbo, Ricardo A. Uma Ontologia de Qualidade de _Software_. (2014) Universidade Federal do Espírito Santo  (UFES)](https://www.researchgate.net/profile/Ricardo_Falbo/publication/238130316_Uma_Ontologia_de_Qualidade_de_Software/links/5499437c0cf2d6581aafe8f6.pdf)
1. [Murta, Leonardo G. P. Gerência de Configuração no Desenvolvimento Baseado em Componentes. (2006) Universidade Federal do Rio de Janeiro (UFRJ)](https://reuse.cos.ufrj.br/prometeus/publicacoes/odyssey-scm.pdf)
1. [Nardi, Julio C. & Falbo, Ricard A. Uma Ontologia de Requisitos de _Software_. (2006) Universidade Federal do Espírito Santo (UFES)](https://pdfs.semanticscholar.org/7b08/d64eedd591eaa58122f65c223540f6e66d37.pdf)
1. [Sayão, Miriam & Leite, Julio C. S. P. Rastreabilidade de Requisitos. (2005) Revista de Informática Teórica e Aplicada (RITA)](http://www-di.inf.puc-rio.br/~julio/rastreabilidade5.pdf)

# Processo - Doc&Code

O processo **Doc&Code** é uma solução de rastreabilidade entre requisitos e código-fonte para o contexto das disciplinas de GPP & MDS do curso de ESW da UnB. O presente processo é resultado de estudos e pesquisas acerca de V&V, ER, e GP durante a disciplina de V&V do curso de ESW da UnB, primeiro semestre de 2017.

Dentre as características do processo **Doc&Code**, destaca-se:

* **Conformidade** aos contextos preditivos, adaptativos e híbridos;
* **Facilidade** de execução e manutenção;
* **Eficiência** no que tange à rastreabilidade de requisitos e código-fonte.

A [Figura 1](imagens/doccode_macro.png) descreve o macro-processo Doc&Code, contemplado pelos seguintes processos:

1. [Planejar](#1-processo-planejar): Processo inicial do projeto/fase/iteração. Objetiva estabelecer os planos e diretrizes para a execução do processo **Doc&Code**;
1. [Preparar](#2-processo-preparar): Objetiva organizar o projeto/fase/iteração para a execução do processo **Doc&Code**;
1. [Manter Requisitos](#3-processo-manter-requisitos): Objetiva gerenciar a evolução dos requisitos no contexto do processo **Doc&Code**;
1. [Manter Código-Fonte](#4-processo-manter-código-fonte): Objetiva gerenciar a evolução do código-fonte no contexto do processo **Doc&Code**;
1. [Rastrear](#5-processo-rastrear): Objetiva gerar a rastreabilidade entre requisitos e código-fonte no contexto do processo **Doc&Code**;
1. [Artefatos](#6-processo-apresentar): Objetiva direcionar a apresentação da evolução do projeto no contexto do processo **Doc&Code**.

![Macro-Processo Doc&Code](imagens/doccode_macro.png)

> **Figura 1**: Macro-Processo Doc&Code.

## 1. Processo: Planejar

O processo planejar pode ser integrado à fase de elaboração do RUP, à atividade metodológica de planejamento do XP, ou em qualquer contexto que antecede o desenvolvimento de _software_ em um projeto. A [Figura 2](imagens/doccode_planejar.png) descreve o processo Planejar, contemplado pelas seguintes atividades:

1. [Definir Gerência de Qualidade](#11-atividade-definir-ger%C3%AAncia-de-qualidade): O [gerente de qualidade](#71-gerente-de-qualidade) estabelece diretrizes/processos/etapas de modo a garantir a qualidade do projeto em relação à requisitos e código-fonte;
1. [Aprovar Gerência de Qualidade](#12-atividade-aprovar-ger%C3%AAncia-de-qualidade): A [equipe](#72-equipe) realiza ajustes das diretrizes/processos/etapas para adequar aos interesses da [equipe](#72-equipe) e aprova os mesmos;
1. [Definir Metas de Qualidade do Projeto](#13-atividade-definir-metas-de-qualidade-do-projeto): A [equipe](#72-equipe) estabelece metas de qualidade do projeto em relação à requisitos e código-fonte. Tais metas servirão como limites mínimos para cada fase/iteração e/ou como requisitos essenciais para a entrega do produto final;
1. [Definir Metas de Qualidade da Iteração](#14-atividade-definir-metas-de-qualidade-da-itera%C3%A7%C3%A3o): A [equipe](#72-equipe) estabelece metas de qualidade específicas da fase/iteração do projeto. Tais metas servirão como requisitos essenciais de validação da evolução do produto durante a fase/iteração atual;
1. [Definir Responsabilidades](#15-atividade-definir-responsabilidades): A [equipe](#72-equipe) estabelece vínculo ao papel do Gerente de Qualidade à um ou mais integrantes, de modo a garantir a execução e manutenção do processo **Doc&Code** durante a fase/iteração atual;
1. [Manter Planejamento](#16-atividade-manter-planejamento): O planejamento realizado é documentado e mantido de acordo com o processo corrente do projeto pelo [gerente de qualidade](#71-gerente-de-qualidade).

![Processo: Planejar](imagens/doccode_planejar.png)

> **Figura 2**: Processo: Planejar.

### 1.1 Atividade: Definir Gerência de Qualidade

* **Descrição**: Definir Gerência de Qualidade envolve estabelecer diretrizes, processos e/ou etapas de modo que a realização dos mesmos assertem os requisitos de qualidade ao longo da evolução do projeto e produto. Desta forma, esta atividade permite definir como serão levantados e mantidos as características de qualidade do projeto e produto.
* **_Checklist_**:
	1. Como será levantado as características de qualidade do projeto?
	1. Como será mantido as características de qualidade do projeto?
	1. Como será levantado as características de qualidade do produto?
	1. Como será mantido as características de qualidade do produto?
	1. Quais são os requisitos de qualidade entre documentação e código?
	1. Qual é a gestão estratégica para cumprir os requisitos e características do projeto?
	1. Qual é a gestão estratégica para cumprir os requisitos e características do produto?
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Projeto foi iniciado **E** é o primeiro planejamento do projeto
* **Artefatos de Entrada**: Insumos de outros processos do projeto corrente
* **Artefatos de Saída**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade)
* **Pós-Condições**: Iniciar atividade [Aprovar Gerência de Qualidade](#12-atividade-aprovar-ger%C3%AAncia-de-qualidade)
* **Referências**: [Projeto Modelo - Guia de Gerência de Qualidade](https://github.com/DocAndCode/Modelo/wiki/Guia-de-Ger%C3%AAncia-de-Qualidade)

### 1.2 Atividade: Aprovar Gerência de Qualidade

* **Descrição**: A apresentação do Guia de Gerência de Qualidade e sua aprovação é uma atividade que deve ser realizada por todos os integrantes do projeto, de forma que o que foi definido e o que deve ser feito estão presentes no conhecimento coletivo da equipe. Desta forma, esta atividade permite compartilhar e fomentar a apropriação do processo à equipe.
* **_Checklist_**:
	1. O guia foi compreendido por todos?
	1. O guia foi adaptado de forma a garantir o aceite da equipe?
	1. O guia está acessível e compartilhável?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foi definida a gerência de qualidade do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade)
* **Artefatos de Saída**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade)
* **Pós-Condições**: Iniciar atividade [Definir Metas de Qualidade do Projeto](#13-atividade-definir-metas-de-qualidade-do-projeto)
* **Referências**: [Projeto Modelo - Evolução do Guia de Gerência de Qualidade](https://github.com/DocAndCode/Modelo/wiki/Evolu%C3%A7%C3%A3o-do-Guia-de-Ger%C3%AAncia-de-Qualidade)

### 1.3 Atividade: Definir Metas de Qualidade do Projeto

* **Descrição**: Sob posse do guia, são definidas as metas de qualidade do projeto. Em particular, são definidas as metas de conformidade entre requisitos e código-fonte que devem ser garantidas ao longo de todo o projeto.
* **_Checklist_**:
	1. Quais são as metas de qualidade do projeto?
	1. Quais são as metas de conformidade entre requisitos e código-fonte do projeto?
	1. As metas estão acessíveis e compartilháveis?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foi aprovada a gerência de qualidade do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade)
* **Artefatos de Saída**: [Metas de Qualidade do Projeto](#82-metas-do-projeto)
* **Pós-Condições**: Iniciar atividade [Definir Metas de Qualidade da Iteração](#14-atividade-definir-metas-de-qualidade-da-itera%C3%A7%C3%A3o)
* **Referências**: [Projeto Modelo - Metas](https://github.com/DocAndCode/Modelo/wiki/Metas)

### 1.4 Atividade: Definir Metas de Qualidade da Iteração

* **Descrição**: Sob posse do guia e das metas de qualidade do projeto, são definidas as metas de qualidade da fase/iteração. Em particular, são definidas as metas de conformidade entre requisitos e código-fonte que devem ser garantidas ao longo da fase/iteração.
* **_Checklist_**:
	1. Quais são as metas de qualidade da iteração?
	1. Quais são as metas de conformidade entre requisitos e código-fonte da iteração?
	1. As metas estão acessíveis e compartilháveis?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foram aprovadas as metas de qualidade do projeto **OU** Houve início do projeto e não é o primeiro planejamento do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Metas de Qualidade do Projeto](#82-metas-do-projeto)
* **Artefatos de Saída**: [Metas de Qualidade da Iteração](#83-metas-da-itera%C3%A7%C3%A3o)
* **Pós-Condições**: Iniciar atividade [Definir Responsabilidades](#15-atividade-definir-responsabilidades)
* **Referências**: [Projeto Modelo - Metas](https://github.com/DocAndCode/Modelo/wiki/Metas)

### 1.5 Atividade: Definir Responsabilidades

* **Descrição**: Uma vez definidas as metas, deve-se definir os responsáveis pela gerência de qualidade do projeto de modo que o desenvolvimento do projeto satisfaça tais metas.
* **_Checklist_**:
	1. Quem é ou quem são os responsáveis pela gerência de qualidade durante a fase/iteração atual?
	1. As responsabilidades estão acessíveis e compartilháveis?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foram aprovadas as metas de qualidade da iteração
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Metas de Qualidade do Projeto](#82-metas-do-projeto), [Metas de Qualidade da Iteração](#83-metas-da-itera%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Quadro de Responsabilidades](#84-quadro-de-responsabilidades)
* **Pós-Condições**: Iniciar atividade [Manter Planejamento](#16-atividade-manter-planejamento)
* **Referências**: [Projeto Modelo - Quadro de Responsabilidades](https://github.com/DocAndCode/Modelo/wiki/Quadro-de-Responsabilidades)

### 1.6 Atividade: Manter Planejamento

* **Descrição**: Artefatos são atualizados de acordo com a evolução do projeto;
* **_Checklist_**:
	1. Os artefatos evoluíram de acordo com o projeto?
	1. Os artefatos estão devidamente atualizados?
	1. Os artefatos estão acessíveis e compartilháveis?
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Foram aprovadas as responsabilidades da fase/iteração atual
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Metas de Qualidade do Projeto](#82-metas-do-projeto), [Metas de Qualidade da Iteração](#83-metas-da-itera%C3%A7%C3%A3o), [Quadro de Responsabilidades](#84-quadro-de-responsabilidades), insumos de outros processos do projeto corrente
* **Artefatos de Saída**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Metas de Qualidade do Projeto](#82-metas-do-projeto), [Metas de Qualidade da Iteração](#83-metas-da-itera%C3%A7%C3%A3o), [Quadro de Responsabilidades](QR), insumos de outros processos do projeto corrente
* **Pós-Condições**: Finalizar processo de planejamento
* **Referências**: [Projeto Modelo - Planejar](https://github.com/DocAndCode/Modelo/wiki/Planejar)

## 2. Processo: Preparar

O processo preparar pode ser integrado à fase de elaboração do RUP, à atividade metodológica de planejamento do XP, ou em qualquer contexto que antecede o desenvolvimento de _software_ em um projeto. A [Figura 3](imagens/doccode_preparar.png) descreve o processo Preparar, contemplado pelas seguintes atividades:

1. [Definir Ambiente do Projeto](#21-atividade-definir-ambiente-do-projeto): O [gerente de qualidade](#71-gerente-de-qualidade) define os itens de configuração do projeto na _baseline_ atual;
1. [Aprovar Ambiente do Projeto](#22-atividade-aprovar-ambiente-do-projeto): A [equipe](#72-equipe) realiza ajustes dos itens de configuração para adequar aos interesses da [equipe](#72-equipe) e aprova os mesmos;
1. [Preparar Dojô Doc&Code](#23-atividade-preparar-doj%C3%B4-doccode): O [gerente de qualidade](#71-gerente-de-qualidade) prepara e marca o Dojô para ensinar a execução do processo **Doc&Code** à equipe;
1. [Realizar Dojô Doc&Code](#24-atividade-realizar-doj%C3%B4-doccode): A [equipe](#72-equipe) realiza o Dojô para aprender a execução do processo **Doc&code**;
1. [Manter Ambiente do Projeto](#25-atividade-manter-ambiente-do-projeto): A preparação realizada é documentada e mantida de acordo com o processo corrente do projeto pelo [gerente de qualidade](#71-gerente-de-qualidade).

![Processo: Preparar](imagens/doccode_preparar.png)

> **Figura 3**: Processo: Preparar.

### 2.1 Atividade: Definir Ambiente do Projeto

* **Descrição**: Definir Ambiente do Projeto é uma atividade de Gestão de Configuração de _Software_ onde todos os itens de configuração do projeto são catalogados em seu estado atual em uma _baseline_.
* **_Checklist_**:
	1. Quais são os itens de configuração do projeto?
	1. Quais são os requisitos atuais? Aonde são mantidos?
	1. Defina os requisitos de desenvolvimento como _issues_.
	1. Qual é o estado do código-fonte atual? Aonde está sendo mantido?
	1. Mantenha o estado do código-fonte em um repositório git.
	1. A _baseline_ atual está acessível e compartilhável?
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Planejamento foi finalizado **E** é a primeira preparação do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), insumos de outros processos do projeto corrente
* **Artefatos de Saída**: [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Pós-Condições**: Iniciar atividades [Aprovar Ambiente do Projeto](#22-atividade-aprovar-ambiente-do-projeto) **E** [Preparar Dojô Doc&Code](#23-atividade-preparar-doj%C3%B4-doccode)
* **Referências**: [Projeto Modelo - _Baselines_](https://github.com/DocAndCode/Modelo/wiki/Baselines)

### 2.2 Atividade: Aprovar Ambiente do Projeto

* **Descrição**: A apresentação da _baseline_ atual do projeto e sua aprovação é uma atividade que deve ser realizada por todos os integrantes do projeto, de forma que o que foi definido estejam presentes no conhecimento coletivo da equipe. Desta forma, esta atividade permite compartilhar o estado atual do projeto à equipe.
* **_Checklist_**:
	1. A _baseline_ atual do projeto foi compreendido por todos?
	1. A _baseline_ atual foi adaptada de forma a garantir o aceite da equipe?
	1. A _baseline_ atual está acessível e compartilhável?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foi definido o ambiente do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Pós-Condições**: Iniciar atividade [Realizar Dojô Doc&Code](#24-atividade-realizar-doj%C3%B4-doccode)
* **Referências**: [Projeto Modelo - _Baselines_](https://github.com/DocAndCode/Modelo/wiki/Baselines)

### 2.3 Atividade: Preparar Dojô Doc&Code

* **Descrição**: Sob posse de um repositório com a _baseline_ atual do projeto, é realizado um _fork_ deste repositório para o Dojô Doc&Code. Os preparativos para o encontro são definidos e o próprio encontro marcado.
* **_Checklist_**:
	1. Os preparativos para o Dojô foram feitos?
	1. Foi marcado o Dojô com a equipe?
	1. Um _fork_ do repositório com a _baseline_ atual do projeto foi realizado e configurado para o contexto do Dojô?
	1. O Guia do Dojô está acessível e compartilhável?
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Foi definido o ambiente do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Guia Dojô de Doc&Code](#86-guia-doj%C3%B4-de-doccode)
* **Pós-Condições**: Iniciar atividade [Realizar Dojô Doc&Code](#24-atividade-realizar-doj%C3%B4-doccode)
* **Referências**: [Projeto Modelo - Guia Dojô](https://github.com/DocAndCode/Modelo/wiki/Guia-Doj%C3%B4)

### 2.4 Atividade: Realizar Dojô Doc&Code

* **Descrição**: É realizado o encontro Dojô com a equipe do projeto.
* **_Checklist_**:
	1. Houve quórum suficiente para o Dojô?
	1. O Dojô foi bem-sucedido? Isto é, todos os integrantes compreenderam como evoluir o sistema rastreando requisitos e código-fonte?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foi aprovado o ambiente do projeto **E** houve a preparação para o Dojô
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Guia Dojô de Doc&Code](#86-guia-doj%C3%B4-de-doccode)
* **Artefatos de Saída**: N/A
* **Pós-Condições**: Iniciar atividade [Manter Ambiente do Projeto](#24-atividade-realizar-doj%C3%B4-doccode)
* **Referências**: [Projeto Modelo - Guia Dojô](https://github.com/DocAndCode/Modelo/wiki/Guia-Doj%C3%B4)

### 2.5 Atividade: Manter Ambiente do Projeto

* **Descrição**: A _baseline_ é atualizada de acordo com a evolução do projeto.
* **_Checklist_**:
	1. A _baseline_ foi devidamente documentada?
	1. A _baseline_ atual foi devidamente organizada?
	1. As _baselines_ estão acessíveis e compartilháveis?
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Foi realizado o Dojô **OU** Houve término do planejamento e não é a primeira preparação do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Pós-Condições**: Finalizar processo de preparação
* **Referências**: [Projeto Modelo - _Baselines_](https://github.com/DocAndCode/Modelo/wiki/Baselines)

## 3. Processo: Manter Requisitos

O processo manter requisitos pode ser integrado às fases de construção e transição do RUP, à atividade metodológica de codificação do XP, ou em qualquer contexto que contempla o desenvolvimento de _software_ em um projeto. A [Figura 4](imagens/doccode_manter_requisitos.png) descreve o processo Manter Requisitos, contemplado pelas seguintes atividades:

1. [Gerenciar Mudanças de Requisitos](#31-atividade-gerenciar-mudan%C3%A7as-de-requisitos): O [gerente de qualidade](#71-gerente-de-qualidade) realiza inspeções diárias nos estados dos requisitos e propõe melhorias/correções de acordo com os resultados da inspeção;
1. [Atualizar Estados dos Requisitos](#32-atividade-atualizar-estados-dos-requisitos): A [equipe](#72-equipe) atualiza os requisitos diariamente, de acordo com o desenvolvimento;

![Processo: Manter Requisitos](imagens/doccode_manter_requisitos.png)

> **Figura 4**: Processo: Manter Requisitos.

### 3.1 Atividade: Gerenciar Mudanças de Requisitos

* **Descrição**: O principal objetivo desta atividade é garantir que a atualização dos requisitos ocorra conforme planejado. É uma atividade que provoca correções que devem ser realizadas de imediato pela equipe.
* **_Checklist_**:
	1. As atualizações estão ocorrendo conforme esperado? Se não, proponha correções imediatas.
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Houve início do desenvolvimento da fase/iteração
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Requisitos](#87-requisitos)
* **Pós-Condições**: Finalizar processo de manter requisitos
* **Referências**: [Projeto Modelo - Requisitos](https://github.com/DocAndCode/Modelo/issues?q=is%3Aissue+is%3Aclosed)

### 3.2 Atividade: Atualizar Estados dos Requisitos

* **Descrição**: Esta atividade é realizada toda vez que ocorre uma atualização do estado de um requisito durante o desenvolvimento na fase/iteração atual.
* **_Checklist_**:
	1. Houve mudança de estado de requisitos? Se sim, atualize os requisitos.
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Houve início do desenvolvimento da fase/iteração **E** Há requisitos em desenvolvimento **OU** Ainda há requisitos para serem finalizados
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Requisitos](#87-requisitos)
* **Pós-Condições**: Finalizar processo de manter requisitos
* **Referências**: [Projeto Modelo - Requisitos](https://github.com/DocAndCode/Modelo/issues?q=is%3Aissue+is%3Aclosed)

## 4. Processo: Manter Código-Fonte

O processo manter código-fonte pode ser integrado às fases de construção e transição do RUP, à atividade metodológica de codificação do XP, ou em qualquer contexto que contempla o desenvolvimento de _software_ em um projeto. A [Figura 5](imagens/doccode_manter_codigo_fonte.png) descreve o processo Manter Código-Fonte, contemplado pelas seguintes atividades:

1. [Gerenciar Mudanças de Código-Fonte](#41-atividade-gerenciar-mudan%C3%A7as-de-c%C3%B3digo-fonte): O [gerente de qualidade](#71-gerente-de-qualidade) realiza inspeções diárias nos estados dos _commits_ e propõe melhorias/correções de acordo com os resultados da inspeção;
1. [_Commitar_ com Referências aos Requisitos](#42-atividade-commitar-com-refer%C3%AAncias-aos-requisitos): A [equipe](#72-equipe) realiza _commits_ diariamente;

![Processo: Manter Código-Fonte](imagens/doccode_manter_codigo_fonte.png)

> **Figura 5**: Processo: Manter Código-Fonte.

### 4.1 Atividade: Gerenciar Mudanças de Código-Fonte

* **Descrição**: O principal objetivo desta atividade é garantir que a atualização do código-fonte ocorra conforme planejado. É uma atividade que provoca correções que devem ser realizadas de imediato pela equipe.
* **_Checklist_**:
	1. As atualizações estão ocorrendo conforme esperado? Se não, proponha correções imediatas.
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Houve início do desenvolvimento da fase/iteração
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Código-Fonte](#88-c%C3%B3digo-fonte)
* **Pós-Condições**: Finalizar processo de manter código-fonte
* **Referências**: [Projeto Modelo - Código-Fonte](https://github.com/DocAndCode/Modelo)

### 4.2 Atividade: _Commitar_ com Referências aos Requisitos

* **Descrição**: Esta atividade é realizada toda vez que ocorre uma atualização do estado do código-fonte durante o desenvolvimento na fase/iteração atual.
* **_Checklist_**:
	1. Houve mudança de estado do código-fonte? Se sim, atualize com um _commit_.
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Houve início do desenvolvimento da fase/iteração **E** Há requisitos em desenvolvimento **OU** Ainda há requisitos para serem finalizados
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Requisitos](#87-requisitos)
* **Pós-Condições**: Finalizar processo de manter código-fonte
* **Referências**: [Projeto Modelo - Requisitos](https://github.com/DocAndCode/Modelo/issues?q=is%3Aissue+is%3Aclosed)

## 5. Processo: Rastrear

O processo rastrear deve ser integrado ao fim de cada iteração de desenvolvimento de _software_ em um projeto. A [Figura 6](imagens/doccode_rastrear.png) descreve o processo Rastrear, contemplado pelas seguintes atividades:

1. [Preparar Requisitos](#51-atividade-preparar-requisitos): O [gerente de qualidade](#71-gerente-de-qualidade) organiza os requisitos para o uso da ferramenta de rastreio;
1. [Preparar Código-Fonte](#52-atividade-preparar-c%C3%B3digo-fonte): O [gerente de qualidade](#71-gerente-de-qualidade) organiza o código-fonte para o uso da ferramenta de rastreio;
1. [Utilizar Ferramenta de Rastreio](#53-atividade-utilizar-ferramenta-de-rastreio): O [gerente de qualidade](#71-gerente-de-qualidade) utiliza a ferramenta de ra#89-evolu%C3%A7%C3%A3o-de-requisitoseio, gerando documentos com a evolução dos requisitos;
1. [Atualizar Documentos](#54-atividade-atualizar-documentos): O [gerente de qualidade](#71-gerente-de-qualidade) atualiza os documentos de requisitos com informações relevantes.

![Processo: Rastrear](imagens/doccode_rastrear.png)

> **Figura 6**: Processo: Rastrear.

### 5.1 Atividade: Preparar Requisitos

* **Descrição**: Objetiva corrigir falhas nos requisitos antes do uso da ferramenta.
* **_Checklist_**:
	1. Os requisitos estão devidamente escritos?
	1. Os requisitos estão organizados no ambiente correto?
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Houve término do desenvolvimento da iteração
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Requisitos](#87-requisitos)
* **Pós-Condições**: Iniciar atividade [Preparar Código-Fonte](#52-atividade-preparar-c%C3%B3digo-fonte)
* **Referências**: [Projeto Modelo - Requisitos](https://github.com/DocAndCode/Modelo/issues?q=is%3Aissue+is%3Aclosed)

### 5.2 Atividade: Preparar Código-Fonte

* **Descrição**: Objetiva corrigir falhas nos _commits_ e no código-fonte antes do uso da ferramenta.
* **_Checklist_**:
	1. Os commits referenciam corretamente os requisitos?
	1. O código-fonte segue os padrões determinados?
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Os requisitos foram devidamente preparados
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Código-Fonte](#88-c%C3%B3digo-fonte)
* **Pós-Condições**: Iniciar atividade [Utilizar Ferramenta de Rastreio](#53-atividade-utilizar-ferramenta-de-rastreio)
* **Referências**: [Projeto Modelo - Código-Fonte](https://github.com/DocAndCode/Modelo)

### 5.3 Atividade: Utilizar Ferramenta de Rastreio

* **Descrição**: Através do uso da ferramenta de rastreio, é criado documentos-base com a evolução dos requisitos.
* **_Checklist_**:
	1. O repositório do projeto está no ambiente local?
	1. O repositório de documentação do projeto está no ambiente local?
	1. Ambos os repositórios estão em um mesmo diretório?
	1. Foi utilizado a ferramenta no diretório pai dos repositórios?
	1. Os arquivos gerados estão livre de falhas?
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: O código-fonte foi devidamente preparado
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Evolução dos Requisitos](#89-evolu%C3%A7%C3%A3o-de-requisitos)
* **Pós-Condições**: Iniciar atividade [Atualizar Documentos](#54-atividade-atualizar-documentos)
* **Referências**: [Projeto Modelo - Evolução dos Requisitos](https://github.com/DocAndCode/Modelo/wiki/Evolu%C3%A7%C3%A3o-dos-Requisitos)

### 5.4 Atividade: Atualizar Documentos

* **Descrição**: A evolução dos requisitos, e os próprios requisitos, são atualizados com informações adicionais.
* **_Checklist_**:
	1. A evolução dos requisitos está referenciado nos requisitos?
	1. Todas as informações dos requisitos estão contempladas na evolução dos requisitos?
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Foi utilizado a ferramenta de rastreio
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Requisitos](#87-requisitos)
* **Pós-Condições**: Finalizar processo de rastreio
* **Referências**: [Projeto Modelo - Requisitos](https://github.com/DocAndCode/Modelo/issues?q=is%3Aissue+is%3Aclosed)

## 6. Processo: Apresentar

O processo apresentar deve ser integrado ao fim de cada iteração de desenvolvimento de _software_ em um projeto. A [Figura 7](imagens/doccode_apresentar.png) descreve o processo Apresentar, contemplado pelas seguintes atividades:

1. [Organizar Apresentação](#61-atividade-organizar-apresenta%C3%A7%C3%A3o): A [equipe](#72-equipe) define como será apresentado a evolução do projeto;
1. [Preparar Apresentação](#62-atividade-preparar-apresenta%C3%A7%C3%A3o): A [equipe](#72-equipe) prepara a apresentação de evolução do projeto;
1. [Apresentar Evolução do Projeto](#63-atividade-apresentar-evolu%C3%A7%C3%A3o-do-projeto): A [equipe](#72-equipe) apresenta a evolução do projeto;
1. [Sumarizar _Feedbacks_](#64-atividade-sumarizar-feedbacks): A [equipe](#72-equipe) sumariza os _feedbacks_ de acordo com o processo de correções e melhorias do projeto.

![Processo: Apresentar](imagens/doccode_apresentar.png)

> **Figura 7**: Processo: Apresentar.

### 6.1 Atividade: Organizar Apresentação

* **Descrição**: A equipe, de acordo com o cronograma do projeto, organiza os papéis de cada integrante na apresentação.
* **_Checklist_**:
	1. A data da apresentação foi definida?
	1. Os contribuidores relacionaram o tempo necessário para apresentar a contribuição?
	1. As tarefas para a preparação da apresentação foram definidas?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: O rastreio foi finalizado
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o)
* **Artefatos de Saída**: Insumos para a preparação da apresentação
* **Pós-Condições**: Iniciar atividade [Preparar Apresentação](#62-atividade-preparar-apresenta%C3%A7%C3%A3o)
* **Referências**: [Projeto Modelo - Organização da Apresentação](https://github.com/DocAndCode/Modelo/wiki/Organiza%C3%A7%C3%A3o-da-Apresenta%C3%A7%C3%A3o)

### 6.2 Atividade: Preparar Apresentação

* **Descrição**: A equipe prepara a apresentação, de acordo com as tarefas definidas.
* **_Checklist_**:
	1. As tarefas definidas foram realizadas?
	1. O arquivo de apresentação foi feito?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foi organizado a apresentação
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o), insumos para a preparação da apresentação
* **Artefatos de Saída**: [Apresentação](#810-apresenta%C3%A7%C3%A3o)
* **Pós-Condições**: Iniciar atividade [Apresentar Evolução do Projeto](#63-atividade-apresentar-evolu%C3%A7%C3%A3o-do-projeto)
* **Referências**: [Projeto Modelo - Apresentação](https://github.com/DocAndCode/Modelo/wiki/Apresenta%C3%A7%C3%A3o)

### 6.3 Atividade: Apresentar Evolução do Projeto

* **Descrição**: A equipe apresenta a evolução do projeto.
* **_Checklist_**:
	1. A apresentação foi realizada?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foi preparado a apresentação
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o), [Apresentação](#810-apresenta%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Apresentação](#810-apresenta%C3%A7%C3%A3o)
* **Pós-Condições**: Iniciar atividade [Sumarizar _Feedbacks_](#64-atividade-sumarizar-feedbacks)
* **Referências**: [Projeto Modelo - Apresentação](https://github.com/DocAndCode/Modelo/wiki/Apresenta%C3%A7%C3%A3o)

### 6.4 Atividade: Sumarizar _Feedbacks_

* **Descrição**: Os _feedbacks_ são sumarizados e utilizados de acordo com o definido no projeto corrente.
* **_Checklist_**:
	1. Os _feedbacks_ foram registrados?
	1. A equipe levantou ações para contemplar os _feedbacks_?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foi apresentado a evolução do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Itens de Configuração](#85-itens-de-configura%C3%A7%C3%A3o), [Apresentação](#810-apresenta%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Feedbacks](#811-feedbacks)
* **Pós-Condições**: Encerrar processo de apresentação
* **Referências**: [Projeto Modelo - _Feedbacks_](https://github.com/DocAndCode/Modelo/wiki/Feedbacks)

## 7. Papéis

### 7.1 Gerente de Qualidade

Responsável por definir e manter o guia de gerência de qualidade do projeto. Suas atribuições incluem:
* Garantir que o guia seja utilizado corretamente;
* Garantir que o guia satisfaça o projeto;
* Garantir que os requisitos evoluam corretamente;
* Garantir que o código-fonte evolua corretamente;
* Inspecionar o projeto de modo a garantir a qualidade do mesmo.

### 7.2 Equipe

Integrantes do projeto que participam ativamente no processo **Doc&Code**. Suas atribuições incluem:
* Apoiar o Gerente de Qualidade;
* Garantir que o guia satisfaça o projeto;
* Manter requisitos;
* Manter código-fonte;
* Apresentar evolução do projeto.

## 8. Artefatos

### 8.1 Guia de Gerência de Qualidade

Conjunto de normas, diretrizes, tutoriais e instruções que são utilizadas para organizar a equipe e o projeto para a execução do **Doc&Code**.

* [Exemplo](https://github.com/DocAndCode/Modelo/wiki/Guia-de-Ger%C3%AAncia-de-Qualidade)

### 8.2 Metas do Projeto

Requisitos essenciais de qualidade do projeto. Podem ser definidos durante o processo **Doc&Code** ou extraídos de alguma atividade do processo corrente do projeto.

* [Exemplo](https://github.com/DocAndCode/Modelo/wiki/Metas)

### 8.3 Metas da Iteração

Requisitos essenciais de qualidade específicos da iteração. Podem ser definidos durante o processo **Doc&Code** ou extraídos de alguma atividade do processo corrente do projeto.

* [Exemplo](https://github.com/DocAndCode/Modelo/wiki/Metas)

### 8.4 Quadro de Responsabilidades

Formalização dos papéis de cada integrante da equipe. Pode ser criado exclusivamente para uso no processo **Doc&Code** ou em conformidade com o processo corrente do projeto.

* [Exemplo](https://github.com/DocAndCode/Modelo/wiki/Quadro-de-Responsabilidades)

### 8.5 Itens de Configuração

_Baselines_. Itens que definem um estado comum no projeto. Incluem:
* Código-Fonte;
* Requisitos;
* Documentos;
* Manuais;
* Identidade Visual;
* Organização do Projeto;
* Outros.

* [Exemplo](https://github.com/DocAndCode/Modelo/wiki/Baselines)

### 8.6 Guia Dojô de Doc&Code

Descrição de como deve ser realizado o Dojô de aprendizagem do processo **Doc&Code** no projeto.

* [Exemplo](https://github.com/DocAndCode/Modelo/wiki/Guia-Doj%C3%B4)

### 8.7 Requisitos

Descrição motriz de características, comportamentos e restrições do produto/sistema que será ou está sendo desenvolvido no projeto. Tal descrição é feita baseado na metodologia utilizada no projeto, e deve ser mantido de acordo com as restrições da ferramenta de rastreio.

* [Exemplo](https://github.com/DocAndCode/Modelo/issues?q=is%3Aissue+is%3Aclosed)

### 8.8 Código-Fonte

Arquivos do produto/sistema que está sendo desenvolvido no projeto e seus respectivos estados (_commits_). Deve ser mantido em um sistema de controle de versão.

* [Exemplo](https://github.com/DocAndCode/Modelo)

### 8.9 Evolução de Requisitos

Documentos criados pela ferramenta de rastreio com a evolução do código-fonte contemplado por cada requisito.

* [Exemplo](https://github.com/DocAndCode/Modelo/wiki/Evolu%C3%A7%C3%A3o-dos-Requisitos)

### 8.10 Apresentação

Arquivo criado com o objetivo de ser utilizado como apoio durante a apresentação da evolução do projeto. Pode ser, por exemplo, um `PDF`, _slides_ ou uma página na _web_.

* [Exemplo](https://github.com/DocAndCode/Modelo/wiki/Apresenta%C3%A7%C3%A3o)

### 8.11 _Feedbacks_

Registro de críticas que ocorreram após a apresentação da evolução do projeto. Tais críticas devem promover ações de correção, melhoria ou parabenizações, de acordo com a metodologia corrente do projeto.

* [Exemplo](https://github.com/DocAndCode/Modelo/wiki/Feedbacks)
