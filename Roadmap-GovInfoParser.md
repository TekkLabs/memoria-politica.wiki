
## GovInfoParser

### Versão 1.0.0 - "Obtendo dados de Deputados Federais"

#### Obter dados iniciais dos Deputados Federais
##### Status: Feito
Descobrir como são fornecidos os dados sobre os Deputados Federais, obtê-los de forma manual e documentar os passos.

#### CSV -> JSON: Deputados Federais
##### Status: Feito
Transformar o CSV de informações de deputados federais (fonte: site da câmara) em um arquivo JSON com as informações básicas: Nome civil, Nome candidatura e Partido.

#### Encontrar e identificar fotos dos Dep. Federais.
##### Status: Feito
Encontrar alguma fonte de dados com as fotos oficiais dos deputados federais. Recuperar as fotos (mesmo que manualmente) e identificar cada deputado e sua foto pelo nome.

#### Processar CSV do TSE para Deputados Federais
##### Status: Feito
Encontrar e processar os dados eleitorais dos Dep. Federais. Os dados do TSE devem ser cruzados com o JSON dos dados da câmara, quando disponíveis. Para fazer o cruzamento, os deputados podem ser identificados pelo CPF ou pelo nome da candidatura, em último caso também podem ser identificados pelo nome civil.

#### Processar fotos dos dep.federais.
##### Status: A Fazer
Implementar uma etapa para processar de forma automática as fotos oficiais dos deputados federais com o objetivo de reduzir seu tamanho mantendo uma qualidade aceitável para ser visualizado em tablets.


### Versão 1.1.0 - "Obtendo dados de Senadores"

#### Obter dados iniciais do Senado
##### Status: Feito
Descobrir como são fornecidos os dados sobre os Senadores, obtê-los de forma manual e documentar os passos.

#### CSV -> JSON: Senadores
##### Status: Feito
Transformar o CSV de informações de Senadores em um arquivo JSON com as informações básicas: Nome civil, Nome candidatura e Partido.

#### Encontrar e identificar fotos dos Senadores
##### Status: Feito
Encontrar alguma fonte de dados com as fotos oficiais dos deputados federais. Recuperar as fotos de forma automática e identificar cada senador e sua foto pelo nome.

#### Processar CSV do TSE para Senadores
##### Status: A Fazer
Encontrar e processar os dados eleitorais dos Senadores. Os dados do TSE devem ser cruzados com o JSON dos dados do Senado, quando disponíveis. Para fazer o cruzamento, os senadores podem ser identificados pelo CPF ou pelo nome da candidatura, em último caso também podem ser identificados pelo nome civil.

#### Definir uma arquitetura para a recuperação, processamento e armazenamento dos dados do GovInfoParser.

### Versão 1.2.0 - ""
#### A definir...

### Versão 1.3.0 - ""
#### A definir...