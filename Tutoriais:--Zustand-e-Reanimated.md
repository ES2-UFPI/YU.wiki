# Tutoriais:  Zustand e Reanimated

## Índice

* [1. Introdução: Estado Global e Animações](#1-introdução-estado-global-e-animações)
* [2. Preparação do Ambiente](#2-preparação-do-ambiente)
  * [Criando o projeto](#criando-o-projeto)
  * [Rodando o projeto](#rodando-o-projeto)
* [3. Instalando as libs](#3-instalando-as-libs)
* [4. Configurando o Babel](#4-configurando-o-babel)
* [5. Exemplo Prático](#5-exemplo-prático)
  * [Store com Zustand](#store-com-zustand)
  * [Animação com Reanimated](#animação-com-reanimated)
  * [Tela Contador](#tela-contador)
  * [Tela Goal](#tela-goal)
  * [Estrutura final do projeto](#estrutura-final-do-projeto)
* [Vídeo](#vídeo)
* [Referências](#referências)

---

## 1. Introdução: Estado Global e Animações

No desenvolvimento de interfaces com React Native, é comum lidar com dois desafios principais: o gerenciamento de dados compartilhados entre componentes e a criação de animações fluidas e performáticas. Para resolver esses problemas de forma eficiente, surgem ferramentas como **Zustand** e **React Native Reanimated**, cada uma com um papel bem definido.

O **Zustand** é uma biblioteca de gerenciamento de estado global que permite centralizar dados da aplicação em uma única estrutura acessível por qualquer componente. Sua principal característica é a simplicidade: com poucas linhas de código, é possível definir estados e ações que os modificam.

Já o **React Native Reanimated** é uma biblioteca voltada para animações, com foco em desempenho. Ao contrário de abordagens tradicionais que dependem da thread do JavaScript e de re-renderizações do React, o Reanimated executa animações diretamente na thread de interface (UI thread). Como resultado, as animações se tornam mais suaves, estáveis e independentes do ciclo de renderização.

Essas duas tecnologias atuam em camadas diferentes da aplicação. O Zustand é responsável pelo controle do estado, enquanto o Reanimated atua na apresentação visual, definindo como esses dados podem ser representados.

---

## 2. Preparação do Ambiente

Para iniciar o ambiente de desenvolvimento, utilizamos o Expo, que já fornece uma base configurada para aplicações React Native.

### Criando o projeto

```bash
npx create-expo-app@latest meu-app
cd meu-app
```

A estrutura inicial gerada será:

```
meu-app/
├── app/
│   ├── (tabs)/
│   │   ├── _layout.tsx     # configuração das abas
│   │   ├── index.tsx       # aba principal
│   │   └── explore.tsx     # aba secundária
│   └── _layout.tsx
├── assets/
├── components/
│   └── ui/
│       └── icon-symbol.tsx
├── constants/
│   └── theme.ts
├── hooks/
├── app.json
├── package.json
└── tsconfig.json
```

### Rodando o projeto

```bash
npx expo start --clear
```

Abra no celular com o app **Expo Go** ou em um emulador Android/iOS.

---

## 3. Instalando as libs

```bash
npx expo install zustand react-native-reanimated
```

> Sempre use `npx expo install`, pois ele garante versões compatíveis com o SDK atual.

---

## 4. Configurando o Babel

O template não gera o `babel.config.js` automaticamente. **Crie o arquivo na raiz do projeto:**

```js
// babel.config.js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: [
      'react-native-reanimated/plugin',
    ],
  };
};
```

> O plugin do Reanimated deve sempre ser o último, pois ele transforma o código após todos os outros plugins do Babel. Após salvar, reinicie com `npx expo start --clear`.

---

## 5. Exemplo Prático

O exemplo a seguir conecta as duas bibliotecas em um projeto com duas telas: **Contador** (controla o estado com botões animados) e **Goal** (lê o mesmo estado e exibe o progresso). O objetivo é demonstrar na prática como o Zustand compartilha estado entre telas sem passar props, e como o Reanimated adiciona animações fluidas sem impactar a performance.

### Store com Zustand

Crie a pasta `store/` na raiz e o arquivo `useCounterStore.ts`. O Zustand centraliza o estado da aplicação:

```ts
// store/useCounterStore.ts
import { create } from 'zustand';

interface CounterState {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}));
```

Esse estado é **global**: qualquer tela pode acessá-lo e reagir automaticamente às mudanças, sem necessidade de passar props.

---

### Animação com Reanimated

Crie o arquivo `components/PulseButton.tsx` com um botão com efeito de pulso contínuo:

```tsx
// components/PulseButton.tsx
import React, { useEffect } from 'react';
import { Pressable, Text, StyleSheet } from 'react-native';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withRepeat,
  withTiming,
  Easing,
} from 'react-native-reanimated';

interface Props {
  label: string;
  onPress: () => void;
}

export function PulseButton({ label, onPress }: Props) {
  const scale = useSharedValue(1);

  useEffect(() => {
    scale.value = withRepeat(
      withTiming(1.1, { duration: 600, easing: Easing.inOut(Easing.ease) }),
      -1,   // -1 = repete infinitamente
      true  // true = vai e volta (efeito yoyo)
    );
  }, []);

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }));

  return (
    <Animated.View style={animatedStyle}>
      <Pressable style={styles.button} onPress={onPress}>
        <Text style={styles.label}>{label}</Text>
      </Pressable>
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  button: {
    backgroundColor: '#6C63FF',
    paddingVertical: 14,
    paddingHorizontal: 32,
    borderRadius: 12,
  },
  label: {
    color: '#fff',
    fontSize: 16,
    fontWeight: '600',
  },
});
```

A animação ocorre diretamente na **UI thread**, garantindo fluidez e alto desempenho independente do ciclo de renderização do React.

---

### Tela Contador

A tela principal controla o estado global e exibe os botões animados. Substitua o conteúdo de `app/(tabs)/index.tsx`:

```tsx
// app/(tabs)/index.tsx
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { useCounterStore } from '@/store/useCounterStore';
import { PulseButton } from '@/components/PulseButton';

export default function HomeScreen() {
  const { count, increment, decrement, reset } = useCounterStore();

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Contador Global</Text>
      <Text style={styles.count}>{count}</Text>

      <View style={styles.row}>
        <PulseButton label="−" onPress={decrement} />
        <PulseButton label="+" onPress={increment} />
      </View>

      <PulseButton label="Resetar" onPress={reset} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    gap: 24,
    backgroundColor: '#F0EFFF',
  },
  title: {
    fontSize: 22,
    fontWeight: '700',
    color: '#333',
  },
  count: {
    fontSize: 72,
    fontWeight: '800',
    color: '#6C63FF',
  },
  row: {
    flexDirection: 'row',
    gap: 16,
  },
});
```

Permite incrementar, decrementar e resetar o valor, refletindo instantaneamente em toda a aplicação.

---

### Tela Goal

Crie o arquivo `app/(tabs)/goal.tsx`. Essa tela **apenas lê** o estado global:

```tsx
// app/(tabs)/goal.tsx
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { useCounterStore } from '@/store/useCounterStore';

const META = 10;

export default function GoalScreen() {
  const count = useCounterStore((state) => state.count);
  const atingiu = count >= META;

  return (
    <View style={styles.container}>
      {atingiu ? (
        <Text style={styles.conquista}>🎯 Objetivo alcançado!</Text>
      ) : (
        <>
          <Text style={styles.label}>Progresso</Text>
          <Text style={styles.progresso}>{count}/{META}</Text>
          <Text style={styles.dica}>Volte à aba Contador e incremente</Text>
        </>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    gap: 12,
    backgroundColor: '#F0EFFF',
  },
  label: {
    fontSize: 16,
    color: '#555',
  },
  progresso: {
    fontSize: 72,
    fontWeight: '800',
    color: '#6C63FF',
  },
  conquista: {
    fontSize: 28,
    fontWeight: '700',
    color: '#22C55E',
    textAlign: 'center',
  },
  dica: {
    fontSize: 13,
    color: '#999',
    marginTop: 8,
  },
});
```

Essa tela demonstra como o Zustand elimina a necessidade de passar props entre telas: o progresso é exibido automaticamente, sem nenhuma comunicação direta com a tela Contador.

---

### Estrutura final do projeto

```
meu-app/
├── app/
│   ├── (tabs)/
│   │   ├── _layout.tsx         # abas: Contador + Goal
│   │   ├── index.tsx           # tela com contador e botões animados
│   │   └── goal.tsx            # tela que exibe o progresso global
│   └── _layout.tsx
├── assets/
├── components/
│   ├── PulseButton.tsx         # animação com Reanimated 
│   └── ui/
│       └── icon-symbol.tsx     # mapeamento de ícones para Android
├── store/
│   └── useCounterStore.ts      # estado global com Zustand 
├── babel.config.js             # plugin do Reanimated configurado
├── app.json                    # newArchEnabled: false
├── package.json
└── tsconfig.json
```

---

## Vídeo

1-

---

## Referências

- [Documentação do Zustand](https://zustand.docs.pmnd.rs/learn/getting-started/introduction)
- [Documentação do Reanimated](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/getting-started)
