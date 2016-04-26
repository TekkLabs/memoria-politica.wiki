# Roadmap do Memória Política

Este é um documento "vivo". Ele descreve as prioridades do projeto hoje, e tende a mudar com o tempo. O versionamento do app segue o modelo SemVer 2.0.0 (Semantic Versioning). Para mais informacoes sobre política de versionamento, consulte [http://semver.org/](http://semver.org/).

As melhorias e novas funcionalidades estão divididas em duas frentes de trabalho: tarefas a serem feitas no GovInfoParser e tarefas a serem feitas no app android Memória Política. As duas frentes não são isoladas porque frequentemente o desenvolvimento de uma funcionalidade no app depende de alguma funcionalidade do GovInfoParser.

## Memória Política

#### Versão 1.1.0 - "Visualizando os políticos"
##### Uniformizar a solução para listar Aprovados/Reprovados (Issue #1).
###### Status: Em andamento (Tácio)
##### Permitir ordenação por: Nome, Partido, Estado, Aprovados/Reprovados asc e desc.
###### Status: Em andamento (Tácio)
##### Adicionar informações sobre deputados federais.
###### Status: Em andamento (Tácio)
Cada deputado federal na sua página deve ter as seguintes informações: Nome eleitoral, Nome civil, Partido, Estado e Foto oficial.
##### Criar filtros/busca por: Partido, Estado, Aprovados, Reprovados.
###### Status: A fazer

***

#### Versão 1.2.0 - "Detalhando os nossos Senadores"
##### Incluir opção para visualizar cards de senadores.
##### Exibir informações detalhadas dos senadores.
##### Habilitar cadastro de críticas textuais para senadores aprovados/reprovados.

***

#### Versão 1.3.0 - ""
##### A definir...

***

### Versões passadas
#### Versão 1.0.0 - "Conhecendo nossos Deputados Federais"
##### Listar cards de deputados federais.
Todos os 513 deputados federais devem ser listados em cards com as informações: Foto, Nome eleitoral e Partido.

##### Permitir que o usuário Aprove ou Reprove um Deputado federal.
Deve ser possível para o usuário marcar um deputado como Aprovado ou Reprovado. No card do deputado deve ter botões para realizar essa marcação. Quando a marcação for feita, o card do político deve ir para uma lista separada. Existirão duas listas: Aprovados e Reprovados.

##### Implementar cadastro de críticas textuais para cards aprovados ou reprovados.
No fim do card do deputado terá escrito o motivo do usuário ter marcado o mesmo como Aprovado ou Reprovado. Quando o usuário selecionar o deputado (entrar nas suas descrições detalhadas) aí será possível ver o texto completo da justificativa (Ex.: "Esse deputado tem fortes indícios de envolvimento em esquemas de corrupção com construtoras").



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