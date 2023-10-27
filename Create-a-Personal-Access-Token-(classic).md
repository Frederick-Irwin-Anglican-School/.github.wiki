GitHub Personal Access Tokens (classic) (PATs) are required to access or publish NuGet packages within the Organisation.

**Personal Access Tokens grant access to GitHub without a password. Do not share them or commit them to your repo! Store your token in a password manager for increased security.**

# Create a new token
1. Go to https://github.com/settings/tokens, or click on your profile and select `Settings `▶️  `Developer Settings` ▶️ `Personal access tokens` ▶️ `Tokens (classic)`.
2. Click on `Generate new token` ▶️ `Generate new token (classic)`.
3. In the `Name` field, enter a description for the token. _Be descriptive_; you can have many tokens and want to ensure you're using the correct one.
4. Set the expiration to `90 days`.
5. Set the scope (access permissions) for your token. For example, if you are creating a token to publish NuGet packages, your token needs `write:packages` permission.
6. Click `Generate token`.
7. Copy your token. **If you lose your token, you will need to re-generate it**.
8. Click on `Configure SSO` ▶️ `Authorize`. (All FIAS tokens must be authorised before use).
9. Click on `Continue` to sign in to GitHub and authorise the token. Your token will be authorised, and you will return to the authorisation screen.
10. Click on `Continue` to return to the token settings page.

# Set Environment variables for your tokens

**This feature is only available to staff. Students do not have access to the terminal**

You can store your token(s) in Environment variables, allowing you to use them in configuration files that are under source control or as an alternative to entering them on the command line.

Launch the Windows Terminal or Command Prompt and enter the following commands:

    setx GITHUB_USER "yourgithubusername"
    setx GITHUB_TOKENDESCRIPTION_PAT "yourtokenvalue"

(replacing `yourgithubusername`, `TOKENDESCRIPTION`, and `yourtokenvalue` with their respective values) to create environment variables.

To use your environment variables, replace your username or access token with `%GITHUB_USER%` or `%GITHUB_TOKENDESCRIPTION_PAT%`.
