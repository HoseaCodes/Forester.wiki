
### Navigation and Basic Editing

1. **Moving the Cursor:**
   - `h`: Move left
   - `j`: Move down
   - `k`: Move up
   - `l`: Move right

2. **Jumping Words:**
   - `w`: Jump forward to the start of a word
   - `e`: Jump forward to the end of a word
   - `b`: Jump backward to the start of a word

3. **Scrolling:**
   - `Ctrl + f`: Scroll forward one screen
   - `Ctrl + b`: Scroll backward one screen
   - `Ctrl + d`: Scroll forward half a screen
   - `Ctrl + u`: Scroll backward half a screen

4. **Inserting and Appending:**
   - `i`: Insert text before the cursor
   - `a`: Append text after the cursor
   - `A`: Append text at the end of the current line

5. **Deleting:**
   - `x`: Delete character under the cursor
   - `dw`: Delete from cursor to the start of the next word
   - `dd`: Delete the entire current line

6. **Undo and Redo:**
   - `u`: Undo the last change
   - `Ctrl + r`: Redo the last undone change

### Searching and Replacing

7. **Searching:**
   - `/pattern`: Search forward for pattern
   - `?pattern`: Search backward for pattern
   - `n`: Move to the next search result
   - `N`: Move to the previous search result

8. **Replacing:**
   - `:s/old/new/g`: Replace all occurrences of 'old' with 'new' in the current line
   - `:%s/old/new/g`: Replace all occurrences of 'old' with 'new' in the entire file
   - `:s/old/new/gc`: Replace with confirmation for each occurrence

### Working with Files and Buffers

9. **Saving and Exiting:**
   - `:w`: Save changes
   - `:q`: Quit Vim (close window)
   - `:q!`: Quit without saving changes
   - `:wq` or `:x`: Save changes and quit

10. **Managing Buffers:**
    - `:e filename`: Open a file for editing
    - `:bnext` (or `:bn`): Switch to the next buffer
    - `:bprev` (or `:bp`): Switch to the previous buffer
    - `:bd` (or `:bdelete`): Close the current buffer

### Other Useful Commands

11. **Copy and Paste:**
    - `yy`: Yank (copy) the current line
    - `p`: Paste the yanked text below the cursor
    - `P`: Paste the yanked text above the cursor

12. **Indenting:**
    - `>>`: Indent current line
    - `<<`: Un-indent current line

13. **Visual Mode:**
    - `v`: Start visual mode to select text
    - `V`: Start linewise visual mode
    - `Ctrl + v`: Start blockwise visual mode

14. **Miscellaneous:**
    - `.`: Repeat the last change
    - `Ctrl + g`: Show current file name and position
    - `:help keyword`: Open help for a specific keyword

### Customizing Vim

15. **Customizing Vim:**
    - `:set number`: Display line numbers
    - `:set hlsearch`: Highlight search results
    - `:set ignorecase`: Ignore case when searching
    - `:set autoindent`: Enable auto-indentation

These commands cover a wide range of tasks and should help developers become more efficient with Vim. As you get more comfortable, consider exploring Vim plugins and customizations to further tailor your editing experience.