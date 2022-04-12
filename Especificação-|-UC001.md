**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC001 |
| Atores | Principal: Cliente|
| Sumário | Realizar agendamento de um serviço |
| Complexidade | Baixa |
| Pré-Condições | O sistema deve exibir o campo de pesquisa de serviços e o formulário de agendamento e o usuário deve estar logado|
| Pós-Condições | O sistema deve armazenar as informações do agendamento, notificar o cliente e o prestador de serviço |
| Ponto de Inclusão | UC006 - Autenticar Usuário. |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O cliente acessa o aplicativo e realiza o login.
2. O sistema valida o login e exibe o campo de pesquisa de serviços existentes.
3. O cliente busca pelo serviço desejado.
4. O sistema exibe o formulário de agendamento.
5. O cliente preenche o formulário com as informações necessárias.
6. O sistema informa que há disponibilidade de agendamento e solicita a confirmação.
7. O cliente confirma o agendamento.
8. O sistema armazena as informações do agendamento.
9. O sistema notifica o cliente e o prestador de serviço.
</pre>

**Fluxo Alternativo**
<pre>
2b. Login inválido
2b1. O sistema informa que as informações de login estão incorretas.
2b2. Retorna ao passo 1 do fluxo principal.

4b. Serviço inexistente
4b1. O sistema informa que o serviço buscado não existe no sistema.
4b2. Retorna ao passo 3 do fluxo principal.

6b. Serviço indisponível
6b1. O sistema informa que não há disponibilidade de agendamento e solicita novas informações.
6b2. Retorna ao passo 5 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
7b. O cliente não confirma o agendamento.
7b1. Retorna ao passo 2 do fluxo principal.
</pre>
