# Railway Deployment Guide

## Environment Variables to Add in Railway

When deploying to Railway, add these environment variables in the Railway dashboard:

```
MONGODB_URL=mongodb+srv://noursalon_user:YOUR_PASSWORD@cluster0.vhmlghp.mongodb.net/?appName=Cluster0
DB_NAME=noursalon
SECRET_KEY=your-secure-secret-key-min-32-chars
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=10080
APP_NAME=NourSalon API
DEBUG=False
ALLOWED_ORIGINS=http://localhost:3000,https://noursalon-app.vercel.app
```

## Deployment Steps

1. Connect your GitHub repo to Railway
2. Select `abdellatif6abouhafs-elidrissi/noursalon-backend`
3. Railway auto-detects Python from `requirements.txt`
4. Add environment variables as listed above
5. Deploy!

## After Deployment

Once Railway deploys, you'll get a public URL like:
- `https://noursalon-backend-production.up.railway.app`

Use this URL in your frontend `.env.local`:
```
NEXT_PUBLIC_API_URL=https://noursalon-backend-production.up.railway.app
```

## Health Check

After deployment, verify with:
```
curl https://noursalon-backend-production.up.railway.app/health
```

Should return: `{"status": "ok"}`
