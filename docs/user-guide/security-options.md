---
sidebar_position: 11
title: Security Options
---

# Security Options

Pyplan provides a comprehensive set of security features for managing users and their permissions. Each user can be assigned access to specific companies and configured with distinct departments and roles, ensuring precise control over what they can view and modify within the platform.

## User Manager

Users, roles, and departments are managed from the **User Manager**, available under **Security options → Users**.

![Users](./img/security-options/users.png)

In this section you can:

- View the complete list of users for the selected company.
- Create new users (if you have the required permissions).
- Edit existing user profiles, including their roles and department assignments.

![User Manager](./img/security-options/user_manager.png)

## User Creation

To create a new user, access the **Add user** option in the User Manager.

![Add User](./img/security-options/add_user.png)

Fill in the required fields: **First Name**, **Last Name**, **Email**, **Username**, and **Password**. Additional options include:
- Require user to change password on login.
- Enable multi-factor authentication.

![Create User Info](./img/security-options/create_user_info.png)

Select the main role for the user. Then choose, for each company you want to assign the user to, the departments and role they belong to.

![Company Selection](./img/security-options/company_selection.png)

When a user belongs to multiple departments, a **Main Department** must be selected. The Main Department determines which department's resources and defaults are applied first.

:::warning
If a user is assigned to more than one department, a Main Department must be set. If it is not set, the backend will choose one arbitrarily, which may lead to incorrect behavior or unexpected resource assignments.
:::

A user may have a specific role for a given company. If so, when the user logs into that company, all permissions are determined by that specific role. If the user does not have a company-specific role, they will inherit all permissions from their main role.

## Edit Users

To modify existing users from the User Manager:

1. Select the user in the list.
2. Use the **Edit user** option in the toolbar to change profile data, roles, or departments.
3. Use the **Change password** option to update the user's password only.

Changes take effect immediately after saving.

![Edit User](./img/security-options/edit_user.png)

## Deactivate, Remove or Delete Users

A user account can belong to several companies, so before taking a user out we choose the action that matches the scope we need. The User Manager offers three of them, from the **Actions** column of the list:

| Action | Scope | Reversible |
| --- | --- | :---: |
| **Deactivate** | The whole account: the user cannot sign in to any of their companies. | Yes |
| **Remove from this company** | Only the company we are logged into. The user keeps working in their other companies. | Yes, by assigning the company again |
| **Delete** | The whole account and its access to every company. | No |

:::tip
When a user should only stop working in our company, **Remove from this company** is the right action. Deactivating or deleting affects every company the user belongs to.
:::

### Deactivate a user

To deactivate a user, we turn off the status switch in their row. Pyplan always asks for confirmation before deactivating:

- If the user belongs to a single company, we confirm with **Deactivate**.
- If the user belongs to more than one company, the dialog warns that the whole account is deactivated and lists their companies (the ones we have no access to are counted, not named). When we are allowed to, it offers **Remove from this company** as the main option, and **Deactivate in all companies** as the alternative.

![Deactivate a user who belongs to several companies](./img/security-options/deactivate-user-dialog.png)

Turning the switch back on activates the user again, without a confirmation dialog.

Only superusers can change the status of a superuser or of a user who does not belong to the company we are logged into. Nobody can change their own status. In those rows the status switch is disabled, and hovering over it tells us why.

### Remove a user from the current company

**Remove from this company** takes the user out of the company we are logged into, together with the roles they had in that company. Their account and their other companies are not affected.

It is offered from the deactivate and delete dialogs when:

- The user belongs to more than one company, one of them being the current company.
- We have the permission to remove companies from a user (`delete_usercompany`), the same one required to remove a company from the user's company assignment.

We cannot remove ourselves, nor remove the last company of a user.

### Delete a user

To delete a user, we select the **Delete user** icon (the bin) in their row. Deleting is permanent: the dialog warns that it cannot be undone and lists the companies the user loses access to. When the user also belongs to other companies, or does not belong to the company we are logged into, the dialog warns as well that they are deleted from all their companies. To enable **Delete**, we type the user's username.

