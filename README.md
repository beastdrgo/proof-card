# Proof card

Checks the skills on a developer's CV against their public GitHub code.

For each skill it shows the file, the line and the code behind it, plus a question to ask on the call. Before counting anything, it checks whose work each repository is.

## How it works

1. Reads the person's public repositories through the GitHub API.
2. Checks authorship from the commits, the licence and the README. Someone else's work isn't counted.
3. Looks for each skill with a fixed rule, such as a line that calls the Gemini API. No AI is used to decide.
4. Marks each skill as shown, partly shown or not public.

"Not public" isn't a mark against anyone. It means the work may be private, so it becomes a question for the call.

## Limits

- It can't judge how good the code is.
- It reads up to 20 repositories and 24 code files in each, so it can miss things.
- GitHub allows 60 free requests an hour, which is about one full check.

## Run it

Open `index.html` in a browser. There's nothing to install.

Built by [Mohammed Afzal](https://mohammedafzalportfolio.vercel.app) with help from Claude.
