Shell scripts are rather powerful tools for automating boring tasks, which is why they are included in this repository. It serves as a way to help developers do tasks (that would usually take a long time) efficiently.

Unix systems (e.g. macOS, Linux) support them natively by default. If your operating system does not include one (e.g. Windows), you will need to install additional tools. Support is not provided for systems that do not support bash scripts natively.

### Prerequisites

In order to run these included scripts, preparation is required. The steps for that are shown below:

- Install packwiz from their repositories, then add it to shell path.
- Clone the repository using git.
- Change to root directory of repository.

## Building the modpack

Building allows you to get the modpack from the latest commit. You may install the modpack this way, if you're willing to risk instability. (I mean it. Don't complain if your game starts crashing.)

You can build the modpack by running shell script executable: `scripts/export.sh`. If this is your first time, it will take a very long time, depending on your connection. For comparison, running the script for the first time will usually take a few minutes or more, subsequent runs will usually take a few seconds or less.

## Updating mods

Updating mods using this method will update all mods to the latest version without prompting for requests. It's best to take precautions when using the modpack after, even though it usually wouldn't cause problems.

You can update the mods inside the modpack by running shell script executable: `scripts/update.sh`.

## Migrating loaders

Migrating loaders using this method will update all loaders to the latest version (except Fabric and Quilt) without prompting for requests. Don't do this unless you know what you are doing, the modpack will straight-up crash on some occasions.

You can migrate loaders to the latest version by running shell script executable: `scripts/migrate.sh`. To update Fabric and Quilt versions, add arguments `--fabric-version <VERSION>` and `--quilt-version <VERSION>` respectively.