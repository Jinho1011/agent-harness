---
name: galaxy-s25
description: Wake, unlock, and interact with the Galaxy S25 connected to this Ubuntu server via ADB/scrcpy/mobile-mcp. Use whenever an agent needs to use the connected Galaxy S25 (갤럭시, S25, 안드로이드 폰, adb, scrcpy, mobile-mcp) and the screen may be locked or USB ADB may have disconnected while locked.
---

# Galaxy S25 잠금 해제 및 연결

이 서버에 연결된 Galaxy S25를 `adb`, `scrcpy`, `mobile-mcp` 등으로 사용하기 전에 잠금 상태라면 `s25-unlock`으로 먼저 잠금을 해제한다.

## 기본 절차

폰을 조작하거나 화면을 보기 전에 항상 다음 명령을 먼저 실행한다(멱등하므로 이미 풀려 있어도 안전하다).

```bash
s25-unlock
```

상태만 확인할 때(잠금 해제 없이 조회):

```bash
s25-unlock --status
```

Wi-Fi TLS ADB 캐시만 갱신할 때:

```bash
s25-unlock --refresh
```

## 동작 방식

- `s25-unlock`(`~/.local/bin/s25-unlock`)은 먼저 USB ADB 연결을 확인한다.
- 삼성 기기의 `잠금 상태에서 USB 연결 차단`(`block_usb_lock=1`) 때문에 실제 PIN 잠금 시 USB가 끊어질 수 있다. 이 경우 `s25-unlock`은 직전에 캐시해 둔 Wi-Fi TLS 무선 디버깅 주소(`~/.local/state/galaxy-s25/wifi-adb`)로 자동 접속해 잠금을 해제한다.
- Extend Unlock(신뢰 상태)이면 PIN 없이 키가드만 해제하고, PIN 잠금 상태이면 Bouncer를 열어 `~/.config/galaxy-s25/pin`(권한 600)으로 해제한다.
- Wi-Fi로 잠금을 푼 뒤에는 USB ADB가 다시 올라올 때까지 잠시 대기한 다음, `adb: more than one device` 오류를 막기 위해 Wi-Fi 세션을 정리하고 USB 단일 연결 상태로 돌려놓는다.
- 연결이 살아 있을 때마다 Wi-Fi TLS 포트를 자동으로 갱신해 캐시에 저장한다.

## 보안 규칙

- `~/.config/galaxy-s25/pin`과 `~/.config/galaxy-s25/config`는 이 서버 로컬 전용(권한 600)이다.
- PIN 파일 내용을 출력, 로그 기록, 복사, 커밋하거나 명령행 인자로 직접 넘기지 않는다.
- `s25-unlock` 출력은 상태 문자열만 반환하므로 그대로 참고하면 된다.

## 실패 시 점검

`s25-unlock`이 실패하면 원인을 구분해 사용자에게 알린다.

1. **재부팅 직후 (BFU: Before First Unlock)**: Android 보안 정책상 최초 1회 수동 잠금 해제 전에는 USB·무선 ADB가 모두 비활성화된다. 폰에서 직접 1회 잠금 해제가 필요하다.
2. **Wi-Fi TLS 포트 변경**: USB가 끊긴 상태에서 폰의 무선 디버깅 포트가 바뀌면 캐시 접속이 실패할 수 있다. 폰을 한 번 풀어 USB를 복구한 뒤 `s25-unlock --refresh`를 실행한다.
3. **USB 연결 자체가 끊어진 상태**: 케이블 또는 `adb devices -l`을 확인한다.
4. **PIN 변경됨**: `~/.config/galaxy-s25/pin`을 새 PIN으로 갱신해야 한다(권한 600 유지).
