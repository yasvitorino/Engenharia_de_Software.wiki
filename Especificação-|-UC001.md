**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC001 |
| Atores | Principal: Cliente|
| Sumário | Realizar agendamento de um serviço |
| Complexidade | Baixa |
| Pré-Condições | O sistema deve exibir o campo de pesquisa de serviços e o formulário de agendamento |
| Pós-Condições | O sistema deve armazenar as informações do agendamento, notificar o cliente e o prestador de serviço |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O cliente acessa o aplicativo e realiza o login.
2. O sistema valida o login.
3. O sistema exibe o campo de pesquisa de serviços existentes.
4. O cliente busca pelo serviço desejado.
5. O sistema exibe o formulário de agendamento.
6. O cliente preenche o formulário com as informações necessárias.
7. O sistema informa que há disponibilidade de agendamento e solicita a confirmação.
8. O cliente confirma o agendamento.
9. O sistema armazena as informações do agendamento.
10. O sistema notifica o cliente e o prestador de serviço.
</pre>

**Fluxo Alternativo**
<pre>
7b. O cliente não confirma o agendamento.
7b1. Retorna ao passo 2 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
2b. Login inválido
2b1. O sistema informa que as informações de login estão incorretas.
2b2. Retorna ao passo 1 do fluxo principal.

5b. Serviço inexistente
5b1. O sistema informa que o serviço buscado não existe no sistema.
5b2. Retorna ao passo 4 do fluxo principal.

7b. Serviço indisponível
7b1. O sistema informa que não há disponibilidade de agendamento e solicita novas informações.
7b2. Retorna ao passo 6 do fluxo principal.
</pre>