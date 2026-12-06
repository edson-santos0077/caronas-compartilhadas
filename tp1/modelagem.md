# REQUISITOS FUNCIONAIS DO SISTEMA

**RF 01 - Cadastro de usuario**

O sistema deve permitir que novos usuários realizem seu cadastro informando dados pessoais, como CPF, nome completo, e-mail, telefone e senha.

**RF 02 - Cadastro de viagem**

O sistema deve permitir que os motoristas registrem uma viagem que contenha origem,destino,veículo utilizado,hora e data.

**RF 03 - Cadastro de veículo**

O sistema deve permitir que os motoristas cadastrem um veículo utilizado para viagens abragendo especificidades como capacidade máxima de pessoas,modelo,placa.

**RF 04 - Pesquisa por viagens**

O sistema deve permitir que passageiros pesquisem por viagens com um percurso seja compatível com a origem e o destino desejados pelo passageiro e que possua pontos intermédiarios próximos a sua localidade.

**RF 05 - Solicitação de participação em viagem**

O sistema deve permitir que passageiros solicitem participação de uma determinada viagem com vagas disponíveis, informando qual seu local de embarque e desembarque.

**RF 06 - Gerenciamento de solicitações**

O sistema deve permitir que o motorista analise as solicitações de participação e decida se recusa ou aceita a solicitação. 

**RF 07 - Reserva de vaga em uma viagem**

O sistema deve reservar uma vaga em uma determinada viagem após uma solicitação de participação de um passageiro ser aceita pelo motorista, evitando que o número de reservas de vaga ultrapasse a capacidade máxima do veículo

**RF 08 - Acompanhamento da localização**

O sistema deve permitir que os usuários que compartilham uma viagem, seja passageiro ou motorista, possam acompanhar a localização um do outro em tempo real desde a reserva de vaga efetuada até a chegada no destino pretendido.

**RF 09 - Avaliações de usuário**

O sistema deve permitir que usuários que compartilharam uma mesma viagem avaliem uns aos outros, com um sistema de nota e comentariós individuais, essa avaliação fica pública para consulta de outros usuários do sistema.

**RF 10 - Chat de conversa**

O sistema deve permitir que usuários que tem intenção de compartilhar uma viagem possam se comunicar por chat, desde do momento de solicitação de participação feita pelo passageiro até o desembarque desse mesmo passageiro.

**RF 11 - Cancelamento de reserva de vaga e solicitação de participação.**

O sistema deve permitir que usuários com motivo pra desistência possam cancelar a solicitação de participação ou reserva de vaga em um determinada viagem.

# REGRAS DE NEGÓCIO

**RN01**	

Um usuário poderá atuar como motorista ou passageiro, dependendo da viagem.

**RN02**	

Um usuário poderá cadastrar mais de um veículo.

**RN03**	

Cada viagem deverá estar vinculada a um único veículo cadastrado pelo motorista.

**RN04**	

O número de passageiros confirmados em uma viagem não poderá ultrapassar a capacidade disponível do veículo.

**RN05**	

Os pontos de embarque e desembarque deverão estar localizados no percurso da viagem.

**RN06**	

O ponto de embarque deverá ocorrer antes do ponto de desembarque, respeitando a ordem do percurso.

**RN07**	

A aceitação de uma solicitação pelo motorista deverá reservar uma vaga na viagem.

**RN08**	

O passageiro deverá confirmar o embarque para registrar sua participação efetiva na viagem.

**RN09**	

Somente usuários que efetivamente compartilharam uma viagem poderão avaliar uns aos outros.

**RN10**

O chat de conversa entre usuários se inicia com a solicitação de participação do passageiro e se encerra após desembarque efetuado desse passageiro.

**RN11**

Usuários devem utilizar informações verídicas para cadastro no sistema e dados de contato atualizados e em funcionamento.

**RN12**

Somente usuários com participação em uma mesma viagem tem acesso a localização em tempo real uns dos outros.

**RN13**

Localização em tempo real é compartilhada entre usuários desde a reserva da vaga até o fim da viagem.

## Consultas em Linguagem Natural

**Consulta 01**

Quais viagens estão disponíveis para uma determinada origem e destino, considerando também os pontos intermediários do percurso?

**Consulta 02**

Quantas vagas ainda estão disponíveis em cada viagem cadastrada, considerando a capacidade do veículo e as reservas confirmadas?

**Consulta 03**

Quais passageiros estão confirmados em uma determinada viagem e quais são seus respectivos pontos de embarque e desembarque?

**Consulta 04**

Quais viagens um determinado usuário já participou, identificando se atuou como motorista ou passageiro?

**Consulta 05**

Qual é a média das avaliações recebidas por um determinado usuário e quais comentários foram registrados sobre ele?

# Modelo Entidade-Relacionamento (MER) em tabelas _sem normalização_

## Usuario

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| cpf | PK | Identificador único; Obrigatório (NOT NULL) |
| nome | - | Obrigatório (NOT NULL) |
| email | Chave candidata unido à senha | Obrigatório (NOT NULL) |
| senha | Chave candidata unido ao email | Obrigatório (NOT NULL) |
| telefone | - | Obrigatório (NOT NULL) |
| media_aval | - | Opcional (depende de Usuario ser avaliado) |
| hist_viagem | - | Opcional (depende de Usuário participar de uma viagem) | 

