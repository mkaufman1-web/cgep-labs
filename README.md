# Week 1 starter: Your First Compliant Resource

This is scaffolding, not a solution. The provider and both buckets are wired up so the project validates out of the box. Your job is to add the five controls marked `# TODO` in `main.tf`.

## Use it

```bash
terraform init
terraform validate        # passes as-is (skeleton), passes again once you finish
terraform plan -out=tfplan

mkdir -p evidence
terraform show -json tfplan > evidence/plan.json
```

## What to add (all in main.tf)

* SC-28: `aws\_s3\_bucket\_server\_side\_encryption\_configuration` on both buckets
* CM-6: `aws\_s3\_bucket\_versioning` on the primary
* AC-3: `aws\_s3\_bucket\_public\_access\_block` on both buckets (all four flags `true`)
* AU-3: `aws\_s3\_bucket\_policy` on the log bucket (allow `s3:PutObject` from `logging.s3.amazonaws.com`, scoped with `aws:SourceArn` and `aws:SourceAccount`) + `aws\_s3\_bucket\_logging` on the primary
* CM-6 tags are already enforced by the provider `default\_tags` block

Then uncomment the `encryption\_algorithm` output in `outputs.tf`.

## Done when

Run `./verify.sh` after `terraform apply`, or just confirm `evidence/plan.json` contains the encryption rule, the four-flag public access block, the four tags, and the logging block.

## Files

* `main.tf`: provider, buckets, and the TODOs you complete
* `variables.tf`: input variables (complete)
* `outputs.tf`: outputs (one is commented until you add encryption)
* `verify.sh`: post-apply control checks
* `terraform.tfvars.example`: copy to `terraform.tfvars` and edit

