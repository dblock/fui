### 0.7.1 (Next)

* [#64](https://github.com/dblock/fui/pull/64): Pin GitHub Actions to commit SHAs, and have Dependabot update ruby-gem-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
* [#64](https://github.com/dblock/fui/pull/64): Update danger-pr-comment to 0.4.0 - [@dblock](https://github.com/dblock).
* [#64](https://github.com/dblock/fui/pull/64): Upgrade ruby-gem-release to 0.12.0 - [@dblock](https://github.com/dblock).
* Your contribution here.

### 0.7.0 (2026/11/25)

* [#53](https://github.com/dblock/fui/pull/53): Test on Ruby 2.7, 3.4, and 4.0 with a `matrix.entry` matrix and current GitHub Actions - [@dblock](https://github.com/dblock).
* [#54](https://github.com/dblock/fui/pull/54): Lint Markdown, YAML, and spelling with rubocop-md, rubocop-prose, rubocop-spellcheck, and rubocop-yaml in a separate Lint workflow, and clean up documentation - [@dblock](https://github.com/dblock).
* [#55](https://github.com/dblock/fui/pull/55): Run CI pushes only on the default branch, cancel superseded pull request runs, and bound job times - [@dblock](https://github.com/dblock).
* [#56](https://github.com/dblock/fui/pull/56): Update Danger to the danger/danger-pr-comment 0.3.0 workflows and gem - [@dblock](https://github.com/dblock).
* [#62](https://github.com/dblock/fui/pull/62): Pin the danger/danger-pr-comment 0.3.0 workflows by commit, skip empty Danger comments, and cancel superseded Danger runs - [@dblock](https://github.com/dblock).
* [#58](https://github.com/dblock/fui/pull/58): Find imports without a space or with extra spaces, such as `#import"header.h"` - [@dblock](https://github.com/dblock).
* [#59](https://github.com/dblock/fui/pull/59): Find headers referenced with `#include`, including from `.c`, `.cc`, and `.cpp` files - [@dblock](https://github.com/dblock).
* [#60](https://github.com/dblock/fui/pull/60): Find imports whose case differs from the header file name, such as `#import "myclass.h"` for `MyClass.h` - [@dblock](https://github.com/dblock).
* [#63](https://github.com/dblock/fui/pull/63): Release with ruby-gem-release through a manually dispatched GitHub Actions workflow and RubyGems Trusted Publishing - [@dblock](https://github.com/dblock).

### 0.6.0 (2026/04/12)

* [#45](https://github.com/dblock/fui/pull/45): Migrated from Travis CI to GitHub Actions with danger-pr-comment workflow - [@dblock](https://github.com/dblock).
* [#47](https://github.com/dblock/fui/pull/47): Fixed `ArgumentError: invalid byte sequence in UTF-8` when processing files with non-UTF-8 encoding - [@dblock](https://github.com/dblock).
* [#48](https://github.com/dblock/fui/pull/48): Fixed `NameError: undefined local variable or method 'project_path'` in verbose mode - [@dblock](https://github.com/dblock).
* [#49](https://github.com/dblock/fui/pull/49): Added summary output to `find` command: prints `Found N unused header(s).` or `No unused imports found.` - [@dblock](https://github.com/dblock).
* [#50](https://github.com/dblock/fui/pull/50): Fixed `delete` command to also remove `.mm` (Objective-C++) implementation files - [@dblock](https://github.com/dblock).
* [#51](https://github.com/dblock/fui/pull/51): Added support for Ruby 4.x - [@dblock](https://github.com/dblock).
* [#52](https://github.com/dblock/fui/pull/52): Clarified README: fui finds unreferenced header files, not unused imports within files - [@dblock](https://github.com/dblock).

### 0.5.0 (2018/12/19)

* [#29](https://github.com/dblock/fui/pull/29): Added support for ignoring paths through `-i`, `--ignore-path` - [@jeffctown](https://github.com/jeffctown).
* [#28](https://github.com/dblock/fui/pull/28): Added support for finding global imports (bracket notation) - [@jeffctown](https://github.com/jeffctown).
* [#28](https://github.com/dblock/fui/pull/28): Added ability to turn off global or local import checks through `-g`, `--ignore-global-imports` or `-l`, `--ignore-local-imports` - [@jeffctown](https://github.com/jeffctown).
* [#28](https://github.com/dblock/fui/pull/28): The `--ignorexib` option has been renamed to `--ignore-xib-files` - [@jeffctown](https://github.com/jeffctown).
* [#31](https://github.com/dblock/fui/pull/31): Added Danger, PR linter and a README TOC - [@jeffctown](https://github.com/jeffctown).
* [#32](https://github.com/dblock/fui/pull/32): Added support for ignoring bridging headers - [@jeffctown](https://github.com/jeffctown).
* [#33](https://github.com/dblock/fui/pull/33): Added RELEASING.md to document release process - [@jeffctown](https://github.com/jeffctown).

### 0.4.1 (2017/8/16)

* [#24](https://github.com/dblock/fui/pull/24): Support .mm files - [@shachlan](https://github.com/Shachlan).

### 0.4.0 (2016/5/14)

* [#20](https://github.com/dblock/fui/pull/20): Added `-x`, `--ignorexib`, find unused classes referenced from its own XIB - [@Ezor](https://github.com/Ezor).

### 0.3.0 (2014/2/7)

* [#5](https://github.com/dblock/fui/issues/5): Explicitly require Ruby 1.9.3 or later in .gemspec - [@paulyoung](https://github.com/paulyoung).
* [#4](https://github.com/dblock/fui/issues/4): Added support for .storyboard and .xib `customClass` references - [@dblock](https://github.com/dblock).

### 0.2.0 (2014/1/23)

* By default will display "(simulation)" because no actual files are being deleted - [@dblock](https://github.com/dblock).
* Fui's exit code with `find` will be the number of unused references found - [@dblock](https://github.com/dblock).

### 0.1.1 (2014/1/22)

* Fix: properly handle .pch includes - [@dblock](https://github.com/dblock).

### 0.1.0 (2014/1/22)

* Initial public release, based on code by [@dstnbrkr](https://github.com/dstnbrkr) - [@dblock](https://github.com/dblock).
