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

# Modelo Entidade-Relacionamento (MER) em tabelas

## Usuario

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| cpf | PK | Identificador único; Obrigatório (NOT NULL) |
| nome | - | Obrigatório (NOT NULL) |
| email | UK | Obrigatório (NOT NULL) |
| senha | - | Obrigatório (NOT NULL) |
| telefone | - | Obrigatório (NOT NULL) |

## Local

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| id_local | PK | Identificador único, Obrigatório (NOT NULL) |
| nome | - | Obrigatório (NOT NULL) |
| latitude | - | Obrigatório (NOT NULL) |
| longitude | - | Obrigatório (NOT NULL) |

## Viagem

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| id_viagem | PK | Identificador único, Obrigatório (NOT NULL) |
| id_origem | FK | Obrigatório (NOT NULL), Referencia Local |
| id_destino | FK | Obrigatório (NOT NULL), Referencia Local |
| placa_vei | FK | Obrigatório (NOT NULL); Referencia Veiculo |
| data | - | Obrigatório (NOT NULL) |
| hora | - | Obrigatório (NOT NULL) |

## Ponto_Intermediario

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| id_viagem | FK/PK composta | Obrigatório (NOT NULL), Referencia Viagem |
| ordem | PK composta | Obrigatório (NOT NULL) |
| id_local | FK | Obrigatório (NOT NULL), Referencia LOCAL |



## Veiculo

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| placa | PK | Identificador único; Obrigatório (NOT NULL) |
| modelo | - | Obrigatório (NOT NULL) |
| cap_max | - | Obrigatório (NOT NULL); int > 0; Define o limite de passageiros (lim_pas = cap_max - 1) |
| cpf_dono | FK | Obrigatório (NOT NULL); Referencia Usuario |

## Solicitacao

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| id_solic | PK | Identificador único; Obrigatório (NOT NULL) |
| id_viagem | FK | Obrigatório (NOT NULL); Referencia Viagem |
| cpf_pas | FK | Obrigatório (NOT NULL), Referencia Usuario |
| id_embarque | FK | Obrigatório (NOT NULL), Referencia Local |
| id_desembarque | FK | Obrigatório (NOT NULL), Referencia Local |
| data | - | Obrigatório (NOT NULL) |
| hora | - | Obrigatório (NOT NULL) |
| estado | - | Obrigatório (NOT NULL) |

## Rastreamento

| Atributo | Chave | Regras |
| :------: | :---: | :----: |
| placa_vei | FK/PK composta | Obrigatório (NOT NULL), Referencia Veiculo |
| id_viagem | FK | Obrigatório (NOT NULL), Referencia Viagem |
| latitude | - | Obrigatório (NOT NULL) |
| longitude | - | Obrigatório (NOT NULL) |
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
| mensagem | - | Obrigatório (NOT NULL) |
| data | PK composta | Obrigatório (NOT NULL) |
| hora | PK composta | Obrigatório (NOT NULL) |

# Diagrama Entidade-Relacionamento (DER) - Notação Crow's Foot

```mermaid
erDiagram

%% Tabelas
Usuario{
    str cpf PK
    str nome
    str email UK
    str senha
    str telefone
}

Local{
    int id_local PK
    str nome PK
    str latitude
    str longitude
}

Viagem{
    int id_viagem PK
    int id_origem FK "Local(id_local)"
    int id_destino FK "Local(id_local)"
    str placa_vei FK "Veiculo(placa)"
    str data
    str hora
}

Ponto_Intermediario{
    int id_viagem PK,FK "Viagem(id_viagem)"
    int ordem PK
    int id_local FK "Local(id_local)"
}

Veiculo{
    str placa PK
    str modelo
    int cap_max
    str cpf_dono FK "Usuario(cpf)"
}

Solicitacao{
    int id_solic PK
    int id_viagem FK "Viagem(id_viagem)"
    str cpf_pas FK "Usuario(cpf)"
    int id_embarque FK "Local(id_local)"
    int id_desembarque FK "Local(id_local)"
    str data
    str hora
    str estado
}

Rastreamento{
    str placa_vei FK,PK "Veiculo(placa)"
    str data PK
    str hora PK
    str latitude
    str longitude
}

Avaliacao{
    str cpf_avaliador FK,PK "Usuario(cpf)"
    str cpf_avaliado FK,PK "Usuario(cpf)"
    int id_solic FK,PK "Solicitacao(id_solic)"
    int nota
    str comentario
}

Chat{

    int id_solic FK,PK "Solicitacao(id_solic)"
    str cpf_emis FK,PK "Usuario(cpf)"
>>>>>>> dcf625106dd5a7b5bfb68d847e4e5cb38c918aec
    str data PK
    str hora PK
    str mensagem
}

%% Relações

%% FK's de Viagem
Usuario ||--o{ Viagem : "motorista de"
Veiculo ||--o{ Viagem : "veículo da viagem de"
Local ||--o{ Viagem : "é origem de"
Local ||--o{ Viagem : "é destino de"

%% FK's de Ponto_Intermediario
Viagem ||--o{ Ponto_Intermediario : "possui"
Local ||--o{ Ponto_Intermediario : "é"

%% FK's de Veiculo
Usuario }|--o{ Veiculo : "possui"

%% FK's de Solicitacao
Viagem ||--o{ Solicitacao: "recebe"
Usuario ||--o{ Solicitacao: "faz"
Local ||--o{ Solicitacao: "é embarque"
Local ||--o{ Solicitacao: "é desembarque"

%% FK de Rastreamento
Veiculo ||--o{ Rastreamento: "fornece"

%% FK's de Avaliacao
Usuario ||--o{ Avaliacao: "avalia"
Usuario ||--o{ Avaliacao: "recebe"
Solicitacao ||--o{ Avaliacao: "recebe"

%% FK's de Chat
Solicitacao ||--|{ Chat: "possui"
Usuario ||--o{ Chat: "é passageiro em"
Usuario ||--|{ Chat: "é motorista em"

```


