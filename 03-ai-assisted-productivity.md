# AI-Assisted Productivity: Local LLMs and Agents

This chapter covers setting up local AI assistance for productivity systems that respect your energy, privacy, and need for offline functionality. Unlike cloud-based AI services, local LLMs run entirely on your machine — no API keys, no data leaving your device, and no dependence on internet connectivity.

## Why Local AI for Productivity?

For people with chronic illness and ADHD, AI can be a helpful productivity multiplier — but only if it doesn't introduce new dependencies, privacy concerns, or accessibility barriers. Local AI addresses these concerns:

### Privacy and Data Sovereignty
- Your task descriptions, energy logs, and personal thoughts never leave your device
- No corporate APIs logging your productivity patterns
- No risk of sensitive health information being exposed through query patterns
- Compliant with personal data preferences without extra effort

### Offline Functionality
- AI assistance works during internet outages
- Functions during health flare-ups when connectivity may be unreliable
- No subscription requirements or API quota concerns
- Available anytime, regardless of external circumstances

### Customization for Your Specific Needs
- Local LLMs can be tailored to your productivity language and patterns
- No "one-size-fits-all" prompts that don't match your experience
- Can be trained on your own data (energy logs, successful patterns, etc.)
- Prompt engineering adapts to your unique cognitive style

### Cost Predictability
- One-time hardware cost; no per-token fees
- Runs on existing hardware (4GB RAM minimum, 8GB+ recommended)
- No surprise API bills from lengthy conversations
- Free model updates and community improvements

## Hardware and Software Requirements

Before setting up local AI, assess your hardware situation.

### Minimum Requirements
- **4GB RAM** (minimum to run a small LLM)
- **10GB disk space** for model files and tools
- **Modern CPU** with AVX2 support (recent Intel/AMD)
- **Linux, macOS, or Windows 10+** operating system
- **Internet connection** only for initial model download

### Recommended Requirements
- **8GB+ RAM** (comfortable for most productivity tasks)
- **16GB RAM** if running other tools alongside
- **SSD storage** for faster model loading
- ** GPU optional** but highly recommended for better performance (8GB+ VRAM)

### Model Size Guidelines
| Model Size | VRAM Required | Context Length | Good For |
|---|---|---|---|
| phi3:mini (3.8B) | 2GB | 4K tokens | Quick questions, task breakdown, summarization |
| phi3:medium (7B) | 3.5GB | 4K tokens | More complex planning, code assistance |
| gemma:2b | 2GB | 8K tokens | Extended conversations, detailed analysis |
| gemma:7b | 5GB | 8K tokens | Complex reasoning, multi-step planning |
| llama3.2:3b | 2GB | 8K tokens | Balanced capability and resource usage |
| llama3.2:1b | 1GB | 8K tokens | Very low-resource setup, basic assistance |

## Installing Ollama for Local LLM Management

Ollama is the simplest way to install, manage, and run local LLMs. It provides a unified interface for different models.

### Installation

```bash
# macOS
brew install ollama

# Linux (Ubuntu/Debian)
curl -fsSL https://ollama.com/install.sh | sh

# Windows
# Download from https://ollama.com/download and run the installer
```

### Pulling a Productivity-Focused Model

Choose a model based on your hardware and needs:

```bash
# For most users with 8GB RAM: a 3B-parameter model
ollama pull phi3:mini

# For more capability with 16GB RAM: 
ollama pull phi3:medium

# For low-resource setups:
ollama pull gemma:2b

# Verify installation
ollama list
```

### Testing Your LLM

```bash
# Quick test
ollama run phi3:mini "List 3 productivity tips for low-energy days"

# More detailed test
ollama run phi3:mini <<'EOF'
I have these 5 tasks today with energy levels:
1. Email response (energy 3)
2. Doctor appointment (energy 5)  
3. Grocery shopping (energy 4)
4. Submit project report (energy 8)
5. Phone call (energy 3)

Given energy level 5, which should I prioritize?
EOF
```

## Productivity Prompts and Templates

Here are ready-to-use prompts for common productivity scenarios. Save these in a local file for easy access.

### Task Breakdown Prompt
Save as `~/productivity/prompts/task-breakdown.txt`:

