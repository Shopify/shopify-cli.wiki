The CLI is meant to be an interactive tool. It can prompt users for input required to complete a task, and it should produce human-friendly output to show progress, results and errors.

## Text formatting
You can and should use text symbols, ANSI color, and styles (bold, italic, and underline) to make text easier to understand and highlight important elements.

### Colors
There are [8 standard (ANSI) terminal colors](https://en.wikipedia.org/wiki/ANSI_escape_code#Colors), each with regular and "bright" shades. The 8 colors are black, white, blue, green, cyan, red, purple, and yellow. However, exact colors differ on different users’ screens, depending on their system and configuration. Users may adjust their default foreground and background to any color, and users can also modify how the standard colors appear.

**Note:** the default (non-bright) blue color is hard to read on dark backgrounds, and the default red color can be problematic for people with color blindness.

### Contextual colors and styles
The CLI uses certain colors and styles consistently to mark different information:

- Print examples of commands in cyan
- Underline URLs
- Make headings bold (e.g. in help text)
- Highlight user-generated or user-defined output in green
- Print keyboard shortcuts in yellow

### How to format text in code
The text formatter has a simple syntax to adjust any output string, using a color, style or contextual formatting. For example:

`Run {{command:shopify create node}} to create a new Node.js project.` will output "shopify create node" in the command style (cyan).
