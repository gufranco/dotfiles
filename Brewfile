# frozen_string_literal: true

################################################################################
# System specifications
################################################################################
model = Utils.safe_popen_read('sysctl', '-n', 'hw.model').strip
disk_bytes = Utils.safe_popen_read('diskutil', 'info', '/dev/disk0')[/\((\d+) Bytes\)/, 1].to_i
storage = ((disk_bytes / 1_073_741_824) + 255) / 256 * 256

################################################################################
# Gatekeeper
################################################################################
unquarantine = lambda do |target|
  "spctl --assess --type execute '#{target}' 2>/dev/null || xattr -dr com.apple.quarantine '#{target}'"
end

################################################################################
# Homebrew taps
################################################################################
tap 'bjarneo/cliamp', trusted: true
tap 'browsh-org/browsh', trusted: true
tap 'clojure/tools', trusted: true
tap 'dciabrin/ngdevkit', trusted: true
tap 'drhelius/geardome', trusted: true
tap 'gufranco/tap', trusted: true
tap 'hashicorp/tap', trusted: true
tap 'oven-sh/bun', trusted: true
tap 'withgraphite/tap', trusted: true

################################################################################
# AI Tools - Assistants & Coding Agents
################################################################################
brew 'agent-browser'
brew 'rtk'
# cask 'claude'
cask 'claude-code@latest'

################################################################################
# AI Tools - Local Inference
################################################################################
brew 'apfel' if Hardware::CPU.arm?
brew 'ollama'
# cask 'lm-studio' if Hardware::CPU.arm?

################################################################################
# Analytics & Monitoring - System
################################################################################
brew 'fastfetch'
brew 'htop'
brew 'macmon' if Hardware::CPU.arm?
brew 'osx-cpu-temp' if Hardware::CPU.intel?
cask 'coconutbattery'
cask 'mx-power-gadget' if Hardware::CPU.arm?
cask 'stats'

################################################################################
# Analytics & Monitoring - Logs
################################################################################
brew 'goaccess'
brew 'lnav'

################################################################################
# Audio & Music - Players
################################################################################
brew 'bjarneo/cliamp/cliamp'
brew 'cmus'
cask 'foobar2000'
cask 'spotify'

################################################################################
# Audio & Music - DAWs & Audio Editors
################################################################################
cask 'ableton-live-suite'
cask 'audacity'
if Hardware::CPU.intel?
  cask 'gufranco/tap/lmms', postinstall: unquarantine.call('/Applications/LMMS.app')
  cask 'gufranco/tap/m-vave-cubesuite', postinstall: unquarantine.call('/Applications/CubeSuite.app')
end
cask 'gufranco/tap/m-vave-m-upgrade', postinstall: unquarantine.call('/Applications/M-UPGRADE.app')
cask 'gufranco/tap/m-vave-midi-suite', postinstall: unquarantine.call('/Applications/MidiSuite.app')
cask 'midi-monitor'
cask 'reaper'

################################################################################
# Audio & Music - Trackers & Chiptune
################################################################################
cask 'gufranco/tap/famistudio', postinstall: unquarantine.call('/Applications/FamiStudio.app')
cask 'gufranco/tap/furnace', postinstall: unquarantine.call('/Applications/Furnace.app')
cask 'gufranco/tap/sunvox', postinstall: unquarantine.call('/Applications/SunVox.app')

################################################################################
# Audio & Music - Synthesizers
################################################################################
cask 'gufranco/tap/socalabs-sn76489'
cask 'surge-xt'
cask 'vcv-rack'

################################################################################
# Audio & Music - Utilities
################################################################################
cask 'background-music'

################################################################################
# Backup & Sync
################################################################################
brew 'rclone'
brew 'rsync'
cask 'maestral'

################################################################################
# Browsers & Web
################################################################################
brew 'browsh-org/browsh/browsh'
brew 'lynx'
cask 'firefox'
cask 'google-chrome'

################################################################################
# Calendar & Time
################################################################################
brew 'tty-clock'
cask 'meetingbar'

################################################################################
# Clipboard Managers
################################################################################
cask 'maccy'

################################################################################
# Database Tools
################################################################################
brew 'libpq'
brew 'mongocli'
brew 'pgcli'
brew 'supabase'
cask 'db-browser-for-sqlite'
cask 'dbeaver-community'
# cask 'mongodb-compass'
# cask 'redis-insight'

