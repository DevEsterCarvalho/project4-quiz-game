## Quiz App (Vue 3)

Aplicação simples de quiz desenvolvida com **Vue 3**, onde o usuário responde perguntas de múltipla escolha e recebe feedback imediato, além de acompanhar sua pontuação em tempo real.

As perguntas são obtidas dinamicamente através da API pública Open Trivia Database.

---

## Funcionalidades

- Exibição de perguntas de múltipla escolha
- Seleção de apenas uma resposta por vez
- Validação da resposta ao enviar
- Feedback imediato (correto/incorreto)
- Contador de acertos e erros (score)
- Botão para carregar nova pergunta
- Atualização reativa da interface com Vue
- Embaralhamento das respostas

---

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- Vue.js
- Fetch API (consumo de API externa)

---

## Estrutura do projeto

/project  
│── App.vue  
│── components/  
│ └── ScoreBoard.vue

---

## Como executar o projeto

1.  Clone o repositório:

git clone https://github.com/seu-usuario/seu-repo.git

2.  Acesse a pasta do projeto:
    `cd seu-repo`

3.  Instale as dependências:
    `npm install`

4.  Execute o projeto:
    `npm run dev`

5.  Abra no navegador:
    `http://localhost:5173`

---

## Aprendizados

Neste projeto, pratiquei:

- Diretivas do Vue como:
  - - - `v-for`
  - `v-if`
  - `v-bind`
  - `v-model`
  - `@click`
- Manipulação de estado com `data()`
- Propriedades computadas (`computed`)
- Comunicação entre componentes (props)
- Consumo de API com `fetch`
- Reatividade e atualização automática da interface
- Controle de fluxo (resposta -> resultado -> próxima pergunta)

---

## Licença

Este projeto é apenas para fins de estudo através do curso de Vue JS 3 Completo com Composition API, Vuex & Vue Router via Udemy do Professor Ivan Lourenço Gomes.
