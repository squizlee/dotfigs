# AGENTS.md (dotfigs)

Notes for agents working in this repo. Global preferences live in
`cerebrum/AGENTS.md`; what each folder is for is in `README.md`.

## Emacs (`emacs/`)

- The config is `emacs/config.org`. Emacs tangles it to `config.el`
  (gitignored) on every start. `init.el` is symlinked to `~/.config/emacs/init.el`.
- Never launch or restart the GUI Emacs. Ask the user to restart it.
- Test with `emacs/batch-test`. It loads the real config headless and sends
  history, recent files, known projects and the treemacs workspace to a temp dir.
  Pass `-l test.el` or `--eval '...'`, and keep test files out of the repo.
  Missing packages get installed into `~/.config/emacs/elpa`, the same as on startup.
- Headless behaviour that looks like a config bug but isn't:
  - eglot connects on the first command: `(run-hooks 'post-command-hook)`, then
    wait with `accept-process-output`.
  - `global-corfu-mode` skips batch Emacs: call `(corfu-mode 1)`.
  - Flymake starts on an idle timer: call `(flymake-start)`.
  - `save-buffer` skips unmodified buffers, so save hooks don't run:
    `(set-buffer-modified-p t)` first.
  - Prompts read stdin: `echo y | emacs/batch-test ...`.
  - `kbd` splits on spaces; type a space as `SPC`. Use `execute-kbd-macro`
    after `switch-to-buffer` and in the right Evil state.
  - Nothing is drawn: faces and fonts can't be checked visually. Say so.
- GUI Emacs launched from the Dock or Hammerspoon only gets `/usr/bin:/bin` on
  PATH; `exec-path-from-shell` fixes that, but only in GUI frames. To check it,
  run Emacs under `env -i HOME=$HOME SHELL=/bin/zsh PATH=/usr/bin:/bin:/usr/sbin:/sbin`
  and call `exec-path-from-shell-initialize` directly.
