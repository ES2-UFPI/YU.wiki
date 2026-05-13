# Firebase Auth · OpenWeatherMap · Deploy (Railway)

## 1. Preparação do ambiente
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

### 2.3. Exemplo de uso em telas de Login

No código abaixo é um exemplo de tela Login que tem dois campos (e-mail e senha) e dois botões: um para entrar com uma conta existente e outro para criar uma nova.

```bash
import React, { useState } from "react";
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  Alert,
  StyleSheet,
  KeyboardAvoidingView,
  Platform,
} from "react-native";
import {
  signInWithEmailAndPassword,
  createUserWithEmailAndPassword,
} from "firebase/auth";
import { auth } from "../services/firebase";

export default function LoginScreen() {
  const [email, setEmail] = useState("");
  const [senha, setSenha] = useState("");
  const [carregando, setCarregando] = useState(false);

  async function handleLogin() {
    if (!email || !senha) {
      Alert.alert("Atenção", "Preencha e-mail e senha.");
      return;
    }
    setCarregando(true);
    try {
      await signInWithEmailAndPassword(auth, email, senha);
      // O onAuthStateChanged no App.tsx detecta o login e troca de tela automaticamente
    } catch (erro: any) {
      Alert.alert("Erro ao entrar", traduzirErro(erro.code));
    } finally {
      setCarregando(false);
    }
  }

  async function handleCadastro() {
    if (!email || !senha) {
      Alert.alert("Atenção", "Preencha e-mail e senha.");
      return;
    }
    setCarregando(true);
    try {
      await createUserWithEmailAndPassword(auth, email, senha);
      // Após o cadastro o Firebase já loga o usuário automaticamente
    } catch (erro: any) {
      Alert.alert("Erro ao cadastrar", traduzirErro(erro.code));
    } finally {
      setCarregando(false);
    }
  }

  // Traduz os códigos de erro do Firebase para mensagens em português
  function traduzirErro(code: string): string {
    const erros: Record<string, string> = {
      "auth/invalid-email": "E-mail inválido.",
      "auth/user-not-found": "Usuário não encontrado.",
      "auth/wrong-password": "Senha incorreta.",
      "auth/email-already-in-use": "E-mail já cadastrado.",
      "auth/weak-password": "A senha deve ter pelo menos 6 caracteres.",
      "auth/invalid-credential": "E-mail ou senha incorretos.",
    };
    return erros[code] ?? "Ocorreu um erro inesperado. Tente novamente.";
  }

  return (
    <KeyboardAvoidingView
      style={styles.container}
      behavior={Platform.OS === "ios" ? "padding" : "height"}
    >
      <Text style={styles.titulo}>Entrar</Text>
      <Text style={styles.subtitulo}>Tutorial Firebase Auth</Text>

      <TextInput
        style={styles.input}
        placeholder="E-mail"
        value={email}
        onChangeText={setEmail}
        keyboardType="email-address"
        autoCapitalize="none"
        autoCorrect={false}
      />

      <TextInput
        style={styles.input}
        placeholder="Senha (mínimo 6 caracteres)"
        value={senha}
        onChangeText={setSenha}
        secureTextEntry
      />

      <TouchableOpacity
        style={[styles.botao, carregando && styles.botaoDesabilitado]}
        onPress={handleLogin}
        disabled={carregando}
      >
        <Text style={styles.botaoTexto}>
          {carregando ? "Aguarde..." : "Entrar"}
        </Text>
      </TouchableOpacity>

      <TouchableOpacity
        style={[styles.botaoSecundario, carregando && styles.botaoDesabilitado]}
        onPress={handleCadastro}
        disabled={carregando}
      >
        <Text style={styles.botaoSecundarioTexto}>Criar nova conta</Text>
      </TouchableOpacity>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "center",
    padding: 28,
    backgroundColor: "#fff",
  },
  titulo: { fontSize: 32, fontWeight: "bold", color: "#1a1a1a", marginBottom: 4 },
  subtitulo: { fontSize: 14, color: "#888", marginBottom: 36 },
  input: {
    borderWidth: 1,
    borderColor: "#ddd",
    borderRadius: 10,
    padding: 14,
    marginBottom: 14,
    fontSize: 15,
    backgroundColor: "#fafafa",
  },
  botao: {
    backgroundColor: "#1a73e8",
    padding: 16,
    borderRadius: 10,
    alignItems: "center",
    marginBottom: 10,
  },
  botaoTexto: { color: "#fff", fontWeight: "700", fontSize: 16 },
  botaoSecundario: {
    padding: 16,
    borderRadius: 10,
    alignItems: "center",
    borderWidth: 1,
    borderColor: "#1a73e8",
  },
  botaoSecundarioTexto: { color: "#1a73e8", fontWeight: "600", fontSize: 16 },
  botaoDesabilitado: { opacity: 0.6 },
});
```
A seguir temos uma tela que é exibida quando o usuário esta logado e mostra o e-mail da conta e um botão para saír.