################################################################################
# Design Tools
################################################################################
# cask 'figma'

################################################################################
# Developer Tools - Languages & Runtimes
################################################################################
brew 'oven-sh/bun/bun', link: true
brew 'clojure/tools/clojure'
brew 'go', link: true
brew 'node', link: true
brew 'openjdk@21', link: false
brew 'python', link: true
brew 'ruby', link: true
brew 'rust', link: true

################################################################################
# Developer Tools - Package & Version Managers
################################################################################
brew 'cocoapods'
brew 'conan'
brew 'mise'
brew 'pnpm'
brew 'uv'
brew 'yarn'

################################################################################
# Developer Tools - Compilers & Build Tools
################################################################################
brew 'autoconf'
brew 'automake'
brew 'bear'
brew 'binutils'
brew 'bison'
brew 'cmake'
brew 'gcc'
brew 'gperf'
brew 'libtool'
brew 'llvm'
brew 'm4'
brew 'make'
brew 'mingw-w64'
brew 'pkgconf'

################################################################################
# Developer Tools - Libraries
################################################################################
brew 'ca-certificates'
brew 'gettext'
brew 'libiconv'
brew 'ncurses'
brew 'openssl'
brew 'readline'
brew 'sdl2-compat'
brew 'shared-mime-info'
brew 'zlib'

################################################################################
# Developer Tools - Containers
################################################################################
brew 'colima'
brew 'ctop'
brew 'dive'
brew 'docker'
brew 'docker-credential-helper'
brew 'gufranco/tap/kiban'
brew 'lima-additional-guestagents'

################################################################################
# Developer Tools - Kubernetes
################################################################################
brew 'helm'
brew 'k9s'
brew 'kubectx'
brew 'kubernetes-cli'

################################################################################
# Developer Tools - Infrastructure as Code
################################################################################
brew 'ansible'
brew 'opentofu'
brew 'hashicorp/tap/terraform'
brew 'terraform-docs'

################################################################################
# Developer Tools - Cloud & SaaS CLIs
################################################################################
brew 'awscli'
brew 'flyctl'
brew 'stripe-cli'
cask 'session-manager-plugin'
cask 'vercel'

################################################################################
# Developer Tools - JSON & YAML
################################################################################
brew 'jq'
brew 'yq'

################################################################################
# Developer Tools - Shell, CI & Container Linters
################################################################################
brew 'actionlint'
brew 'checkmake'
brew 'hadolint'
brew 'markdownlint-cli2'
brew 'shellcheck'
brew 'shfmt'
brew 'yamllint'

################################################################################
# Developer Tools - Language Linters
################################################################################
brew 'ast-grep'
brew 'cppcheck'
brew 'detekt'
brew 'gnu-indent'
brew 'golangci-lint'
brew 'luacheck'
brew 'pmd'
brew 'pyright'
brew 'rubocop'
brew 'swiftlint'
brew 'vint'

################################################################################
# Developer Tools - Spelling & Prose Linters
################################################################################
brew 'aspell'
brew 'typos-cli'
brew 'vale'

################################################################################
# Developer Tools - Testing & Coverage
################################################################################
brew 'bats-core'
brew 'gcovr'
brew 'lychee'

################################################################################
# Developer Tools - Benchmarking & Load Testing
################################################################################
brew 'hyperfine'
brew 'k6'
brew 'stress-ng'
brew 'toxiproxy'

################################################################################
# Developer Tools - HTTP Debugging
################################################################################
cask 'mitmproxy'
# cask 'postman'

################################################################################
# Developer Tools - Utilities
################################################################################
brew 'act'
brew 'entr'
brew 'fswatch'
brew 'mkcert'
brew 'pre-commit'
brew 'pygments'
brew 'universal-ctags'
cask 'devcleaner'

################################################################################
# Email & Communication
################################################################################
brew 'mailutils'
brew 'neomutt'
brew 'newsboat'
brew 'urlview'
cask 'discord'
cask 'slack'

################################################################################
# File Management - Navigation & Search
################################################################################
brew 'fd'
brew 'fzf'
brew 'ranger'
brew 'ripgrep'
brew 'zoxide'