# **Esquema Relacional**

## **1. USUARIO**

| Atributo | Chave |
| -------- | ----- |
| cpf      | PK    |
| nome     | —     |
| email    | UK    |
| senha    | —     |
| telefone | —     |

- O CPF é único e identifica cada usuário.
- O e-mail deve ser único (UK), impedindo cadastros duplicados com o mesmo endereço.
- A senha deve ser armazenada de forma protegida (hash), e não em texto puro, em uma implementação real.

## **2. VEICULO**

| Atributo | Chave             |
| -------- | ----------------- |
| placa    | PK                |
| modelo   | —                 |
| cap_max  | —                 |
| cpf_dono | FK → USUARIO(cpf) |

- Cada viagem está associada a um veículo e a um motorista.
- O motorista deve ser o proprietário do veículo utilizado na viagem (cpf_mot = cpf_dono do veículo).
- Um veículo pode ser utilizado em várias viagens, desde que não existam conflitos de horários.
- A capacidade de passageiros não pode ultrapassar a capacidade disponível do veículo. Caso cap_max represente a capacidade total, deve-se descontar o motorista.

## **3. VIAGEM**

| Atributo  | Chave               |
| --------- | ------------------- |
| id_viagem | PK                  |
| origem    | —                   |
| destino   | —                   |
| placa_vei | FK → VEICULO(placa) |
| cpf_mot   | FK → USUARIO(cpf)   |
| data      | —                   |
| hora      | —                   |

- A chave primária `id_viagem` é única e identifica cada viagem cadastrada no sistema.
- Os locais de `origem` e `destino` são obrigatórios e devem ser diferentes entre si.
- Cada viagem deve estar vinculada a um único veículo cadastrado (`placa_vei`), pertencente ao motorista responsável (`cpf_mot = cpf_dono` do veículo).
- A `data` e a `hora` da viagem são obrigatórias e devem representar um momento válido para a realização do trajeto, sem conflito de horário para o mesmo veículo ou motorista.

## **4. PONTO_INTERMEDIARIO**

| Atributo  | Chave                      |
| --------- | -------------------------- |
| id_viagem | PK, FK → VIAGEM(id_viagem) |
| ordem     | PK                         |
| local     | —                          |

- A chave primária composta (id_viagem, ordem) impede que uma mesma viagem tenha dois pontos com a mesma posição.
- A ordem dos pontos deve representar a sequência efetiva do percurso.
- A origem e o destino da viagem não devem ser confundidos com pontos intermediários.

## **5. SOLICITACAO**

| Atributo    | Chave                  |
| ----------- | ---------------------- |
| id_solic    | PK                     |
| id_viagem   | FK → VIAGEM(id_viagem) |
| cpf_pas     | FK → USUARIO(cpf)      |
| embarque    | —                      |
| desembarque | —                      |
| data        | —                      |
| hora        | —                      |
| estado      | —                      |

- Cada solicitação pertence a uma única viagem e a um único passageiro.
- O passageiro não pode solicitar participação em uma viagem da qual ele próprio é o motorista.
- O atributo estado deve aceitar apenas valores previstos, como Pendente, Aceita, Concluída, Recusada e Cancelada.
- A data e a hora representam o momento em que a solicitação foi realizada, não o horário da viagem.
- O local de embarque deve estar no percurso da viagem, assim como o desembarque.
- O embarque deve ocorrer antes do desembarque, respeitando a sequência do percurso.


## **6. RASTREAMENTO**

| Atributo  | Chave                   |
| --------- | ----------------------- |
| placa_vei | PK, FK → VEICULO(placa) |
| data      | PK                      |
| hora      | PK                      |
| latitude  | —                       |
| longitude | —                       |

- A chave primária composta (placa_vei, data, hora) permite registrar várias posições do mesmo veículo em momentos diferentes.
- Cada registro deve representar uma localização válida do veículo.
- As coordenadas devem respeitar os limites geográficos: latitude entre -90 e 90 e longitude entre -180 e 180.
- O acesso aos dados de localização deve ser restrito aos participantes autorizados da viagem.

## **7. AVALIACAO**

| Atributo      | Chave                          |
| ------------- | ------------------------------ |
| cpf_avaliador | PK, FK → USUARIO(cpf)          |
| cpf_avaliado  | PK, FK → USUARIO(cpf)          |
| id_solic      | PK, FK → SOLICITACAO(id_solic) |
| nota          | —                              |
| comentario    | —                              |


- O avaliador e o avaliado devem ser participantes efetivos da mesma viagem.
- Um usuário não pode avaliar a si próprio.
- A avaliação só pode ser realizada após a conclusão da viagem.
- A nota deve respeitar o intervalo definido pelo sistema, por exemplo, de 1 a 5.
- A chave primária composta permite que cada participante avalie o outro uma única vez por solicitação.


## **8. CHAT**

