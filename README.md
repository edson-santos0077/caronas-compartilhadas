## 1. Identificação
**Instituição:** Universidade Federal do Cariri (UFCA)

**Curso:** Bacharelado em Engenharia de Software

**Disciplina:** Banco de Dados

**Professor:** Dr. Rafael Will M. de Araujo

**Trabalho:** Trabalho Prático 1 (TP1)

## 2. Problema identificado
O deslocamento diário de estudantes e trabalhadores na região do Cariri muitas vezes envolve trajetos semelhantes realizados separadamente em veículos particulares. Essa situação representa uma oportunidade para o compartilhamento de caronas, que poderia contribuir para a redução dos custos de transporte e da quantidade de veículos em circulação.

Entretanto, a falta de uma organização adequada das informações sobre motoristas, passageiros, veículos e trajetos dificulta a identificação de pessoas com interesses de deslocamento em comum, além de comprometer a organização e a segurança dessas viagens.

## 3. Objetivo do projeto
Projetar um banco de dados para um sistema de caronas compartilhadas, com o propósito de organizar e armazenar informações sobre usuários, veículos, viagens e solicitações de participação.

A modelagem deverá permitir o gerenciamento das relações entre motoristas e passageiros, o controle de vagas disponíveis, o registro das participações e o armazenamento de informações relacionadas às viagens, garantindo a integridade, consistência e organização dos dados.
## 4. Funcionalidades
**RF 01 - Cadastro de usuário**

O sistema deve permitir que novos usuários realizem seu cadastro informando dados pessoais, como CPF, nome completo, e-mail, telefone e senha.

**RF 02 - Cadastro de viagem**

O sistema deve permitir que os motoristas registrem uma viagem que contenha origem, destino, veículo utilizado, hora e data.

**RF 03 - Cadastro de veículo**

O sistema deve permitir que os motoristas cadastrem um veículo utilizado para viagens, abrangendo especificidades como capacidade máxima de pessoas, modelo e placa.

**RF 04 - Pesquisa por viagens**

O sistema deve permitir que passageiros pesquisem por viagens com um percurso que seja compatível com a origem e o destino desejados pelo passageiro e que possua pontos intermediários próximos à sua localidade.

**RF 05 - Solicitação de participação em viagem**

O sistema deve permitir que passageiros solicitem participação em uma determinada viagem com vagas disponíveis, informando qual seu local de embarque e desembarque.

**RF 06 - Gerenciamento de solicitações**

O sistema deve permitir que o motorista analise as solicitações de participação e decida se recusa ou aceita a solicitação. 

**RF 07 - Reserva de vaga em uma viagem**

O sistema deve reservar uma vaga em uma determinada viagem após uma solicitação de participação de um passageiro ser aceita pelo motorista, evitando que o número de reservas de vaga ultrapasse a capacidade máxima do veículo.

**RF 08 - Acompanhamento da localização**

O sistema deve permitir que os usuários que compartilham uma viagem, seja passageiro ou motorista, possam acompanhar a localização um do outro em tempo real desde da reserva de vaga efetuada até a chegada no destino pretendido.

**RF 09 - Avaliações de usuário**

O sistema deve permitir que usuários que compartilharam uma mesma viagem avaliem uns aos outros, com um sistema de nota e comentários individuais. Essa avaliação fica pública para consulta de outros usuários do sistema.

**RF 10 - Chat de conversa**

O sistema deve permitir que usuários que têm intenção de compartilhar uma viagem possam se comunicar por chat, desde o momento da solicitação de participação feita pelo passageiro até o desembarque desse mesmo passageiro.

**RF 11 - Cancelamento de reserva de vaga e solicitação de participação.**

O sistema deve permitir que usuários com motivo pra 
desistência possam cancelar a solicitação de participação 
ou reserva de vaga em um determinada viagem.

## 5. Regras de negócio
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

A aceitação de uma solicitação pelo motorista deverá 
reservar uma vaga na viagem.

**RN08**	

O passageiro deverá confirmar o embarque para registrar sua participação efetiva na viagem.

**RN09**	

Somente usuários que efetivamente compartilharam uma viagem poderão avaliar uns aos outros.

**RN10**

O chat de conversa entre usuários se inicia com a solicitação de participação do passageiro e se encerra após desembarque efetuado desse passageiro.

**RN11**

Usuários devem utilizar informações verídicas para cadastro no sistema e dados de contato atualizados e em funcionamento.

**RN12**

Somente usuários com participação em uma mesma viagem têm 
acesso a localização em tempo real uns dos outros.

**RN13**

Localização em tempo real só é compartilhada entre 
usuários durante o período de tempo da viagem.

## 6. Integrantes

Arthur Barros de Sá

Edson Oliveira Santos

Eliseu Oliveira Ferreira

Marcos Vinicius Tavares Batista

Tadeu Coelho de Vasconcelos

## 7. Modelagem do Banco de Dados