################################################################################
# File Management - Remote Transfer
################################################################################
cask 'cyberduck'

################################################################################
# Git & Version Control
################################################################################
brew 'difftastic'
brew 'git'
brew 'git-absorb'
brew 'git-cliff'
brew 'git-crypt'
brew 'git-delta'
brew 'git-extras'
brew 'git-filter-repo'
brew 'tig'

################################################################################
# Git & Version Control - Hosting CLIs
################################################################################
brew 'gh'
brew 'glab'
brew 'withgraphite/tap/graphite'

################################################################################
# Image & Graphics - Processing
################################################################################
brew 'exiftool'
brew 'imagemagick'
brew 'pngquant'
brew 'potrace'

################################################################################
# Image & Graphics - Editing & Painting
################################################################################
cask 'gimp'
cask 'krita'
cask 'gufranco/tap/lazpaint', postinstall: unquarantine.call('/Applications/LazPaint.app') if Hardware::CPU.intel?

################################################################################
# Image & Graphics - Pixel Art & Sprites
################################################################################
brew 'gufranco/tap/aseprite',
     postinstall: 'rm -rf /Applications/Aseprite.app && ' \
                  'ditto "${HOMEBREW_PREFIX:?}/opt/aseprite/Aseprite.app" /Applications/Aseprite.app'
cask 'gufranco/tap/libresprite', postinstall: unquarantine.call('/Applications/libresprite.app')
cask 'gufranco/tap/pikopixel', postinstall: unquarantine.call('/Applications/PikoPixel.app') if Hardware::CPU.intel?
cask 'gufranco/tap/pixelorama', postinstall: unquarantine.call('/Applications/Pixelorama.app')

################################################################################
# Menu Bar Apps
################################################################################
cask 'thaw'

################################################################################
# Network Tools - Diagnostics
################################################################################
brew 'bandwhich'
brew 'doggo'
brew 'gping'
brew 'mtr'
brew 'nmap'
brew 'telnet'
brew 'whois'
cask 'wireshark-app'

################################################################################
# Network Tools - HTTP & Downloads
################################################################################
brew 'curl'
brew 'grpcurl'
brew 'internetarchive'
brew 'wget'
brew 'yt-dlp'
cask 'jdownloader'
cask 'transmission'

################################################################################
# Network Tools - Remote Access & Tunnels
################################################################################
brew 'cloudflared'
brew 'sshpass'
cask 'ngrok'

################################################################################
# Note-Taking & Writing
################################################################################
# cask 'granola'
# cask 'obsidian'

################################################################################
# PDF Tools
################################################################################
brew 'pandoc'
brew 'poppler'
brew 'tectonic'
cask 'calibre'
cask 'skim'

################################################################################
# Productivity
################################################################################
cask 'libreoffice'
cask 'libreoffice-language-pack'
# cask 'linear'

################################################################################
# Screenshot & Recording
################################################################################
brew 'asciinema'
brew 'vhs'
cask 'bettercapture' if Hardware::CPU.arm?
cask 'keyty'
cask 'obs'
cask 'shottr'

################################################################################
# Security & Privacy - Secrets & Encryption
################################################################################
brew 'doppler'
brew 'gufranco/tap/fusho'
brew 'gnupg'
brew 'pinentry-mac'
brew 'sops'

################################################################################
# Security & Privacy - Scanning & Signing
################################################################################
brew 'cosign'
brew 'gitleaks'
brew 'semgrep'
brew 'trivy'
brew 'zizmor'

################################################################################
# Security & Privacy - Monitoring
################################################################################
cask 'knockknock'
cask 'oversight'

################################################################################
# Security & Privacy - Web Security Scanners
################################################################################
brew 'dalfox'
brew 'ffuf'
brew 'nikto'
brew 'nuclei'
brew 'sqlmap'

################################################################################
# Security & Privacy - Password Cracking
################################################################################
brew 'hashcat'
brew 'john'

################################################################################
# Security & Privacy - Reverse Engineering
################################################################################
brew 'ghidra'
brew 'radare2'

################################################################################
# Security & Privacy - VPN
################################################################################
cask 'nordvpn'
cask 'tunnelblick'