| Atributo | Chave                          |
| -------- | ------------------------------ |
| id_solic | PK, FK → SOLICITACAO(id_solic) |
| cpf_emis | PK, FK → USUARIO(cpf)          |
| cpf_dest | FK → USUARIO(cpf)              |
| mensagem | —                              |
| data     | PK                             |
| hora     | PK                             |

- As mensagens só podem ser trocadas entre os participantes da solicitação correspondente.
- O emissor e o destinatário devem ser usuários diferentes.
- O chat deve permanecer disponível durante o período previsto nas regras de negócio: desde a solicitação até o desembarque.
- A chave primária composta (id_solic, cpf_emis, data, hora) identifica cada mensagem dentro de uma solicitação. Duas mensagens do mesmo emissor não podem ter exatamente o mesmo horário registrado.

## **9. RESERVA**

| Atributo  | Chave                          |
| --------- | ------------------------------ |
| id_solic  | PK, FK → SOLICITACAO(id_solic) |
| cpf_pas   | FK → USUARIO(cpf)              |
| placa_vei | FK → VEICULO(placa)            |

- Uma reserva só pode existir para uma solicitação aceita.
- Solicitações pendentes ou recusadas não podem gerar reservas.
- O CPF do passageiro e a placa do veículo devem corresponder à solicitação e à viagem associadas.
- A chave primária id_solic garante que uma solicitação gere, no máximo, uma reserva.
- O cancelamento de uma reserva deve atualizar seu estado ou o estado da solicitação correspondente, conforme a regra de negócio adotada.

# Amostra de Dados:

## **1. USUARIO**

| cpf (PK)       | nome         | email             | senha    | telefone    | media_aval | hist_viagem |
| -------------- | ------------ | ----------------- | -------- | ----------- | ---------- | ----------- |
| 111.111.111-11 | Carlos Silva | carlos\@email.com | senha123 | 88991110001 | 5.0        | 1           |
| 222.222.222-22 | Ana Souza    | ana\@email.com    | senha456 | 88991110002 | 4.5        | 1, 2        |
| 333.333.333-33 | Pedro Lima   | pedro\@email.com  | senha789 | 88991110003 | 5.0        | 2, 3        |
| 444.444.444-44 | Maria Alves  | maria\@email.com  | senha321 | 88991110004 | 4.0        | 3, 4        |
| 555.555.555-55 | João Costa   | joao\@email.com   | senha654 | 88991110005 | —          | —           |

## **2. VIAGEM**

| id_viagem (PK) | origem   | destino  | placa_vei (FK) | cpf_mot (FK)   | data       | hora  | pontos_inter |
| -------------- | -------- | -------- | -------------- | -------------- | ---------- | ----- | ------------ |
| 1              | Barbalha | Juazeiro | ABC1D23        | 111.111.111-11 | 01/12/2026 | 07:00 | 1, 2         |
| 2              | Crato    | Barbalha | GHI7J89        | 333.333.333-33 | 02/12/2026 | 08:00 | 1            |
| 3              | Juazeiro | Crato    | GHI7J89        | 333.333.333-33 | 03/12/2026 | 09:00 | 1            |
| 4              | Barbalha | Crato    | KLM1N23        | 444.444.444-44 | 04/12/2026 | 10:00 | 1            |
| 5              | Crato    | Juazeiro | OPQ4R56        | 555.555.555-55 | 15/12/2026 | 07:30 | —            |

## **3. VEICULO**

| placa (PK) | modelo  | cap_max | cpf_dono (FK)  |
| ---------- | ------- | ------- | -------------- |
| ABC1D23    | Onix    | 5       | 111.111.111-11 |
| DEF4G56    | HB20    | 5       | 222.222.222-22 |
| GHI7J89    | Argo    | 5       | 333.333.333-33 |
| KLM1N23    | Gol     | 5       | 444.444.444-44 |
| OPQ4R56    | Corolla | 5       | 555.555.555-55 |

## **4. PONTO_INTERMEDIARIO**

| id_viagem (PK/FK) | ordem (PK) | local              |
| ----------------- | ---------- | ------------------ |
| 1                 | 1          | Centro de Barbalha |
| 1                 | 2          | Lagoa Seca         |
| 2                 | 1          | Centro do Crato    |
| 3                 | 1          | São José           |
| 4                 | 1          | Pimenta            |

## **5. SOLICITACAO**

| id_solic (PK) | id_viagem (FK) | cpf_pas (FK)   | embarque           | desembarque | data       | hora  | estado    |
| ------------- | -------------- | -------------- | ------------------ | ----------- | ---------- | ----- | --------  |
| 1             | 1              | 222.222.222-22 | Centro de Barbalha | Lagoa Seca  | 25/11/2026 | 15:00 | Concluida |
| 2             | 2              | 222.222.222-22 | Centro do Crato    | Barbalha    | 26/11/2026 | 08:00 | Concluida |
| 3             | 3              | 444.444.444-44 | São José           | Crato       | 27/11/2026 | 14:00 | Concluida |
| 4             | 4              | 555.555.555-55 | Pimenta            | Crato       | 28/11/2026 | 17:00 | Recusada  |
| 5             | 5              | 111.111.111-11 | Crato              | Juazeiro    | 11/12/2026 | 18:00 | Pendente  |
| 6             | 4              | 111.111.111-11 | Pimenta            | Crato       | 29/11/2026 | 17:00 | Aceite    |
| 7             | 5              | 444.444.444-44 | Crato              | Juazeiro    | 12/12/2026 | 18:00 | Aceita    |

## **6. RASTREAMENTO**

