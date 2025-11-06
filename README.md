

# **ShabdhX - Translation App**

## **Project Info**

A modern web-based translation application built with **React**, **TypeScript**, and **Vite**, featuring an intuitive UI and seamless language translation support.

---

## **How to Edit and Run the Code**

### **1. Clone the Repository**

```sh
# Clone the repository using the project’s Git URL
git clone <YOUR_GIT_URL>

# Navigate to the project directory
cd <YOUR_PROJECT_NAME>
```

### **2. Install Dependencies**

```sh
npm install
```

### **3. Run the Development Server**

```sh
npm run dev
```

This starts a local development server with **hot-reloading** for instant updates.

---

## **Environment Setup**

Create the following environment files (do not commit these to Git):

### **supabase/.env**

```
GOOGLE_API_KEY=your_gemini_key
GEMINI_API_KEY=your_gemini_key
```

### **.env.local (for Vite)**

```
VITE_SUPABASE_URL=http://127.0.0.1:54321
VITE_SUPABASE_PUBLISHABLE_KEY=anon_or_dev_key
```

---

## **Technologies Used**

* ⚡ **Vite** — Frontend build tool
* ⚛️ **React** — UI framework
* 🟦 **TypeScript** — Type-safe development
* 🎨 **Tailwind CSS** — Utility-first CSS framework
* 🧩 **shadcn/ui** — Prebuilt accessible UI components

---

## **Deployment**

You can deploy this project using any modern frontend hosting platform such as:

* **Vercel**
* **Netlify**
* **GitHub Pages**
* **Render**

### **Deployment Example (Vercel)**

1. Push your code to GitHub.
2. Go to [vercel.com](https://vercel.com) and import your repository.
3. Set the required environment variables in the project settings.
4. Click **Deploy**.

Your app will be live within seconds. 🚀
