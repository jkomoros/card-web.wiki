This page documents advanced functionality of the card-web app that is not immediately obvious, or only visible to admins or editors.

For basic features that all users can use, see https://medium.com/@komorama/how-to-use-thecompendium-cards-ee8660b16b11

# Advanced Functionality

## Linking to other cards

When you're editing a card and have selected some text, if you hit Cmd-Shift-K, instead of showing a normal dialog to ask for the URL to point to, it pops open a search dialog box to find the card you want to link to. Just select the thumbnail of the card you want to link to.

If you don't see any existing cards, you can click the plus button at the bottom of that dialog and it will automatically create a new stub card and link to it with that title. This is a great way to stub out ideas you want to develop more, since new cards are unpublished by default, so only you will see that there's even a link there.

## Content Editable

When editing cards, you can edit the body text in the field marked body, or you can edit the text live on the card. Editing it live on the card is the preferred way because there are fewer bugs. You can use keyboard shortcuts:

* Ctrl-B : Bold
* Ctrl-K : link selected text to non-card link
* Ctrl-Shift-K : find a card to link to (see below section)
* Ctrl-I: italics
* Ctrl-7: bullets
* Ctrl-8: numbered list

Note that the body editing via content editable has a number of [known issues](https://github.com/jkomoros/card-web/issues?q=is%3Aissue+is%3Aopen+label%3Acontenteditable+).

## Inbound Links

In the card info panel, it prints out cards that link to this one. Cards that link to this one, but where this card does not yet link back to it, are shown in bold.

## Similar cards / Suggested Tags

The web-app will automatically suggest tags and similar cards for editors. While you're editing, you'll see a 'Similar Cards' list in the card-info panel to the right, and a 'Suggested Tags' in the editor itself. The similar cards list skips links and inbound_links for the card. The suggested tags skips tags that are already on the card. The overlap detection is done via looking for the most distinctive words on cards and seeing how they overlap with the current card.

# Important Concepts

## Published

Cards by default are only visible to their creator. It is not until they are **published** that they are visible to others who have view privileges for the app. For users who can view them, unpublished cards show up as gray cards, and links to them show up as red. For users who cannot view them, the app pretends they don't exist (their data is literally not downloaded to the client), and links to them render as though there is no link.

When you're ready for a card to be visible to other viewers, hit the publish button.

## Card id, name, and slugs

Each card has a single id, which is set at creation time and never changes. The card's id is the foolproof way to find the card; it is how cards link to other cards, among other things. But the id is often a string like `c-123-abcdef`, which is not pretty or memorable. For that reason, cards can also have 0 or more `slugs`, which are prettier strings like `complex-vs-complicated`. A slug once added can never be removed (since external links might point to it). A card can be navigated to by using its id or any of its slugs. A card also has a **name**, which is the default identifier to show for it. Typically this name is the first slug set. The name is what will canonically be shown in the URL when the card is being viewed.

When editing a card, you can hit the '+' button next to the card id or slug to add a new one. The text next to that button is a (hidden) drop down, allowing you to switch to any of the identifiers. When you add a new slug, the webapp defaults to setting it to be the card's name.

## Sections and Tags

Every card exists in the context of a single **section**. A section is a named **ordered** list of cards, and includes an ordinal so it can be sorted compared to other sections. The default set of cards is known as `all` and contains the concatenation of all cards in each section, with each section sorted by their ordinal. Thus, the order of cards within their parent section is important for the default ordering of the cards whenever they are shown. Other collection features will filter cards out of the main collection, or in some cases override the default order to sort them in a new order.

It is possible to have cards that are part of no section. These cards are known as *orphans* and they don't show up by default in any collection, and are only visible when they are navigated to directly.

**Tags** are like sections, except that they are **unordered**. Instead, they merely contain the set of cards that are affiliated. Tags thus can be used as filters. Tags also display underneath a card and in the card info panel. When a user clicks on them, they'll be taken to the same card, but in the context of that collection

## Substantive

When you edit a card, there's a box for 'Substantive'. This should be checked if the edit you're doing changed enough that someone might conceivably want to read the card again. Its meant to differentiate between edits that are minor or typo-fixing and edits that add content. Certain types of edits, like changing the section of a card or toggling whether it is published, automatically turn on the substantive box.

The only real difference for substantive edits is that un-substantive edits are ignored when doing sorts based on recent.