<h2>👋 Hi, I'm Andrea Maggiore</h2>

<p>
<b>Cloud Engineer</b> @ Atlas Reply • Rome 🇮🇹<br/>
M.Sc. in Computer Science @ Sapienza University of Rome<br/>
I build and run cloud infrastructure on <b>AWS</b> and <b>Kubernetes</b>, with a background in <b>Deep Learning</b> and <b>Generative Models for audio & music</b>.
</p>

---

### ☁️ What I do
- **Cloud infrastructure** on AWS: EKS / Kubernetes clusters, microservice deployments, TLS certificate management
- **Infrastructure as Code** with Terraform, CI/CD and automation pipelines
- **Machine Learning** in PyTorch: sequence modeling, audio representation learning, generative models

---

### 🎸 Featured: Conditional Music Generation
**M.Sc. thesis** — *Conditional Music Generation from Guitar Performances using Deep Neural Networks*  
Takes raw guitar audio and generates a coherent **multi-instrument MIDI accompaniment** (drums, bass, harmony) conditioned on what you play.

- **Perception:** `ResMelNet`, a residual CNN with Squeeze-and-Excitation blocks for genre classification (**94.2%** val. accuracy, 8 genres) + DSP for BPM and chord extraction
- **Generation:** causal autoregressive **Transformer** (25.4M params, 8 layers × 8 heads) over MIDI, conditioned via prepended control tokens
- **Sub-token MIDI encoding** (Role / Start / End / Pitch / Velocity): vocabulary reduced from **419,255 → 467 tokens (~900×)**
- Trained on a curated MIDI set + the **Lakh MIDI Dataset** (~111k files): test perplexity **1.62**

🔗 [Conditional-Music-Generation](https://github.com/andrmagg2001/Conditional-Music-Generation)

---

### ⚽ Featured: FindFields
Sports field booking platform for **iOS, Android and web**, co-founded under **MaPaSoftware**. Live on the App Store with partner sports centers onboarded.

- **Frontend:** Swift / SwiftUI, Sign in with Apple
- **Backend:** Python / Flask + PostgreSQL on **Azure**
- Full release cycle: TestFlight beta, App Store review, Google Play closed testing

---

### 🛰️ Experience
- **Atlas Reply** — Cloud Engineer: AWS, EKS / Kubernetes, Terraform, infrastructure for enterprise clients
- **Aerospace software** (Galileo satellite navigation context) — embedded software, validation and testing in multidisciplinary teams; built internal automation tooling that significantly cut manual validation effort
- **Embedded systems** — C/C++ firmware project

---

### 🧰 Tech stack
**Cloud & DevOps:** AWS • Kubernetes (EKS) • Terraform • Docker • Azure • Linux  
**ML:** Python • PyTorch • librosa • NumPy  
**Dev:** Swift / SwiftUI • Flask • PostgreSQL • C/C++ • Git

---

<p align="center">
📫 Let's connect on <a href="https://www.linkedin.com/">LinkedIn</a>
</p>
