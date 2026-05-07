# Definição Tecnológica

Para sustentar a arquitetura do **projeto YU**, optamos por um ecossistema focado em **TypeScript (5.x)**. Essa escolha é o alicerce que permite a aplicação da tipagem estática em todas as quatro camadas lógicas, facilitando o compartilhamento de interfaces de **Domínio** entre o front-end e o back-end, minimizando erros de integração e acelerando o ciclo de desenvolvimento.

## Camada de Apresentação e Experiência do Usuário

A interface mobile é construída sobre o **React Native com Expo (SDK 51)**. O uso do Expo é estratégico para abstrair as complexidades nativas de sensores e notificações, permitindo que a equipe foque na lógica de bem-estar. Para garantir que o mascote interativo — elemento central da gamificação — possua movimentos naturais, utilizamos o **React Native Reanimated (3.x)**, que executa animações diretamente na *thread* nativa, evitando gargalos de performance.

O gerenciamento de estado global é realizado pelo **Zustand**, escolhido por sua leveza e integração nativa com o ecossistema funcional do React, enquanto a fluidez de navegação entre telas é assegurada pelo **React Navigation**, padrão de mercado que oferece suporte nativo às transições do sistema operacional.

## Camada de Infraestrutura e Persistência

No suporte à lógica de back-end, adotamos o **Node.js (v20)** com o framework **Express (5)**. Esta escolha mantém a homogeneidade da linguagem e aproveita um vasto repositório de bibliotecas. A persistência de dados é gerida pelo **PostgreSQL (16)**, um banco relacional robusto que, através do suporte a **JSONB**, permite armazenar de forma eficiente os dados semiestruturados provenientes de sensores e climas.

A comunicação entre a aplicação e o banco ocorre através do **Prisma ORM**, que gera um *client* fortemente tipado com base no esquema de dados, garantindo que as modificações na Infraestrutura não quebrem o contrato com o Domínio. Para o *deploy* e hospedagem da API e banco de dados, utilizamos plataformas como **Railway** ou **Render**, que oferecem esteiras de CI/CD simplificadas para o nosso MVP.

## Serviços Externos e Integrações

A comunicação entre camadas é feita via **Axios**, padronizando o tratamento de erros e a injeção automática de headers. A segurança é baseada em uma arquitetura *stateless* utilizando **Firebase Auth** integrado a tokens **JWT**, onde o Firebase gerencia a identidade e o nosso servidor valida a integridade de cada requisição. O motor de recomendações do YU é alimentado pela **OpenWeatherMap API**, que fornece o contexto climático necessário, enquanto o engajamento é mantido via **Expo Notifications**, utilizando o Firebase Cloud Messaging (FCM) para o envio de alertas de saúde.

## Resumo da Stack Tecnológica

| Especialidade | Tecnologia | Versão | Motivação Primária |
| :--- | :--- | :--- | :--- |
| **Linguagem** | TypeScript | 5.x | Unificação de tipos entre Front e Back. |
| **Mobile** | React Native + Expo | SDK 51 | Agilidade no acesso a sensores e APIs nativas. |
| **Estado** | Zustand | 4.x | Gerenciamento de estado leve e escalável. |
| **Animação** | Reanimated | 3.x | Fluidez do mascote em thread nativa. |
| **Backend** | Node.js + Express | v20 / v5 | Ecossistema unificado e alta performance. |
| **Banco de Dados** | PostgreSQL | 16 | Suporte a dados relacionais e JSONB. |
| **ORM** | Prisma | 5.x | Type safety e migrações declarativas. |
| **Auth** | Firebase Auth | v10 | Gestão de identidade e autenticação JWT. |
| **Clima** | OpenWeatherMap | v3 | Dados contextuais para recomendações. |
| **Deployment** | Railway / Render | - | Infraestrutura gerenciada e deploy via Git. |