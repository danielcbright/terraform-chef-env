# terraform-chef-env

> ## ⚠️ DEPRECATED — Archived and No Longer Maintained
>
> This repository is **deprecated**. It was last meaningfully updated in
> 2018 and has been archived. It is preserved for historical reference only.

## Why this is deprecated

This repo is part of a body of Chef/Jenkins/Policyfile work from the
2018–2020 era that predates significant ecosystem changes:

- Chef Software was acquired by Progress; Chef Infra licensing and
  distribution changed in 2020–2021.
- `knife`-based data bag workflows are considered legacy in favor of
  Policyfile attributes.
- Host-installed `chef-workstation` has largely been replaced by
  containerized Chef tooling with pinned versions.
- Chef Automate Workflow / Delivery has been discontinued.

Do not use this repository as a reference for new work.

## Status

Archived. Issues and pull requests will not be reviewed.

---

## Original README

## Terraform Chef Test Environment

This repo houses Terraform code for standing up Chef, Chef Automate, and Chef
Automate Workflow Runners all in an automated fashion. This code will stand up
the following on AWS:

* A new VPC and 3 subnets, each in different AZs
* An EIP and EIP Nat Gateway
* S3 Bucket for file transfer purposes during bootstrap
* Security groups required for Chef, Automate and Workflow Runners
* A stand-alone Chef Server
* A stand-alone Chef Automate Server
* Chef Workflow Runners (2 by default)

This is a **Work in progress!!!**, there are absolutely no setup steps
right now as I'm cleaning up code, I'm posting what I have right now
because I know some people who could use some of the code. I'll be
cleaning this up over the next few weeks and adding easy to follow
documentation to make setup a snap!

## Long term goals

* Clean everything up, make this super intuitive and easy to use
* Add Azure and Google Cloud Computing (GCP) as additional platforms to deploy to
* Keep it up to date, Automate 2.0 is just around the corner! 
