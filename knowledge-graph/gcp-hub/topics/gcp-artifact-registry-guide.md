```json
{
  "title": "Managing Container Images with Artifact Registry",
  "slug": "gcp-artifact-registry-guide",
  "cluster": "gcp",
  "description": "Learn to create a repository, build and push container images, and clean up old versions automatically with Artifact Registry.",
  "icon": "🏷️",
  "primaryKeyword": "gcp artifact registry vs container registry"
}
```

## Managing Container Images with Artifact Registry

### Overview and What You Will Learn
In this lab, you will create an Artifact Registry repository, build and push a container image to it directly from source using Cloud Build, and configure a cleanup policy to automatically remove old image versions before storage cost accumulates unnoticed.

### Why This Matters in Production
A team pushes a new container image on every single commit for over a year, never once cleaning up old versions, and a routine cost review discovers the registry has quietly accumulated thousands of unused image versions nobody will ever pull again. Artifact Registry's cleanup policies exist specifically to prevent this exact silent accumulation.

### Core Principles
Artifact Registry is Google Cloud's current, unified package and container image storage service - the successor to the older Container Registry, extended to also handle language packages (like npm, Maven, and Python packages), not just container images.

    +------------------------------------------+
    | Artifact Registry Repository                |
    | (regional or multi-regional)                 |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | Container images, npm packages, Maven        |
    | artifacts, Python packages - all in one       |
    | unified service                               |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | Pulled by Compute Engine, GKE, Cloud Run,    |
    | or Cloud Functions during deployment          |
    +------------------------------------------+

### Detailed Step-by-Step Practical Lab

1. Create a project and enable the necessary APIs:

```bash
gcloud projects create gcp-registry-lab-2026 --name="Artifact Registry Lab"
gcloud config set project gcp-registry-lab-2026
gcloud services enable artifactregistry.googleapis.com cloudbuild.googleapis.com
```

2. Create a Docker-format repository:

```bash
gcloud artifacts repositories create app-images \
  --repository-format=docker \
  --location=asia-south1 \
  --description="Container images for application services"
```

3. Configure Docker authentication to this repository:

```bash
gcloud auth configure-docker asia-south1-docker.pkg.dev
```

4. Build and push an image directly using Cloud Build, with no local Docker installation needed:

```bash
# Assumes a Dockerfile exists in the current directory
gcloud builds submit \
  --tag asia-south1-docker.pkg.dev/gcp-registry-lab-2026/app-images/checkout-service:v1 .
```

5. List images in the repository to confirm the push succeeded:

```bash
gcloud artifacts docker images list \
  asia-south1-docker.pkg.dev/gcp-registry-lab-2026/app-images
```

6. Build and push a second version, simulating an ongoing development cycle:

```bash
gcloud builds submit \
  --tag asia-south1-docker.pkg.dev/gcp-registry-lab-2026/app-images/checkout-service:v2 .
```

7. Configure a cleanup policy that automatically deletes untagged images older than 30 days, preventing indefinite accumulation:

```bash
cat > cleanup-policy.yaml << 'CLEANUPEOF'
- id: delete-old-untagged
  action:
    type: Delete
  condition:
    tagState: untagged
    olderThan: 30d
CLEANUPEOF

gcloud artifacts repositories set-cleanup-policies app-images \
  --location=asia-south1 \
  --policy=cleanup-policy.yaml
```

> **Note:** This cleanup policy specifically targets untagged images - ones that exist in the repository but aren't referenced by any tag anymore, typically the byproduct of repeated builds pushing to the same tag. Tagged, actively-referenced images are left untouched regardless of age.

8. Clean up the lab itself:

```bash
gcloud artifacts repositories delete app-images --location=asia-south1 --quiet
gcloud projects delete gcp-registry-lab-2026 --quiet
```

### Production Best Practices & Common Pitfalls

> 🔴 **Common Mistake:** Pushing a new image on every commit indefinitely with no cleanup policy configured, letting storage cost accumulate silently from thousands of old, unused image versions nobody will ever pull again. A cleanup policy configured once continues working automatically going forward.

> 💡 **Tip:** Use immutable tags (like a git commit SHA) for every build rather than repeatedly overwriting a single tag like `latest`. This makes exactly which image version is running in production always traceable, and makes a cleanup policy targeting untagged images meaningfully safer, since nothing important is ever truly "untagged."

* **Artifact Registry replaced the older Container Registry as Google's current recommendation** - new projects should default to Artifact Registry, which also supports multiple package formats beyond just container images in one unified service.
* **Repository location affects both latency and cost.** A regional repository colocated with the Compute Engine, GKE, or Cloud Run resources that pull from it reduces image pull latency during deployments compared to a repository in a distant region.

### Quick Reference & Troubleshooting Commands

| Command | Description |
| :--- | :--- |
| `gcloud artifacts repositories create` | Create a new Artifact Registry repository |
| `gcloud builds submit --tag` | Build and push an image using Cloud Build |
| `gcloud artifacts docker images list` | List images in a repository |
| `gcloud artifacts repositories set-cleanup-policies` | Configure automatic old-image cleanup |
