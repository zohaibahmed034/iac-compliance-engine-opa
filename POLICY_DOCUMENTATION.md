# Security and Compliance Policies

## Overview

This document describes the security and compliance policies implemented using Open Policy Agent (OPA) for Terraform infrastructure as code.

## Policy Categories

### 1. IAM Least Privilege Policies

**File**: `policies/aws_iam_least_privilege.rego`

**Purpose**: Enforce least privilege access principles for AWS IAM resources.

**Rules**:
- **Deny wildcard permissions**: Prevents IAM policies with `*:*` permissions
- **Deny open role assumptions**: Prevents IAM roles that can be assumed by any AWS account
- **Require MFA for sensitive actions**: Enforces MFA for critical IAM operations
- **Warn about broad S3 permissions**: Alerts on overly permissive S3 access

### 2. Security Group Policies

**File**: `policies/aws_security_groups.rego`

**Purpose**: Enforce network security best practices for AWS security groups.

**Rules**:
- **Deny unrestricted inbound access**: Prevents security groups allowing all traffic from anywhere
- **Deny SSH from anywhere**: Blocks SSH access (port 22) from 0.0.0.0/0
- **Deny RDP from anywhere**: Blocks RDP access (port 3389) from 0.0.0.0/0
- **Require rule descriptions**: Enforces documentation for security group rules
- **Warn about risky ports**: Alerts when commonly attacked ports are exposed

### 3. Resource Tagging Policies

**File**: `policies/aws_tagging.rego`

**Purpose**: Enforce consistent resource tagging for cost management and governance.

**Rules**:
- **Required tags**: Enforces presence of Environment, Owner, Project, CostCenter tags
- **Environment tag validation**: Ensures Environment tag uses approved values
- **Tag count warning**: Alerts when resources have excessive tags

## Policy Testing

### Using Conftest

```bash
# Test all policies against Terraform plan
conftest test --policy ./policies terraform/plan.json

# Test specific policy
conftest test --policy ./policies/aws_iam_least_privilege.rego terraform/plan.json
Using OPA CLI
# Evaluate specific policy package
opa eval -d policies/ -i terraform/plan.json "data.terraform.aws.iam.deny"
Integration Examples
CI/CD Pipeline Integration
# Example GitHub Actions workflow
name: Security Policy Check
on: [push, pull_request]

jobs:
  security-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v1
      - name: Install Conftest
        run: |
          wget https://github.com/open-policy-agent/conftest/releases/download/v0.46.0/conftest_0.46.0_Linux_x86_64.tar.gz
          tar -xzf conftest_0.46.0_Linux_x86_64.tar.gz
          sudo mv conftest /usr/local/bin/
      - name: Terraform Plan
        run: |
          terraform init
          terraform plan -out=tfplan
          terraform show -json tfplan > plan.json
      - name: Policy Check
        run: conftest test --policy ./policies plan.json
Policy Customization
Adding New Policies
Create a new .rego file in the policies/ directory
Define the package name following the convention: terraform.aws.<service>
Implement deny rules for violations and warn rules for recommendations
Test the policy using the provided testing scripts
Modifying Existing Policies
Edit the relevant .rego file
Update the policy logic as needed
Test changes using opa test or conftest test
Update this documentation
Troubleshooting
Common Issues
Policy not found: Ensure the policy file is in the correct directory and has the right package name
JSON parsing errors: Verify the Terraform plan JSON format is correct
Rule not triggering: Check the resource type and attribute paths in the policy
Debugging Tips
Use opa fmt to format policy files
Use opa test to run unit tests for policies
Enable trace mode in Conftest for detailed evaluation: conftest test --trace EOF

## Verification and Testing

### Verify All Components

Run a comprehensive verification of the lab setup:

```bash
# Create verification script
cat > verify_lab.sh << 'EOF'
#!/bin/bash

echo "=== Lab Verification ==="
echo

# Check installed tools
echo "Checking installed tools..."
terraform version || echo "❌ Terraform not installed"
opa version || echo "❌ OPA not installed"  
conftest --version || echo "❌ Conftest not installed"

echo
echo "Checking policy files..."
ls -la policies/

echo
echo "Checking Terraform configurations..."
ls -la terraform/

echo
echo "Running quick policy test..."
cd terraform
terraform init -input=false > /dev/null 2>&1
terraform plan -out=tfplan -input=false > /dev/null 2>&1
terraform show -json tfplan > plan.json
cd ..

conftest test --policy ./policies terraform/plan.json --output table

echo
echo "=== Verification Complete ==="
