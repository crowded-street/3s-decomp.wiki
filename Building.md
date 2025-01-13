To build the PS2 binary do the following:

0. (Optional) This repo assumes a Linux environment. If you're on macOS use Docker with the provided `Dockerfile`.

1. Install dependencies.

    ```bash
    pip install -r tools/requirements-python.txt
    sudo dpkg --add-architecture i386
    sudo apt-get update
    sudo apt-get install -y $(cat tools/requirements-debian.txt)
    make setup_tools
    ```

2. Put `THIRD_U.BIN` from your copy of the game in the root folder.

3. Run `splat`.

    ```bash
    make split
    ```

4. Build.

    ```bash
    make build -j
    ```

If everything's okay you'll see the message `Files match ✅`.
