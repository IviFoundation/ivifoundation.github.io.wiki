# Troubleshooting build issues

## Fixing issues with the Gemfile in the CI

Most likely, if the CI is failing when restoring Gems, you updated the Gemfile and forgot to update `Gemfile.lock`. To update the lock file, **delete** it from disk and run the server script again. It will automatically regenerate the lock file.

```powershell
.\scripts\serve.ps1
```

If you find other errors such as:

```text
Your bundle only supports platforms ["x86_64-linux-musl"] but your local
platform is x86_64-linux. Add the current platform to the lockfile with
`bundle lock --add-platform x86_64-linux` and try again.
Error: The process '/opt/hostedtoolcache/Ruby/3.1.4/x64/bin/bundle' failed with exit code 16
```

Run this command while the `.\scripts\serve.ps1` script is running (and so the container is still running):

```powershell
docker exec -it ivi-foundation-website bundle lock --add-platform x86_64-linux
```