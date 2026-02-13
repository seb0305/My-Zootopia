# Animals Web Generator
**Interactive HTML Site Generator from Animals API Data with Dynamic Cards**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![HTML5](https://img.shields.io/badge/HTML5-latest-orange)](https://developer.mozilla.org/en-US/docs/Web/HTML)

## 🎯 Features

| Feature | Description |
|---------|-------------|
| **Animal Data Loader** | Loads comprehensive JSON data from Animals API (20k+ chars of facts, taxonomy, locations) |
| **Dynamic Card Builder** | Serializes each animal into styled HTML cards with name, diet, locations, type |
| **Template Injection** | Replaces placeholders in `animals_template.html` to generate full interactive site |
| **Error Handling** | Skips empty records; falls back gracefully for missing fields like locations or diet |
| **One-Command Generation** | `python animals_web_generator.py` → instant `animals.html` ready to open in browser |

## 🏗️ Tech Stack

**Frontend:** HTML5 + CSS (via `animals_template.html`)  
**Backend:** Pure Python 3 (no frameworks)  
**Data:** JSON from Animals API (`animals_data.json`)  
**Paths:** Configurable `TEMPLATE_PATH`, `DATA_PATH`, `OUTPUT_PATH`

## 🚀 Quick Start

```bash
# Clone & install (no external deps needed!)
git clone https://github.com/seb0305/Animals-Web-Generator.git
cd Animals-Web-Generator

# Ensure files are in place
# animals_data.json (from API)
# animals_template.html (your template)

# Generate site
python animals_web_generator.py

# Open output
# Visit file://path/animals.html in browser
```

## 🎮 How to Use
1. Prepare Data
Place animals_data.json (API export) and animals_template.html in project root.

2. Generate Site
Run python animals_web_generator.py → Creates animals.html with all animal cards.

3. View Interactive Site
Open animals.html → Scroll cards showing animal name, diet, locations, type.

4. Customize
Edit template → Rerun script → Instant new site (e.g., add search/filter JS).

## 🧠 Core Algorithm
- Loads full JSON list of animals.

- For each: Builds <li class="cards-item"> with name/title, diet/location/type if available.

- Filters empty records (if not any(name, diet, locations, type)).

- Injects all cards into template via REPLACE_ANIMALS_INFO placeholder.

- Writes self-contained HTML—no server needed.

## 📝 Development
```bash
# Debug run
python -m animals_web_generator

# Test functions
python -c "from animals_web_generator import load_data; print(len(load_data()))"

# Lint
pip install black; black animals_web_generator.py
```

🙌 Contributing
- Fork & clone

- Add new serializers (e.g., images/habitat).

- Improve template responsiveness → Test generate → Submit PR


## 📄 License
MIT - Free for educational use!