# ENEMY

> *"Betrayal never comes from an enemy."*

**ENEMY** is a fast, curated, open-source directory of cybersecurity tools built for Red Teamers, Blue Teamers, OSINT investigators, and AppSec researchers.

## Contributing

Want to add a tool to the arsenal?
1. Fork this repository.
2. Open `tools.json` and append your entry following this schema:

```json
{
  "name": "Tool Name",
  "category": "Subcategory",
  "team": "Red Team | Blue Team | OSINT | Web AppSec",
  "description": "Concise description of what the tool does.",
  "command": "example --flag target",
  "os": ["Linux", "Windows", "macOS"],
  "license": "Open Source | Freemium | Commercial",
  "url": "https://official-link.com"
}
```

3. Submit a Pull Request.

## Disclaimer
All tools listed in this repository are intended strictly for educational purposes and authorized security assessments.
