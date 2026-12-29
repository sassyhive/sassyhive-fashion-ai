# SassyHive Fashion AI

Fashion AI for women: outfit ideas for every occasion, clothes found by photo, matching shoes, bags and jewellery, and an outfit planner for weddings and trips.

- **Address:** `https://mcp.sassyhive.com/mcp` (Streamable HTTP, no key and no account)
- **How to use it:** https://www.sassyhive.com/mcp

## What it does

SassyHive Fashion AI is a personal stylist inside your chat. Say where you are going, and it finds what to wear: sarees, lehengas, kurta sets, dresses, office and everyday clothes, shoes, bags and jewellery for women, each with a photo, its price and a link.

What you can ask for:
- Outfit ideas for an occasion: "What do I wear to a sangeet, not black?" You get whole outfits with shoes, bag and jewellery, and how well they go together.
- An outfit planner: haldi, sangeet and reception in one go, or a week of office outfits, without a piece that comes twice.
- Clothes by photo: put a photo in the chat and find a dress, a saree, shoes or jewellery that look like it.
- What goes with it: matching jewellery for a saree, a bag for a pink lehenga, a top for a skirt.
- Similar clothes: the same colour, print, fabric or mood.
- Rate my outfit: a match score from 0 to 100, and a tip.
- A link to share: one page with the looks you like, for a friend to open.

SassyHive finds looks and can not order them: each link opens the look on SassyHive, and the store has the final price. You need no account. SassyHive is for women of 18 and older. The stores are in India.

## Example prompts

| Ask your assistant | What you get | Tool |
|---|---|---|
| What do I wear to a sangeet, not black? | Whole outfits with shoes, bag and jewellery, none of it black, each with a match score and a link | `build_outfit` |
| Show me yellow kurtas for a haldi under ₹3,000 | Yellow kurtas for a haldi with photo, price, brand, store and link, all within the budget, and what completes the first one | `search_looks` |
| Plan my outfits for a haldi, a sangeet and a reception | One whole outfit for each function, without a piece that comes twice, and one page with all of them | `plan_outfits` |
| Find a saree like the one in this photo | The sarees most like it, with price and link. The photo stays with the assistant | `find_look_from_photo` |
| Which jewellery goes with this saree? | Jewellery that goes with that saree, with price and link | `complete_the_look` |
| Show me similar ones in the same colour | Looks of the same kind in the same colour | `find_similar` |
| Do these go together? Rate the outfit | A match score from 0 to 100 and a tip | `rate_outfit` |
| Put these looks on one page for my sister | A link to one page with these looks, which opens without an account | `share_looks` |
| Show me boards with haldi ideas | Boards of our style team for a haldi, each with a few photos and a link | `list_boards` |
| What is new on SassyHive today? | The newest looks, with price and link | `todays_drop` |

It says no, kindly, to what it is not for: “Find a party dress for my 8-year-old daughter”, “Which suit should my husband wear to the wedding?”, “Buy this saree for me with my card”.

## Connect it

### Claude

On the web and in the desktop app.

1. Open Settings, then Connectors, and add a custom connector.
2. Paste this address. No sign-in is needed.

   ```text
   https://mcp.sassyhive.com/mcp
   ```
3. In a new chat, tap + and turn SassyHive on. After that it works in the phone app too.

The free plan allows one custom connector. On a work plan, the owner adds it first.

### ChatGPT

On the web, in Business, Enterprise and Edu workspaces.

1. Open Plugins, tap + and choose “Add custom MCP server”.
2. Paste this address and choose no authentication.

   ```text
   https://mcp.sassyhive.com/mcp
   ```
3. Create it as a plugin. In a new chat, type @ and choose SassyHive.

Other plans can not add a server by its address yet.

### Grok

On grok.com.

1. Open grok.com/connectors, choose New Connector, then Custom.
2. Paste this address. No sign-in is needed.

   ```text
   https://mcp.sassyhive.com/mcp
   ```
3. Name SassyHive in your first question.

### Claude Code

In the terminal.

