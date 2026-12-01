# L'academie Impérial de L'émpire de Lygon
### SCIENTIA IMPERII DECUS ET TUTAMEN

![Victorian London](https://i.pinimg.com/564x/49/8f/24/498f2486dbbb654c88648087d48386d0.jpg)

— **Qui aimes-tu le mieux, homme énigmatique, dis ? ton père, ta mère, ta sœur ou ton frère ?**  
— Je n’ai ni père, ni mère, ni sœur, ni frère.  
— **Tes amis ?**  
— Vous vous servez là d’une parole dont le sens m’est resté jusqu’à ce jour inconnu.  
— **Ta patrie ?**  
— J’ignore sous quelle latitude elle est située.  
— **La beauté ?**  
— Je l’aimerais volontiers, déesse et immortelle.  
— **L’or ?**  
— Je le hais comme vous haïssez Dieu.  
— **Eh ! qu’aimes-tu donc, extraordinaire étranger ?**  
— J’aime les nuages… les nuages qui passent… là-bas… là-bas… les merveilleux nuages !

Charles Baudelaire, Petits poèmes en prose, 1869

This section is dedicated to random programming experiments that probably don't make sense to anyone except me. Code that might solve problems, but also might summon Cthulhu.

---

# Repository map

| Path | What it is |
|------|------------|
| `College/` | University coursework: written notes for Software Engineering and IPE, plus the Graph ("Time To Live") assignment. |
| `Courses/` | Material from external courses: Harvard CS50x and CS50 AI, USP Data Science notebooks, a UAMx webapp exercise, and UFFS research/notes. |
| `Experiments/` | The main playground: competitive programming solutions, data structures, file handling, graph algorithms and a Snake pathfinding game. |
| `webapp/` | Node + React app that browses this repository in the browser and executes C, C++ and Python experiments. |
| `Makefile` | Convenience targets for the webapp and for compiling every C++ file under Competitive Programming. |
| `README.md` | This file — the map you are reading. |

Everything below the root is plain notes and source code; there are no build systems outside `webapp/` and the small per-folder `Makefile`s.

---

## College

University notes and graded work, mostly in Portuguese.

| Path | Contents |
|------|----------|
| `College/Fourth/Engenharia-de-Software/` | Software Engineering notes: project management cycles, quality assurance and the V-model (`gerencia-projetos.md`), plus black-box testing and test-case structure (`testes.md`). |
| `College/Fourth/IPE/` | Notes for *Introdução à Prática de Extensão* (`anotacoes.md`). |
| `College/Trabalhos/Grafos/` | Graph assignment **"Trabalho 1 — Time To Live"**: a C++ graph library (`Aresta.*`, `Grafo.*`) with an adjacency-matrix implementation, a TTL-based breadth-first search that reports which nodes never receive a message, the assignment brief (`comanda.pdf`) and 16 input/output/image test cases under `testes/`. |

## Courses

Material collected while taking external courses. Numbers are approximate file counts, not completed lessons.

| Path | Contents |
|------|----------|
| `Courses/Harvard/CS50x/Week_1/` | Week 1 of CS50x in C: `Hello`, `Mario` and `Credit`, plus a small README on the CS50 manual. |
| `Courses/Harvard/CS50 AI/Week 1/` | CS50 AI *Degrees* project: `degrees.py` finds the shortest path between actors through movies using BFS/DFS frontier helpers in `util.py`, with small and large CSV datasets. |
| `Courses/USP/Introdução a Ciência de Dados/` | Python/data-science notebooks: data structures and decision making, decision structures and functions, and a first optional exercise list. |
| `Courses/Universidad Autónoma de Madrid/UAMx/` | A MOOC webapp unit exercise (`mooc/U1/`) with HTML/CSS and JSON data. |
| `Courses/Universidade Federal da Fronteira Sul/` | LaTeX note template (`Anotações/Teste/`), a graph exercise (`Exercícios/Grafos/trabalho_1/`: circles/graphs in C++), and a case study of the old Computer Science course website (`Colaboration/cc.uffs.edu.br/`). |

## Experiments

The largest part of the repository. `Experiments/Competitive Programming` is the only subtree wired into the root `Makefile`.

### Competitive Programming

Solutions grouped by judge, each problem in its own folder with a `main.cpp`.

| Folder | Contents |
|--------|----------|
| `Beecrowd/` | 11 problems, including `botas-perdidas`, `trilhos`, `olimpiadas-de-natal`, `novos-seguidores` and `vector-iv`. |
| `CSES/` | 6 problems: `apartments`, `distinct-numbers`, `ferris-wheel`, `movie-festival`, `restaurant-costumers`, `hidden-integer`. |
| `Codeforces/` | 4 problems: `closest-left`, `cyclic-components`, `fast-search`, `hit-the-lottery`. |
| `VJudge/` | 16 problems from mixed sources, including `abc-arc`, `graph`, `love-triangle`, `win-or-lose` and `good_integer` (with a second attempt). |
| `Legacy/C++/` | Older algorithm scratch files: istream tricks, fraction simplification, primes, stack/parenthesis checks, sorting, string manipulation, etc. Compiled `.out` files are checked in. |
| `Legacy/Python/` | Early Python experiments (`main.py`, `queue.py`). |

### Data Structures

Small C implementations and notebooks used to study classic structures.

| Path | Contents |
|------|----------|
| `Hash Tables/hash.ipynb` | Hash table insertion/lookup exercises in Python. |
| `Linked Lists/` | Node creation and a recursive linked-list implementation. |
| `Queues/miau.c` | Queue built on a sentinel + linked nodes. |
| `Stacks/Trabalho de Pilhas/` | Stack assignment (`20240002508.c`). |
| `Testing/twolists.c` | Merging two linked lists. |

### File Management

C exercises around reading and writing files.

| Path | Contents |
|------|----------|
| `Aula de 14-03/` | `reverse.c` plus sample input/output text files. |
| `Exercicio A/` | A file-handling exercise (compiled `a.out` included). |
| `Exercicios B/` | Another file-handling exercise. |

### Grafos

Graph work beyond the College assignment.

| Path | Contents |
|------|----------|
| `grafo/` | Class-based C++ graph library split into `Aresta/` and `Grafo/` modules, built with its own `Makefile`. |
| `algoritmo-grafo-completo/` | Small program that checks whether an adjacency matrix represents a complete graph. |
| `grafo-visualized/` | Python **Snake AI playground**: `game.py` runs an autonomous snake with matplotlib animation, and `pathfinding.py` is the exercise where BFS/DFS pathfinding is implemented on a grid treated as a graph. Requires `matplotlib` and `numpy` (`requirements.txt`). |

> Note: local build artifacts (`.out`, compiled binaries, `.exe`, `.obj`, `.venv/`) exist in several folders. The `.venv` under `grafo-visualized/` is untracked.

---

## Web app

`webapp/` is a small local tool: browse notes in the browser and run experiments directly. Full details are in [`webapp/README.md`](webapp/README.md).

- **Server** — Node + Express 5 + TypeScript (via `tsx`). Walks `College`, `Courses` and `Experiments`, serves files/PDFs/notebooks, and compiles + runs C, C++ and Python in a temp directory with a 10-second timeout and 256 KB output cap.
- **Client** — React 19 + Vite + TypeScript. File tree, Markdown and Jupyter rendering, syntax highlighting, and an execute panel.
- **API** — `GET /api/tree`, `GET /api/file?path=…`, `GET /api/pdf?path=…`, `POST /api/execute { path }`.

Requirements: Node 20+, `gcc`, `g++`, `python3`.

```bash
cd webapp
npm install
npm run dev        # client http://localhost:5173, server http://localhost:4000
```

> The execute endpoint runs arbitrary repository code with the server's privileges. It is intended for local use only; do not expose it to an untrusted network.

## Root Makefile

```bash
make install        # install webapp dependencies
make run            # run server + client in watch mode
make build          # build the client for production
make start          # run the API server without watch mode
make clean          # remove build output and installed dependencies
make compile        # compile every .cpp under Experiments/Competitive Programming
make compile-clean  # remove the generated .out binaries
```

---

# Current ideas

| Name                      | Language                                            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|---------------------------|-----------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Scarlet Gateway II        | HTML + Javascript or HTML + Javascript & Frameworks | What if we recreated the Scarlett Gateway, but inside our portfolio website? Sadly of course, Github Pages doesn't allow for PHP and other back-end related services, so certain aspects are impossible. If we find another way, it might be more effective.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Providence of Providentia | Python                                              | Remake Providentia, renew her code to be more class based and get some stuff inspired by Master Sara. Providentia Magnata should finally be build with its real purpose: Spy all servers she's in in discord, add it to a database and made data analysis of all members. Make defenses in our own server based on what she knows about people and make her dedicated to just one server: The empire of Lygon. In all others she's nothing but spyware. Automatically generate "reports" on users' activities. It can take innocent data points (like how often someone changes their profile picture or joins channels) and present them in a hyper-dramatic, dystopian way. Imagine it saying: "User 42 shows a 30% increase in anti-authoritarian sentiment. Consider re-education".  If you want to go full dystopia, the bot could have an interactive mode where it sends regular "announcements" like a telescreen. These could be unsettling reminders about compliance, loyalty, or surveillance (e.g., "Providentia is watching. Obey.").  Add a feature to manipulate server messages to reflect the regime's official stance, just like how history was rewritten in 1984. Have the bot edit or delete messages it deems “unacceptable” or replace certain keywords with approved phrases (e.g., "freedom" could be automatically changed to "obedience"). |
| Providentia MasterSuite   | Python + Web                                        | Providentia web interface to analyse members and get potential threats shown up in the screen as alerts. Possibility to make that into a responsive web app so I can access Providentia and control her from a distance. Build a sinister-looking dashboard that feels like it belongs in a dystopian regime. It could display user metrics like message frequency, who interacts with whom the most, key phrases, or behavior changes over time. Use data visualizations like heatmaps to show which channels are most "active" or to highlight potentially "rebellious" users (those who suddenly change chat patterns).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Lygon Phantasia           | Web App, uses tons of stuff                         | I really wanted to create a website just like Wattpad, Spirit Fanfics and Nyah Fanfiction, but with something plus. It's like a super cultural hub, and it hosts everything from video to literature. It's all art, art news and totally focused on aesthetics and the literate. Appeals to a variety of different interests and people, supports artists just like Twitter (X) and DeviantArt. Of course, the product might be developed slowly. We clearly don't have enough cloud space for streaming and video hosting.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Crazy simulations!        | Mainly Python                                       | Recently I tried to simulate the lottery and found some really interesting stuff. I think I'll make a folder here and host some of these on Jupiter Notebooks. Some interesting ideas might be to simulate stuff like relationships, dive deeper into lottery, checking possibly how long one might take if several people are playing, and how many people we actually need to consistentely win in something under an hour. We could look into rating algorithms and other algorithms that are employed in other services in general regarding pretty much anything and everything and try to implement it in random tests to see what crazy stuff we can do.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Lygon                     | No language or all languages, who knows?            | We have to develop further the idea of Lygon and what it may signify. He already have plenty of visual stuff worked on. We could make a corporate e-mail and start seeing how he can use affiliate's help to get clients in Freelance. I would like to think that Lygon might be a possible idea, but this requires further thinking, and we might as well do a freaking folder somewhere, or a repository on Github to work on everything we can involving Lygon.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

Must learn:
Tech  |
--- |
Graphics
OpenGL
Game Development
Plotly Dash
