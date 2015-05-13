#### Reabertura de Períodos:

Quando um período se encerra, ele não pode ser reaberto de maneira natural dentro da ferramenta, ou seja, uma vez encerrado o período, seus dados não podem ser mais alterados.

Entretanto, existem casos onde há a necessidade da reabertura de um período já encerrado para que algo seja incluído ou alterado e assim os valores de finalização do período sejam contabilizados.

Para tal processo deixo então o passo-a-passo, via banco, para a execução da reabertura de um período.

1- Elimine as flags do fechamento do período a ser reaberto:

`UPDATE financial_periods fp SET fp.last_edition = NULL, cfp.losed= b'0', fp.id_closing = NULL WHERE fp.id = <id_periodo_a_ser_aberto>;`

2- Deleta o fechamento referenciado pelo período encerrado:

`DELETE FROM closings WHERE id = <id_do_fechamento_que_encerrou_o_período>;`

3- Devolva aos movimentos o status de pago:

`UPDATE movements m SET m.movement_state_type = 0 WHERE m.id_financial_period = <id_periodo_a_ser_aberto>;`

4- (**Opcional**) Se houver a necessidade de colocar movimentos no período reaberto, use o SQL abaixo:

`UPDATE movements mv SET mv.id_financial_period = <id_periodo_desejado> WHERE mv.code IN ('<codigo_dos_movimentos>');`