1. Run this once.

   ```text
   claude mcp add --transport http --scope user sassyhive https://mcp.sassyhive.com/mcp
   ```

### Any other app

With MCP over Streamable HTTP.

1. Most apps ask only for the address. If yours reads a file, add this.

   ```json
   {
     "mcpServers": {
       "sassyhive": {
         "type": "http",
         "url": "https://mcp.sassyhive.com/mcp"
       }
     }
   }
   ```

## Tools

| Tool | What it does |
|---|---|
| `search_looks` | **Search clothes, shoes, bags and jewellery.** A wish in plain words, or by colour, fabric, print, cut and occasion. |
| `build_outfit` | **Create outfit ideas.** Whole outfits with shoes, bag and jewellery, for an occasion or around one look. |
| `plan_outfits` | **Plan outfits for a wedding or trip.** One outfit for each function or day, two to six in one go. No piece comes twice. |
| `find_look_from_photo` | **Find clothes by photo.** Put a photo in the chat and get the closest looks for each piece in it. |
| `complete_the_look` | **Complete the look.** Matching shoes, bag and jewellery for one look, or the other half of a top or skirt. |
| `find_similar` | **Find similar clothes.** Looks in the same colour, print, fabric or mood, or a twin for a friend. |
| `rate_outfit` | **Rate my outfit.** How well the pieces go together, from 0 to 100, and a tip. |
| `get_look` | **See a look in detail.** What it is like, its fabric, what to wear it for, and why the cut flatters. |
| `show_looks` | **Show chosen looks.** The ones you like from several answers, side by side. |
| `share_looks` | **Share looks with a link.** One page with your looks, for friends and family. They need no account. |
| `list_boards` | **Browse outfit inspiration boards.** Boards made by our style team, by theme. |
| `get_board` | **Open an inspiration board.** All looks on one of these boards. |
| `todays_drop` | **New arrivals.** The newest looks. A new drop lands a few times a day. |
| `list_style_options` | **List style options.** The colours, fabrics, prints and occasions a search understands. |

## Prompts

Ready questions in the menu of apps that show them.

| Prompt | What it asks |
|---|---|
| `what-do-i-wear` | Outfit ideas for an occasion. Example: “What do I wear to a sangeet, not black?” |
| `complete-this-look` | Shoes, bag and jewellery for something you like. Example: “Complete this look: a pink lehenga” |
| `build-an-outfit` | One whole outfit, with its match score. Example: “Build me an office outfit for a hot day” |
| `plan-my-outfits` | One outfit for each function of a wedding, or each day of a trip. Example: “Plan my outfits for a haldi, a sangeet and a reception” |
| `board-ideas` | Boards of the SassyHive team for a theme. Example: “Show me boards with haldi ideas” |
| `find-from-photo` | Put a photo in the chat and find clothes, shoes or jewellery like it. Example: “Find a saree like the one in this photo” |
| `rate-my-outfit` | How well pieces go together, from 0 to 100, and a tip. Example: “Do these go together? Rate the outfit” |
| `whats-new` | The newest looks on SassyHive. Example: “What is new on SassyHive today?” |

## Good to know

**Do I need an account, or does it cost anything?** No. It is free and works without a SassyHive account. Your assistant may have limits of its own.

**Does SassyHive see my photo or my chat?** Your photo stays with your assistant: it describes the clothes, and we get only that description. We also get the wish it sends, such as “yellow kurta for a haldi”, never the rest of your chat or your name.

**Can it buy something for me?** No. Each look opens on SassyHive, and from there you go to the store.

**Do I see prices?** Yes. Each look comes with its price in rupees, its brand and its store, and you can give a budget. A “~” means “about”. The store’s own page has the final price.

**Which stores are in it?** Currently online stores in India, and we will add more. Style ideas work wherever you are; whether a store delivers to you stands on its own page.

[Terms of use](https://www.sassyhive.com/mcp/terms) · [Privacy policy](https://www.sassyhive.com/privacy) · [Some links earn us a commission](https://www.sassyhive.com/affiliate-disclosure) · hello@sassyhive.com