| placa_vei (PK/FK) | latitude (PK) | longitude (PK) | data (PK)  | hora (PK) |
| ----------------- | ------------- | -------------- | ---------- | --------- |
| ABC1D23           | -7.3100       | -39.3000       | 01/12/2026 | 07:05     |
| ABC1D23           | -7.3150       | -39.3050       | 01/12/2026 | 07:10     |
| GHI7J89           | -7.2300       | -39.4100       | 02/12/2026 | 08:05     |
| GHI7J89           | -7.2100       | -39.3200       | 03/12/2026 | 09:05     |
| KLM1N23           | -7.2900       | -39.4200       | 04/12/2026 | 10:05     |

## **7. AVALIACAO**

| cpf_avaliador (PK/FK) | cpf_avaliado (PK/FK) | id_solic (PK/FK) | nota | comentario           |
| --------------------- | -------------------- | ---------------- | ---- | -------------------- |
| 222.222.222-22        | 111.111.111-11       | 1                | 5    | Motorista pontual    |
| 111.111.111-11        | 222.222.222-22       | 1                | 5    | Excelente passageira |
| 333.333.333-33        | 222.222.222-22       | 2                | 4    | Boa viagem           |
| 444.444.444-44        | 333.333.333-33       | 3                | 5    | Muito atencioso      |
| 333.333.333-33        | 444.444.444-44       | 3                | 4    | Boa passageira       |

## **8. CHAT**

| id_solic (PK/FK) | cpf_emis (PK/FK) | cpf_dest (PK/FK) | mensagem                    | data       | hora  |
| ---------------- | ---------------- | ---------------- | --------------------------- | ---------- | ----- |
| 1                | 222.222.222-22   | 111.111.111-11   | Olá, tem vaga?              | 25/11/2026 | 15:00 |
| 1                | 111.111.111-11   | 222.222.222-22   | Sim, tenho!                 | 25/11/2026 | 15:02 |
| 2                | 222.222.222-22   | 333.333.333-33   | Posso embarcar no centro?   | 26/11/2026 | 08:10 |
| 3                | 444.444.444-44   | 333.333.333-33   | Qual o horário de saída?    | 27/11/2026 | 14:00 |
| 5                | 111.111.111-11   | 555.555.555-55   | Ainda há vagas disponíveis? | 11/12/2026 | 18:00 |

## **9. RESERVA**

| cpf_pas (PK/FK) | placa_vei (PK/FK) | id_solic (PK/FK) |
| --------------- | ----------------- | ---------------- |
| 222.222.222-22  | ABC1D23           | 1                |
| 222.222.222-22  | GHI7J89           | 2                |
| 444.444.444-44  | GHI7J89           | 3                |
| 111.111.111-11  | KLM1N23           | 6                |
| 444.444.444-44  | OPQ4R56           | 7                |



## **Entidades Fracas e Hierarquias**

Para representar corretamente a dependência existencial entre os dados e atender às restrições estruturais do projeto, foram definidas as seguintes entidades fracas e decisões de generalização no modelo:

- **PONTO_INTERMEDIARIO (`id_viagem`, `ordem`, `local`):** Entidade fraca que depende existencialmente da entidade forte **VIAGEM**. Como uma parada intermediária não faz sentido isoladamente fora de um trajeto, sua identificação exige a chave estrangeira `id_viagem` combinada com a chave parcial `ordem`, que define a sequência do percurso.
- **RASTREAMENTO (`placa_vei`, `data`, `hora`, `latitude`, `longitude`):** Entidade fraca vinculada à entidade forte **VEICULO**. Os registros de localização não possuem identificador próprio independente, sendo identificados pela chave estrangeira `placa_vei` somada à chave parcial `(data, hora)` para diferenciar cada posição geográfica capturada ao longo do tempo.
- **CHAT (`id_solic`, `cpf_emis`, `cpf_dest`, `mensagem`, `data`, `hora`):** Entidade fraca subordinada à entidade forte **SOLICITACAO**, já que o histórico de conversas só existe a partir de uma solicitação de participação (**RN10**). Cada mensagem é identificada pela chave estrangeira `id_solic` em conjunto com a chave parcial `(cpf_emis, data, hora)`.
- **Ausência de Hierarquia em USUARIO (`cpf`, `nome`, `email`, `senha`, `telefone`):** Optou-se por manter **USUARIO** como uma entidade única, sem especializá-la em subclasses como `MOTORISTA` e `PASSAGEIRO`. Conforme a **RN01**, o mesmo usuário pode atuar nos dois papéis em viagens diferentes e ambos compartilham exatamente os mesmos atributos cadastrais (**RF 01**), sendo o papel exercido definido dinamicamente pelos relacionamentos com **VIAGEM** e **SOLICITACAO**.


# **Normalização (3FN)**

Esta seção apresenta o processo de normalização aplicado ao modelo até a **Terceira Forma Normal (3FN)**, eliminando atributos multivalorados (1FN), dependências parciais (2FN) e dependências transitivas ou redundâncias (3FN). As estruturas resultantes — tanto no nível de esquema quanto na amostra de dados — estão consolidadas exclusivamente nesta etapa.

---

## **1. Síntese das Relações: Antes e Depois da Normalização (3FN)**

O quadro comparativo abaixo sintetiza a evolução estrutural de cada relação desde o modelo inicial (MER e Esquema Relacional prévio) até o esquema lógico consolidado na **Terceira Forma Normal (3FN)**:

