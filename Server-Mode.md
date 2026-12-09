# Server Mode

Server mode shares Afiniel on your network. Others open its address in a browser and get their own
private chats, using the models on your PC. It is off by default.

It is also how people whose PCs cannot run Strata can still use Afiniel.

## Setting it up

1. Open **Settings → Accounts → Server mode** and turn it on.
2. Create your admin account.
3. Add users, or send invites.
4. Share the address Afiniel shows. Turn on HTTPS if people connect from outside your own PC.

## Accounts and sign-in

- Invites, or sign-up that is closed, needs approval or is open (open sign-up can never create admins).
- Two-factor sign-in with an authenticator app, and passkeys.
- Single sign-on with OpenID Connect, and LDAP / Active Directory.

## Roles and limits

Give each role limits on models, tools, reply length, messages per hour and tokens per day. Limits are
enforced on the server. Admins can see token usage per user.

## Shared library

Users can share copies of workspaces and skills with each other. Chats are never shared.

## Privacy

Each user's chats, memories and settings are kept apart. Moderation, if you turn it on, runs locally
with a provider you choose.

Folder access, the Strata terminal and other desktop-only features are not offered to server users.
