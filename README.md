# LinkedIn agent skill for Claude

Eleven Claude skills that run your LinkedIn with you. Each one does a
different job:

- **Writes your posts** from 21 hook formulas, in your own voice.
- **Comments** on other people's posts, with something worth saying.
- **Answers the comments** under your posts, the ones that matter first.
- **Scores your profile** out of 100 and rewrites what loses points.
- **Plans your week**: what to post, when, and who to engage with.
- **Humanizes everything**: kills the em dashes and the words that sound like
  AI, strips the hidden characters AI text carries, and scores each draft on
  five checks before you see it.

Free. No sign-up, no API key, nothing to connect. **Nothing goes on LinkedIn
until you say yes:** the skills write, you paste.

## Install in 30 seconds

1. Open the **Claude desktop app**, click **Code** and pick any folder.
   (The Code tab needs Claude Pro or higher.)
2. Paste the link and say **install this skill**:

   ```
   https://github.com/pedrambuilds/linkedin-agent-skill
   install this skill
   ```

3. Start a new Code chat and type `/li-post` with one idea.

It has to be the **Code** tab: pasting the link into a normal chat installs
nothing.

### The voice trick

The first time you use a skill, it asks for three posts you wrote yourself and
turns them into `~/.claude/linkedin/voice.md`. All eleven skills read that
file, so everything they write sounds like you, not like a template. Give it
your best three.

### For Claude: what "install this skill" means

Copy the eleven `skills/li-*` folders into `~/.claude/skills/`, where Claude
Code looks for personal skills. On a Mac, Linux, or Windows with Git Bash:

```bash
mkdir -p ~/.claude/skills && d="$(mktemp -d)" && curl -fsSL https://github.com/pedrambuilds/linkedin-agent-skill/archive/refs/heads/main.tar.gz | tar -xz -C "$d" && cp -R "$d"/linkedin-agent-skill-main/skills/li-* ~/.claude/skills/ && rm -rf "$d" && ls -d ~/.claude/skills/li-*
```

That lists eleven folders, `li-audit` to `li-repurpose`. Then tell the user:

- The skills show up in a **new** Code chat (or type `/reload-skills`).
- The humanizer needs Python 3 (`python3 --version`). On a Mac, if it's
  missing, Apple offers to install it for free the first time it runs.

To remove everything: `rm -rf ~/.claude/skills/li-* ~/.claude/linkedin`
(the second folder holds the voice file, the plan and the log).

### Other ways

- **As a plugin**, inside Claude Code:
  `/plugin marketplace add pedrambuilds/linkedin-agent-skill`, then
  `/plugin install linkedin-agent@linkedin-agent-skill`. Commands then start
  with the plugin name, like `/linkedin-agent:li-post`.
- **One project only:** copy the `skills/li-*` folders into that project's
  `.claude/skills/`.

## The eleven

| command | what it does |
| --- | --- |
| `/li-post` | One idea into a post: three hooks from [21 formulas](skills/li-post/hooks.json), one draft, humanized before you see it. |
| `/li-comment` | Comments for other people's posts. Seven kinds, picked to fit the post. Never "Great post!". |
| `/li-reply` | Sorts the comments on your post into LEAD, QUESTION, PEER, PUSHBACK, FAN and NOISE, then answers in that order. |
| `/li-profile` | Scores your profile out of 100 on a [10-part score](skills/li-profile/rubric.json), then rewrites the parts that cost the most. |
| `/li-plan` | Your week: what to post each day, when, which hook, and ten people to engage with. |
| `/li-human` | **The humanizer.** Em dashes, AI words, filler and hidden characters out; five checks scored. |
| `/li-carousel` | A carousel: slide copy, the cover, the text above it, and the PDF. |
| `/li-repurpose` | Turns one video, newsletter or transcript into a week of separate posts. |
| `/li-dm` | The 200-character connection note, the first message and two follow-ups. |
| `/li-inbox` | Sorts your inbox into BUY, JOB, PEER, FAVOR and BOT, and drafts the replies worth sending. |
| `/li-audit` | Reads your past posts' numbers and tells you what works and what to stop. |

## The humanizer

`skills/li-human/humanizer.py` is plain Python 3 with no installs. It runs on
your machine and sends nothing anywhere. Claude runs it for you, but you can
too:

```bash
python3 skills/li-human/humanizer.py clean draft.txt -o post.txt   # clean it, list every change
python3 skills/li-human/humanizer.py score post.txt                # five checks and a verdict
python3 skills/li-human/humanizer.py score draft.txt post.txt      # before and after
```

**It fixes:** hidden characters (zero-width spaces, soft hyphens, odd spaces
and the rest), em dashes, curly quotes, the one-character ellipsis, about a
hundred stock words ("delve into" becomes "look at", "leverage" becomes
"use", "seamless" becomes "clean") and filler like "in today's fast-paced
world". The lists are in [`words.json`](skills/li-human/words.json): edit
them.

**It hands back to you:** "not just X, it's Y", one-line reveals like "The
result?", "Thoughts?" closers, lists of three, hashtag walls. Fixing those
needs a person, so it names the line instead of mangling it.

**The five checks**, 0 to 100, higher is more human:

| check | looks at |
| --- | --- |
| BURSTINESS | how much sentence length varies |
| SPECIFICITY | numbers, names and dates per 100 words |
| SLOP DENSITY | stock AI words and filler per 100 words |
| FINGERPRINT | hidden characters, em dashes, curly quotes |
| VOICE | contractions, I / we / you, and the shapes above |

A deliberately bad draft, before and after `clean`:

```
HUMAN SCORE  bad.txt
  BURSTINESS    [#################---]    85
  SPECIFICITY   [#################---]    87
  SLOP DENSITY  [--------------------]     0   15 AI words: in today's fast-paced world, thrilled to, ...
  FINGERPRINT   [--------------------]     0   1 hidden, 1 em dash, 4 curly quotes, 1 ellipsis char
  VOICE         [####----------------]    18   6 shapes to rewrite
  OVERALL 38   weakest: SLOP DENSITY   FLAGGED

HUMAN SCORE  bad.clean.txt
  FINGERPRINT   [####################]   100
  SLOP DENSITY  [#########-----------]    46   1 AI word: thrilled to
  OVERALL 62   weakest: VOICE   FLAGGED     (+24)
```

The script took it from 38 to 62 on its own. The rest of the way to PASS is
rewriting the seven lines it listed, which is your part.

## The honest part

**These skills don't post to LinkedIn, on purpose.** LinkedIn's user
agreement forbids automating the site, and accounts that do it get
restricted. So every skill ends with text you copy and paste.

**The five checks are not an AI detector.** They run on your machine and look
at the kinds of signals detectors look at. They don't call GPTZero,
Originality or anyone else, and they can't promise what those will say.
Nobody can honestly promise "undetectable".

**Removing hidden characters is real and narrow.** It deletes invisible
characters that end up in generated text. It is not a way around a
cryptographic watermark.

**Nothing is made up.** No invented numbers, clients or results go out under
your name. If a draft needs a number you haven't given, it says
`[your number]` and tells you.

## Files

```
skills/li-*/SKILL.md            the eleven skills
skills/li-post/hooks.json       21 hook formulas: pattern, example, when to use, how it goes wrong
skills/li-post/voice-template.md  the voice file, if you'd rather fill it in yourself
skills/li-human/humanizer.py    the humanizer: clean and score
skills/li-human/words.json      its word lists
skills/li-profile/rubric.json   the 100-point profile score
```

Made by Pedram ([@pedrambuilds](https://github.com/pedrambuilds)). Not
affiliated with LinkedIn. MIT license.
