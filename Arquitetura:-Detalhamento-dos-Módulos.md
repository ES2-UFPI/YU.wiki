# **Detalhamento dos Módulos**

## Camada de Apresentação
![alt](https://media.discordapp.net/attachments/1485022454819590329/1501740597516439592/camada_apresentacao.png?ex=69fd2c6b&is=69fbdaeb&hm=8173b3c2577d5cc2ba6bc1d5721a138d82f60ed8b42ac95b66da366aec4c7560&=&format=webp&quality=lossless&width=1328&height=800)

A camada de Apresentação é subdividida em quatro módulos principais: Mascote, Metas, Sugestões e Configurações. Todos esses módulos capturam as ações do usuário e exibem dados repassados pelas camadas inferiores, operando puramente como interface visual sem possuir regras de negócio.

O módulo Mascote é encarregado do estado visual do pinguim, exibindo suas animações, a experiência (XP) acumulada e os balões de interação. O módulo Metas lida com o dashboard de progresso e o histórico, exibindo os dados de conclusão e o avanço dos hábitos por meio de indicadores circulares. O módulo Sugestões exibe o painel de recomendações contextuais, listando as ações e notificações propostas pelo sistema. Por fim, o módulo Configurações é responsável pela tela onde o usuário define seu perfil e seus objetivos principais.

Toda informação que aparece na tela nesses módulos vem da camada de Aplicação e a Apresentação apenas a renderiza e repassa os eventos de toque de volta para processamento.

***

## Camada de Aplicação
![alt](https://media.discordapp.net/attachments/1485022454819590329/1501740597084688563/camada_aplicacao.png?ex=69fd2c6b&is=69fbdaeb&hm=50e20e96cdb07e5e22a9ef69df0c32e30cb10ff89af89a30194988304d1b19b0&=&format=webp&quality=lossless&width=1328&height=800)


A camada de Aplicação atua como a intermediária orquestradora do sistema e é subdividida nos módulos: Análise Contextual, Recomendações, Hábitos, Gamificação e Mascote. Ela coordena o fluxo de informações sem conhecer detalhes de banco de dados ou APIs externas.

O módulo de Análise Contextual é responsável por capturar e cruzar os dados do ambiente atual do usuário, repassando essas informações para o módulo de Recomendações. Este, por sua vez, utiliza o padrão Strategy para gerenciar de forma encapsulada diferentes lógicas de sugestões (baseadas no clima, tempo de tela, etc.).

![diagrama do uso do Strategy](https://cdn.discordapp.com/attachments/1485022454819590329/1501748822345519174/modulos_aplicacao.png?ex=69fd3414&is=69fbe294&hm=40eb5dc0aaea9ba52891b1b861297926261ebc372b4c6a3685b755ccb896f164&)


O módulo de Hábitos gerencia o registro da execução das atividades. Utilizando o padrão Observer, ao concluir um hábito, este módulo notifica automaticamente os módulos de Gamificação (que realiza o cálculo do XP) e o módulo Mascote (que determina o estado emocional do pinguim). Isso garante que a atualização da pontuação e da interface visual ocorra sem que o serviço de hábitos precise estar diretamente acoplado a eles.

![diagrama do uso do Observer](https://cdn.discordapp.com/attachments/1485022454819590329/1501748822701903962/modulos_aplicacao_2.png?ex=69fd3414&is=69fbe294&hm=653f776267ebe73f31321fa77f0d1755852f96cc7e84d0481fdef92e9a1fce32&)

***

## Camada de Domínio
![alt](https://cdn.discordapp.com/attachments/1485022454819590329/1501786372388683846/camada_dominio.png?ex=69fd570d&is=69fc058d&hm=bb15df643cdd8474027e2b71ad9bb7204ef958943288fca02a0c3301fba1383e)

A camada de Domínio, por representar o núcleo imutável do sistema, não é dividida em submódulos de ação, mas organizada em Entidades Principais, Regras de Negócio e Contratos de Repositório.

As Entidades definem os conceitos independentes de tecnologia: o Usuário (perfil, XP), o Progresso (metas e andamento), a Sessão Contextual (dados do momento) e a Recomendação (a sugestão em si). As Regras de Negócio centralizam validações gerais do sistema, como o cálculo matemático do XP, as de validações de progresso e a lógica das recomendações. Por fim, os Contratos de Repositório definem o que é estritamente necessário salvar ou buscar para que o sistema funcione, sem especificar como essas operações serão executadas, transferindo essa responsabilidade estrutural para a camada mais externa.

***

## Camada de Infraestrutura
![alt](https://cdn.discordapp.com/attachments/1485022454819590329/1501752604344979577/camada_infra.png?ex=69fd379a&is=69fbe61a&hm=8dd7da0daad4117de0955c66e28ad1ccc1275bad0c7fd5c21515a28bcb911ca7)

A camada de Infraestrutura abriga a execução técnica dos contratos definidos no Domínio e é subdividida em Persistência de Dados e Serviços Externos.

A parte de Persistência de Dados implementa os repositórios (Hábitos, Usuários, Sessões e Recomendações) utilizando Prisma ORM sobre PostgreSQL. Esses dados residem no servidor e consistem naquilo que é estrutural e pertencente ao YU.

A parte de Serviços Externos funciona encapsulando APIs de terceiros; ela atua conectando o Sensor Adapter (GPT, tempo de tela, passos), o serviço de Clima (OpenWeatherMap) e as Notificações (FCM) e a Autenticação (Firebase Auth). Esses adaptadores nunca persistem informações estruturais do YU; eles consomem e devolvem dados contextuais via chamadas HTTP que são descartados pelo sistema após o uso.


***

# **Diagrama da Implementação**

## Diagrama da Camada de Apresentação

![diagrama de classe da apresentação](https://cdn.discordapp.com/attachments/1485022454819590329/1501781648834822286/camada_apresentacao.png?ex=69fd52a6&is=69fc0126&hm=6e0d01f375f4c997ef87c8a04db2654d7fd18cef429f30fad3fbbd059865e98c&)

O diagrama da camada de Apresentação é dividido em quatro módulos principais. O módulo Mascote é composto pelas classes MascoteView e MascoteAnimacaoController. O módulo Metas contém as classes MetasDashboardView e IndicadorProgressoView. O módulo Sugestoes abriga a SugestoesPainelView e a CartaoAcaoView. Por fim, o módulo Configuracoes conta com as classes ConfiguracoesView e PerfilFormController.


## Diagrama da Camada de Aplicação

![diagrama de classes da aplicação 1](https://cdn.discordapp.com/attachments/1485022454819590329/1501781647882719393/camada_aplicacao_1.png?ex=69fd52a6&is=69fc0126&hm=c5785ab9a4c13250c1d30b7439596f102b0958c2dab0dc8ad870a12cbfd803b7&)

![diagrama de classes 2](https://cdn.discordapp.com/attachments/1485022454819590329/1501781648272920668/camada_aplicacao_2.png?ex=69fd52a6&is=69fc0126&hm=7460c9c7414d90d5df5ffc9ad3bb89d870e74cce7cbddfcd3dacd683fa48e826&)

A arquitetura de classes da camada de Aplicação é ilustrada em dois fluxos principais.
No fluxo de contexto, o ModuloAnaliseContextual contém a classe ColetorContextoService. O ModuloRecomendacoes exibe a classe RecomendacaoEngine, que possui uma agregação com a interface IRecomendacaoStrategy. Esta interface é implementada pelas classes ClimaStrategy, TelaCelularStrategy e InatividadeStrategy.

No fluxo de eventos, o ModuloHabitos contém a classe ServicoHabitos, que se relaciona com a interface IHabitoObserver. Essa interface é implementada por duas classes localizadas em módulos distintos: ServicoGamificacao (no ModuloGamificacao) e GerenciadorEstadoMascote (no ModuloMascoteApp).


## Diagrama da Camada de Domínio

![diagrama de classe do dominio](https://cdn.discordapp.com/attachments/1485022454819590329/1501786780083425390/camada_dominio.png?ex=69fd576e&is=69fc05ee&hm=c3d6db54b3d5b4a3e66d9aa23813a04e2d7f3ea5a9ba1a600fa612d00b976b61)

O diagrama da camada de Domínio está subdividido em dois pacotes: Entidades e ContratosRepositorio.

## Diagrama da Camada de Infraestrutura

![diagrama de classe da infraestrutura](https://cdn.discordapp.com/attachments/1485022454819590329/1501791563775475722/camada_infra.png?ex=69fd5be2&is=69fc0a62&hm=c3a60278a33fc0ce8b2d15adcd23390ec9413e2703f8b16f90664a52345b5478)

O pacote de Persistência de Dados engloba as classes responsáveis por tudo que pertence e é armazenado permanentemente pelo YU. Ele contém classes como PrismaHabitoRepository e PrismaUsuarioRepository. Estas classes implementam as interfaces de repositório do Domínio e encapsulam a instância do cliente do banco de dados (PrismaClient conectado ao PostgreSQL) por meio de atributos privados e métodos de acesso (getters/setters), garantindo a manipulação segura dos dados de hábitos, metas e XP do usuário.  

O pacote de Serviços Externos agrupa as classes que integram o sistema com provedores de terceiros. Ele é composto por adaptadores como OpenWeatherAdapter (para dados climáticos), FirebaseAuthAdapter (para autenticação), SensorDeviceAdapter (para leitura de passos e tempo de tela) e NotificacaoPushAdapter (para disparo de alertas FCM). Essas classes demonstram o uso de encapsulamento para proteger chaves de API e configurações de projeto em atributos privados. Diferente dos repositórios, os adaptadores não armazenam os dados retornados no banco, eles apenas convertem as respostas externas para os formatos esperados pelas interfaces do Domínio.

***
