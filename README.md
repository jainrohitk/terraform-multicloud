# Terraform Multicloud Learning Lab

A hands-on Terraform learning repository combining Azure infrastructure examples,
AWS and Google Cloud provider configurations, core and advanced study guides,
and interactive quizzes.

This is a collection of **independent learning configurations**, not a single
multicloud deployment or a production-ready platform. AWS and GCP currently
configure providers only; the runnable infrastructure examples are in Azure.
The `prod` lab is a second learning environment, not a hardened production setup.

## Contents

- [Repository map](#repository-map)
- [Learning path and knowledge index](#learning-path-and-knowledge-index)
- [Prerequisites and Terraform versions](#prerequisites-and-terraform-versions)
- [Cloud examples and authentication](#cloud-examples-and-authentication)
- [Quick start: Azure dev lab](#quick-start-azure-dev-lab)
- [Modules, environments, and state](#modules-environments-and-state)
- [Validation and mocked tests](#validation-and-mocked-tests)
- [Interactive quizzes and reference materials](#interactive-quizzes-and-reference-materials)
- [Safe Terraform workflow](#safe-terraform-workflow)
- [Secrets, Git, and remote uploads](#secrets-git-and-remote-uploads)
- [Scope and contributing](#scope-and-contributing)

## Repository map

| Path | Purpose |
|---|---|
| [aws/provider.tf](./aws/provider.tf) | AWS provider setup in `us-east-1`; no resources declared |
| [gcp/provider.tf](./gcp/provider.tf) | Google provider, required project ID, and configurable region; no resources declared |
| [azure/main.tf](./azure/main.tf) | Original resource-group examples, tags, an input variable, and an output |
| [azure/provider.tf](./azure/provider.tf) | Original Azure service-principal configuration and sensitive secret input |
| [azure/remove-from-state.tf](./azure/remove-from-state.tf) | Declarative state removal with `destroy = false` |
| [azure/ansible.tf.example](./azure/ansible.tf.example) | Incomplete AWS/Ansible illustration; not loaded by Terraform |
| [azure/learning-examples/README.md](./azure/learning-examples/README.md) | Detailed Azure lab instructions, exercises, migration notes, and cleanup |
| [azure/learning-examples/dev](./azure/learning-examples/dev/) | Independent dev root module, example values, and mocked tests |
| [azure/learning-examples/prod](./azure/learning-examples/prod/) | Independent prod learning root with separate names, network, and state |
| [azure/learning-examples/modules/lab](./azure/learning-examples/modules/lab/) | Shared resource-group, VNet, subnet, and optional private NIC module |
| [docs/module_1_basics.html](./docs/module_1_basics.html) | Browser-based core fundamentals and workflow guide |
| [docs/advanced-topics/TERRAFORM_ADVANCED_TOPICS.md](./docs/advanced-topics/TERRAFORM_ADVANCED_TOPICS.md) | Advanced concepts, HCL examples, and interview preparation |
| [docs/null-expressions/README.md](./docs/null-expressions/README.md) | Four focused examples of `null`, defaults, and optional attributes |
| [quizzes](./quizzes/) | Basic, intermediate, and advanced interactive HTML quizzes |
| [quizzes/generation-prompt.md](./quizzes/generation-prompt.md) | Quiz-authoring requirements; not a runtime dependency |
| [terraform-quiz-reference-guide.md](./terraform-quiz-reference-guide.md) | Topic-to-official-documentation index for the 100-question basic quiz |
| [terraform-cheat-sheet.pdf](./terraform-cheat-sheet.pdf) | Companion PDF cheat sheet |
| [Quiz-Ref-dcos.pdf](./Quiz-Ref-dcos.pdf) | Companion quiz-reference PDF |
| [.gitignore](./.gitignore), [.terraformignore](./.terraformignore) | Local Git and remote-upload exclusions |

## Learning path and knowledge index

1. Start with the [core fundamentals guide](./docs/module_1_basics.html):
   HCL syntax, provider configuration, resources, variables, outputs, and the
   `init` / `plan` / `apply` workflow.
2. Use the [basic quiz](./quizzes/Basic-Quiz-1.html) and
   [reference guide](./terraform-quiz-reference-guide.md) to identify gaps.
3. Run the [Azure dev lab](./azure/learning-examples/dev/) to practice modules,
   typed inputs, dependencies, keyed resources, outputs, and separate state.
4. Work through the [null guide](./docs/null-expressions/README.md) in isolated
   scratch directories. Examples 2-4 require no cloud provider or credentials.
5. Study the [advanced guide](./docs/advanced-topics/TERRAFORM_ADVANCED_TOPICS.md),
   then use the intermediate and advanced quizzes for focused review.

The guides cover more than the deployed examples. The following index separates
hands-on implementations from study-only topics:

| Knowledge area | Coverage and starting point |
|---|---|
| Core workflow and HCL | [Core guide](./docs/module_1_basics.html): blocks, arguments, labels, formatting, validation, plans, saved plans, and outputs |
| Providers and authentication | [Core guide](./docs/module_1_basics.html) and cloud configurations: provider sources, CLI versus provider requirements, aliases, credentials, and OIDC concepts |
| Variables and module contracts | [Lab module inputs](./azure/learning-examples/modules/lab/variables.tf): types, validation, `nullable`, locals, interpolation, and merged tags; guides also cover precedence and sensitive values |
| Expressions and collections | [Advanced guide](./docs/advanced-topics/TERRAFORM_ADVANCED_TOPICS.md): operators, conditionals, functions, `for`, filtering, grouping, and nested transformations |
| Null and optional values | [Null guide](./docs/null-expressions/README.md): omission versus empty values, defaults, `nullable`, `coalesce`, optional object attributes, and null versus unknown |
| Resource identity and iteration | [Lab resources](./azure/learning-examples/modules/lab/main.tf): keyed subnet `for_each`, optional NIC `count`, and a NIC `moved` block; advanced guide explains address stability and migration |
| Outputs and splats | [Lab outputs](./azure/learning-examples/modules/lab/outputs.tf): keyed subnet ID object and NIC `[*]` tuples, re-exported by each root |
| Dependencies and lifecycle | Lab demonstrates implicit dependencies; [advanced guide](./docs/advanced-topics/TERRAFORM_ADVANCED_TOPICS.md) covers `depends_on`, provider selection, replacement rules, preconditions, and postconditions |
| Dynamic blocks and provisioners | [Advanced guide](./docs/advanced-topics/TERRAFORM_ADVANCED_TOPICS.md): nested-block generation versus resource iteration, splats, `terraform_data`, and last-resort provisioner risks |
| State and refactoring | [Lab guide](./azure/learning-examples/README.md) and [advanced guide](./docs/advanced-topics/TERRAFORM_ADVANCED_TOPICS.md): root/state boundaries, backends, locking, imports, moves, state recovery, drift, and remote-state communication |
| Environment architecture | Dev/prod labs demonstrate separate roots; [advanced guide](./docs/advanced-topics/TERRAFORM_ADVANCED_TOPICS.md) discusses workspaces, account isolation, backend segregation, and API parallelism |
| Automation, governance, and testing | [Mocked tests](./azure/learning-examples/dev/tests/lab.tftest.hcl) are implemented; CI/CD, HCP Terraform/Enterprise, Sentinel, OPA, scanners, and Terratest are study topics, not configured integrations |
| CLI reference and exam review | [Quiz reference guide](./terraform-quiz-reference-guide.md): state commands, workspaces, console, graph, refresh-only mode, version constraints, and automation flags |

## Prerequisites and Terraform versions

- Install the [Terraform CLI](https://developer.hashicorp.com/terraform/install).
  **Terraform 1.7+ is the practical baseline for all current configurations and
  the mocked tests.**
- Use Git and a browser for the repository and HTML learning materials.
- The commands below use PowerShell and assume the repository root as the
  starting directory.
- Provider initialization requires access to the Terraform Registry. Real cloud
  plans and deployments require appropriate credentials, permissions, quotas,
  and regional availability. Cloud CLI tools are needed only for the
  authentication method you choose.

| Configuration or feature | Version requirement |
|---|---|
| AWS/GCP and original Azure declared CLI constraint | `>= 1.1.0` |
| Original Azure configuration in practice | `>= 1.7.0`, because its loaded `removed` block requires Terraform 1.7+ |
| Dev/prod roots and shared module | `>= 1.2.0` |
| All null-guide examples | `>= 1.3.0` for optional object attribute defaults |
| Advanced guide's `terraform_data` example | `>= 1.4.0` |
| Declarative `import` blocks discussed in the guide | `>= 1.5.0` |
| Dev mocked provider tests | `>= 1.7.0` |

Azure examples constrain AzureRM to `~> 3.0.2` (3.0.x, below 3.1.0), not to all
3.x releases. AWS and Google configurations declare no provider version
constraint. Provider lock files record selected versions and checksums;
`required_version` constrains the Terraform CLI, not provider versions.

## Cloud examples and authentication

Terraform loads **all `.tf` files in its working directory together**, but does
not automatically load child directories. Choose a root configuration and run
commands there; there is no runnable Terraform configuration at the repository root.

### Azure learning labs: recommended starting point

The [dev](./azure/learning-examples/dev/) and
[prod](./azure/learning-examples/prod/) roots read AzureRM's `ARM_*` environment
variables directly. Set them in the same PowerShell terminal used for Terraform:

```powershell
$env:ARM_CLIENT_ID       = "<service-principal-client-id>"
$env:ARM_TENANT_ID       = "<tenant-id>"
$env:ARM_SUBSCRIPTION_ID = "<subscription-id>"
$secret = Read-Host "Service principal secret" -AsSecureString
$env:ARM_CLIENT_SECRET = [System.Net.NetworkCredential]::new("", $secret).Password
Remove-Variable secret
```

Alternatively, use `az login` with the intended subscription and remove conflicting
service-principal environment settings. The labs do not use the parent
configuration's `azure_client_secret` variable.

### Original Azure resource-group examples

The parent [Azure configuration](./azure/) creates four resource groups in
`westus2`: two basic groups, a group labeled `existing`, and a tagged group whose
name comes from `resource_group_name`. A resource label such as `existing` does
**not** import or discover an existing Azure object.

[The provider](./azure/provider.tf) contains fixed client, tenant, and subscription
identifiers. Replace them with your intended account identifiers before using
this configuration. Enter a fresh secret at Terraform's sensitive variable prompt,
or supply `TF_VAR_azure_client_secret` securely in the current process; never put
the secret in source or a values file.

[The removal example](./azure/remove-from-state.tf) forgets
`azurerm_resource_group.rg_sp_2` on apply without deleting the cloud resource
(`destroy = false`). It is relevant only if that address exists in this root's
state. The corresponding resource declaration is commented out. Review the
state and plan carefully: an unmanaged resource remains in Azure and can still
incur costs.

[The Ansible example](./azure/ansible.tf.example) is incomplete, uses AWS concepts,
and is intentionally excluded from the Azure configuration by its `.tf.example`
extension. Do not rename it to `.tf` and expect a working deployment.

### AWS provider-only example

[AWS setup](./aws/provider.tf) uses `us-east-1`. Supply `AWS_ACCESS_KEY_ID` and
`AWS_SECRET_ACCESS_KEY` securely, plus `AWS_SESSION_TOKEN` for temporary
credentials, or use a supported AWS credential-chain method.
Run `terraform init` and `terraform validate` inside [aws](./aws/).
There are no AWS resources to create.

### Google Cloud provider-only example

[GCP setup](./gcp/provider.tf) requires `gcp_project_id`; provide it at the prompt
or through `TF_VAR_gcp_project_id`. The optional `gcp_region` input defaults to
`us-central1`. Set `GOOGLE_APPLICATION_CREDENTIALS` to an external service-account
JSON key file if using that method; never commit the key.
Run `terraform init` and `terraform validate` inside [gcp](./gcp/).
There are no GCP resources to create.

## Quick start: Azure dev lab

After setting authentication, run from the repository root:

```powershell
Set-Location ".\azure\learning-examples\dev"
Copy-Item -LiteralPath ".\terraform.tfvars.example" -Destination ".\terraform.tfvars"
terraform init
terraform fmt -check
terraform validate
terraform plan -out="lab.tfplan"
terraform show "lab.tfplan"
```

Copy the example values only if you do not already have a local values file.
Initialization downloads providers and configures the backend. Validation checks
the configuration; planning proposes changes but does not deploy the proposed
resources.

Review the account, region, names, and actions. Only when ready to create real
Azure resources:

```powershell
terraform apply "lab.tfplan"
terraform output
terraform state list
```

**Applying a saved plan does not prompt for confirmation again.** This deployment
creates a resource group, a VNet, and two subnets. Setting `enable_nic = true` in
your local values file adds one unattached, dynamically addressed private NIC.
There is no VM, OS disk, public IP, SSH key, or public endpoint.

Cleanup must be planned and applied in every environment you deployed:

```powershell
terraform plan -destroy -out="cleanup.tfplan"
terraform show "cleanup.tfplan"
terraform apply "cleanup.tfplan"
if (Test-Path Env:\ARM_CLIENT_SECRET) {
  Remove-Item Env:\ARM_CLIENT_SECRET
}
```

The final apply executes deletions immediately. Keep state until cleanup succeeds.
Never put unrelated resources in lab resource groups: deleting a group can delete
its contents, including objects not managed by the current state. The labs enable
provider protection against deleting non-empty groups, but plan review is still
essential. See the [lab guide](./azure/learning-examples/README.md) for exercises,
remote-state migration, and earlier VM-example migration warnings.

## Modules, environments, and state

| Setting | Dev | Prod learning environment |
|---|---|---|
| Name prefix | `tf-learning-dev` | `tf-learning-prod` |
| Default location | `westus2` | `westus2` |
| VNet range | `10.10.0.0/16` | `10.20.0.0/16` |
| `app` subnet | `10.10.1.0/24` | `10.20.1.0/24` |
| `data` subnet | `10.10.2.0/24` | `10.20.2.0/24` |
| Optional NIC | Disabled by default | Disabled by default |
| Local backend path | `terraform.tfstate` in dev | `terraform.tfstate` in prod |

Each root explicitly passes its AzureRM provider to the
[shared module](./azure/learning-examples/modules/lab/). The module validates
environment and IPv4 CIDR inputs, requires an `app` subnet, and merges caller tags
with non-overridable lab identity tags. CIDR validation does not enforce subnet
containment or non-overlap; check those when editing inputs.

The child module has no separate state. Its resources live in the calling root's
state at addresses such as `module.lab.azurerm_subnet.lab["app"]`.
Both roots export `resource_group_name`, `subnet_ids`, `nic_ids`, and
`nic_private_ips`. NIC outputs are empty tuples when disabled.

Run prod commands from its own directory and initialize it independently. It
does not adopt dev's resources, and neither lab reuses the parent Azure state.
Do not copy state between environments. Directory names do not select Azure
accounts or permissions automatically. For a future remote backend, use distinct
keys and migrate each root independently with `terraform init -migrate-state`.

## Validation and mocked tests

For a chosen root, initialize before validating:

```powershell
terraform init
terraform fmt -check
terraform validate
```

From [dev](./azure/learning-examples/dev/), use Terraform 1.7+ for:

```powershell
terraform test
```

[The test file](./azure/learning-examples/dev/tests/lab.tftest.hcl) uses a mocked
Azure provider and plan-only runs. It checks the dev resource-group name, stable
`app`/`data` subnet keys, no NIC by default, exactly one NIC when enabled, and
rejection of an invalid environment. Tests require the provider to be installed,
but do not contact Azure or deploy infrastructure. They verify Terraform wiring,
not Azure permissions, quotas, or service-side behavior.

There is no repository-wide CI pipeline or configured documentation test suite.
Validation and tests must be run in the appropriate root, not against every
learning snippet as one combined configuration.

## Interactive quizzes and reference materials

**The interactive quizzes work only in a web browser with JavaScript enabled.**
Download or clone the repository and open the HTML files in a browser such as
Edge, Chrome, Firefox, or Safari; no application build or server is required.
GitHub's file viewer and editor text previews do not run the quizzes.

| Quiz | Questions | Structure |
|---|---|---|
| [Basic Quiz 1](./quizzes/Basic-Quiz-1.html) | 100 | Two parts of 50; foundational review |
| [Intermediate Quiz 1](./quizzes/Intermediate-Quiz-1.html) | 90 | Three parts of 30; intermediate practice |
| [Intermediate Quiz 2](./quizzes/Intermediate-Quiz-2.html) | 60 | Two parts of 30; deeper explanations and documentation links |
| [Advanced Quiz 1](./quizzes/Advanced-quiz-1.html) | 50 | Two parts of 25; architecture, refactoring, state, plugins, and enterprise topics |

The quizzes provide question-jump grids, answer feedback, live scoring,
incorrect-answer review, part results, and reset controls. Progress is stored in
browser local storage, not synced to a server. Use the same browser and file
location to resume; storage availability depends on browser settings, and clearing
site data removes progress. The advanced quiz also offers a 45-minute exam mode.

Some HTML materials load fonts, icons, or Tailwind CSS from external CDNs, so
full styling requires internet access. Official documentation links also require
connectivity; these pages are not guaranteed fully offline artifacts.

Use the [quiz reference guide](./terraform-quiz-reference-guide.md) for
question-range-based follow-up reading. The
[cheat sheet](./terraform-cheat-sheet.pdf) and
[quiz-reference PDF](./Quiz-Ref-dcos.pdf) are additional downloadable companions.
Treat quiz answers and illustrative snippets as learning aids; consult official
documentation for behavior specific to your CLI and provider versions.

## Safe Terraform workflow

| Command | Purpose and caution |
|---|---|
| `terraform init` | Install dependencies and initialize the selected backend |
| `terraform fmt -check` | Check formatting without rewriting files |
| `terraform validate` | Check configuration consistency; not proof a cloud deployment will succeed |
| `terraform plan -out="lab.tfplan"` | Save a proposed change set; protect the plan as sensitive data |
| `terraform show "lab.tfplan"` | Review the saved plan before applying |
| `terraform apply "lab.tfplan"` | Execute that saved plan without another confirmation prompt |
| `terraform output` | Inspect root outputs after deployment |
| `terraform state list` | Inspect managed resource addresses |
| `terraform console` | Explore expressions without deploying infrastructure |
| `terraform plan -destroy` | Review proposed deletions; this command alone does not destroy resources |

- Generate a fresh plan after configuration or input changes; discard obsolete plans.
- Prefer ordinary references for dependencies and stable keys for named instances.
- Use reviewed `moved` blocks for address refactoring. Importing, moving, or
  forgetting state bindings is not the same as creating, renaming, or deleting
  cloud objects.
- Back up and protect state before state-changing experiments. Never force-unlock
  an active run or use state manipulation to bypass an unexplained plan.
- Do not experiment with deletion, replacement, or state operations on production.
  Resource-group cleanup can have a wider blast radius than individual resources.
- Guide snippets are independent examples; copy them only into isolated roots
  with their own providers, variables, and state.

## Secrets, Git, and remote uploads

Never commit credentials, service-account keys, private keys, state, saved plans,
or secret-bearing values. A Terraform `sensitive` flag hides normal CLI display;
it does not encrypt or remove values from state and plan files. Secure those
artifacts and use fresh credentials if an existing secret has been exposed.

[.gitignore](./.gitignore) excludes local Terraform provider data, state,
`.tfvars` / `.tfvars.json`, saved plans, crash logs, and `.out` files.
Track safe `.tfvars.example` templates and root `.terraform.lock.hcl` files.
Ignore rules are not a security scanner, do not untrack already committed files,
and do not cover every credential-file format: keep credential files outside the
repository.

### Remote upload exclusions

[.terraformignore](./.terraformignore) excludes Git metadata, local Terraform
data (except downloaded modules), state, saved plans, logs, and local variable
values from CLI-driven uploads to HCP Terraform. Configuration files, provider
lock files, and `terraform.tfvars.example` files remain included. Supply remote
variable values through HCP Terraform.

Terraform reads this file only at the upload configuration root. If you run from
a cloud or environment subdirectory, place a copy at that upload root. This file
does not affect local Terraform runs or replace [.gitignore](./.gitignore).
The repository does not currently configure an HCP Terraform workspace or remote
backend for the labs.

## Scope and contributing

Keep runnable examples separate from study snippets and preserve independent
environment state. When changing infrastructure examples, update their nearby
documentation, run formatting and validation in the affected root, and add or
update focused mocked tests for changed behavior. Do not apply cloud changes
merely to edit documentation.

Useful official entry points:

- [Terraform language](https://developer.hashicorp.com/terraform/language)
- [Terraform CLI](https://developer.hashicorp.com/terraform/cli)
- [Provider registry](https://registry.terraform.io/)
- [AzureRM provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Google provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)

Provider links default to current documentation; select the version matching
your configuration and lock file when following resource-specific instructions.
