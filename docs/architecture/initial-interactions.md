# Initial interaction sketches

The sketches show two interactions between the [components](components.md). The command and event names are working names.

## Opening the home page

![Opening the home page from the BFF chat list projection](../img/opening-the-home-page.png)

## Sending the first direct message

![Sending the first direct message and updating the BFF chat list](../img/sending-the-first-direct-message.png)

## Known risk

The chat list projection can lag behind chat creation. If the sender refreshes or returns to the home page before `messenger-bff` processes the update, the new chat may be missing. It appears once `messenger-bff` has applied the update and the list is read again. A direct update from Chats and Messaging removes the extra service hop and leaves a period where the projection can be behind.

## Open question

Should a new chat remain visible to the sender across a refresh while the projection catches up? A temporary chat entry, as in the `initChat` idea, is an option if that behavior is needed.
