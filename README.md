# SeaBorn

코드 없이 seaborn 그래프를 그리는 Windows · Linux 프로그램입니다. 시트에 데이터를 넣고, 그래프 종류를 고르고, 서식을 다듬어 논문·발표용 그림으로 내보냅니다.

A Windows and Linux program for drawing seaborn graphs without code: put data in a sheet, pick a graph type, format it, and export figures for papers and slides.

## 내려받기 · Download

**[최신 버전 받기 · Download the latest version](https://github.com/petrol-ocean/seaborn-gui-releases/releases/latest)**

| | 받을 파일 · File | 설치 · Install |
|---|---|---|
| **Windows** | `SeaBorn-Setup-x.y.z.exe` | 실행하면 됩니다 · Run it |
| **Linux** (x86_64, glibc 2.34+) | `SeaBorn-x.y.z-linux-x86_64.tar.gz` | 풀고 `./install.sh`, 또는 바로 `./SeaBorn/SeaBorn` · Unpack, then `./install.sh` or run `./SeaBorn/SeaBorn` directly |

둘 다 관리자 권한 없이 현재 사용자에게 설치됩니다. 두 운영체제의 버전 번호는 다를 수 있습니다: 최신 Release에 각 운영체제의 최신 파일이 함께 있습니다.

Both install for the current user without administrator rights. The two systems can have different version numbers: the latest Release holds the newest file for each.

**Linux** · AlmaLinux 9와 Ubuntu 22.04 · 24.04에서 확인했습니다. 창이 뜨지 않으면 다음 패키지를 설치하세요. · Checked on AlmaLinux 9 and Ubuntu 22.04 and 24.04. If no window appears, install these packages:

- AlmaLinux · RHEL · Rocky 9: `sudo dnf install mesa-libGL mesa-libEGL libxkbcommon-x11 fontconfig libwayland-cursor libwayland-egl`
- Ubuntu · Debian: `sudo apt install libegl1 libgl1 libxkbcommon-x11-0 libfontconfig1 libdbus-1-3 libwayland-cursor0 libwayland-egl1`

## Windows에서 설치할 때 경고가 뜨면 · If Windows shows a warning

코드 서명이 없어서 Windows가 "Windows의 PC 보호" 경고를 띄울 수 있습니다. `추가 정보` → `실행`을 누르면 설치됩니다.

The installer is not code-signed, so Windows may show "Windows protected your PC". Choose `More info` → `Run anyway`.

## 업데이트 · Updates

프로그램이 시작할 때 이 저장소의 최신 Release를 확인하고, 새 버전이 있으면 알립니다. Windows에서는 업데이트까지 하고, Linux에서는 내려받는 쪽을 엽니다. `파일 > 속성`에서 끌 수 있습니다. 사용자 정보는 보내지 않습니다.

The program checks the latest Release here when it starts and tells you about a new version. On Windows it can update itself after asking; on Linux it opens the download page. It can be turned off in `File > Properties`. No user information is sent.

## 라이선스 · License

BSD-3-Clause · Copyright (c) 2026, Ocean. 함께 들어 있는 오픈 소스의 라이선스는 프로그램의 `도움말 > SeaBorn 정보`에서 볼 수 있습니다.

Licenses of the bundled open-source components are listed under `Help > About SeaBorn`.
