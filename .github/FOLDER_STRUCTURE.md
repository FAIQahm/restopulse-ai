# Repository Folder Structure

This document describes the organization of the RestoPulse AI repository.

## 📁 Folder Organization

### Root Directory
- `README.md` - Main project documentation
- `LICENSE` - Project license file

### `/N8N workflows/`
Contains all n8n workflow projects with their configurations and documentation:
- `README.md` - Overview of all n8n workflows and setup instructions
- `whatsapp-workflow/` - WhatsApp integration project
  - `🟡 Workflow combined for whatsapp (1).json` - WhatsApp workflow configuration
  - `README.md` - WhatsApp workflow documentation
- `website-workflow/` - Website chat integration project
  - `🟡 Workflow for combined website.json` - Website workflow configuration
  - `README.md` - Website workflow documentation

### `/docs/`
Contains project documentation files:
- `Costing_estimation.md` - Project cost analysis and break-even calculations
- `Demo_video_link.md` - Links to project demo videos

### `/assets/`
Contains visual assets and workflow diagrams:
- `combined-for-whatsapp` - WhatsApp workflow visualization
- `combined-website-workflow.png` - Website workflow diagram

## 📋 How to Add New Files

When adding new files to this repository, please follow these guidelines:

1. **N8N Workflow Projects** → Create a new folder under `/N8N workflows/` with:
   - Workflow JSON file(s)
   - README.md documenting the workflow
   - Any related scripts or prompts
2. **General Documentation** (.md except README.md) → Place in `/docs/`
3. **Images/Diagrams** (.png, .jpg, etc.) → Place in `/assets/`
4. **Configuration Files** → Keep in root directory
5. **Main README.md** → Keep in root directory

## 🔄 Updating References

If you move or rename files, remember to update:
- Image paths in README.md
- Links in documentation files
- References in workflow files (if applicable)
- Update the main `/N8N workflows/README.md` when adding new workflows

## 📂 Complete Structure

```
restopulse-ai/
├── .github/
│   └── FOLDER_STRUCTURE.md
├── N8N workflows/
│   ├── README.md
│   ├── whatsapp-workflow/
│   │   ├── 🟡 Workflow combined for whatsapp (1).json
│   │   └── README.md
│   └── website-workflow/
│       ├── 🟡 Workflow for combined website.json
│       └── README.md
├── assets/
│   ├── combined-for-whatsapp
│   └── combined-website-workflow.png
├── docs/
│   ├── Costing_estimation.md
│   └── Demo_video_link.md
├── LICENSE
└── README.md
```
