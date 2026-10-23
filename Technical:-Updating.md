Updating is exclusive to Unix systems (macOS, Linux).
## Prerequisites
- Install packwiz from their repositories, then add to shell path.
- Clone the repository using `git clone`.
## Steps
1. Change to root directory of repository.
2. Run shell script executable to update mods: `scripts/update.sh`
3. Run shell script executable to migrate loaders: `scripts/migrate.sh --fabric-version <VERSION> --quilt-version <VERSION>` (`--fabric-version` and `--quilt-version` are optional arguments.)