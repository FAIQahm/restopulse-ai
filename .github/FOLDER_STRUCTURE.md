# Repository Folder Structure

This document describes the organization of the RestoPulse AI repository.

## 📁 Folder Organization

### Root Directory
- `README.md` - Main project documentation
- `LICENSE` - Project license file

### `/workflows/`
Contains n8n workflow JSON files for the automation system:
- `🟡 Workflow combined for whatsapp (1).json` - WhatsApp integration workflow
- `🟡 Workflow for combined website.json` - Website chat integration workflow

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

1. **Workflow Files** (.json) → Place in `/workflows/`
2. **Documentation** (.md except README.md) → Place in `/docs/`
3. **Images/Diagrams** (.png, .jpg, etc.) → Place in `/assets/`
4. **Configuration Files** → Keep in root directory
5. **README.md** → Keep in root directory

## 🔄 Updating References

If you move or rename files, remember to update:
- Image paths in README.md
- Links in documentation files
- References in workflow files (if applicable)
