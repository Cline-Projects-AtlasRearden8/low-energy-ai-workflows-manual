# Local-First Tool Setup for Energy-Aware Productivity

This chapter covers the setup of local-first tools that respect your data privacy, work offline, and integrate with energy-aware scheduling systems. Unlike cloud-dependent productivity apps, local-first tools ensure your task data remains under your control regardless of internet connectivity, health flare-ups, or subscription changes.

## Why Local-First Matters for Chronic Illness/ADHD

For people with chronic conditions, reliability is not a convenience—it's a necessity. Local-first tools provide:

### Offline Accessibility
During health events, flare-ups, or simply when Wi-Fi is unavailable, your productivity system must still function. Local-first tools:
- Store all data locally on your device
- Function without internet connectivity
- Sync optionally and on your terms, not automatically
- Avoid the frustration of being locked out of your own task data

### Data Sovereignty
Your cognitive energy and health data deserve protection:
- No third-party access: Your task lists, energy logs, and planning data remain on your devices
- Exportability: You can back up, migrate, or archive your data at any time
- No vendor lock-in: Switch tools or platforms without losing history
- Privacy protection: Sensitive health and productivity information isn't sent to corporate servers

### Predictable Performance
Local tools often have simpler, more predictable interfaces:
- No loading spinners waiting on API responses
- Consistent behavior regardless of internet speed
- No unexpected changes from remote service updates
- Faster task capture when you have a brief energy window

## Recommended Local-First Tool Stack

The following tools are recommended for building a complete, energy-aware productivity system. Each tool is selected for local-first capability, low resource requirements, and suitability for chronic illness/ADHD use.

### Core Task Management

**TaskBook** (or alternative flat-file task managers)
- Single-file JSON storage for portability
- No database setup required
- Works in terminal or GUI mode
- Energy-efficient: minimal startup time, no background processes

**Emacs org-mode** (with local file storage)
- Extremely powerful task and project management
- Built-in clocking, planning, and review features
- Can run completely offline
- Steep learning curve but extensive customization

**Tana** (with local storage mode)
- Modern task manager with AI assistance
- Supports local file storage
- Energy-aware features under development
- Active community and frequent updates

### Energy Tracking Integration

**Custom energy logging script** (bash/python)
- Simple script to log daily energy levels (1-10 scale)
- Appends to a local JSON or CSV file
- Can be integrated with task prioritization
- No accounts, no servers, complete privacy

**Lokalise-like local databases** (SQLite-based tools)
- SQLite files stored in your project directory
- Queriable with standard SQL
- Built into many operating systems
- Excellent for energy-aware scheduling data

### AI Assistance (Optional, Fully Local)

**Ollama** with open-source models
- Run LLMs locally on your machine
- No API keys or external service dependencies
- Can assist with task breakdown, summarization, and planning
- Requires sufficient hardware (4GB+ RAM minimum, 8GB+ recommended)

**Text-generation-webui** (also known as oobabooga)
- Web interface for local LLMs
- Supports multiple model formats
- Can be used for AI-assisted task planning
- Runs completely offline once set up

### Configuration and Templates

**Dotfile templates** for your chosen tools
- Pre-configured settings for energy-aware workflows
- Reusable across projects and setups
- Version-controlled for reproducibility
- Shared within this manual's repository

## Step-by-Step: Setting Up Your Local-First Stack

Follow these steps to establish a functional local-first productivity environment. Adapt based on your technical comfort level and hardware.

### Step 1: Assess Your Hardware and Needs

Before installing tools, evaluate what you have available:
- Minimum: 4GB RAM, 10GB free disk space, any modern OS
- Recommended: 8GB+ RAM, SSD storage, Linux/macOS for best local-tool support
- Energy consideration: Tools should not consume excessive RAM or CPU when idle

### Step 2: Install Core Tools

Choose one task manager and one energy logging method:

```bash
# Example: Installing TaskBook (hypothetical)
# Check your package manager or visit taskbook.com
# On macOS with Homebrew:
brew install taskbook

# Or on Debian/Ubuntu:
sudo apt install taskbook

# Verify installation:
taskbook --version
```

For energy logging, create a simple script:

```bash
#!/bin/bash
# energy-logger.sh - Simple energy level logger
# Usage: ./energy-logger.sh 7  # logs energy level 7 for today

ENERGY_LEVEL=$1
TIMESTAMP=$(date +"%Y-%m-%d")
LOG_FILE="$HOME/.local/productivity/energy-log.json"

mkdir -p "$HOME/.local/productivity"

if [ -f "$LOG_FILE" ]; then
  # Append new entry
  ENTRY="{\"date\": \"$TIMESTAMP\", \"energy_level\": $ENERGY_LEVEL}"
  # Simple append (in production, use jq or python for proper JSON)
  echo $ENTRY >> "$LOG_FILE"
else
  # Create new file with first entry
  echo '[]' > "$LOG_FILE"
  echo "{\"date\": \"$TIMESTAMP\", \"energy_level\": $ENERGY_LEVEL}" >> "$LOG_FILE"
fi

echo "Energy level $ENERGY_LEVEL logged for $TIMESTAMP"
```

Make it executable:
```bash
chmod +x ~/bin/energy-logger.sh
```

