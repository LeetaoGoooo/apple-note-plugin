# Apple Notes Plugin for Claude Code

A powerful Claude Code plugin that enables seamless interaction with Apple Notes on macOS. Create, read, edit, search, organize, and manage your notes through natural language commands.

## ✨ Features

- 📝 **Full CRUD Operations** - Create, read, update, delete notes
- 📂 **Folder Management** - Create, rename, delete folders
- 🔍 **Fast Search** - Database-level filtering for instant results
- 📊 **Batch Operations** - Move/delete multiple notes at once
- 📋 **Metadata Access** - Get creation dates, modification dates, note IDs
- 📤 **Export** - Export notes to plain text or HTML with UTF-8 encoding
- 🔗 **Link Support** - Create clickable web links in notes
- 📎 **File References** - Add file path references to notes

## 📋 Requirements

- macOS with Apple Notes app
- Claude Code CLI
- Notes synced with iCloud or stored locally
- Automation permission for Claude Code to control Notes

## 🚀 Installation

### Option 1: Project-Local Installation (Recommended)

1. Clone or download this repository:
```bash
cd /path/to/your/project
git clone https://github.com/yourusername/apple-note-plugin.git
cd apple-note-plugin
```

2. The plugin is already configured in `.claude/skills/` - just start using it in Claude Code from your project directory!

### Option 2: User-Wide Installation

Copy the skill to your user-level skills directory:
```bash
cp -r .claude-plugin/skills/apple-note ~/.claude/skills/
```

## 🔧 Grant Permissions

When you first use the plugin, you may need to grant permissions:

1. Open **System Settings** > **Privacy & Security** > **Automation**
2. Find **Claude Code** in the list
3. Enable **Notes** under Claude Code's permissions

## 💻 Usage

### Basic Operations

**List your accounts:**
```
List my Apple Notes accounts
```

**List all notes in a folder:**
```
Show me all notes in the Notes folder
```

**Create a new note:**
```
Create a note in iCloud/Notes called "Shopping List" with content: "Milk, Eggs, Bread"
```

**Read a note:**
```
Read the note "Shopping List" in iCloud/Notes
```

**Update a note:**
```
Update the note "Shopping List" in iCloud/Notes with: "Milk, Eggs, Bread, Butter"
```

**Search notes:**
```
Search for notes containing "Claude" in the Notes folder
```

### Advanced Operations

**Folder management:**
```
Create a new folder called "Work" in my iCloud account
```

**Copy/Move notes:**
```
Copy the note "Meeting Notes" from Notes to Archive folder
Move the note "Project X" from Notes to Work folder
```

**Batch operations:**
```
Move all notes containing "test" to Archive folder
```

**Export notes:**
```
Export the note "Daily Notes" to /tmp/notes.md as HTML
```

### HTML Formatting

The plugin works with HTML for rich formatting:

```
Create a note called "Formatted Note" with:
<div><h1>Project Plan</h1></div>
<div><p>Phase 1: <b>Research</b></p></div>
<div><ul><li>Task 1</li><li>Task 2</li></ul></div>
```

## 📁 Available Scripts

All scripts are located in `.claude-plugin/skills/apple-note/scripts/`.

### Account & Folder
- `list-accounts.sh` - List all accounts
- `list-folders.sh [account]` - List folders
- `list-notes.sh [account] [folder]` - List notes with previews

### Note Operations
- `get-note.sh [account] [folder] <note_name>` - Read note content
- `get-note-meta.sh [account] [folder] <note_name>` - Get note metadata
- `create-note.sh [account] [folder] <note_title> [content]` - Create note
- `update-note.sh [account] [folder] <note_name> <content>` - Update note
- `rename-note.sh [account] [folder] <old_name> <new_name>` - Rename note
- `copy-note.sh [account] <source_folder> <note_name> <target_folder> [copy_name]` - Copy note
- `move-note.sh [account] <source_folder> <note_name> <target_folder>` - Move note
- `delete-note.sh [account] [folder] <note_name>` - Delete note
- `search-notes.sh [account] [folder] <keyword>` - Search notes
- `export-note.sh [account] [folder] <note_name> <output_file> [format]` - Export note

### Folder Operations
- `create-folder.sh [account] <folder_name>` - Create folder
- `delete-folder.sh [account] <folder_name>` - Delete folder (must be empty)
- `rename-folder.sh [account] <old_name> <new_name>` - Rename folder

### Batch Operations
- `batch-delete.sh [account] [folder] <keyword>` - Delete all notes matching keyword
- `batch-move.sh [account] <source_folder> <keyword> <target_folder>` - Move all notes matching keyword

### Attachments
- `add-attachment.sh [account] [folder] <note_name> <file_path>` - Add file reference
- `list-attachments.sh [account] [folder] <note_name>` - List attachments in note

### Links
- `create-link-preview.sh [account] [folder] <note_title> <url>` - Create note with link
- `create-note-with-links.sh [account] [folder] <note_title> <url1> [url2]...` - Create note with multiple links

## ⚠️ Known Limitations

### File Attachments
Apple Notes does **NOT** support programmatic file attachments via AppleScript. The `add-attachment.sh` script creates a clickable `file://` link in the note, but clicking it won't open the file directly. For true file attachments, manually drag files from Finder to Notes.

### Rich Link Previews
Rich link previews (with thumbnails, titles, descriptions) cannot be created via AppleScript. Links created by scripts appear as underlined clickable text without preview cards.

For rich previews, you can:
1. Manually paste URLs in Notes
2. Use the Shortcuts method (requires setup - see `setup-shortcut.sh`)

### Account Names
Default account is "iCloud", but many users have different accounts (e.g., "On My Mac", email addresses). The plugin will use the first available account if "iCloud" is not found. Run `list-accounts.sh` first to discover your account names.

## 🛠️ Technical Details

- **Safe Parameter Passing**: All scripts use `argv` for secure parameter passing (prevents shell injection)
- **Performance**: Search uses `whose` clause for database-level filtering
- **Error Handling**: Comprehensive try-catch blocks with structured error messages
- **UTF-8 Support**: Proper Unicode handling for international text
- **HTML Formatting**: Automatic `<div>` wrapping for proper Notes formatting

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## 📝 Version History

- **0.1.0** (2026-01-08) - Initial release
  - 26 scripts for complete Apple Notes automation
  - Full CRUD operations
  - Folder management
  - Batch operations
  - Search and export capabilities

## 👤 Author

Created by [@leetao](https://github.com/leetao)

## 🙏 Acknowledgments

Built for Claude Code - Anthropic's AI-powered CLI.