```bash
import React from "react";
import { View, Text, TouchableOpacity, StyleSheet, Alert } from "react-native";
import { signOut } from "firebase/auth";
import { auth } from "../services/firebase";

interface Props {
  email: string;
}

export default function HomeScreen({ email }: Props) {
  async function handleLogout() {
    try {
      await signOut(auth);
      // O onAuthStateChanged no App.tsx detecta o logout e volta para o LoginScreen
    } catch {
      Alert.alert("Erro", "Não foi possível sair. Tente novamente.");
    }
  }

  return (
    <View style={styles.container}>
      <View style={styles.cabecalho}>
        <Text style={styles.saudacao}>Bem-vindo!</Text>
        <Text style={styles.email}>{email}</Text>
      </View>

      <View style={styles.cartao}>
        <Text style={styles.cartaoTitulo}>Login realizado com sucesso</Text>
        <Text style={styles.cartaoTexto}>
          Você está autenticado via Firebase Auth com e-mail e senha.
          Sua sessão persiste mesmo após fechar o app.
        </Text>
      </View>

      <TouchableOpacity style={styles.botaoSair} onPress={handleLogout}>
        <Text style={styles.botaoSairTexto}>Sair da conta</Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 28, paddingTop: 64, backgroundColor: "#fff" },
  cabecalho: { marginBottom: 32 },
  saudacao: { fontSize: 28, fontWeight: "bold", color: "#1a1a1a" },
  email: { fontSize: 14, color: "#666", marginTop: 4 },
  cartao: {
    backgroundColor: "#f0f7ff",
    borderRadius: 12,
    padding: 20,
    marginBottom: 24,
  },
  cartaoTitulo: { fontSize: 16, fontWeight: "600", color: "#1a73e8", marginBottom: 8 },
  cartaoTexto: { fontSize: 14, color: "#444", lineHeight: 22 },
  botaoSair: {
    backgroundColor: "#d93025",
    padding: 16,
    borderRadius: 10,
    alignItems: "center",
    marginTop: "auto",
  },
  botaoSairTexto: { color: "#fff", fontWeight: "700", fontSize: 16 },
});
```
O onAuthStateChanged é o núcleo do fluxo de autenticação. Ele escuta em tempo real se há um usuário logado e troca de tela automaticamente, sem precisar de navegação manual.

```bash
// App.tsx

import React, { useEffect, useState } from "react";
import { View, ActivityIndicator, StyleSheet } from "react-native";
import { onAuthStateChanged, User } from "firebase/auth";
import { auth } from "./src/services/firebase";
import LoginScreen from "./src/screens/LoginScreen";
import HomeScreen from "./src/screens/HomeScreen";

export default function App() {
  const [usuario, setUsuario] = useState<User | null>(null);
  const [verificando, setVerificando] = useState(true);

  useEffect(() => {
    // onAuthStateChanged retorna uma função que cancela o listener ao desmontar
    const cancelar = onAuthStateChanged(auth, (user) => {
      setUsuario(user);      // null = deslogado, User = logado
      setVerificando(false); // encerra a verificação inicial da sessão
    });
    return cancelar;
  }, []);

  // Enquanto o Firebase verifica se há sessão salva, exibe um spinner
  if (verificando) {
    return (
      <View style={styles.loading}>
        <ActivityIndicator size="large" color="#1a73e8" />
      </View>
    );
  }

  // Se há usuário logado → HomeScreen; senão → LoginScreen
  return usuario ? (
    <HomeScreen email={usuario.email ?? ""} />
  ) : (
    <LoginScreen />
  );
}

const styles = StyleSheet.create({
  loading: { flex: 1, justifyContent: "center", alignItems: "center", backgroundColor: "#fff" },
});
```

