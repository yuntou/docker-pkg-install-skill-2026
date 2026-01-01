# Docker Package Install Skill for Claude Code

A Claude Code skill that helps you install software packages in Docker containers when encountering permission issues or missing packages.

## 🎯 What This Skill Does

This skill provides solutions for common Docker container package installation problems:

- ❌ **Permission denied** when trying to `apt install` or `yum install`
- ❌ **sudo: command not found** inside containers
- ❌ **Missing packages** like Python, Node.js, Git, etc.
- ✅ Uses `docker exec -u root` to install packages from the host machine

## 📦 When to Use

Use this skill when you see these situations:

1. User gets `Permission denied` when trying to install packages in a container
2. User gets `sudo: command not found` inside a container
3. User needs to install packages (Python, Node.js, Java, etc.) in a Docker container
4. User is logged in as a non-root user inside a container and needs root privileges

## 🚀 Installation

### Option 1: Automatic Installation (Recommended)

This skill should be automatically loaded by Claude Code when you encounter Docker container package installation issues.

### Option 2: Manual Installation

1. Create the skills directory if it doesn't exist:
   ```bash
   mkdir -p ~/.claude/skills/install-pkg-in-docker-container
   ```

2. Copy `SKILL.md` to the directory:
   ```bash
   cp SKILL.md ~/.claude/skills/install-pkg-in-docker-container/
   ```

3. Restart Claude Code or reload skills

## 💡 Key Features

### 1. Install Python in Docker Container

```bash
# Debian/Ubuntu containers
docker exec -u root <container_name> bash -c "
  apt-get update &&
  apt-get install -y python3 python3-pip python3-venv
"

# Create python symlink
docker exec -u root <container_name> ln -sf /usr/bin/python3 /usr/bin/python

# Verify
docker exec <container_name> python --version
```

### 2. Install Node.js and npm

```bash
docker exec -u root <container_name> bash -c "
  apt-get update &&
  apt-get install -y nodejs npm
"
```

### 3. Use Chinese Mirrors for Faster Downloads (in China)

```bash
# For Debian/Ubuntu - use Aliyun mirror
docker exec -u root <container_name> bash -c "
  sed -i 's/deb.debian.org/mirrors.aliyun.com/g' /etc/apt/sources.list.d/debian.sources &&
  apt-get update &&
  apt-get install -y python3
"
```

### 4. Alternative: Enter Container as Root

```bash
# Start an interactive shell as root
docker exec -it -u root <container_name> bash

# Now you can install packages directly inside the container
apt-get update
apt-get install -y python3
exit
```

## 📖 Common Scenarios

### Scenario 1: Installing Python in Jenkins Container

```bash
# User gets: bash: python: command not found
# Solution:
docker exec -u root jenkins bash -c "
  sed -i 's/deb.debian.org/mirrors.aliyun.com/g' /etc/apt/sources.list.d/debian.sources &&
  apt-get update -qq &&
  apt-get install -y python3 python3-pip python3-venv &&
  ln -sf /usr/bin/python3 /usr/bin/python
"

# Verify
docker exec jenkins python --version
```

### Scenario 2: Installing Development Tools

```bash
docker exec -u root <container> bash -c "
  apt-get update &&
  apt-get install -y build-essential git curl wget vim
"
```

### Scenario 3: Installing Python Packages with pip

```bash
# Install pip package from host
docker exec -u root <container> pip3 install requests numpy pandas

# Or install requirements.txt
docker exec -u root <container> pip3 install -r /path/to/requirements.txt
```

## 🛠️ Supported Package Managers

| Distribution | Package Manager | Example Command |
|--------------|-----------------|-----------------|
| Debian/Ubuntu | apt | `apt-get install python3` |
| Alpine | apk | `apk add python3` |
| CentOS/RHEL | yum | `yum install python3` |
| Fedora | dnf | `dnf install python3` |

## ⚠️ Important Notes

1. **Always use `-u root` flag** when installing packages via `docker exec`
2. **Never use `sudo` inside containers** - use `docker exec -u root` from the host instead
3. **Update package list first** - Always run `apt-get update` before installing
4. **Use specific versions** when reproducibility is important
5. **Clean up** apt cache to keep image size small: `rm -rf /var/lib/apt/lists/*`

## 🔧 Quick Reference Commands

```bash
# Basic syntax
docker exec -u root <container> <command>

# Install single package
docker exec -u root <container> apt-get install -y <package>

# Install multiple packages
docker exec -u root <container> bash -c "apt-get update && apt-get install -y pkg1 pkg2 pkg3"

# Enter container as root
docker exec -it -u root <container> bash

# Check container OS
docker exec <container> cat /etc/os-release

# List installed packages (Debian/Ubuntu)
docker exec <container> dpkg -l | grep <package>
```

## 📚 Additional Resources

- [Claude Code Documentation](https://code.anthropic.com)
- [Docker Documentation](https://docs.docker.com/)
- [SkillsMP Marketplace](https://skillsmp.com)

## 📄 License

MIT License - feel free to use and modify as needed.

## 👤 Author

Created with Claude Code assistance

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

---

**Note**: This skill is designed to work with Claude Code and may not function properly if used standalone.
