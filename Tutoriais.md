# Firebase Auth · OpenWeatherMap · Deploy (Railway)

## 1. Firebase Auth
O Firebase Authentication é um serviço do Google que gerencia identidade de usuários. No projeto ele será usado para gerenciar Cadastro e Login por E-mail/Senha.

### 1.1. Criando o projeto no Firebase Console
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

### 1.2. 

## 4. Referências
[What is Firebase and how to use it](https://youtu.be/p9pgI3Mg-So?si=ykMC-XR8ayfoT7TV) 

[AUTENTICAÇÃO DO FIREBASE COM EMAIL E SENHA](https://youtu.be/LI0YcHMu9P4?si=pEDkUav7Mr0riV-k)