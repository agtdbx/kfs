**English** · [Français](README.fr.md)

<h1 align="center"><strong>🐧 KFS — Kernel From Scratch</strong></h1>

<p align="center">
  <strong>Development of a minimalist x86 operating system kernel</strong><br>
  42 School systems project | C • Assembly • OS Architecture
</p>

---

## 📖 Overview

**KFS (Kernel From Scratch)** is a project exploring the lowest layers of computing. The goal is to design and boot a fully functional bare-metal operating system kernel, without relying on the C standard library (libc) or any underlying system.

The project tackles several major systems engineering challenges:

1. **Boot sequence and x86 architecture** — Transition from bootstrapping to the kernel.
2. **Basic hardware management** — GDT configuration.
3. **I/O interfacing** — VGA display drivers and hardware keyboard handling.
4. **Basic multitasking** — A terminal (TTY) switching system.

---

## 🖼️ Previews

![Boot sequence](readme-data/boot.png)
*Kernel boot sequence with GRUB*

![Command interpreter](readme-data/shell1.png)
*Using the basic command interpreter*

![Terminal switching](readme-data/shell2.png)
*Switching to another virtual terminal with different colors*

![Free typing](readme-data/text.png)
*Free typing mode (no interpreter constraints)*

---

## ✨ Features

### Core system
- ✅ **Bootloader** — Boot sequence configured to load the kernel.
- ✅ **VGA text mode driver** — Screen output with direct handling of video memory, colors and cursor.
- ✅ **Hardware interrupt handling** — GDT (Global Descriptor Table) configuration.
- ✅ **Keyboard driver (PS/2)** — Hardware interception (PIC) and translation of scancodes into readable characters.

### Advanced features
- 🔄 **Terminal switching (TTY)** — Several independent virtual terminals with on-the-fly switching. Each terminal keeps its own buffer and cursor position.
- 💻 **Command interpreter** — A built-in shell to interact with the system and run hardware instructions.
- 📝 **Raw text mode** — An alternative editing mode to type freely anywhere on screen, without the shell's limitations (like a basic text editor).
- ⚡ **Rewritten libc** — From-scratch implementation of essential functions (`strlen`, `strcmp`, memory management) optimized for the kernel.

---

## 🎮 Usage

### Build & Run

Requirements: **nix, Make**

```bash
# Clone the repository
git clone https://github.com/agtdbx/kfs.git
cd kfs

# Enter the development environment
nix develop --extra-experimental-features nix-command --extra-experimental-features flakes

# Build the kernel
make

# Boot the operating system in the QEMU emulator
make run
```

### Example shell commands
- `clear`: Clears the current terminal screen
- `echo`: Prints its arguments. The -n option omits the newline.
- `gdt`: Displays the GDT.

### Controls
Keys            | Action                                          |
----------------|-------------------------------------------------|
L-CTRL + TAB    | Switch virtual terminal                         |
L-SHIFT + TAB   | Toggle between the shell and raw text mode      |
L-CTRL + HOME   | Move the cursor to the start of the terminal    |
L-CTRL + END    | Move the cursor to the end of the terminal      |
L-CTRL + DELETE | Clear the whole current terminal                |

---

## 🧠 Technical details

### From Assembly to C
The kernel entry point is written in Assembly. This low-level code sets up the stack and hands control over to the C code (the kernel's `kmain` entry point). All the application logic is then handled in pure C, in a *freestanding* environment.

### Memory management and display
Output is written directly to video memory (VGA text buffer mapped at physical address `0xB8000`). Terminal switching requires allocating memory to save the screen state of each inactive TTY, and instantly copying that data to VRAM on a context switch.

---

## 📂 Project structure

```text
src/
├── boot/
│   ├── bootloader.asm  # Kernel boot code and GDT
│   └── linker.ld       # Memory layout definition
└── kernel/
    ├── commands/   # Command interpreter
    ├── inputs/     # Keyboard and cursor handling
    ├── libs/       # Standard functions (libc) and I/O
    ├── printk/     # Bare-metal printf implementation
    ├── terminal/   # Virtual terminal buffers
    ├── colors.h    # VGA color definitions
    ├── define.h    # Standard types
    └── kernel.c    # Main entry point (kmain)
```

---

## 🎯 Learning objectives (42)

This demanding project aims to master:

- ✅ In-depth understanding of the hardware architecture (x86).
- ✅ Assembly and C without any system abstraction.
- ✅ Direct manipulation of physical memory and I/O ports.

---

## 📚 Useful resources

- [OSDev.org](https://wiki.osdev.org/Main_Page) - The ultimate reference for OS development
- [Multiboot documentation](https://www.gnu.org/software/grub/manual/multiboot/multiboot.html)

---

## 👥 Author
**Auguste Deroubaix** (agtdbx) 🔗 [GitHub](https://github.com/agtdbx) • 🎓 42 Student
