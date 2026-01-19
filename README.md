# Supabase CLI Enhanced Completion

Enhanced shell completion support for the Supabase CLI across multiple shells.

## Overview

This package provides intelligent auto-completion for the Supabase CLI tool, supporting bash, zsh, fish, and PowerShell. The completion scripts offer comprehensive support for commands, subcommands, flags, and arguments, making it easier to work with Supabase projects from the command line.

## Features

- **Multi-shell support**: bash, zsh, fish, and PowerShell
- **Intelligent completion**: Commands, subcommands, flags, and arguments
- **Advanced directive handling**: No-space, keep-order, file filtering
- **Cross-platform compatibility**: Works on Linux, macOS, and Windows
- **Integration with existing completion frameworks**

## Installation

### Debian/Ubuntu (via package)

```bash
# Install the package
sudo dpkg -i supabase-enh_1.0.0-1_all.deb

# Or build from source
dpkg-buildpackage -us -uc
sudo dpkg -i ../supabase-enh_1.0.0-1_all.deb
```

### Manual Installation

#### Bash

```bash
# Copy the completion script
sudo cp bash/supabase /usr/share/bash-completion/completions/supabase

# Or for user-only installation
mkdir -p ~/.local/share/bash-completion/completions
cp bash/supabase ~/.local/share/bash-completion/completions/supabase
```

#### Zsh

```bash
# Copy to zsh site-functions
sudo cp zsh/supabase /usr/share/zsh/site-functions/_supabase

# Or for user-only installation
mkdir -p ~/.local/share/zsh/site-functions
cp zsh/supabase ~/.local/share/zsh/site-functions/_supabase
# Add to fpath in ~/.zshrc: fpath=(~/.local/share/zsh/site-functions $fpath)
```

#### Fish

```bash
# Copy to fish completions directory
sudo cp fish/supabase /usr/share/fish/vendor_completions.d/supabase.fish

# Or for user-only installation
mkdir -p ~/.config/fish/completions
cp fish/supabase ~/.config/fish/completions/supabase.fish
```

#### PowerShell

```powershell
# Create module directory
New-Item -ItemType Directory -Force -Path "$env:PSModulePath\supabase-completion"

# Copy the completion script
Copy-Item powershell/supabase "$env:PSModulePath\supabase-completion\supabase.ps1"

# Add to PowerShell profile
Add-Content $PROFILE ". `"$env:PSModulePath\supabase-completion\supabase.ps1`""
```

## Usage

After installation, completion will be automatically available for the `supabase` command. Simply type `supabase` followed by a space and press `Tab` to see available completions.

### Examples

```bash
# Complete subcommands
supabase <Tab>
# Shows: start, stop, status, db, functions, storage, etc.

# Complete flags
supabase start --<Tab>
# Shows: --help, --debug, --exclude, etc.

# Complete with descriptions (in supported shells)
supabase db <Tab>
# Shows commands with descriptions
```

## Shell-Specific Features

### Bash
- Integrates with bash-completion framework
- Supports completion descriptions
- Advanced directive handling (no-space, keep-order)
- File extension and directory filtering

### Zsh
- Uses native zsh completion system with `compdef`
- Rich completion descriptions with `_describe`
- ActiveHelp support for contextual hints
- File and directory filtering

### Fish
- Native fish completion syntax
- Caching for performance optimization
- Order preservation support
- Smart completion filtering

### PowerShell
- Cross-platform PowerShell support (5.1+ and 7+)
- Multiple completion modes (TabCompleteNext, Complete, MenuComplete)
- Rich formatting with descriptions
- Special character escaping

## Building from Source

### Prerequisites

- `debhelper` (>= 13)
- `dpkg-dev`

### Build Process

```bash
# Clone or extract source
cd supabase-enh

# Build Debian package
dpkg-buildpackage -us -uc

# Install
sudo dpkg -i ../supabase-enh_1.0.0-1_all.deb
```

## Troubleshooting

### Completion not working

1. **Verify installation**: Check that completion files are in the correct locations
2. **Restart shell**: Source your shell configuration or start a new shell session
3. **Check supabase CLI**: Ensure the `supabase` command is available in your PATH

### Bash-specific issues

```bash
# Reload bash completions
source /usr/share/bash-completion/bash_completion

# Check if completion is loaded
complete -p supabase
```

### Zsh-specific issues

```zsh
# Rebuild completion cache
rm -f ~/.zcompdump*
compinit

# Check if function is loaded
which _supabase
```

### Fish-specific issues

```fish
# Reload fish completions
fish_update_completions

# Check if completion is available
complete -C supabase
```

## Development

### Generating Completions

The completion scripts in this package are generated from the Supabase CLI itself using the `__complete` hidden command. To regenerate:

```bash
# Generate bash completion
supabase completion bash > bash/supabase

# Generate zsh completion  
supabase completion zsh > zsh/supabase

# Generate fish completion
supabase completion fish > fish/supabase

# Generate PowerShell completion
supabase completion powershell > powershell/supabase
```

### Testing

Test completions manually in each shell:

```bash
# Bash
bash -c "source bash/supabase; complete -p supabase"

# Zsh  
zsh -c "source zsh/supabase; which _supabase"

# Fish
fish -c "source fish/supabase; complete -C supabase"
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test across all supported shells
5. Submit a pull request

## License

This project is licensed under the GNU General Public License v3.0 or later. See the `debian/copyright` file for full license text.

## Author

**Lenik** <supabase-enh@bodz.net>

## Changelog

### Version 1.0.0-1 (2026-01-19)

- Initial release
- Added bash completion with advanced directive handling
- Added zsh completion with compdef integration  
- Added fish shell completion with native support
- Added PowerShell completion for cross-platform usage
- Debian packaging support
- Comprehensive documentation
