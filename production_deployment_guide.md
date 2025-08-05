# Maya Sensory Bliss - Production Deployment Guide

## Overview

This guide provides step-by-step instructions for deploying the Maya Sensory Bliss application to various hosting platforms for permanent, public access.

## Deployment Options

### Option 1: Vercel (Recommended for Frontend)

**Best for:** Quick deployment, automatic builds, excellent performance

#### Frontend Deployment to Vercel

1. **Prepare the Frontend**
   ```bash
   cd maya-sensory-bliss-frontend
   npm run build
   ```

2. **Deploy via Vercel CLI**
   ```bash
   # Install Vercel CLI
   npm install -g vercel
   
   # Login to Vercel
   vercel login
   
   # Deploy
   vercel --prod
   ```

3. **Deploy via Vercel Website**
   - Go to https://vercel.com
   - Connect your GitHub account
   - Import the frontend project
   - Vercel will automatically build and deploy

**Result:** Your frontend will be available at a permanent URL like `https://maya-sensory-bliss.vercel.app`

### Option 2: Netlify (Alternative for Frontend)

**Best for:** Simple deployment, form handling, edge functions

#### Frontend Deployment to Netlify

1. **Build the Project**
   ```bash
   cd maya-sensory-bliss-frontend
   npm run build
   ```

2. **Deploy via Netlify CLI**
   ```bash
   # Install Netlify CLI
   npm install -g netlify-cli
   
   # Login to Netlify
   netlify login
   
   # Deploy
   netlify deploy --prod --dir=dist
   ```

3. **Deploy via Netlify Website**
   - Go to https://netlify.com
   - Drag and drop the `dist` folder
   - Or connect your GitHub repository

**Result:** Your frontend will be available at a permanent URL like `https://maya-sensory-bliss.netlify.app`

### Option 3: Heroku (For Full-Stack Deployment)

**Best for:** Complete application deployment with backend

#### Full Application Deployment to Heroku

1. **Prepare the Application**
   ```bash
   # Create a new directory for Heroku deployment
   mkdir maya-sensory-bliss-heroku
   cd maya-sensory-bliss-heroku
   
   # Copy backend files
   cp -r ../sensory_profile_backend/* .
   
   # Build frontend and copy to backend static folder
   cd ../maya-sensory-bliss-frontend
   npm run build
   cp -r dist/* ../maya-sensory-bliss-heroku/src/static/
   ```

2. **Create Heroku Configuration Files**

   **Procfile:**
   ```
   web: python src/main.py
   ```

   **runtime.txt:**
   ```
   python-3.11.0
   ```

   **requirements.txt:** (ensure it includes)
   ```
   flask
   flask-cors
   flask-sqlalchemy
   gunicorn
   ```

3. **Deploy to Heroku**
   ```bash
   # Install Heroku CLI from https://devcenter.heroku.com/articles/heroku-cli
   
   # Login to Heroku
   heroku login
   
   # Create Heroku app
   heroku create maya-sensory-bliss
   
   # Deploy
   git init
   git add .
   git commit -m "Initial deployment"
   git push heroku main
   ```

**Result:** Your full application will be available at `https://maya-sensory-bliss.herokuapp.com`

### Option 4: DigitalOcean App Platform

**Best for:** Scalable deployment with database

#### Deployment to DigitalOcean

1. **Prepare Repository**
   - Upload your code to GitHub
   - Ensure both frontend and backend are in the same repository

2. **Create App on DigitalOcean**
   - Go to https://cloud.digitalocean.com/apps
   - Click "Create App"
   - Connect your GitHub repository
   - Configure build settings:
     - **Frontend:** Build command: `npm run build`, Output directory: `dist`
     - **Backend:** Build command: `pip install -r requirements.txt`

3. **Configure Environment Variables**
   - Set `FLASK_ENV=production`
   - Set `DATABASE_URL` if using external database

**Result:** Your application will be available at a permanent DigitalOcean URL

## Quick Deployment (Recommended)

### For Immediate Deployment: Use Vercel + Railway

This combination provides the fastest deployment with minimal configuration:

#### Step 1: Deploy Frontend to Vercel
```bash
cd maya-sensory-bliss-frontend
npx vercel --prod
```

#### Step 2: Deploy Backend to Railway
1. Go to https://railway.app
2. Connect GitHub account
3. Deploy the backend folder
4. Railway will automatically detect it's a Flask app

#### Step 3: Update Frontend API URLs
Update the frontend to point to your Railway backend URL.

