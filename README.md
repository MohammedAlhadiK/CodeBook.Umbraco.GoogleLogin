# Google login for the Umbraco backoffice

Adds a "Sign in with Google" button to the login screen of the Umbraco backoffice, so that your team can use their Google
Workspace accounts. You set it up in `appsettings.json`, without writing code. Only accounts of the domains you list can
sign in.

![The Umbraco login screen with the Google button](screenshots/01-login.png)

Built and tested on Umbraco 19. It is for backoffice users, not for members of the website.

The package is commercial: free on localhost, and with a licence key on other domains.

## Demo video

It plays here without sound. To hear the voice that explains each step, [download the MP4](https://github.com/code-book-dev/CodeBook.Umbraco.GoogleLogin/raw/main/video/demo.mp4) (1:31).

![Demo video of the Google login](video/demo.webp)

## Set up

**1. Install the package.**

```bash
dotnet add package CodeBook.Umbraco.GoogleLogin
```

**2. Register the site in the [Google Cloud console](https://console.cloud.google.com/auth/clients)**, in a project of
your organisation:

- If the console asks you to set up the app first, choose the audience "Internal". Then Google itself only lets people
  from your organisation through.
- Create a client of the type "Web application". Under "Authorized redirect URIs", add
  `https://<your site>/umbraco-google-signin`. Add one for every address of the site, also for your own computer, such as
  `https://localhost:44300/umbraco-google-signin`.
- Copy the client ID and the client secret. Google shows the secret only once.

**3. Add the client ID and your Google Workspace domains** to `appsettings.json`:

```json
{
  "GoogleLogin": {
    "ClientId": "<Client ID>",
    "Domains": [ "example.com" ]
  }
}
```

**4. Keep the client secret out of source control.** On a server, set it as the environment variable
`GoogleLogin__ClientSecret`. On your own computer, use the .NET user secrets:

```bash
dotnet user-secrets init
dotnet user-secrets set "GoogleLogin:ClientSecret" "<the client secret>"
```

**5. Restart the site.** The settings are only read when it starts. If there is no button, the log says why:
`Google login is off: ClientSecret is missing.`

## Who can sign in

Only accounts that belong to one of your `Domains` in Google Workspace. Private Gmail accounts, and Google accounts that
someone made with a company address, are refused with a page in Arabic and English. Google tells the package which
organisation owns an account, so a matching email address alone is not enough.

- **People who have an Umbraco user** are matched by email address and keep their user groups. Users who are disabled or
  locked out in Umbraco stay out.
- **New people** get an Umbraco user without a user group, and see a page in Arabic and English that says their account is
  waiting for access. Give them a user group in the Users section. The next time they sign in, they see the backoffice.

![The page for people who wait for access, in Arabic and English](screenshots/02-waiting.png)

This can be changed in two ways:

- **Let new people in at once:** list the aliases of the user groups they get, such as `"DefaultUserGroups": ["editor"]`.
- **Only let in people you added to Umbraco yourself:** set `"NoAccessPage": ""`.

## Pricing

| Licence | Price | Covers |
|---|---|---|
| Single site | **$149 per year** | One production domain and all its subdomains, including staging |
| Agency | **$499 per year** | Up to 10 client sites |

**Launch offer:** the first 10 customers pay **$99** for the first year of a single-site licence.

Prices are in US dollars. Localhost is always free, so you can try everything before you buy. A licence includes the
updates released during the year. If you don't renew it, the login with Google switches off, and the login with a password
keeps working.

To buy, or to ask about an invoice, a purchase order or more sites, use the [Code Book contact form](https://code-book.codebook.workers.dev/en/#contact).

## Licence key

**On localhost the login works without a key**, so you can try it and develop with it freely. On any other domain it needs
a licence key.

Licences are yearly, per website: see the [current prices](#pricing).

**To buy a licence**, use the [Code Book contact form](https://code-book.codebook.workers.dev/en/#contact)
with the domains you want to use it on. You receive a key by email. Add it to `appsettings.json`, or to the environment
variable `GoogleLogin__LicenceKey`, and restart the site:

```json
{
  "GoogleLogin": {
    "LicenceKey": "GGLE1...."
  }
}
```

A key for `example.com` also covers `www.example.com`. A key for `*.example.com` covers `example.com` and all its
subdomains, which is useful for staging sites.

The log shows the licence when the site starts, for example `Google login: licensed to <your company> for example.com`.
Without a valid key, the button leads to a page that says the login is not available. The login with a password always
keeps working, so keep at least one administrator who has a password.

The key is checked on your own server; the package never contacts us. The check uses the host name that the site receives.
If a proxy changes the host name, forward the original one (see "Good to know" below).

## Settings

All settings are in the `GoogleLogin` section. Every change needs a restart.

| Setting | Default | Meaning |
| --- | --- | --- |
| `Enabled` | `true` | `false` turns the login off and keeps the other settings. |
| `ClientId` | | The client ID. |
| `ClientSecret` | | The client secret. |
| `Domains` | | The Google Workspace domains whose accounts can sign in. |
| `LicenceKey` | | The key you bought. Not needed on localhost. |
| `CallbackPath` | `/umbraco-google-signin` | The path of the redirect URI in the Google Cloud console. |
| `DefaultUserGroups` | `[]` | Aliases of the user groups that new people get. |
| `NoAccessPage` | the package's own page | The page for people without a user group. |

To use your own page for people without a user group, add it to the site, for example as `wwwroot/no-access.html`, and set
`"NoAccessPage": "/no-access.html"`.

## Good to know

- The login with a password keeps working. People who came in through Google have no password. If you turn this login off,
  an administrator has to give them one.
- If a colleague is refused, look in the log. It shows the domain that Google gives for the account, such as
  `Google login: refused an account of example.org.` If your organisation has several domains, you may have to list more
  than one.
- If Google shows `Error 400: redirect_uri_mismatch`, the redirect URI in the Google Cloud console differs from the address
  of the site. Behind a proxy, the site must be told its public address with
  [forwarded headers](https://learn.microsoft.com/aspnet/core/host-and-deploy/proxy-load-balancer).
- If you list domains of more than one Google Workspace organisation, the audience in the Google Cloud console must be
  "External".
- The package can be used together with CodeBook.Umbraco.EntraId, the same login for Microsoft Entra ID.
- If you followed Umbraco's own tutorial for Google before, remove that code first. People it linked can still sign in.
- Umbraco Cloud has [its own setting for external logins](https://docs.umbraco.com/umbraco-cloud/begin-your-cloud-journey/project-features/external-login-providers).
  Use that one there.

## Help and licence terms

Please open an issue at
[github.com/code-book-dev/CodeBook.Umbraco.GoogleLogin/issues](https://github.com/code-book-dev/CodeBook.Umbraco.GoogleLogin/issues).

This is commercial software: a paid licence is required to use it on any domain other than localhost. See the
[licence terms](https://github.com/code-book-dev/CodeBook.Umbraco.GoogleLogin/blob/main/LICENSE).

This package is made by Code Book. It is not a product of Google or Umbraco.
