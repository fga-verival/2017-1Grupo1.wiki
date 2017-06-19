## Contexto da Aplicação

O **Banco de Perfis** é um sistema projetado em analogia a um banco de talentos, isto é, um banco que possui informações de pessoas com certas capacidades para melhor visibilidade das capacidades que certa instituição possui entre seus integrantes. 

Esse sistema é adaptado para as diretrizes e necessidades do Ministério da Ciência, Tecnologia, Inovações e Comunicações (MCTIC) no escopo de gestão de conhecimento. Tal gestão é definida através de um macro-processo iterativo chamado **utilização do conhecimento**, este, composto por cinco processos interdependentes. O macro-processo pode ser visto na íntegra na [figura 1](resources/modelo_gc.png).

![Macro-processo de GC](resources/modelo_gc.png)
`Figura 1 - Macro-processo utilização do conhecimento.`

O Banco de Perfis participa diretamente em duas atividades de dois processos distintos. O primeiro é contemplado no processo de **auditoria**, na atividade **buscar no banco de competências perfis que possuem esta competência**. O processo e a atividade correspondente podem ser vistos na [figura 2](resources/modelo_gc_auditoria.png). O segundo é contemplado no processo de **aquisição**, na atividade **atualizar banco de competências**. O processo e a atividade correspondente podem ser vistos na [figura 3](resources/modelo_gc_aquisicao.png).

![Processo de Auditoria](resources/modelo_gc_auditoria.png)
`Figura 2 - Processo de auditoria.`

![Processo de Aquisição](resources/modelo_gc_aquisicao.png)
`Figura 3 - Processo de aquisição.`

## Objetivos da Aplicação

Com a mentalidade do banco de perfil em mente são definidos os seguintes objetivos para a plataforma:

* **O1**: Relacionar **competências** de um **perfil** de **colaboradores** associados à um **contrato**;
* **O2**: Apoiar o modelo de Gestão do Conhecimento durante a fase de Auditoria.

## Visão geral da Aplicação

Na figura a seguir, os modulos da aplicação estão todos representados.
![](resources/app-mindmap.png)

Como podemos analisar da imagem acima, a aplicação é composta por 6(seis) grandes módulos. São eles:

* Manter Perfis
* Manter Contratos
* Manter Competências
* Manter Documentos
* Manter Colaboradores
* Realizar Login

## Funcionalidade selecionada

Para o desenvolvimento do plano de teste, foi selecionado o módulo de *Contratos*.

### Descrição da entidade selecionada

Acordo formal entre o Ministério e terceiros, nas quais formalizam competências e perfis.

No código-fonte do projeto, contrato é descrito na classe Contract.

#### Atributos

#### Identificador Único

* **Descrição**: Valor incremental que identifica a entidade no sistema
* **Nome no Código-Fonte**: `id`
* **Tipo**: Número inteiro positivo
* **Regras de Negócio**:
	1. Deve ser um campo inalterável;
	1. Deve partir do valor 1, para a primeira entidade criada;
	1. Para cada entidade seguinte, o valor associado deve ser o valor da entidade anterior acrescido em 1.

#### Nome

* **Descrição**: O nome do contrato
* **Nome no Código-Fonte**: `name`
* **Tipo**: Texto
* **Regras de Negócio**:
	1. Deve ser um campo obrigatório;
	1. Pode conter qualquer tipo de caractere;
	1. Espaços contínuos devem ser convertidos para um espaço simples;
		* **Exemplo Válido**
		```
		Entrada: Contrato    de logística de TI
		Tratamento: Contrato de logística de TI
		```
	1. Devem ser desconsiderados espaços após o último caractere diferente de espaço;
		* **Exemplo Válido**
		```
		Entrada: Contrato de logística de TI      << FIM
		Tratamento: Contrato de logística de TI<< FIM
		```
	1. Devem ser desconsiderados espaços antes do primeiro caractere diferente de espaço;
		* **Exemplo Válido**
		```
		Entrada: Começo >>    Contrato de logística de TI
		Tratamento: Começo >>Contrato de logística de TI
		```
	1. Deve possuir tamanho mínimo de 3 caracteres, desconsiderando espaços;
		* **Exemplo Válido**
		```
		CLTI
		```
		* **Exemplo Inválido**
		```
		TI
		```
		* **Exemplo Inválido**
		```
		T I
		```
	1. Deve possuir tamanho máximo de 200 caracteres.

#### Descrição