```
I have a large task that feels overwhelming: [DESCRIBE THE TASK]

Given my current energy level of [X]/10, please break this down into the smallest possible sub-tasks. For each sub-task:
1. Give a clear, actionable description
2. Estimate the energy requirement (1-10 scale)
3. Indicate expected time commitment (realistic, not optimistic)
4. Mark the first sub-task as "NEXT ACTION" — the absolute minimum I can do

Focus on making the first sub-task take less than 5 minutes and require energy [X-2 or lower].

Return the results in markdown format with a clear "NEXT ACTION" item highlighted.
```

Use it:
```bash
ollama run phi3:mini < ~//productivity/prompts/task-breakdown.txt
```

### Energy-Aware Daily Planning Prompt
Save as `~/productivity/pplans/daily-plan.txt`:

```
Current energy level: [X]/10 (estimated using [method])

Pending tasks with energy requirements:
[LIST TASKS WITH ENERGY ESTIMATES]

Please do the following:
1. Filter tasks to only those with energy_required <= X
2. From the remaining tasks, select exactly 3 essential tasks for today (the "must-do" list)
3. Order them by estimated time, shortest first
4. If energy permits after essentials, suggest 1-2 stretch tasks
5. Provide an evening reflection prompt based on today's energy and completions

Return in markdown format with clear sections: ESSENTIAL TODAY, STRETCH OPTIONS, EVENING REFLECTION.
```

### AI-Enhanced Energy Journal Prompt
Save as `~/productivity/prompts/energy-journal.txt`:

```
Today's date: [DATE]
Energy level today: [X]/10
How I estimated this: [physical symptoms, scale, etc.]

Tasks completed today:
- [TASK 1]
- [TASK 2]
- [TASK 3]

Tasks deferred today:
- [TASK 1]
- [TASK 2]

Energy events noted:
- [When energy dipped/spiked and why I think it happened]
- [What helped restore energy, if anything]
- [What drained energy unexpectedly]

Mood/emotional state: [brief description]

For tomorrow, given similar conditions:
- My realistic essential task target: [1-3 tasks]
- Energy recovery plan if I crash: [what I'll do]
- One thing I'll do differently to support my energy: [ ]

Please provide a brief analysis of patterns and suggestions for tomorrow's essential task list, keeping it to 3 items maximum.
```

## Building AI Agents for Energy-Aware Tasks

Beyond simple LLM calls, you can create simple AI agents that help with energy-aware productivity. These can be scripts that wrap your local LLM with specific productivity logic.

### Simple Energy-Aware Task Agent (Python)

Create `~/productivity/agents/task-agent.py`:

```python
#!/usr/bin/env python3
"""Simple energy-aware task agent using local LLM."""

import json
import subprocess
import sys
from pathlib import Path

def query_local_llm(prompt, model="phi3:mini"):
    """Query a local LLM via Ollama."""
    result = subprocess.run(
        ["ollama", "run", model],
        input=prompt,
        capture_output=True,
        text=True,
        timeout=30
    )
    return result.stdout

def load_energy_level():
    """Load today's energy level."""
    log_file = Path.home() / ".local/productivity/energy-log.json"
    try:
        with open(log_file, 'r') as f:
            data = json.load(f)
        entries = data if isinstance(data, list) else [data]
        if entries:
            latest = max(entries, key=lambda x: x.get('date', ''))
            return latest.get('energy_level', 5)
    except (FileNotFoundError, json.JSONDecodeError, KeyError):
        pass
    return 5

def load_tasks():
    """Load tasks from TaskBook or JSON file."""
    tasks_file = Path.home() / "productivity/tasks.json"
    try:
        with open(tasks_file, 'r') as f:
            return json.load(f)
    except (FileNotFoundError, json.JSONDecodeError):
        return []

def save_prioritized_tasks(prioritized):
    """Save prioritized tasks to file."""
    output_file = Path.home() / "productivity/prioritized-today.json"
    with open(output_file, 'w') as f:
        json.dump(prioritized, f, indent=2)

def main():
    energy = load_energy_level()
    tasks = load_tasks()
    
    # Build prompt for LLM
    tasks_summary = "\n".join([
        f"- {t.get('description', 'Unnamed')}: energy {t.get('energy_required', 5)}"
        for t in tasks
    ])
    
    prompt = f"""Current energy level: {energy}/10

Tasks pending:
{tasks_summary}

Please:
1. Filter to only tasks with energy_required <= {energy}
2. Select the top 3 essential tasks for today
3. Order them by estimated time (shortest first)
4. For each task, provide a brief rationale given the energy constraint
5. Output in markdown format with sections: ESSENTIAL_1, ESSENTIAL_2, ESSENTIAL_3, RATIONALE

Keep selections to exactly 3 tasks maximum, even if more fit the energy budget."""
    
    response = query_local_llm(prompt)
    
    # Save the result
    prioritized = {"energy_level": energy, "tasks": [], "response": response}
    save_prioritized_tasks(prioritized)
    
    print(response)
    print(f"\n--- Prioritized tasks saved to {output_file} ---")

if __name__ == "__main__":
    main()
```