| Relação | Antes (Não Normalizado / Pré-3FN) | Depois (Esquema em 3FN) | Síntese da Transformação |
| :--- | :--- | :--- | :--- |
| **USUARIO** | `USUARIO` (`cpf` [PK], `nome`, `email`, `senha`, `telefone`, `media_aval`, `hist_viagem`) | `USUARIO` (`cpf` [PK], `nome`, `email` [UK], `senha`, `telefone`) | Remoção de `hist_viagem` (lista multivalorada — **1FN**) e `media_aval` (dado derivado — **3FN**), ambos calculados via `VIEW`, além da definição de `email` como chave única simples (`UK`). |
| **VEICULO** | `VEICULO` (`placa` [PK], `modelo`, `cap_max`, `cpf_dono` [FK]) | `VEICULO` (`placa` [PK], `modelo`, `cap_max`, `cpf_dono` [FK]) | **Sem alterações estruturais:** já atendia integralmente à 1FN, 2FN e 3FN. |
| **LOCAL** *(Nova)* | *(Não existia; nomes de locais e coordenadas eram repetidos como texto livre)* | `LOCAL` (`id_local` [PK], `nome`, `latitude`, `longitude`) | **Entidade criada:** centraliza cada ponto geográfico e suas coordenadas, evitando repetição e dependências transitivas (**3FN**). |
| **VIAGEM** | `VIAGEM` (`id_viagem` [PK], `origem`, `destino`, `pontos_inter`, `placa_vei` [FK], `cpf_mot` [FK], `data`, `hora`) | `VIAGEM` (`id_viagem` [PK], `id_origem` [FK], `id_destino` [FK], `placa_vei` [FK], `data`, `hora`) | Extração de `pontos_inter` (**1FN**), vínculo de origem e destino com `LOCAL` (`id_origem`, `id_destino`) e remoção de `cpf_mot` pela dependência transitiva `id_viagem → placa_vei → cpf_dono` (**3FN**). |
| **PONTO_INTERMEDIARIO** | Atributo multivalorado `pontos_inter` em `VIAGEM` *(ou `PONTO_INTERMEDIARIO` (`id_viagem` [PK, FK], `ordem` [PK], `local`) no esquema prévio)* | `PONTO_INTERMEDIARIO` (`id_viagem` [PK, FK], `ordem` [PK], `id_local` [FK]) | Decomposição da lista de paradas em tuplas atômicas (**1FN**) e substituição do texto `local` pela chave estrangeira `id_local` referenciando `LOCAL` (**3FN**). |
| **SOLICITACAO** | `SOLICITACAO` (`id_solic` [PK], `id_viagem` [FK], `cpf_pas` [FK], `embarque`, `desembarque`, `data`, `hora`, `estado`) | `SOLICITACAO` (`id_solic` [PK], `id_viagem` [FK], `cpf_pas` [FK], `id_embarque` [FK], `id_desembarque` [FK], `data`, `hora`, `estado`) | Substituição dos campos textuais `embarque` e `desembarque` pelas chaves estrangeiras `id_embarque` e `id_desembarque` referenciando `LOCAL` (**3FN**). |
| **RASTREAMENTO** | `RASTREAMENTO` (`placa_vei` [PK, FK], `latitude` [PK], `longitude` [PK], `data` [PK], `hora` [PK]) | `RASTREAMENTO` (`placa_vei` [PK, FK], `data` [PK], `hora` [PK], `latitude`, `longitude`) | **Sem alterações de colunas:** mantém-se em **3FN**, restringindo a chave primária composta a `(placa_vei, data, hora)` e deixando as coordenadas como atributos descritivos. |
| **AVALIACAO** | `AVALIACAO` (`cpf_avaliador` [PK, FK], `cpf_avaliado` [PK, FK], `id_solic` [PK, FK], `nota`, `comentario`) | `AVALIACAO` (`cpf_avaliador` [PK, FK], `cpf_avaliado` [PK, FK], `id_solic` [PK, FK], `nota`, `comentario`) | **Sem alterações estruturais:** já atendia integralmente à 1FN, 2FN e 3FN. |
| **CHAT** | `CHAT` (`id_solic` [PK, FK], `cpf_emis` [PK, FK], `cpf_dest` [FK], `mensagem`, `data` [PK], `hora` [PK]) | `CHAT` (`id_solic` [PK, FK], `cpf_emis` [PK, FK], `mensagem`, `data` [PK], `hora` [PK]) | Remoção do atributo redundante `cpf_dest` devido à dependência parcial `{id_solic, cpf_emis} → {cpf_dest}` (**2FN**). |
| **RESERVA** *(Removida)* | `RESERVA` (`id_solic` [PK, FK], `cpf_pas` [FK], `placa_vei` [FK]) | *(Tabela eliminada)* | Excluída por dependência transitiva (`id_solic → id_viagem → placa_vei`) e redundância com o estado `Aceita` de `SOLICITACAO` (**3FN**). |

Com essas transformações, o modelo deixa de possuir 8 relações com redundâncias e atributos multivalorados para consolidar-se em **9 relações normalizadas em 3FN** (`USUARIO`, `VEICULO`, `LOCAL`, `VIAGEM`, `PONTO_INTERMEDIARIO`, `SOLICITACAO`, `RASTREAMENTO`, `AVALIACAO` e `CHAT`).

---

## **2. Relações que já atendiam à Terceira Forma Normal**

As entidades abaixo já satisfaziam integralmente os critérios da 1FN, 2FN e 3FN no Esquema Relacional, não exigindo decomposição ou remoção de atributos:

