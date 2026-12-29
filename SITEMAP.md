# Tjandrawahyu Catalogue: site map

```
Home (#)
│   logo, index number box, View
│   unknown number → "No ticket…" message
│
├── Lion's eye → Number list (#index)
│       0001, 1001–1006, 1101–1105
│       Home
│
└── Number → Ticket (#1001)
    │   Home, Flip, Posts / Links
    │
    ├── Flip or title ⇄ Caption (#1001/caption)
    │       Home, Flip, Posts / Links
    │
    └── Posts / Links → Posts card (#1001/post)
        │   Home; Flip or Posts / Links → Ticket
        │
        ├── View post → Embedded post (#1001/post/1)
        │       Back → Posts card
        │
        └── View document → Drive viewer (#1001/doc/1), documentation mode only
                Back → Posts card; Open in new tab
```

## Modes

| Mode | Enter in box | Mark in last O | Third button |
|---|---|---|---|
| Standard | (default) | none | Posts |
| Museum | 1234567890 | M | hidden, no post or document pages |
| Documentation | 1020 | D | Links |

Entering the same code again returns to standard mode, as does reloading the page.

## Links (Builder/Assets/ticket_info.csv, ticket rows)

- `link1` to `link5`: Instagram post for items I to V; blank shows "Not posted".
- `doc1` to `doc5`: Google Drive share link for items I to V; blank shows "No document".

After editing, run `python Builder/build_all.py`.
