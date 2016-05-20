This internal page contains guidelines for outside contributors helping with the management of issues on the bugtracker.


# Basic rules
- Don't be afraid to make mistakes when handling issues. Nothing terrible can happen, and it's all fixable anyway.
- Repositories: never push to the odoo/odoo repository please - this requires explicit permission from core R&D team
- PRs: never merge PRs yourself (same as previous rule, basically)
- PRs: closing without merge, tagging/labelling, editing description, setting milestones, assigning is all OK.
- Issues: closing, reopening, tagging/labelling, editing, assigning, setting milestones is all OK.

# Issues
- Labels: the [meaning of labels](https://github.com/odoo/odoo/wiki/Contributing#meaning-of-labels) is explained in our contribution guide. Feel free to suggest changes as needed.
  - For now using explicit labels for series (8.0, 9.0, ..) would seem to represent a huge administrative burden and be basically redundant with the current convention in titles. And the convention can be used by every bug reporter.
- Guidelines for good bug reports are also in the [[Contributing]] guide.
- Issues that are redundant with their PR can be freely closed with an explanation.
- Assignation: you can directly assign a responsible Odoo developer if they were the last person to modify the problematic code, or if you know this is their area of expertise (e.g. @qdp-odoo for accounting, @jco-odoo for stock/mrp, @rco-odoo for new api, @mart-e for translations, @sle-odoo for reports/web assets, @Gorash for the website editor, @qsm-odoo for themes/LESS/CSS, etc.)

# Pull Requests
- Never merge them
- You can close them without merging, with an explanation. You can close them and suggest resubmitting if they target the wrong branch (e.g. improvements proposed to a stable branch), or if they have zero chance of being ever accepted (e.g they touch hundreds of files for a useless improvement) [https://github.com/odoo/odoo/wiki/Contributing#what-does-stable-mean](https://github.com/odoo/odoo/wiki/Contributing#what-does-stable-mean) is the reference policy. Some other examples:
  - Coding styles / PEP8 changes should never be the subject of a PR 
  - A PR should address one single purpose and should be minimalistic.

# Help
Don't hesitate to ask @odony or @mart-e for help if you are unsure about something, as usual. And don't hesitate to act anyway if they don't answer fast enough. You can always drop a note/mention and ask us to review later.