# DevOps Made Easy — Terraform on AWS | EP02: Remote State with Amazon S3

**Real DevOps. Real Solutions. Real Fast.**

Move local Terraform state to a private, versioned S3 bucket without changing the infrastructure described by the configuration.

This episode builds on [EP01 — AWS Authentication](https://github.com/devopsmadeeasy-yt/terraform-aws-auth). It uses only the identity data source from EP01, plus an S3 bucket created separately with AWS CLI. **This is a disposable learning lab with native S3 state locking enabled from the beginning.** EP03 demonstrates how locking behaves under concurrent operations. Use Terraform 1.10 or newer.

## 1. Start from local state

Clone this repo and enter its directory. It includes the same three identity-only Terraform files as EP01, plus the inactive backend template:

```bash
cd ~
git clone https://github.com/devopsmadeeasy-yt/terraform-aws-state.git
cd ~/terraform-aws-state
```

**Already have local state in EP01?** Clone this repo as above, but work from `~/terraform-aws-auth` instead. Stay in that working directory throughout and in step 3 use the absolute template path `~/terraform-aws-state/backend.tf.example` in place of `backend.tf.example`. Never copy a different root's state into this demo.

Select the AWS profile you configured in EP01 (use `dev-sso` if you use SSO):

```bash
export AWS_PROFILE=dev
aws sts get-caller-identity
```

Verify that the returned account and identity are the intended ones before continuing. For an expired SSO session, run `aws sso login --profile "$AWS_PROFILE"`. If your shell already has AWS credential environment variables set and the identity is wrong, open a clean shell or clear `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN`, then select your profile again.

Check that the working directory contains only the **identity-only demo**, no real managed resources, and no active remote backend.

```bash
terraform version  # 1.10 or later required for native S3 locking
terraform init
terraform plan
```

EP01 only ran a plan, so there may not be any local state yet. Review the plan: it should show output changes, not resource creation, modification or destruction. Only then run:

```bash
terraform apply
ls -l terraform.tfstate
terraform state list
```

The identity data source and its outputs are recorded in local state; the demo does not provision AWS resources. If local state already exists, review it and continue without needlessly applying other configurations.

## 2. Create a dedicated S3 bucket

The backend must exist before Terraform can initialize it. Create it separately so this demo's Terraform lifecycle cannot remove its own backend.

You need an authorized AWS profile with permissions to create/configure a bucket, list the relevant prefix, read/write the state object, and read/write/delete its sibling `terraform.tfstate.tflock` object. Do not grant delete access to the state object merely to enable locking. Verify you are using a disposable lab account or environment. Storage and API requests may incur charges.

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="devops-made-easy-tfstate-${ACCOUNT_ID}"
REGION="us-west-2"
printf 'Account: %s\nBucket: %s\n' "$ACCOUNT_ID" "$BUCKET"
```

Confirm that the account ID is twelve digits and matches the account you intend to use before proceeding. Choose your own lowercase bucket-name prefix instead of `devops-made-easy-tfstate` (for example, `my-app-tfstate`). Keep the account ID suffix to reduce naming collisions, and use the exact resulting bucket name throughout the rest of the tutorial.

```bash
aws s3api create-bucket \
  --bucket "$BUCKET" \
  --region "$REGION" \
  --create-bucket-configuration LocationConstraint="$REGION"
```

Bucket names are globally unique within an AWS partition. If the name was already claimed, set `BUCKET="devops-made-easy-tfstate-${ACCOUNT_ID}-your-unique-suffix"` with a lowercase unique suffix, and retry only against that new name. Keep the same `BUCKET` value for all remaining steps. Stop if bucket creation fails; do not continue with another person's or a production bucket. The example uses `us-west-2`; for `us-east-1`, the create-bucket location constraint must be omitted.

Block public access and enable versioning:

```bash
aws s3api put-public-access-block \
  --bucket "$BUCKET" --region "$REGION" \
  --expected-bucket-owner "$ACCOUNT_ID" \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

aws s3api put-bucket-versioning \
  --bucket "$BUCKET" --region "$REGION" \
  --expected-bucket-owner "$ACCOUNT_ID" \
  --versioning-configuration Status=Enabled

aws s3api get-bucket-versioning \
  --bucket "$BUCKET" --region "$REGION" \
  --expected-bucket-owner "$ACCOUNT_ID"
```

Confirm the status is `Enabled`. S3 encrypts new uploads at rest by default. AWS recommends allowing 15 minutes after first enabling versioning before writing objects.

## 3. Configure the S3 backend

From the working directory in step 1, use the **same `BUCKET` and `REGION`** that were used for successful bucket creation. Generate `backend.tf` from the inactive template, substituting both values. If an active file already exists, stop and inspect it instead of overwriting it.

```bash
if [ -n "${BUCKET:-}" ] && [ -n "${REGION:-}" ] && [ ! -e backend.tf ]; then
  (set -C; sed -e "s/devops-made-easy-tfstate-placeholder/$BUCKET/" \
    -e "s/us-west-2/$REGION/" \
    backend.tf.example > backend.tf)
else
  echo "Set BUCKET and REGION and ensure backend.tf does not already exist." >&2
fi
```

Review the generated file before migration. For example, account `123456789012` would produce:

```hcl
terraform {
  backend "s3" {
    bucket       = "devops-made-easy-tfstate-123456789012"
    key          = "aws-auth/terraform.tfstate"
    region       = "us-west-2"
    encrypt      = true
    use_lockfile = true
  }
}
```

`use_lockfile = true` enables native S3 locking using a sibling `.tflock` object; no DynamoDB table is needed for this lab. EP03 covers contention, timeouts and safe stale-lock resolution. The key is the S3 object path. Use a distinct key for each independent root module/environment. Keep credentials out of backend configuration; the backend authenticates independently of the provider using the selected AWS profile. Normal Terraform variables cannot be used in a backend block.

The template remains inactive until rendered. The real `backend.tf` is ignored in this repo to avoid committing your personal backend details. Do not commit state, saved plans, local AWS credentials or backup files.

## 4. Migrate state

Before migrating, confirm the expected bucket, owner and key are correct and that this is a fresh, unused lab destination:

```bash
aws s3api list-objects-v2 \
  --bucket "$BUCKET" --prefix aws-auth/terraform.tfstate \
  --region "$REGION" --expected-bucket-owner "$ACCOUNT_ID" \
  --query 'Contents[].Key'
```

If the destination contains an existing state object, stop rather than overwriting it.

Retain a private local backup:

```bash
umask 077
mkdir -p "$HOME/.terraform-state-backups"
chmod 700 "$HOME/.terraform-state-backups"
cp terraform.tfstate \
  "$HOME/.terraform-state-backups/aws-auth-$(date +%Y%m%d-%H%M%S).tfstate"

terraform init -migrate-state
```

Confirm the interactive prompt only after reviewing the destination. `-reconfigure` is not a state migration — it does not copy state. Do not bypass the confirmation with `-force-copy`.

## 5. Verify remote state

```bash
aws s3api head-object \
  --bucket "$BUCKET" \
  --key aws-auth/terraform.tfstate \
  --region "$REGION" \
  --expected-bucket-owner "$ACCOUNT_ID"

terraform state list
terraform output aws_account_id
terraform plan
```

Confirm that S3 returns metadata including a version ID and server-side encryption, that Terraform still recognizes the same state, and that the account output matches the intended identity. Expected plan: no changes, assuming the account and caller identity have not changed.

Do not display raw state or credentials in recordings. Keep the backup until migration is verified.

## Pro tip — state is sensitive

Keep `.terraform.lock.hcl` in version control. Exclude `.terraform/`, state and state backup files, and saved plan files. Restrict access to the S3 bucket and backup directory. Versioning provides recoverability; the separate native S3 lockfile protects cooperating Terraform callers from concurrent state writes. Keep both enabled.

The S3 bucket was created outside Terraform. Running `terraform destroy` does not remove it. Keep the lab bucket and state available for EP03; if retiring the lab, first verify you no longer need the state and follow an intentional backend decommission process. Versioned objects can continue to incur storage charges.

## Break & fix

| Problem | First check |
| --- | --- |
| S3 bucket already exists | Verify ownership and select a unique unused name; do not overwrite an existing state |
| Access denied | Confirm the profile, session, target bucket owner and required S3 permissions |
| Region mismatch | Ensure bucket and backend regions match |
| Backend cannot initialize | Confirm the bucket exists, versioning is ready and all backend values are correct |
| State still appears local | Check the backup and retry migration only after verifying the intended destination; do not blindly reconfigure |

## Files

| File | Purpose |
| --- | --- |
| [versions.tf](versions.tf) | Same AWS provider dependency as EP01 |
| [providers.tf](providers.tf) | Same provider settings as EP01 |
| [identity.tf](identity.tf) | Read-only identity data source and outputs |
| [backend.tf.example](backend.tf.example) | Copy and customize after creating local state and the bucket |

CI validates the local configuration and backend template with backend initialization disabled. It does not create buckets, run an AWS-backed plan, or migrate state.

**Next:** [EP03 — State Locking](https://github.com/devopsmadeeasy-yt/terraform-aws-locking).

Official references: [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) · [terraform init](https://developer.hashicorp.com/terraform/cli/commands/init) · [S3 versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/versioning-workflows.html) · [S3 encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/specifying-s3-encryption.html)
