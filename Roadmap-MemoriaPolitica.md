# Roadmap do Memória Política

Este é um documento "vivo". Ele descreve as prioridades do projeto hoje, e tende a mudar com o tempo. O versionamento do app segue o modelo SemVer 2.0.0 (Semantic Versioning). Para mais informações sobre política de versionamento, consulte [http://semver.org/](http://semver.org/).

As melhorias e novas funcionalidades estão divididas em duas frentes de trabalho: tarefas a serem feitas no GovInfoParser e tarefas a serem feitas no app android Memória Política. As duas frentes não são isoladas porque frequentemente o desenvolvimento de uma funcionalidade no app depende de alguma funcionalidade do GovInfoParser. Por isso, atualmente, toda versão lançada do Memória Política também corresponde a uma versão lançada do GovInfoParser.

## Memória Política
###Próximas versões
#### Versão 1.2.0 - "Detalhando os deputados federais"
##### Trocar a solução de parse JSON para Jackson, para melhorar o desempenho.
##### Deixar de usar o arquivo JSON de candidatos. O CPF do deputado deve vir já preenchido pelo GovInfoParser.
##### Exibir informações sobre a atuação de cada deputado.

***

#### Versão 1.3.0 - "Conhecendo os nossos Senadores"
##### Incluir opção para visualizar cards de senadores.
##### Exibir informações detalhadas dos senadores.

#### Versão 1.4.0 - ""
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

#### Versão 1.1.0 - "Visualizando os políticos"
##### Uniformizar a solução para listar Aprovados/Reprovados (Issue #1).
##### Permitir ordenação por: Nome, Partido, Estado, Aprovados/Reprovados.
##### Adicionar informações sobre deputados federais.
Cada deputado federal na sua página deve ter as seguintes informações: Nome eleitoral, Nome civil, Partido, Estado e Foto oficial.