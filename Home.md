<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td>
<img
src=https://github.com/camilepiassa/Projeto-de-Engenharia-de-Software/blob/main/brasaoUnochapeco.png align=right
width="70"
height="85" />
</td>
</tr>
<tr>
</tbody>

# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ
# ESCOLA POLITÉCNICA
# Título: "SISTEMA DE REGISTRO DE RELATÓRIOS POLICIAIS" 
## Equipe (engenheiro e desenvolvedores):
Aluna Camile Favero Piassa

### Chapecó, 15 de outubro de 2023.

## 1.1 Resumo do Projeto

### 1.1.1 Descrição Textual.
SISTEMA DE CRIAÇÃO DE DOCUMENTOS POLICIAIS - SCDP - SISTEMA DE CRIAÇÃO DE RELATÓRIOS POLICIAIS - SCRP: O sistema inicia quando o policial insere o Inquérito Policial no Sistema SPJ e encaminha para a análise do delegado. O delegado analisa o Inquérito Policial e permite a continuidade do sistema. O estagiário irá realizar o Relatório Policial e, após a análise e assinatura do delegado, o estagiário irá inserir o Relatório Policial no Sistema SPJ.

### 1.1.2 Características gerais do "Sistema de Criação de Documentos Policiais - SCDP e Sistema de Criação de Relatórios Policiais - SCL":
O sistema procurará fornecer uma solução abrangente para otimizar o processo de realização de Relatórios Policiais. Isso visa melhorar a eficiência operacional interna da Delegacia de Polícia Civil. O sistema será projetado para servir para policiais e estagiários envolvidos no processo.

Os clientes envolvidos neste sistema são os próprios policiais e demais estagiários. Eles desempenham um papel crucial no processo de realização dos Relatórios Policiais. O sistema será projetado para atender às necessidades de diversas Delegacias de Polícia Civil, desde usuários com conhecimento básico de tecnologia até os mais proficientes. Isso garante que a resolução da etapa seja rápida, eficiente e prática para todos.

Os objetivos estabelecidos para o SCRP são multifacetados e visam aprimorar diversos aspectos. Primeiramente, o sistema irá procurar melhoria na eficiência e praticidade na realização dos Relatórios Policiais, reduzindo erros e diminuindo o tempo gasto ao realizar a tarefa. A otimização da comunicação entre delegados, policiais e estagiários será uma prioridade. O sistema também integrará perfeitamente informações básicas que já constam no Inquérito Policial não sendo necessário que a mesma informação seja adicionada novamente.

No que diz respeito às funções do sistema, ele desempenhará um papel central na realização dos objetivos mencionados anteriormente. Isso inclui o envio do Inquérito Policial, análise do Inquérito Policial, realização do Relatório Policial, análise do Relatório Policial e assinatura do Relatório Policial. Além disso, o sistema registrará informações essenciais para a realização do Relatório Policial, proporcionando uma visão abrangente das operações.

Por fim, os atributos não funcionais envolvem velocidade de resposta entre os usuários para garantir que o processo ocorra de forma ágil. O modelo de persistência de dados, como sistemas de gerenciamento de banco de dados, armazenará informações críticas. Além disso, as restrições de design, incluindo regulamentações legais como a Lei Geral de Proteção de Dados serão respeitadas. A usabilidade, confiabilidade, segurança e eficiência são atributos de qualidade que devem ser mantidos para garantir a satisfação dos usuários e o sucesso geral do sistema.

O projeto "SISTEMA DE CRIAÇÃO DE RELATÓRIOS POLICIAIS - SCRP" é uma iniciativa abrangente que visa melhorar a experiência dos seus usuários e a eficiência operacional por meio de funções bem definidas e requisitos funcionais e não funcionais cuidadosamente considerados. Com os objetivos estabelecidos e os usuários em mente, este sistema promete ser uma solução valiosa para a organização como um todo.

##  1.2 Plataforma de desenvolvimento 

Utilizaremos a linguagem Java para desenvolver o sistema.

Hardware necessário: Um computador com capacidade de 16 a 32 GB de RAM, 256GB de SSD, I7, com Acesso a Internet e a virtualização. AWS.<br />
Sistema Operacional: Java é uma linguagem multiplataforma, portanto, você pode usar Windows, macOS ou Linux como sistema operacional de desenvolvimento.<br />
Ferramenta de Software: Java Development Kit (JDK).<br />
IDE:  IntelliJ IDEA. Frameworks: JavaFX . Gerenciador de pacotes: Maven ou Gradle.<br />
Banco de dados: MySQL.<br />