################################################################################
# System Utilities - GNU Core Utilities
################################################################################
brew 'bc'
brew 'coreutils'
brew 'diffutils', link: false
brew 'ed'
brew 'findutils'
brew 'gawk'
brew 'gnu-sed'
brew 'gnu-tar'
brew 'gnu-time'
brew 'gnu-units'
brew 'gnu-which'
brew 'gpatch'
brew 'grep'
brew 'uutils-coreutils', link: false
brew 'uutils-diffutils', link: false
brew 'uutils-findutils', link: false

################################################################################
# System Utilities - Command-Line Utilities
################################################################################
brew 'file-formula'
brew 'man-db'
brew 'moreutils', link: false
brew 'gufranco/tap/nazuke'
brew 'parallel', link: false
brew 'patchutils'
brew 'gufranco/tap/shiwake'
brew 'util-linux'

################################################################################
# System Utilities - Archives & Compression
################################################################################
brew 'cpio'
brew 'gzip'
brew 'p7zip'
brew 'gufranco/tap/torrentzip'
brew 'unar'
brew 'unzip'
brew 'zip'
cask 'keka'

################################################################################
# System Utilities - Disks, Filesystems & Disc Images
################################################################################
brew 'gufranco/tap/enban'
brew 'gufranco/tap/kakikomi'
brew 'gufranco/tap/katazuke'
brew 'gufranco/tap/kiyome'
brew 'gufranco/tap/nisemono'
brew 'xorriso'

################################################################################
# System Utilities - Disk Cleanup
################################################################################
cask 'grandperspective'
cask 'pearcleaner'

################################################################################
# System Utilities - Displays & Peripherals
################################################################################
# cask 'displaylink'
cask 'gufranco/tap/huion-tablet', postinstall: unquarantine.call('/Applications/HuionTablet.app')
cask 'monitorcontrol'
cask 'openlogi'

################################################################################
# System Utilities - macOS Integration
################################################################################
brew 'mas'
brew 'media-control'

################################################################################
# Terminal & Shell - Shells
################################################################################
brew 'bash'
brew 'fish'
brew 'zsh'

################################################################################
# Terminal & Shell - Terminal Emulators
################################################################################
cask 'ghostty'

################################################################################
# Terminal & Shell - Multiplexers
################################################################################
brew 'pam-reattach'
brew 'screen'
brew 'tmux'
brew 'tmuxp'

################################################################################
# Terminal & Shell - Helpers
################################################################################
brew 'atuin'
brew 'direnv'
brew 'gum'

################################################################################
# Terminal & Shell - Pagers & Viewers
################################################################################
brew 'glow'
brew 'jless'
brew 'less'
brew 'most'

################################################################################
# Text Editors - Terminal
################################################################################
brew 'nano'
brew 'neovim'
brew 'vim'

################################################################################
# Text Editors - Code Editors & IDEs
################################################################################
cask 'android-studio'
cask 'sublime-text'
cask 'visual-studio-code'

################################################################################
# Video & Media - Processing & Subtitles
################################################################################
brew 'ffmpeg'
brew 'gufranco/tap/jimaku'
brew 'gufranco/tap/yakitsuke'
cask 'handbrake-app'
# cask 'losslesscut'

################################################################################
# Video & Media - Players
################################################################################
cask 'iina'
cask 'vlc'

################################################################################
# Window Management
################################################################################
cask 'rectangle'

################################################################################
# Electronics & Microcontrollers
################################################################################
brew 'arduino-cli'
brew 'sigrok-cli'
brew 'tio'
# cask 'arduino-ide'
cask 'kicad'

################################################################################
# FPGA & Hardware Description
################################################################################
brew 'icarus-verilog'
brew 'sby'
brew 'surfer'
brew 'verilator'
brew 'yices2'
brew 'yosys'

################################################################################
# Game Engines
################################################################################
cask 'defold'
# cask 'gb-studio'
# cask 'gdevelop'
cask 'godot'

################################################################################
# Level Editors
################################################################################
# cask 'gufranco/tap/ldtk', postinstall: unquarantine.call('/Applications/LDtk.app')
cask 'tiled'

