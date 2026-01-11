# CSE247B Skill

I created an agent skill for this class. It updates your overview.md and task markdown files in their respective project directory within the `cse247b_reports_w26` repository. [Here](https://www.youtube.com/watch?v=-2sGAlzFbRs) is a video demonstration/tutorial if you need it.

## Setup

- Have the `cse247b_reports_w26` repo cloned on your computer somewhere.
- Add the skill folder (`cse247b`) to your project folder (not the cloned `cse247b_reports_w26`). This will be either `.gemini/skills`, `.codex/skills`, or `.claude/skills`. E.g. `.gemini/skills/cse247b`. For skills to work with gemini, you must be on the **preview version** (`npm install -g @google/gemini-cli@preview`).
- When loading your agent CLI tool of choice (using your project folder as the CWD), make sure to include the `cse247b_reports_w26` folder as context. For example, if your cloned `cse247b_reports_w26` folder is *next* to your project folder:
	- Gemini: `gemini --include-directories ../cse247b_reports_w26`
	- Codex: `codex --add-dir ../cse247b_reports_w26`
	- Claud Code: `codex --add-dir ../cse247b_reports_w26`
- Make sure your project's folder name is related to the Professors project abbreviations (ie hhds project should be something like `HHDSGraph`, or literally just `hhds`).

## Usage

- Say something like "Create an n week long task" or "Create n week long tasks for a group of 2". Will generate respective task files, such as `task.md` or `taska.md, taskb.md`, populated with relevant real next steps to your project (it does research).
- Say something like "I have completed taska" or "I have completed my task" and it will automatically move the respective `task[a].md` into the completed folder (with the proper number sequencing) and generate you a new `task[a].md` with relevant next steps.