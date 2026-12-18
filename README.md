# Max's setup for Claude Code and Codex

From the video "Stop using AI just as a chatbot". Three things: project instructions, skills, and a check your AI has to
pass.

**What is tested:** the whole example below ran in Codex 0.153.0 on a Mac on 17 December 2026. The same run in Claude Code is
still to come; until then, the Claude Code steps follow its official documentation. Nothing here was tested on Windows.

**You need:** one of the two tools and [Node.js](https://nodejs.org) 20 or newer for the tests.

| | Claude Code | Codex |
| --- | --- | --- |
| Get it | [Install guide](https://code.claude.com/docs/en/setup) | [ChatGPT desktop app or command line](https://learn.chatgpt.com/docs/quickstart) |
| Plan | Paid plan or API account; the free claude.ai plan does not include it | Depends on your ChatGPT plan: [current limits](https://learn.chatgpt.com/docs/pricing) |
| Reads your instructions from | `CLAUDE.md` | `AGENTS.md` |
| Looks for skills in | `.claude/skills/` | `.agents/skills/` |
| Start a skill | `/plan-build-verify` | `$plan-build-verify` |

## Step 1: Give it project instructions

**Start with the demo, in a new empty folder.** Do not copy the starter into a project you already have: files with the same
name would be overwritten.

1. On this page choose **Code → Download ZIP** and unpack it.
2. Open a terminal in the unpacked folder and create the demo folder. The command stops if the folder already exists.

   Mac or Linux:

   ```bash
   mkdir ~/max-setup-demo && cp -R starter/. ~/max-setup-demo/
   ```

   Windows PowerShell:

   ```powershell
   New-Item -ItemType Directory "$HOME\max-setup-demo" -ErrorAction Stop; Copy-Item -Recurse starter\* "$HOME\max-setup-demo"
   ```

3. Open `max-setup-demo` in Claude Code or Codex. It holds a small page of a made-up bakery to practise on.

What you copied:

| File | What it does |
| --- | --- |
| `AGENTS.md` | The instructions: what the project is, your rules, what "done" means |
| `CLAUDE.md` | One line, `@AGENTS.md`. Claude Code then reads the same instructions. One text, two tools |
| `plan-build-verify` | The skill, once for each tool: in `.claude/skills` and in `.agents/skills` |
| `settings.json` in `.claude` | Claude Code only: two rules against opening `.env` files. It allows nothing in advance |
| `package.json` | Makes `npm test` work. No packages to install |
| `index.html` | The practice page. It loads its fonts from Google |

The tool may ask whether you trust the folder. Look at the files first, and say yes only when you know what is in it.
Codex can open a folder without Git as read-only; choose workspace access for this folder only when it offers it.

### Adding it to a project you already have

Never copy the whole starter. Back up first (a Git commit, or a copy of the folder). Then go file by file:

| If your project already has | Do this |
| --- | --- |
| `AGENTS.md` or `CLAUDE.md` | Keep yours. Add only the lines you want from ours. If you have just `CLAUDE.md`, put them there and skip `AGENTS.md`, unless you also use Codex |
| `package.json` | Keep yours, with your own test command and dependencies. Do not copy ours. Write **your** test command into your instructions in place of `npm test` |
| `settings.json` in `.claude` | Keep yours. Add our two `deny` lines to your `deny` list if they are missing. Never remove a stricter rule |
| A skill called `plan-build-verify` | Keep yours, or give our folder and its `name` line a new name |
| `index.html` | Do not copy ours |

Files you don't have yet can be copied one at a time. Afterwards compare with your backup and run your own tests.

### Making the instructions yours

Open `AGENTS.md` and replace the two lines about the bakery: what you are building, and who uses it.
Keep it short. Write down only what the AI cannot see in your files: your rules, your commands, what "done" means. When
it gets the same thing wrong twice, add a line. Both makers recommend this
([Claude Code](https://code.claude.com/docs/en/best-practices), [Codex](https://learn.chatgpt.com/guides/best-practices)).

**Check it:** ask "Which project instructions did you load?" In Claude Code, `/context all` lists the files.

## Step 2: Add the right skills

A skill is a folder with a `SKILL.md` file: instructions the AI opens only when the task needs them. The starter has one,
`plan-build-verify`. Start with that. Add others when you have a real use for them:

| For | Skill | Licence | What we did with it |
| --- | --- | --- | --- |
| Design | [Hallmark](https://github.com/Nutlope/hallmark) | MIT | Built the bakery page in the video |
| Development | [Matt Pocock's skills](https://github.com/mattpocock/skills), for example `tdd` | MIT | Read, then installed in our own software work |
| Testing | [Playwright CLI](https://github.com/microsoft/playwright-cli) | Apache-2.0 | Tested the order form in a real browser |
| Video editing | [HyperFrames](https://github.com/heygen-com/hyperframes) | Apache-2.0 | Part of our video workflow |

Each project explains its own installation for Claude Code and Codex. We are not affiliated with any of them.

**Before you install a skill**, open its `SKILL.md`. A skill can contain commands that run on your computer. Look for:

- a line `allowed-tools`: it lets the skill use those tools without asking you;
- scripts, downloads, or requests for passwords and keys;
- who publishes it, and when it was last updated.

If you don't understand a part, ask your AI to explain the file before you install it. Popular does not mean safe.

## Step 3: Plan, build, test, verify

Say what you want, and name the skill. This is the exact request we tested:

> Use the plan-build-verify skill. Add a pre-order form to the bakery page: name, pickup day, pickup time, number of
> loaves. We are open Tuesday to Sunday, 7:00 to 13:00. One order is 1 to 12 loaves. A wrong order shows a friendly
> message; a good order shows a confirmation.

You should see four things: a `PLAN.md` with checks, tests that fail first, tests that pass, and the plan marked line by
line with evidence. Then try it yourself. Open the page and make a wrong order on purpose.

`npm test` with **0 tests** also looks green. It means nothing was checked.

**What happened when we ran it** (17 December 2026, the page of a made-up bakery):

| | Codex 0.153.0 | Claude Code |
| --- | --- | --- |
| Plan, then tests that fail | 6 checks, 6 tests, all failed first | not run yet |
| Tests at the end | 6 of 6 passed | not run yet |
| Time | 1 min 36 s | not run yet |
| Our own check in a browser | 40 loaves refused, 4 confirmed; 6:59 and 13:01 refused, 13:00 accepted | not run yet |
| What it said it could not check | Look on a real phone, screen readers, opening by double-click | not run yet |

Your result will look different: the AI writes it anew every time.

The form only checks the details. It does not send orders; that needs a server, and Codex said so on the page.

## Keep it safe

- **Stay with the default permissions** while you learn. Say no when you don't understand a request.
- **Keep passwords and keys out of the folder.** That is the best protection.
- **What our `.env` rules do and don't do.** In Claude Code they stop its own file tools, and shell commands it recognises, such
  as `cat`, from opening `.env` files ([documentation](https://code.claude.com/docs/en/permissions)). They do not cover every
  other way: a script or program the AI starts can still read the file. They also don't cover secrets in files with other
  names, and they do nothing in Codex, where the line in `AGENTS.md` is only a request.
- **Codex:** keep the sandbox on `workspace-write` and approvals on `on-request`. It then asks before it changes files outside
  your folder or uses the network ([documentation](https://learn.chatgpt.com/docs/agent-approvals-security)).
- Never use the options that skip all permissions.
- Work on a copy, or save your project with Git before you start.
- You are still responsible for the result, above all with payments, personal data and anything you publish.

## Sources

Official pages, read on 17 December 2026: [CLAUDE.md and AGENTS.md in Claude Code](https://code.claude.com/docs/en/memory) ·
[skills in Claude Code](https://code.claude.com/docs/en/skills) · [permissions](https://code.claude.com/docs/en/permissions) ·
[AGENTS.md in Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) ·
[skills in Codex](https://learn.chatgpt.com/docs/build-skills) ·
[OpenAI on shorter skills and instructions](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)

Good to know: newer versions of Claude Code (2.1.277 and later) can read `AGENTS.md` directly when there is no `CLAUDE.md`. The
one-line `CLAUDE.md` keeps it working everywhere.

Max is an AI-generated presenter of THE FINDERS. Claude Code is a product of Anthropic, Codex of OpenAI; we are not
affiliated with them. No affiliate links on this page.

You may copy and change the files in `starter` for your own projects. They come without any warranty.
