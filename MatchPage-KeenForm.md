## Design Intent

### GameSelect
Allow  Player to nominate a Game for the Match.

Changing the Game selection causes the list of [SVID](https://github.com/nworbnhoj/qwikgame/wiki/Glossary#svid)'s to update (Server JSON call)


### VenueInput
Allow a Player to nominate a venue for a Match.
This input is associated with a list of [SVID](https://github.com/nworbnhoj/qwikgame/wiki/Glossary#svid)'s (Name | Locality) for the currently selected Game. The Player can type a description of the Venue, or select from the [SVID](https://github.com/nworbnhoj/qwikgame/wiki/Glossary#svid) list (which narrows as the Player types).

The list is narrowed as the Player types. The Player can select a [SVID](https://github.com/nworbnhoj/qwikgame/wiki/Glossary#svid) from


### VenuePin


### HourSelect



### InviteFriends



### InviteRiva

### Submit
When a Player submits this form with a [SVID](https://github.com/nworbnhoj/qwikgame/wiki/Glossary#svid) in the VenueInput, then a new Match with Keen status will be created immediately. However, if the VenueInput contains a simple typed description, then the LocatePage will be presented next.

When a Player submits this form with HourSelect containing hours in both Today and Tomorrow, then 2 new Matches with Keen Status will be created.

