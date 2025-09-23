# ❓ FAQ – Perguntas e Problemas Comuns

Aqui estão algumas dúvidas frequentes sobre o **ProjetoAngular** e suas soluções.

---

## 1. O projeto não inicia, aparece erro de dependência
- Rode novamente:
  ```bash
  npm install
  ```
- Certifique-se de que o **Node.js** está atualizado para a versão LTS.

---

## 2. Como mudar a porta padrão (4200)?
Execute o comando:
```bash
ng serve --port 4300
```

---

## 3. O build de produção está quebrado
- Verifique se foi utilizado o comando correto:
  ```bash
  ng build --configuration production
  ```
- Cheque os arquivos `angular.json` e `environment.ts` para garantir que estão configurados corretamente.

---

## 4. O navegador não atualiza automaticamente
- Certifique-se de rodar com `ng serve`.
- Se usar Docker ou VM, verifique se a porta está exposta corretamente.

---

## 5. Onde ficam os arquivos finais para deploy?
Na pasta:
```
dist/ProjetoAngular/
```

---

Se sua dúvida não está aqui, abra uma **Issue** no GitHub para receber suporte. 😉
