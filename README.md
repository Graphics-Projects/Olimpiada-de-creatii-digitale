# 🌿 HidroApp

**HidroApp** is an intelligent dashboard designed for precision hydroponic farming. By merging IoT sensor data with AI-driven insights, it allows growers to monitor reservoir health, track plant growth, and receive proactive maintenance suggestions.



## 🚀 Features

* **Live Sensor Monitoring:** Real-time tracking of pH levels, Water Temperature, and EC (Electrical Conductivity).
* **HidroAI Insights:** An integrated AI system that interprets data trends to predict nutrient lockout and system imbalances.
* **HidroWiki:** A built-in educational resource with structured text-image articles on hydroponic methods like DWC and NFT.
* **Responsive Dashboard:** A mobile-friendly interface built with CSS Modules and a modern dark-mode aesthetic.
* **Supabase Integration:** Secure, real-time data storage and user authentication.

## 🛠️ Tech Stack

* **Frontend:** [React.js](https://reactjs.org/) (Vite)
* **Database & Backend:** [Supabase](https://supabase.com/)
* **Styling:** Custom CSS Modules (Glassmorphism UI)
* **Deployment:** Vercel / Netlify

## 📂 Project Structure

```text
src/
├── assets/           # Images and static icons
├── components/       # NavBar, HidroAIIntro, and Article components
├── styles/           # Global CSS and Navbar_module.css
├── App.jsx           # Main Dashboard logic
└── main.jsx          # Application entry point

```

## ⚙️ Installation & Setup

1. **Clone the Project**
```bash
git clone [https://github.com/your-username/hidroapp.git](https://github.com/your-username/hidroapp.git)
cd hidroapp

```


2. **Install Dependencies**
```bash
npm install

```


3. **Environment Configuration**
Create a `.env` file in the root and add your Supabase credentials:
```env
VITE_SUPABASE_URL=your_project_url
VITE_SUPABASE_ANON_KEY=your_public_anon_key

```


4. **Launch the App**
```bash
npm run dev

```



## 🧠 The HidroAI Vision

HidroApp aims to democratize precision farming. By using **h2-structured educational content** and **real-time data analysis**, we empower home growers to achieve professional-grade yields with minimal resource waste.

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

```

---


```
