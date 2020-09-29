Version 1.5.0 provides warning messages for links as explained below.

## Multiple Heads (Error)

![multipleheads](https://user-images.githubusercontent.com/53379/94511877-6b995100-01cf-11eb-8e88-7e2bc2e0595c.png)

Multiple heads for the same link ID means that Linkist can't tell which link to visit. To resolve, make sure there's only one heading line with this link ID.

## Headless Link (Warning)

![nohead](https://user-images.githubusercontent.com/53379/94511870-689e6080-01cf-11eb-9bb8-56391bbe5d67.png)

If there is no "heading" (a link starting on a `#`) then Linkist has nowhere to go. To resolve, create a heading line containing this link ID. Or, just attempt to follow it and Linkist will automatically create a new note for you.

## Weak Link (Info)

![fewlinks](https://user-images.githubusercontent.com/53379/94511984-b9ae5480-01cf-11eb-9ca7-7d25ec015b1a.png)

Links are more valuable when they are connected to other notes. To resolve this, create more links to it from other places.