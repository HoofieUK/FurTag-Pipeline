# FurTag Pipeline — Automated Furry Art Management System

## Technical Project Plan v1.0

**Date:** February 18, 2026
**Status:** Planning / Pre-Sprint
**Budget Tier:** Low (target <$50/month operational, <$100 initial setup)

---

## 1. Executive Summary

FurTag is an open-source pipeline that allows furry artists and collectors to automate the tedious process of managing artwork uploads across multiple platforms. Given an image, the system will:

1. Analyse the artwork using an uncensored vision model (JoyCaption)
2. Generate structured tags using a specialised tagger (WD-Tagger)
3. Determine NSFW classification and severity level
4. Generate platform-appropriate descriptions, tags, and content flags
5. Route uploads to the correct platforms with appropriate content ratings
6. Skip or queue artwork for platforms that don't permit NSFW content

The pipeline is designed to be self-hosted or cloud-deployed on a shoestring budget, using open-source models that handle explicit furry/anime content without refusal.

---

## 2. Why This Approach (Lessons from Commercial AI Tool Limitations)

During research, we identified critical blockers with mainstream AI coding and inference tools:

| Tool | Blocker for This Use Case |
|------|--------------------------|
| **Claude / Claude Code** | Refuses to process or describe explicit imagery. 71% censorship refusal rate. Will not generate NSFW tags or descriptions. Image dimension limits (2000px+ causes session corruption). |
| **OpenAI / Codex** | Adult mode delayed to Q1 2026 and still unreliable. Model refuses in practice even when policy allows. Codex cloud sandbox adds friction for image processing. |
| **Google Gemini** | Strictest of all — blocks even mildly NSFW content. Risk of account ban. |
| **Cloudflare Workers AI** | Curated model catalog only — no JoyCaption or WD-Tagger. Cannot deploy custom models yet (pending Replicate acquisition integration). |

**Our solution:** Use purpose-built open-source models (JoyCaption, WD-Tagger) deployed on cheap cloud GPU infrastructure (RunPod), orchestrated by a lightweight Python pipeline that can run locally or on a minimal VPS.

---

## 3. Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     User / CLI / Web UI                  │
│              (drops images into /inbox folder)            │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│                  Orchestrator (Python)                    │
│          Watches inbox, manages pipeline state            │
│          Runs locally or on cheap VPS                     │
└──────┬──────────┬──────────┬───────────────┬────────────┘
       │          │          │               │
       ▼          ▼          ▼               ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐
│JoyCaption│ │WD-Tagger │ │  NSFW    │ │  Platform Router  │
│  (vLLM)  │ │ (ONNX)   │ │Classifier│ │                  │
│          │ │          │ │(derived) │ │ FA / Bsky / etc   │
│ RunPod   │ │ Local or │ │          │ │                  │
│ Serverl. │ │ RunPod   │ │          │ │                  │
└──────────┘ └──────────┘ └──────────┘ └──────────────────┘
       │          │          │               │
       ▼          ▼          ▼               ▼
