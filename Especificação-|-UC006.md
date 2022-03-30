**Feito por [Marcella Costa]()**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC006 |
| Atores | Principal: Cliente|
| Sumário | Autenticar o usuário dentro do sistema|
| Complexidade | Média |
| Pré-Condições | O cliente deverá realizar um login ou o sistema deve solicitar um pagamento.|
| Pós-Condições | O sistema valida o usuário para que ele possa prosseguir com o login ou o sistema prosseguir com a solicitação de pagamento.|
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1.Cliente realiza um login
2.O sistema autentica se os dados do cliente estão corretos.
3.O sistema libera o cliente para entrar no app ou realizar o pagamento.
</pre>

**Fluxo Alternativo**
<pre>
1b. O cliente digita os dados do login errado. 
2b. O sistema exibe uma mensagem de erro.
3b. O sistema solicita que o cliente insira novamente os dados de login.
</pre>

**Fluxo de Exceção**
<pre>

</pre>