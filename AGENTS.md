# Page authoring rules

- Create all new standalone HTML pages under `pages/`.
- Edit existing pages under `pages/` in place; do not create new page files in the repository root.
- For a page kept in its own folder, store its page-specific assets in that folder's `assets/` directory.
- When copying an existing self-contained page bundle into `pages/<page-name>/`, preserve its companion `*_files` directory beside the HTML and keep its relative asset paths working unless the user asks to reorganize those assets.
- Keep existing root-level project files unchanged unless the user specifically asks to move or edit them.
