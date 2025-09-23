# 🚀 Deploy

Esta seção descreve como gerar o build de produção e publicar o **ProjetoAngular**.

---

## 📦 Build de Produção
Para gerar os arquivos otimizados para produção, execute o comando:

```bash
ng build --configuration production
```

Os arquivos finais ficarão na pasta:
```
dist/ProjetoAngular/
```

---

## 🌐 Onde hospedar
Você pode hospedar os arquivos gerados em diversos provedores, como:
- [Vercel](https://vercel.com/)
- [Netlify](https://www.netlify.com/)
- [GitHub Pages](https://pages.github.com/)
- Servidores próprios (Apache, Nginx, etc.)

---

## ⚙️ Variáveis de ambiente
Caso seu projeto dependa de APIs, configure as URLs em `environment.ts` antes do build.

Exemplo:
```typescript
export const environment = {
  production: true,
  apiUrl: 'https://api.meuprojeto.com'
};
```

---

✅ Após o deploy, acesse sua aplicação pela URL fornecida pelo provedor de hospedagem.