* **Descrição**: Resumo acerca do contrato
* **Nome no Código-Fonte**: `description`
* **Tipo**: Texto
* **Regras de Negócio**:
	1. Deve ser um campo opcional;
	1. Pode conter qualquer tipo de caractere;
	1. Espaços contínuos devem ser convertidos para um espaço simples;
		* **Exemplo Válido**
		```
		Entrada: Contrato    de logística de TI
		Tratamento: Contrato de logística de TI
		```
	1. Devem ser desconsiderados espaços após o último caractere diferente de espaço;
		* **Exemplo Válido**
		```
		Entrada: Contrato de logística de TI      << FIM
		Tratamento: Contrato de logística de TI<< FIM
		```
	1. Devem ser desconsiderados espaços antes do primeiro caractere diferente de espaço;
		* **Exemplo Válido**
		```
		Entrada: Começo >>    Contrato de logística de TI
		Tratamento: Começo >>Contrato de logística de TI
		```
	1. Deve possuir tamanho mínimo de 3 caracteres, desconsiderando espaços;
		* **Exemplo Válido**
		```
		CLTI
		```
		* **Exemplo Inválido**
		```
		TI
		```
		* **Exemplo Inválido**
		```
		T I
		```
	1. Deve possuir tamanho máximo de 250 caracteres.

#### Nome do Supervisor

* **Descrição**: Nome do responsável pelas informações fornecidas acerca do contrato
* **Nome no Código-Fonte**: `supervisorName`
* **Tipo**: Texto
* **Regras de Negócio**:
	1. Deve ser um campo obrigatório;
	1. Deve conter apenas caracteres alfabéticos e espaço;
		* **Exemplo Válido**
		```
		Dom Pedro I
		```
		* **Exemplo Inválido**
		```
		Dom Pedro 1º
		```
		* **Exemplo Inválido**
		```
		Neymar Jr.
		```
	1. Espaços contínuos devem ser convertidos para um espaço simples;
		* **Exemplo Válido**
		```
		Entrada: Ana    Beatriz
		Tratamento: Ana Beatriz
		```
	1. Devem ser desconsiderados espaços após o último caractere alfabético;
		* **Exemplo Válido**
		```
		Entrada: Ana Beatriz      << FIM
		Tratamento: Ana Beatriz<< FIM
		```
	1. Devem ser desconsiderados espaços antes do primeiro caractere alfabético;
		* **Exemplo Válido**
		```
		Entrada: Começo >>    José Aldo
		Tratamento: Começo >>José Aldo
		```
	1. Deve possuir tamanho mínimo de 3 caracteres alfabéticos;
		* **Exemplo Válido**
		```
		Ana
		```
		* **Exemplo Inválido**
		```
		Gê
		```
		* **Exemplo Inválido**
		```
		A a
		```
	1. Deve possuir tamanho máximo de 100 caracteres.

#### Competências

* **Descrição**: Lista de competências exclusivas do contrato
* **Nome no Código-Fonte**: `competencies`
* **Tipo**: Lista de Competências
* **Regras de Negócio**:
	1. Deve ser um campo opcional;
	1. Deve ser inicializado vazio.

#### Perfis

* **Descrição**: Lista de perfis exclusivas do contrato
* **Nome no Código-Fonte**: `profiles`
* **Tipo**: Lista de Perfis
* **Regras de Negócio**:
	1. Deve ser um campo opcional;
	1. Deve ser inicializado vazio;

#### Documentos

* **Descrição**: Lista de arquivos do contrato
* **Nome no Código-Fonte**: `documents`
* **Tipo**: Lista de Documentos
* **Regras de Negócio**:
	1. Deve ser um campo opcional;
	1. Deve ser inicializado vazio;
	1. Deve armazenar arquivos apenas no formato PDF.

### Regras de Negócio

1. Entidade só pode ser removida se atributos Perfis e Competências forem nulos;
1. Entidade, ao ser removida, deve remover todos os documentos associados, se existirem;
1. Entidade só pode ser criada pelo grupo de usuários gestor;
1. Entidade só pode ser alterada pelo grupo de usuários gestor;
1. Entidade pode ser visualizada por qualquer grupo de usuários diferente de visitante.

# A estratégia de testes

## Objetivos

- Encontrar defeitos na aplicação
- Avaliar e garantir qualidade de software
- Garantir consistência das funcionalidades

## Níveis

- Teste de aceitação
   - Avaliar qualidade e garantir conformidade
- Teste de integração(Regressão)
   - Avaliar consistência do software ao longo do processo de evolução

## Técnicas

Para cumprir os níveis de testes propostos será necessário utilizar testes caixa-preta e testes caixa-branca.

Também será utilizada a técnica de _análise do valor limite_ para conferir a validação dos campos obrigatórios.

## Ambientes de testes

Como o projeto é feito em Java, pretende-se utilizar o Junit para testes unitários e o [Selenium](http://www.seleniumhq.org/projects/webdriver/) para testes de integração. Deve-se rodar em qualquer sistema operacional configurado com as tecnologias do projeto, que são: Maven, jdk 1.7+ e para os testes de automatizados de integração o Firefox 50+.

## Roteiro

O roteiro de testes se encontra na seguinte planilha: [roteiro de teste](https://docs.google.com/spreadsheets/d/1u8YqWrCz_MkRz0Fa_uWM1P7EY1Q6ViInGOM3TB8RHp8/edit?usp=sharing)

## Resultados

![Build](imagens/integration-build.png)