# Sri Laxmi Narsimha General Store (శ్రీ లక్ష్మీ నరసింహ జనరల్ స్టోర్)

Pure **JavaScript (`.js` / `.jsx`)** version of the mobile-first, bilingual (**Telugu + English**) Next.js & Tailwind CSS website for **Sri Laxmi Narsimha General Store**, Gundala, Telangana.

*(Note: This version uses `.js` and `.jsx` files instead of `.ts` so Windows/Android file managers never show them with a video file icon!)*

## Local Setup
```bash
npm install
cp .env.example .env.local
npm run dev
```
Open `http://localhost:3000` (Admin: `http://localhost:3000/admin`, default PIN: `1234`).

## Push to GitHub & Deploy on Vercel
1. Create a GitHub repository and push this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Sri Laxmi Narsimha General Store"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. Import the repo in [vercel.com](https://vercel.com).
3. Add Environment Variables:
   - `NEXT_PUBLIC_ADMIN_PIN` = your secret PIN
   - `NEXT_PUBLIC_SITE_URL` = your custom domain
4. Click **Deploy**, then connect your custom domain under **Settings → Domains**.
