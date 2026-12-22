# personal-linkedin-post

A Claude skill that writes one researched, fact-checked LinkedIn post for your personal profile, in your voice, and learns from how each post performs.

It works for anyone: a founder, a marketer, an engineer, a consultant. You tell it who you are, what industries your readers work in, and whether there's a company you want to talk about. Everything else comes from research and from your own posts.

## What it does

1. **Learns who you are.** On the first run it asks four quick questions: your role and industries, any company your posts should focus on, what you can speak to from experience, and how you write.
2. **Audits your LinkedIn.** With Claude in Chrome, it reads your recent posts and their analytics: impressions, reactions, comments, and who saw them. It scores each post on engagement per 1,000 impressions and checks whether it reached the right audience or just a big one.
3. **Learns from your edits.** It compares what you published against the draft it gave you. Lines you cut twice stop appearing. Phrases you add become part of your voice.
4. **Asks before it writes.** You bring an idea or a link, ask for suggestions, or let it pick. Then it asks two questions: what you've seen first-hand that connects, and which stance you'll stand behind.
5. **Researches every idea.** It suggests only ideas it can source, from official releases, wire services and trade press. Each idea must pass a novelty test: if your readers would think "obviously", it gets dropped.
6. **Writes with a structure built for comments.** One point per post, a hook that names the topic, proof the reader can picture, and one built-in reason to reply (a stance, a pick-a-side question, an unfinished list).
7. **Strips AI tells.** No em dashes, no "it's not X, it's Y", no throat-clearing, no pull-quote endings. Every draft has to score 40/50 on a directness, rhythm and authenticity check.
8. **Fact-checks twice.** Pass one checks every claim against an official source and an independent outlet. Pass two re-reads the final draft against those sources. Every number and quote is credited inside the post, so the person posting never carries the risk of a wrong figure.
9. **Delivers a paste-ready post** with a visual suggestion, a numbered source list and a fact-check log.

## What you need

- Claude with web search
- Claude in Chrome (optional), so the skill can read your LinkedIn analytics. Without it, paste your numbers or a screenshot.
- The stop-slop skill (optional). Its core rules are already built in.

## Install

Download `personal-linkedin-post.skill` (a zip of the skill folder) and add it to Claude as a skill, or copy the `personal-linkedin-post` folder into your Claude Code skills directory. See Anthropic's documentation on skills for the current steps on your plan.

## Use

Ask Claude for a LinkedIn post in plain words:

> Write my LinkedIn post for this week.

> I want to post about this article: [link]

> Suggest three post ideas about AI in retail.

The skill runs one post at a time. Ask for another in the same session and it skips the audit and keeps going.

## Your profile

Your profile (setup answers, performance log, voice rules, last audit date, drafts) is saved as `linkedin-profile-<your-name>.md` at the end of each session. Attach it next time so the skill picks up where it left off. Profiles never live inside the skill folder, so you can share the skill without sharing your data.

The skill audits on your first run. After that, it checks for new posts only when it's been two or more days since the last audit.

## Rules it follows

- First-person experience comes only from your answers. It never invents "a customer told me".
- One direct quote per post, word for word, under 15 words.
- Opinions are marked as yours. Facts are credited to their source in the sentence.
- Public companies can be named when the facts are sourced. Competitors are never attacked. Partners appear only in a positive light.
- Closing questions must name specific options from the post. "Thoughts?" and "Agree?" are banned.

## Credits

The writing framework draws on public LinkedIn advice from Christian D. (@dibratto: funnel mix and the CPIO build), Shafali Jain (@shafali.jain25: the POST framework and story thread) and Miti Shah (@mitismoments: four post formats and hook formulas), combined with a research-first workflow and the stop-slop rules for removing AI writing patterns.

## License

MIT
