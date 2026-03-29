# Nurul Izzati — Portfolio

A personal portfolio website built with **Next.js 14**, **Tailwind CSS**, and deployed on **Vercel**.

---

## 🚀 How to Deploy on Vercel (Step-by-Step)

### Step 1: Set Up Your Computer
Make sure you have these installed:
- [Node.js](https://nodejs.org/) (version 18 or above)
- [Git](https://git-scm.com/)
- A [GitHub](https://github.com) account
- A [Vercel](https://vercel.com) account (free — sign up with GitHub)

---

### Step 2: Get the Project Running Locally

1. **Unzip** this folder somewhere on your computer (e.g. Desktop)

2. **Open Terminal** (Mac/Linux) or **Command Prompt** (Windows) inside the folder:
   ```
   cd nurul-portfolio
   ```

3. **Install dependencies:**
   ```
   npm install
   ```

4. **Run locally to preview:**
   ```
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser — you should see your portfolio!

---

### Step 3: Push to GitHub

1. Go to [github.com](https://github.com) → click **New Repository**
2. Name it `nurul-portfolio` → click **Create Repository**
3. Back in your terminal, run:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/nurul-portfolio.git
   git push -u origin main
   ```
   *(Replace YOUR_USERNAME with your GitHub username)*

---

### Step 4: Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) → **Sign in with GitHub**
2. Click **"Add New Project"**
3. Find and select your `nurul-portfolio` repository
4. Leave all settings as default → click **Deploy**
5. ✅ Done! Vercel gives you a live URL like: `nurul-portfolio.vercel.app`

---

### Step 5: Add Your Resume PDF (Optional)
Place your resume PDF file in the `/public` folder and name it `resume.pdf`.  
The "Download Resume" button in the navbar will then work automatically.

---

### Step 6: Customize Your LinkedIn URL
In `components/Contact.tsx`, update line:
```
href="https://www.linkedin.com/in/nurulizzati"
```
Replace with your actual LinkedIn profile URL.

---

## 📁 Project Structure

```
nurul-portfolio/
├── app/
│   ├── globals.css       ← Colors, fonts, animations
│   ├── layout.tsx        ← HTML head/metadata
│   └── page.tsx          ← Main page (assembles sections)
├── components/
│   ├── Navbar.tsx        ← Top navigation bar
│   ├── Hero.tsx          ← Landing/intro section
│   ├── About.tsx         ← About me section
│   ├── Skills.tsx        ← Skills grid
│   ├── Projects.tsx      ← Project cards
│   ├── Experience.tsx    ← Work & education timeline
│   ├── Contact.tsx       ← Contact section
│   └── Footer.tsx        ← Footer
├── public/
│   └── resume.pdf        ← Put your resume here!
├── package.json
├── tailwind.config.ts
└── next.config.js
```

---

## 🎨 Customization Tips

| What to change | Where |
|---|---|
| Your name / summary | `components/Hero.tsx` |
| About me text | `components/About.tsx` |
| Skills list | `components/Skills.tsx` |
| Projects | `components/Projects.tsx` |
| Work experience | `components/Experience.tsx` |
| Email / phone / LinkedIn | `components/Contact.tsx` |
| Colors | `app/globals.css` (CSS variables at top) |
| Page title / SEO | `app/layout.tsx` |

---

## 🛠 Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS
- **Fonts:** Playfair Display + DM Sans + DM Mono (Google Fonts)
- **Deployment:** Vercel
