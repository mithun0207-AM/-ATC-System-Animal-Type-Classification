# 🐄 ATC System — Animal Type Classification

> AI-powered animal conformation analysis for **Rashtriya Gokul Mission**  
> Classify cattle & buffalo traits, generate ATC scores, and sync with Bharat Pashudhan App (BPA).

---

## 📸 Features

- 🔍 **AI Analysis** — Upload an animal image to get instant trait-based scoring
- 📊 **ATC Score** — Composite score (0–100) with grade: Excellent / Very Good / Good / Fair / Poor
- 🧬 **10 Trait Evaluation** — Body length, height, chest width, rump angle, udder attachment & more
- 📡 **BPA Sync** — One-click sync to Bharat Pashudhan App portal
- 📋 **Records Management** — Search, filter, and view all past evaluations
- 📈 **Dashboard** — Grade distribution charts, radar plots, and KPI cards
- 📥 **CSV Export** — Download all records as a spreadsheet

---

## 🗂️ Project Structure

```
atc-system/
├── backend/
│   ├── app.py            # Flask API server
│   ├── records.json      # Local data storage (auto-created)
│   └── requirements.txt  # Python dependencies
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── App.js
    │   ├── pages/
    │   │   ├── Dashboard.js
    │   │   ├── Analyze.js
    │   │   └── Records.js
    └── package.json
```

---

## ⚙️ Prerequisites

| Tool | Version |
|------|---------|
| Python | 3.8+ |
| Node.js | 16+ |
| npm | 8+ |

---

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/mithun0207-AM/-ATC-System-Animal-Type-Classification.git
cd atc-system
```

### 2. Install Python dependencies

```bash
cd backend
pip install -r requirements.txt
```

### 3. Install frontend dependencies

```bash
cd ../frontend
npm install
```

### 4. Run the full app (one command)

**PowerShell:**
```powershell
cd frontend; npm run build; cd ..\backend; Start-Process "http://127.0.0.1:5000"; python app.py
```

**Command Prompt:**
```cmd
cd /d frontend && npm run build && cd ..\backend && start http://127.0.0.1:5000 && python app.py
```

**Linux / Mac:**
```bash
cd frontend && npm run build && cd ../backend && python app.py
```

Then open → **http://127.0.0.1:5000**

---

## 🌐 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/status` | Health check |
| `POST` | `/api/analyze` | Analyze animal image |
| `GET` | `/api/records` | Get all records |
| `GET` | `/api/stats` | Dashboard statistics |
| `POST` | `/api/bpa/sync/<id>` | Sync record to BPA |
| `GET` | `/api/export/csv` | Export records as CSV |

### Example: Analyze Request

```json
POST /api/analyze
{
  "image": "<base64 encoded image>",
  "animal_type": "cattle",
  "animal_id": "GJ-MK-00124",
  "farmer_id": "FARMER-001",
  "location": "Anand, Gujarat"
}
```

### Example: Analyze Response

```json
{
  "record_id": "uuid-here",
  "result": {
    "animal_type": "cattle",
    "composite_score": 78,
    "grade": "Very Good",
    "confidence": "High",
    "recommendation": "Good quality cattle. Suitable for selective breeding.",
    "trait_scores": {
      "body_length": 80,
      "height_withers": 75,
      "chest_width": 72,
      ...
    }
  }
}
```

---

## 🧬 Trait Scoring System

| Trait | Description |
|-------|-------------|
| Body Length | Overall body length from shoulder to pin bone |
| Height at Withers | Vertical height at the highest point of the shoulder |
| Chest Width | Width of the chest between the forelegs |
| Rump Angle | Angle of the rump from hooks to pins |
| Rump Width | Width of the rump at the pin bones |
| Body Condition | Flesh and fat covering (BCS 1–5 scale) |
| Udder Attachment | Strength of fore and rear udder attachment |
| Teat Placement | Placement and spacing of teats |
| Legs & Feet | Structure and soundness of legs and hooves |
| Angularity | Openness of ribs and general dairy character |

### Grading Scale

| Score | Grade |
|-------|-------|
| 85–100 | ⭐ Excellent |
| 75–84 | ✅ Very Good |
| 60–74 | 👍 Good |
| 45–59 | ⚠️ Fair |
| 0–44 | ❌ Poor |

---

## 📦 Dependencies

### Backend (`requirements.txt`)
```
flask
flask-cors
```

### Frontend
- React 18
- Axios
- Recharts (radar & bar charts)

---

## 🔧 Development Mode

To run frontend and backend separately during development:

**Terminal 1 — Backend:**
```bash
cd backend
python app.py
```

**Terminal 2 — Frontend (with hot reload):**
```bash
cd frontend
npm start
```

> Note: In dev mode, add a proxy to `frontend/package.json`:
> ```json
> "proxy": "http://localhost:5000"
> ```

---

## 📊 Data Storage

Records are saved locally to `backend/records.json`. Each record contains:

- Animal ID, type, farmer ID, location
- Composite ATC score and grade
- Individual trait scores (10 traits)
- BPA sync status and reference ID
- Timestamp



---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgements

- **Rashtriya Gokul Mission** — Government of India
- **Bharat Pashudhan App (BPA)** — NIC / DAHD
- Built with ❤️ for Indian livestock improvement
