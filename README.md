# Dribbl

Play famous football moments yourself and get scored on how close you come to what the pro actually did.

- **Messi beats Gvardiol**: Argentina 3-0 Croatia, 2022 World Cup semi-final. A dribble, two turns and a cut-back.
- **Mbappé's volley**: Argentina vs France, 2022 World Cup final.

A small sensor on the player's right leg streams motion data over Wi-Fi. A machine-learning model recognises each move (touch, turn, ground shot, volley), and the backend compares the attempt with the pro's real actions. While you play, a 3D replay of the moment runs with audio cues, and the score goes on a live leaderboard.

Built for Udaya 2.0 at DSCE (December 2026).

## How it works

```
ESP32 + MPU6050 --UDP 5005--> backend (action model + scoring) --HTTP/WebSocket 8000--> browser
```

| Folder | What it is |
|---|---|
| `sensors/` | ESP32 firmware (500 Hz accelerometer and gyroscope) and tools to fake, record and check sensor data |
| `ml/` | Action classifier: `idle`, `run`, `touch`, `turn`, `ground_shot`, `volley`, plus shot power at three player levels |
| `backend/scenarios/` | Builds each moment from StatsBomb open data: player positions at 10 frames per second and the pro's actions |
| `backend/scoring/` | Scores an attempt out of 100: sequence (50), timing (30) and power (20) |
| `backend/live/` | FastAPI server: receives sensor packets, runs attempts, sends live updates over WebSocket, keeps the leaderboard |
| `frontend/` | React + Three.js app: browse moments, pick a level, play in 3D, see results and the leaderboard |

Tested with leave-one-person-out on 4 people, the classifier gets 84% accuracy. Details: `ml/figures/evaluation.txt`.

## Quick start (Windows, PowerShell, from the project folder)

You need Python 3.11+ and Node.js.

```powershell
py -3.11 -m venv .venv
.venv\Scripts\python -m pip install -r backend/requirements.txt
cd frontend; npm install; cd ..
```

Without the sensor, use three terminals:

```powershell
$env:ACTION_MODEL="stub"; .venv\Scripts\python -m backend.live.server   # 1: backend on :8000
cd frontend; npm run dev                                                  # 2: app on http://localhost:5173
.venv\Scripts\python sensors/tools/fake_foot.py --foot R                 # 3: fake sensor
```

With the real sensor, leave out `$env:ACTION_MODEL="stub"` and skip terminal 3. For the hotspot and firewall setup, see `backend/live/README.md`.

## More docs

- `sensors/README.md`: flashing the firmware and recording data
- `backend/live/README.md`: running the backend, the hotspot and the firewall
- `frontend/README.md`: frontend development and the demo-day flow
- `CLAUDE.md`: data formats and APIs shared between the parts

## Credits

Match data: [StatsBomb Open Data](https://github.com/statsbomb/open-data). MIT License.
