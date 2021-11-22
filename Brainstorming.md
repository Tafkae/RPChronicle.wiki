# Goals and Direction

*Cherry-picked and paraphrased from [here](https://spin.atomicobject.com/2020/01/24/new-software-project-questions/)*

### 1. What problem am I trying to solve? Why?

> Whenever I play in a tabletop role-playing game (Dungeons and Dragons, etc.), I take voluminous notes. The other players and even GMs have said they find my notes useful, since I tend to take note of names, places, times, details, and funny dialogue that would otherwise be forgotten. So, I decided I'd like to clean them up and publish them for easy access.  
> 
> My objectives 

2. **Do other tools exist that would solve this problem? If so, how is this different?**
3. **Are there other products or tools that I can, should, or need to integrate with?**
4. **What does success look like, and how will we measure it? (How do I know when it's complete?)**
5. **Who will use this tool?**
6. **What value am I providing to users? Why would others be inclined to use the tool I'm creating?**
7. **What risks exist if a poor-intentioned user has access to the product?**
8. **Will I have access to users for research and testing?**
9. **What should the timetable be for this project? What key dates exist?**
10. **What are the expected deliverables?**
11. **Will this be a solo project, or will I be collaborating with anyone?**

# Audience

## Intended users

- Who, theoretically, will be using RPChronicle as their chronicling tool?
  - ~~Obviously nobody's going to use it in practice, but shhh~~
- It's designed for GitHub Pages, so presumably they have a GitHub account.
- Might be the Game Master, a player, or more than one member of the group.

## Skills needed

What skills does a user of RPChronicle need?

- Markdown (beginner)
- GitHub Pages (beginner)
- *(What else?)*

## Tools / software needed

- Can you use/maintain an instance of RPChronicle *without* a Git client?
  - You can modify Markdown files straight from the browser, I think, so conceivably yes?
  - But that would be pretty minimal, you'd have to use outside hosting for images for instance.

# Technical

## Sitemap

How will the finished site be structured?

## First-time setup

- What's the *minimum* info needed to set up a campaign chronicle?
- How should the user provide this info? (Form page?)

## Modifying campaigns

- How should the user add/modify/remove campaigns, PCs, NPCs, etc?
- What should happen to removed entries?

## Chronicling

- How should the user create a new Chronicle entry? Edit an existing one?
- I want the process to be as streamlined as possible, so it doesn't take up too much time for the person chronicling.

## Choosing themes

- Visual themes should be assigned *per campaign*, not just one for the whole site. (Like, if the user has a DnD campaign and a Shadowrun campaign, they may not want those chronicles to look the same.)
- How should the user switch between themes?
- How should the user customize themes?

## Images

- How should the user upload images?
- How should the user add images to a character page, chronicle entry, CSS theme, or what have you?
  (I mean probably just via Markdown, but how do we make them look nice / scale properly / integrate with themes?)

## Tooltips

- How should these be implemented just in general?
  - Where should the info in tooltips be stored?
  - How should the user add/modify/customize them?
- I want them to be auto-generated at build time. How do I do that?
- How do I ensure they don't take over the entire entry?
  (Probably only generate one instance of each tooltip, the first time its trigger term occurs in the text.)

## Multi-user content management

- If more than one person is providing content for the site, how does each user make submissions?
  - What kind of content is submittable? (Comments? Annotations? Character profiles?)
  - What makes this better than sharing campaign notes through a Google Doc?
- Do users need a GitHub account to contribute?
  - Ideally no - I want basic contribution (e.g. chronicling, player journals, character pages) to be usable even by players (or GMs) with no proficiency in GitHub.
  - But in that case, how is content actually managed? Do I need a full-blown CMS up in here?
- What options should the site admin have for content moderation?

# Visual

## Overall design

What should the overall site look like? How should it be laid out visually?

## Landing page

- What should the landing page (with links to campaigns) look like?
- How does it look with/without artwork?

## PC list

## NPC list

## PC profile pages

- What should individual PC profiles look like?
- I'm thinking like a character sheet, but it doesn't need *all* the data a character sheet would have, necessarily.
- (Unless we want that.)

## Tooltips

- What should tooltips look like?
- What terms should have them?

## Chronicle entries

- What should chronicle entries look like?
- Paginated, or one long scroll? (Or have the option to choose either?)
  - If paginated, can the user manually insert page breaks? (Intuitively I'd do this at horizontal lines - does that require processing before it goes to Markdown parsing, though? Or after?)
