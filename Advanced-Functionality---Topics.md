This page documents advanced functionality of the card-web app that is not immediately obvious, or only visible to admins or editors.

For basic features that all users can use, see https://medium.com/@komorama/how-to-use-thecompendium-cards-ee8660b16b11

## Card id, name, and slugs

Each card has a single id, which is set at creation time and never changes. The card's id is the foolproof way to find the card; it is how cards link to other cards, among other things. But the id is often a string like `c-123-abcdef`, which is not pretty or memorable. For that reason, cards can also have 0 or more `slugs`, which are prettier strings like `complex-vs-complicated`. A slug once added can never be removed (since external links might point to it). A card can be navigated to by using its id or any of its slugs. A card also has a **name**, which is the default identifier to show for it. Typically this name is the first slug set. The name is what will canonically be shown in the URL when the card is being viewed.

When editing a card, you can hit the '+' button next to the card id or slug to add a new one. The text next to that button is a (hidden) drop down, allowing you to switch to any of the identifiers. When you add a new slug, the webapp defaults to setting it to be the card's name.

## Sections and Tags

Every card exists in the context of a single **section**. A section is a named **ordered** list of cards, and includes an ordinal so it can be sorted compared to other sections. The default set of cards is known as `all` and contains the concatenation of all cards in each section, with each section sorted by their ordinal. Thus, the order of cards within their parent section is important for the default ordering of the cards whenever they are shown. Other collection features will filter cards out of the main collection, or in some cases override the default order to sort them in a new order.

It is possible to have cards that are part of no section. These cards are known as *orphans* and they don't show up by default in any collection, and are only visible when they are navigated to directly.

**Tags** are like sections, except that they are **unordered**. Instead, they merely contain the set of cards that are affiliated. Tags thus can be used as filters. Tags also display underneath a card and in the card info panel. When a user clicks on them, they'll be taken to the same card, but in the context of that collection