# c4cash's RmlUi fork

This branch (`c4cash/6.3`) is RmlUi 6.3 (tag `6.3`, ba95ffe) plus the commits below. c4cash fetches it by commit sha (CMakeLists.txt, FetchContent `RmlUi`).

## Our commits

1. An animation replaces a running transition of the same property (`Element::StartAnimation`; standard CSS, stock refused with "multiple animations"). An `animation` is still refused over another `animation` or an `Animate()` call on the same property; an `Animate()` call overrides anything. slonermike/c4cash#1132; upstream candidate: #1137.

## Not in this branch

The GL3 renderer's palette hooks are applied by c4cash's CMake at configure time (CMakeLists.txt, ctest `ui_gl3_patch`, `platform/ui_gl3_hooks.*`), not as commits here. On an upgrade re-check their anchors.

## Upgrading to a new RmlUi tag

    git fetch upstream --tags       # upstream = https://github.com/mikke89/RmlUi
    git checkout -b c4cash/<new> <new tag>
    git cherry-pick <our commits above>
    # build c4cash, run ctest rmlui_anim_replaces_transition and ui_gl3_patch, then pin the new head sha in c4cash's CMakeLists.txt

The pinned sha in c4cash's CMakeLists.txt is bumped in the same c4cash PR as any commit added here.
