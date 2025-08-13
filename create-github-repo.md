# Create GitHub Repository - Manual Steps

Since I can't create the GitHub repo directly, here's what you need to do:

## Step 1: Create GitHub Repository
1. Go to [github.com](https://github.com) and log in
2. Click the "+" icon in the top right → "New repository"
3. Repository name: `sunspire-outreach-redirects`
4. Description: `Simple redirect service for personalized cold email URLs`
5. Make it **Private**
6. Don't initialize with README (we already have one)
7. Click "Create repository"

## Step 2: Push Your Code
After creating the repo, GitHub will show you commands. Use these:

```bash
git remote add origin https://github.com/YOUR_USERNAME/sunspire-outreach-redirects.git
git branch -M main
git push -u origin main
```

## Step 3: Deploy to Vercel
1. Go to [vercel.com](https://vercel.com)
2. Click "Add New" → "Project"
3. Import Git Repository → choose `sunspire-outreach-redirects`
4. Click "Deploy"
5. After deploy: Project → Settings → Domains → Add `demo.sunspiredemo.com`
6. Copy the CNAME target

## Step 4: Configure Namecheap DNS
1. Go to Namecheap → Domain List → Manage `sunspiredemo.com`
2. Advanced DNS → Add New Record → CNAME Record
3. Host: `demo`
4. Value: (paste Vercel CNAME)
5. TTL: Automatic
6. Save, then verify in Vercel

## Step 5: Test
Once complete, test with:
- `https://demo.sunspiredemo.com/test-company`
- Should redirect to: `https://sunspiredemo.com/?company=test-company&utm_source=cold&utm_medium=email&utm_campaign=demo_v1`
