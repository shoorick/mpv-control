# mpv-control

`mpv-control` is a small command-line script for controlling an mpv media player instance through mpv's local JSON IPC socket. It can be used directly in a terminal or assigned to global keyboard shortcuts in your desktop environment.

This project is licensed under the MIT License; see [LICENSE](LICENSE) for details.

## Requirements

- Python 3, using only its standard library
- mpv with Unix domain socket support (Linux and other Unix-like systems)

No third-party Python packages or `socat` are required.

## Enable the IPC socket in mpv

Add this line to mpv's configuration file, usually `~/.config/mpv/mpv.conf`:

```ini
input-ipc-server=/tmp/mpv.socket
```

The socket path must match the `SOCKET_PATH` constant near the top of the `mpv-control` script. Restart mpv after changing its configuration.

## Run mpv-control

Make the script executable if needed:

```sh
chmod +x mpv-control
```

Run it directly from this directory:

```sh
./mpv-control pause
./mpv-control +10s
./mpv-control seek -5 relative
./mpv-control prev
./mpv-control next
```

To run it as `mpv-control` from any directory, place it in a directory on your `PATH` (for example, `~/.local/bin`) or add this project directory to `PATH`.

The script also accepts mpv commands directly, so `./mpv-control cycle pause` sends that command as-is. The `pause`, `prev`, and `next` shortcuts map to `cycle pause`, `playlist-prev`, and `playlist-next`. A signed seconds argument such as `-10s` or `+10s` maps to a relative seek.
