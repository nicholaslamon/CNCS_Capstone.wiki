## Nick R PC setup

1. Install WSL on Rubera home pc.
2. `sudo apt install vlc -y`.
3. Setup Chrome Remote Desktop.
3.a. Make sure we have a laptop that can access Rubera Home PC via CRD.
4. **GET IP FROM PI BEFORE DEMO**.

## Pi Camera Setup

1. `ssh` from CRD session into the Pi.
2. Run cmd in `camera_stream_cmd.txt` file on Pi.

## CRD Session

1. `vlc tcp/h264://[PI IP ADDRESS]:1234`