# **Visão Geral**
![Imagem alto nivel das camadas](url)

O YU adota o padrão arquitetural em Camadas (Layered Architecture), com 6 níveis hierárquicos. A dependência sempre flui para baixo: camadas superiores consomem serviços das inferiores, nunca o contrário.

***

## Camada de Apresentação:
A camada de Apresentação representa a interface com que o usuário interage diretamente. Ela é responsável por exibir os dados da aplicação - incluindo o estado do mascote, sugestões de hábitos, progresso de metas e XP - de forma inteligível e intuitiva, além de capturar os eventos gerados pelo usuário e encaminhá-los para a camada inferior.

***

## Camada de Aplicação:
A camada de Aplicação é responsável por orquestrar os fluxos do sistema. Ela define o que o sistema faz — capturar o contexto do usuário, acionar o motor de recomendações, calcular XP e verificar conquistas — sem saber como os dados são armazenados ou de onde vêm. É nessa camada que residem os dois padrões de projeto adotados: o padrão Strategy, aplicado ao motor de recomendações para encapsular cada família de regras de bem-estar de forma independente; e o padrão Observer, aplicado ao serviço de hábitos para notificar os módulos de gamificação e mascote de forma desacoplada sempre que um hábito é concluído.

***
## Camada de Dominío:
A camada de Domínio é o núcleo imutável do sistema. Ela define o que o sistema é — as entidades Usuário, Hábito, SessãoContextual e Recomendação, além dos contratos de repositório que as camadas inferiores deverão implementar. Essa camada não possui nenhuma dependência externa: é TypeScript puro, sem bibliotecas de terceiros, garantindo que as regras de negócio do YU sejam independentes de qualquer tecnologia ou infraestrutura.

***
## Camada de Serviços Externos:
A camada de Serviços Externos é responsável por consumir dados e serviços providos por terceiros que enriquecem o contexto da aplicação mas não pertencem ao YU. É aqui que ocorrem a autenticação via Firebase Auth, a consulta de dados climáticos via OpenWeatherMap e o envio de push notifications via APNS e FCM. O dado externo é consultado durante o processamento e descartado após a sessão — o YU não é dono desses dados, apenas os consome.

***
## Camada de Persistência:
A camada de Persistência é a mais interna e mais estável da arquitetura. Ela implementa os contratos definidos pelo Domínio e é responsável por armazenar e recuperar os dados que pertencem ao usuário e ao sistema: hábitos, metas, progresso, XP e dados de contexto coletados pelos sensores do dispositivo. No lado servidor, utiliza PostgreSQL gerenciado via Prisma ORM; no lado cliente, utiliza Expo SQLite para funcionamento offline, sincronizado com o servidor quando há conexão disponível.

***
A comunicação entre camadas ocorre exclusivamente na direção Apresentação → Aplicação → Domínio → Externos → Persistência. A camada de Apresentação não acessa dados diretamente; toda operação passa obrigatoriamente pela camada de Aplicação, que valida e orquestra antes de delegar às camadas inferiores. Da mesma forma, a camada de Domínio não conhece nem a Persistência nem os Serviços Externos — ela apenas define os contratos que essas camadas implementam, aplicando o princípio de inversão de dependência.

Vale registrar uma adaptação deliberada para o MVP: o motor de recomendações roda inteiramente no dispositivo do usuário, na camada de Aplicação do cliente React Native, evitando latência de rede e a necessidade de infraestrutura de processamento dedicada. Essa decisão tem rota de migração definida para versões futuras, quando o motor poderá ser movido para o servidor sem alterações nas camadas acima.