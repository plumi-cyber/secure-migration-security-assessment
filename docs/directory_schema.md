# Directory Schema

The data was sorted into one top-level folder per business entity, with the same subfolders inside each. Entity names are replaced with generic labels here.

```
[DRIVE_LABEL]/
├── [Nonprofit]/
│   ├── Conferences/
│   ├── Resources_and_IP/
│   ├── Business_development/
│   ├── Documents/
│   └── Media/
├── [Entity_B]/
│   ├── Financial/
│   ├── Legal/
│   ├── Email_archive/
│   ├── Phone_records/
│   └── Media/
├── [Entity_C]/
│   └── (same subfolders as Entity_B)
├── ... one folder per entity, 9 in total
├── Personal_documents/
├── Credentials/
├── System_backups/
└── Unsorted/
```

## Design decisions

- **Financial and legal folders sit inside each entity.** The entities' finances were intertwined, so a single top-level Financial folder would have forced a guess on every file.
- **Credentials have one dedicated, restricted folder.** Credential documents from every entity go to one place so that access to them can be controlled in one place.
- **Unsorted is a real destination.** A file with no clear owner goes to Unsorted for a stakeholder to review. It is never forced into the nearest match.
- **System backups are temporary.** They are kept only until the main archive is confirmed complete.
- **New entities get a new folder.** When sorting surfaced an entity that was not in the original plan, it got its own top-level folder after the supervisor confirmed it.
