Welcome to the terraform-github-org wiki!

To import a repo as an admin:
`terraform import module.rake.github_repository.repository "rake"`

set the token:
```
provider "github" {
  token        = "ENTERYOURTOKENHERE"
  organization = "actionshub"
}
```