- **VEICULO (`placa`, `modelo`, `cap_max`, `cpf_dono`):** Possui chave primária simples (`placa`) e atributos atômicos que descrevem diretamente o veículo e seu proprietário, sem dependências funcionais entre atributos não-chave.
- **RASTREAMENTO (`placa_vei`, `data`, `hora`, `latitude`, `longitude`):** As coordenadas geográficas são atômicas, dependem da chave primária composta inteira `(placa_vei, data, hora)` para identificar a posição do veículo em um instante específico e não possuem dependência entre si. *(Nota: na amostra normalizada, `latitude` e `longitude` atuam apenas como atributos descritivos não-chave, corrigindo a marcação de PK do modelo conceitual).*
- **AVALIACAO (`cpf_avaliador`, `cpf_avaliado`, `id_solic`, `nota`, `comentario`):** Tanto a `nota` quanto o `comentario` são valores atômicos que dependem da combinação completa da chave primária composta `(cpf_avaliador, cpf_avaliado, id_solic)`, sem dependência entre a nota e o texto do comentário.

---

## **3. Relações Transformadas, Criadas ou Removidas na Normalização**

### **3.1. USUARIO (Ajuste de 1FN e 3FN — Remoção de atributo multivalorado e dado derivado)**

- **Problema identificado:** No MER e na Amostra de Dados inicial, `USUARIO` incluía `hist_viagem` (lista multivalorada de viagens, violando a **1FN**) e `media_aval` (média calculada a partir da tabela `AVALIACAO`, violando a **3FN** por dependência transitiva/derivada).
- **Solução aplicada:** Remoção de `hist_viagem` e `media_aval` da tabela física, mantendo apenas os atributos cadastrais atômicos. Ambas as informações passam a ser obtidas dinamicamente no SGBD por meio de **Visões (`VIEW`)** sobre `VIAGEM`, `VEICULO`, `SOLICITACAO` e `AVALIACAO`.

**Esquema Relacional Normalizado — USUARIO**

| Atributo | Chave |
| -------- | ----- |
| cpf      | PK    |
| nome     | —     |
| email    | UK    |
| senha    | —     |
| telefone | —     |

**Amostra de Dados Normalizada — USUARIO**

| cpf (PK)       | nome         | email             | senha    | telefone    |
| -------------- | ------------ | ----------------- | -------- | ----------- |
| 111.111.111-11 | Carlos Silva | carlos\@email.com | senha123 | 88991110001 |
| 222.222.222-22 | Ana Souza    | ana\@email.com    | senha456 | 88991110002 |
| 333.333.333-33 | Pedro Lima   | pedro\@email.com  | senha789 | 88991110003 |
| 444.444.444-44 | Maria Alves  | maria\@email.com  | senha321 | 88991110004 |
| 555.555.555-55 | João Costa   | joao\@email.com   | senha654 | 88991110005 |

---

### **3.2. LOCAL (Nova Entidade — Prevenção de Dependência Transitiva na 3FN)**

- **Problema identificado:** Armazenar descrições textuais de endereços e suas respectivas coordenadas geográficas diretamente nas tabelas `VIAGEM`, `PONTO_INTERMEDIARIO` e `SOLICITACAO` geraria repetição de localidades e dependências transitivas (ex.: `id_viagem → origem → {latitude, longitude}`), violando a **3FN**.
- **Solução aplicada:** Criação da entidade auxiliar **LOCAL**, centralizando cada ponto geográfico uma única vez com identificador próprio (`id_local`), nome e coordenadas atômicas.

**Esquema Relacional Normalizado — LOCAL**

| Atributo  | Chave |
| --------- | ----- |
| id_local  | PK    |
| nome      | —     |
| latitude  | —     |
| longitude | —     |

**Amostra de Dados Normalizada — LOCAL**

| id_local (PK) | nome               | latitude | longitude |
| ------------- | ------------------ | -------- | --------- |
| 1             | Barbalha           | -7.3100  | -39.3000  |
| 2             | Juazeiro           | -7.2100  | -39.3200  |
| 3             | Crato              | -7.2300  | -39.4100  |
| 4             | Centro de Barbalha | -7.3125  | -39.3030  |
| 5             | Lagoa Seca         | -7.2550  | -39.3210  |
| 6             | Centro do Crato    | -7.2340  | -39.4090  |
| 7             | São José           | -7.2210  | -39.3450  |
| 8             | Pimenta            | -7.2410  | -39.4180  |

---

### **3.3. VIAGEM (Ajuste de 1FN e 3FN — Decomposição de lista e remoção de dependência transitiva)**

- **Problema identificado:**
  1. **1FN:** Continha o atributo multivalorado `pontos_inter` no MER e na Amostra de Dados inicial.
  2. **3FN:** Como o motorista da viagem é obrigatoriamente o proprietário do veículo utilizado (`cpf_mot = cpf_dono`), a placa do veículo já determina quem é o motorista, gerando a dependência transitiva `id_viagem → placa_vei → cpf_mot`. Além disso, `origem` e `destino` eram textos livres sem vínculo referencial.
- **Solução aplicada:** Extração de `pontos_inter` para `PONTO_INTERMEDIARIO`, substituição de `origem` e `destino` pelas chaves estrangeiras `id_origem` e `id_destino` (referenciando **LOCAL**) e remoção da coluna redundante `cpf_mot` (obtida diretamente via `VEICULO.cpf_dono`).

**Esquema Relacional Normalizado — VIAGEM**

