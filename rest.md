## O que é REST?

Representacional State Transer(Trasferência de estado representacional)

## Os 6 princípios do REST

### 1. Cliente-Servidor

Cliente e servidor são INDEPENDENTES.

EX: Pizzaria

- Cliente vai fazer o pedido.
- Cozinha prepara.
- Eles não precisam saber como o outro funciona.

No mundo DEV:
- Front-end faz a requisição
Back- end responde

### 2. Stateless(Sem estado)

O servidor **não guarda informações de requisções anteriores**.

Cada requisição PRECISA conter ** todas as informações necessárias**.

Ex: Também pizzaria.

- Cada pedido deve conter todos os detalhes.
- Não se impota com o que foi pedido anteriormente.

---- 

### 3. Cache

As respostas **PODEM** ser armazenadas para reutilização.

Ex:

- Você pergunta ao vizinho sobre o trânsito.
- Ele confere, responde.
- Se eu perguntar novamente depois, ele pode reutilizar a resposta.

### 4. Interface Uniforme (Coração do REST)

- Devem seguir um contrato padronizado.
- Métodos HTTP têm um significado claro.
- Respostas são padronizadas (ex: 404(not found), 200(ok), 500(Erro Interno de servidor))

- Get -> Buscar
- Post -> Criar
- Put > Atualizar
- Delete -> Apagar

/buscarPedido seria errado pois fica redundante, pois o get já nos informa que será uma busca

/pedidos ok, pois o verbo já está imbutido no método HTTP.

---

### . Sistemas em Camadas

O cliente **não sabe o que acontece entre ele e servidor**.

Pode haver:
- Load balancer
- Firewall
- Cache

O que importa é que a resposta chegue.

---

### 6. Código sob Demanda

O servidor PODE enviara código para o cliente executar.
Ex: HTML, css, js.