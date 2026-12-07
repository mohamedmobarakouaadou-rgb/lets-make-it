# Let’s Make It

A dark, browser based control panel for connecting to and managing supported Unitree robots. The project keeps its Python backend and WebRTC/API behavior while the dashboard provides the Command and Payloads views.

## Start the dashboard

From WSL, open the project directory and install it in editable mode once:

```bash
cd /home/obarak_uaadou/lets-make-it-Lite/lets-make-it-Lite
python3 -m pip install -e . --user
```

Start the web interface with:

```bash
lets-make-it serve
```

Then open [http://localhost:8443](http://localhost:8443). To choose another port, run `lets-make-it serve --port 9000` and open that port instead.

## Command view

The Command view is the live workspace. It includes: **Robots Found**, **Connected**, **Staged**, **Completed**, and **Firmware** summary metrics; a **Hosts** panel with **Scan**; a **Command** panel; and a full-width **Live Feed**.

1. Select a robot in **Hosts**, or leave the target set to **All hosts**.
2. Select a mode in **Command**. The available modes include `init-ssh`, `init-ssh-persist`, `bypass-ssh`, `bypass-file`, `bypass-cron`, `bypass-hosts`, `bypass-escalate`, and legacy modes.
3. Fill in any fields shown for that mode. The root password field is masked.
4. Select **Execute** and watch progress in **Live Feed**. Use **Clear** to clear visible feed entries.

Use **Scan** to discover robots on the local network. Use **Connect** to enter a robot IP, signaling port, and optional AES key. **Reset** clears the current dashboard session.

## Payloads view

The Payloads view lists supported modes grouped by firmware compatibility. Select a payload card to choose it in the Command view, then provide its required parameters and execute it there. Compatibility notes and parameter tags are shown on each card. Follow the payload’s on-screen safety and cleanup notes, especially for `init-ssh` and its `sitecustomize.py` cleanup requirement.

## Dashboard access

The dashboard opens directly without a password prompt. If you want to restrict access, start it with `--password SECRET`; for example:

```bash
lets-make-it serve --password 'choose-a-secret'
```

## CLI

The same package provides command-line modes. Run `lets-make-it --help` for the current command list, or `lets-make-it serve --help` for dashboard options.

## Development

Install the project and its optional SDP dependency with:

```bash
python3 -m pip install -e '.[sdp]'
```

The Python package is named `lets_make_it`; the distribution and executable command are named `lets-make-it`.