## Environment Configuration

### Production Environment Variables

**Backend (.env file):**
```
FLASK_ENV=production
SECRET_KEY=your-super-secret-key-here
DATABASE_URL=your-database-url
CORS_ORIGINS=https://your-frontend-domain.com
```

**Frontend (environment variables):**
```
VITE_API_URL=https://your-backend-domain.com/api
VITE_APP_NAME=Maya Sensory Bliss
```

## Database Setup for Production

### Option 1: PostgreSQL on Heroku
```bash
# Add PostgreSQL addon
heroku addons:create heroku-postgresql:hobby-dev
```

### Option 2: PlanetScale (MySQL)
1. Create account at https://planetscale.com
2. Create database
3. Get connection string
4. Update DATABASE_URL

### Option 3: Supabase (PostgreSQL)
1. Create account at https://supabase.com
2. Create project
3. Get connection string
4. Update DATABASE_URL

## Domain Configuration

### Custom Domain Setup

1. **Purchase Domain** (from GoDaddy, Namecheap, etc.)

2. **Configure DNS**
   - For Vercel: Add CNAME record pointing to `cname.vercel-dns.com`
   - For Netlify: Add CNAME record pointing to your Netlify subdomain
   - For Heroku: Add CNAME record pointing to your Heroku app URL

3. **SSL Certificate**
   - Most platforms (Vercel, Netlify, Heroku) provide automatic SSL
   - Your site will be accessible via `https://yourdomain.com`

## Performance Optimization

### Frontend Optimizations
```bash
# Build with optimizations
npm run build

# Analyze bundle size
npm install -g webpack-bundle-analyzer
npx webpack-bundle-analyzer dist/static/js/*.js
```

### Backend Optimizations
- Use Gunicorn for production WSGI server
- Enable gzip compression
- Implement caching headers
- Use CDN for static assets

## Monitoring and Analytics

### Add Google Analytics
```html
<!-- Add to index.html -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Error Monitoring with Sentry
```bash
npm install @sentry/react
```

## Security Checklist

- [ ] HTTPS enabled
- [ ] Environment variables secured
- [ ] CORS properly configured
- [ ] Input validation implemented
- [ ] Rate limiting enabled
- [ ] Error messages don't expose sensitive data
- [ ] Database credentials secured
- [ ] API keys not exposed in frontend

## Cost Estimates

### Free Tier Options
- **Vercel:** Free for personal projects
- **Netlify:** Free for personal projects
- **Railway:** $5/month for hobby plan
- **Heroku:** $7/month for basic dyno

### Paid Options
- **DigitalOcean:** $12/month for basic app
- **AWS:** Variable based on usage
- **Google Cloud:** Variable based on usage

## Backup and Recovery

### Database Backups
```bash
# For PostgreSQL
pg_dump $DATABASE_URL > backup.sql

# For MySQL
mysqldump -u username -p database_name > backup.sql
```

### Code Backups
- Use Git with GitHub/GitLab
- Regular commits and tags
- Separate branches for production

## Scaling Considerations

### When to Scale
- More than 1000 daily active users
- Response times > 2 seconds
- Database queries taking too long

### Scaling Options
- **Horizontal:** Multiple server instances
- **Vertical:** Larger server resources
- **Database:** Read replicas, connection pooling
- **CDN:** CloudFlare, AWS CloudFront

## Support and Maintenance

### Regular Tasks
- [ ] Monitor application performance
- [ ] Update dependencies monthly
- [ ] Review error logs weekly
- [ ] Backup database weekly
- [ ] Test affiliate links monthly

### Emergency Procedures
1. **Site Down:** Check hosting provider status
2. **Database Issues:** Restore from backup
3. **Security Breach:** Change all passwords, review logs
4. **Performance Issues:** Check server resources

## Next Steps After Deployment

1. **Test Everything:** Complete user journey testing
2. **Set Up Analytics:** Track user behavior
3. **Configure Monitoring:** Error tracking and uptime monitoring
4. **Plan Marketing:** SEO, social media, content marketing
5. **Gather Feedback:** User testing and feedback collection

## Conclusion

Choose the deployment option that best fits your technical comfort level and budget:

- **Beginner:** Vercel (frontend) + Railway (backend)
- **Intermediate:** Netlify + Heroku
- **Advanced:** AWS/DigitalOcean with custom configuration

All options will provide a permanent, publicly accessible URL for your Maya Sensory Bliss application.

For any deployment issues, refer to the specific platform's documentation or contact their support teams.

