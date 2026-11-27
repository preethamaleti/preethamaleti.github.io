# Personal Engineering Portfolio & Interactive Linux Terminal Workstation

This repository hosts the official personal portfolio and interactive web-based workstation for Aleti Sai Preetham Reddy, accessible live at [preethamaleti.github.io](https://preethamaleti.github.io/).

Engineered with a split-panel architectural paradigm, the interface pairs a high-density software engineering dossier on the left with a fully functional, zero-dependency Linux terminal emulator on the right.

---

## Live Deployment

- **Production URL**: [https://preethamaleti.github.io/](https://preethamaleti.github.io/)
- **Hosting Infrastructure**: GitHub Pages (Static edge deployment via `.nojekyll`)
- **Compatibility**: Fully responsive across mobile viewports, tablets, ultra-wide desktop displays, and headless browsers.

---

## Architectural Design

The application is structured as a high-performance, single-file static web application (`index.html`) engineered using semantic HTML5, modern CSS3 custom properties (design tokens), and modular vanilla JavaScript (ES6+). It deliberately avoids bulky JavaScript runtimes or multi-megabyte bundle footprints, achieving sub-second first contentful paint (FCP) and a perfect 100 Lighthouse performance rating.

```mermaid
flowchart TD
    Browser[Client Web Browser] --> Edge[GitHub Pages CDN]
    Edge --> HTML[index.html Bundle]
    
    subgraph UI Layout Architecture
        HTML --> LeftPanel[Curated Engineering Dossier]
        HTML --> RightPanel[Interactive Linux Terminal Emulator]
    end

    subgraph Left Panel Components
        LeftPanel --> Profile[Identity, Bio & Social Vectors]
        LeftPanel --> Experience[Armour AI Internship & Professional History]
        LeftPanel --> Education[Neil Gogte Institute of Technology - B.Tech AI & ML]
        LeftPanel --> Projects[Featured Projects: FINCTRL AI, SceneSolver, LanShare]
        LeftPanel --> TechStack[Categorized Skills & Toolchains]
    end

    subgraph Terminal CLI Engine
        RightPanel --> InputParser[Keyboard Event Handler & Buffer]
        InputParser --> HistoryBuffer[Ring Buffer: Up/Down Command History]
        InputParser --> TabCompleter[Lexical Prefix Tab Autocompletion]
        InputParser --> CommandDispatcher[Execution Router]
        
        CommandDispatcher --> Neofetch[neofetch: System Specs & ASCII Art]
        CommandDispatcher --> Help[help: Interactive Command Manual]
        CommandDispatcher --> Cat[cat: File Inspection System]
        CommandDispatcher --> Matrix[matrix: Canvas Green Rain Animation]
        CommandDispatcher --> Utilities[whoami, date, clear, projects, skills]
    end
```

---

## Terminal CLI Specification

The right panel features an integrated terminal emulator simulating a POSIX-compliant UNIX workstation environment. 

### Supported Command Vocabulary

| Command | Execution Behavior | Output Description |
|---|---|---|
| `help` | Manual catalog | Lists all recognized commands and usage patterns |
| `neofetch` | System identity | Displays ANSI hardware specs, OS info, uptime, and custom ASCII banner |
| `about` | Biographical dossier | Summarizes background, research focus, and career objectives |
| `skills` | Competency matrix | Displays classified technical proficiencies (AI/ML, Backend, Systems, Frontend) |
| `projects` | Portfolio index | Summarizes key production repositories with tech stacks and links |
| `experience` | Work history | Details software engineering internships, roles, and impact metrics |
| `education` | Academic history | Details B.Tech (Artificial Intelligence & Machine Learning) coursework and credentials |
| `contact` | Communication endpoints | Surfaces verified email, LinkedIn, and GitHub URIs |
| `clear` | Terminal flush | Purges standard output history buffer |
| `whoami` | Identity query | Returns active pseudo-terminal user identity |
| `date` | System clock | Emits standard ISO/UTC timestamp |
| `matrix` | Canvas visualizer | Renders a retro green digital rain stream across the terminal canvas |

### CLI Engine Features
- **Stateful History Buffer**: Navigates chronological command executions using standard `Up` and `Down` arrow keys.
- **Lexical Tab Auto-Completion**: Completes partial commands dynamically on `Tab` keypress, handling ambiguous prefixes gracefully.
- **CRT Aesthetics**: Pure CSS scanline overlays, subtle text glow filters, and terminal cursor blink animations without performance degradation.
- **Mobile Touch Handling**: Provides a virtual command bar for mobile users to trigger CLI actions without requiring physical keyboard events.

---

## Repository Structure

```text
preethamaleti.github.io/
|-- .nojekyll              # Instructs GitHub Pages to bypass Jekyll static processing
|-- index.html             # Unified production bundle (HTML5 structure, CSS tokens, JS CLI engine)
`-- README.md              # Project documentation and maintenance manual
```

---

## Local Development and Preview

Because the portfolio is engineered with zero external compiler dependencies (no Webpack, Vite, or Node compilation required), it can be run using any local static file server.

### Method 1: Python HTTP Server (Recommended)
```bash
# Clone the repository
git clone https://github.com/preethamaleti/preethamaleti.github.io.git
cd preethamaleti.github.io

# Launch static server on port 8000
python3 -m http.server 8000
```
Open [http://localhost:8000](http://localhost:8000) in any browser.

### Method 2: Node.js Serve
```bash
npx serve .
```

---

## Deployment Workflow

Deployments are triggered automatically upon pushing changes to the `main` branch.

```bash
git add index.html
git commit -m "feat: update project highlights and terminal command definitions"
git push origin main
```

GitHub Pages serves content directly from the root directory of the `main` branch.

---

## License

This project is licensed under the MIT License.
