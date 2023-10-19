## 2.1 Interfaces externas

### 2.1.1 Visão geral 
Em planejamento.

### 2.1.2 Requisitos para interfaces gráficas de usuário 
Em planejamento.

## 2.2 Requisitos funcionais
### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)
SISTEMA DE CRIAÇÃO DE DOCUMENTOS POLICIAIS - SCDP - SISTEMA DE CRIAÇÃO DE RELATÓRIOS POLICIAIS - SCRP: O sistema inicia quando o policial insere o Inquérito Policial no Sistema SPJ e encaminha para a análise do delegado. O delegado analisa o Inquérito Policial e permite a continuidade do sistema. O estagiário irá realizar o Relatório Policial e, após a análise e assinatura do delegado, o estagiário irá inserir o Relatório Policial no Sistema SPJ.

```
actor Delegado 
actor Policial
actor Estagiário
actor Sistema
rectangle  "Sistema SPJ" {
  Estagiário -- (Realizar Relatório)
  Delegado -- (Analisar Relatório)
  Delegado -- (Assinar Relatório)
  top to bottom direction
  Delegado -- (Analisar Inquérito)
  Policial -- (Finalizar Inquérito)
  Estagiário -- (Inserir Relatório)
  Sistema -- (Inserir Relatório)
  Sistema -- (Finalizar Inquérito)
  Sistema - (Analisar Inquérito)
  Sistema -- (Analisar Relatório)
  (Realizar Relatório) ..> (Finalizar Inquérito) 
  (Inserir Relatório) ..> (Realizar Relatório) : <include>
 (Inserir Relatório) ..> (Analisar Relatório) : <include>
 (Inserir Relatório) ..> (Assinar Relatório) : <include>
 (Finalizar Inquérito) ..> (Analisar Inquérito) : <include>
}
```

![image](https://github.com/camilepiassa/Projeto-de-Engenharia-de-Software/assets/133797327/07a10f5a-6916-4660-9d92-31b9840e3596)

###  2.2.2 Fluxos dos casos de uso

### 2.2.2.1 Caso de Uso expandido "Solicitar Relatório"
O sistema se inicia quando o Policial solicita o encerramento das investigações, assim o Sistema SPJ encaminha o IP para o Delegado que irá analisar e optar se está pronto para ser finalizado. Caso o Delegado optar por finalizar o Inquérito o sistema encaminhará o IP para o estagiário, senão o sistema devolverá ao policial.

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
O sistema inicia quando o Delegado permite a realização do relatório e informa as anotações essenciais, o Sistema SPJ irá encaminhar o IP para a secretaria. O estagiário criará o relatório, o Sistema SPJ irá preencher os dados de forma automática, o estagiário irá conferir as informações automáticas, transcrever as oitivas e adicionar as anotações necessárias. Após isso o estagiário vai finalizar  o Relatório Policial e o Sistema SPJ enviará o Relatório Policial para análise.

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
:2 - Informa anotações essenciais;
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
O sistema inicia quando o estagiário finaliza o Relatório Policial e o sistema encaminha para o Delegado. O Delegado irá analisar e verificar se o documento pode ou não ser inserido no sistema. Caso o documento possa ser inserido, o Sistema SPJ irá atribuir ele ao IP. Caso não possa o Delegado irá informar o erro, o Sistema SPJ devolverá para a secretaria, o estagiário irá refazer e o Sistema SPJ irá devolver para uma nova análise.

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
:2 - Encaminhar IP para análise;
|Delegado|
:3 - Analisar Relatório Policial;
|Delegado|
if (Pode ser inserido no sistema?) then ([Sim])
  |Sistema SPJ|
  :4 - Permitir atribuição do Relatório no IP;
else ([Não])
  |Delegado|
  :5 - Informa os erros;
  |Sistema SPJ|
  :6 - Encaminha para a Secretaria;
  |Estagiário|
  :7 - Refazer Relatório;
  |Sistema SPJ|
  :8 - Encaminha para o Delegado;
  stop
  endif

|Sistema SPJ|
stop
}
@enduml
```
