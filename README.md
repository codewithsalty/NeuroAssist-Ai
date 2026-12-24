<p align="center"><a href="https://neuroassistai.vercel.app"><img src="assets/readme/hero.svg" width="100%" alt="NeuroAssist AI: brain tumor detection and glioma stage prediction"/></a></p>

<p align="center">
  <a href="https://neuroassistai.vercel.app"><img src="assets/readme/b-demo.svg" width="23%" alt="Web app"/></a>
  <a href="https://neuroassist.streamlit.app"><img src="assets/readme/b-streamlit.svg" width="23%" alt="Streamlit demo"/></a>
  <a href="https://neuroassist-api.onrender.com/docs"><img src="assets/readme/b-api.svg" width="23%" alt="API docs"/></a>
</p>

<p align="center"><a href="https://neuroassistai.vercel.app"><img src="assets/readme/stats.svg" width="100%" alt="4 tumor classes, 4 glioma stages, 9 input features, 3 interfaces"/></a></p>

> [!WARNING]
> This is a research and learning project. It is not a medical device and must not be used to diagnose anyone.

<br/>

<h3><a href="#readme"><img src="assets/readme/s-overview.svg" width="100%" alt="Overview"/></a></h3>

NeuroAssist AI pairs two PyTorch models. A CNN reads an MRI scan and sorts it into glioma, meningioma, pituitary or no tumor. If the result is glioma, a small ANN predicts the stage from gender, age and seven gene mutations. You can use it through a Next.js app, a FastAPI service or a Streamlit demo.

<p align="center">
  <img src="resources/Neuroassist%20(1).png" width="49%" alt="Landing page"/>
  <img src="resources/Neuroassist%20(2).png" width="49%" alt="Tumor detection"/>
</p>


<br/>

<h3><a href="#readme"><img src="assets/readme/s-flow.svg" width="100%" alt="Pipeline"/></a></h3>

<p align="center"><a href="#readme"><img src="assets/readme/flow.svg" width="100%" alt="MRI scan to CNN to tumor type, and mutations to ANN to glioma stage"/></a></p>

<br/>

<h3><a href="#readme"><img src="assets/readme/s-models.svg" width="100%" alt="Models"/></a></h3>

| | Tumor CNN | Glioma ANN |
|---|---|---|
| **Input** | 1 x 224 x 224 grayscale | 9 numeric features |
| **Layers** | 3 conv blocks (32, 64, 128), dense 512 and 256 | Dense 100, 50, 30 |
| **Output** | 4 classes | Stage I to IV |
| **Weights** | [BTD_model.pth](https://drive.google.com/uc?export=download&id=1juQk4AhIi7u7I41uttCUpJYsvtsPyZUy) | [glioma_stages.pth](https://drive.google.com/uc?export=download&id=19MrhHVQbSlVmaV-bP_FIpcY5t9wjKMSX) |

The MRI data comes from the Kaggle Brain Tumor Dataset.

<br/>

<h3><a href="#readme"><img src="assets/readme/s-stack.svg" width="100%" alt="Tech stack"/></a></h3>

<p align="center"><a href="#readme"><img src="assets/readme/stack.svg" width="100%" alt="Python, PyTorch, FastAPI, Streamlit, Next.js 15, React 19, TypeScript, Tailwind"/></a></p>

<br/>

<h3><a href="#readme"><img src="assets/readme/s-start.svg" width="100%" alt="Quick start"/></a></h3>

**Streamlit demo.** It downloads the weights on first run.

```bash
cd model
pip install -r requirements.txt
streamlit run app.py
```

**FastAPI backend.** Download both weight files above into `web/backend/models/` first. Without them the API starts with untrained models and its predictions mean nothing.

```bash
cd web/backend
pip install -r requirements.txt
python start_server.py
```

**Next.js app.** Set `NEXT_PUBLIC_API_URL` in `web/.env.local` to your backend URL.

```bash
cd web
npm install
npm run dev
```

<br/>

<h3><a href="#readme"><img src="assets/readme/s-api.svg" width="100%" alt="API"/></a></h3>

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Health and model status |
| `POST` | `/predict-image` | Classify an MRI image |
| `POST` | `/predict-glioma-stage` | Predict the glioma stage |
| `GET` | `/test` | Debug information |

```bash
curl -X POST https://neuroassist-api.onrender.com/predict-image \
  -F "file=@brain_scan.jpg"
```

```bash
curl -X POST https://neuroassist-api.onrender.com/predict-glioma-stage \
  -H "Content-Type: application/json" \
  -d '{"gender":"m","age":55,"idh1":1,"tp53":1,"atrx":1,"pten":0,"egfr":1,"cic":0,"pik3ca":1}'
```

<br/>

<h3><a href="#readme"><img src="assets/readme/s-gallery.svg" width="100%" alt="Gallery"/></a></h3>

<details>
<summary><b>All screens</b></summary>
<br/>

<p align="center">
  <img src="resources/Neuroassist%20(3).png" width="49%" alt="Glioma staging form"/>
  <img src="resources/Neuroassist%20(4).png" width="49%" alt="Diagnostic results"/>
</p>

<p align="center">
  <img src="resources/Neuroassist%20(5).png" width="49%" alt="Screening questionnaire"/>
  <img src="resources/Neuroassist%20(6).png" width="49%" alt="Complete analysis"/>
</p>

<p align="center">
  <img src="resources/Neuroassist%20(7).png" width="49%" alt="AI assistant"/>
  <img src="resources/Neuroassist%20(8).png" width="49%" alt="Services"/>
</p>

<p align="center">
  <img src="resources/Neuroassist%20(9).png" width="49%" alt="About page"/>
  <img src="resources/Neuroassist%20(10).png" width="49%" alt="Contact page"/>
</p>

<p align="center">
  <img src="resources/Neuroassist%20(11).png" width="49%" alt="Report view"/>
  <img src="resources/Neuroassist%20(12).png" width="49%" alt="Services list"/>
</p>

<p align="center">
  <img src="resources/Neuroassist%20(13).png" width="49%" alt="Team"/>
  <img src="resources/Neuroassist%20(14).png" width="49%" alt="Platform features"/>
</p>

<p align="center">
  <img src="resources/Neuroassist%20(15).png" width="49%" alt="Mobile view"/>
  <img src="resources/Neuroassist%20(16).png" width="49%" alt="Settings"/>
</p>


</details>


<br/>

<p align="center"><a href="https://github.com/codewithsalty"><img src="assets/readme/footer.svg" width="100%" alt="Built by Salman Khan"/></a></p>

<p align="center">
  <a href="https://github.com/codewithsalty">GitHub</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/s4lmankhan">LinkedIn</a> &nbsp;·&nbsp; <a href="https://salman-khan.dev">Portfolio</a> &nbsp;·&nbsp; <a href="mailto:codewithsalty@gmail.com">Email</a>
</p>