┌─────────────────────────────────────────────────────────┐
│              Metadata Store (SQLite / JSON)               │
│     artwork_id, caption, tags[], nsfw_level,              │
│     platforms_uploaded[], upload_status                    │
└─────────────────────────────────────────────────────────┘
```

---

## 4. Component Breakdown

### 4.1 Image Analysis — JoyCaption (Vision Model)

**What:** Open-source Visual Language Model built specifically for the furry/anime community. Uncensored by design with equal SFW/NSFW coverage.

**Model:** `fancyfeast/llama-joycaption-beta-one-hf-llava`

**Deployment options (cheapest first):**

| Option | Cost | Latency | Best For |
|--------|------|---------|----------|
| HuggingFace Spaces demo | Free | High (queue) | Testing only |
| RunPod Serverless (vLLM container) | ~$0.002/image | Medium | Production batch |
| RunPod GPU Pod (on-demand A40) | ~$0.79/hr | Low | Large batches |
| Local (if you have 8GB+ VRAM) | Electricity | Lowest | Power users |

**Recommended:** RunPod Serverless with a vLLM container. Zero cost when idle, spins up on demand.

**Output:** Rich natural-language description of the artwork including subject, style, medium, characters, mood, and explicit content details where applicable.

**Caption modes we'll use:**
- `descriptive` — full description for platform posts
- `straightforward` — concise version for alt-text
- Custom prompt — "List the species, characters, and explicit content present"

### 4.2 Structured Tagging — WD-Tagger

**What:** Image classification model trained on Danbooru/e621 tag taxonomy. Outputs structured tags with confidence scores. Understands furry species, art styles, explicit content categories, and fandom-specific tags.

**Model:** `SmilingWolf/wd-swinv2-tagger-v3` (or latest)

**Deployment:** Runs on CPU via ONNX Runtime — no GPU required. Can run on the orchestrator VPS itself, or even locally on any modern laptop.

**Output example:**
```json
{
  "general": ["canine", "wolf", "male", "solo", "standing", "forest"],
  "species": ["wolf"],
  "character": [],
  "rating": "explicit",
  "meta": ["digital_media_(artwork)", "hi_res"],
  "confidence": {
    "explicit": 0.94,
    "questionable": 0.04,
    "safe": 0.02
  }
}
```

### 4.3 NSFW Classification & Rating

**Approach:** We derive the NSFW rating from WD-Tagger's output rather than running a separate classifier. WD-Tagger already outputs `safe`, `questionable`, and `explicit` confidence scores, plus granular tags for specific content types.

**Rating mapping:**

| WD-Tagger Rating | FA Rating | Bsky Label | Upload Policy |
|-------------------|-----------|------------|---------------|
| `safe` (>0.7) | General | none | All platforms |
| `questionable` (>0.5) | Mature | `sexual` | Platforms with mature toggle |
| `explicit` (>0.7) | Adult | `sexual`, `nudity` | NSFW-permitted platforms only |
| `explicit` + violence tags | Adult | `sexual`, `nudity`, `graphic-media` | Restricted platforms only |

### 4.4 Platform Router

The router takes the metadata and decides per-platform:

**FurAffinity:**
- Set content rating (General / Mature / Adult)
- Map WD-Tagger species/general tags → FA tag format
- Use JoyCaption descriptive output as submission description
- Add relevant hashtags from tag pool

**Bluesky (AT Protocol):**
- Apply self-labels: `sexual`, `nudity`, `graphic-media` as appropriate
- Use JoyCaption straightforward caption as alt-text (accessibility)
- Build post text with hashtags: `#furry #furryart` + conditional `#nsfw #yiff` for explicit
- Attach image with labels via AT Protocol `com.atproto.repo.createRecord`

**Platforms that prohibit NSFW:**
- If `explicit` or `questionable` rating detected → skip upload, log to queue
- Queue allows manual review for borderline cases
- Examples: Twitter/X (conditional), DeviantArt (conditional), Instagram (skip explicit)

**Platform support matrix:**

| Platform | NSFW Allowed | API Available | Sprint 1 | Future |
|----------|-------------|---------------|----------|--------|
| FurAffinity | Yes (rated) | Unofficial (scraping) | ✅ | Improve |
| Bluesky | Yes (labelled) | Official AT Protocol | ✅ | ✅ |
| Weasyl | Yes (rated) | Official API | ❌ | Sprint 2 |
| e621 | Yes | Official API | ❌ | Sprint 2 |
| DeviantArt | Partial | OAuth API | ❌ | Sprint 3 |
| Twitter/X | Partial | API (paid) | ❌ | Sprint 3 |
| Instagram | No explicit | API (limited) | ❌ | Evaluate |

### 4.5 Metadata Store

**SQLite** for simplicity. Single file, no server, portable.

```sql
CREATE TABLE artworks (
    id TEXT PRIMARY KEY,            -- SHA256 of image file
    filename TEXT NOT NULL,
    file_path TEXT NOT NULL,
    caption_descriptive TEXT,
    caption_short TEXT,
    tags_json TEXT,                  -- JSON array from WD-Tagger
    nsfw_rating TEXT,               -- safe / questionable / explicit
    nsfw_confidence REAL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    processed_at DATETIME
);

CREATE TABLE uploads (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    artwork_id TEXT REFERENCES artworks(id),
    platform TEXT NOT NULL,         -- furaffinity / bluesky / weasyl
    status TEXT DEFAULT 'pending',  -- pending / uploaded / skipped / failed
    platform_post_id TEXT,
    rating_applied TEXT,
    tags_applied TEXT,              -- JSON array of platform-specific tags
    uploaded_at DATETIME,
    error_message TEXT
);
```

---

## 5. Infrastructure as Code (Terraform)

### 5.1 RunPod Serverless Endpoint

