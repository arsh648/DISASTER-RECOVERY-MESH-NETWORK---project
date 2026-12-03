# Disaster Recovery Mesh Network

A local Python simulation of a resilient UDP packet-delivery system. A routing engine monitors two relay processes, prioritizes SOS messages, retries packets until they are acknowledged, and switches routes when relay availability changes. A receiver deduplicates and orders packets, while a Streamlit dashboard displays delivery and network events.

## Project description (350 characters)

A local disaster-recovery network simulation running on one computer with Python and UDP. The routing engine monitors two relays, prioritizes SOS messages, retries packets until acknowledged, and switches routes when a relay fails. Receiver-side duplicate checks, JSONL logs, and a Streamlit dashboard report delivery, latency, retries, and recovery!

## Scope

This project runs as a single-computer simulation using loopback address `127.0.0.1` and UDP sockets. It demonstrates application-level packet acknowledgement, retries, relay monitoring, and route changes. It does not implement a physical wireless mesh or test links between multiple devices.

## Features

- Two UDP relay processes with heartbeat messages and enabled/disabled state files.
- A routing engine that monitors heartbeats, selects a healthy relay, and retries unacknowledged packets up to five attempts.
- SOS and routine packet types. SOS packets are placed ahead of routine packets in the routing engine's priority queue.
- Receiver acknowledgements and duplicate detection using `(run_id, packet_id)`.
- Receiver-side buffering to write packets in packet-ID order within a run.
- JSON Lines logs for sent packets, received packets, and route changes.
- A Streamlit dashboard that refreshes every two seconds and summarizes delivery, retries, latency, relay usage, and failover events.
- A failure controller for enabling or disabling relay state while the relay process is running.

## Requirements

- Windows 10/11
- Python 3.10 or newer recommended
- Dependencies from `requirements.txt` (`streamlit` and `pandas`)
- PowerShell or another terminal

## Project files

| File | Purpose |
|---|---|
| `network_info.py` | Prints host and network information, including the loopback receiver address and port. |
| `packet_receiver.py` | Receives UDP packets on port 9000, deduplicates and buffers them, writes received-packet logs, and sends ACKs. |
| `relay.py` | Runs a named relay, sends heartbeats, checks its enabled state, and forwards packets to the receiver. |
| `routing_engine.py` | Listens for heartbeats, queues and sends packets, handles ACK timeouts and retries, and logs route changes. |
| `failure_controller.py` | Interactive command-line utility for enabling/disabling relays and viewing their state. |
| `packet_sender.py` | Simple direct UDP sender for sending routine and SOS packets to a receiver. |
| `dashboard.py` | Streamlit dashboard for the latest routing-engine run and related logs. |
| `requirements.txt` | Python package dependencies. |
| `logs/` | Runtime state files and JSONL packet/event logs, created as needed. |

## Setup

Open PowerShell in the project directory:

```powershell
cd C:\Disaster_Recovery_Mesh_Review3
```

Create and activate a virtual environment:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the project dependencies:

```powershell
python -m pip install -r requirements.txt
```

If PowerShell prevents virtual-environment activation, use its Python executable directly:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Run the routing and failover demonstration

Start each component in a separate PowerShell terminal. Run the receiver and relays before starting the routing engine.

**Terminal 1 — Receiver**

```powershell
cd C:\Disaster_Recovery_Mesh_Review3
python packet_receiver.py
```

**Terminal 2 — Relay A**

```powershell
cd C:\Disaster_Recovery_Mesh_Review3
python relay.py --name relay_a --port 9101
```

**Terminal 3 — Relay B**

```powershell
cd C:\Disaster_Recovery_Mesh_Review3
python relay.py --name relay_b --port 9102
```

**Terminal 4 — Dashboard**

```powershell
cd C:\Disaster_Recovery_Mesh_Review3
python -m streamlit run dashboard.py
```

Open the local URL shown by Streamlit, usually `http://localhost:8501`.

**Terminal 5 — Routing engine**

Start with a short run:

```powershell
cd C:\Disaster_Recovery_Mesh_Review3
python routing_engine.py --count 20 --interval 0.2
```

For a longer demonstration, increase the count:

```powershell
python routing_engine.py --count 300 --interval 0.2
```

The routing engine waits for relay heartbeats before sending. While packets are being sent, stop one relay with Ctrl+C and observe route changes and packet retries in the terminals and dashboard. Restart the relay to observe its return to the available routes.

## Simulate a relay outage with the failure controller

Run this utility in another terminal:

```powershell
cd C:\Disaster_Recovery_Mesh_Review3
python failure_controller.py
```

Use its interactive commands:

```text
disable a
enable a
disable b
enable b
status
quit
```

The controller changes the relay's state file. Keep the relay process running so it can observe the state change and stop sending heartbeats or forwarding packets while disabled.

## Send direct packets

`packet_sender.py` sends packets directly to a UDP receiver. It does not use the routing engine's relay selection or ACK/retry workflow. For a basic direct-send example, run the receiver and then use:

```powershell
python packet_sender.py --host 127.0.0.1 --port 9000 --count 20 --interval 0.2
```

## Logs and dashboard metrics

The application creates `logs/` as needed. Common files include:

- `sent_packets.jsonl` — routing-engine packet status, attempt count, and attempted routes.
- `received_packets.jsonl` — receiver records with run ID, packet ID, message type, relay route, and latency.
- `failover_events.jsonl` — route-change events, including reason and recovery timing when recorded.
- `relay_a_state.json` and `relay_b_state.json` — enabled/disabled state read by the relay processes.

Each JSON Lines file contains one JSON object per line. The dashboard selects the latest run ID in the sent-packet log and refreshes every two seconds. Logs are appended across runs; use the dashboard's current-run filtering when reviewing results.

## Troubleshooting

**Dashboard shows no data**

- Run the routing engine at least once.
- Confirm logs are being written under the project's `logs` directory.
- Start Streamlit from the project directory with `python -m streamlit run dashboard.py`.
- Check the terminal for Python errors.

**`ModuleNotFoundError` for Streamlit or pandas**

Activate the project environment and reinstall the requirements:

```powershell
python -m pip install -r requirements.txt
```

**UDP reset errors on Windows**

The routing engine and relay handle common UDP connection-reset errors. Confirm the current project scripts are in use and the receiver and relay processes are running.

**Packets fail during an outage**

The routing engine retries up to five times. If no healthy relay is available, the receiver is down, or acknowledgements do not arrive before the retry limit, packets can fail. Successful delivery in one run does not guarantee delivery under every failure scenario.

## Limitations

- All traffic uses loopback on one computer; this is not a real radio mesh or multi-computer network test.
- UDP itself does not guarantee delivery; acknowledgement and retry behavior is implemented by the application.
- Retries are bounded, so delivery is not guaranteed during prolonged outages or when the receiver is unavailable.
- Heartbeat timeouts create a detection delay before a relay is considered unavailable.
- SOS priority applies to queued packets; it cannot interrupt a packet already being processed or transmitted.
- Latency measurements are local simulation timings, not measurements of a wireless network.

## Demonstration checklist

- Start the receiver, both relays, and dashboard.
- Confirm both relays are sending heartbeats.
- Start the routing engine with a small run, then use a longer run.
- Disable or stop a relay while packets are being sent.
- Observe route changes, retries, and delivery status.
- Re-enable or restart the relay and observe recovery behavior.
- Capture the dashboard and relevant JSONL logs for the project report.
