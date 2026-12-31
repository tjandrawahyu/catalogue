# Tjandrawahyu Catalogue: site map

```
Home (#)
│   logo, index number box, View
│   unknown number → "No ticket…" message
│
├── Lion's eye → Number list (#index)
│       Prophets, Christ, Apostles, Church collections (grey = no ticket yet)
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
| Museum | 0.1 | M | hidden, no post or document pages |
| Documentation | 0.2 | D | Links |

Entering 0.0 returns to standard mode, as does reloading the page.

## Number list

Every number in the CSV appears, labelled with `name`, under its `collection`; if blank, 7001-7999 go to Other Ancient Coins, 8001-8999 to Other World Coins, and all else to Others. Other Ancient Coins, Other World Coins and Others always come last. Run `python Builders/build_all.py` after editing. A ticket is made only once a row has an item or text.

## Links (Builders/Assets/ticket_info.csv, ticket rows)

- `link1` to `link5`: Instagram post for items I to V; blank shows "Not posted".
- `doc1` to `doc5`: Google Drive share link for items I to V; blank shows "No document".

After editing, run `python Builders/build_all.py`.
