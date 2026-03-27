# Mascara-de-Rede
# Atividade Prática: Máscaras de Sub-Rede e Endereçamento IP

**Nome:** *Enzo dos Santos Fonseca*
**Data:** *26/03/2026*

---

## Caminho A — FLSM (Máscara Fixa)

### A1. Escolha da Máscara Única (Etapa 1)

- **Setor com maior número de estações:** *25*
- **Total de endereços necessários nesse setor** (estações + gateway + rede + broadcast): *28*
- **Bits de host necessários (n):** *5*
- **Máscara escolhida para todas as sub-redes:** *255.255.255.224* / *27*
- **Tamanho do bloco (2ⁿ):** *32*

### A2. Tabela de Planejamento de Sub-Redes — FLSM (Etapa 2)

Distribua as sub-redes sequencialmente a partir de `200.221.30.0`, utilizando a **mesma máscara** para todos os setores:

| Setor | Estações | Máscara de Sub-Rede | CIDR | End. de Rede | Primeiro IP Utilizável | Último IP Utilizável | End. de Broadcast |
|---|---|---|---|---|---|---|---|
| Produção | 25 |255.255.255.224|/27|200.221.30.0|200.221.30.1|200.221.30.30|200.221.30.31|
| Vendas | 20 |255.255.255.224|/27 |200.221.30.32|200.221.30.33|200.221.30.62|200.221.30.63|
| RH | 5 |255.255.255.224 |/27|200.221.30.64|200.221.30.65|200.221.30.94|200.221.30.95|
| Marketing | 5 |255.255.255.224|/27|200.221.30.96|200.221.30.97|200.221.30.126|200.221.30.127|
| Gerência | 2 |255.255.255.224|/27|200.221.30.128|200.221.30.129|200.221.30.158|200.221.30.159|

### A3. Verificação — FLSM (Etapa 3)

#### A3.1 Nenhuma sub-rede se sobrepõe a outra?

*Sim, pois cada rede começa onde a outra termina, por exemplo a rede de broadcast acaba em final 31 e o proximo endereço de rede no 32 e isso segue de 32 em 32 até o final.*

#### A3.2 Cada sub-rede comporta todos os hosts necessários?

*Sim pois a mascara oferece 30 ips por sub-rede*

#### A3.3 Todos os endereços estão dentro da faixa `200.221.30.0/24`?

*Sim pois a faixa original vai até .255 e a ultima rede de broadcast termina com final .159 ficando no limite permitido*

#### A3.4 Quantos endereços ficaram sem uso (fora das sub-redes)?

*Ficaram sobrando 96 endereços. A faixa tinha 256 e foram usados 160 restando 96*

#### A3.5 Quantos endereços foram desperdiçados dentro das sub-redes?

*(Para cada setor, calcule: hosts utilizáveis da sub-rede − (estações + gateway). Some os valores.)*

| Setor | Hosts Utilizáveis | Estações + Gateway | Desperdício |
|---|---|---|---|
| Produção |30|26|4|
| Vendas |30|21|9|
| RH |30|6|24|
| Marketing |30|6|24|
| Gerência |30|3|27|
| **Total** |150|62|88|

---

## Caminho B — VLSM (Máscara Variável)

### B1. Análise de Requisitos por Setor (Etapa 1)

> **Lembrete:** Ordene os setores do maior para o menor número de estações.

#### Produção (25 estações)

- **Total de endereços necessários** (estações + gateway + rede + broadcast): *28*
- **Bits de host necessários (n):** *5*
- **Máscara de sub-rede:** *255.255.255.224* / *27*
- **Tamanho do bloco (2ⁿ):** *32*

#### Vendas (20 estações)

- **Total de endereços necessários** (estações + gateway + rede + broadcast): *23*
- **Bits de host necessários (n):** *5*
- **Máscara de sub-rede:** *255.255.255.224* / *27*
- **Tamanho do bloco (2ⁿ):** *32*

#### RH (5 estações)

- **Total de endereços necessários** (estações + gateway + rede + broadcast): *8*
- **Bits de host necessários (n):** *3*
- **Máscara de sub-rede:** *255.255.255.248* / */29*
- **Tamanho do bloco (2ⁿ):** *8*

#### Marketing (5 estações)

- **Total de endereços necessários** (estações + gateway + rede + broadcast): *8*
- **Bits de host necessários (n):** *3*
- **Máscara de sub-rede:** *255.255.255.248* / *29*
- **Tamanho do bloco (2ⁿ):** *8*

#### Gerência (2 estações)

- **Total de endereços necessários** (estações + gateway + rede + broadcast): *5*
- **Bits de host necessários (n):** *3*
- **Máscara de sub-rede:** *255.255.255.248* / *29*
- **Tamanho do bloco (2ⁿ):** *8*

