# **Diagrama de implantação**

![alt](https://media.discordapp.net/attachments/1485022454819590329/1501758321286320198/Diagrama_em_branco.png?ex=69fd3ced&is=69fbeb6d&hm=855aa09b6763cf13e34f6571adda1c7e39ba517a90d605c59f0a207057a5e0ea&=&format=webp&quality=lossless&width=1463&height=619)

O dispositivo móvel se comunica com o servidor da aplicação via HTTPS/JSON, é por esse canal que o app envia e recebe todos os dados do sistema. O servidor, por sua vez, acessa a base de dados PostgreSQL via SQL/TCP, sendo o único nó autorizado a fazê-lo diretamente.

Paralelamente, o dispositivo móvel também se comunica via HTTPS diretamente com os serviços externos, Firebase Auth para autenticação do usuário, OpenWeatherMap para obtenção de dados climáticos e FCM para recebimento de notificações push. Esses serviços estão agrupados em um container tracejado para deixar explícito que não pertencem ao YU e são apenas consumidos pela aplicação.

Uma observação importante sobre o diagrama: ele omite a seta do servidor para o FCM, na prática, as notificações push são disparadas pelo servidor, não pelo dispositivo. O dispositivo apenas as recebe. Isso vale mencionar na descrição textual para evitar interpretação equivocada.