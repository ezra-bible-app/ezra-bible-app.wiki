The SQLite database stores Bible references, tags, notes, and sync metadata.
The diagram shows relationships between application tables after all migrations. A
relationship with an optional parent reflects a nullable reference column.

```mermaid
erDiagram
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

`Tags.bibleBookId` is a nullable column with no declared foreign key or
Sequelize association.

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
