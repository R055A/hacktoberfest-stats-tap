# GitHub Hacktoberfest Statistics Orchestration

ETL pipeline orchestration for statistical analysis of Hacktoberfest contributions to GitHub
* Regularly between `YYYY-09-30-10:00:00` and `YYYY-11-01-14:00:00` UTC for
  * created PRs
  * accepted PRs
* Accepted PRs are
  * valid
  * between `YYYY-09-30-10:00:00` and `YYYY-11-01-14:00:00` UTC
  * either
    * merged, or
    * open and labeled with `hacktoberfest-accepted`
* Valid PRs are
  * to repositories with the `hacktoberfest` topic or have the `hacktoberfest-accepted` label 
  * created between `YYYY-09-30-10:00:00` and `YYYY-11-01-14:00:00` UTC
  * not be labeled either `spam` or `invalid` if not labelled `hacktoberfest-accepted`
  * not be a draft PR
* Excludes PR review acceptance criteria on assumption of being approved if all code owners accept
* Does not account for PR disqualification aside for PR labels `spam` and `invalid`
* Assumes included repositories meet other requirements to be valid for Hacktoberfest
  * includes fork repos, owned by PR creators or not, assuming they meet acceptance criteria
  * accepted PR data for repos removed following API-fetching remain included in the statistics

## Instructions

* For `i` in `{1,...,4}`, create a [repository Action](../../settings/secrets/actions/new) named `GH_TOKEN_<i>` using a unique [personal access token](https://github.com/settings/personal-access-tokens/new) with:
  * `Public repositories`
  * _note: `i` must match the job matrix in `.github/workflows/sync_parallel_step.yml`_
* Create a [repository Action](../../settings/secrets/actions/new) named `REPO_NAME` using the `<owner/repository>` name the source code is hosted in.
* Create a [repository Action](../../settings/secrets/actions/new) named `REPO_TOKEN` using a [personal access token](https://github.com/settings/personal-access-tokens/new) with:
  * the `Resource owner` matching the `owner` in the `<owner/repository>` name set to the `REPO_NAME` action
  * `Only select repositories`:
    * the repository matching the `<owner/repository>` name set to `REPO_NAME`
  * `Add permissions`:
    * `Contents`:
      * `Read and write`
* Create a [repository Action](../../settings/secrets/actions/new) named `KEY` using a base64-encoded random key 🔑:
    ```python
    base64.urlsafe_b64encode(key=os.urandom(32)).decode()
    ```

## Examples

![](files/2025/2025_prs.png)

![](files/2025/2025_languages.png)