```hcl
# providers.tf
terraform {
  required_providers {
    runpod = {
      source  = "runpod/runpod"
      version = "~> 1.0"
    }
  }
}

provider "runpod" {
  api_key = var.runpod_api_key
}

# variables.tf
variable "runpod_api_key" {
  type      = string
  sensitive = true
}

# joycaption_endpoint.tf
resource "runpod_serverless_endpoint" "joycaption" {
  name = "furtag-joycaption"

  docker_image = "vllm/vllm-openai:latest"

  gpu_type = "AMPERE_24" # A5000/A40 — cheapest with enough VRAM

  workers_min = 0  # Scale to zero when idle (KEY for low budget)
  workers_max = 1  # Cap at 1 to control costs

  idle_timeout = 300 # Seconds before scaling down

  env = {
    MODEL_NAME   = "fancyfeast/llama-joycaption-beta-one-hf-llava"
    MAX_MODEL_LEN = "4096"
    ENABLE_PREFIX_CACHING = "true"
  }

  # Template settings
  container_disk_size = 20 # GB — model is ~14GB
  volume_size         = 0
}

output "joycaption_endpoint_id" {
  value = runpod_serverless_endpoint.joycaption.id
}
```

> **Note:** RunPod's Terraform provider is relatively new. If the serverless resource type isn't fully supported yet, fall back to their REST API for endpoint creation and manage the config in a `runpod-config.json` tracked in version control. See Risks section.

### 5.2 VPS for Orchestrator + WD-Tagger

For the orchestrator and WD-Tagger (CPU-only), a cheap VPS is sufficient.

```hcl
# If using Hetzner (cheapest EU option):
# providers.tf
terraform {
  required_providers {
    hcloud = {
      source  = "hetznercloud/hcloud"
      version = "~> 1.45"
    }
  }
}

provider "hcloud" {
  token = var.hetzner_api_token
}

variable "hetzner_api_token" {
  type      = string
  sensitive = true
}

# orchestrator.tf
resource "hcloud_server" "orchestrator" {
  name        = "furtag-orchestrator"
  image       = "ubuntu-24.04"
  server_type = "cpx11"          # 2 vCPU, 2GB RAM — ~€4.50/month
  location    = "fsn1"

  ssh_keys = [hcloud_ssh_key.deploy.id]

  user_data = <<-EOF
    #!/bin/bash
    apt-get update && apt-get install -y python3-pip python3-venv
    mkdir -p /opt/furtag
    cd /opt/furtag
    python3 -m venv venv
    source venv/bin/activate
    pip install onnxruntime pillow requests sqlite-utils
    # WD-Tagger runs on CPU here
    # Orchestrator watches /opt/furtag/inbox/
  EOF
}

resource "hcloud_ssh_key" "deploy" {
  name       = "furtag-deploy"
  public_key = file("~/.ssh/furtag_deploy.pub")
}

output "orchestrator_ip" {
  value = hcloud_server.orchestrator.ipv4_address
}
```

### 5.3 Secrets Management

```hcl
# secrets.tf — use a .tfvars file, NEVER commit to git
variable "runpod_api_key" {
  type      = string
  sensitive = true
}

variable "fa_cookie_a" {
  type      = string
  sensitive = true
  description = "FurAffinity session cookie (a)"
}

variable "fa_cookie_b" {
  type      = string
  sensitive = true
  description = "FurAffinity session cookie (b)"
}

variable "bsky_handle" {
  type = string
}

variable "bsky_app_password" {
  type      = string
  sensitive = true
}
```

---

## 6. Pipeline Code Structure

```
furtag/
├── terraform/
│   ├── providers.tf
│   ├── variables.tf
│   ├── joycaption_endpoint.tf
│   ├── orchestrator.tf
│   ├── secrets.tf
│   └── terraform.tfvars.example
├── pipeline/
│   ├── __init__.py
│   ├── orchestrator.py          # Main loop — watches inbox
│   ├── analysers/
│   │   ├── joycaption.py        # Calls RunPod vLLM endpoint
│   │   └── wd_tagger.py         # Local ONNX inference
│   ├── classifiers/
│   │   └── nsfw_rating.py       # Derives rating from WD-Tagger output
│   ├── platforms/
│   │   ├── base.py              # Abstract uploader interface
│   │   ├── furaffinity.py       # FA upload (unofficial API/scraping)
│   │   ├── bluesky.py           # AT Protocol integration
│   │   └── weasyl.py            # (Sprint 2)
│   ├── tag_mapper.py            # Maps WD-Tagger → platform-specific tags
│   ├── description_builder.py   # Formats JoyCaption output per platform
│   └── db.py                    # SQLite operations
├── config/
│   ├── platforms.yaml            # Platform configs and tag mappings
│   ├── tag_rules.yaml            # Custom tag rules and overrides
│   └── nsfw_thresholds.yaml      # Confidence thresholds for ratings
├── tests/
│   ├── test_nsfw_classifier.py
│   ├── test_tag_mapper.py
│   └── fixtures/                 # Sample images for testing
├── docker-compose.yml            # Local dev setup
├── Makefile
├── README.md
└── requirements.txt
```

