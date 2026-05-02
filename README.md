# website-discovery

A Claude skill that turns Claude into a senior digital strategy consultant. Claude will conduct a structured, two-way discovery interview with a client about their website project, then output a complete Markdown specification document that another Claude session can use to actually build the site.

## What it does

- Acts as a senior web agency consultant
- Asks one question at a time across nine structured sections (business context, goals, audience, functionality, design, content, SEO/marketing, technical requirements, wrap-up)
- Answers the client's questions back with real recommendations and reasoning
- Produces a complete, self-contained Markdown spec at the end — ready to hand to a development-focused Claude session

Budget and pricing are explicitly out of scope.

## Installation

### Claude Code

Drop the `website-discovery/` folder into your skills directory (e.g., `~/.claude/skills/`).

### Claude.ai / Cowork

Package the skill into a `.skill` file using the `skill-creator` tool, then upload it through the skills UI.

### Manual use

If you don't want to install it as a skill, just paste the contents of `SKILL.md` (everything after the YAML frontmatter) into a fresh Claude conversation as the first message. Claude will pick up the role and start the interview.

## Output

When the conversation wraps, Claude produces a Markdown spec inside a fenced code block. Save it as a `.md` file and load it into a fresh Claude session to drive development.

## Sections covered

1. Business context
2. Goals & success metrics
3. Target audience
4. Site type & functionality
5. Design & user experience
6. Content
7. SEO & marketing
8. Technical requirements
9. Open questions & wrap-up

## Final spec includes

Project overview, business background, goals, audience personas, sitemap, page-by-page requirements, functional requirements, design direction, content plan, SEO/marketing requirements, technical specification, implementation notes, open questions, and suggested first steps for development.
