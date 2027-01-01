# 질 오르 인피니트 플러스 한글 패치

**Zill O'll ～infinite plus～** · PSP 일본판 · `ULJM05410` · 디스크 버전 `1.03`

메인 스토리와 동료 대사, 선택지, 길드 의뢰와 지역 정보, 장비와 기술 설명, 인물열전과 역사사건을 한국어로 옮겼습니다. 게임 메뉴와 이름 입력 화면에도 한글을 적용했습니다.

## 다운로드

이 저장소의 **Releases**에서 `ZillOll-Infinite-Plus-KO-20270101.zip`을 받아 압축을 풀어 주세요.

준비물은 일본판 원본 ISO와 **xdeltaUI 1.1**입니다. 

## xdeltaUI로 적용하기

1. `xdeltaUI.exe`를 실행하고 **Apply Patch** 탭을 엽니다.
2. 아래 표에 맞춰 세 칸을 채웁니다. **Output File**에는 원본과 다른 새 파일 이름을 입력하고 끝에 `.iso`를 붙이세요.

| 항목 | 선택할 파일 | 파일명 예시 |
| --- | --- | --- |
| **Patch** | 압축을 푼 한글 패치 | `ZillOll-Infinite-Plus-KO-20270101.xdelta` |
| **Source File** | 일본판 원본 ISO | `Zill O'll Infinite Plus (Japan).iso` |
| **Output File** | 새로 만들 한글판 ISO | `Zill O'll Infinite Plus (Korean).iso` |

3. **Patch** 버튼을 누르고 완료 메시지를 기다립니다.
4. **Output File**에 지정한 ISO를 PSP 또는 PPSSPP에서 실행합니다.

## 파일 확인

일본판 원본과 패치 적용 후 ISO의 크기는 각각 **728,104,960바이트**입니다. 아래 SHA-256 값으로 파일을 확인할 수 있습니다.

| 파일 | SHA-256 |
| --- | --- |
| 일본판 원본 ISO | `6e0827585c94694a3aeaca6322713a347cdce86bcbab768fa4b9d093f38d68fa` |
| 한글 패치 `.xdelta` | `a4f41c5f05bb6a776197a120b2cbf245ca9e495816ba32dc3cf978987c0e3d90` |
| 한글판 ISO | `1e3c4f9bc9eab4d0660d21752ea2ede651213f70309edb3f263c74e33ba8189b` |

<details>
<summary>Windows에서 SHA-256 확인하기</summary>

ISO가 있는 폴더에서 PowerShell을 열고 아래 명령을 실행하세요. 파일 이름은 실제 이름에 맞게 바꾸면 됩니다.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "Zill O'll Infinite Plus (Japan).iso"
Get-FileHash -Algorithm SHA256 -LiteralPath "Zill O'll Infinite Plus (Korean).iso"
```

</details>

## 글꼴

한글 글꼴은 **Noto Sans KR Bold**를 사용했습니다. 배포 ZIP의 `OFL.txt`에 SIL Open Font License 1.1 전문이 들어 있습니다.