## Viagem

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| id_viagem | PK | Identificador único, Obrigatório (NOT NULL) |
| origem | - | Obrigatório (NOT NULL) |
| destino | - | Obrigatório (NOT NULL) |
| pontos_inter | - | Opcional |
| placa_vei | FK | Obrigatório (NOT NULL); Referencia Veiculo |
| cpf_mot | FK | Obrigatório (NOT NULL); Referencia Usuário |
| data | - | Obrigatório (NOT NULL) |
| hora | - | Obrigatório (NOT NULL) |

## Veiculo

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| placa | PK | Identificador único; Obrigatório (NOT NULL) |
| modelo | - | Obrigatório (NOT NULL) |
| cap_max | - | Obrigatório (NOT NULL); int > 0; Deve levar em conta uma vaga já ocupada (motorista) |
| cpf_dono | - | Obrigatório (NOT NULL); Referencia Usuario |

## Solicitacao

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| id_solic | PK | Identificador único; Obrigatório (NOT NULL) |
| id_viagem | FK | Obrigatório (NOT NULL); Referencia Viagem |
| cpf_pas | FK | Obrigatório (NOT NULL) |
| embarque | PK | Obrigatório (NOT NULL) |
| desembarque | PK | Obrigatório (NOT NULL) |
| data | PK | Obrigatório (NOT NULL) |
| hora | PK | Obrigatório (NOT NULL) |

## Rastreamento

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| placa_vei | FK/PK composta | Obrigatório (NOT NULL) |
| latitude | PK composta | Obrigatório (NOT NULL) |
| longitude | PK composta | Obrigatório (NOT NULL) |
| data | PK composta | Obrigatório (NOT NULL) |
| hora | PK composta | Obrigatório (NOT NULL) |

## Avaliacao

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| cpf_avaliador | FK/PK composta | Obrigatório (NOT NULL); Referencia Usuario |
| cpf_avaliado | FK/PK composta | Obrigatório (NOT NULL); Referencia Usuario |
| id_solic | FK/PK composta | Obrigatório (NOT NULL); Referencia Solicitacao |
| nota | - | Obrigatório (NOT NULL) |
| comentario | - | Opcional |

## Chat

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| id_solic | FK/PK composta | Obrigatório (NOT NULL); Referencia Solicitacao |
| cpf_emis | FK/PK composta | Obrigatório (NOT NULL); Referencia Usuario |
| cpf_dest | FK/PK composta | Obrigatório (NOT NULL); Referencia Usuario |
| mensagem | PK composta | Obrigatório (NOT NULL) |
| data | PK composta | Obrigatório (NOT NULL) |
| hora | PK composta | Obrigatório (NOT NULL) |

## Reserva

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| cpf_pas | FK/PK composta | Obrigatório (NOT NULL); Referencia Usuario |
| placa_vei | FK/PK composta | Obrigatório (NOT NULL); Referencia Veiculo |
| id_solic | FK/PK composta | Obrigatório (NOT NULL); Referencia Solicitacao |

# Diagrama Entidade-Relacionamento (DER) - Notação Crow's Foot

```mermaid
erDiagram

%% Tabelas
Usuario{
    str cpf PK
    str nome
    str email UK "unico (email, senha)"
    str senha UK "unico (email, senha)"
    str teleforne
    float media_aval 
    list[str] hist_viagem
}

Viagem{
    int id_viagem PK 
    str origem
    str destino
    list[str] pontos_inter
    str placa_vei FK
    str cpf_mot FK
    str data
    str hora
}

Veiculo{
    str placa PK
    str modelo
    int cap_max
    str cpf_dono FK
}

Solicitacao{
    int id_solic PK
    int id_viagem FK
    str cpf_pas FK
    str embarque PK
    str desembarque PK
    str data PK
    str hora PK
}

Rastreamento{
    str placa_vei FK,PK
    str latitude PK
    str longitude PK
    str data PK
    str hora PK
}

Avaliacao{
    str cpf_avaliador FK,PK
    str cpf_avaliado FK,PK
    int id_solic FK,PK
    int nota
    str comentario
}

Chat{
    int id_solic FK,PK
    str cpf_emis FK,PK
    str cpf_dest FK,PK
    str mensagem PK
    str data PK
    str hora PK
}

Reserva{
    str cpf_pas FK,PK
    str placa_vei FK,PK
    int id_solic FK,PK
}

%% Relações
Usuario ||--o{ Viagem : "motorista de"
Usuario ||--o{ Veiculo : "possui"
Veiculo ||--o{ Viagem : "veículo da viagem de"
Viagem ||--o{ Solicitacao: "recebe"
Usuario ||--o| Solicitacao: "faz"
Veiculo ||--o| Rastreamento: "fornece"
Usuario ||--o{ Avaliacao: "avalia"
Usuario ||--o{ Avaliacao: "recebe"
Solicitacao ||--o{ Avaliacao: "recebe"
Solicitacao ||--|| Chat: "possui"
Usuario ||--|{ Chat: "é passageiro em"
Usuario ||--|{ Chat: "é motorista em"
Reserva }o--|{ Usuario: "possui como passageiro"
Veiculo ||--o{ Reserva: "possui"
Solicitacao ||--o| Reserva: "disponibiliza"
```