![File Organizer Banner](https://raw.githubusercontent.com/julie-ai-projects/file-organizer-demo/main/banner.png)

# File Organizer (Demo)

A Python automation script that organizes files in a folder by file type.

## Features
- Automatically sorts files from `source/` into subfolders in `organized/`
- Creates folders for each file extension
- Prints log of all moved files

## How to Run
1. Put files you want to organize into `source/`
2. Run the script:
```bash
python main.py
```
3. Check the `organized/` folder for sorted files

## Example Output
```
Moved report.pdf → organized/pdf/
Moved photo.jpg → organized/jpg/
Moved notes.txt → organized/txt/
✅ All files organized!
```