Make it executable:
```bash
chmod +x ~/productivity/agents/task-agent.py
```

Run it:
```bash
~/productivity/agents/task-agent.py
```

### Energy Logging Agent

```python
#!/usr/bin/env python3
"""Simple energy logging agent."""

import json
from datetime import datetime
from pathlib import Path

def main():
    """Log today's energy level."""
    if len(sys.argv) < 2:
        print("Usage: energy-agent.py <level>  # level 1-10")
        sys.exit(1)
    
    try:
        level = int(sys.argv[1])
        if level < 1 or level > 10:
            print("Energy level must be 1-10")
            sys.exit(1)
    except ValueError:
        print("Please provide a number 1-10")
        sys.exit(1)
    
    log_file = Path.home() / ".local/productivity/energy-log.json"
    timestamp = datetime.now().strftime("%Y-%m-%d")
    
    entry = {"date": timestamp, "energy_level": level}
    
    # Create directory if needed
    log_file.parent.mkdir(parents=True, exist_ok=True)
    
    # Append or create
    if log_file.exists():
        with open(log_file, 'r') as f:
            data = json.load(f)
        if isinstance(data, list):
            data.append(entry)
        else:
            data = [data, entry]
    else:
        data = [entry]
    
    with open(log_file, 'w') as f:
        json.dump(data, f, indent=2)
    
    print(f"Energy level {level} logged for {timestamp}")

if __name__ == "__main__":
    main()
```

## Integrating AI with Your Energy-Aware System

The real power comes from combining local AI with your energy-aware scheduling. Here are integration patterns:

### Pattern 1: Morning Planning Routine
```
1. Run energy logger (or estimate energy level)
2. Run task prioritization agent with current energy level
3. Review and adjust the suggested essential tasks
4. Write daily plan in your preferred format
5. Day begins with 1-3 clearly selected tasks
```

### Pattern 2: Mid-Day Check-In
```
1. Rate current energy level (1-10)
2. Ask LLM: "Given energy level X and these 3 tasks started, what's my likely energy at 4 PM?"
3. Adjust remaining tasks accordingly
4. Plan rest/recovery if needed
```

### Pattern 3: Evening Reflection
```
1. Log today's actual energy level and completed tasks
2. Ask LLM: "Given energy level X completed tasks Y, what patterns emerge?"
3. Update energy log with actual vs. estimated
4. Note strategies that worked/didn't work
5. Inform tomorrow's energy estimation calibration
```

## Troubleshooting Local AI Setup

| Problem | Solution |
|---|---|
| Ollama not found on PATH | Reinstall Ollama; ensure it's in your PATH; restart terminal |
| Model download stalls | Check internet connection; try smaller model; check disk space |
| LLM responses too slow | Use smaller model (phi3:mini, gemma:2b); ensure sufficient RAM; close other apps |
| "Server error: connection refused" | Ensure Ollama is running: `ollama serve`; check firewall settings |
| Model won't run on your hardware | Use the smallest model (phi3:mini, gemma:1b); consider cloud API as temporary fallback |
| Output format not as expected | Refine prompt with more specific instructions; use markdown format requests |
| Forgetting to log energy level | Set phone reminder; place log script in visible location; pair with existing habit |

## Privacy and Safety Checklist

Before using local AI for productivity, verify:

- [ ] All LLM interactions stay on your device (no API calls)
- [ ] No sensitive health data is sent to any service
- [ ] You can disconnect internet and AI still works (verify occasionally)
- [ ] Model files are stored locally, not in cloud sync folders
- [ ] You understand what each prompt will send to the LLM
- [ ] Have a backup plan if LLM is unavailable (manual planning methods)
- [ ] Regularly delete conversation history if privacy is a concern

---

**This chapter is a living guide.** Local AI technology evolves rapidly, and new models and tools emerge frequently. The principles — privacy, offline functionality, energy awareness — remain constant while specific model choices and tool versions can adapt.

*Copyright (c) 2026 Asdale Dynamics, LLC. This chapter is provided under the MIT License included in the LICENSE file.*
