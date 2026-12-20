### Settings

Everything specific to GameFinder (RAWG key, AI engines, registrations, daily quota, monthly budget, accounts) is managed in the app itself, under **Administration** (avatar menu, top right).

Lost administrator access? Promote an account from the server:

```bash
cd __INSTALL_DIR__ && sudo -u __APP__ __NODEJS_DIR__/node --env-file=.env --disable-warning=ExperimentalWarning scripts/make-admin.mjs person@example.org
```

The setup code (`__SETUP_CODE__`) only works while the instance has no administrator.

### YunoHost portal login

Someone already logged in to the YunoHost portal enters GameFinder without a password: their account is created on their first visit. Someone who already had a regular account takes it over from **Réglages › Connexion** with its email and password: the app does not verify email addresses, so automatic linking would let anyone create an account with someone else's address and capture what they do afterwards. Logging out of the portal also closes the GameFinder session. The user chosen at install (`__ADMIN__`) becomes administrator. Regular sign-up with an email and password still works for people without a YunoHost account.

### Forgotten password

GameFinder sends no email. In **Administration › Accounts**, "Lien de mot de passe" creates a link valid for 48 hours to pass on to the person. From the server:

```bash
cd __INSTALL_DIR__ && sudo -u __APP__ __NODEJS_DIR__/node --env-file=.env --disable-warning=ExperimentalWarning scripts/reset-link.mjs person@example.org
```

### Data and backups

The SQLite database lives in `__DATA_DIR__`. YunoHost backups include it (a consistent copy is taken without stopping the service). The secret that encrypts API keys is stored in the app settings and travels with backups.

### Logs

```bash
journalctl -u __APP__ -n 100
```
