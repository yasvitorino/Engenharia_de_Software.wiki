### Diagrama de Domínio 

![](https://raw.githubusercontent.com/yasvitorino/Engenharia_de_Software/main/wiki_images/Diagrama_dominio.jpg)



### Dicionário de Dados - Pagamento:
**Feito por [Yasmin Vitorino](https://github.com/yasvitorino)** <br /> 
<br />
Pagamento deve conter os seguintes parâmetros:

* Data do pagamento, indicando a data que o pagamento foi realizado
* Valor cobrado no serviço
* Campo indicando se o cliente precisa de troco
* Valor do Troco
* Forma de pagamento escolhido pelo cliente (pelo app ou em dinheiro)
* Tipo de pagamento escolhido pelo cliente, Pix ou Cartão de crédito, para pagamento pelo app, ou NULL, para pagamento em dinheiro. <br />


    ### Pagamento = data_pagamento + val_cob + val precisa_troco + troco + forma_pagamento + tipo_pagamento  
<br />


|  | Pagamento |
| ------ | ------ |
| data_pagamento | Tipo: Data (MM/YYYY) |
| val_cob| Tipo: Númerico  |
| precisa_troco | Tipo: binário  |
| troco | Tipo: Númerico  |
| forma_pagamento| Tipo: 'Pagamento pelo App' , 'Dinheiro'  |
| tipo_pagamento| Tipo: Null (para pagamento em dinheiro), 'PIX' (para pagamento pelo App), 'Cartão de Crédito' (para pagamento pelo App) | <br /> <br />


<br /> 



### Dicionário de Dados - Serviço:
**Feito por [Yasmin Vitorino](https://github.com/yasvitorino)** <br /> 

Serviço deve conter os seguintes parâmetros:
* Nome do serviço escolhido
* Descrição do serviço, detalhamento do que foi solicitado pelo cliente (ex: Montar estante, instalar chuveiro) <br /> 

    ### Serviço: nome_servico + descricao_servico <br /> 




|  | Serviço |
| ------ | ------ |
| nome_servico | Tipo: ‘Pedreiro’ , ‘Eletricista’ , ‘Pintor’ , ‘Encanador’ , ‘Chaveiro’ , ‘Jardineiro’ , ‘Mecânico’ , ‘Montador’|
| descricao_servico |Tipo: Alfabético|


