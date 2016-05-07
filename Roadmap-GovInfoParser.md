
## GovInfoParser

#### Versão 1.2.0 - "Obtendo mais informações sobre os deputados"
##### Utilizar o WebService para pegar informações sobre a atuação de cada deputado.
##### Abandonar a solução de obtenção de fotos pelo pdf e passar a fazer o download pela URL fornecida pelo WebService.
##### Status: Em desenvolvimento (Tácio)
##### Alterar o processo de obtenção dos dados para fornecer junto com o JSON dos deputados o CPF deles.

***
#### Versão 1.3.0 - ""
##### Obter dados iniciais do Senado
Descobrir como são fornecidos os dados sobre os Senadores, obtê-los de forma manual e documentar os passos.

##### CSV -> JSON: Senadores
Transformar o CSV de informações de Senadores em um arquivo JSON com as informações básicas: Nome civil, Nome candidatura e Partido.

##### Encontrar e identificar fotos dos Senadores
Encontrar alguma fonte de dados com as fotos oficiais dos deputados federais. Recuperar as fotos de forma automática e identificar cada senador e sua foto pelo nome.

##### Processar CSV do TSE para Senadores
Encontrar e processar os dados eleitorais dos Senadores. Os dados do TSE devem ser cruzados com o JSON dos dados do Senado, quando disponíveis. Para fazer o cruzamento, os senadores podem ser identificados pelo CPF ou pelo nome da candidatura, em último caso também podem ser identificados pelo nome civil.

##### Definir uma arquitetura para a recuperação, processamento e armazenamento dos dados do GovInfoParser.

***

#### Versão 1.4.0 - ""
##### A definir...

***

#### Versões passadas

#### Versão 1.0.0 - "Obtendo dados de Deputados Federais"
##### Obter dados iniciais dos Deputados Federais
Descobrir como são fornecidos os dados sobre os Deputados Federais, obtê-los de forma manual e documentar os passos.

##### CSV -> JSON: Deputados Federais
Transformar o CSV de informações de deputados federais (fonte: site da câmara) em um arquivo JSON com as informações básicas: Nome civil, Nome candidatura e Partido.

##### Encontrar e identificar fotos dos Dep. Federais.
Encontrar alguma fonte de dados com as fotos oficiais dos deputados federais. Recuperar as fotos (mesmo que manualmente) e identificar cada deputado e sua foto pelo nome.

##### Processar CSV do TSE para Deputados Federais
Encontrar e processar os dados eleitorais dos Dep. Federais. Os dados do TSE devem ser cruzados com o JSON dos dados da câmara, quando disponíveis. Para fazer o cruzamento, os deputados podem ser identificados pelo CPF ou pelo nome da candidatura, em último caso também podem ser identificados pelo nome civil.

***

#### Versão 1.1.0 - "Automatizando a obtenção de dados de Deputados"
##### Processar fotos dos dep.federais.
Implementar uma etapa para processar de forma automática as fotos oficiais dos deputados federais com o objetivo de reduzir seu tamanho mantendo uma qualidade aceitável para ser visualizado em tablets.
##### Passar a recuperar os dados de deputados pelo WebService da camara.
##### Automatizar todos os passos de obtenção e processamento de dados feitos até o momento.
##### Obter mais dados sobre cada deputado
Nome civil, informações do gabinete, email parlamentar, informações da representação atual do deputado.