more help : [https://chat.deepseek.com/share/ttk9050vrz333zf5e3](https://chat.deepseek.com/share/ttk9050vrz333zf5e3)

![Bashfuscator logo](img/bashfuscator_logo.png)

# Bashfuscator

[📖 Documentation](https://bashfuscator.readthedocs.io/en/latest/index.html)

## What is Bashfuscator?

Bashfuscator is a modular and extendable Bash obfuscation framework written in Python 3. It provides numerous ways of making Bash one-liners or scripts much more difficult to understand. It does this by generating convoluted, randomized Bash code that, at runtime, evaluates to the original input and executes it.

The purpose of this project is to give **Red Teams** the ability to bypass static detections on Linux systems, along with the knowledge and tools to write better Bash obfuscation techniques. It was also built with **Blue Teams** in mind — the framework can generate thousands of unique obfuscated scripts or commands to help build and test detections for Bash obfuscation.

### Media / Slides

- [BSides Charm talk](https://www.youtube.com/watch?v=zef422NDmpo)

### Payload Support

Bashfuscator is built around GNU-style utilities, so while it may run on other UNIX systems, generated payloads are only guaranteed to work on **GNU/Linux systems with Bash 4.0 or newer**. BSD-style payload support may be added in the future.

---

## Installation & Requirements

Bashfuscator requires **Python 3.6+**.

> ⚠️ **Note on Python versions:** The legacy `setup.py install` path relies on `pkg_resources`, which breaks on Python **3.12+** unless `setuptools` is upgraded first. See [Method 2](#method-2--modern-pip-install-recommended-for-python-312) or [Troubleshooting](#troubleshooting) below.

### System Dependencies

**Debian-based** (Kali, Ubuntu, Debian, …):

```bash
sudo apt-get update && sudo apt-get install -y python3 python3-pip python3-argcomplete xclip
```

**RHEL-based** (Fedora, CentOS, Rocky, …):

```bash
sudo dnf update && sudo dnf install -y python3 python3-pip python3-argcomplete xclip
```

Only Debian- and RHEL-based distros are officially supported.

### Installation Methods

Pick **one** method below depending on your environment.

#### Method 1 — Classic install (Python ≤ 3.11)

```bash
git clone https://github.com/Bashfuscator/Bashfuscator
cd Bashfuscator

pip3 install setuptools==65
python3 setup.py install --user
```

Make sure `~/.local/bin` is on your `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
bashfuscator --help
```

#### Method 2 — Modern pip install (recommended for Python 3.12+)

```bash
git clone https://github.com/Bashfuscator/Bashfuscator
cd Bashfuscator

python3 -m pip install --upgrade pip setuptools wheel
python3 -m pip install .
```

```bash
bashfuscator --help
# or, if the console script isn't on PATH:
python3 -m bashfuscator --help
```

#### Method 3 — Installing inside a `pyenv` / `venv`

Do **not** use `--user` inside an active virtual environment:

```bash
pyenv activate your-env      # or: source venv/bin/activate

python3 -m pip install --upgrade pip setuptools wheel
cd Bashfuscator
python3 -m pip install .
```

```bash
which bashfuscator
bashfuscator --help
```

#### Method 4 — No-install fallback

Run directly without installing, by prepending the project root to `PYTHONPATH`:

```bash
cd Bashfuscator
PYTHONPATH="$PWD" python3 bashfuscator/bin/bashfuscator --help
```

> ⚠️ Don't run `bashfuscator/bin/bashfuscator` directly from inside `bin/` — Python sets `sys.path[0]` to `bin/`, which doesn't contain the `bashfuscator` package, causing `ModuleNotFoundError`.

### Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `AttributeError: module 'pkgutil' has no attribute 'ImpImporter'` | `setuptools < 66.1` on Python 3.12+ | `python3 -m pip install --upgrade pip setuptools wheel`, then `python3 -m pip install .` (Method 2) |
| `ERROR: Can not perform a '--user' install...` | Running `pip install --user` inside a venv | Drop `--user` → `python3 -m pip install .` (Method 3) |
| `ModuleNotFoundError: No module named 'bashfuscator'` | Running the script without installing, or from inside `bin/` | Install via Method 1–3, or use `PYTHONPATH="$PWD"` (Method 4) |
| `bashfuscator: command not found` | Console script directory not on `PATH` | `export PATH="$HOME/.local/bin:$PATH"` or the venv's `bin/` dir |
| Build fails on Python 3.14 | Upstream build predates Python 3.14 | Use a Python 3.11 env: `pyenv virtualenv 3.11.9 bashfuscator && pyenv activate bashfuscator` |

**Quick diagnostic:**

```bash
python3 -c "import bashfuscator; print(bashfuscator.__file__)"
which bashfuscator
```

---

## Example Usage

Pass the command to obfuscate with `-c`, or a script file with `-f`:

```bash
$ bashfuscator -c "cat /etc/passwd"
[+] Mutators used: Token/ForCode -> Command/Reverse
[+] Payload size: 1232 characters
```

Copy the payload straight to your clipboard with `--clip`, or write it to a file with `-o`.

For fine-grained control, use `--choose-mutators` to specify exactly which obfuscation modules to chain, and `-s` to set the obfuscation intensity level:

```bash
bashfuscator -c "cat /etc/passwd" --choose-mutators token/special_char_only compress/bzip2 string/file_glob -s 1
```

To generate a lighter, single-layer payload with mangling disabled and a specific stub type:

```bash
./bashfuscator -c 'cat /etc/passwd' -s 1 -t 1 --no-mangling --layers 1
```

For full usage details and more examples, see the [documentation](https://bashfuscator.readthedocs.io/en/latest/Usage.html).

---

## Extending the Framework

Bashfuscator was built to be modular and extendable. The framework's backend handles the heavy lifting, so adding a new obfuscation method mostly means writing the Mutator itself (dedicated docs on adding modules coming soon).

---

## Authors & Contributors

- **Andrew LeFevre** ([capnspacehook](https://github.com/capnspacehook)) — project lead and creator
- **Charity Barker** ([cpbarker](https://github.com/cpbarker)) — team member
- **Nathaniel Hatfield** ([343iChurch](https://github.com/343iChurch)) — wrote the RotN Mutator
- **Elijah Barker** ([elijah-barker](https://github.com/elijah-barker)) — wrote the Hex Hash, Folder, and File Glob Mutators
- **Sam Kreischer** — the logo

## Credits

- [danielbohannon](https://github.com/danielbohannon), whose [Invoke-Obfuscation](https://github.com/danielbohannon/Invoke-Obfuscation) and [Invoke-DOSfuscation](https://github.com/danielbohannon/Invoke-DOSfuscation) inspired this project and informed its approach to writing robust obfuscation methods.
- [DissectMalware](https://github.com/DissectMalware), whose research on Bash obfuscation shaped several Mutators.
- [ConsciousHacker](https://github.com/ConsciousHacker), for insight and advice throughout development.
- Bash logo originally from [odb/official-bash-logo](https://github.com/odb/official-bash-logo).

---

## Disclaimer

Bashfuscator was created for **educational purposes only**. Use it only on computers or networks you have explicit permission to test. The Bashfuscator team is not responsible for any illegal or malicious use of this project.
