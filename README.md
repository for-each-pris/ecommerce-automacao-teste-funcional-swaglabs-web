# 🧪 Ecommerce Automação de Teste Funcional — SwagLabs Web

Este projeto contém a **automação de testes funcionais para a aplicação web SwagLabs**, uma plataforma de e-commerce utilizada para fins educacionais e prática de testes automatizados.

O objetivo é validar os principais fluxos do sistema, garantindo que as funcionalidades essenciais do e-commerce estejam funcionando corretamente.

---

## 📌 Sobre o Projeto

A automação cobre cenários como:

- Login de usuários
- Listagem de produtos
- Adição e remoção de itens no carrinho
- Fluxo de checkout
- Validações de mensagens e comportamentos esperados

Os testes foram desenvolvidos seguindo boas práticas de automação, com foco em legibilidade, organização e fácil manutenção.

---

## 📂 Estrutura do Projeto

```plaintext
├── src/
│   ├── main/
│   │   └── java/                # Classes base e Page Objects
│   └── test/
│       └── java/                # Testes automatizados
├── features/                    # Cenários escritos em Gherkin
├── pom.xml                      # Gerenciamento de dependências (Maven)
├── .gitignore
└── README.md
