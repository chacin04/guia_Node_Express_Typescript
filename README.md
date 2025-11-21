# guia_Node_Express_Typescript
Guía rápida: **TypeScript + Express** paso a paso  
(Probado con Node ≥ 18)

---

### 1. Crea tu proyecto
```bash
mkdir ts-express && cd ts-express
npm init -y
```

---

### 2. Instala dependencias
```bash
# Runtime
npm install express dotenv

# Dev
npm install -D typescript ts-node nodemon \
             @types/node @types/express \
             eslint prettier eslint-config-prettier
```

---

### 3. Genera `tsconfig.json`
```bash
npx tsc --init
```

Edita el archivo resultante y deja **solo** lo esencial:
```jsonc
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

---

### 4. Arbolito de carpetas
```
ts-express
├─ src
│  ├─ index.ts
│  ├─ routes
│  │  └─ user.ts
│  └─ types     // tus interfaces
├─ dist         // generado por tsc
└─ nodemon.json
```

---

### 5. `nodemon.json` (arranque rápido)
```json
{
  "watch": ["src"],
  "ext": "ts",
  "exec": "ts-node ./src/index.ts"
}
```

---

### 6. Scripts en `package.json`
```json
"scripts": {
  "dev": "nodemon",
  "build": "tsc",
  "start": "node dist/index.js",
  "lint": "eslint src --ext .ts",
  "format": "prettier --write \"src/**/*.ts\""
}
```

---

### 7. Servidor mínimo (`src/index.ts`)
```ts
import express, { Application, Request, Response } from 'express';
import dotenv from 'dotenv';

dotenv.config();

const app: Application = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());

app.get('/', (_req: Request, res: Response) => {
  res.send('¡TypeScript + Express funcionando! 🚀');
});

app.listen(PORT, () => console.log(`Server on http://localhost:${PORT}`));
```

---

### 8. Corre en caliente
```bash
npm run dev
```
Abre [http://localhost:3000](http://localhost:3000) y verás el mensaje.

---

### 9. Tipar rutas (ejemplo `src/routes/user.ts`)
```ts
import { Router, Request, Response } from 'express';

const router = Router();

interface User {
  id: number;
  name: string;
}

const users: User[] = [{ id: 1, name: 'Ana' }];

router.get('/users', (_req: Request, res: Response<User[]>) => {
  res.json(users);
});

export default router;
```

En `index.ts`:
```ts
import userRoutes from './routes/user';
...
app.use('/api', userRoutes);
```

---

### 10. Build & producción
```bash
npm run build   # salida en dist/
npm start       # ejecuta dist/index.js
```

---

### 11. Docker (opcional)
**Dockerfile**:
```dockerfile
FROM node:18-alpine
WORKDIR /usr/app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["node","dist/index.js"]
```

---

### 12. Próximos pasos
- Añade **ESLint** + **Prettier** para calidad.  
- Usa **module-alias** o **tsconfig-paths** para imports absolutos.  
- Conecta **Prisma** o **TypeORM** con tus tipos.  
- Testea con **Jest** + `ts-jest`.

¡Listo! Tienes una API type-safe, escalable y con auto-reload.  
Happy coding 💪