---

## 7. Sprint Plan

### Sprint 1 — Core Pipeline (2-3 weeks)

**Goal:** Process a single image end-to-end and upload to Bluesky with correct labels.

| Task | Estimate | Notes |
|------|----------|-------|
| Set up Terraform for RunPod + Hetzner | 2 days | Infrastructure provisioning |
| Deploy JoyCaption on RunPod Serverless | 1 day | vLLM container, test endpoint |
| Integrate WD-Tagger locally on VPS | 1 day | ONNX runtime, download model |
| Build NSFW classifier from WD-Tagger output | 0.5 days | Threshold tuning |
| Build tag mapper (WD-Tagger → platform tags) | 1 day | Initial mapping for FA + Bsky |
| Build description builder | 0.5 days | Format JoyCaption output |
| Bluesky uploader (AT Protocol) | 1-2 days | Official API, well-documented |
| FurAffinity uploader | 2-3 days | Unofficial, fragile — see risks |
| Orchestrator (inbox watcher + state machine) | 1-2 days | fswatch or polling |
| SQLite metadata store | 0.5 days | Schema + basic CRUD |
| Integration testing with real artwork | 1-2 days | End-to-end validation |

**Sprint 1 deliverable:** CLI tool that accepts an image path, analyses it, and uploads to Bsky and/or FA with correct ratings and tags.

### Sprint 2 — Robustness & More Platforms (2 weeks)

- Batch processing (folder of images)
- Weasyl and e621 platform support
- Error recovery and retry logic
- Tag mapping refinement based on community feedback
- Basic web UI for queue management and manual review
- Confidence threshold tuning with test dataset

### Sprint 3 — Polish & Community (2 weeks)

- DeviantArt and Twitter/X integration
- User-configurable tag rules and description templates
- Character recognition / recurring OC detection (stretch goal)
- Docker Compose one-command setup for self-hosters
- Documentation and community onboarding

---

## 8. Cost Estimate

### Monthly operational costs (steady state)

| Component | Cost | Notes |
|-----------|------|-------|
| Hetzner VPS (cpx11) | ~€4.50/mo | Orchestrator + WD-Tagger |
| RunPod Serverless (JoyCaption) | ~$5-15/mo | Assuming ~500 images/month |
| Domain (optional) | ~$1/mo | For web UI |
| **Total** | **~$10-20/month** | |

### One-time / setup costs

| Item | Cost |
|------|------|
| RunPod account minimum deposit | $10 |
| Domain registration (optional) | $10-15/year |
| Coffee while debugging FA scraping | $∞ |

### Cost scaling

- 500 images/month: ~$15/month
- 2,000 images/month: ~$40/month
- 10,000 images/month: ~$150/month (consider persistent GPU pod)

---

## 9. Assumptions

These are things we are treating as true but have not validated:

| # | Assumption | Impact if Wrong | Mitigation |
|---|-----------|----------------|------------|
| A1 | **JoyCaption Beta One is stable enough for production use** | Model is marked "beta" — quality may vary, API may change | Pin to specific model version, test extensively |
| A2 | **WD-Tagger's Danbooru/e621 tag taxonomy covers our needs** | Missing niche furry tags would reduce tagging quality | Allow user-defined custom tag rules as overrides |
| A3 | **RunPod Serverless supports vLLM containers with VLMs** | Some VLM architectures have quirks on vLLM | Test during Sprint 1 Day 1; fallback to GPU pod |
| A4 | **FurAffinity can be automated via scraping** | FA has no official API; scraping is fragile and against ToS | Build as replaceable module; accept risk of breakage |
| A5 | **Bluesky's AT Protocol labelling system is stable** | Labels API is still evolving | Pin to atproto SDK version, monitor changelog |
| A6 | **Users have a RunPod account or are willing to create one** | Barrier to entry for non-technical users | Provide local-only fallback for users with GPUs |
| A7 | **WD-Tagger's NSFW confidence scores are reliable for content rating** | False negatives could upload explicit art as SFW | Conservative thresholds + manual review queue for borderline |
| A8 | **RunPod Terraform provider supports serverless endpoints** | Provider is new; resource types may be limited | Fallback to REST API provisioning with shell scripts |

