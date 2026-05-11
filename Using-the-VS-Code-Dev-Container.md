## Quick start: VS Code Dev Container

HothouseExamples includes a VS Code Dev Container configuration that provides a consistent build environment with the required Arm embedded GCC toolchain ([10-2020-q4-major](https://developer.arm.com/downloads/-/gnu-rm)), `git`, `python`, and `make`.

If you don't want to mess with installing the embedded toolchain manually on your host system, this is a handy way to get started quickly.

### Requirements

Install the following on your workstation:

- [VS Code](https://code.visualstudio.com/)
- [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
- Docker:
  - Docker Desktop on Windows or macOS
  - Docker Engine or Docker Desktop on Linux

### Open the project in the container

Clone the `HothouseExamples` repo as usual:

```text
git clone https://github.com/clevelandmusicco/HothouseExamples
cd HothouseExamples
```

Open the folder in VS Code:

```text
code .
```

When prompted, choose: "Reopen in Container." If VS Code does not prompt you automatically, open the Command Palette and run: "Dev Containers: Reopen in Container".

The first build may take a while because the container downloads and installs the Arm embedded toolchain. After the container is created, it will initialize submodules and build `libDaisy` and `DaisySP` automatically (each time you spin it up).

### Build examples

Once the container is running, use the VS Code terminal inside the container and build examples normally with `make` or use the `build_examples.py` helper.

For example, from the root directory:

```text
python build_examples.py
```

Or build a specific example:

```text
cd src/AmnesiaDelay
make clean; make
```

### Flashing hardware

The Dev Container is intended for building examples only. Flashing the Hothouse / Daisy Seed should be done from your host workstation using whatever flashing tools are appropriate for your operating system and setup.