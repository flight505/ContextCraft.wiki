# User Interface Overview

The ContextCraft user interface is designed to be intuitive and efficient, providing all the tools you need to select and format your code for AI interactions. This page provides an overview of the main components of the interface.

## Main Application Window

The ContextCraft application window is divided into several key areas:

![ContextCraft Main Window](https://github.com/user-attachments/assets/24a71305-eeb2-4468-9344-18ab874bc544)

1. **App Header**: Contains the application title, Guide button, theme toggle, and GitHub link
2. **Sidebar**: Located on the left side, this panel contains the folder browser and file selection tools
3. **File Tree**: The central panel displays your project files in a hierarchical structure
4. **Control Container**: The right panel provides configuration options, format controls, and export buttons
5. **Custom Instructions**: A collapsible panel for adding prompts and instructions to include with your code
6. **Status Bar**: Shows token counts, processing status, and other information at the bottom of the application

## App Header

The app header provides navigation and utility functions:

- **Application Title**: Displays "ContextCraft" on the left
- **Guide Button**: Opens the in-app help documentation
- **Theme Toggle**: Switches between light, dark, and system themes
- **GitHub Link**: Takes you to the ContextCraft GitHub repository

## Sidebar

The sidebar is your primary tool for project navigation and file selection:

![Sidebar](https://github.com/user-attachments/assets/24a71305-eeb2-4468-9344-18ab874bc544)

### Key Components:

1. **Project Selection**:
   - **Select Folder**: Opens a file browser to choose your project directory
   - **Current Folder Path**: Displays the path to the selected project
   - **Action Buttons**: Refresh, clear selection, and remove all folders

2. **Search Bar**:
   - Filter files by name to quickly find what you need
   - Clear search with the X button

3. **File Tree Header**:
   - Displays file count and selection count
   - Contains buttons for ignore patterns and sorting

## File Tree Panel

The File Tree panel is the central component of the ContextCraft interface, displaying your project's files and directories in a hierarchical structure.

### Key Features:

1. **Checkboxes**: Click checkboxes to select or deselect files for inclusion in your output.
2. **Folder Expansion**: Click on folder names or the chevron icon to expand/collapse directories.
3. **Folder Selection**: Checking a folder automatically selects all eligible files within it.
4. **Indentation**: The tree uses indentation to represent the directory hierarchy.
5. **File Icons**: Different icons represent files and folders for easy visual identification.
6. **Token Counts**: Files display their token counts in parentheses next to their names.
7. **Exclusion Indicators**: Files excluded by ignore patterns show an "Excluded" label.

### Keyboard Navigation:

The file tree supports keyboard navigation:
- Use arrow keys to move up and down the tree
- Use right arrow to expand a folder and left arrow to collapse it
- Use space to select/deselect the current item

## Control Container

The Control Container panel provides access to ContextCraft's configuration options and export functionality:

![Control Container](https://github.com/user-attachments/assets/24a71305-eeb2-4468-9344-18ab874bc544)

### Key Components:

1. **File Tree Mode**: A dropdown to select how the file tree is displayed in the output:
   - **None**: No file tree is included in the output
   - **Selected Only**: Only selected files are shown in the tree
   - **Selected with Path**: Selected files with their parent directories
   - **Complete Tree**: The full project structure

2. **Output Format**: Choose between different output formats:
   - **XML**: Structured format with clear sections
   - **Markdown**: Readable format with code blocks
   - **Plain Text**: Simple text format with separators

3. **Model Selection**: Choose the target AI model to optimize for:
   - Models are fetched from OpenRouter API
   - Each model displays its name and context limit
   - The selected model determines token count warnings

4. **Context Optimization**: Tools to reduce token usage:
   - **Compression**: Toggle to enable function body compression
   - **Comment Removal**: Toggle to remove comments from code
   - **Keep Docstrings**: Option to preserve documentation comments

5. **Token Usage Bar**: Visual indicator showing what percentage of the selected model's context limit is being used.

6. **Action Buttons**: 
   - **Copy**: Copy formatted output to clipboard
   - **Download**: Save formatted output as a file

7. **Custom Instructions Toggle**: Shows or hides the instructions panel.

## Custom Instructions Panel

When enabled, this panel appears beneath the Control Container and allows you to add text instructions, context, or questions to include with your exported code:

![Custom Instructions](https://github.com/user-attachments/assets/24a71305-eeb2-4468-9344-18ab874bc544)

- Plain text editor for entering instructions
- Instructions are included in the formatted output
- Supports basic formatting (plain text or markdown depending on your output format)

## Status Indicators

ContextCraft provides various status indicators to help you monitor your selections and processing:

### Token Usage Bar

The token usage bar changes color based on usage:
- **Green**: Safe usage (under 75% of the limit)
- **Yellow**: Approaching limit (75-95% of the limit)
- **Red**: At or exceeding limit (over 95% of the limit)

### File Stats

The file stats section shows:
- Total number of files in the project
- Number of selected files
- Total token count for selected files

### Processing Status

During operations like loading a large project or processing files, ContextCraft provides real-time feedback with status messages and toast notifications for important events.

---

**Next Steps**: Now that you understand the interface, learn about the core features starting with [Project Navigation](./Project-Navigation). 