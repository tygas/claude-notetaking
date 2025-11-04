Slash Commands that handle everything:

- /day - Brain dump thoughts → auto-creates topic notes + [[wiki links]] everything

- /new - Create topic with proper structure, frontmatter, suggested connections

- /research - Topic → web search → formatted note with sources

- /resource - Article/video URL → summarized note with smart linking

- /answer - Query entire vault, get answer with auto-links

- /task - Minimal todo.md checklist

The magic:

Aggressive auto-linking. Claude Code reads my vault, automatically wraps every noun/concept in `[[ ]]`. Graph View exploded from isolated notes → dense network.

Example:

Before: 15-20 min creating daily note, copying template, manual topic creation, manual linking

Now:

/day "Call with team about AI features. Worried about MVP scope vs quality. Oracle Cloud migration priority."

Claude Code: Creates daily note + 4 topic notes (AI Features, MVP, Quality vs Quantity, Oracle Cloud) + all wiki links + related topic suggestions

Time: 15 seconds.

Results:

- 10x faster note creation

- 5x more graph connections

- Zero friction capturing ideas

- Consistent structure (templates auto-applied)

Setup:

- CLAUDE.md defines vault rules

- .claude/commands/ folder = slash command definitions

- Each command = markdown file with prompt template

Respects flat Topics folder, MOCs for hubs, heavy interlinking.

Happy to share command templates if interested.