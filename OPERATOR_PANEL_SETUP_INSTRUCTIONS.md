# Operator Panel Monorepo Setup Instructions

These commands should be run on your Mac terminal where you copied the operator-panel files.

## 1. Clean up duplicate files and initialize Git

```bash
cd ~/vps-culturaluthier/operator-panel-fullstack

# Remove duplicate server.js (the correct one is in src/)
rm backend/server.js

# Create .gitignore
cat > .gitignore << 'EOF'
# Dependencies
node_modules/
package-lock.json

# Environment variables
.env
.env.local
.env.*.local
backend/.env

# Build outputs
dist/
build/
*.tsbuildinfo

# Logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# IDE
.vscode/*
!.vscode/extensions.json
!.vscode/settings.json
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Claude Code
.claude/

# Docker
*.tar.gz
.dockerignore

# Testing
coverage/
.nyc_output/

# Temporary files
tmp/
temp/
*.tmp
EOF

# Initialize Git repository
git init
git add .
git commit -m "Initial commit: Operator panel monorepo setup

- Frontend: React 19.2.0 + TypeScript + Vite + Tailwind CSS
- Backend: Express.js + PostgreSQL + Claude AI integration
- Multi-channel support: WhatsApp, Instagram, Facebook, Email, MercadoLibre"

echo "✓ Git repository initialized"
```

## 2. Install Dependencies

```bash
# Install backend dependencies
cd backend
npm install

# Return to root and install frontend dependencies (if not already done)
cd ../frontend
npm install

cd ..
echo "✓ All dependencies installed"
```

## 3. Verify Project Structure

```bash
# View the final structure
tree -L 2 -I 'node_modules' || find . -maxdepth 2 -not -path '*/node_modules/*' -not -path '*/.git/*'
```

## 4. Set Up Environment Variables

Make sure your `backend/.env` file has all necessary variables:

```bash
# View current .env (without exposing values)
cd backend
echo "Current environment variables configured:"
grep -o '^[^=]*' .env
cd ..
```

## 5. Test the Setup

```bash
# Test backend
cd backend
npm run dev # or whatever your dev script is

# In another terminal, test frontend
cd ~/vps-culturaluthier/operator-panel-fullstack/frontend
npm run dev
```

## Next Steps

After completing these steps:

1. **Create a GitHub repository** (if you want to version control this project)
2. **Configure Claude Code** for this project by running `claude` in the operator-panel-fullstack directory
3. **Set up development environment** with proper database connection
4. **Test the full stack** (frontend + backend + database)

## Troubleshooting

- If npm install fails, try deleting `node_modules` and `package-lock.json` and running `npm install` again
- Make sure PostgreSQL is running if you want to test the backend
- Check that all environment variables in `backend/.env` are properly set
