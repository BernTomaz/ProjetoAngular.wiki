# 🛠️ Guia de Desenvolvimento

Este guia descreve como estender e manter o **ProjetoAngular**.

## 📦 Criar um novo componente
Use o Angular CLI:
    ng generate component components/nome-componente

## ⚡ Criar um novo serviço
    ng generate service services/nome-servico

## 📝 Boas práticas adotadas
- Utilizar **Reactive Forms** para formulários.
- Manter **componentes reutilizáveis** dentro de `components/`.
- Centralizar lógica de negócio e comunicação com API em `services/`.
- Declarar interfaces e classes de dados em `models/`.
- Garantir formatação de código com **Prettier** + **ESLint**.

## 🧪 Rodar testes
    ng test

---

💡 Sempre siga estas diretrizes para manter a padronização do código.
