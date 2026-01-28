# 📌 Formulário em React

📍 Este é o projeto react-form — um formulário criado com React e Vite para capturar dados do usuário num formulário moderno e funcional.

🔗 Repositório: https://github.com/pitombeira1984/react-form

🌐 Página publicada: https://pitombeira1984.github.io/react-form/

## 🚀 Tecnologias Utilizadas

Este projeto foi construído com as seguintes ferramentas:

🔹 React.js

🔹 Vite (para bundling e desenvolvimento rápido)

🔹 HTML / CSS / JavaScript

🔹 GitHub Pages para hospedagem da versão final

## 📁 Estrutura do Projeto

```plaintext
REACT_FORM/
└── vite-form/
    ├── dist/
    │   ├── assets/
    │   │   ├── BG_Astronalta-DHYvdLQ.svg
    │   │   ├── index-BF0lCHWV.js
    │   │   └── index-DPWkpK13.css
    │   ├── BG_Astronalta.svg
    │   └── index.html
    ├── node_modules/
    ├── public/
    │   └── BG_Astronalta.svg
    ├── src/
    │   ├── assets/
    │   ├── components/
    │   │   ├── MyForm.css
    │   │   └── MyForm.jsx
    │   ├── App.css
    │   ├── App.jsx
    │   ├── index.css
    │   └── main.jsx
    ├── .gitignore
    ├── eslint.config.js
    ├── index.html
    ├── LICENSE
    ├── package-lock.json
    ├── package.json
    ├── README.md
    └── vite.config.js
```

## ⚙️ Como Usar (Instalação)

Siga os passos abaixo para rodar o projeto localmente:

Clone o repositório

git clone https://github.com/pitombeira1984/react-form.git


Instale as dependências

npm install


Inicie em modo de desenvolvimento

npm run dev


A aplicação será aberta em:

http://localhost:5173

## 🎯 O que este Projeto Faz

✔️ Formulário simples usando React
✔️ Captura dados do usuário
✔️ Interface responsiva
✔️ Pode ser base para adicionar validação ou enviar dados para uma API real

## 💡 Sugestões de evolução:
Adicionar validação com bibliotecas como Formik ou React Hook Form , conexão com backend para salvar os dados, estilos com Tailwind ou Material UI, etc.

## 📦 Scripts Disponíveis

No diretório do projeto, você pode rodar:

Script	Descrição
npm run dev	Roda a aplicação em modo desenvolvimento
npm run build	Gera os arquivos otimizados para produção
npm run preview	Visualiza o build final localmente

## 🛠️ Deploy no GitHub Pages

Se quiser reaplicar o deploy no GitHub Pages:

Instale o pacote (caso já não esteja):

npm install gh-pages --save-dev


**No package.json, adicione:**

"homepage": "https://pitombeira1984.github.io/react-form",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}


**Em seguida rode:**

npm run deploy


Isso criará a pasta de produção e publicará no GitHub Pages 👌

## 🤝 Contribuições

Contribuições são bem-vindas!
Quer melhorar, adicionar validação, ou criar uma versão com backend? Abra uma issue ou envie um pull request. 🚀

## 📄 Licença

Este projeto está com licença MIT — fique à vontade para usar em seus portfólios e projetos pessoais.