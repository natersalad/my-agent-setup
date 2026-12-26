# my agent setup

hey, i'm nathan. this is what i run every day, including to build my Spider-Man AI. i have a mac and a linux pc with a GPU, and both have mostly the same setup.

## my linux setup

the pc runs [CachyOS](https://cachyos.org), which is Arch with a lot of the setup and speed tuning done for you. the desktop is two projects from the same team:

- [Umbriel](https://github.com/noctalia-dev/umbriel) is the window manager. it handles tiling, animations and effects like blur
- [Noctalia](https://github.com/noctalia-dev/noctalia) is the desktop shell on top. it makes a color palette from my wallpaper

i wrote a skill that tells my agents to use Noctalia's colors in anything they build for that desktop. so when i change the wallpaper, my terminal, Herdr and Pimantis change with it.

the GPU is also why that pc runs my local models and Hindsight.

## OMP

[OMP](https://github.com/can1357/oh-my-pi) (oh-my-pi) is the coding agent i use. it runs in the terminal, and i like it because i can use models from different companies in one place and change pretty much anything about it.

i give different jobs to different models:

- Claude Opus does most of the work
- GPT does the planning and code review, so the model that wrote the code isn't the one checking it
- a Qwen model running on my linux pc does the small stuff, like searching through files
- if Claude or GPT hits its limit, OMP switches to the other one

for bigger projects i have a planner agent that splits the work into pieces, and worker agents that each build one.

## plugins

[Pimantis](https://github.com/natersalad/pimantis) is my port of [prismantis](https://github.com/NahumLitvin/prismantis). it draws tables, charts, diagrams and nicer code blocks right in the terminal chat. replies are way easier to read, and i can ask for a diagram and see it without opening anything.

omp-genui is [pi-genui](https://github.com/chrischriscris/pi-genui) adapted for OMP. the agent can put small interactive things in the chat, like sliders and tabs, when that explains something better than text.

i also have two tiny extensions. one restyles the box i type in (it glows when i type fast, very important). the other names the terminal after the chat, so i can tell my sessions apart.

## Herdr

[Herdr](https://herdr.dev) is the window all of this lives in. i usually have a few agents going at once, and it keeps them in spaces, tabs and split panes. they keep running if i close the window.

i use the [desktop app](https://github.com/herdrdev/herdr-app) and i've modded it a bunch:

- the sidebar lists each space with its agents underneath, and i can drag an agent to another space
- tabs and panes show the name of the chat, because five tabs called "Claude Code" didn't help me
- ctrl+tab switches between spaces
- after a reboot, it types the resume command for each chat back into its terminal
- the shortcuts work like normal mac ones: cmd+t for a new tab, cmd+d to split, cmd+w to close

## Hindsight

[Hindsight](https://github.com/hindsightai/hindsight) is the agent's long-term memory. without it, every new chat starts from zero.

it runs in Docker on my linux pc, and the mac reaches it through an SSH tunnel. OMP has support for it built in, so hooking it up is a few lines in `~/.omp/agent/config.yml`:

```yaml
memory:
  backend: hindsight
hindsight:
  apiUrl: http://127.0.0.1:8888
  scoping: per-project-tagged
```

the agent saves things like decisions, fixes and what i prefer, then looks them up when they matter later. memories are tagged by project so they don't get mixed up.

Hindsight needs a model of its own to pull facts out of chats. i run that locally with llama.cpp. mine once looked connected for 40 minutes while saving nothing, so when you set it up, tell it something and check that it can recall it in a new chat.

## notes and skills

i keep a private git repo called `agents` with plain text files about me, my projects and my machines. my agents start there. Hindsight picks things up along the way, and this repo is for the facts i want to control and edit myself.

skills are short instruction files the agent only opens when a task needs them. mine cover things like making videos, designing UI, watching YouTube videos and making writing sound less like AI. i also have a `/learn` command: when the agent messes up and i correct it, it writes the lesson down as a rule or a skill.

my OMP and Herdr configs are each in their own git repo, so a change on one machine is a `git pull` on the other.

## if you want to try this

start with just OMP and use it for a week. add Herdr when you're running more than one agent, and Hindsight when you're sick of repeating yourself. the plugins can wait.

if you get stuck, DM me on instagram.
