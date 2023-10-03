# Coding Style

_...coming soon!_

# Commit Messages

Read about how to make good commit messages from [The Odin Project here](https://www.theodinproject.com/lessons/foundations-commit-messages) and [freecodecamp.org here](https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/).

If you're in a hurry, here are some guidelines from [freecodecamp.org](https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/):

- Capitalization and Punctuation: Capitalize the first word and do not end in punctuation. If using Conventional Commits, remember to use all lowercase.
- Mood: Use imperative mood in the subject line. Example – Add fix for dark mode toggle state. Imperative mood gives the tone you are giving an order or request.
- Type of Commit: Specify the type of commit. It is recommended and can be even more beneficial to have a consistent set of words to describe your changes. Example: Bugfix, Update, Refactor, Bump, and so on. See the section on Conventional Commits below for additional information.
- Length: The first line should ideally be no longer than 50 characters, and the body should be restricted to 72 characters.
- Content: Be direct, try to eliminate filler words and phrases in these sentences (examples: though, maybe, I think, kind of). Think like a journalist.

# Git Branch Naming Convention

- `<category>-<issue id>-<brief name>-<part #>`
- `feature-4-event-processing-01`

## Category
- `feature`: new feature
- `bug` : Code changes linked to a known issue
- `refactor`: Code refactoring
- `experiment`: Any new feature or idea that is not part of a release or a sprint. A branch for playing around.
- `documentation`: for writing documentation
- `chore`: for everything else (formatting, adding tests, cleaning useless code etc.)

## Issue ID
Each Github issue has its associated id (ex. 1, 2, 3) 