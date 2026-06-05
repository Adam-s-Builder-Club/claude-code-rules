# Claude Code Rules

What I would never do after 2,000+ hours in Claude Code, and what I do instead. This is the full version of the list from the video.

The one idea underneath all of it: the code was never the hard part. Being good with AI is giving it the right context and then reviewing its work. Code is the output, not the input. The input is taste and judgment.

## The rules

**1. I don't start from scratch. I keep a context file.**
A `CLAUDE.md` (or memory file) tells the agent what the project is, the stack, my preferences, and the constraints before I type a single word. It loads every session. The agent that knows your project beats the smarter agent that does not.

**2. I don't give vague instructions. I write a spec.**
Specific rules, banned moves, and a clear definition of done. "Make it better" gets you noise. "Do X, never do Y, done means Z" gets you the thing you actually wanted.

**3. I don't let it run blind. It verifies its own work.**
The agent writes its own tests, runs its own lint, and proves the build passes before it hands anything back. If it cannot show me green, it is not done.

**4. I don't accept "it works" on faith.**
Show me the passing output, or it did not happen. A claim is not evidence. The terminal is.

**5. I don't let it merge its own work. I review, I approve, I ship.**
The review is the entire job. That is where my judgment goes. Letting an agent merge unreviewed is how you ship confident nonsense.

**6. I don't push straight to production. It earns its way through staging.**
Prove it somewhere safe first. Production is not the place to find out.

**7. I don't drop a ten step task in one prompt. I break it into small, reviewable pieces.**
Small pieces are reviewable. Big ones hide mistakes. One concern at a time.

**8. I don't repeat myself. I write the rule down once.**
A correction said once and forgotten gets made again. I write it into the context file so it loads every session. The corrections I keep repeating become a skill, so the agent just knows next time.

**9. I don't manage six dashboards. I replaced them with plain text files.**
Buying a domain, sending an email as a specific account, pulling analytics, deploying. Each one is a skill, which is a plain text file with instructions. No tab switching, no dashboards.

**10. I don't treat it like autocomplete. It is a teammate that owns the outcome.**
Autocomplete finishes your line. A teammate takes the goal, plans, does the work, checks it, and brings back something done. Manage it like the second one.

## Drop this into your own CLAUDE.md

A starter you can paste at the top of a `CLAUDE.md` file in your project and edit:

```markdown
# Project context
- What this is: <one line>
- Stack: <languages, frameworks, services>
- I am on macOS / zsh. I dictate a lot, so be lenient on typos.

# How I want you to work
- Plan before you build. Show me the plan and wait for approval on anything non-trivial.
- Write tests and run them. Run the linter and the build. Show me the output.
- Smallest change that solves the problem. One concern at a time. No "while we're here" refactors.
- Never push to main and never deploy without me saying so.
- When I correct you twice on the same thing, propose adding it here as a permanent rule.

# Definition of done
- Tests pass, lint passes, build passes, and you have shown me the output.
```

## More

I teach this end to end, for free, in my Builder Club: https://www.skool.com/adams-builder-club-5635

Found a typo or want to suggest a rule? Open an issue.
