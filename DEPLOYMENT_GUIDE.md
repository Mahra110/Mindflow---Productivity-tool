# Production Deployment Guide

## Deployment Options

### Option 1: Separate Hosting (Recommended)

**Frontend (Vercel):**
- Deploy Next.js app to Vercel
- Environment variable: `NEXT_PUBLIC_API_URL=https://your-backend.com/api`

**Backend (Railway/Render/DigitalOcean):**
- Deploy Node.js Express server
- Environment variables:
  - `MYSQL_HOST`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE`
  - `FRONTEND_URL=https://your-app.vercel.app`
  - `NODE_ENV=production`

**Database (PlanetScale/AWS RDS/DigitalOcean):**
- Use managed MySQL service
- Get connection credentials
- Update backend environment variables

### Option 2: Full-Stack on Vercel

Deploy backend as Vercel Serverless Functions:

1. Move backend routes to `app/api/*` folders
2. Convert Express routes to Next.js API routes
3. Use Vercel's MySQL integration or external MySQL

### Backend Deployment Steps (Railway Example)

1. **Create Railway Account**: https://railway.app
2. **Create New Project** → Deploy from GitHub
3. **Add MySQL Database Service**
4. **Configure Environment Variables**:
   \`\`\`
   MYSQL_HOST=[from Railway]
   MYSQL_PORT=[from Railway]
   MYSQL_USER=[from Railway]
   MYSQL_PASSWORD=[from Railway]
   MYSQL_DATABASE=mindflow_db
   FRONTEND_URL=https://your-app.vercel.app
   NODE_ENV=production
   \`\`\`
5. **Deploy Command**: `npm start`
6. **Start Command**: `node server.js`

### Frontend Deployment Steps (Vercel)

1. **Connect GitHub Repository**
2. **Configure Build Settings**:
   - Framework: Next.js
   - Build Command: `npm run build`
   - Output Directory: `.next`
3. **Add Environment Variable**:
   - `NEXT_PUBLIC_API_URL=https://your-railway-app.railway.app/api`
4. **Deploy**

## Security Checklist

- [ ] Use strong MySQL password
- [ ] Enable MySQL SSL connections
- [ ] Set `NODE_ENV=production`
- [ ] Configure CORS with specific origins
- [ ] Use HTTPS for all connections
- [ ] Never commit `.env` files
- [ ] Implement rate limiting
- [ ] Add authentication middleware
- [ ] Sanitize all user inputs
- [ ] Regular database backups

## Performance Optimization

- Use MySQL connection pooling (already configured)
- Add database indexes (already configured)
- Enable compression middleware
- Use Redis for caching (optional)
- CDN for static assets
