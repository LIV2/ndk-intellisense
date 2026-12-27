# Amiga NDK 3.2 documentation in VS Code

`gen_intellisense.py` combines the NDK's SFD files (prototypes, registers,
library offsets) with its Autodocs (documentation) to generate C headers that
VS Code IntelliSense can read. Hover over `AllocMem()` or `OpenWindow()` and you
see its autodoc.

The generated headers are **for the editor only**. Don't compile with them: they
leave out the inline macros that make the actual library calls, because those
macros would hide the documentation.

## Requirements

- Python 3.9 or later, with no extra packages
- Amiga NDK 3.2
- VS Code with the Microsoft C/C++ extension (`ms-vscode.cpptools`)

## Quick start

1. Generate the headers from the NDK directory:

   ```sh
   python3 gen_intellisense.py
   ```

2. Copy both files from `IntelliSense/vscode-example/` into your project's
   `.vscode/` folder. If you already have these files, merge the settings.

3. Keep your code as it is. `#include <proto/exec.h>` now finds the documented
   version in the editor, while your build still uses the real NDK.

## VS Code configuration

The example configuration contains absolute paths to your NDK. If
`m68k-amigaos-gcc` or `m68k-amiga-elf-gcc` is on your `PATH`, it is set as
`compilerPath`. The important parts are:

`c_cpp_properties.json`: the generated headers must come **before** the NDK's own.

```json
"includePath": [
    "/path/to/NDK3.2/IntelliSense/include",
    "/path/to/NDK3.2/Include_H",
    "${workspaceFolder}/**"
]
```

`settings.json`: needed for headings, tables and code to display properly.

```json
"C_Cpp.markdownInComments": "enabled"
```

If your include paths come from `compile_commands.json` or a Makefile/CMake
extension, `includePath` may be ignored. Add the directory there instead, but
only for the editor, not for the build.

## Options

| Option | Meaning |
| --- | --- |
| `--ndk DIR` | NDK directory. Default: the directory containing the script |
| `-o DIR`, `--out DIR` | Output directory. Default: `IntelliSense` in the NDK directory |
| `--sfd DIR` | Extra directory of `*_lib.sfd` files |
| `--doc DIR` | Extra directory of `*.doc` Autodocs |
| `--clib DIR` | Extra directory of `*_protos.h` headers, for libraries without an SFD |
| `-v`, `--verbose` | List the functions that have no documentation |

`--sfd`, `--doc` and `--clib` can be repeated. For example, to add another SDK:

```sh
python3 gen_intellisense.py --sfd ~/OtherSDK/sfd --doc ~/OtherSDK/autodocs
```

Also add that SDK's own include directory to `includePath`; the example
configuration doesn't include it.

## Output

```
IntelliSense/
├── include/
│   ├── clib/*_protos.h    documented prototypes
│   └── proto/*.h          replacements without the inline macros
└── vscode-example/        example c_cpp_properties.json and settings.json
```

Running the script again replaces the headers it generated and the example
configuration. It leaves headers you added yourself alone, unless they have the
same name as a generated one.

## What is covered

- The NDK's main libraries, devices, resources and ReAction classes, plus the
  Roadshow TCP/IP and MuManual (MMU) libraries.
- Libraries without an SFD, such as `amiga.lib`, `debug.lib` and `mmu.library`.
  For these, the documentation is added to a copy of the existing header, so
  registers and offsets are not shown.
- With NDK 3.2, 1,519 of 1,658 functions have documentation. The rest have no
  matching autodoc entry; run with `-v` to list them.

Only functions are covered. Device commands, BOOPSI methods and attributes, tags
and structures are not.

## Known limitations

- **Long entries are shortened.** The C/C++ extension reads only the last 200
  lines of a comment. Longer entries (35 functions in NDK 3.2) are cut, keep
  their parameters, and end with a link to the full text in the Autodocs.
- **Argument types can differ from the autodoc text.** Small integers appear as
  `LONG` or `ULONG`, as in the NDK's own headers.
- **Including `<inline/...>` directly** bypasses the documented headers. Use
  `<proto/...>` or `<clib/...>`.

## Troubleshooting

**The hover shows a macro, or no documentation.** The original header is being
used. Right-click the `#include` and choose *Go to Definition*: it should open a
file under `IntelliSense/include`. If not, check the `includePath` order. If it
does, run *C/C++: Reset IntelliSense Database* from the Command Palette.

**The hover shows raw `**` or squashed tables.** Set
`C_Cpp.markdownInComments` to `enabled`.

**It stopped working after moving the NDK.** The paths are absolute. Run the
script again and copy the example configuration again.
