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
1. O cliente acessa o aplicativo.
2. O sistema exibe o campo de pesquisa de serviços existentes.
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
7b. O cliente não confirma o agendamento.
7b1. O sistema fecha a solicitação e exibe o campo de pesquisa de serviços existentes.
</pre>

**Fluxo de Exceção**
<pre>
3b. O sistema informa que o serviço buscado não existe no sistema.
3b1. O sistema fecha a solicitação e exibe o campo de pesquisa de serviços existentes.

6b. O sistema informa que não há disponibilidade de agendamento e solicita novas informações.
6b1. Retorna ao passo 5 do fluxo principal.
</pre>