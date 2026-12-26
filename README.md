# my agent setup

hey, i'm nathan. this is how i set up and configure the AI agents i use every day, including the ones helping me build my Spider-Man AI. copy whatever's useful.

## the main pieces

| what | why i use it |
|---|---|
| [OMP](https://github.com/can1357/oh-my-pi) | the coding agent i run in my terminal. it can use models from different companies in one place |
| Claude + ChatGPT models | one does the work, the other plans and reviews |
| Skills | short instruction files the agent opens only when it needs them |
| A private `agents` repo | plain text files about me, my projects and my machines, so agents don't start from zero |

## how it's configured

**1. short rules that always load.** [RULES.md](RULES.md) is how i want agents to work with me. every message pays for this file, so it stays small.

**2. skills for everything else.** a skill is a folder with a `SKILL.md`. the agent sees only its name and description, then reads the rest when the task matches. two of mine are in [skills/](skills):
- [learn](skills/learn/SKILL.md): when i correct the agent, it turns that into a rule or a skill so it doesn't happen again
- [watch-youtube](skills/watch-youtube/SKILL.md): lets the agent watch a YouTube video through Gemini (needs your own API key)

**3. different models for different jobs.** see [config.example.yml](config.example.yml). planning and review go to a different model than the one writing the code, so it isn't grading its own work.

**4. helper agents for bigger projects.** in [agents/](agents):
- [project-planner](agents/project-planner.md) turns an idea into a plan split into small pieces
- [project-researcher](agents/project-researcher.md) answers one narrow question and can't edit anything
- [packet-executor](agents/packet-executor.md) builds one piece, and only touches the files it was given

## if you're starting from scratch

1. install OMP, or use whatever agent you already have. most of these files are just text and work as ideas anywhere
2. copy `RULES.md` and rewrite it in your own words
3. use it for a week, and every time you repeat yourself, add a rule or a skill
4. only add helper agents once one agent stops being enough

in OMP these live in `~/.omp/agent/`: rules in `RULES.md`, config in `config.yml`, helper agents in `agents/`. my skills folder is set with `skills.customDirectories`.

stuck on something? DM me on instagram.
