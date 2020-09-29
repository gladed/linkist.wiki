Version 1.5.0 provides warning messages for links as explained below.

## Multiple Heads (Error)

Example:

```markdown
# [Horses](^5Z5i^)

## [Horses](^5Z5i^) // Duplicate heading

Some people like to ride [horses](^5Z5i^).
```

Having multiple heads for the same link ID means that Linkist doesn't know where to go when you follow the link. To resolve this, remove or replace all but one link on a line starting with `#`.

## Headless Link (Warning)

Example:

```markdown
Some people like to ride [horses](^5Z5i^). // No heading for "Horses"
```

If there is no link starting on a `#` then Linkist has nowhere to go when you attempt to follow the link. To resolve this, create a heading containing this link, or just attempt to follow it and Linkist will automatically create a new note.

## Weak Link (Info)

Example:

```markdown
# [Horses](^5Z5i^)  // Only appears here
```

Links are more valuable when they are connected to other notes. To resolve this, create links to it in other places.