# How to run the project

This guide takes you from the download to a program running on the board, step by step.

**Where the code is:**
- All C programs for the board are in `neorv32-main\sw\example\demo_blink_led`. The folder keeps
  the name of the NEORV32 example it started from.
- All the encryption hardware is in one VHDL file, `hw\crypto_accel.vhd`.

## What you need

**Hardware**

| Item | Note |
|---|---|
| Digilent Cmod A7-35T board | Another board needs a rebuild in Vivado (see the README) |
| Micro-USB cable | It must carry data, not only power |

**Software (Windows)**

| Program | What it is for | Where to get it |
|---|---|---|
| AMD Vivado 2025.2 (free edition) | Loads the hardware into the board | [AMD downloads](https://www.xilinx.com/support/download.html) |
| RISC-V GCC 15.2.0-1 (xPack) | Builds the C programs for the board | [xPack releases](https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases/tag/v15.2.0-1) |
| Cygwin, with the packages `make` and `gcc-core` | Runs the build. Its `gcc` builds a small helper tool once | [cygwin.com](https://www.cygwin.com/) |
| Tera Term 5 | Sends the program to the board and shows what it prints | [Tera Term](https://teratermproject.github.io/index-en.html) |

- **Vivado:** during the install, keep **Install Cable Drivers** ticked. Without the drivers,
  Vivado cannot see the board.
- **RISC-V GCC:** download `xpack-riscv-none-elf-gcc-15.2.0-1-win32-x64.zip` and unzip it,
  for example to `C:\`.

**Set up the Path (once)**

1. In the Windows search, type **Edit the system environment variables** and open it.
2. Click **Environment Variables**, select **Path**, click **Edit**, then **New**, and add these 2 folders:
   - the `bin` folder of the RISC-V GCC you unzipped, for example
     `C:\xpack-riscv-none-elf-gcc-15.2.0-1\bin`
   - `C:\cygwin64\bin`
3. Open a **new** PowerShell window and type these 3 commands. Each one must print a version number:
   ```
   riscv-none-elf-gcc --version
   make --version
   gcc --version
   ```

## Step 1: Download the project

1. On GitHub, click **Code**, then **Download ZIP** (or clone it with Git).
2. Unzip it to a short path, for example `D:\Graduation-Project`. The simulation scripts expect
   this path, and Vivado has problems with long paths.

## Step 2: Load the hardware into the board (Vivado)

1. Plug the board into the PC.
2. Open Vivado, then click **Open Hardware Manager**, **Open Target**, **Auto Connect**.
3. Click **Program Device**. As the bitstream file, choose `demo\neorv32_crypto.bit`, then click
   **Program**.

The board forgets this when it loses power. After you unplug it, do Step 2 again.

## Step 3: Build a program

Open **PowerShell** (the terminal in VS Code is PowerShell too) and type:

```
cd D:\Graduation-Project\neorv32-main\sw\example\demo_blink_led
make APP=my_crypto clean exe
```

- `cd ...` goes into the folder with the C programs.
- `make` runs the build.
- `APP=my_crypto` picks which program to build (see the list below).
- `clean` deletes the old build files.
- `exe` makes the file `neorv32_exe.bin`, which you send to the board in Step 4.

It worked when the last line says `Executable (EXE): ... bytes`. The first build takes a little
longer, because it also builds a small helper tool with Cygwin's `gcc`.

| `APP=` | What the program does |
|---|---|
| `my_crypto` | A menu: ChaCha20, Poly1305 and Keccak-256, each in software or in hardware, timed over 1000 runs. **Start here.** |
| `file_crypto` | Encrypts and decrypts a picture or any file up to 120 KB (Step 6) |
| `demo_chacha20` | ChaCha20 with the official test values |
| `demo_chacha20_poly1305` | ChaCha20-Poly1305 (RFC 8439) with the official tests and a tamper test |
| `demo_keccak` | Keccak-256 with known values |
| `crypto_hw_test` | A quick self-test of all the hardware |

## Step 4: Send the program to the board (Tera Term)

1. Find the board's COM port: open **Device Manager**, then **Ports (COM & LPT)**.
2. Open Tera Term, choose **Serial**, pick that port, click **OK**.
3. **Setup → Serial port**: Speed **19200**, Data **8 bit**, Parity **none**, Stop bits **1 bit**. Click **OK**.
4. **Setup → Terminal**: under New-line, set Receive to **AUTO**. Click **OK**.
5. Press the **BTN0** button on the board. The bootloader text appears. Press any key within
   8 seconds.
6. Type **u**. Then click **File → Send file...**, tick **Binary**, choose `neorv32_exe.bin` and
   click **Open**. Wait until it says `OK`.
7. Type **e**. Your program starts.

To run another program: build it (Step 3), then do steps 5 to 7 again.

## Step 5: Use the menu (`my_crypto`)

Type a number:

| Key | What runs |
|---|---|
| `1` / `2` | ChaCha20 in software / in hardware |
| `3` / `4` | Poly1305 (ChaCha20-Poly1305, RFC 8439) in software / in hardware |
| `5` / `6` | Keccak-256 in software / in hardware |

Each option prints its result in hex, checks it against the other version (`PASS`), and prints
the time of 1000 runs. Run the software option first, so the hardware option can print the
speedup.

To use your own message or key, edit the top of `my_crypto.c`, then build and send it again.

## Step 6: Encrypt a picture (`file_crypto`)

1. Build it with `make APP=file_crypto clean exe`, then send it as in Step 4.
2. When the board says *"Set Tera Term to 115200 now"*: **Setup → Serial port**, Speed
   **115200**, **OK**. Then press any key.
3. Type **1** (encrypt). Then click **File → Transfer → YMODEM → Send...** and choose
   `demo\test_picture.bmp`.
4. The board prints the time in software and in hardware, and the speedup.
5. When it says *"Save the result now"*: click **File → Transfer → YMODEM → Receive**. You get
   `test_picture.enc.bmp`. Open it: it shows noise.
6. Type **2** (decrypt), then send `test_picture.enc.bmp` the same way (**YMODEM → Send...**).
   Then **YMODEM → Receive** gives you `decrypted_test_picture.bmp`, the same as the original.
   If the file was changed, the board says `REJECTED` and decrypts nothing.
7. When you are done, press **BTN0** and set Tera Term back to **19200**.

Tera Term saves received files in its current folder. To choose the folder, click
**File → Change directory...**. More details are in [`demo/HOW_TO_RUN.md`](demo/HOW_TO_RUN.md),
section 7.

## No board? Run the hardware tests in the simulator

In PowerShell, type:

```
cd D:\Graduation-Project
hw\run_sim.bat
```

You can also double-click `run_sim.bat` in the `hw` folder. It runs 30 tests of the encryption
hardware in Vivado's simulator. Near the end it must say `ALL TESTS PASSED`. Then press any key
to close it.

The script looks for Vivado in `D:\Graduation-Project\2025.2\Vivado\bin`. If your Vivado is
somewhere else, open `hw\run_sim.bat` in a text editor and change the line
`set VIVADO_BIN=...` to the `bin` folder of your Vivado.

## If something goes wrong

| Problem | Fix |
|---|---|
| No text after pressing BTN0 | Check the COM port and the speed (19200). Then load the hardware again (Step 2). |
| `Custom crypto instructions (CFU): NO` | The board has an old bitstream. Do Step 2 again. |
| `ERROR_CHECKSUM` while sending | Send the file again with **Binary** ticked. |
| `make` or `riscv-none-elf-gcc` not found | Check the Path (What you need), then open a new terminal. |
| Strange characters after *"Set Tera Term to 115200"* | Tera Term is still at 19200. Change the speed (Step 6, step 2). |
| No bootloader text after using `file_crypto` | Tera Term is still at 115200. Set it to 19200, then press BTN0. |