################################################################################
# Retro Development Toolchains
################################################################################
brew 'cc65'
brew 'gufranco/tap/marsdev'
brew 'dciabrin/ngdevkit/ngdevkit', args: Hardware::CPU.arm? ? ['force-bottle'] : []
brew 'dciabrin/ngdevkit/ngdevkit-toolchain', args: Hardware::CPU.arm? ? ['force-bottle'] : []
brew 'rgbds'
brew 'sdcc'

################################################################################
# Retro ROM, Patch & Media Tools
################################################################################
brew 'gufranco/tap/anypatch'
brew 'gufranco/tap/fdstoolkit'
brew 'gufranco/tap/henkan'
brew 'gufranco/tap/kirisute'
brew 'gufranco/tap/maeyomi'
brew 'gufranco/tap/maxcso'
brew 'gufranco/tap/redumper'
brew 'ucon64'

################################################################################
# Emulators - Multi-System & Frontends
################################################################################
brew 'mame'
brew 'mednafen'
cask 'ares-emulator'
cask 'gufranco/tap/flycast', postinstall: unquarantine.call('/Applications/Flycast.app')
cask 'drhelius/geardome/gearcoleco'
cask 'drhelius/geardome/geargrafx' if Hardware::CPU.arm?
cask 'drhelius/geardome/gearlynx' if Hardware::CPU.arm?
cask 'drhelius/geardome/gearsystem'
cask 'drhelius/geardome/geartowns' if Hardware::CPU.arm?
cask 'gufranco/tap/mesen', postinstall: unquarantine.call('/Applications/Mesen.app')
cask 'retroarch-metal'

################################################################################
# Emulators - Nintendo
################################################################################
brew 'gufranco/tap/zsnes'
cask 'gufranco/tap/azahar', postinstall: unquarantine.call('/Applications/Azahar.app')
cask 'dolphin'
cask 'drhelius/geardome/gearboy'
cask 'gufranco/tap/melonds', postinstall: unquarantine.call('/Applications/melonDS.app')
cask 'mgba-app'
cask 'snes9x'

################################################################################
# Emulators - Sony
################################################################################
cask 'pcsx2' if Hardware::CPU.intel?
cask 'ppsspp-emulator'
cask 'gufranco/tap/rpcs3', postinstall: unquarantine.call('/Applications/RPCS3.app')
if Hardware::CPU.intel?
  cask 'gufranco/tap/shadps4', postinstall: unquarantine.call("#{HOMEBREW_PREFIX}/Caskroom/shadps4")
end
cask 'gufranco/tap/vita3k', postinstall: unquarantine.call('/Applications/Vita3K.app')

################################################################################
# Virtualization
################################################################################
# cask 'crossover'
# cask 'parallels' if Hardware::CPU.arm?
# cask 'utm'

################################################################################
# Fonts
################################################################################
cask 'font-fira-code-nerd-font'
cask 'font-fira-mono-nerd-font'
cask 'font-hack-nerd-font'
cask 'font-jetbrains-mono-nerd-font'
cask 'font-ubuntu-mono-nerd-font'
cask 'font-ubuntu-nerd-font'
cask 'font-ubuntu-sans-nerd-font'

################################################################################
# App Store (skip in CI - no authenticated App Store session)
################################################################################
unless ENV['CI']
  mas 'Xcode', id: 497_799_835
  mas 'Amphetamine', id: 937_984_704
  mas 'Conji', id: 1_515_014_813

  if Hardware::CPU.arm? && storage >= 2048
    mas 'GarageBand', id: 682_658_836

    mas 'Cyberpunk 2077', id: 6_633_429_424
    mas 'Death Stranding', id: 6_449_748_961
    mas 'Resident Evil 2', id: 1_640_632_432
    mas 'Resident Evil 3', id: 1_640_630_077
    mas 'Resident Evil 4', id: 6_462_360_082
    mas 'Resident Evil 7', id: 1_640_629_241
    mas 'Resident Evil 8', id: 1_640_627_334
    mas 'Stray', id: 6_451_498_949
  end
end

################################################################################
# Unsupported systems
#
# Macbook Pro 13 Mid 2012:  MacBookPro9,2
# Macbook Retina 12 2017:   MacBook10,1
################################################################################
if ['MacBookPro9,2', 'MacBook10,1'].include?(model)
  # cask 'opencore-patcher'
  cask 'aldente'
  cask 'gufranco/tap/opencore-patcher@beta'
end
