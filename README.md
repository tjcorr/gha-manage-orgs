# gha-manage-orgs

A series of composite actions to simplifiy the management of GitHub Enterprise Organizations.

## add-users

Adds users to an existing GitHub organization.

### Inputs

#### `admin-pat`

**Required** A personal access token with `[admin:org]` scope.

#### `org`

**Required** The name of the organization to invite users to.

#### `users`

**Required** A comma separated list of github handles who should be made admins of the organization (e.g. `tjcorr` or `tjcorr,otherhandle`).

#### `team-names`

A comma separated list of team slugs to invite the user to (e.g. `myteam` or `myteam,otheteam`).

## Example usage

```
- name: Invite users
  uses: tjcorr/gha-manage-orgs/add-users@main
  with:
    admin-pat: ${{ secrets.ADMIN_PAT }}
    org: "myuniqueorg"
    users: "tjcorr,otherhandle"
```


## create-org

Creates a new GitHub Enterprise Organization.

### Inputs

#### `token`

**Required** A GitHub token with permission to create organizations in the enterprise:

- A personal access token (classic) for an enterprise owner with the `admin:enterprise` scope.
- An enterprise installation access token for a GitHub App with **Enterprise organizations: write** permission. The app must be installed on the target enterprise. Enterprise-installed GitHub Apps are currently in [public preview](https://docs.github.com/en/enterprise-cloud@latest/apps/using-github-apps/installing-a-github-app-on-your-enterprise).

#### `billing-email`

**Required** The billing email address for the organization.

#### `enterprise`

**Required** The slug of the enterprise to create the organization in.

#### `org`

**Required** The name of the organization to create (this must be globally unique).

#### `display-name`

The display name of the organization. Defaults to the organization slug (`org`) when omitted or empty.

#### `admin`

**Required** A comma separated list of github handles who should be made admins of the organization (e.g. `tjcorr` or `tjcorr,otherhandle`).

## Example usage

```
- name: Create temporary organization
  uses: tjcorr/gha-manage-orgs/create-org@main
  with:
    token: ${{ steps.app-token.outputs.token }}
    billing-email: "billing@example.com"
    enterprise: "myenterprise"
    org: "myuniqueorg"
    display-name: "My Organization"
    admin: ${{ github.actor }}
```

## create-team

Create a team in a GitHub organization.

### Inputs

#### `admin-pat`

**Required** A personal access token with `[admin:org]` scope.

#### `org`

**Required** The name of the organization to invite users to.

#### `name`

**Required** The name of the team to create.

#### `visibility`

'The visibility of the team (secret or closed). Default value is closed.'

## Example usage

```
- name: Create team
  uses: tjcorr/gha-manage-orgs/create-team@main
  with:
    admin-pat: ${{ secrets.ADMIN_PAT }}
    org: "myuniqueorg"
    team-name: "MyTeam"
```


## delete-org

Deletes an existing GitHub Enterprise Organization along with all contents.

>**Warning**
>:warning: All resources within the organization will be PERMANENTLY DELETED and are not recoverable. :warning:

### Inputs

#### `admin-pat`

**Required** A personal access token with `admin:org` scope.

#### `org`

**Required** The name of the organization to delete.

## Example usage

```
- name: Delete temporary organization
  uses: tjcorr/gha-manage-orgs/delete-org@main
  with:
    admin-pat: ${{ secrets.ADMIN_PAT }}
    org: "myuniqueorg"
```
