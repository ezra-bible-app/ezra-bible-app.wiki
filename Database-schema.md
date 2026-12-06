```mermaid
erDiagram
    BibleBook                 ||--o{    VerseReference      : has
    Note                      o|--||    VerseReference      : has
    VerseReference            ||--|{    VerseTag            : has
    Tag                       ||--o{    VerseTag            : has
    Tag                       }o--o{    TagGroup            : has
```
