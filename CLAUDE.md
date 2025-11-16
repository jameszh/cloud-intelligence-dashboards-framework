# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Cloud Intelligence Dashboards (CID) is a Python-based framework for deploying AWS cost and usage analysis dashboards in Amazon QuickSight. The project provides:

1. **cid-cmd** - A Python CLI tool for deploying, updating, and managing dashboards
2. **CloudFormation templates** - For automated deployment via AWS CloudFormation
3. **Dashboard catalog** - 20+ pre-built dashboards for cost optimization, Trusted Advisor, Health events, etc.

The framework supports both foundational dashboards (requiring only CUR data) and advanced dashboards (requiring additional data collection via Lambda).

## Architecture

### Core Components

- **cid/cli.py** - Click-based CLI entry point defining all commands
- **cid/common.py** - Main `Cid` class orchestrating dashboard deployment and AWS service interactions
- **cid/helpers/** - AWS service helper modules:
  - `quicksight/` - QuickSight dashboard, dataset, datasource management
  - `athena.py` - Athena query execution and view management
  - `cur.py` - Cost and Usage Report initialization
  - `cur_proxy.py` - CUR version compatibility layer (CUR1 ↔ CUR2)
  - `glue.py` - AWS Glue crawler management
  - `s3.py`, `iam.py`, `organizations.py` - Supporting AWS services
- **cid/builtin/core/** - Core plugin providing foundational dashboard definitions
- **dashboards/** - Dashboard definition catalog (YAML files)

### Plugin System

The framework uses a plugin architecture to load dashboard definitions:

- Plugins are discovered via entry_points in setup.cfg
- Each plugin provides dashboards, datasets, and views via YAML/JSON files in `data/` directory
- The Plugin class (cid/plugin.py) automatically loads resources from plugin data directories
- Core plugin at `cid/builtin/core/` provides foundational dashboards (CUDOS, CID, KPI, TAO, etc.)

### Dashboard Definition Structure

Each dashboard is defined by YAML files with:
- **dashboards**: QuickSight dashboard metadata, dependencies, theme
- **datasets**: QuickSight dataset definitions (JSON format)
- **views**: Athena SQL view definitions
- **crawlers**: AWS Glue crawler configurations

Example: `dashboards/cudos/CUDOS-v5.yaml` defines the CUDOS dashboard with dependencies on specific datasets (hourly_view, resource_view, summary_view).

### CUR Proxy System

The framework supports both CUR 1.0 and CUR 2.0 formats through a compatibility layer:
- Dashboards can be built for either CUR version
- `cid-cmd create-cur-proxy` creates an Athena view that translates between CUR versions
- Cost allocation tags and categories must be explicitly added to the proxy view

## Common Commands

### Installation & Setup

```bash
# Install from source
pip install ./

# Install from PyPI
pip install --upgrade cid-cmd
```

### Dashboard Management

```bash
# Deploy a dashboard (interactive)
cid-cmd deploy

# Update existing dashboard
cid-cmd update

# Force update dashboard and dependencies (overwrites customizations)
cid-cmd update --force --recursive

# Show dashboard status
cid-cmd status

# Delete dashboard and unused dependencies
cid-cmd delete

# Share QuickSight resources
cid-cmd share
```

### Initialization Commands

```bash
# Initialize QuickSight Enterprise Edition
cid-cmd init-qs

# Initialize CUR table and crawler
cid-cmd init-cur

# Create account mapping view
cid-cmd map

# Create CUR proxy for version compatibility
cid-cmd create-cur-proxy -vv \
  --cur-version '2' \
  --cur-table-name 'mycur1' \
  --athena-workgroup 'primary'
```

### Export & Import

```bash
# Export customized dashboard from account A
cid-cmd export

# Deploy exported dashboard to account B
cid-cmd deploy --resources ./mydashboard.yaml
```

### Debugging

```bash
# Run with debug logging
cid-cmd -vv [command]
```

Debug logs are written to `cid.log` in the current directory.

## Testing

### Python Unit Tests

```bash
# Run Python unit tests
python -m pytest cid/test/python/
```

Test files in `cid/test/python/`:
- `test_csv2view.py` - CSV to Athena view conversion
- `test_isolated_parameters.py` - Parameter isolation
- `test_merge.py` - Object merging utilities

### BATS Integration Tests

```bash
# Install BATS
sudo apt-get install -y bats

# Run BATS tests for specific dashboard
bats cid/test/bats/10-deploy-update-delete/cudos.bats
```

BATS tests perform end-to-end deployment, update, and deletion of dashboards in AWS.

## Code Quality & Security

### Linting

```bash
# Run pylint (minimum score: 7.50)
pylint ./cid/

# Configuration in .pylintrc
# - Max line length: 240
# - Disabled: W1203 (logging-fstring-interpolation), W0511 (fixme)
```

### Security Scanning

```bash
# Run Bandit security scan
bandit -r .

# Configuration in .bandit
# - Excludes: bump-release.py, build/, .venv/
# - Skips: B101, B608

# Run pip-audit for dependency vulnerabilities
pip-audit
```

### CloudFormation Validation

```bash
# Install tools
pip install cfn-lint
gem install cfn-nag

# Lint CloudFormation templates
cfn-lint ./cfn-templates/cid-cfn.yml

# Security scan CloudFormation templates
cfn_nag_scan --input-path ./cfn-templates/cid-cfn.yml
```

### Terraform Validation

```bash
# Install checkov
pip install -U checkov

# Scan Terraform modules
checkov --directory ./terraform-modules
```

## Development Workflow

### Adding a New Dashboard

1. Create dashboard directory in `dashboards/[dashboard-name]/`
2. Create `[dashboard-name].yaml` with dashboard metadata and dependencies
3. Create `[dashboard-name]-definition.yaml` with QuickSight dashboard definition
4. Add datasets as JSON files in `cid/builtin/core/data/datasets/[dashboard-name]/`
5. Add Athena views as SQL files (referenced in dashboard YAML)
6. Register in `dashboards/catalog.yaml`
7. Test deployment: `cid-cmd deploy` and select new dashboard

### Modifying AWS Service Helpers

Helper modules in `cid/helpers/` provide abstractions for AWS services:
- Inherit from or use `CidBase` class for AWS session management
- Use boto3 clients accessed via helper classes
- Handle pagination and error handling consistently
- Log operations for debugging

### Plugin Development

To create a custom plugin:
1. Create Python package with `data/` subdirectory
2. Add YAML/JSON files defining dashboards, datasets, views
3. Register plugin in setup.cfg under `[options.entry_points]` → `cid.plugins`
4. Plugin resources are auto-loaded by `cid.plugin.Plugin` class

## Key Files Reference

- **setup.cfg** - Package metadata, dependencies, entry points
- **requirements.txt** - Core dependencies (boto3, Click, PyYAML, etc.)
- **cid/_version.py** - Version string
- **cid/base.py** - Base class for AWS session/client management
- **cid/utils.py** - Utility functions for parameters, printing, merging
- **cid/exceptions.py** - Custom exceptions (CidError, CidCritical)
- **cfn-templates/cid-cfn.yml** - Main CloudFormation template for Lambda-based deployment
- **cfn-templates/cid-admin-policies.yaml** - IAM policies for CID administrators

## CloudFormation Deployment

The framework can be deployed via CloudFormation using `cfn-templates/cid-cfn.yml`:
- Creates Lambda function running cid-cmd
- Supports custom resources for dashboard management
- Lambda layer with dependencies published to S3
- Test with: `bats cfn-templates/cid-cfn.tests.bats`

## Important Conventions

1. **AWS Region Consistency** - Deploy data collection in same region as QuickSight to avoid cross-region charges
2. **Parameter Persistence** - Commands save parameters for reuse; shown in logs as "Next time you can use following command"
3. **Resource Naming** - QuickSight resources follow naming pattern: `[dashboard-id]-[resource-type]`
4. **Version Compatibility** - Support Python 3.9-3.12 (tested in CI)
5. **CUR Format Awareness** - Always verify CUR version (1 vs 2) when working with datasets and views

## CI/CD

GitHub Actions workflows in `.github/workflows/`:
- **tests.yml** - Runs BATS tests on Python 3.9-3.12, Ubuntu/macOS
- **security-scan.yml** - Bandit, pip-audit, pylint, cfn-nag, checkov
- **python-publish.yml** - Publishes to PyPI on releases
- **codeql-analysis.yml** - CodeQL security analysis

Tests run against AWS using OIDC role assumption (requires AWS_ROLE secret).