---

## 10. Risks & Unknowns

### High Risk

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| **FurAffinity scraping breaks** | High | FA uploads fail entirely | FA module is isolated; queue artwork for manual upload. Monitor for CF challenges. Community may maintain updated scraping libraries. |
| **RunPod serverless cold start too slow** | Medium | 30-60s delay on first image after idle period | Acceptable for batch workflows. For interactive use, keep a warm worker (increases cost from ~$15/mo to ~$30/mo). **Action:** Test cold start latency in Sprint 1 Week 1 and decide whether the UX tradeoff is acceptable for your workflow before committing to warm workers. |
| **JoyCaption hallucinates content details** | Medium | Incorrect descriptions uploaded to platforms | Always include WD-Tagger tags as ground truth; flag when caption and tags disagree significantly. |
| **NSFW misclassification (explicit tagged as safe)** | Medium | Policy violations, account bans on platforms | Conservative thresholds. Default to "questionable" when uncertain. Manual review queue for low-confidence ratings. |

### Medium Risk

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| **Platform API changes** | Medium | Individual uploaders break | Modular design — each platform is a replaceable module |
| **WD-Tagger model not updated for new art styles** | Low-Med | Tags become stale over time | Monitor for new model releases; tag rules can supplement |
| **RunPod pricing changes** | Low | Budget increase | Architecture supports swapping to any vLLM-compatible host |
| **Content moderation on infrastructure providers** | Low | RunPod or Hetzner ToS violation | Both permit legal adult content. Review ToS periodically. RunPod's community frequently runs NSFW models. |

### Unknowns (Require Investigation in Sprint 1)

| Unknown | How We'll Resolve |
|---------|-------------------|
| Exact VRAM requirements for JoyCaption on RunPod Serverless | Test in first 2 days; may need A40 (48GB) vs A5000 (24GB) |
| FurAffinity's current anti-bot measures | Spike investigation in Sprint 1; may need browser automation (Playwright) |
| Bluesky rate limits for image uploads | Test with AT Protocol; document limits |
| Whether RunPod Terraform provider supports serverless resources | Test immediately; prepare REST API fallback |
| JoyCaption's handling of multi-character scenes | Test with representative samples; may need custom prompts |
| Tag mapping completeness (WD-Tagger → FA/Bsky tags) | Build initial mapping, iterate with community feedback |

---

## 11. Future Roadmap (Post-Sprint 3)

Based on the foundation built in Sprints 1-3:

### Phase 2 — Intelligence (Month 3-4)
- **Recurring character/OC detection:** Train a lightweight classifier on user-provided reference sheets to auto-tag characters. "This is my fursona Kai, a blue wolf."
- **Style detection:** Identify art style (digital painting, pixel art, sketch, etc.) for more accurate descriptions.
- **Commission info extraction:** If the image contains a watermark or signature, extract artist credit automatically.

### Phase 3 — Community (Month 4-6)
- **Shared tag mappings:** Community-contributed platform tag mapping files (like AdBlock filter lists but for furry art tags).
- **Self-hosted web UI:** Gallery view with drag-and-drop upload, tag editing, platform selection.
- **Multi-user support:** Separate accounts/configs for different artists.
- **Telegram/Discord bot interface:** Upload art to a bot, get it distributed to all platforms.

### Phase 4 — Scale (Month 6+)
- **Cloudflare Workers orchestration:** When Replicate integration ships, potentially move JoyCaption inference to Cloudflare for true serverless edge deployment.
- **Parallel processing:** Multiple images analysed simultaneously via RunPod Serverless auto-scaling.
- **Analytics dashboard:** Upload success rates, tag accuracy metrics, platform engagement stats.
- **Mobile app:** Quick upload from phone camera / art apps.

### Stretch Goals (Evaluated But Not Committed)
- **AI-assisted art descriptions for accessibility** — generate alt-text optimised for screen readers
- **Reverse search integration** — check if art has been reposted without credit
- **Automatic scheduling** — stagger uploads across platforms for optimal engagement
- **Integration with art-specific tools** — Clip Studio Paint, Procreate export hooks

---

## 12. Development Environment Setup

### Prerequisites
- Python 3.11+
- Terraform 1.6+
- RunPod account with API key
- Hetzner Cloud account (or equivalent cheap VPS provider)
- Bluesky account with app password
- FurAffinity account (logged-in session cookies)

