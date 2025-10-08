# Jobs Marketplace Backend

## Tech Stack
- Node.js + Express
- TypeScript
- PostgreSQL
- JWT (authentication)
- Sequelize / Prisma (ORM)
- Multer / AWS S3 SDK (file uploads)

## File Structure
```
backend/
├─ controllers/                                     # JobController, UserController, AuthController
├─ routes/                                          # jobRoutes, userRoutes, authRoutes
├─ models/                                          # Sequelize / Prisma models
├─ middleware/                                      # auth, rbac
├─ services/                                        # business logic
├─ utils/                                           # validation, error handling
└─ index.ts                                         # app entry
```