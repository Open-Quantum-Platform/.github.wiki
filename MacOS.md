The MacOS requires special attention to the installation of prerequisites.

1. Install and update Homebrew assuming bshell environment.
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. Install cmake and ninja.
```bash
brew install cmake ninja
```
3. Download OQP.
```bash
git clone ssh://git@qchemlab.knu.ac.kr:21022/open-quantum-package/modules.git
```
