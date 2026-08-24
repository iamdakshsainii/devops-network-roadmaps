```json
{
  "title": "Enforcing Organization Policies Across Projects",
  "slug": "gcp-organization-policies",
  "cluster": "gcp",
  "description": "Learn to use Organization Policy constraints to enforce rules like blocking external IPs automatically across every project in a folder.",
  "icon": "🏷️",
  "primaryKeyword": "gcp org policy constraints"
}
```

## Enforcing Organization Policies Across Projects

### Overview and What You Will Learn
In this lab, you will view the default state of an Organization Policy constraint, apply a constraint blocking external IP addresses on VMs at the Folder level, and confirm it automatically applies to every project inside that Folder without needing to configure each one individually.

### Why This Matters in Production
A security team asks every engineer to "please avoid assigning public IPs to VMs unless genuinely necessary," and despite good intentions, inconsistent adherence means some VMs end up with unintended public exposure anyway. An Organization Policy constraint turns that request from a matter of individual discipline into an automatically enforced rule that applies the moment a new project is created under the same Folder, with no reminder needed.

### Core Principles
Organization Policies let you set constraints that apply across an entire Organization, Folder, or Project - and like IAM permissions, a constraint set at a higher level automatically applies to everything beneath it, unless a lower level explicitly overrides it (where the policy allows overrides at all).

    +------------------------------------------+
    | Constraint set at Organization or Folder    |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | Automatically applies to every Project      |
    | beneath that level                          |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | Resource creation attempts violating the    |
    | constraint are blocked outright              |
    +------------------------------------------+

### Detailed Step-by-Step Practical Lab

1. Create a Folder to scope this lab's policy to:

```bash
gcloud resource-manager folders create \
  --display-name="Policy Lab Folder" \
  --organization=YOUR_ORG_ID
```

2. Check the current, default state of the constraint that controls whether VMs can have external IP addresses:

```bash
gcloud resource-manager org-policies describe \
  compute.vmExternalIpAccess \
  --folder=YOUR_FOLDER_ID
```

3. Apply a constraint blocking external IP addresses on VMs, at the Folder level:

```bash
cat > external-ip-policy.yaml << 'POLICYEOF'
name: folders/YOUR_FOLDER_ID/policies/compute.vmExternalIpAccess
spec:
  rules:
    - denyAll: true
POLICYEOF

gcloud resource-manager org-policies set-policy \
  external-ip-policy.yaml
```

4. Create a Project inside that Folder to see the constraint automatically apply:

```bash
gcloud projects create policy-lab-test-2026 \
  --name="Policy Lab Test" \
  --folder=YOUR_FOLDER_ID
gcloud config set project policy-lab-test-2026
gcloud services enable compute.googleapis.com
```

5. Attempt to create a VM with an external IP address, and confirm it is blocked by the inherited policy:

```bash
gcloud compute instances create vm-should-fail \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud
## Expected: this fails with a policy violation error, since the
## default behavior without --no-address would attempt to assign
## an external IP, which the Folder-level constraint now blocks
```

6. Confirm creating the same VM without an external IP succeeds normally, since that does not violate the constraint:

```bash
gcloud compute instances create vm-no-external-ip \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --no-address
```

7. Clean up:

```bash
gcloud compute instances delete vm-no-external-ip --zone=asia-south1-a --quiet
gcloud projects delete policy-lab-test-2026 --quiet
gcloud resource-manager folders delete YOUR_FOLDER_ID
```

### Production Best Practices & Common Pitfalls

> 🔴 **Common Mistake:** Setting an Organization Policy constraint directly at the Organization level for a rule that should genuinely only apply to production environments, then discovering it also blocks a legitimate need in a dev or sandbox Folder. Apply constraints at the most specific level (Folder, not Organization) whenever the rule's intent doesn't genuinely apply everywhere.

> 💡 **Tip:** Set Organization Policies at the Folder level when a rule should apply to every project within a specific team or environment, rather than configuring the same constraint individually on each project. Policy inheritance means you only need to set it once at the right level.

* **Not every constraint supports being overridden at a lower level.** Some Organization Policy constraints are strictly enforced from wherever they're set, with no ability for a child Folder or Project to loosen them - check a constraint's specific documentation before assuming it can be selectively relaxed further down the hierarchy.
* **Test a new constraint in a sandbox Folder first**, before applying it broadly at the Organization level, to confirm it doesn't unexpectedly block a legitimate, existing workflow somewhere in the hierarchy.

### Quick Reference & Troubleshooting Commands

| Command | Description |
| :--- | :--- |
| `gcloud resource-manager org-policies describe` | View a constraint's current state at a given scope |
| `gcloud resource-manager org-policies set-policy` | Apply a constraint policy from a YAML file |
| `gcloud resource-manager folders create` | Create a new Folder to scope policies to |
| `gcloud compute instances create --no-address` | Create a VM without an external IP address |
