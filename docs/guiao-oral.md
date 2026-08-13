# Guião Oral — Apresentação RoboNet UJAC

**Projecto:** RoboNet UJAC  
**Disciplina:** PTP III — Projecto Tecnológico e Profissional III  
**Universidade:** UJAC — Universidade Joaquim Alberto Chissano  
**Docente:** Msc. Armando Correia  
**Duração:** 2 a 3 minutos

**Membros do Grupo:**
- Alípio Anderson Moisés Paco (Código: 2024080003)
- Jocar Célio Elias (Código: 2024080038)

---

## Guião Completo (texto para falar)

---

### 1. Nome do Projecto (~10 segundos)

> "O nosso grupo propõe o projecto **RoboNet UJAC** — uma plataforma digital integrada que combina controlo remoto de um carrinho robótico com uma rede social académica para a comunidade universitária da UJAC."

---

### 2. Contexto e Problema (~25 segundos)

> "O problema ocorre na **UJAC**, onde a equipa de robótica desenvolve um carrinho robótico. Actualmente, a equipa não possui qualquer equipamento ou sistema dedicado para o seu controlo remoto, sendo os testes feitos apenas de forma física manual directa no hardware. Além disso, **não existe uma plataforma digital** que permita controlar o carrinho à distância, nem partilhar conteúdos com a comunidade académica."

---

### 3. Utilizador Afectado (~10 segundos)

> "Os utilizadores afectados são os **membros da equipa de robótica**, que não possuem uma interface de controlo remoto, e os **restantes estudantes e docentes da UJAC**, que não têm forma de acompanhar ou participar no projecto."

---

### 4. Consequência da Situação Actual (~15 segundos)

> "Como consequência, o projecto de robótica da UJAC fica **isolado**, com limitações no controlo do protótipo, sem visibilidade para a comunidade académica, sem canal de comunicação integrado, e sem possibilidade de colaboração ou demonstração remota."

---

### 5. Objectivo da Solução (~20 segundos)

> "O objectivo da primeira versão é **criar uma plataforma web** que permita:  
> 1. Controlar remotamente o carrinho robótico a partir de qualquer browser;  
> 2. Ver em tempo real o estado e a telemetria básica do carrinho;  
> 3. Partilhar publicações e acompanhar o projecto numa rede social interna da UJAC."

---

### 6. Funcionalidades Essenciais (~20 segundos)

> "As funcionalidades da primeira versão são:  
> 1. Controlo remoto com cinco comandos: frente, trás, esquerda, direita e parar;  
> 2. Transmissão do estado do carrinho em tempo real;  
> 3. Autenticação de utilizadores com controlo de acesso por função;  
> 4. Feed social de publicações da comunidade;  
> 5. Histórico de sessões de controlo."

---

### 7. Fluxo dos Dados (~25 segundos)

> "O fluxo funciona da seguinte forma:  
> O utilizador clica num botão de direcção no dashboard web. O comando é enviado ao servidor via **WebSocket** em tempo real. O servidor valida a sessão e publica uma mensagem no **broker MQTT**. O carrinho (Arduino ou Raspberry Pi) recebe a instrução via MQTT e activa os motores. O resultado — o movimento do carrinho — é visível fisicamente e o estado é actualizado no dashboard."

---

### 8. Componentes da Arquitectura (~20 segundos)

> "Os componentes são: um **frontend web** para controlo e feed social; um **backend** com API REST e servidor WebSocket; um **broker MQTT** para a comunicação com o carrinho IoT; uma **base de dados** para armazenar utilizadores, publicações e histórico; e o **carrinho robótico IoT** com firmware MQTT."

---

### 9. Como Demonstraremos o Funcionamento (~15 segundos)

> "Demonstraremos o funcionamento mostrando um utilizador a fazer login na plataforma, a clicar nos botões de direcção, e o carrinho a mover-se fisicamente em resposta. Mostraremos também o registo da sessão guardado na base de dados."

---

### 10. Principal Risco e Mitigação (~20 segundos)

> "O principal risco é a **latência ou falha da rede Wi-Fi** durante o controlo. Para reduzir esse risco, implementaremos um **watchdog no firmware**: se o carrinho não receber um comando durante dois segundos, para automaticamente. Além disso, usaremos WebSocket e MQTT — protocolos de baixa latência — para minimizar atrasos."

---

## Guião de Verificação Final

Antes de apresentar, confirme:

- [x] A apresentação começa pelo nome do projecto e pelo problema.
- [x] O grupo não começa por enumerar tecnologias.
- [x] A explicação dura entre dois e três minutos.
- [x] Todos os membros conhecem o problema e a solução.
- [x] O diagrama da arquitectura pode ser explicado.
- [x] O resultado esperado é observável (carrinho move-se em resposta ao comando).

---

## Frase-Resumo (preenchida)

> "O nosso grupo propõe o projecto **RoboNet UJAC**. O problema ocorre na **UJAC** e afecta **a equipa de robótica e os estudantes interessados**. Actualmente, **a equipa não tem qualquer sistema dedicado de controlo remoto e a universidade não possui uma plataforma digital de comunicação**, causando **isolamento do projecto, limitação de manuseamento e falta de visibilidade**. A primeira versão pretende **fornecer controlo remoto do carrinho e uma rede social académica** através de **uma plataforma web com WebSocket e MQTT**. O fluxo principal será: **comando no browser -> WebSocket -> servidor -> MQTT -> carrinho -> movimento físico**. Os componentes serão: **frontend web, backend, broker MQTT, base de dados e carrinho IoT**. Demonstraremos o funcionamento através de **uma sessão ao vivo em que um utilizador controla o carrinho remotamente na arena**. O principal risco é **a latência da rede**, que será reduzido por **watchdog no firmware e uso de WebSocket e MQTT**."