![Delete a user](./img/security-options/delete-user-dialog.png)

Who can delete a user depends on the companies the user belongs to:

- A user with the permission **Can delete users that belong to other companies** (`delete_user_of_other_companies`) can delete any user. Superusers always have it. Everyone else, staff users included, gets it from their role in the company they are logged into. No role has it by default, and it is not part of any role template.
- Any other user with the delete permission (`delete_user`) can only delete users whose **only** company is the one they are logged into.

We grant the permission per role, from [Permissions by Role](#permissions-by-role): we find it in the **User manager** group and check it for a role. Every user with that role in that company gets it.

![Can delete users that belong to other companies permission](./img/security-options/permission-delete-users-other-companies.png)

To grant it to a single user only, a staff user for instance, we give that user a dedicated role:

1. We create a role in the user's company, from the same template as their current role, with a name that tells them apart (for example, *Super Administrator + delete users of other companies*). See [Roles](#roles).
2. In **Permissions by role**, we check **Can delete users that belong to other companies** for the new role, along with any other change the current role has over its template.
3. In the User Manager, we select **Manage companies** in the user's row and assign the new role to the user in that company.

To revoke it, we uncheck the permission for the role, or give the user their previous role back. Permission changes apply the next time the user logs in.

When the user belongs to other companies too, the dialog explains why they cannot be deleted and offers **Remove from this company** instead. When the user does not belong to the current company, we have to log into their company to delete them, and that only works if it is their only company; otherwise, only a user with `delete_user_of_other_companies` can delete them.

![A user who belongs to several companies cannot be deleted](./img/security-options/delete-user-blocked-dialog.png)

:::info
These rules are enforced by the server as well, so a request that bypasses the User Manager is rejected in the same cases.
:::

## Roles

A role is a collection of permissions assigned to a user within the platform. Roles can be assigned and customized according to the needs of each organization.

![Roles](./img/security-options/roles.png)

Roles are created by accessing the **Add role** option in the top menu. Select the company to which the role will belong, define the name, and choose one of the templates that has a set of default permissions configured. Permissions can then be modified in the **Permissions by role** option.

Besides the base templates (**Viewer**, **Explorer** and **Creator**), we can start from a variant that also gives access to the **Public** folder:

- **Creator with Public Access**: the **Creator** permissions, plus adding, modifying and deleting files in Public and saving changes to Public applications.
- **Creator with Public Read-only Apps**: the same as **Creator with Public Access**, except that it cannot save changes to applications in Public or in Teams, nor create, modify or delete their versions. It can still add, modify and delete files there, fill in forms, and save a copy of an application in its own workspace.
- **Explorer with Public Access** and **Viewer with Public Access**: the permissions of the base role, plus creating folders, copying files and folders, and creating and uploading files in Public. These roles cannot rename or delete files in Public.

![Roles Create](./img/security-options/roles_create.png)

## Permissions by Role

The **Permissions by role** option lets you modify which actions each role can perform.

- Permissions are grouped by module (Applications, Interfaces, File Manager, Workflow, etc.).
- Expanding a group shows detailed permissions.
- For each permission, enable or disable access per role by checking or unchecking the corresponding checkbox.

![Permissions](./img/security-options/permissions.png)

![Permissions Detail](./img/security-options/permissions_detail.png)

### Default Role Permissions Table

| Module | Permission | Administrator | App Administrator | Creator with Public Access | Creator | Explorer | Viewer | Login Only | Super Admin |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Applications** | Create apps | ✓ | ✓ | ✓ | ✓ | | | | ✓ |
| | Create versions and scenarios | ✓ | ✓ | ✓ | ✓ | | | | ✓ |
| | View diagram | ✓ | ✓ | ✓ | ✓ | | | | ✓ |
| | Save changes in private space | ✓ | ✓ | ✓ | ✓ | | | | ✓ |
| | Save changes in Public app | ✓ | ✓ | ✓ | | | | | ✓ |
| | Save changes in Team app (with Read/Write access to the Team) | ✓ | ✓ | ✓ | ✓ | | | | ✓ |
| | Set permissions in diagram modules | ✓ | ✓ | | | | | | ✓ |
| **Interfaces** | View interfaces | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | ✓ |
| | Add, modify, or delete interfaces | ✓ | ✓ | ✓ | ✓ | ✓ | | | ✓ |
| | Set interface permissions | ✓ | ✓ | | | | | | ✓ |
| **File Manager** | View File Manager | ✓ | ✓ | ✓ | ✓ | | | | ✓ |
| | Add/modify/delete files (private) | ✓ | ✓ | ✓ | ✓ | | | | ✓ |
| | Add/modify/delete files (Public) | ✓ | ✓ | ✓ | | | | | ✓ |
| | Set permissions on files/folders | ✓ | ✓ | | | | | | ✓ |
| **External Links** | Create/modify/delete API endpoints or interface links | ✓ | ✓ | ✓ | ✓ | | | | ✓ |
| **Workflow** | Manage processes | ✓ | ✓ | | | | | | ✓ |
| **Scheduled Tasks** | Create/modify/delete scheduled tasks | ✓ | ✓ | ✓ | ✓ | | | | ✓ |
| **Teams** | Add/modify/delete Teams | ✓ | ✓ | | | | | | ✓ |
| **Departments** | Add/modify/delete departments | ✓ | ✓ | | | | | | ✓ |
| **Instances** | View company instances | ✓ | ✓ | | | | | | ✓ |
| | Deactivate company instances | ✓ | ✓ | | | | | | ✓ |
| **Roles** | Create/modify/delete roles | | | | | | | | ✓ |
| **Companies** | Create companies | | | | | | | | ✓ |
| | Modify companies | ✓ | | | | | | | ✓ |
| **General Settings** | Modify General Settings | ✓ | | | | | | | ✓ |
| **Support** | Access the support site (**Support** menu) | ✓ | ✓ | ✓ | ✓ | | | | ✓ |

The **Support** menu appears only when Pyplan Support is enabled for the company and the user's role has the *Can access the support site* permission. Custom roles can be given that permission from **Permissions by role**, under the **Support** group.

## Departments

Departments control access to data and resources at an organizational level. They can:

- Restrict access to specific folders in the File Manager.
- Restrict access to certain interfaces or modules.
- Define the hardware specifications for the instances used by their members.

![Departments](./img/security-options/departments.png)

From the Department Manager you can view existing departments, edit them, or create new ones using **Add department**, where you specify:
- Department name.
- Company it belongs to.
- Resources.

![Create Department](./img/security-options/create_department.png)

## Teams

Teams allow you to group users within a company so they can share applications and files only with other members of that Team. Each Team has its own folder in the File Manager (under the Teams folder), accessible only by Team members.

![Teams](./img/security-options/teams.png)

From the Team Manager you can view existing teams or add new ones. For each team you define:
- The name of the Team.
- Which departments have access and with which level: **Read-only** or **Read/Write**.

![Teams Creation](./img/security-options/teams_creation.png)

Saving changes to an application in a Team folder, which includes creating, modifying and deleting its versions, requires both **Read/Write** access to the Team and the **Can change application in team folder** permission in the user's role. A user with **Read/Write** access whose role lacks that permission, such as **Creator with Public Read-only Apps**, opens the Team's applications in read-only mode, and can still upload files and fill in forms there.

## Companies

In Pyplan, each company defines an isolated environment where its users can work together and share files and applications. From the Company Manager you can create new companies and edit existing ones.

When creating a new company, define:
- The company name.
- The folder name where all files belonging to that company will be stored.

![Company Creation](./img/security-options/company_creation.png)

To activate a new company, assign a Pyplan license, which determines:
- For how long the company is enabled.
- The maximum number of users allowed.
- Optionally, the maximum number of users for specific roles.

![Company Update](./img/security-options/company_update.png)

### Licenses

The license is pasted in the **License** field of **Company Manager → select the company → Update**. Each license belongs to one company: it carries the company's **Activation code**, shown in the field above it.

#### How seats are counted

A seat is taken by each **active member** of the company. The following users do not take one:

- Inactive users.
- System users, such as the task executors, the `super` user and the company guest user (`<company_code>-guest`).

A role limit counts the members that hold that role. Both the roles of the company and the global roles, such as **Administrator** or **Creator**, count. Roles of other companies never do.

Limits are exact: a role limited to 5 allows exactly 5 members with it. Role names are matched without distinguishing upper and lower case, so a limit on `analyst` applies to a role called `Analyst`.

#### Checking a license before saving it

When we paste a license different from the stored one, the information next to the field shows **the pasted license**, before we save anything:

- Its expiration date, the licenses assigned, occupied and available.
- **Seats by role**: a bar for each role it limits, with the occupied seats and the limit. The bar turns amber when the role is full and red, with an **Exceeded** label, when it is over its limit. A name that matches no role of the company is labeled **No matching role**. When the license limits many roles, the list scrolls.
- Its warnings, if any.

![License preview before saving](./img/security-options/company_license_preview.png)

Warnings do not block saving: the license is stored and the same warnings appear once more after **Update**. They are:

- **A role over its limit.** The members keep working, but no users can be added to that role until the license is updated.
- **A limit for a role the company does not have.** Usually a typo, or a role renamed after the license was issued.

![License saved with warnings](./img/security-options/license_saved_with_warnings.png)

An invalid license — expired, or issued for another company — is not saved. The reason is shown under the field while we edit it, and again if we press **Update**.

![Invalid license](./img/security-options/company_license_invalid.png)

#### When the license is exceeded

A company can end up with more members than seats, for example after a license is renewed with fewer seats. In that case:

- **Users can still log in.** Only an invalid license, such as an expired one, blocks the login.
- **Administrators are warned** when they log in. The notice lists the exceeded limits:

  ![License seats exceeded notice](./img/security-options/license_seats_exceeded.png)

- **No users can be added to an exceeded limit**: creating a user, adding a company to a user, activating a user or giving a user that role fails with the limit that was reached. The same applies to the users created or updated by [SAML](#license-seats-and-saml-sign-in) and SCIM.

  ![Role limit reached in the user wizard](./img/security-options/user_wizard_license_error.png)

Removing users from a role, deactivating them or removing them from the company is always allowed.

#### When the license is invalid

When the license has expired, or is not valid for the company, choosing the company at login opens the **License information** dialog. It shows the reason and the activation code, so a new license can be requested and pasted there.

![Invalid license at login](./img/security-options/login_invalid_license.png)

As in the Company Manager, a pasted license that is not valid shows its reason under the field, and a valid one with warnings is saved and shows them after the login.

#### Renaming roles limited by a license

A license limits roles **by name**. To keep a limit from being bypassed, a role named in the license of its company cannot be renamed: the license has to be issued with the new name first. For a global role, every company's license is checked.

Changing only the upper or lower case of the name is allowed, because it does not change the limit it matches.

Manage company-level preferences by selecting a company and clicking the **Preferences** button.

![Company Preferences 1](./img/security-options/company_preferences_1.png)

![Company Preferences 2](./img/security-options/company_preferences_2.png)

### Email Settings

The **Email Settings** preference module controls how Pyplan sends the notification emails of the platform — including every workflow (Processes) notification. All of these are company preferences, so different companies on the same installation can have different settings.

| Preference | What it does |
| --- | --- |
| `email_service_active` | Master switch. When `false`, nothing is queued or sent for that company. |
| `email_language` | Language of the emails: `en`, `es` or `pt`. Defaults to `en`. |
| `email_default_from_name` | Display name shown as the sender. |
| `smtp_host`, `smtp_port`, `smtp_use_tls`, `smtp_use_ssl`, `smtp_timeout`, `smtp_ssl_keyfile`, `smtp_ssl_certfile` | SMTP server connection. |
| `smtp_user`, `smtp_password` | SMTP credentials. These are read from the `SMTP_USER` / `SMTP_PASSWORD` environment variables of the server, not from the preference value. |

All of them are edited from the same screen: **Company Manager → select the company → Preferences**, shown under [Companies](#companies) above.

Each row shows the platform **Default** and an editable **Custom** value. To override one:

1. Click **Copy Default value** (the copy icon) to bring the default JSON into the Custom box.
2. Edit the value.
3. Click **Save custom value** (the save icon).

**Remove custom value** (the bin icon) drops the override and returns the company to the default.

The remaining icon, **Edit Default value** (the pencil), changes the platform-wide default rather than this company's override, and affects every company that has not set one.

#### Changing the email language

Set the **Custom** value of `[Email Settings] Email language messages (en|es|pt)` to `en`, `es` or `pt`:

```json
{
  "value": "es"
}
```

![Email language preference](./img/security-options/company_email_language.png)

The setting applies to the **whole email**: subject line, body text, status names, and the format of the dates (for example `September 4, 2026, 2:30 p.m.` in English versus `4 de septiembre de 2026 a las 14:30` in Spanish). Any value other than `en`, `es` or `pt` falls back to English.

The language is per company, not per recipient: every user of the company receives the emails in the configured language.

:::note
Dates in emails are always expressed in **UTC**, and the emails say so explicitly next to each date.
:::

#### The email logo

Emails carry their own logo, set separately from the company logo shown on the login page. They are deliberately independent: the mark that works inside the application is often the wrong one on an email card — a dark logo disappears on the white background, and a square crop reads worse than a wide one.

To set it, go to **Company Manager → select the company → Update**, scroll to **Email logo**, and drop the image on the area below it.

![Company email logo upload](./img/security-options/company_email_logo.png)

As with the company logo, the file uploads as soon as you drop it — there is no need to press **Save**, which only applies the name, folder and license fields. The **Email logo** section only appears when editing an existing company, not when creating one.

The image must be a **PNG, JPG or GIF**. SVG is accepted by the uploader and renders in the browser, but no major mail client displays it, so emails fall back to the Pyplan logo when the uploaded file is one. It is rendered at 36 px height on a white background, so a wide, light image around 300 × 100 px works best.

Whatever the file is called when you upload it, it is stored under one fixed name in the company's media folder, which is what tells it apart from the company logo sitting in that same directory:

```
<MEDIA_ROOT>/<company_code>/<company logo>      the application logo, under its original name
<MEDIA_ROOT>/<company_code>/email_logo.png      the email logo, always under this name
```

Images that are not already PNG are re-encoded on upload, so the stored file matches the name it is served under.

That file **is** the setting — nothing is recorded in the database. Uploading replaces it, and deleting it from the server removes the logo, with emails going back to the Pyplan one. It also means an administrator with server access can set the logo by placing an `email_logo.png` in the company folder, without going through the interface — which is how installations configured it before this screen existed, and those files keep working untouched.

:::note
Because the file always has the same name, its URL never changes. After replacing the logo, a mail client that already fetched the previous one may keep showing it until its cache expires.
:::

For the logo to reach the recipient, the `CUSTOMER_TRUSTED_ORIGINS` environment variable of the server must contain the public URL of the installation — the image is linked, not attached, and travels as an absolute URL such as `https://<your-host>/media/<company_code>/email_logo.png` — and `/media/` must be publicly served, which it is in the standard nginx configuration.

:::note
Because the image is linked rather than attached, mail clients that block remote images by default will not show it until the reader allows images for that message. This is the deliberate trade-off: attaching the file instead makes every message carry it, and a logo uploaded at full resolution is enough to push a message past the size at which providers stop rendering it — Gmail clips anything over about 102 KB.
:::

If the company has no email logo, or it is in an unsupported format, or the file is missing from disk, emails show the Pyplan logo. Nothing breaks. Note that setting only the *company* logo does not change the emails: the two are separate settings.

##### When the logo does not appear

Emails fall back to the Pyplan logo silently — nothing fails and nothing is reported to the sender — so work through these in order.

**1. Is there a file?** The logo is the file itself, so check it exists on the server:

```bash
ls -l <MEDIA_ROOT>/<company_code>/email_logo.png
```

**2. Is the email being sent by the company you think?** Each email carries the company that owns the thing it is about — the process, in the case of a workflow notification. A process created while logged into company A sends with **A's** logo and **A's** language, whoever the recipients are and whichever companies they belong to. Setting the logo on a different company changes nothing for it.

**3. Is `CUSTOMER_TRUSTED_ORIGINS` set on the server?** The logo travels as an absolute URL, and this variable is where its host comes from. When it is empty, **no logo is emitted at all** — this is the most common cause and the least visible one, because everything else can be perfectly configured.

```bash
# what the API process actually sees, which is what counts
printenv CUSTOMER_TRUSTED_ORIGINS
```

**4. Is that URL current and reachable from outside?** The address has to be the public one for the installation *right now*, and `/media/` has to be served on it:

```bash
curl -o /dev/null -w "%{http_code}\n" https://<your-host>/media/<company_code>/email_logo.png
```

Anything other than `200` and the recipient's mail client will not get the image either. A stale value here — a tunnel or preview URL that has since changed — produces an email with a broken image rather than the Pyplan fallback.

**5. Is the reader's mail client blocking remote images?** Outlook and several others do by default. The image only appears once the reader allows images for that message.

:::warning
On Kubernetes, `CUSTOMER_TRUSTED_ORIGINS` has to be present in the ConfigMap the API and Celery deployments read, and **the pods have to be restarted** after adding it — environment taken through `envFrom` is read when the container starts and does not reload while it is running. Setting it only in a `.env` file used by another deployment method has no effect on the running pods.
:::

### Single Sign-On (SSO) with SAML

To enable SSO with SAML, add a preference called **SAML Configuration** with the following JSON structure:

![Company SAML](./img/security-options/company_pref_3.png)

```json
{
  "groups": ["Name of Group"],
  "definition": {
    "service": {
      "sp": {
        "idp": { ... },
        "single_sign_on_service": { ... }
      },
      "name": "Company name",
      "endpoints": { ... }
    },
    "entityid": "string",
    "metadata": { ... }
  },
  "departments": ["departmentCode"],
  "main_department": "string"
}
```

Key fields:
- **groups**: Roles to assign to the user when created. Values must match existing role names in Pyplan.
- **definition**: JSON containing all SAML configuration details (company name, IdP information, connection metadata, etc.).
- **departments**: Department codes to assign to the user when created.
- **main_department**: Main department code for resource usage.

### Role Mapping

To define default roles and departments based on values from Active Directory, add a preference called **Role Mapping**:

![Company Role Mapping](./img/security-options/company_pref_5.png)

```json
{
    "role": {
        "ManagerFromActiveDirectory": "Administrator",
        "CustomUserActiveDirectory": "Creator"
    },
    "department": {
        "SalesActiveDirectory": ["pyplan-default", "guest"],
        "InvitedActiveDirectory": "guest"
    }
}
```

By default the mapping only applies when a user is created. Add `"sync_mode": true` to apply it on every login, so that role and department changes made in the identity provider reach existing users too.

### License seats and SAML sign-in

SAML follows the same [license rules](#licenses) as the User Manager:

| Situation | Result |
| --- | --- |
| New user, with a free seat for the total and for the mapped role | The user is created with the mapped role and departments. |
| New user, without a free seat | The user is not created and the login fails with the limit that was reached. |
| Existing member of the company | Always logs in, even if the license is exceeded. |
| Existing member, `sync_mode` maps a role without free seats | Logs in keeping the current role; the role change is skipped and logged. |
| User of another company logging in for the first time, with `sync_mode` | Joins the company if there is a free seat, with the mapped role or, if that role is full, with the current one. Without a free seat the login fails. |

A failed login shows the reason, for example:

```
Authentication Error.
Access Denied.
Pyplan - Maximum number of users for the group Administrator has been reached. Contact your system administrator
```

so the user can forward it to an administrator, who has to free a seat or request a license with more.

## Grant/Deny Access to Information

In Pyplan, you can manage access permissions to specific items — such as folders, modules, and interfaces — per department. This allows, for example, departments like Accounting and HR to have different visibility and access within the same application.

### How it works

For each department you can either allow or deny access to selected items:
- If an item is in the **allowed list**, the department can access it.
- If an item is in the **denied list**, the department cannot access it.

Pyplan automatically resolves conflicts:
- If an item is added to the allowed list, it is removed from the denied list.
- If an item is added to the denied list, it is removed from the allowed list.

File Manager folders are matched **by name**, so a rule on a folder reaches every folder called the same way in the company. We can single out specific folders with [exempt paths](#exempt-paths-on-folder-rules).

### What you can control

For each department you can manage access to:
- Interfaces and interface folders
- Modules in the influence diagram
- Folders in the File Manager

### Example 1: Configuring permissions for interfaces

From the Interface Manager:

1. Select one or more interfaces whose access you want to change.
2. Open the permissions dialog.

![Set Interface Permission](./img/security-options/set_interface_permission.png)

The dialog lets you choose between:
- **Deny access** to selected departments, or
- **Allow access only** to selected departments.

![Allow Access](./img/security-options/allow_access.png)

![Deny Access](./img/security-options/deny_access.png)

After applying the change, the interface shows a padlock icon to indicate restricted access.

### Example 2: Configuring permissions for modules

To restrict access to diagram modules:

1. Select one or more modules in the influence diagram.
2. Right-click to open the context menu.

![Module Restriction](./img/security-options/module_restriction.png)

The dialog lets you choose between Deny or Allow access to selected departments.

![Module Modal](./img/security-options/module_modal.png)

When access to a module is denied for a department, users from that department will not see those modules when opening the diagram.

### Example 3: Configuring permissions in the File Manager

In the File Manager, you can restrict one folder at a time:

1. Navigate to the folder you want to restrict.
2. Open its options menu.
3. Use the same permissions dialog.

![Set File Manager Permissions](./img/security-options/set_filemanager_permissions.png)

![Deny Accounting File Manager](./img/security-options/deny_accounting_filemanager.png)

### Exempt paths on folder rules

A rule on a File Manager folder matches **by folder name**, so it reaches every folder called the same way in the company, including folders that belong to different applications. That is convenient when the same structure repeats across applications, but sometimes one particular folder has to behave differently.

**Exceptions** cover that case. The rule keeps matching by name, and we list the exact folders it must not reach. Exceptions are configured **per department**, so two departments can be exempted on different folders.

To add an exception:

1. Open the folder's permissions dialog, as described in Example 3.
2. Choose the rule under **Set permissions** — **Deny access** or **Allow access only to** — and select the departments.
3. Under **Exceptions**, every selected department shows its own list. We select **Add exception** on the department we want to configure.
4. In **Add exception for _folder_**, we browse the tree and select the folder to exempt. Only folders with the same name as the rule can be selected, because an exception is matched against the folder's full path.
5. We select **Confirm**, repeat for as many folders as needed, and save the dialog with **Confirm**.

![Exceptions in the folder permissions dialog](./img/security-options/folder-exceptions-dialog.png)

![Selecting the folder to exempt](./img/security-options/folder-exception-picker.png)

:::info
The **Access** column of the File Manager, and the **Set permissions** option in the folder menu, are only visible to users who are allowed to configure restrictions. Users without those permissions never see which folders are restricted.
:::

### How exempt paths are resolved

What an exception means depends on the rule it belongs to:

| Rule | The exempted folder… |
| --- | --- |
| **Deny access** | is visible to the selected departments, while every other folder with that name stays restricted. |
| **Allow access only to** | is left out of the permission, so it becomes restricted for the selected departments and stays restricted for the rest. |

An exception always points at one exact folder, never at a name:

- Other folders with the same name keep behaving as the rule says.
- The exemption also covers the content of that folder, including its subfolders and files.
- A folder with the same name located **inside** an exempted folder is not exempted, and the rule still applies to it.

:::warning
Exceptions are stored as folder paths. When we rename or move the folder — or any of its parent folders — the exception stops matching and the folder goes back to what the rule says. The dialog marks those entries with a warning icon, so we can remove them and select the folder again in its new location.
:::

:::info
When a user belongs to several departments, a folder is exempted only if **all** of their departments exempt it. Adding a department to a user never grants access that another one of their departments restricts.
:::

### Example 4: Exempting a folder from a Deny access rule

In this example the company has three applications that happen to contain a folder called `Working files`:

```
Novix/
├── Public/
│   ├── Budget 2026/
│   │   └── Working files
│   └── Sales Forecast/
│       └── Working files
└── Teams/
    └── Finance/
        └── Consolidation/
            └── Working files
```

We want the **Sales** department to stop seeing the working files of the budgeting applications, but to keep the ones of the consolidation application it collaborates on. We open the permissions dialog on any `Working files` folder and configure:

- Rule: **Deny access**
- Departments: **Sales**
- Exceptions for **Sales**: `Novix/Teams/Finance/Consolidation/Working files`

The result:

| Folder | A user in Sales | A user in any other department |
| --- | :---: | :---: |
| `Public/Budget 2026/Working files` | restricted | visible |
| `Public/Sales Forecast/Working files` | restricted | visible |
| `Teams/Finance/Consolidation/Working files` | **visible** | visible |

The rule reaches the three folders because it matches the name, and the exception releases only the one we listed. The other departments are not part of the rule, so nothing changes for them.

### Example 5: Exempting a folder from an Allow access only to rule

This example uses a different company, where several applications keep sensitive documentation in a folder called `Confidential`:

```
Contoso/
├── Public/
│   ├── Headcount Planning/
│   │   └── Confidential
│   └── Compensation Review/
│       └── Confidential
└── Teams/
    └── Legal/
        └── Litigation Tracker/
            └── Confidential
```

Only the **People** department should reach those folders. The one inside the litigation application is the exception: it is under legal hold, so it must stay out of everyone's reach, including the department that handles all the others. We configure:

- Rule: **Allow access only to**
- Departments: **People**
- Exceptions for **People**: `Contoso/Teams/Legal/Litigation Tracker/Confidential`

The result:

| Folder | A user in People | A user in any other department |
| --- | :---: | :---: |
| `Public/Headcount Planning/Confidential` | visible | restricted |
| `Public/Compensation Review/Confidential` | visible | restricted |
| `Teams/Legal/Litigation Tracker/Confidential` | **restricted** | restricted |

Here the exception works the other way around than in the previous example. An **Allow access only to** rule grants the name to People and restricts it for every other department, so taking a folder out of the rule takes it away from People as well. The rest of the departments were restricted on that folder to begin with, so the exempted one ends up reachable by nobody — which is exactly what a legal hold needs.

:::tip
When in doubt about which rule to use, we can read the exception as *"this folder is not part of the rule"*. On a **Deny access** rule that means the folder is not restricted; on an **Allow access only to** rule it means the folder is not granted.
:::