| Atributo   | Chave                |
| ---------- | -------------------- |
| id_viagem  | PK                   |
| id_origem  | FK → LOCAL(id_local) |
| id_destino | FK → LOCAL(id_local) |
| placa_vei  | FK → VEICULO(placa)  |
| data       | —                    |
| hora       | —                    |

**Amostra de Dados Normalizada — VIAGEM**

| id_viagem (PK) | id_origem (FK) | id_destino (FK) | placa_vei (FK) | data       | hora  |
| -------------- | -------------- | --------------- | -------------- | ---------- | ----- |
| 1              | 1              | 2               | ABC1D23        | 01/12/2026 | 07:00 |
| 2              | 3              | 1               | GHI7J89        | 02/12/2026 | 08:00 |
| 3              | 2              | 3               | GHI7J89        | 03/12/2026 | 09:00 |
| 4              | 1              | 3               | KLM1N23        | 04/12/2026 | 10:00 |
| 5              | 3              | 2               | OPQ4R56        | 15/12/2026 | 07:30 |

---

### **3.4. PONTO_INTERMEDIARIO (Ajuste de 1FN e 3FN — Decomposição do percurso e referência a LOCAL)**

- **Problema identificado:** No modelo inicial, os pontos intermediários formavam uma lista dentro de `VIAGEM` (**1FN**) e, no Esquema Relacional prévio, armazenavam o nome do local em texto livre.
- **Solução aplicada:** Cada parada passou a ocupar uma linha atômica identificada pela chave composta `(id_viagem, ordem)`, substituindo o texto `local` pela chave estrangeira `id_local` referenciando **LOCAL**.

**Esquema Relacional Normalizado — PONTO_INTERMEDIARIO**

| Atributo  | Chave                      |
| --------- | -------------------------- |
| id_viagem | PK, FK → VIAGEM(id_viagem) |
| ordem     | PK                         |
| id_local  | FK → LOCAL(id_local)       |

**Amostra de Dados Normalizada — PONTO_INTERMEDIARIO**

| id_viagem (PK/FK) | ordem (PK) | id_local (FK) |
| ----------------- | ---------- | ------------- |
| 1                 | 1          | 4             |
| 1                 | 2          | 5             |
| 2                 | 1          | 6             |
| 3                 | 1          | 7             |
| 4                 | 1          | 8             |

---

### **3.5. SOLICITACAO (Ajuste de 3FN — Padronização geográfica via LOCAL)**

- **Problema identificado:** Os campos `embarque` e `desembarque` eram armazenados como strings livres, permitindo divergências de grafia (ex.: `"Centro Barbalha"` vs. `"Centro de Barbalha"`) e impedindo o vínculo direto com coordenadas geográficas.
- **Solução aplicada:** Substituição de `embarque` e `desembarque` pelas chaves estrangeiras `id_embarque` e `id_desembarque`, ambas referenciando `LOCAL(id_local)`.

**Esquema Relacional Normalizado — SOLICITACAO**

| Atributo       | Chave                  |
| -------------- | ---------------------- |
| id_solic       | PK                     |
| id_viagem      | FK → VIAGEM(id_viagem) |
| cpf_pas        | FK → USUARIO(cpf)      |
| id_embarque    | FK → LOCAL(id_local)   |
| id_desembarque | FK → LOCAL(id_local)   |
| data           | —                      |
| hora           | —                      |
| estado         | —                      |

**Amostra de Dados Normalizada — SOLICITACAO**

| id_solic (PK) | id_viagem (FK) | cpf_pas (FK)   | id_embarque (FK) | id_desembarque (FK) | data       | hora  | estado    |
| ------------- | -------------- | -------------- | ---------------- | ------------------- | ---------- | ----- | --------  |
| 1             | 1              | 222.222.222-22 | 4                | 5                   | 25/11/2026 | 15:00 | Concluida |
| 2             | 2              | 222.222.222-22 | 6                | 1                   | 26/11/2026 | 08:00 | Concluida |
| 3             | 3              | 444.444.444-44 | 7                | 3                   | 27/11/2026 | 14:00 | Concluida |
| 4             | 4              | 555.555.555-55 | 8                | 3                   | 28/11/2026 | 17:00 | Recusada  |
| 5             | 5              | 111.111.111-11 | 3                | 2                   | 11/12/2026 | 18:00 | Pendente  |
| 6             | 4              | 111.111.111-11 | 8                | 3                   | 29/11/2026 | 17:00 | Aceita    |
| 7             | 5              | 444.444.444-44 | 3                | 2                   | 12/12/2026 | 18:00 | Aceita    |

---

### **3.6. CHAT (Ajuste de 2FN — Eliminação de dependência parcial)**

- **Problema identificado:** A chave primária composta é `{id_solic, cpf_emis, data, hora}`. Como cada solicitação (`id_solic`) envolve exclusivamente dois participantes (o passageiro em `SOLICITACAO.cpf_pas` e o motorista em `VEICULO.cpf_dono`), apenas parte da chave (`{id_solic, cpf_emis}`) já determina unicamente quem é o destinatário (`{id_solic, cpf_emis} → {cpf_dest}`), caracterizando violação da **2FN**.
- **Solução aplicada:** Remoção do atributo redundante `cpf_dest`.

**Esquema Relacional Normalizado — CHAT**

| Atributo | Chave                          |
| -------- | ------------------------------ |
| id_solic | PK, FK → SOLICITACAO(id_solic) |
| cpf_emis | PK, FK → USUARIO(cpf)          |
| mensagem | —                              |
| data     | PK                             |
| hora     | PK                             |

