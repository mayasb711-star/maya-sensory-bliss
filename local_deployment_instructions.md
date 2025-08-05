# Maya Sensory Bliss - Local Deployment Instructions

## Prerequisites

Before running the application locally, ensure you have the following installed:

1. **Node.js** (version 18 or higher)
   - Download from: https://nodejs.org/
   - Verify installation: `node --version`

2. **Python** (version 3.8 or higher)
   - Download from: https://python.org/
   - Verify installation: `python --version` or `python3 --version`

3. **Git** (for cloning the repository)
   - Download from: https://git-scm.com/
   - Verify installation: `git --version`

## Project Structure

```
maya-sensory-bliss/
├── frontend/                 # React frontend application
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── assets/         # Static assets
│   │   └── App.jsx         # Main application component
│   ├── package.json        # Frontend dependencies
│   └── vite.config.js      # Vite configuration
└── backend/                 # Flask backend application
    ├── src/
    │   ├── models/         # Database models
    │   ├── routes/         # API routes
    │   ├── services/       # Business logic
    │   └── main.py         # Flask application entry point
    ├── requirements.txt    # Python dependencies
    └── venv/              # Python virtual environment
```

## Step 1: Download Project Files

You'll need to download the complete project files from the sandbox environment. The project consists of two main directories:

1. **Frontend**: `maya-sensory-bliss-frontend/`
2. **Backend**: `sensory_profile_backend/`

## Step 2: Setup Backend (Flask)

### 2.1 Navigate to Backend Directory
```bash
cd sensory_profile_backend
```

### 2.2 Create Python Virtual Environment
```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 2.3 Install Python Dependencies
```bash
pip install -r requirements.txt
```

If `requirements.txt` doesn't exist, install manually:
```bash
pip install flask flask-cors flask-sqlalchemy
```

### 2.4 Start Backend Server
```bash
python src/main.py
```

The backend will start on `http://localhost:5000`

## Step 3: Setup Frontend (React)

### 3.1 Open New Terminal and Navigate to Frontend Directory
```bash
cd maya-sensory-bliss-frontend
```

### 3.2 Install Node.js Dependencies
```bash
# Using npm
npm install

# Or using pnpm (if available)
pnpm install

# Or using yarn (if available)
yarn install
```

### 3.3 Start Frontend Development Server
```bash
# Using npm
npm run dev

# Or using pnpm
pnpm run dev

# Or using yarn
yarn dev
```

The frontend will start on `http://localhost:5173`

## Step 4: Access the Application

1. Open your web browser
2. Navigate to `http://localhost:5173`
3. You should see the Maya Sensory Bliss application

## Troubleshooting

### Common Issues and Solutions

#### 1. Port Already in Use
If you get a "port already in use" error:

**For Frontend (port 5173):**
```bash
# Kill process using port 5173
# On Windows
netstat -ano | findstr :5173
taskkill /PID <PID_NUMBER> /F

# On macOS/Linux
lsof -ti:5173 | xargs kill -9
```

**For Backend (port 5000):**
```bash
# Kill process using port 5000
# On Windows
netstat -ano | findstr :5000
taskkill /PID <PID_NUMBER> /F

# On macOS/Linux
lsof -ti:5000 | xargs kill -9
```

#### 2. Python Virtual Environment Issues
If you have trouble with the virtual environment:
```bash
# Deactivate current environment
deactivate

# Remove existing venv directory
rm -rf venv  # On macOS/Linux
rmdir /s venv  # On Windows

# Create new virtual environment
python -m venv venv
```

#### 3. Node.js Dependencies Issues
If npm install fails:
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall dependencies
npm install
```

#### 4. CORS Issues
If you encounter CORS errors, ensure the backend is running and the Flask app has CORS enabled. The backend should include:
```python
from flask_cors import CORS
CORS(app)
```

## Configuration

### Environment Variables
Create a `.env` file in the backend directory for configuration:
```
FLASK_ENV=development
FLASK_DEBUG=True
DATABASE_URL=sqlite:///app.db
SECRET_KEY=your-secret-key-here
```

### Database Setup
The application uses SQLite by default. To initialize the database:
```bash
# In the backend directory with virtual environment activated
python -c "from src.main import app, db; app.app_context().push(); db.create_all()"
```

## Production Deployment

### Frontend Deployment Options

#### 1. Vercel (Recommended)
1. Install Vercel CLI: `npm install -g vercel`
2. In frontend directory: `vercel`
3. Follow the prompts

#### 2. Netlify
1. Build the project: `npm run build`
2. Upload the `dist/` folder to Netlify
3. Configure build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`

#### 3. AWS S3 + CloudFront
1. Build the project: `npm run build`
2. Upload `dist/` contents to S3 bucket
3. Configure CloudFront distribution

### Backend Deployment Options

#### 1. Heroku
1. Install Heroku CLI
2. Create `Procfile`: `web: python src/main.py`
3. Deploy: `git push heroku main`

#### 2. DigitalOcean App Platform
1. Connect GitHub repository
2. Configure build settings
3. Deploy automatically

#### 3. AWS ECS/Fargate
1. Create Dockerfile
2. Build and push to ECR
3. Deploy using ECS service

## Security Considerations

### For Production Deployment:
1. **Environment Variables**: Store sensitive data in environment variables
2. **HTTPS**: Always use HTTPS in production
3. **Database**: Use PostgreSQL or MySQL instead of SQLite
4. **Authentication**: Implement proper user authentication
5. **CORS**: Restrict CORS to specific domains
6. **Rate Limiting**: Implement API rate limiting
7. **Input Validation**: Validate all user inputs
8. **Error Handling**: Don't expose sensitive error information

## Monitoring and Analytics

### Recommended Tools:
1. **Error Tracking**: Sentry
2. **Analytics**: Google Analytics
3. **Performance**: New Relic or DataDog
4. **Uptime Monitoring**: Pingdom or UptimeRobot

## Support

If you encounter any issues during deployment:

1. Check the console for error messages
2. Verify all dependencies are installed correctly
3. Ensure both frontend and backend servers are running
4. Check network connectivity between frontend and backend
5. Review the browser's developer tools for additional error information

## Next Steps

Once the application is running locally:

1. **Test All Features**: Go through the complete user journey
2. **Customize Branding**: Update colors, logos, and messaging
3. **Add Real Data**: Replace mock data with real assessment questions
4. **Configure Affiliate Links**: Set up actual affiliate partnerships
5. **Implement Analytics**: Add tracking for user behavior
6. **Set Up Monitoring**: Implement error tracking and performance monitoring
7. **Plan Production Deployment**: Choose hosting providers and deploy

## Additional Resources

- **React Documentation**: https://react.dev/
- **Flask Documentation**: https://flask.palletsprojects.com/
- **Vite Documentation**: https://vitejs.dev/
- **Tailwind CSS**: https://tailwindcss.com/
- **shadcn/ui Components**: https://ui.shadcn.com/

For any technical questions or support, refer to the comprehensive documentation provided with the project files.

