# 🔌 API e Integração

O **ProjetoAngular** pode se comunicar com APIs externas para buscar e enviar dados.  
Abaixo estão exemplos de como essa integração é feita usando **HttpClient**.

---

## 📥 Exemplo: Serviço de Usuários
Arquivo: `user.service.ts`

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { User } from '../models/user.model';
import { environment } from 'src/environments/environment';

@Injectable({
  providedIn: 'root'
})
export class UserService {
  private apiUrl = `${environment.apiUrl}/users`;

  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl);
  }
}
```

---

## 🔑 Exemplo: Autenticação
Arquivo: `auth.service.ts`

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { environment } from 'src/environments/environment';

@Injectable({
  providedIn: 'root'
})
export class AuthService {
  private apiUrl = `${environment.apiUrl}/auth`;

  constructor(private http: HttpClient) {}

  login(email: string, password: string): Observable<any> {
    return this.http.post(`${this.apiUrl}/login`, { email, password });
  }
}
```

---

## ⚙️ Configuração de ambiente
As URLs da API ficam configuradas no arquivo:

```
src/environments/environment.ts
```

Exemplo (desenvolvimento):
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api'
};
```

Exemplo (produção):
```typescript
export const environment = {
  production: true,
  apiUrl: 'https://api.meuprojeto.com'
};
```

---

## 🛡️ Tratamento de erros com Interceptor
Arquivo: `error.interceptor.ts`

```typescript
import { Injectable } from '@angular/core';
import { HttpEvent, HttpInterceptor, HttpHandler, HttpRequest, HttpErrorResponse } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError } from 'rxjs/operators';

@Injectable()
export class ErrorInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    return next.handle(req).pipe(
      catchError((error: HttpErrorResponse) => {
        console.error('Erro na API:', error.message);
        return throwError(() => error);
      })
    );
  }
}
```

---

## 🔐 Adicionando Token de Autenticação
Arquivo: `auth.interceptor.ts`

```typescript
import { Injectable } from '@angular/core';
import { HttpEvent, HttpInterceptor, HttpHandler, HttpRequest } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = localStorage.getItem('token');

    if (token) {
      const cloned = req.clone({
        headers: req.headers.set('Authorization', `Bearer ${token}`)
      });
      return next.handle(cloned);
    }

    return next.handle(req);
  }
}
```

---

## 📌 Boas práticas de integração
- Centralizar todas as chamadas de API em **services**.  
- Usar **interceptors** para autenticação e tratamento de erros.  
- Manter URLs em `environment.ts` para facilitar deploys.  
- Criar **models/interfaces** para tipar as respostas da API.  
- Sempre tratar erros com `catchError`.

---

✅ Assim garantimos uma integração segura, organizada e fácil de manter.
