# terraform-cloudflare-lz-pages-project

One Pages project, its custom domains and their CNAMEs.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `pages` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "pages_project" {
  source  = "CloudflareLandingZone/lz-pages-project/cloudflare"
  version = "~> 1.0"

  account_id        = "0123456789abcdef0123456789abcdef"
  name              = "example-site"
  production_branch = "main"

  # git_source is left unset: a Direct Upload project needs no Git app
  # installed, so nothing outside the plan has to exist.

  # A plain variable and a binding, so the null-for-empty mapping and the
  # binding name checks are exercised.
  deployment_configs = {
    production = {
      compatibility_date = "2025-01-01"
      env_vars = {
        SITE_ENV = "production"
      }
      kv_namespaces = {
        CONFIG = "0123456789abcdef0123456789abcdee"
      }
    }
  }

  # A zone_id, so the domain's CNAME is planned as well as the domain itself.
  custom_domains = [
    {
      hostname = "www.example.com"
      zone_id  = "0123456789abcdef0123456789abcded"
    },
  ]
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
