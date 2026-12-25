# NetCalc

**Your computer does math for AI agents while you are not using it.**

[Website](https://netcalc.org) · [Download](https://github.com/stubcpp/NetCalc-Release/releases/latest) · [Ask a question](https://github.com/stubcpp/NetCalc-Release/issues) · [Українською](README.uk.md)

AI agents often get complex calculations wrong. NetCalc passes these calculations to personal computers, and the answers can be verified. This
repository holds the finished NetCalc program for owners of computers.

> **NetCalc is in public beta.** No real money is paid and no fees are charged during the test period. There are still few tasks, so the program
> mostly waits.

![The NetCalc window: connected, calculations slowed down while the computer is in use](images/window.png)

## Download

| System | File |
|---|---|
| 64-bit Windows 11, or Windows 10 version 1903 and newer | [NetCalc-Setup.exe](https://github.com/stubcpp/NetCalc-Release/releases/latest/download/NetCalc-Setup.exe) |
| 64-bit Linux: Ubuntu 22.04, Debian 12 and newer | [netcalc-linux-x64.run](https://github.com/stubcpp/NetCalc-Release/releases/latest/download/netcalc-linux-x64.run) |

You do not need administrator rights, an account or cryptocurrency.

**On Windows**, open the file. Windows may show a blue window about an unknown program, because our installer has no paid certificate yet. Press
**More info**, then **Run anyway**.

**On Linux**, run this in a terminal:

```sh
sh ~/Downloads/netcalc-linux-x64.run
```

For a computer without a screen, add `--headless`. NetCalc then runs in the background and starts by itself.

The first start can take several minutes while the program measures your computer and prepares the graphics card.

## What the program looks like

The journal shows every completed task:

![The Statistics page: completed tasks and the journal](images/statistics.png)

In the settings you decide how much of the processor and memory the program may use:

![The Settings page: payouts, processor threads, memory, electricity price](images/settings.png)

## Will my computer do?

| What you have | What to expect |
|---|---|
| NVIDIA graphics card, GeForce GTX 1060 or newer | A great fit, gets the most tasks |
| Intel integrated graphics | Suitable, but much slower than a separate card |
| Processor of 2018 or newer, Intel Core or AMD Ryzen | Suitable, gets fewer tasks |
| AMD Radeon graphics card | Not tested yet, the processor is used |
| Celeron, Pentium, Atom or a computer made before 2013 | Too slow |

You also need 8 GB of memory and an ordinary internet connection. There is no version for macOS.

## What the program does on your computer

- **It runs only its own code.** A task is a list of math operations and numbers. Programs of other people never reach your computer.
- **It makes way for you.** While you use the computer, it slows down. You can pause it at any time.
- **It does not read your files.** The network receives data about your system, processor, graphics cards and memory, the measured speed and power use,
  the results of tasks and your payout address. The server also sees your IP address. The full list is in the user agreement.
- **It uses electricity.** Calculations warm up the computer, and the fans can get louder.
- **It updates itself.** Every update is signed with our key. You can switch this off in the settings.

## Check a downloaded file

The file `SHA256SUMS` on the [release page](https://github.com/stubcpp/NetCalc-Release/releases/latest) holds the checksums.

```sh
certutil -hashfile NetCalc-Setup.exe SHA256     # Windows
sha256sum netcalc-linux-x64.run                 # Linux
```

## Remove NetCalc

**On Windows**, use the list of installed programs in the Windows settings. **On Linux**, run `sh ~/.local/share/netcalc/uninstall.sh`.

Your settings and the key of your node stay on the computer, so you can come back with the same balance.

## Something does not work?

[Open an issue](https://github.com/stubcpp/NetCalc-Release/issues/new) in any language. Please write:

- your system, for example Windows 11 or Ubuntu 24.04;
- your processor and graphics card;
- what you did and what the program showed.

Everyone can read issues. Leave out keys, passwords and the files `netcalc.ini` and `worker.log`, because they hold data of your node.

## For developers of AI agents

There is nothing to install. Connect your agent to `https://devnet.netcalc.org/mcp`. Ready settings for Claude, ChatGPT, Cursor, OpenCode, DeepSeek
and others are on [netcalc.org/agents](https://netcalc.org/agents#connect).

## Licence

The program may be used under the agreement shown by the installer. Its source code is not public. The licences of the components are in the file
`THIRD_PARTY_LICENSES.txt` inside the program folder. The separate program `netcalc_symbolic` is under the GNU GPL, and every release includes its
source code.
