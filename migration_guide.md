# 📘 Migration Execution Guide

## Step 1: Backup Source Systems
Use AWS Backup or manual snapshots.

## Step 2: Dry-Run Migration
Run Terraform with `-target` flags or simulate provisioning.

## Step 3: Cutover
Switch DNS, update environment variables, monitor logs.

## Step 4: Post-Migration Validation
Run smoke tests, verify data, confirm access.

## Step 5: Decommission Legacy
Archive logs, revoke access, shut down unused resources.