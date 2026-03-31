# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

This repository tracks documentation improvement work for Palo Alto Networks VM-Series firewall bootstrapping. It contains source URLs from the VM-Series 11.1 and 10.1 deployment guides that need review or rework.

## Structure

- `bootstrap-source-urls` — flat list of Palo Alto Networks documentation URLs covering VM-Series bootstrapping topics
- `bootstrap-user-data-aws.txt` — AWS user-data bootstrap example
- `terraform-bootstrap-snippe-aws.txt` — Terraform bootstrap snippet for AWS
- `docs/` — cloud-specific bootstrap guides with parent index page
  - `index.md` / `index.html` — landing page linking to each cloud's guides
  - `aws/` — AWS guides (S3, IAM instance profiles, EC2 user data, GWLB)
  - `azure/` — Azure guides (File Shares, managed identities, custom data, NSGs)
  - `gcp/` — GCP guides (GCS, service accounts, instance metadata, VPC firewall rules)
  - Each cloud directory contains `linear-guide.md/.html` and `branching-guide.md/.html`
- `app/` — Next.js documentation site and interactive bootstrap wizard

## Next.js App (`app/`)

- **Framework**: Next.js 16 with TypeScript, Tailwind CSS v4, App Router, ESLint
- **Source**: `app/src/app/` (pages/routes), `app/src/components/` (shared components)
- **Routes**: `/` (home), `/docs` (documentation viewer), `/wizard` (interactive bootstrap wizard)
- **Build**: `cd app && npm run build`
- **Dev**: `cd app && npm run dev`
- **Lint**: `cd app && npm run lint`