**Amostra de Dados Normalizada — CHAT**

| id_solic (PK/FK) | cpf_emis (PK/FK) | mensagem                    | data       | hora  |
| ---------------- | ---------------- | --------------------------- | ---------- | ----- |
| 1                | 222.222.222-22   | Olá, tem vaga?              | 25/11/2026 | 15:00 |
| 1                | 111.111.111-11   | Sim, tenho!                 | 25/11/2026 | 15:02 |
| 2                | 222.222.222-22   | Posso embarcar no centro?   | 26/11/2026 | 08:10 |
| 3                | 444.444.444-44   | Qual o horário de saída?    | 27/11/2026 | 14:00 |
| 5                | 111.111.111-11   | Ainda há vagas disponíveis? | 11/12/2026 | 18:00 |

---

### **3.7. RESERVA (Eliminação por Redundância e Violação da 3FN)**

- **Problema identificado:** A tabela `RESERVA (id_solic, cpf_pas, placa_vei)` atendia à 1FN e à 2FN, mas violava a **3FN** e era estruturalmente redundante. O identificador `id_solic` já determina `cpf_pas` e `id_viagem` em `SOLICITACAO`, e `id_viagem` determina `placa_vei` em `VIAGEM` (`id_solic → id_viagem → placa_vei`), além de duplicar a informação de vaga confirmada já representada por `SOLICITACAO.estado = 'Aceita'`.
- **Solução aplicada:** Exclusão completa da tabela `RESERVA` no modelo normalizado. O controle de vagas confirmadas passa a ser realizado diretamente pela relação `SOLICITACAO` (`estado = 'Aceita'`).

---

# **Consultas em Linguagem Natural no Esquema Normalizado (3FN)**

## **Consulta 01**
> **Pergunta:** Quais viagens estão disponíveis para uma determinada origem e destino, considerando também os pontos intermediários do percurso?

- **Resolução (3FN):** Identifica embarque e desembarque em **LOCAL** (`id_local`) e monta a sequência ordenada do trajeto unindo `id_origem`, **PONTO_INTERMEDIARIO** (`ordem`) e `id_destino` de **VIAGEM**. Filtra as viagens em que o embarque antecede o desembarque (**RN05**, **RN06**) e cujo saldo de vagas (`VEICULO.cap_max - 1` menos solicitações confirmadas em **SOLICITACAO**) seja maior que zero (**RN04**).
- **Exemplo:** De **Centro de Barbalha** para **Juazeiro**, retorna a **Viagem 1** (`01/12/2026`, com **3 vagas** disponíveis).

---

## **Consulta 02**
> **Pergunta:** Quantas vagas ainda estão disponíveis em cada viagem cadastrada, considerando a capacidade do veículo e as reservas confirmadas?

- **Resolução (3FN):** Com a remoção de `RESERVA` na 3FN, obtém a capacidade útil de passageiros em **VEICULO** (`cap_max - 1`) vinculado a **VIAGEM** (`placa_vei`) e subtrai o total de solicitações confirmadas registradas para aquela viagem em **SOLICITACAO**.
- **Exemplo:** Na **Viagem 1** (veículo `ABC1D23`, `cap_max = 5`), desconta-se o motorista (4 vagas) e 1 solicitação confirmada, restando **3 vagas disponíveis**.

---

## **Consulta 03**
> **Pergunta:** Quais passageiros estão confirmados em uma determinada viagem e quais são seus respectivos pontos de embarque e desembarque?

- **Resolução (3FN):** Filtra **SOLICITACAO** pela viagem (`id_viagem`) e pelos estados confirmados (`Aceita` ou `Concluída`), cruzando `cpf_pas` com **USUARIO** para identificar o passageiro e `id_embarque` e `id_desembarque` com **LOCAL** para obter os nomes das paradas.
- **Exemplo:** Na **Viagem 1**, retorna **Ana Souza**, com embarque em **Centro de Barbalha** e desembarque em **Lagoa Seca**.

---

## **Consulta 04**
> **Pergunta:** Quais viagens um determinado usuário já participou, identificando se atuou como motorista ou passageiro?

- **Resolução (3FN):** Substitui o atributo multivalorado `hist_viagem` (removido na 1FN) unindo as viagens vinculadas aos veículos do usuário (`VEICULO.cpf_dono` em **VIAGEM**, já que `cpf_mot` foi removido na 3FN) como **Motorista**, e suas solicitações concluídas em **SOLICITACAO** (`cpf_pas`) como **Passageiro**, complementando os locais via **LOCAL**.
- **Exemplo:** Para **Carlos Silva** (`111.111.111-11`), retorna a **Viagem 1** como **Motorista** e a **Viagem 4** como **Passageiro**.

---

## **Consulta 05**
> **Pergunta:** Qual é a média das avaliações recebidas por um determinado usuário e quais comentários foram registrados sobre ele?

- **Resolução (3FN):** Substitui o atributo derivado `media_aval` (removido na 3FN) calculando a média aritmética de `nota` em **AVALIACAO** para o usuário avaliado (`cpf_avaliado`) e listando os respectivos comentários junto à identificação do autor (`cpf_avaliador` em **USUARIO**).
- **Exemplo:** Para **Ana Souza** (`222.222.222-22`), calcula média **4,5** e exibe os comentários *"Excelente passageira"* (nota 5, Carlos Silva) e *"Boa viagem"* (nota 4, Pedro Lima).
