# RDMSYS Central

Painel que administra outros sistemas à distância: quem pode entrar, o que está no ar, quais chaves de API valem e quais tabelas de referência cada um usa.

**Python · FastAPI · SQLAlchemy · PostgreSQL · React · TypeScript**

![Tela inicial do Central, com o modo do sistema, os cartões de valores e as pendências](prints/inicio.png)

*Todos os prints usam dados fictícios.*

> Este repositório é a apresentação do projeto. O código fica em um repositório privado, porque compartilha a base técnica com produtos comerciais. Posso mostrar o sistema funcionando e percorrer o código em uma entrevista.

## O problema

Cada sistema tem os próprios usuários, sessões e cadastros. Para tirar o acesso de uma pessoa ou parar um sistema para manutenção, é preciso entrar em cada um. O Central faz isso de um lugar só, com três exigências:

- **O sistema continua funcionando se o Central cair.** Ele guarda o último estado recebido no próprio banco.
- **A tela só mostra como feito o que o sistema confirmou.** Um pedido aparece como pedido até a resposta chegar.
- **Tudo fica registrado:** quem pediu, quando, por qual motivo e o que o sistema respondeu.

A primeira versão administra o RDMSYS Clientes Prospect, um sistema de prospecção comercial.

## O que ele faz

| | |
|---|---|
| **Modos do sistema** | Ativo, em manutenção ou bloqueado, com mensagem aos usuários e volta programada |
| **Pessoas e sessões** | Reúne os logins da mesma pessoa, bloqueia em um sistema ou em todos e encerra sessões |
| **Chaves de API** | Gera, limita e cancela. A chave completa aparece uma única vez |
| **Tabelas compartilhadas** | Rascunho, prévia do antes e depois, versão publicada e acompanhamento da entrega |
| **Auditoria** | Consulta por período, pessoa e evento. A aplicação não consegue alterar nem apagar registros |
| **Aviso por e-mail** | Um por queda de contato, e só um, até o sistema voltar |

| Usuários e bloqueios | Prévia antes de publicar |
|---|---|
| ![Lista de usuários, com um bloqueio confirmado e outro aguardando o sistema](prints/usuarios.png) | ![Prévia da publicação, com o antes, o depois e o sistema afetado](prints/previa-da-publicacao.png) |
| **Bloqueio com senha, motivo e nome do sistema** | **Auditoria com a resposta do sistema** |
| ![Janela de bloqueio do sistema](prints/bloquear-o-sistema.png) | ![Lista da auditoria](prints/auditoria.png) |

<details>
<summary>Mais telas: chaves de API, tema escuro e celular</summary>

![Chaves de API com o uso do dia](prints/acesso-a-api.png)
![Tela inicial no tema escuro](prints/inicio-tema-escuro.png)
<img src="prints/inicio-no-celular.png" alt="Tela inicial no celular" width="300">

</details>

## Como funciona

```mermaid
sequenceDiagram
    participant A as Administrador
    participant C as Central
    participant S as Sistema administrado
    A->>C: Bloquear o sistema (senha, motivo, nome)
    C->>C: Grava pedido, estado versão 8 e auditoria na mesma transação
    C-->>A: Pedido
    S->>C: Sincronizar (apliquei a versão 7)
    C-->>S: Estado versão 8: bloqueado
    S->>S: Grava o estado e encerra as sessões
    S->>C: Sincronizar (apliquei a versão 8)
    C-->>A: Confirmado
```

O sistema sempre chama o Central, a cada 15 segundos, e nunca o contrário. Assim ele pode ficar atrás de um roteador, sem abrir porta.

## Decisões técnicas

| Problema | Solução |
|---|---|
| Mensagem repetida, perdida ou fora de ordem | O estado vai inteiro e numerado (**Snapshot** com versão). Repetir não muda nada, e versão antiga é descartada |
| Gravar o pedido e não conseguir avisar, ou o contrário | **Transactional Outbox**: pedido, estado e auditoria na mesma transação do PostgreSQL |
| Escrita pela metade | **Unit of Work**: uma transação por caso de uso |
| Rota nova sem controle de acesso | A API não sobe se alguma rota não declarar a permissão |
| Auditoria adulterada | O usuário da aplicação no banco não tem `UPDATE` nem `DELETE` nela |
| Dois pedidos simultâneos com a mesma versão | `SELECT ... FOR UPDATE` na linha do sistema |
| Código e documentação da API divergentes | O contrato OpenAPI é a fonte: gera o cliente TypeScript, e um teste compara as respostas com ele |

**Segurança:** senhas em Argon2id, segundo fator obrigatório (TOTP), credenciais e chaves guardadas só como hash e nova confirmação da senha nas ações críticas.

**Descartados de propósito:** fila de mensagens, WebSocket e biblioteca compartilhada entre os sistemas. Com dois sistemas e uma meta de 30 segundos para a mudança valer, um servidor de mensagens ou uma conexão permanente custariam mais do que resolvem.

## Testes

- **Backend:** 119 testes em PostgreSQL de verdade, sem banco simulado, com 97% de cobertura.
- **Ponta a ponta:** 10 testes no navegador, do primeiro acesso à auditoria. Um deles confere contraste e rolagem lateral em todas as telas, nos dois temas, no computador e no celular.
- **A cada push na `main` e a cada pull request:** formatação, lint, tipos (`mypy --strict` e TypeScript), testes e imagem Docker.

## Como foi feito

Desenvolvi o Central com o Claude Code, assistente de programação da Anthropic, que escreveu o código e os testes.

Meu trabalho foi o de dono do produto e responsável pelas decisões: escrevi a especificação inicial, defini as regras de negócio e de tela, escolhi o que entrava em cada versão, testei cada etapa integrada a um sistema real e só liberei a seguinte depois de aprovar a anterior. Algumas regras nasceram desses testes, como a volta programada do sistema e o aviso de rascunho sem publicar.

Cada etapa teve uma especificação escrita antes do código, com critérios de aceite ligados aos testes.

## Situação

Versão 0.5.0, completa para um sistema, rodando em computador local. As próximas fases são a integração com um ERP e a publicação na nuvem.

## Autor

**Rogério Merlotti**, desenvolvedor de sistemas com 18 anos de experiência em Delphi, SQL Server e PostgreSQL, ampliando a atuação para Python. [LinkedIn](https://www.linkedin.com/in/rogeriomerlotti-ti)
