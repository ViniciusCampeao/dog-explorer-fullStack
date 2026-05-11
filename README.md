# Dog Explorer

Projeto SPA desenvolvido em React.js para a disciplina de Programação Web Fullstack.

## Descrição

O Dog Explorer é uma aplicação web que permite consultar raças de cachorros usando uma API JSON pública. O usuário pode buscar uma raça, visualizar imagens, trocar a imagem principal, consultar uma galeria e acessar o histórico das últimas buscas.

## API utilizada

Dog CEO API

- Lista de raças: `https://dog.ceo/api/breeds/list/all`
- Imagens por raça: `https://dog.ceo/api/breed/{breed}/images/random/6`
- Imagens por sub-raça: `https://dog.ceo/api/breed/{breed}/{subBreed}/images/random/6`

## Hook/Função React escolhida

`useReducer`

Utilizado para centralizar o controle de estados da aplicação, como carregamento, erros, raças, resultado da busca, imagem atual e histórico.

Também foi usado `useMemo` no componente de listagem para otimizar o filtro de raças.

## Biblioteca externa escolhida

React Hook Form

Utilizada para validar o formulário de busca antes do envio dos dados para a API.

## Comunicação entre componentes

Context API

Os dados principais da aplicação são compartilhados por meio do `AnimalContext`.

## Estrutura principal

```txt
src/
  components/
    App.jsx
    SearchForm.jsx
    BreedCard.jsx
    BreedList.jsx
    SearchHistory.jsx
    ImageGallery.jsx
    Loading.jsx
    ErrorMessage.jsx
    styles.css

  contexts/
    AnimalContext.jsx
    animalReducer.js
```

## Como executar

Instale as dependências:

```bash
npm install
```

Execute em modo desenvolvimento:

```bash
npm run dev
```

Gerar pacote de deployment:

```bash
npm run build
```