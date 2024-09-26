O Ōrig realiza uma checagem e obtenção automática da taxa de câmbio sempre que o usuário seleciona a moeda dólar. Essa atualização é feita por meio de uma consulta ao [Banco Central do Brasil](https://www.bcb.gov.br) (BACEN), que fornece o valor mais recente da PTAX (Taxa de Câmbio de Referência).

### Por que, em alguns casos, o valor apresentado é referente a um dia anterior?
A PTAX é calculada diariamente pelo BACEN com base na média das taxas informadas pelas instituições financeiras ao longo do dia. No entanto, o valor final da PTAX só é definido ao final do dia útil bancário, e sua atualização pelo BACEN ocorre geralmente entre 13h e 14h (horário de Brasília).E sabendo disso, o Ōrig foi programado para verificar o dia e horário atual e, com base nisso, apresentar o valor mais recente disponível. 

### Funcionamento em diferentes dias da semana.
- **Segunda-feira**: Durante o fim de semana o BACEN não atualiza a PTAX, o que faz com que até às 13h da segunda, o valor mais recente da PTAX seja a disponibilizada na sexta-feira anterior. Portanto, caso a consulta seja feita na segunda-feira, o sistema apresenta a taxa referente à sexta-feira anterior. 
  - Nesse caso, o Ōrig exibirá mensagem: *"O valor é referente à sexta-feira, dia DD/MM."*

- **Demais dias úteis**: Se a consulta for realizada antes de 13h30, o valor exibido será o do dia anterior.
  -  Nesse caso, o Ōrig exibirá mensagem: *"O valor é referente a ontem, dia DD/MM."*

- Após 13h30, o sistema exibe a cotação do próprio dia.
  -  Nesse caso, o Ōrig exibirá mensagem: *"O valor é referente a hoje, dia DD/MM."*

### Tratamento de erros: o que acontece quando a consulta falha?
Caso ocorra um erro ao tentar obter a cotação PTAX (como uma falha de conexão do Ōrig com o BACEN ou o serviço de fornecimento da PTAX estar temporariamente indisponível), o valor da cotação não será atualizado automaticamente e o usuário verá uma mensagem informando que houve um problema ao tentar obter o valor.

Mensagem de erro exibida ao usuário: *"O BACEN não respondeu."* 

No caso de um erro deste tipo, não há muito a se fazer no sentido tecnológico. Portanto, há duas soluções possíveis: 1. tentar obter clicando no botão de atualizar a PTAX disponível no campo da PTAX; 2. usuário tentar verificar manualmente a cotação diretamente no site do [BACEN](https://www.bcb.gov.br). Essa abordagem visa garantir que o usuário sempre tenha uma alternativa, mesmo quando o serviço automático não estiver disponível.

Observe que a periodicidade e o horário de atualização da PTAX podem variar e estão sujeitos a alterações por parte do BACEN.

Artigo atualizado em 2024-09-26.