### Quick Start
```bash
# Clone the repo
git clone https://github.com/yourname/furtag.git
cd furtag

# Set up Python environment
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Download WD-Tagger model (runs locally, ~400MB)
python -m pipeline.analysers.wd_tagger --download

# Copy and fill in config
cp terraform/terraform.tfvars.example terraform/terraform.tfvars
cp config/platforms.yaml.example config/platforms.yaml
# Edit both files with your credentials

# Provision infrastructure
cd terraform
terraform init
terraform plan
terraform apply

# Test with a single image
python -m pipeline.orchestrator --single /path/to/artwork.png --dry-run
```

---

## 13. Technology Choices Summary

| Decision | Choice | Why |
|----------|--------|-----|
| Image captioning | JoyCaption (Beta One) | Only production-quality VLM built for furry/NSFW art. Free, open, uncensored. |
| Structured tagging | WD-Tagger v3 | Trained on Danbooru/e621 taxonomy. Lightweight (CPU). Industry standard for this community. |
| NSFW classification | Derived from WD-Tagger | Avoids extra model. WD-Tagger already outputs rating confidences. |
| GPU inference hosting | RunPod Serverless | Scale-to-zero billing. Cheapest for bursty workloads. Community-friendly with NSFW models. |
| Orchestrator hosting | Hetzner VPS (cpx11) | €4.50/month. EU-based. Reliable. Supports the CPU workloads. |
| Infrastructure as Code | Terraform | Industry standard. RunPod and Hetzner both have providers. |
| Metadata storage | SQLite | Zero operational overhead. Single file. Portable. Sufficient for single-user. |
| Bluesky integration | AT Protocol (official) | Well-documented, stable, supports content labels natively. |
| FA integration | Unofficial scraping | No official API exists. Accepted community practice, but fragile. |
| Language | Python | Best ecosystem for ML inference (ONNX, vLLM client, image processing). |

---

## Appendix A: Content Rating Decision Tree

```
Image received
    │
    ▼
WD-Tagger analyse
    │
    ├─ safe > 0.7 AND explicit < 0.1
    │   └─ Rating: SAFE
    │       ├─ FA: General
    │       ├─ Bsky: No labels
    │       ├─ Tags: #furry #furryart [species] [style]
    │       └─ Upload: All platforms
    │
    ├─ questionable > 0.5 OR (safe < 0.7 AND explicit < 0.5)
    │   └─ Rating: QUESTIONABLE → Manual review queue
    │       ├─ FA: Mature (pending review)
    │       ├─ Bsky: `sexual` label
    │       ├─ Tags: #furry #furryart [species]
    │       └─ Upload: NSFW-permitted platforms only
    │
    ├─ explicit > 0.7
    │   └─ Rating: EXPLICIT
    │       ├─ FA: Adult
    │       ├─ Bsky: `sexual` + `nudity` labels
    │       ├─ Tags: #furry #furryart #nsfw #yiff [species]
    │       └─ Upload: NSFW-permitted platforms only
    │
    └─ explicit > 0.7 AND (gore OR violence tags present)
        └─ Rating: EXPLICIT + GRAPHIC
            ├─ FA: Adult
            ├─ Bsky: `sexual` + `nudity` + `graphic-media` labels
            ├─ Tags: #furry #nsfw #yiff [species] (no #furryart)
            └─ Upload: Restricted upload — FA only, skip Bsky
```

---

## Appendix B: Tag Mapping Examples

### WD-Tagger → FurAffinity

| WD-Tagger Tag | FA Tag |
|---------------|--------|
| `canine` | canine |
| `wolf` | wolf |
| `anthro` | anthro |
| `feral` | feral |
| `male` | male |
| `female` | female |
| `intersex` | intersex |
| `digital_media_(artwork)` | digital |
| `traditional_media_(artwork)` | traditional |
| `hi_res` | (omit — not useful on FA) |
| `solo` | solo |
| `duo` | (omit — use character count) |

### WD-Tagger → Bluesky Hashtags

| Context | Hashtags |
|---------|----------|
| Any furry art | `#furry #furryart` |
| Species detected | `#[species]` (e.g., `#wolf #dragon`) |
| SFW | `#furryfandom #art` |
| NSFW | `#nsfw #yiff` |
| Specific kinks (if detected) | Mapped from explicit tags — user configurable |

---

*Document generated as part of the FurTag project planning phase. All architectural decisions are revisable based on Sprint 1 findings.*