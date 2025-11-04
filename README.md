# Objetivo

Implementar o componente de cadastro (`SignUp.tsx`) de acordo com os padrões e arquitetura do projeto **FinancApp**, utilizando **React**, **TypeScript** e as bibliotecas já disponíveis no projeto.

Desenvolver o componente `SignUp.tsx`, garantindo:
- Validação dos campos do formulário;
- Feedback visual adequado para o usuário (erros, sucesso, carregamento).

---

## Requisitos Técnicos

### 1. Estrutura básica
O componente deve:
- Ser criado em `src/pages/SignUp.tsx`;
- Utilizar **React Hooks** (`useState`, `useNavigate`);
- Estar tipado em **TypeScript**.

---

### 2. Campos do formulário

- **name** — nome completo do usuário (mínimo 3 caracteres);  
- **email** — formato válido de e-mail;  
- **password** — mínimo 6 caracteres;  
- **confirmPassword** — deve coincidir com `password`.

---

### 3. Funcionalidades

- Exibir mensagens de erro quando os campos forem inválidos;  
- Bloquear o botão **“Cadastrar”** enquanto o formulário for inválido.

---

### 4. Estilo e UI

- Reutilizar componentes do projeto (botões, inputs e layout);  
- Seguir o mesmo padrão de design da tela de **Login**;  
- Utilizar estilização via **Styled Components** ou **CSS Modules** (conforme o padrão do projeto).

---

### 5. Validação

- Pode usar uma biblioteca de validação (como **yup**) ou validação manual com **TypeScript**;  
- Mostrar mensagens específicas abaixo de cada campo inválido.

---

### 6. Dicas

- Consulte o componente `Login.tsx` como referência para estrutura, navegação e integração com `authService`;  
- Utilize o hook `useNavigate()` do `react-router-dom` para redirecionamento.

---

### 7. Entregáveis

- Endereço do **GitHub** com o projeto **FinancApp**.
