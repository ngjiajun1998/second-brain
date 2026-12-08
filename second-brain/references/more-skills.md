# Install more skills

Use this retrofit for an existing Second Brain. Read [Setup Step 7.1](../modes/setup.md#step-71-install-the-bundled-additional-skills) for the list of skills. For the company tools, use the company setup or machine guide.

Check the local installation for each requested skill using Setup Step 6.6. Offer missing prefixed skills whose names are free, including replacements for verified old-name installs. On approval, link or copy their folders from `<payload>/skills/` and verify the installed files against the payload, following the same step. Use its old-name check for each selection, even if the prefixed entry is already in place. If an entry belongs to another skill, leave it in place and say which name is occupied. A workflow can read the intended bundled `SKILL.md` directly.

Refresh the payload with `npx skills update -g second-brain`. On Windows, run Step 6.6 again for the copied entries you want to refresh.
