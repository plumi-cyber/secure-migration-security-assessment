# Permission Matrix

Access is granted to five roles, not to individuals. Each role gets the least access it needs to do its work.

## Roles

| Role | Who it covers |
|---|---|
| Executives | The CEO and senior leadership |
| HR/Admin | Staff who run personnel and office administration |
| Program Staff | Staff who deliver the organization's programs |
| Volunteers | Unpaid contributors, on a separate platform from staff |
| IT | The person or people who administer accounts and systems |

## Matrix

**Key:** Full = read, edit and delete. Edit = read and edit. Read = read only. None = no access.

| Data category | Executives | HR/Admin | Program Staff | Volunteers | IT |
|---|---|---|---|---|---|
| Program and event materials | Read | Read | Edit | Read (assigned program only) | None |
| Organization documents and policies | Full | Edit | Read | None | None |
| Financial and legal records | Full | Read | None | None | None |
| Personnel records | Read | Full | None | None | None |
| Media and web assets | Read | Read | Edit | Read | None |
| Credentials and system configuration | None | None | None | None | Full |
| Unsorted data awaiting review | Read | None | None | None | None |

## Separation of duties

- **IT administers access but does not own the data.** IT can change who sees a folder without being able to read what is in it.
- **Nobody approves their own access.** A change is requested by the person's manager, approved by an Executive, and carried out by IT.
- **Executives cannot see credentials.** Seniority is not a reason to hold system secrets.
- **Unsorted data is closed by default.** It may contain personal information, so it stays restricted until someone has reviewed it.

## How it was built

| Platform | Used by | What was configured |
|---|---|---|
| Microsoft 365 | Staff | 20 accounts created, MFA enforced, groups structured from the organization chart |
| Google Workspace | Volunteers | 3 groups, 4 subgroups and 3 email subdomains, with old volunteer accounts removed |

Groups follow the organization chart, so a person's access comes from their position. When someone changes role, they move group and their access changes with them.
