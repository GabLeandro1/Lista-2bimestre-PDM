# 📊 Aplicativo de Enquetes

Aplicativo Android desenvolvido em Kotlin, utilizando o Firebase Realtime Database para armazenar perguntas, opções de resposta e contabilizar os votos dos participantes.

O projeto tem como objetivo permitir que os usuários visualizem uma enquete, selecionem uma opção e registrem seus votos, com atualização das informações armazenadas no banco de dados.

## 🚀 Tecnologias utilizadas

- **Kotlin** – Linguagem de programação.
- **Android Studio** – Ambiente de desenvolvimento.
- **Firebase Realtime Database** – Armazenamento e sincronização dos dados em tempo real.
- **XML** – Construção das interfaces do aplicativo.

## 📱 Funcionalidades

- Exibição da pergunta da enquete.
- Apresentação das opções de resposta.
- Seleção de uma opção pelo usuário.
- Registro dos votos no Firebase.
- Atualização da quantidade de votos.
- Exibição da quantidade de votos de cada alternativa.

## 🖼️ Demonstração do aplicativo

### Tela principal

<img width="397" height="825" alt="image" src="https://github.com/user-attachments/assets/9a98539b-577e-4902-ad83-d436ad90252a" />

### Tela de votação

<img width="403" height="828" alt="image" src="https://github.com/user-attachments/assets/26383b28-0c59-453c-8b2a-b2ce07c583ed" />

### Banco de dados Firebase

<img width="1142" height="687" alt="image" src="https://github.com/user-attachments/assets/e3be916b-eeec-42c4-b24c-ed6e2ac7faee" />

## 🗄️ Estrutura do banco de dados

O projeto utiliza o Firebase Realtime Database para armazenar as informações das enquetes.

Exemplo da estrutura utilizada:

```json
{
  "enquetes": {
    "enquete1": {
      "pergunta": "Qual sua linguagem favorita?",
      "opcoes": {
        "opcao1": {
          "Titulo": "Java",
          "QtdVotos": 0
        },
        "opcao2": {
          "Titulo": "Kotlin",
          "QtdVotos": 0
        },
        "opcao3": {
          "Titulo": "Python",
          "QtdVotos": 0
        }
      }
    }
  }
}
```

## ⚙️ Como executar o projeto

1. Clone este repositório:

```bash
git clone URL_DO_SEU_REPOSITORIO
```

2. Abra o projeto no Android Studio.
3. Configure um projeto no Firebase Console.
4. Adicione o aplicativo Android ao projeto Firebase.
5. Coloque o arquivo `google-services.json` na pasta `app`.
6. Ative o Firebase Realtime Database.
7. Configure as regras de acesso do banco de dados.
8. Sincronize o Gradle e execute o aplicativo.

## 📂 Organização das imagens

Para adicionar as capturas de tela ao README, crie uma pasta chamada `imagens` na raiz do projeto:

```text
📁 projeto-enquetes
 ├── 📁 app
 ├── 📁 imagens
 │    ├── tela-principal.png
 │    ├── tela-votacao.png
 │    ├── resultado-enquete.png
 │    └── firebase-database.png
 ├── 📁 gradle
 └── README.md
```

## 🎯 Objetivo do projeto

Este projeto foi desenvolvido com o propósito de praticar o desenvolvimento de aplicações Android utilizando Kotlin, integração com serviços em nuvem e manipulação de dados em tempo real por meio do Firebase.

---

**Desenvolvido como projeto de estudos.**
