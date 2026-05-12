# Preparação do Ambiente: React Native com Expo
 
Esta página cobre tudo que você precisa instalar para começar a desenvolver com **React Native + Expo + TypeScript**.
 
Há duas formas de visualizar o app durante o desenvolvimento:
 
- **Expo Go**: abre o app diretamente no seu celular físico.
- **Emulador**:  roda um dispositivo virtual no seu computador. 
---
 
## Índice
 
1. [Node.js](#1-nodejs)
2. [Expo CLI](#2-expo-cli)
3. [Visual Studio Code](#3-visual-studio-code)
4. [Opção A — Expo Go (celular físico)](#4-opção-a--expo-go-celular-físico)
5. [Opção B — Emulador](#5-opção-b--emulador)
6. [Criando o Projeto](#6-criando-o-projeto)
7. [Verificando se tudo funciona](#7-verificando-se-tudo-funciona)
---
 
## 1. Node.js
 
O Node.js é a base de toda a stack. Tanto o Expo quanto o TypeScript dependem dele para rodar.

OBS: Não é necessário fazer a instalção direta do TypeScript, pois na config do projeto com template Expo garante a instalção e configuração do TypeScript automaticamente como dependência do projeto.

Acesse https://nodejs.org e baixe o instalador da versão **LTS** (Long Term Support), que é a versão estável recomendada. O site detecta automaticamente o seu sistema operacional e exibe o instalador correto.
 
Execute o instalador e siga os passos normalmente, mantendo todas as opções padrão.
 
### Verificando a instalação
 
Após instalar, abra o terminal e rode:
 
```bash
node -v   # deve exibir v20.x.x
```
 
> Se os comandos não forem reconhecidos, feche e reabra o terminal após a instalação.
 
---

 
## 2. Expo CLI
 
O Expo é o framework que usamos por cima do React Native. Ele facilita o acesso a recursos nativos do dispositivo (câmera, sensores, notificações) e elimina a necessidade de configurar Android Studio ou Xcode para a maioria dos casos.
 
Instalação do expo global na máquina:
 
```bash
npm install expo -g
```
 
Verifique a instalação:
 
```bash
expo --version
```
 
---
 
## 3. Visual Studio Code
 
O VSCode é o editor recomendado para o projeto.
 
- Download: https://code.visualstudio.com
Após instalar, adicione as seguintes extensões (busque pelo nome na aba **Extensions** do VSCode):
 
| Extensão | Finalidade |
|---|---|
| **ESLint** | Aponta erros e problemas no código em tempo real |
| **Prettier - Code formatter** | Formata o código automaticamente ao salvar |
| **React Native Tools** | Suporte a debug e snippets para React Native |
| **TypeScript Importer** | Auto-importa tipos e módulos TypeScript |
| **Path Intellisense** | Autocompleta caminhos de arquivos no import |
 
### Configuração recomendada
 
Crie o arquivo `.vscode/settings.json` na raiz do projeto com o seguinte conteúdo:
 
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.tabSize": 2,
  "typescript.preferences.importModuleSpecifier": "relative"
}
```
 
Isso garante que o código seja formatado automaticamente toda vez que você salvar um arquivo.
 
---
 
## 4. Opção A — Expo Go (celular físico)
 
Esta é a forma mais rápida de começar. O **Expo Go** é um app que lê o QR Code gerado pelo servidor de desenvolvimento e exibe o seu projeto diretamente no celular, sem precisar compilar nada.
 
### Instalação
 
- **Android:** busque por "Expo Go" na [Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent)
- **iOS:** busque por "Expo Go" na [App Store](https://apps.apple.com/app/expo-go/id982107779)
### Requisito importante
 
O celular e o computador precisam estar **na mesma rede Wi-Fi** para que a conexão funcione.
 
### Como usar
 
Após criar e rodar o projeto (veja a seção 6), aparecerá um QR Code no terminal.
 
- No **Android**: abra o app Expo Go e toque em "Scan QR Code"
- No **iOS**: abra a câmera do iPhone e aponte para o QR Code — o iOS vai redirecionar automaticamente para o Expo Go
O app abrirá em alguns segundos.
 
---
 
## 5. Opção B — Emulador
 
Se preferir rodar o app num dispositivo virtual no próprio computador, siga as instruções abaixo de acordo com o sistema operacional.
 
> Você não precisa configurar o emulador se for usar o Expo Go no celular físico. As duas opções são independentes.
 
---
 
### Android — Android Studio
 
O Android Studio é o IDE oficial do Android e vem com o **AVD Manager**, que cria e gerencia dispositivos virtuais.
 
**Passo 1 — Baixar e instalar**
 
Acesse https://developer.android.com/studio, baixe o instalador para o seu sistema e execute normalmente.
 
**Passo 2 — Instalar o SDK**
 
Na tela inicial do Android Studio, vá em:
`More Actions → SDK Manager`
 
Na aba **SDK Platforms**, marque o **Android 14 (API 34)** e clique em Apply.
 
**Passo 3 — Configurar as variáveis de ambiente**
 
O Expo precisa saber onde o Android SDK está instalado.
 
No **Linux/macOS**, adicione ao arquivo `~/.bashrc` ou `~/.zshrc`:
 
```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
```
 
Depois, recarregue o terminal:
 
```bash
source ~/.bashrc   # ou ~/.zshrc
```
 
No **Windows**, adicione `ANDROID_HOME` nas variáveis de ambiente do sistema apontando para a pasta do SDK (geralmente `C:\Users\<seu-usuario>\AppData\Local\Android\Sdk`).
 
**Passo 4 — Criar um dispositivo virtual**
 
No Android Studio, vá em:
`More Actions → Virtual Device Manager → Create Device`
 
Escolha um modelo (ex: **Pixel 6**), selecione a imagem do sistema **API 34** e finalize. Clique no ícone ▶ para iniciar o emulador.
 
Com o emulador aberto, o Expo vai detectá-lo automaticamente ao rodar `npx expo start`.
 
---
 
### iOS — Xcode (somente macOS)
 
O simulador iOS só funciona em computadores Mac.
 
**Passo 1 — Instalar o Xcode**
 
Baixe o Xcode pela **App Store** do Mac. A instalação pode demorar bastante pois o arquivo é grande (~10 GB).
 
**Passo 2 — Instalar os simuladores**
 
Abra o Xcode e vá em:
`Xcode → Settings → Platforms`
 
Instale a plataforma **iOS** mais recente.
 
**Passo 3 — Instalar as ferramentas de linha de comando**
 
```bash
xcode-select --install
```
 
**Passo 4 — Instalar o simulador iOS via Expo**
 
Com o Xcode instalado, o Expo consegue abrir o simulador diretamente. Basta rodar o projeto e pressionar `i` no terminal, ou selecionar a opção no menu interativo.
 
---
 
## 6. Criando o Projeto
 
Com o ambiente configurado, crie o projeto usando o template oficial do Expo com TypeScript:
 
```bash
npx create-expo-app meu-app --template blank-typescript
cd meu-app
```
 
Esse comando já configura o TypeScript, o ESLint e a estrutura básica de pastas. A estrutura gerada é:
 
```
meu-app/
├── assets/               # imagens, fontes e outros arquivos estáticos
├── node_modules/         # dependências instaladas (não mexer manualmente)
├── app.json              # configuração do Expo (nome, ícone, splash screen)
├── App.tsx               # componente raiz do app — ponto de entrada principal
├── index.ts              # arquivo que registra o app no React Native
├── package-lock.json     # versões exatas das dependências instaladas
├── package.json          # dependências e scripts do projeto
└── tsconfig.json         # configuração do TypeScript
```
 
### Rodando o projeto
 
```bash
npx expo start
```
 
O terminal exibirá um QR Code e um menu interativo com as opções:
 
| Tecla | Ação |
|---|---|
| `a` | Abre no emulador Android |
| `i` | Abre no simulador iOS |
| `w` | Abre no navegador (web) |
| `r` | Recarrega o app |
| `m` | Abre o menu de desenvolvedor |
 
Para usar o **Expo Go**, basta escanear o QR Code exibido no terminal com o celular.
 
---
 
## 7. Verificando se tudo funciona
 
Se a instalação foi bem-sucedida, ao rodar `npx expo start` você deve ver:
 
1. O terminal exibindo o QR Code sem erros
2. O app abrindo no celular (via Expo Go) ou no emulador
3. A tela inicial do template exibindo "Open up App.tsx to start working on your app!"
 
---
# Videos

1 - [Preparação do Ambiente](https://www.youtube.com/watch?v=4FqU3lEHfDQ)



---

## Referências
 
- [Documentação oficial do Expo](https://docs.expo.dev)
- [Documentação do React Native](https://reactnative.dev/docs/environment-setup)
- [Video de apoio](https://youtu.be/PtADuGJDlVw?si=KeE9sagQE6H-zJAr)
- [Documentação Node.js](https://nodejs.org/docs/latest/api/)
***
