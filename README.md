<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0ea5e9,100:38bdf8&height=190&section=header&text=InfraPulse%20Agent&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=Lightweight%20Python%20Infrastructure%20Telemetry%20Collector&descAlignY=63&descSize=17" width="100%" />

<br/>

<p>
  <img src="https://img.shields.io/badge/RUNTIME-PYTHON_3-0ea5e9?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/ROLE-TELEMETRY_DAEMON-10b981?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/ENTRYPOINT-agent.py-38bdf8?style=for-the-badge&labelColor=0d1117" />
</p>

<br/>

<img src="https://skillicons.dev/icons?i=py,linux,docker&theme=dark" />

</div>

<br/>

---

## 🔗 Ecosystem Navigation

| Service | Repository | Role |
| :--- | :--- | :--- |
| **🏠 Main Hub** | [`shamodhas/infrapulse`](https://github.com/shamodhas/infrapulse) | Architecture overview &amp; ecosystem documentation |
| **⚙️ Backend API** | [`shamodhas/infrapulse-backend`](https://github.com/shamodhas/infrapulse-backend) | TypeScript telemetry ingestion &amp; state engine |
| **📊 Frontend UI** | [`shamodhas/infrapulse-frontend`](https://github.com/shamodhas/infrapulse-frontend) | React + TypeScript real-time dashboard |

---

## 📁 Repository Layout

```text
infrapulse-agent/
├── agent.py          # Core telemetry collection & upstream shipping loop
├── requirements.txt  # Python runtime dependencies
└── .gitignore        # Environment & cache exclusions
```

---

## 🚀 Local Execution

```bash
# 1. Create & activate virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # Linux / macOS

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start streaming telemetry
python agent.py
```

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0ea5e9,100:38bdf8&height=80&section=footer" width="100%" />
  <sub>Built by <a href="https://shamodha.com"><b>Shamodha Sahan</b></a></sub>
</div>