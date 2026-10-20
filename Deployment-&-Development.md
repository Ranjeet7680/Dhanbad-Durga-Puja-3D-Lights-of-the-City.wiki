# 🚀 Deployment & Development Guide
### Dhanbad Durga Puja 3D: Lights of the City

This guide details how the project is configured for global production deployment on **Vercel** and local development with **Vite** and **Node.js**.

---

## 🌐 Production Deployment on Vercel

The simulator is pre-configured for automated and manual zero-downtime production deployments to Vercel:

* **Production URL:** [https://busy-franklin-delta.vercel.app](https://busy-franklin-delta.vercel.app)
* **Vercel Project:** `ranjeet7680s-projects/busy-franklin`
* **Vercel Alias:** `busy-franklin-delta.vercel.app`

### `vercel.json` Production Configuration

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "framework": "vite",
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "cleanUrls": true,
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "X-XSS-Protection", "value": "1; mode=block" }
      ]
    },
    {
      "source": "/assets/(.*)",
      "headers": [
        { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
      ]
    }
  ]
}
```

### Deploying via Vercel CLI:

```bash
# 1. Login to Vercel (if not already authenticated)
npx vercel login

# 2. Deploy directly to production
npx vercel deploy --prod --yes
```

---

## 💻 Local Development Setup

### Prerequisites
* **Node.js:** v18.0.0 or higher
* **npm:** v9.0.0 or higher

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/Ranjeet7680/Dhanbad-Durga-Puja-3D-Lights-of-the-City.git

# 2. Navigate to project root
cd Dhanbad-Durga-Puja-3D-Lights-of-the-City

# 3. Install dependencies (Three.js and Vite)
npm install

# 4. Start local development server
npm run dev
```

Open your browser to **`http://localhost:3000/`** to enter the 3D festival world.

---

## 📦 Building for Production

To compile and bundle the application into an optimized static distribution:

```bash
# Build optimized client bundles into /dist
npm run build

# Preview production build locally
npm run preview
```

The production build generates optimized chunks with minified CSS and JavaScript ready for CDN distribution.