### B2. Tabela de Planejamento de Sub-Redes — VLSM (Etapa 2)

Distribua as sub-redes sequencialmente a partir de `200.221.30.0`, utilizando a **máscara mais específica** para cada setor:

| Setor | Estações | Máscara de Sub-Rede | CIDR | End. de Rede | Primeiro IP Utilizável | Último IP Utilizável | End. de Broadcast |
|---|---|---|---|---|---|---|---|
| Produção | 25 |255.255.255.224|/27|200.221.30.0|200.221.30.1|200.221.30.30|200.221.30.31|
| Vendas | 20 |255.255.255.224|/27|200.221.30.32|200.221.30.33|200.221.30.62|200.221.30.63|
| RH | 5 |255.255.255.248|/29|200.221.30.64|200.221.30.65|200.221.30.70|200.221.30.71|
| Marketing | 5 |255.255.255.248|/29|200.221.30.72|200.221.30.73|200.221.30.78|200.221.30.79|
| Gerência | 2 |255.255.255.248|/29|200.221.30.80|200.221.30.81|200.221.30.86|200.221.30.87|

### B3. Verificação — VLSM (Etapa 3)

#### B3.1 Nenhuma sub-rede se sobrepõe a outra?

*Sim, a alocação segue o mesmo principio do primeiro caso a diferença e a forma sequencial dos blocos*

#### B3.2 Cada sub-rede comporta todos os hosts necessários?

*Sim a rede /27 oferece 30 ips e a /29 oferece 6 ips que comporta perfeitamente os setores*

#### B3.3 Todos os endereços estão dentro da faixa `200.221.30.0/24`?

*Sim pois a faixa original vai até .255 e a ultima rede de broadcast termina com final .87 ficando no limite permitido*

#### B3.4 Quantos endereços ficaram sem uso?

*Ficaram sobrando 168 endereços. A faixa tinha 256 e foram usados 88 restando 168*

---

## Comparação FLSM × VLSM (Etapa 4)

Preencha a tabela abaixo com os totais obtidos em cada caminho:

| Métrica | FLSM | VLSM |
|---------|------|------|
| Máscara(s) utilizada(s) |/27|/27 e /29|
| Total de endereços alocados |160|88|
| Total de endereços sem uso (fora das sub-redes) |96|168|
| Total de endereços desperdiçados (dentro das sub-redes) |88|16|

---

## Questões para Reflexão

### Questão 1

**Com base na tabela comparativa, explique por que o VLSM é mais eficiente que o FLSM no aproveitamento de endereços IP. Em quais cenários o FLSM ainda poderia ser a melhor escolha?**

*O VSLM é mais eficiente pois ele abre menos espaço para desperdício porém quando as redes são muito parecidas o que simplifica a configuração pois só é necessário uma mascára*

### Questão 2

**Considerando a solução VLSM, se a empresa precisasse criar um novo departamento com 10 estações, seria possível acomodá-lo na faixa restante? Justifique indicando a sub-rede que seria utilizada.**

*Sim, seria perfeitamente possível e com folga. Para 10 estações, somando o IP do gateway, da rede e de broadcast, precisamos de 13 endereços totais. O menor bloco possível para acomodar 13 endereços é o de 16 (máscara /28). Como no cenário VLSM alocamos até o IP .87, a nova rede começaria no endereço 200.221.30.88/28. Os endereços iriam do .88 (Rede) até o .103 (Broadcast), utilizando a faixa de forma super otimizada.*

### Questão 3

**Considerando a solução FLSM, seria possível acomodar esse mesmo novo departamento na faixa restante? Compare com a resposta anterior.**

*No FLSM, a nova rede também seria possível, mas ocuparia obrigatoriamente um bloco fixo de 32 endereços (máscara /27). Iniciando em 200.221.30.160/27, esse modelo desperdiçaria 21 endereços IP para atender apenas 11 dispositivos, demonstrando sua baixa escalabilidade em comparação ao VLSM.*

### Questão 4

**Qual é a função do endereço de broadcast em uma sub-rede? Cite um exemplo de protocolo que o utiliza.**

*O endereço de broadcast serve para enviar uma informação simultaneamente a todos os dispositivos de uma sub-rede. Ele é essencial para protocolos como o ARP, que busca o endereço físico (MAC) de um IP na rede local, e o DHCP, que localiza servidores para atribuição automática de endereços.*

### Questão 5

**Em uma rede real, por que é importante reservar pelo menos um endereço IP para o gateway da sub-rede?**

*O gateway é o endereço da interface do roteador que conecta a sub-rede ao mundo exterior. Ele é indispensável para que os dispositivos consigam se comunicar com redes externas ou com a Internet; sem um IP de gateway reservado, o tráfego fica restrito apenas aos computadores da mesma rede local.*