## 1.3 Plataforma de operação 
Hardware: Processador Intel Core i5, 8 GB de RAM, disco rígido de 500 GB.<br />
Sistema Operacional: Windows 10, macOSX, Ubuntu Linux.<br />
Navegador Web: Google Chrome, Mozilla Firefox, Microsoft Edge.<br />
Banco de Dados: MySQL.<br />
Linguagens de Programação: Java. Java Runtime Environment (JRE).<br />
Frameworks e Bibliotecas: JavaFX(Java).<br />

## 1.4 Definições e siglas 
• SPJ - Sistema Judiciário Policial.<br />
• IP - Inquérito Policial.<br />
• SI - Setor Investigativo.<br />

## 1.5 Perspectiva do produto
### 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
Modo de operação baseado em interface gráfica de usuário (GUI): o sistema é acessado por meio de uma interface gráfica simples e interativa, visando agilidade e facilitando a conferência e o monitoramento mostrando a fase de andamento que o Inquérito Policial se encontra, quem é o atual responsável e quais ações foram realizadas por pessoas específicas. 

## 1.6 Funções do produto
R1.0 Melhorar a eficiência e precisão do envio e recebimento de documentos entre os policiais.<br />
R1.1 Realizar modificações em documentos.<br />
R1.2 Realizar o preenchimento de informações de forma automática.<br />
R1.3 Integrar os diversos setores da Delegacia de Polícia sendo eles o setor Cartorário, SI, Plantão, Secretaria e Gabinete do Delegado.<br />
R1.4 Permitir que os setores encaminhem documentos entre setores e policiais.<br />
R1.5 Permitir que os policiais acompanhem o status do IP e qual o policial é responsável.<br />
R1.6 Aceitar documentos já criados e inserir no sistema.<br />

## 1.7 Características dos usuários 
Policial: Responsável pela criação e andamento do Inquérito Policial. O policial usará o sistema de forma contínua para adicionar e criar documentos, realizar solicitações e demais etapas do Inquérito. O policial irá encaminhar, pelo sistema, o IP para análise e após a devoluta do Relatório Policial, finalizar o processo de fechamento e encaminhamento do IP.  Nível de instrução elevado sendo necessário possuir graduação.

Estagiário: Responsável pela criação e inserção do Relatório no Sistema. Preferível que seja um estagiário de nível superior. Nível de instrução mediana, sendo necessário estarem matriculados em uma universidade ou escola. Terá acesso limitado ao sistema sendo possível apenas a leitura dos dados do Inquérito Policial e criação do documento Relatório Policial que apenas será aceito pelo sistema após a análise e assinatura do Delegado.

Delegado de Polícia: O responsável pela supervisão de todas as etapas desenvolvidas durante o processo. Nível de instrução elevado, com graduação em Direito. O delegado usará o sistema de forma contínua para validar o segmento do Inquérito e a realização do Relatório.

## 1.8 Restrições 
•	Lei Geral de Proteção de Dados (LGPD);<br />
•	Lei de Acesso à Informação (LAI);<br />
•	Leis Estaduais e Municipais;<br />
•	Lei do Processo Administrativo Federal (Lei nº 9.784/1999);<br />
•	Normas de Segurança de Dados;<br />
•	Direitos Humanos e Garantias Individuais;<br />
•	Normas de Acessibilidade;<br />
•	Normas de Ética e Conduta Profissional;<br />
•	Normas de Segurança Pública;<br />
•	Regulamentos de Tecnologia da Informação;<br />

## 1.9 Hipóteses de trabalho 
Não se aplica.

## 2.1 Interfaces externas

### 2.1.1 Visão geral 

### 2.1.2 Requisitos para interfaces gráficas de usuário 

## 2.2 Requisitos funcionais
### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)
SISTEMA DE CRIAÇÃO DE DOCUMENTOS POLICIAIS - SCDP - SISTEMA DE CRIAÇÃO DE RELATÓRIOS POLICIAIS - SCRP: O sistema inicia quando o policial insere o Inquérito Policial no Sistema SPJ e encaminha para a análise do delegado. O delegado analisa o Inquérito Policial e permite a continuidade do sistema. O estagiário irá realizar o Relatório Policial e, após a análise e assinatura do delegado, o estagiário irá inserir o Relatório Policial no Sistema SPJ.

