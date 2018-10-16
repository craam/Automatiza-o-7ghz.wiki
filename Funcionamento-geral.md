A rotina está dentro de um loop infinito que fica pegando o horário atual do computador e comparando com os horários pré-determinados para iniciar algum dos processo.

Antes do início do loop são definidos os horários (UT) para ligar, fazer o flip e desligar. Para o início, é verificada se a hora é exatamente a do horário de inicialização. Antes de fazer o Slew, é necessário usar a função FindHome. Como não há uma forma de saber se o telescópio já fez o home ou não, a função FindHome deve ser executada sempre na inicialização. O flip, como a inicialização, é realizado precisamente no horário determinado. O desligamento ocorre se o tracking estiver sendo realizado e se a hora atual for maior ou igual a hora de desligamento.

Se a conexão for perdida há a possibilidade dela ser recuperada e que o telescópio volte a sua rotina normal. Entretanto, o problema causado pela perda de conexão pode não ser resolvido, e há a possibilidade de que seja necessária um reconexão manual.

A documentação das funções usa o padrão [JSDoc](http://usejsdoc.org/)