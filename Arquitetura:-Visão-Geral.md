# **Visão Geral**
![](https://media.discordapp.net/attachments/1485022454819590329/1501622005232046313/Novo_mural.png?ex=69fcbdf8&is=69fb6c78&hm=fe4b99c462b01fd966a4b3d978d6e976f6e555834b483795ad23ce382150a3e2&=&format=webp&quality=lossless&width=734&height=929)

O YU adota o padrão arquitetural em Camadas (Layered Architecture), com 4 níveis hierárquicos. A dependência sempre flui para baixo: camadas superiores consomem serviços das inferiores, nunca o contrário.

***

## Camada de Apresentação:
A camada de Apresentação representa a interface com que o usuário interage diretamente. Ela é responsável por exibir os dados da aplicação, incluindo o estado do mascote, sugestões de hábitos, progresso de metas e XP, de forma inteligível e intuitiva, além de capturar os eventos gerados pelo usuário e encaminhá-los para a camada inferior.

***

## Camada de Aplicação:
A camada de Aplicação é responsável por orquestrar os fluxos do sistema. Ela define o que o sistema faz, capturar o contexto do usuário, acionar o motor de recomendações, calcular XP e verificar conquistas, sem saber como os dados são armazenados ou de onde vêm. É nessa camada que residem os dois padrões de projeto adotados: o padrão Strategy, aplicado ao motor de recomendações para encapsular cada família de regras de bem-estar de forma independente; e o padrão Observer, aplicado ao serviço de hábitos para notificar os módulos de gamificação e mascote de forma desacoplada sempre que um hábito é concluído.

***
## Camada de Dominío:
A camada de Domínio é o núcleo imutável do sistema. Ela define o que o sistema é, as entidades Usuário, Hábito, SessãoContextual e Recomendação, além dos contratos de repositório que as camadas inferiores deverão implementar. Essa camada não possui nenhuma dependência externa, sem bibliotecas de terceiros, garantindo que as regras de negócio do YU sejam independentes de qualquer tecnologia ou infraestrutura.

***
## Camada de Infraestrutura:
A camada de Infraestrutura é a mais interna e mais estável da arquitetura. Ela implementa os contratos definidos pelo Domínio e se divide em dois subgrupos distintos. O primeiro abrange a persistência dos dados que pertencem ao usuário e ao sistema, hábitos, metas, progresso, XP e dados de contexto coletados pelos sensores do dispositivouti, lizando PostgreSQL gerenciado via Prisma ORM no servidor e Expo SQLite no cliente para funcionamento offline. O segundo abrange os serviços externos consumidos pelo YU: autenticação via Firebase Auth, consulta de dados climáticos via OpenWeatherMap e envio de push notifications via FCM. Diferentemente dos dados persistidos, os dados externos enriquecem o contexto da aplicação durante o processamento mas não pertencem ao YU, são consultados e descartados após cada sessão.

***

A comunicação segue direção única e descendente no que diz respeito à dependência: Apresentação → Aplicação → Domínio → Infraestrutura. Nenhuma camada conhece ou depende das camadas acima dela. O fluxo de dados, no entanto, é bidirecional, camadas inferiores devolvem respostas às superiores que as invocaram, sem que isso crie dependência entre elas. A camada de Apresentação nunca acessa dados diretamente; toda operação passa obrigatoriamente pela Aplicação antes de chegar à Infraestrutura. A camada de Domínio não conhece nenhuma das demais: ela detém o núcleo do sistema, lógica, conceitos, entidades principais e define contratos, cabendo à Infraestrutura implementá-los.

Para ilustrar, um exemplo: digamos que o usuário abra o aplicativo e a tela principal seja carregada. A camada de Apresentação solicita à camada de Aplicação que gere as recomendações do dia. Esta coleta o contexto atual do usuário: clima, localização, tempo de tela e humor. Com isso, aciona o Motor de Recomendações, que aplica as estratégias de bem-estar cabíveis sobre as entidades definidas pelo Domínio. Para obter os dados climáticos, a Aplicação delega à Infraestrutura a consulta à API do OpenWeatherMap; para recuperar o histórico de hábitos do usuário, delega a consulta ao banco de dados. De posse de todas as informações, a Aplicação produz a lista priorizada de recomendações e a devolve à camada de Apresentação, que atualiza a interface exibindo as sugestões personalizadas e o estado atual do mascote.