Após isso, a autenticação já pode ser feita, para testar, digite:
```bash
npm expo start
```
Se tudo estiver correto, um QR Code será gerado e pode ser escaneado por meio do app Expo Go. Como não criamos para este exemplo uma tella para cadastro, o teste pode ser feito criando um usuário na plataforma do Firebase, voltando a tela de Visão Geral, faça os seguintes passos: Authentication > Usuários > Adicionar usuário. Após isso, crie um usuário para realizar o teste de autenticação na aplicação.

<div align="center">![adicionar usuário](https://github.com/user-attachments/assets/9ce6e490-53c6-4c30-ba0d-5d80af7d7c65) </div>

![criar usuário](https://github.com/user-attachments/assets/8e9cbc78-6fab-4eef-ad2d-518d9f0c1207)

Se tudo estiver ok, quando acessar a aplicação por meio do QR Code gerado, será possível realizar o Login com o usuário criado.

![teste login](https://github.com/user-attachments/assets/8c17171a-83e0-4631-ba56-6f4a4da488c6)
![login bem sucedido](https://github.com/user-attachments/assets/b8b7a8aa-bf6d-42b1-9cf6-bfa35c5cd586)

### 3. OpenWeatherMap

A OpenWeatherMap é uma API REST que fornece dados meteorológicos em tempo real. Usaremos o endpoint Current Weather Data para buscar temperatura, sensação térmica e condição climática de qualquer cidade. 

### 3.1 Criando conta e obtendo a API Key

1. Acesse [openweathermap.org](https://openweathermap.org/) e clique em "Sign Up" no canto superior direito
2. Preencha o formulário de cadastro gratuito e confirme o e-mail
3. Após o login, clique no seu nome de usuário → "My API Keys"
4. Copie a chave padrão chamada Default

3.2 Testando a API no navegador
Antes de chamar a API no código, confirme que sua chave está funcionando colando esta URL diretamente no navegador (substitua SUA_KEY pela chave copiada):
```bash
https://api.openweathermap.org/data/2.5/weather?q=Teresina&appid=SUA_KEY&units=metric&lang=pt_br
```
Se a chave estiver válida, o retorno será um JSON como este:
```
json

{
  "weather": [{ "description": "céu limpo", "icon": "01d" }],
  "main": {
    "temp": 34.5,
    "feels_like": 38.2,
    "humidity": 45
  },
  "name": "Teresina"
}
```

### 3.3 Criando um serviço de clima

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

Com isso, já é possível adicionar uma opção para exibir os dados retornados em alguam tela existente da aplicação, como por exemplo, a tela exibida após o Login no nosso exemplo anterior do uso do Firebase. Atualize o HomeScreen.tsx (nome dado ao arquivo da tela do exemplo no Firebase) para incluir o botão de clima e exibir os dados retornados pela API. Substitua o conteúdo do arquivo pelo código abaixo:

```bash
// src/screens/HomeScreen.tsx (atualizado com clima)

import React, { useState } from "react";
import {
  View,
  Text,
  TouchableOpacity,
  ActivityIndicator,
  Image,
  StyleSheet,
  Alert,
  ScrollView,
} from "react-native";
import { signOut } from "firebase/auth";
import { auth } from "../services/firebase";
import { getClima, DadosClima } from "../services/weather";

interface Props {
  email: string;
}

export default function HomeScreen({ email }: Props) {
  const [clima, setClima] = useState<DadosClima | null>(null);
  const [buscando, setBuscando] = useState(false);

  async function handleBuscarClima() {
    setBuscando(true);
    setClima(null);
    try {
      const dados = await getClima("Teresina");
      setClima(dados);
    } catch (erro: any) {
      Alert.alert("Erro ao buscar clima", erro.message);
    } finally {
      setBuscando(false);
    }
  }

  async function handleLogout() {
    try {
      await signOut(auth);
    } catch {
      Alert.alert("Erro", "Não foi possível sair. Tente novamente.");
    }
  }

  return (
    <ScrollView contentContainerStyle={styles.container}>
      <View style={styles.cabecalho}>
        <Text style={styles.saudacao}>Olá! 👋</Text>
        <Text style={styles.email}>{email}</Text>
      </View>

      {/* Botão que aciona a chamada à API */}
      <TouchableOpacity
        style={[styles.botaoClima, buscando && styles.desabilitado]}
        onPress={handleBuscarClima}
        disabled={buscando}
      >
        <Text style={styles.botaoClimaTexto}>
          {buscando ? "Buscando..." : "🌤 Ver clima de Teresina"}
        </Text>
      </TouchableOpacity>

      {buscando && (
        <ActivityIndicator size="large" color="#1a73e8" style={{ marginVertical: 24 }} />
      )}

      {/* Cartão exibido após receber os dados da API */}
      {clima && !buscando && (
        <View style={styles.cartaoClima}>
          <Text style={styles.nomeCidade}>{clima.cidade}</Text>
          <Image source={{ uri: clima.urlIcone }} style={styles.icone} resizeMode="contain" />
          <Text style={styles.temperatura}>{clima.temperatura}°C</Text>
          <Text style={styles.descricao}>{clima.descricao}</Text>
          <View style={styles.detalheRow}>
            <View style={styles.detalheItem}>
              <Text style={styles.detalheLabel}>Sensação</Text>
              <Text style={styles.detalheValor}>{clima.sensacaoTermica}°C</Text>
            </View>
            <View style={styles.detalheItem}>
              <Text style={styles.detalheLabel}>Umidade</Text>
              <Text style={styles.detalheValor}>{clima.umidade}%</Text>
            </View>
          </View>
        </View>
      )}

      <TouchableOpacity style={styles.botaoSair} onPress={handleLogout}>
        <Text style={styles.botaoSairTexto}>Sair da conta</Text>
      </TouchableOpacity>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { flexGrow: 1, padding: 28, paddingTop: 64, backgroundColor: "#fff" },
  cabecalho: { marginBottom: 28 },
  saudacao: { fontSize: 28, fontWeight: "bold", color: "#1a1a1a" },
  email: { fontSize: 13, color: "#888", marginTop: 4 },
  botaoClima: {
    backgroundColor: "#1a73e8",
    padding: 16,
    borderRadius: 12,
    alignItems: "center",
    marginBottom: 16,
  },
  botaoClimaTexto: { color: "#fff", fontWeight: "700", fontSize: 16 },
  desabilitado: { opacity: 0.6 },
  cartaoClima: {
    backgroundColor: "#f0f7ff",
    borderRadius: 16,
    padding: 24,
    alignItems: "center",
    marginBottom: 24,
  },
  nomeCidade: { fontSize: 22, fontWeight: "bold", color: "#1a1a2e", marginBottom: 4 },
  icone: { width: 90, height: 90 },
  temperatura: { fontSize: 52, fontWeight: "bold", color: "#1a73e8", lineHeight: 60 },
  descricao: {
    fontSize: 16,
    color: "#555",
    textTransform: "capitalize",
    marginBottom: 16,
    marginTop: 4,
  },
  detalheRow: { flexDirection: "row", gap: 24 },
  detalheItem: { alignItems: "center" },
  detalheLabel: { fontSize: 12, color: "#999", marginBottom: 2 },
  detalheValor: { fontSize: 18, fontWeight: "600", color: "#333" },
  botaoSair: {
    backgroundColor: "#d93025",
    padding: 16,
    borderRadius: 12,
    alignItems: "center",
    marginTop: "auto",
    marginBottom: 16,
  },
  botaoSairTexto: { color: "#fff", fontWeight: "700", fontSize: 16 },
});
```
Resultado: após o login, o usuário clica em "Ver clima de Teresina", o app consulta a API e exibe temperatura, descrição, sensação térmica e umidade.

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