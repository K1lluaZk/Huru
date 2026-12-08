# AGENTS.md — Huru

> Instrucciones para agentes de IA (Codex, Claude, Cursor, Copilot) en este repositorio.
> Memoria completa de Mario: https://github.com/K1lluaZk/ai-memory. Este archivo ya trae lo esencial, por si esa memoria no está disponible en la máquina.
> Si algo choca, manda: lo que yo diga en el chat > este archivo > la memoria global.

## Proyecto
- **Huru:** tienda online (e-commerce) full stack con productos, usuarios, carrito, pedidos y panel de administración.
- **Tipo:** educativo (Proyecto Final de Programación III) → **todo en español**: código nuevo, comentarios, mensajes de error, commits, PRs y documentación. Habla conmigo en español.
- Las palabras técnicas que ya usa el proyecto (`controller`, `routes`, `service`, `middleware`) se quedan como están.

## Stack
| Parte | Tecnología |
|---|---|
| `frontend/` | React 18 + TypeScript + Vite, Tailwind CSS, HeroUI, React Router 6, Axios, lucide-react, framer-motion |
| `backend/` | Node.js + Express 4 (JavaScript, CommonJS), Prisma 5 + PostgreSQL, JWT + bcrypt, express-validator, helmet, morgan |
| `selenium-tests/` | Selenium WebDriver + Mocha (E2E) |
| Deploy | Vercel (`vercel.json`) |

## Comandos
```bash
# Backend
cd backend
cp .env.example .env          # configurar DATABASE_URL, DIRECT_URL y JWT_SECRET
npm install
npx prisma migrate dev        # aplicar migraciones
npm run seed                  # datos de prueba
npm run dev                   # servidor con nodemon
npm test                      # Jest (+ Supertest)

# Frontend
cd frontend
cp .env.example .env          # VITE_API_URL
npm install
npm run dev                   # http://localhost:5173
npm run lint
npm run build                 # tsc -b && vite build

# E2E (backend y frontend corriendo, BD con el seed)
cd selenium-tests
npm install
npm test
```

## Estructura y patrones (respétalos)

### Backend (`backend/src/`)
`routes/` → `validators/` (express-validator) + `middleware/validate.js` → `controllers/` → Prisma (`config/prisma.js`)
- Una ruta, un validador, un controlador **por módulo**: `auth`, `product`, `category`, `cart`, `order`, `admin`. Un módulo nuevo sigue el mismo patrón y se registra en `routes/index.js`.
- Envuelve los controladores en `asyncHandler`. Lanza los errores con `ApiError`; el `errorHandler` central los traduce, incluidos los errores conocidos de Prisma. No metas `try/catch` sueltos que respondan a mano.
- Autorización con `authenticate` + `authorize('ADMIN' | 'CLIENT')`. El backend es la fuente de verdad; el `ProtectedRoute` del frontend es solo para la experiencia de usuario.
- Cambios de esquema: edita `prisma/schema.prisma` y crea **una migración** (`npx prisma migrate dev --name <descripcion>`). Nunca edites migraciones ya aplicadas. Actualiza `seed.js` si hace falta.
- Decisiones que no se tocan:
  - **Baja lógica** de productos (`isActive: false`), nunca borrado físico.
  - **Carrito persistido** en BD por `userId`.
  - **Checkout en una sola `prisma.$transaction`**: crear el pedido, descontar stock y vaciar el carrito.

### Frontend (`frontend/src/`)
- `pages/` (vistas de cliente) y `pages/admin/` (vistas de administrador), `components/` reutilizables, `context/` (`AuthContext`, `CartContext`).
- **Toda llamada HTTP pasa por `services/`** (`api.ts` adjunta el JWT). Nada de `axios`/`fetch` directo en componentes.
- Los tipos compartidos van en `types/index.ts`. TypeScript estricto, sin `any`.
- Estilos con Tailwind y componentes de HeroUI; no agregues otra librería de UI.

### Docs y pruebas
- `docs/historias-de-usuario.md` y `docs/casos-de-prueba.md` llevan la trazabilidad historia → caso de prueba → test de Selenium. **Si agregas o cambias una funcionalidad, actualiza los dos y su test E2E.**

## Reglas que siempre aplican
1. **No rompas lo que ya funciona.** Lee el código relacionado antes de tocarlo y haz cambios mínimos. Avísame antes de cambiar contratos de API, el esquema de BD o algo compartido. No refactorices lo que no te pedí.
2. **Tests:** toda funcionalidad nueva o bug corregido lleva su test. Backend con Jest + Supertest en `backend/tests/` (está configurado pero todavía no hay tests: créalos al tocar el backend). E2E con Selenium en `selenium-tests/tests/`. Corre las pruebas antes de decir "listo".
3. **Git Flow:** `main` (producción) y `dev` (integración), más `feature/*`, `release/*` y `hotfix/*`. Nunca trabajes directo en `main` ni en `dev`.
   - Este repo todavía **no tiene `dev`**: si no existe, créala desde `main` antes de la primera feature.
   - Commits con Conventional Commits en español (`feat(carrito): agrega cupones de descuento`), un cambio lógico por commit.
4. **CI/CD:** el repo aún no tiene pipeline. Si te lo pido, crea `.github/workflows/ci.yml` con lint, tests y build de `backend` y `frontend` en push y PR a `main` y `dev`.
5. **Seguridad:** nada de secretos en el código ni en commits (`.env` fuera del repo; `.env.example` sin valores reales). Valida toda entrada con express-validator. Nunca devuelvas `password` en las respuestas.
6. **Nunca sin preguntarme:** `prisma migrate reset`, borrar datos, `git push --force`, merge a `main` o desplegar.
7. Antes de un cambio grande, dame un plan corto. Al terminar, dime qué cambió, cómo probarlo y qué queda pendiente.

## Configuración local
- El backend usa `PORT=4000` y el frontend apunta a `http://localhost:4000/api` por defecto. Mantén ambos valores alineados si cambias el puerto.
- Prisma requiere `DATABASE_URL` y `DIRECT_URL`; en desarrollo local pueden apuntar a la misma base de datos.
