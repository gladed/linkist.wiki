Version 1.5.0 provides warning messages for links as explained below.

## Multiple Heads (Error)

![multipleheads](https://user-images.githubusercontent.com/53379/94511877-6b995100-01cf-11eb-8e88-7e2bc2e0595c.png)

Having multiple heads for the same link ID means that Linkist doesn't know where to go when you follow the link. To resolve this, remove or replace all but one link on a line starting with `#`.

## Headless Link (Warning)

![nohead](https://user-images.githubusercontent.com/53379/94511870-689e6080-01cf-11eb-9bb8-56391bbe5d67.png)

If there is no link starting on a `#` then Linkist has nowhere to go when you attempt to follow the link. To resolve this, create a heading containing this link, or just attempt to follow it and Linkist will automatically create a new note.

## Weak Link (Info)

![fewlinks](https://user-images.githubusercontent.com/53379/94511984-b9ae5480-01cf-11eb-9ca7-7d25ec015b1a.png)

Links are more valuable when they are connected to other notes. To resolve this, create links to it in other places.