### Step 3: Configure Energy-Aware Prioritization

Create a simple prioritization script that considers both task urgency and current energy level:

```python
#!/usr/bin/env python3
# energy-prioritizer.py - Prioritize tasks based on energy level

import json
import os
import sys

def load_energy_level():
    """Load today's energy level from log file."""
    log_file = os.path.expanduser("~/.local/productivity/energy-log.json")
    try:
        with open(log_file, 'r') as f:
            data = json.load(f)
        # Get most recent entry
        entries = data if isinstance(data, list) else [data]
        if entries:
            latest = max(entries, key=lambda x: x.get('date', ''))
            return latest.get('energy_level', 5)
    except (FileNotFoundError, json.JSONDecodeError, KeyError):
        pass
    return 5  # Default medium energy

def load_tasks():
    """Load tasks from TaskBook or similar."""
    # This would integrate with your task manager
    # For now, return empty list
    return []

def prioritize(tasks, energy_level):
    """Sort tasks by energy requirement vs available energy."""
    if energy_level >= 8:
        # High energy: tackle complex tasks
        return sorted(tasks, key=lambda t: t.get('urgency', 0), reverse=True)
    elif energy_level >= 5:
        # Medium energy: moderate tasks only
        return [t for t in tasks if t.get('energy_required', 3) <= 3]
    else:
        # Low energy: minimal tasks, focus on essentials only
        return [t for t in tasks if t.get('energy_required', 5) <= 2]

def main():
    energy = load_energy_level()
    tasks = load_tasks()
    prioritized = prioritize(tasks, energy)
    
    print(f"Energy level: {energy}/10")
    print(f"Priority tasks ({len(prioritized)} recommended):")
    for i, task in enumerate(prioritized[:5], 1):
        print(f"  {i}. {task.get('description', 'Unnamed task')}")
    
    if len(prioritized) < len(tasks):
        print(f"\nNote: {len(tasks) - len(prioritized)} tasks deferred to higher-energy day.")

if __name__ == "__main__":
    main()
```

### Step 4: Set Up Optional Local LLM (Ollama)

If you want AI-assisted task breakdown and planning:

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull a small, efficient model
ollama pull phi3:mini

# Verify it works
ollama run phi3:mini "List 3 gentle productivity tips for low-energy days"
```

Test your local LLM:
```bash
ollama run phi3:mini "Help me prioritize these 5 tasks given I have low energy today"
```

### Step 5: Create Your Configuration Templates

Set up project-specific configurations:

```bash
# Create your productivity directory structure
mkdir -p ~/productivity/{daily,weekly,projects,reference}

# Create a daily planning template
cat > ~/productivity/daily/template.md << 'EOF'
# Daily Plan - {date}

## Energy Level (1-10): ______

## Essential Tasks (3 max):
1. [ ] [Task description] - Energy required: [1-3]
2. [ ] [Task description] - Energy required: [1-3]
3. [ ] [Task description] - Energy required: [1-3]

## If Energy Permits (stretch goals):
- [ ] Optional task 1
- [ ] Optional task 2

## Evening Review:
- What did I complete today?
- What energy level did I have?
- What adjust for tomorrow?
EOF
```

## Energy-Aware Patterns and Anti-Patterns

### Helpful Patterns

- **Task triage by energy**: Before looking at your task list, check your energy level. Only select tasks that match your current capacity.
- **Defining "done" conservatively**: On a scale of 1-10, if you're at 3, completing one gentle task is a victory, not a failure.
- **Energy debt tracking**: Note when you've exceeded your energy capacity, without shame. This data informs future planning.
- **Rest as a productive act**: Explicitly scheduling rest/recovery is not "wasting time" — it's energy management.

### Common Anti-Patterns

- **Carrying over perpetual incomplete tasks**: If a task remains undone after 3+ days, it may not be the right task for your current energy structure — reconsider, not retry.
- **Energy masking**: Using caffeine or stimulants to "power through" and then crashing harder. Track these patterns honestly.
- **Comparing to neurotypical productivity norms**: Your energy baseline is different. Systems adapted from general productivity advice may need significant modification.
- **All-or-nothing thinking**: "If I can't do everything, what's the point?" — This manual's approach values tiny completions highly.

## Troubleshooting Common Issues

| Problem | Solution |
|---|---|
| Tools won't start without internet | Check for offline-first alternatives; ensure data files are local |
| Energy logging feels like another chore | Simplify to one question per day; use voice memo if typing is difficult |
| Prioritization script produces too many/few tasks | Adjust energy_required thresholds in the script to match your reality |
| Local LLM responses are too slow | Use smaller model variants (phi3:mini, gemma:2b); don't run on hardware below requirements |
| Feeling overwhelmed by setup | Start with just a task list and energy log. Add tools incrementally over weeks. |

## Next Steps and Integration

Now that your local-first tools are set up, you're ready to integrate energy-aware scheduling. The next chapter covers the fundamentals of energy-aware scheduling systems that work with (not against) fluctuating capacity.

**Quick start checklist:**
- [ ] Installed at least one local-first task manager
- [ ] Created energy logging habit (even once-daily is a win)
- [ ] Set up basic prioritization considering energy levels
- [ ] Tested that tools work offline
- [ ] Created at least one configuration template

