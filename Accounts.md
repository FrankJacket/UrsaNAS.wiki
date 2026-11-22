# Accounts

On UrsaNAS everyone is a **user**, and a user can also be an **administrator**. There is one account list and one password per person: the **Users** page.

| | What they can do |
|---|---|
| **User** | Connects to the **shared folders** from a phone, laptop, etc., with the access they were given. |
| **Administrator** | Everything a user can do, **plus** signing in to **this web interface** to manage the NAS, and **full access to every share**. |

## Users

The **Users** page lists every account. Click **Add a user**, choose a username and a password (the **Full name** and **Email address** are optional), and tick the **Groups** the person belongs to. Tick **Admins** if the person should also manage the NAS. Then tell the person the username and password — they'll be asked for them the first time they connect from their own device. User names are saved in lowercase (letters, digits, `_` and `-`); put the capitals in the full name.

For each user you can:

- **Edit user**: change the **full name**, the **email address** and the **groups** the person belongs to. Ticking or unticking **Admins** gives or takes back the management role at any time (the same memberships can also be edited from the **Groups** page). The dialog is the same one used to add a user. Everyone is a member of **AllUsers**, so it is not listed;
- change the **Password** (the same password is used for the shares and for this interface);
- **Delete** the account. You can't delete yourself, nor remove your own administrator role, and the last administrator can never be deleted or demoted — there is always someone who can manage the NAS.

The first account is created when you open UrsaNAS for the first time: it is an administrator, so it can sign in here and reach every share straight away.

## The two built-in groups

Two [groups](#groups) exist from the installation and can't be deleted:

- **Admins** — the administrators. Being a member is what makes a user an administrator (ticking **Admins** in **Edit user** simply adds the person here). Members of Admins can sign in to this interface and have **full permissions on every share**, whatever the share's own settings are — even a read-only share, and without being listed in its permissions.
- **AllUsers** — every user. Each new user is added to it automatically when the account is created. It is not shown on the **Users** and **Groups** pages, because there is nothing to change on it. Use it in a share's permissions to say "everyone who has an account".

## Groups

If several users should always get the same access to the same shares, create a **Group** on the **Groups** page and add those users to it. You can then grant permissions to the whole group at once (in a share's settings, or in [Advanced Permissions](Advanced-Permissions)) instead of repeating the same setup for each person. **Admins** appears in the same list, marked **Built in**. Group members are chosen in **Edit**. Group names are saved in lowercase too.

## Upgrading from an older version

Earlier versions kept administrators in a separate list. After the update, those administrators sign in as usual with their old password: at their first sign-in each is converted to a user in the **Admins** group (with the same name and password). If a user with the same name already existed, that user receives the administrator's password and the administrator role.
