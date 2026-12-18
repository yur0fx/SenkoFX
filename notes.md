## Senko FX 1.14.0: old projects open clean

- Fixes **"After Effects warning: effect control conversion required in effect "Senko Rainbow Lines". Some effect controls will be reset."** (and the same for other Senko effects) when opening a project made with an older Senko FX, e.g. a project file shared by someone else.
- Cause: up to 1.13.0 each control's saved ID followed its position. 1.8.0 added the "... Extras" controls before Output / Finish, so in projects from 1.7.1 or older a group header sat on the Output menu's ID.
- Fix: control IDs are frozen. Checked every effect against every release 1.0.0-1.13.0: projects from 1.7.0 and newer open with 0 clashes and 0 lost values. Old projects (1.7.1 or older) only get Output reset to Full Picture.
- No look or speed changes. Untested in real After Effects yet.
