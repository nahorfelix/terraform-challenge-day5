# Day 5 — Scaling + Terraform State

**30-Day Terraform Challenge** · Chapter 2 (finish) + Chapter 3 (state intro)

## Practical AWS work

1. Deploy the **cluster + ALB** from **`terraform-challenge-day4/clustered-alb`** (if not already running).
2. In the **AWS Console → EC2 → Target groups**, confirm **healthy** targets.
3. **Optional:** terminate **one** instance in the ASG; the ASG replaces it — the ALB should keep serving.

## State experiments (local `terraform.tfstate`)

Do this in the **`clustered-alb`** directory after `apply`:

### Experiment 1 — Tamper with state

1. Open `terraform.tfstate` in an editor.
2. Change a **tag** or a harmless string in a resource’s `attributes`.
3. Run `terraform plan` — Terraform should propose **changes** to reconcile.
4. **Revert** the file or run `terraform apply` to fix.

### Experiment 2 — Drift in console

1. Change a **tag** on one EC2 instance in the console.
2. Run `terraform plan` — observe **drift** detection.

Document what you saw for your course submission.

## Bonus — block comparison table

Build the provider / resource / variable / output / data table from the curriculum in your notes or blog.

## Remote state

Full **S3 + DynamoDB** backend is **`terraform-challenge-day6`**. This day stays on **local state** so you can safely edit the JSON for learning.

## Next

**`terraform-challenge-day6`** — move state to **S3** with locking.