```
actor Delegado 
actor Policial
actor Estagiário
actor SPJ
rectangle  "SISTEMA DE REGISTRO DE RELATÓRIOS POLICIAIS" {
  Estagiário -- (Realizar Relatório)
  Delegado -- (Analisar Relatório)
  Delegado -- (Assinar Relatório)
  top to bottom direction
  Delegado -- (Analisar Inquérito)
  Policial -- (Finalizar Inquérito)
  Estagiário -- (Inserir Relatório)
  SPJ -- (Inserir Relatório)
  SPJ -- (Finalizar Inquérito)
  SPJ - (Analisar Inquérito)
  SPJ -- (Analisar Relatório)
  (Realizar Relatório) ..> (Finalizar Inquérito) 
  (Inserir Relatório) ..> (Realizar Relatório) : <include>
 (Inserir Relatório) ..> (Analisar Relatório) : <include>
 (Inserir Relatório) ..> (Assinar Relatório) : <include>
 (Finalizar Inquérito) ..> (Analisar Inquérito) : <include>
}
```

![image](https://github.com/camilepiassa/Projeto-de-Engenharia-de-Software/blob/main/SISTEMA%20DE%20REGISTRO%20DE%20RELATORIOS%20POLICAIS.png)

###  2.2.2 Fluxos dos casos de uso

### 2.2.2.1 Caso de Uso expandido "Finalizar Inquérito Policial"
Caso de Uso: Finalizar IP.<br />
Atores: Delegado, Policial e estagiário.<br />
Propósito: Iniciar a solitação para a realização do relatório.<br />
Descrição: O Sistema inicia quando o Policial responsável pelo Inquérito Policial realiza a solicitação para que o IP seja finalizado. Após o Delegado analisar o Inquérito Policial ele irá optar entre permitir ou não que o Inquérito Policial seja fechado. Caso ele não permita o fechamento do IP ele irá ser encaminhado novamente para o Policial responsável.<br />
Tipo: Primário, essencial.<br />
Referência: R1.0, R1.2, R1.3, R1.4, R1.5, R1.6.<br />

Sequências Típicas de Eventos:
|                   Ação do Ator                                         |            Resposta do Sistema         | 
|------------------------------------------------------------------------|----------------------------------------| 
| 1- Solicitar o encerramento das investigações                          | 2- Encaminhar IP para análise          |
| 3- Analisar IP                                                         | 4- Encaminhar para a Secretaria        |
| Exceções:                                                                                                       |
| No passo 3 o delegado não irá aceitar o enceramento das investigações  | 5- Encaminhar para o policial          |

![image](https://github.com/camilepiassa/Projeto-de-Engenharia-de-Software/assets/133797327/1edfebee-7375-4299-b9a0-db54636193c3)
```
@startuml
!theme cloudscape-design
<style>
activityDiagram {
FontName arial
FontSize 18
diamond {
BackgroundColor #007FFF
FontColor White
FontName arial
FontSize 25
}
arrow {
FontColor #FF0000
FontName arial
FontSize 15
}
partition {
FontSize 25
RoundCorner 10
BackgroundColor #F8F8FF
}
note {
FontColor #000000
LineColor #20B2AA
BackgroundColor transparent
}
}
document {
LineColor #000000
RoundCorner 30
}
</style>

' --- Diagrama de Atividades ---
|Policial|
start
partition SCDP-SCRP{
:1 - Solicitar encerramento das investigações;
|Sistema SPJ|
:2 - Encaminhar IP para análise;
|Delegado|
:3 - Analisar IP;
|Delegado|
if (Está pronto para ser finalizado?) then ([Sim])
  |Sistema SPJ|
  :4 - Encaminhar para a secretaria;
else ([Não])
  |Sistema SPJ|
  :5 - Encaminhar para policial;
  stop
  endif

|Sistema SPJ|
stop
}
@enduml
```
### 2.2.2.2 Caso de Uso expandido "Realizar Relatório"
Caso de Uso: Realizar o Relatório Policial<br />
Atores: Delegado, Policial e estagiário.<br />
Propósito: Realizar e enviar o relatório para conferência.<br />
Descrição: O sistema inicia quando o Delegado permite a realização do relatório e informa as anotações essenciais, o Sistema SPJ irá encaminhar o IP para a secretaria. O estagiário criará o relatório, o Sistema SPJ irá preencher os dados de forma automática, o estagiário irá conferir as informações automáticas, transcrever as oitivas e adicionar as anotações necessárias. Após isso o estagiário vai finalizar  o Relatório Policial e o Sistema SPJ enviará o Relatório Policial para análise.<br />
Tipo: Primário, essencial.<br />
Referência: R1.0, R1.1, R1.2, R1.4, R1.5, R1.6.<br />

Sequências Típicas de Eventos:
|                   Ação do Ator                                         |            Resposta do Sistema         | 
|------------------------------------------------------------------------|----------------------------------------| 
| 1- Permitir a realização do relatório                                  | -                                      |
| 2- Informar anotações essenciais                                       | 3- Encaminhar IP para secretaria       |
| 4- Criar Relatório                                                     | 5- Preencher dados já informados       |
| 6- Conferir dados automáticos                                          | -                                      |
| 7- Transcrever as oitivas e anotações necessárias                      | -                                      |
| 8- Finalizar Relatório                                                 | 9- Encaminhar Relatório para o Delegado|
| Exceções:                                                                                                       |
| -                                                                      | -                                      |

![image](https://github.com/camilepiassa/Projeto-de-Engenharia-de-Software/assets/133797327/71c0a19e-6dbe-47f5-bae8-a2b15461e0b2)
```
@startuml
!theme cloudscape-design
<style>
activityDiagram {
FontName arial
FontSize 18
diamond {
BackgroundColor #007FFF
FontColor White
FontName arial
FontSize 25
}
arrow {
FontColor #FF0000
FontName arial
FontSize 15
}
partition {
FontSize 25
RoundCorner 10
BackgroundColor #F8F8FF
}
note {
FontColor #000000
LineColor #20B2AA
BackgroundColor transparent
}
}
document {
LineColor #000000
RoundCorner 30
}
</style>

' --- Diagrama de Atividades ---
|DELEGADO|
start
partition SCDP-SCRP{
:1 - Permitir a realização do Relatório;
:2 - Informar anotações essenciais;
|Sistema SPJ|
:3 - Encaminhar IP para a secretaria;
|Estagiário|
:4 - Criar Relatório;
|Sistema SPJ|
:5 - Preencher dados já informados;
|Estagiário|
:6 - Conferir dados automáticos;
:7 - Transcrever as oitivas e anotações necessárias;
:8 - Finalizar Relatório;
|Sistema SPJ|
:9 - Encaminhar Relatório pro Delegado;

stop
}
@enduml
```

### 2.2.2.3 Caso de Uso expandido "Conferir Relatório"
Caso de Uso: Conferir Relatório Policial.<br />
Atores: Delegado, Policial e estagiário.<br />
Propósito: Finalizar o Inquérito Policial e iniciar a solitação para a realização do relatório.<br />
Descrição: O sistema inicia quando o estagiário finaliza o Relatório Policial e o sistema encaminha para o Delegado. O Delegado irá analisar e verificar se o documento pode ou não ser inserido no sistema. Caso o documento possa ser inserido, o Sistema SPJ irá atribuir ele ao IP. Caso não possa o Delegado irá informar o erro, o Sistema SPJ devolverá para a secretaria, o estagiário irá refazer e o Sistema SPJ irá devolver para uma nova análise..<br />
Tipo: Primário, essencial.<br />
Referência: R1.0, R1.3, R1.4, R1.5, R1.6.<br />

Sequências Típicas de Eventos:
|                   Ação do Ator                                         |            Resposta do Sistema         | 
|------------------------------------------------------------------------|----------------------------------------| 
| 1- Finalizar Relatório Policial                                        | 2- Encaminhar IP para análise          |
| 3- Analisar Relatório Policial                                         | 4- Permitir a atribuição do Relatório  |
| Exceções:                                                                                                       |
| No passo 3 o delegado não irá aceitar inseir o relatório no sistema    | -                                      |
| No passo 5 o delegado irá informar os erros que constam no Relatório   | 6- Encaminhar para a secretaria        |
| No passo 7 o estagiário irá refazer o Relatório                        | 8- Encaminhar para o Delegado          |

![image](https://github.com/camilepiassa/Projeto-de-Engenharia-de-Software/assets/133797327/778913c3-318d-4718-8e58-f66257572561)

```
LineColor #20B2AA
BackgroundColor transparent
}
}
document {
LineColor #000000
RoundCorner 30
}
</style>

' --- Diagrama de Atividades ---
|Estagiário|
start
partition SCDP-SCRP{
:1 - Finalizar Relatório Policial;
|Sistema SPJ|
:2 - Encaminhar Relatório para análise;
|Delegado|
:3 - Analisar Relatório Policial;
|Delegado|
if (Pode ser inserido no sistema?) then ([Sim])
  |Sistema SPJ|
  :4 - Permitir atribuição do Relatório no IP;
else ([Não])
  |Delegado|
  :5 - Informar os erros;
  |Sistema SPJ|
  :6 - Encaminhar para a Secretaria;
  |Estagiário|
  :7 - Refazer Relatório;
  |Sistema SPJ|
  :8 - Encaminhar para nova análise;
  stop
  endif

|Sistema SPJ|
stop
}
@enduml
```
## 2.3 Requisitos não-funcionais

### 2.3.1 Requisitos de desempenho (Velocidade de banda, tempo de resposta das interfaces e/ou impressão de relatórios)

### 2.3.2 Requisitos de dados persistentes (Sistemas de gerenciamento de banco de dados e modelo de persistência)

### 2.3.3 Restrições ao desenho

### 2.3.4 Atributos de Qualidade

## 2.4 Objetos/Classes

### 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio (Classes, Associações, nomes das associações, Multiplicidades e Atributos)

![image](https://github.com/camilepiassa/Projeto-de-Engenharia-de-Software/blob/main/Diagrama%20de%20Dominio%20Pronto%20Atualizado.png)

```
@startuml

!theme carbon-gray
!define BACKGROUND_COLOR white
skinparam backgroundColor BACKGROUND_COLOR

' Definindo as classes

class Delegado {
  - nome: String
  - id: int
  - horario: Time
}

class Policial {
  - nome: String
  - id: int
  - horario: Time
}

class Estagiário {
  - nome: String
  - horario: Time
}

class RelatórioPolicial {
  - número: int
  - tipo: string
}

class Anotações {
  - número: int
  - tipo: string
}

class InquéritoPolicial {
  - número: int
  - tipo: string
}

class SPJ {
  
}

' Relações de associação com multiplicidades e direções

Delegado"1" -- "*" RelatórioPolicial : analisa >
Delegado"1" -- "*" RelatórioPolicial : assina >
Delegado"1" -- "*" InquéritoPolicial : analisa >
Delegado"1" -- "*" Anotações : informa >
Policial "*" -- "*" InquéritoPolicial : finaliza >
Policial "*" -- "*" InquéritoPolicial : gera >
SPJ "1" -- "*" RelatórioPolicial : preeche dados já informados no >
SPJ "1" -left- "*" InquéritoPolicial : possui >
SPJ "1" -- "*" RelatórioPolicial : possui >
Estagiário "*" -- "*" RelatórioPolicial : gera >
Estagiário "*" -- "*" RelatórioPolicial : insere oitivas no >
RelatórioPolicial "*" -left- "*" Anotações : utiliza >

@enduml

```
### 2.4.2 DSS – Diagramas de Sequência do Sistema (Eventos e Operações) de Casos de Uso (denotando as mensagens entre os objetos do domínio para atender ao Caso de Uso).
### 2.4.3 Contratos (das Operações do DSS)
### 2.4.4 Classes de Implementação - Diagrama de Classes (Classes, Associações, nomes das associações, Multiplicidades, Atributos e Métodos).

## 3 Análise de UCP
### Estimativa de Valor do Projeto Com Use Case Points                                                             
### Passo 1: Cálculo do UAW (Unadjusted Actor Weight-Peso do ator não ajustado) ‏                                    
|Tipo de ator| Descrição | Peso | N. de atores | Resultado |
|------------|-------------|--------|---------------|----------| 
|Ator Simples | Outro sistema acessado através de uma API de programação    |  01   |  01  |  01  |
| Ator Médio | Outro sistema acessado interagindo através da rede| 2| 0| 0|
| Ator Complexo | Um usuário interagindo através de uma interface gráfica| 3| 3|  3|
| Total UAW:  |     |       |       |    10|                                                                      

### Passo 2: Cálculo do UUCW (Unadjusted Use Case Weight - Peso do caso de uso não ajustado)‏
|Tipo de ator| Descrição | Peso | N. de atores | Resultado |
|------------|-------------|--------|---------------|----------| 
|Simples | Tem até 3 transações, incluindo os passos alternativos, e envolve menos de 5 entidades| 5| 0| 0|
|Médio | Tem de 4 a 7 transações, incluindo os passos alternativos, e envolve de 5 a 10 entidades| 10| 5| 50|
|Complexo | Tem acima de 7 transações, incluindo os passos alternativos, e envolve pelo menos de 10 entidades| 15| 0| 0|
| Total:  |   |     |       |       50|

### Passo 3: Cálculo do UUCP (Unadjusted Use Case Points-pontos de casos de uso não ajustados)‏
| UUCP = UAW + UUCW | Descrição | Peso | N. de atores | Resultado |
|------------|-------------|--------|---------------|----------| 
| UUCP = |   |     |       |       60|

### Calculando Fatores de Ajuste
| Fator | Requisito | Peso Influência | Resultado |
|------------|-------------|--------|---------------| 
|T1|Sistema distribuído|2|1	|2|
|T2|Tempo de resposta|2|1|2|
|T3|Eficiência|1|1|1|
|T4|Processamento complexo|1|2|2|
|T5|Código reusável|1|4|4|
|T6|Facilidade de instalação|0,5|1|0,5|
|T7|Facilidade de uso|0,5|3|1,5|
|T8|Portabilidade|2|0|0|
|T9|Facilidade de mudança|1|3|3|
|T10|Concorrência|1|5|5|
|T11|Recursos de segurança|1|5|5|
|T12|Acessível por terceiros|1|1|1|
|T13|Requer treinamento especial|1|3|3|
|Total:| | |30|

### Passo 5: Cálculo do TCF (Technical Complexity Factor)
TCF = 0,9

|Fator	Requisito | Peso | Influência | Resultado |
|------------|-------------|--------|---------------| 
|E1|Familiaridade com RUP ou outro processo formal|1,5	3|4,5|
|E2|Experiência com a aplicação em desenvolvimento|0,5|1|0,5|
|E3|Experiência em Orientação a Objetos|1|1|1|
|E4|Presença de analista experiente|0,5|1|0,5|
|E5|Motivação|1|5|5|
|E6|Requisitos estáveis|2|3|6|
|E7|Desenvolvedores em meio-expediente|-1|2|-2|
|E8|Linguagem de programação difícil|2|4|8|
|Total:| | | 23,5|

### Passo 7: Cálculo do ECF (Environmental Complexity Factor)‏
|ECF =| 1.4 + (-0.03 * Efactor)‏|
|-----|------------------------|
|ECF =| 0,695 |

### Passo 8: Cálculo dos UCP (Use Case Points)‏
|UCP =|  UUCP * TCF * ECF|
|-----|------------------|
|UCP =|	37,53|
| Use Case Points    |

### Passo 9: Cálculo do tempo de trabalho estimado:					
Para simplificar, utilizaremos a média de 20 horas por Ponto de Casos de Uso	
|USE CASE POINTS|MÉDIA DE HORAS|TOTAL DE HORAS DE TRABALHO|
|----------------|------------------|-----|	
|Tempo Estimado =|	37,53	*|20|750,6|	


### Estimativa de Custo de Desenvolvimento: 
|O custo da hora-desenvolvimento varia de acordo com a especialização do profissional que irá realizar a tarefa.|
|------------------------------------------------------|			
|1-Para analistas, este valor se situa entre 180 e 200 reais por hora.|			
|2-Para programadores, entre 130 e 160 reais a hora.|				
|3-Na média, para horas de desenvolvimento de cada caso de uso, pode-se considerar R$ 150,00|				
|A estimativa é obtida a partir da multiplicação do número de casos de uso estimados, pelo valor médio da hora de desenvolvimento.|	

			
|NÚMERO DE CASOS DE USO ESTIMADOS|MÉDIA DE HORAS|TOTAL:|
|--------------------------------|--------------|------|	
|Estimativa do Custo de Desenvolvimento=| 750,06|* 150|R$ 112.509,00|

https://github.com/camilepiassa/Projeto-de-Engenharia-de-Software/blob/main/3%20analise%20UCP.xlsx%20-%20P%C3%A1gina1.pdf

### Referências:

IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements
Specifications.<br />
IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering —
Life cycle processes — Requirements engineering

<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td>
<img
src=https://github.com/camilepiassa/Projeto-de-Engenharia-de-Software/blob/main/brasaoUnochapeco.png align=right
width="70"
height="85" />
</td>
</tr>
<tr>
</tbody>