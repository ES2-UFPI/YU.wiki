# Firebase Auth · OpenWeatherMap · Deploy (Railway)

## 1. Preparação do ambiente# 
Antes de começar, certifique-se de que as ferramentas abaixo estão instaladas na sua máquina.

### Node.js

Baixe e instale o Node.js v20 em [nodejs.org](https://nodejs.org/). Escolha a versão LTS. Para verificar se a instalação funcionou:

```bash
node --version   # deve exibir v20.x.x
npm --version    # deve exibir 10.x.x
```

### Git
Baixe em [git-scm.com](https://git-scm.com/). Após instalar:

```bash
git --version    # deve exibir git version 2.x.x
```

Configure seu nome e e-mail (necessário para commitar):

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

### Expo CLI

```bash
npm install -g expo-cli
```

### Expo Go (celular) ou emulador

Para testar o app, instale o Expo Go no seu celular ([Android](https://play.google.com/store/apps/details?id=host.exp.exponent) ou [iOS](https://apps.apple.com/app/expo-go/id982107779)) ou configure um emulador Android/iOS na sua máquina.

### Conta no GitHub

Crie uma conta gratuita em [github.com](https://github.com/) se ainda não tiver - ela será necessária para o deploy no Railway.

## 2. Firebase Auth
O Firebase Authentication é um serviço do Google que gerencia identidade de usuários. No projeto ele será usado para gerenciar Cadastro e Login por E-mail/Senha.

### 2.1. Criando o projeto no Firebase Console
Acesse [console.firebase.google.com](https://console.firebase.google.com/) e clique em "Comece configurando um Projeto Firebase". Dê um nome ao projeto (ex: yu-tutorial).

![firebase tela inicial](https://github.com/user-attachments/assets/897d8db0-9cee-4c09-b126-db8f0010819e)

![firebase tela nome projeto](https://github.com/user-attachments/assets/d306062c-9161-42f3-a8ab-f236f113f3dd)

As iterações seguintes até a criação do projeto são em relação a aceitação ou não do Google Analytics, que é opcional para o projeto.
Após estas etapas, você será redirecionado para a Visão Geral do Projeto, a partir dela vá em Menu Lateral > Segurança > Authentication > Método de Login. Em Authentication é possivel selecionar um ou mais métodos de autenticação desejados, no nosso caso selecionaremos apenas o de E-mail/senha 

![visão geral projeto firebase](https://github.com/user-attachments/assets/236471db-8082-43cc-bd46-aece0c0278e6)

![métodos de autenticação](https://github.com/user-attachments/assets/0a14e076-f59b-40bf-a925-80f77669b4ae)

Volte a tela de Visão Geral do Projeto e na parte superior clique em adicionar app, para nosso exemplo vamos registar nosso projeto para Web clicando no ícone (</>). Depois, dê um nome ao app e clique em Registrar app, após isso irá gerar um código firebaseConfig que devera ser copiado para posteriormente ser utilizado no projeto da aplicação.

![registra app](https://github.com/user-attachments/assets/20ba8246-615d-4770-a88f-646d24fbce38)

![adicionar sdk](https://github.com/user-attachments/assets/8c61a5c1-7c32-4abe-878d-25a5d89b2da3)

### 2.2. Instalando o SDK no projeto

Antes de começar a instalação, baixe as seguintes dependências:

```bash
npx expo install firebase
npx expo install @react-native-async-storage/async-storage
```
Após isso, crie ou utilize uma pasta e dentro dela crie o arquivo firebase.ts. Dentro dele cole o objeto que foi gerado após registrar o app na plataforma do Firebase e adicione a seguinte linha codigo no final: export const auth = getAuth(app).

![arquivo firebase.ts](https://github.com/user-attachments/assets/4698262e-8e5b-4255-9b4a-649907e3818c)

ATENÇÃO, estas credenciais estão expostas assim apenas para o exemplo, dentro de uma aplicação real essas credenciais não sobem para um repositório publico.

Após isso, a autenticação já pode ser feita importando o auth dentro dos módulos desejados, para testar digite:
```bash
npm expo start
```
Se tudo estiver correto, um QR Code será gerado e pode ser escaneado por meio do app Expo Go.

### 3. OpenWeatherMap

A OpenWeatherMap é uma API REST que fornece dados meteorológicos em tempo real. Usaremos o endpoint Current Weather Data para buscar temperatura, sensação térmica e condição climática de qualquer cidade. 

### 3.1 Criando conta e obtendo a API Key

1. Acesse [openweathermap.org](https://openweathermap.org/) e clique em "Sign Up" no canto superior direito
2. Preencha o formulário de cadastro gratuito e confirme o e-mail
3. Após o login, clique no seu nome de usuário → "My API Keys"
4. Copie a chave padrão chamada Default

### 3.2 Criando um serviço de clima

Para exemplificar melhor a utilização da API, criaremos o weather.ts:

```bash
// Define o formato dos dados que vamos extrair da resposta da API
export interface DadosClima {
  cidade: string;
  temperatura: number;       // em °C
  sensacaoTermica: number;   // em °C
  descricao: string;         // ex: "céu limpo"
  umidade: number;           // em %
  urlIcone: string;          // URL da imagem do ícone do clima
}

export async function getClima(cidade: string): Promise<DadosClima> {
  // Substitua pela sua chave 
  const KEY = "SUA_CHAVE_AQUI";

  const url =
    `https://api.openweathermap.org/data/2.5/weather` +
    `?q=${encodeURIComponent(cidade)}` +
    `&appid=${KEY}` +
    `&units=metric` +
    `&lang=pt_br`;

  const resposta = await fetch(url);

  // Trata erros HTTP antes de tentar ler o JSON
  if (!resposta.ok) {
    if (resposta.status === 404) {
      throw new Error(`Cidade "${cidade}" não encontrada.`);
    }
    if (resposta.status === 401) {
      throw new Error("API Key inválida ou ainda não ativada.");
    }
    throw new Error(`Erro na API: ${resposta.status}`);
  }

  const dados = await resposta.json();

  // Extrai apenas os campos que vamos usar e organiza num objeto limpo
  return {
    cidade: dados.name,
    temperatura: Math.round(dados.main.temp),
    sensacaoTermica: Math.round(dados.main.feels_like),
    descricao: dados.weather[0].description,
    umidade: dados.main.humidity,
    urlIcone: `https://openweathermap.org/img/wn/${dados.weather[0].icon}@2x.png`,
  };
}
```

Com isso, já é possível adicionar uma opção para exibir os dados retornados em alguam tela existente da aplicação.

## 4. Deploy no Railway
O Railway é uma plataforma de infraestrutura gerenciada que detecta automaticamente projetos Node.js e faz o deploy via Git. 

Antes de inicializar, lembre-se de ter as seguintes dependencias intaladas:
```bash
npm install express
npm install --save-dev typescript ts-node @types/express @types/node
```

### 4.1. Criando o projeto no Railway

1. Acesse [railway.app](https://railway.app/) e clique em "Start a New Project"
2. Escolha "Deploy from GitHub repo"
3. Autorize o Railway a acessar seus repositórios do GitHub (se for a primeira vez)
4. Selecione o repositório do projeto desejado
5. O Railway detecta automaticamente que é um projeto Node.js e inicia o primeiro deploy

Durante o deploy, o Railway executa em sequência:

```bash
npm install        ← instala as dependências
npm run build      ← compila o TypeScript (gera a pasta dist/)
npm start          ← executa node dist/index.js
```

Acompanhe cada etapa em tempo real clicando na aba "Deployments" → no deploy em andamento → aba "Build Logs".

### 4.2. Verificando o deploy e testando a URL pública
Após o deploy terminar com sucesso (status "Success" em verde na aba Deployments), gere a URL pública:

1. No painel do projeto, clique no serviço Node.js
2. Vá até a aba "Settings" → "Networking"
3. Clique em "Generate Domain"

## 5. Referências
[What is Firebase and how to use it](https://youtu.be/p9pgI3Mg-So?si=ykMC-XR8ayfoT7TV) 

[AUTENTICAÇÃO DO FIREBASE COM EMAIL E SENHA](https://youtu.be/LI0YcHMu9P4?si=pEDkUav7Mr0riV-k)

[How to Use Open Weather API & Test with Postman for Beginners | Tutorial & Step-by-step Guide](https://youtu.be/Fks_QxwVpW8?si=1HV_0SVO4XxtPRIQ)

[Railway - documentação de deploy](https://docs.railway.com/)

[Deploy Grátis de API Node.js na Railway: Guia Complet](https://youtu.be/3MqCa9tTHL4?si=flMdxOePDLFL3_2u)