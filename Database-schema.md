The SQLite database stores Bible references, tags, notes, and sync metadata.
The diagram shows the current application tables after all migrations. A
relationship with an optional parent reflects a nullable reference column.

```mermaid
erDiagram
    BibleBooks {
        INTEGER id PK
    }
    VerseReferences {
        INTEGER id PK
        INTEGER bibleBookId
    }
    Notes {
        INTEGER id PK
        INTEGER verseReferenceId
        INTEGER noteFileId FK
    }
    NoteFiles {
        INTEGER id PK
    }
    Tags {
        INTEGER id PK
        INTEGER bibleBookId
        INTEGER noteFileId FK
    }
    TagNotes {
        INTEGER id PK
        INTEGER tagId FK
    }
    VerseTags {
        INTEGER id PK
        INTEGER verseReferenceId
        INTEGER tagId
    }
    TagGroups {
        INTEGER id PK
    }
    TagGroupMembers {
        INTEGER id PK
        INTEGER tagGroupId
        INTEGER tagId
    }
    MetaRecords {
        INTEGER id PK
        DATETIME lastModifiedAt
    }

    BibleBooks o|--o{ VerseReferences : contains
    VerseReferences o|--o{ Notes : has
    NoteFiles o|--o{ Notes : contains
    NoteFiles o|--o{ Tags : "associated with"
    Tags o|--o{ TagNotes : has
    VerseReferences o|--o{ VerseTags : has
    Tags o|--o{ VerseTags : has
    TagGroups o|--o{ TagGroupMembers : has
    Tags o|--o{ TagGroupMembers : has
```

Only relationship columns and primary keys are shown, except for the standalone
`MetaRecords.lastModifiedAt` field. `Tags.bibleBookId` is a nullable
column; it has no declared foreign key or Sequelize association.

## Constraints and conventions

- `Notes.noteFileId` and `Tags.noteFileId` reference `NoteFiles`; deleting a
  note file sets those columns to `NULL`. `TagNotes.tagId` references `Tags`
  with cascading deletion. These foreign-key actions depend on SQLite foreign
  key enforcement being enabled for the connection.
- The other relationships are application-level: their columns are nullable
  and their migrations do not declare foreign keys.
- Tag and tag-group titles are each unique. The pairs
  `(verseReferenceId, tagId)` in `VerseTags` and `(tagGroupId, tagId)` in
  `TagGroupMembers` are unique. SQLite permits multiple `NULL` values in
  unique constraints.
- The application looks up notes by verse reference and note file, and tag
  notes by tag, but the database does not enforce uniqueness for either
  lookup. A `NULL` note-file ID denotes the default notes.
- `MetaRecords` stores the last modification time. `SequelizeMeta`, omitted
  from the diagram, tracks applied migrations. The old `Verses` and
  `BibleTranslations` tables were removed by migrations; their remaining model
  files are used by historical migrations.
