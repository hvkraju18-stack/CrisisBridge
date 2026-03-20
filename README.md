# CrisisBridge 🛡️

A Gemini-powered universal bridge that converts unstructured, messy real-world inputs into structured, life-saving actions.

## 🚀 Problem Statement
In crises (natural disasters, medical emergencies, accidents), information is often chaotic, unstructured, and multimodal (frantic texts, photos of damage, messy medical records). Emergency systems require structured data to act effectively. **CrisisBridge** fills this gap by using Gemini AI to instantly parse chaos into actionable intelligence.

## ✨ Key Features
- **Multimodal Intelligence:** Processes both raw text and images (e.g., photos of disaster zones).
- **Structured Output:** Converts messy input into JSON-ready reports (Category, Urgency, Location, Resources).
- **Urgency Prioritization:** Automatically flags CRITICAL vs LOW priority situations.
- **Resource Mapping:** Suggests specific resources needed (Ambulance, Fire Truck, Heavy Machinery).

## 🛠️ Tech Stack
- **Frontend:** React 19, Tailwind CSS 4, Lucide React, Motion.
- **Backend:** Node.js, Express.
- **AI:** Google Gemini 2.0 Flash (via `@google/genai`).
- **Deployment:** Google Cloud Run.

## ⚙️ Setup Instructions
1. **Clone the project.**
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Configure Environment Variables:**
   - Add `GEMINI_API_KEY` to your secrets.
4. **Run Development Server:**
   ```bash
   npm run dev
   ```

## 🧪 Test Cases
- **Normal:** "Car crash on highway 101, two people injured." -> Expects HIGH urgency, Medical/Emergency category.
- **Image:** Upload a photo of a flooded street. -> Expects Flood category, Search & Rescue resources.
- **Edge Case:** "I'm lost in the woods, my phone is at 5%." -> Expects CRITICAL urgency, Search & Rescue category.

## ☁️ Deployment (Google Cloud)
1. **Build the app:**
   ```bash
   npm run build
   ```
2. **Deploy to Cloud Run:**
   ```bash
   gcloud run deploy crisis-bridge --source .
   ```
