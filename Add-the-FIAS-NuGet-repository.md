The School has a private NuGet repository for packages that can be added to your projects. Follow these instructions to add the repository.

# Create an access token

GitHub requires authentication using Personal Access tokens to connect to the repository. See [Create a Personal Access Token](https://github.com/Frederick-Irwin-Anglican-School/Help/wiki/Create-a-Personal-Access-Token-(classic)) for more details. **Your token will need `package:read` permissions**.

# Option 1: Replace your default `nuget.config`

A copy of the modified `nuget.config` file is available [here](https://gist.github.com/FIASJason/89342056b492c891d22c15ada3ab64e5) if you prefer not to modify the file manually. Remember to update the GitHub username and password tokens.

# Option 2: Update your existing configuration

1. Open the file `%appdata%\NuGet\nuget.config`. The full path will be `c:\users\username\appdata\roaming\NuGet\nuget.config`.
2. Add the following element to the `<packageSources>` segment:

    <add key="FIAS" value="https://nuget.pkg.github.com/Frederick-Irwin-Anglican-School/index.json" />

3. Insert the following sections underneath the existing `<packageSources>` segment:

```xml
<packageSources>
  <clear />
  <add key="github" value="https://nuget.pkg.github.com/Frederick-Irwin-Anglican-School/index.json" />
</packageSources>
<packageSourceCredentials>
  <github>
    <add key="Username" value="yourgithubusername" />
    <add key="ClearTextPassword" value="yourtokenvalue" />
  </github>
</packageSourceCredentials>
```

(Replace `yourgithubusername` and `yourtokenvalue` with their respective values). If you have set an Environment Variable containing your token value, you can use your variable names here.

4. Add the following elements above the `</configuration>` tag to configure the repositories to search:

```xml
<packageSourceMapping>
  <packageSource key="FIAS">
    <package pattern="Fias.*" />
  </packageSource>
  <packageSource key="nuget.org">
    <package pattern="*"/>
  </packageSource>
  <packageSource key="Microsoft Visual Studio Offline Packages">
    <package pattern="*"/>
  </packageSource>
</packageSourceMapping>
```

This will locate packages named `FIAS.*` to the FIAS repository, and all other packages will be located from the usual sources.

5. Save the file. You will now have access to the FIAS NuGet repository as well as the full suite of packages available from [NuGet.org](https://nuget.org).