# OneCommand

> Install all your open source applications in one command

OneCommand is a unified package manager and installer for open source applications, designed to help companies and developers quickly set up their development environments with a single command. Think of it as a brew-like tool that simplifies the discovery, installation, and management of open source software.

## 🎯 Vision

OneCommand aims to make it effortless for companies starting with open source to install and manage all their essential tools. Instead of hunting down installation instructions across dozens of repositories, you can search, discover, and install everything from one place.

## ✨ Features

- **One-Command Installation**: Install multiple open source applications with a single command
- **Searchable Repository**: Discover open source tools through terminal search
- **Standardized Format**: All projects follow a consistent specification format
- **Direct GitHub Integration**: Links directly to official GitHub repositories
- **Cross-Platform Support**: Works across different operating systems (planned)
- **Version Management**: Install specific versions of applications (planned)

## 🚀 Quick Start

```bash
# Install OneCommand (coming soon)
curl -fsSL https://onecommand.sh/install.sh | bash

# Search for applications
onecommand search postgres

# Install an application
onecommand install postgres

# Install multiple applications
onecommand install postgres redis nginx

# List installed applications
onecommand list
```

## 📋 How It Works

OneCommand maintains a centralized repository of standardized configuration files for open source projects. Each project has:

1. A standard specification file defining installation procedures
2. Direct links to the official GitHub repository
3. Version information and dependencies
4. Installation scripts and post-install configuration

When you run an install command, OneCommand:
- Fetches the latest specification from our repository
- Downloads the source or binaries from the official GitHub project
- Executes installation steps based on your platform
- Handles dependencies and configuration automatically

## 🏗️ Project Structure

```
onecommand/
├── cli/                  # Command-line interface
├── specs/               # Application specification files
│   ├── postgres.yaml
│   ├── redis.yaml
│   └── ...
├── scripts/             # Installation and utility scripts
├── docs/                # Documentation
└── tests/               # Test suite
```

## 📝 Specification Format

Each open source project in OneCommand follows a standard YAML format:

```yaml
name: postgres
version: 15.0
description: "Open source relational database"
github: https://github.com/postgres/postgres
homepage: https://www.postgresql.org/
license: PostgreSQL License

dependencies:
  - readline
  - zlib

install:
  linux:
    script: "./scripts/install-postgres-linux.sh"
  macos:
    script: "./scripts/install-postgres-macos.sh"
  windows:
    script: "./scripts/install-postgres-windows.ps1"

postinstall:
  - "Initialize database cluster"
  - "Setup systemd service"
```

## 🤝 Contributing

We welcome contributions! OneCommand is community-driven and we need your help to:

- Add more open source applications to the repository
- Improve installation scripts for different platforms
- Report bugs and suggest features
- Improve documentation

### Adding a New Application

1. Fork this repository
2. Create a specification file in `specs/` directory
3. Add installation scripts for supported platforms
4. Test the installation on your system
5. Submit a pull request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## 🗺️ Roadmap

### Phase 1 (Current)
- [ ] Core CLI implementation
- [ ] Basic specification format
- [ ] Support for 10 popular open source projects
- [ ] Linux support

### Phase 2
- [ ] macOS and Windows support
- [ ] Version management
- [ ] Dependency resolution
- [ ] 50+ open source projects

### Phase 3
- [ ] Update management
- [ ] Rollback capabilities
- [ ] Custom repositories
- [ ] Plugin system

## 📚 Documentation

- [Installation Guide](docs/installation.md)
- [User Guide](docs/user-guide.md)
- [Specification Format](docs/spec-format.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [FAQ](docs/faq.md)

## 🛠️ Supported Applications

| Application | Status | Platforms |
|-------------|--------|-----------|
| PostgreSQL  | 🚧 In Progress | Linux |
| Redis       | 🚧 In Progress | Linux |
| Nginx       | 📋 Planned | - |
| Docker      | 📋 Planned | - |
| Kubernetes  | 📋 Planned | - |

*See the full list in [APPLICATIONS.md](APPLICATIONS.md)*

## 💬 Community

- **GitHub Issues**: Bug reports and feature requests
- **Discussions**: Questions and general discussions
- **Discord**: Join our community (link coming soon)

## 📄 License

OneCommand is released under the [MIT License](LICENSE).

## 🙏 Acknowledgments

OneCommand is inspired by:
- [Homebrew](https://brew.sh/) - The missing package manager for macOS
- [apt](https://wiki.debian.org/Apt) - Advanced Package Tool
- [winget](https://github.com/microsoft/winget-cli) - Windows Package Manager

Special thanks to all open source projects that make this possible.

## 🌟 Star History

If you find OneCommand useful, please consider giving us a star on GitHub! It helps others discover the project.

---

**Made with ❤️ for the open source community**
