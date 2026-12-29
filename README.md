<div align="center">

# 🧠 Quiz App

**Crie seus próprios temas, cadastre perguntas e teste seus conhecimentos, tudo salvo no próprio celular**

![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo_SDK-54-000020?style=for-the-badge&logo=expo&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-local-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

[Sobre](#-sobre) • [Funcionalidades](#-funcionalidades) • [Como executar](#-como-executar) • [Banco de dados](#-banco-de-dados) • [English](#-english)

</div>

---

## 📖 Sobre

Aplicativo móvel de quiz feito com **React Native** e **Expo**. O conteúdo não vem pronto: você cria os temas, cadastra as perguntas e depois joga com elas. Tudo fica armazenado em um banco **SQLite** no aparelho, sem precisar de servidor, conta ou configuração de chaves.

## ✨ Funcionalidades

| | Recurso | Descrição |
|:-:|---------|-----------|
| 🏷️ | **Temas** | Crie quantos temas quiser, sem nomes repetidos |
| ❓ | **Perguntas** | Múltipla escolha com 4 alternativas e 1 correta |
| 🎯 | **Quiz sob medida** | Escolha o tema e a quantidade de perguntas |
| 🔀 | **Ordem aleatória** | Perguntas sorteadas e alternativas embaralhadas |
| 📊 | **Resultado** | Total de acertos e porcentagem ao final |

## 🎮 Como funciona

```mermaid
flowchart LR
    A[🏷️ Criar tema] --> B[❓ Cadastrar perguntas]
    B --> C[🎯 Escolher tema e quantidade]
    C --> D[🎮 Responder]
    D --> E[📊 Ver resultado]
    E --> C
```

1. Na aba **Add Tema**, cadastre um tema (por exemplo, *História*).
2. Na aba **Add Pergunta**, escolha o tema, escreva a pergunta, preencha as 4 alternativas e marque a correta.
3. Na aba **Início Quiz**, selecione o tema e quantas perguntas quer responder.
4. Toque em **Iniciar Quiz** e, no final, confira a sua porcentagem de acertos.

## 🧰 Tecnologias

| Tecnologia | Uso |
|------------|-----|
| [React Native](https://reactnative.dev/) | Interface do aplicativo |
| [Expo](https://expo.dev/) | Ambiente de desenvolvimento e execução |
| [Expo Router](https://docs.expo.dev/router/introduction/) | Navegação em abas baseada em arquivos |
| [Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/) | Persistência local dos dados |
| [Picker](https://github.com/react-native-picker/picker) | Seleção de tema e quantidade |
| [Ionicons](https://docs.expo.dev/guides/icons/) | Ícones das abas |

## 🚀 Como executar

**Pré-requisitos:** [Node.js](https://nodejs.org/) 20.19 ou superior e um emulador ou aparelho Android.

O código-fonte está no arquivo `QuizApp.zip`.

```bash
# 1. Clone o repositório
git clone https://github.com/felipeantoniofox/Quiz-App-Android-.git
cd Quiz-App-Android-

# 2. Extraia o projeto
unzip QuizApp.zip        # no PowerShell: Expand-Archive QuizApp.zip -DestinationPath .

# 3. Instale as dependências
cd QuizApp/QuizN2
npm install

# 4. Execute no Android
npx expo start --android
```

> 💡 O projeto usa o **Expo SDK 54**. O Expo Go da loja pode aceitar apenas versões mais novas do SDK; o comando acima instala a versão compatível no emulador ou no aparelho conectado por USB.

## 💾 Banco de dados

```mermaid
erDiagram
    temas ||--o{ perguntas : possui
    perguntas ||--o{ alternativas : possui
    temas {
        INTEGER id PK
        TEXT nome UK
    }
    perguntas {
        INTEGER id PK
        TEXT pergunta
        INTEGER tema_id FK
    }
    alternativas {
        INTEGER id PK
        INTEGER pergunta_id FK
        TEXT alternativa
        INTEGER is_correta
    }
```

As tabelas são criadas automaticamente na primeira execução.

## 📂 Estrutura do projeto

Conteúdo principal de `QuizApp/QuizN2`:

```text
QuizN2/
├── app/
│   ├── (tabs)/
│   │   ├── index.js         # Tela inicial: tema e quantidade
│   │   ├── game.js          # Jogo e resultado
│   │   ├── AddTema.js       # Cadastro de temas
│   │   ├── AddPergunta.js   # Cadastro de perguntas
│   │   └── _layout.tsx      # Navegação em abas
│   └── _layout.tsx          # Layout raiz
├── __utils/
│   └── database.js          # Acesso ao SQLite
├── assets/                  # Ícones e imagens
└── package.json
```

## 🔭 Próximos passos

- [ ] Editar e excluir temas e perguntas
- [ ] Remover a aba de exemplo *Explore* e ocultar a aba *game*
- [ ] Guardar o histórico de pontuações
- [ ] Adicionar capturas de tela a este README

## 🌎 English

<details>
<summary><b>Read in English</b></summary>

<br>

**Quiz App** is a mobile application built with React Native and Expo. You create your own themes, add multiple-choice questions and then play them. All data is stored locally in SQLite, so no server, account or API keys are needed.

**Features**

- Create themes with unique names
- Add questions with 4 options and 1 correct answer
- Pick a theme and how many questions to answer
- Random question order and shuffled options
- Final score and percentage

**Run it** (Node.js 20.19+ and an Android emulator or device)

```bash
git clone https://github.com/felipeantoniofox/Quiz-App-Android-.git
cd Quiz-App-Android-
unzip QuizApp.zip
cd QuizApp/QuizN2
npm install
npx expo start --android
```

</details>

---

<div align="center">

Publicado por [@felipeantoniofox](https://github.com/felipeantoniofox)

</div>
