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
![alt](https://media.discordapp.net/attachments/1485022454819590329/1501740597927743568/camada_dominio.png?ex=69fd2c6b&is=69fbdaeb&hm=2785259057488a6b9671027da9bd3b34402fcc1b35a262170efab2b3f918d5b9&=&format=webp&quality=lossless&width=1328&height=800)

A camada de Domínio, por representar o núcleo imutável do sistema, não é dividida em submódulos de ação, mas organizada em Entidades Principais, Regras de Negócio e Contratos de Repositório.

As Entidades definem os conceitos independentes de tecnologia: o Usuário (perfil, XP), o Progresso (metas e andamento), a Sessão Contextual (dados do momento) e a Recomendação (a sugestão em si). As Regras de Negócio centralizam validações gerais do sistema, como o cálculo matemático do XP, as de validações de progresso e a lógica das recomendações. Por fim, os Contratos de Repositório definem o que é estritamente necessário salvar ou buscar para que o sistema funcione, sem especificar como essas operações serão executadas, transferindo essa responsabilidade estrutural para a camada mais externa.

***

## Camada de Infraestrutura
![alt](https://cdn.discordapp.com/attachments/1485022454819590329/1501752604344979577/camada_infra.png?ex=69fd379a&is=69fbe61a&hm=8dd7da0daad4117de0955c66e28ad1ccc1275bad0c7fd5c21515a28bcb911ca7)

A camada de Infraestrutura abriga a execução técnica dos contratos definidos no Domínio e é subdividida em Persistência de Dados e Serviços Externos.

A parte de Persistência de Dados implementa os repositórios (Hábitos, Usuários, Sessões e Recomendações) utilizando Prisma ORM sobre PostgreSQL. Esses dados residem no servidor e consistem naquilo que é estrutural e pertencente ao YU.

A parte de Serviços Externos funciona encapsulando APIs de terceiros; ela atua conectando o Sensor Adapter (GPT, tempo de tela, passos), o serviço de Clima (OpenWeatherMap) e as Notificações (FCM) e a Autenticação (Firebase Auth). Esses adaptadores nunca persistem informações estruturais do YU; eles consomem e devolvem dados contextuais via chamadas HTTP que são descartados pelo sistema após o uso.

***
## Visão Geral da Arquitetura
![alt](https://media.discordapp.net/attachments/1485022454819590329/1501740598758215690/final.png?ex=69fd2c6b&is=69fbdaeb&hm=fb591e9d548d55c1427219f4c2bc597aba9cec27ec59e90157acbda6ba8b9520&=&format=webp&quality=lossless&width=971&height=800)