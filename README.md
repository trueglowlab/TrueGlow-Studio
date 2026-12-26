![TrueGlow Studio 1.3 베타 | 같은 사진의 원본과 블러시 아이보리 보정 결과](./trueglow-13.jpg)

<div align="center">

**[⬇ Windows 체험판 다운로드](https://github.com/trueglowlab/TrueGlow-Studio/releases)**　 ·　[사용법](#start)　 ·　[사용 후기 남기기](https://github.com/trueglowlab/TrueGlow-Studio/issues/new?title=%5B후기%5D%20&body=카메라%20또는%20웹캠%20모델%0A%0A가장%20마음에%20든%20스타일%0A%0A아쉬웠던%20점%20한%20가지%0A%0A)　 ·　[오류 신고](https://github.com/trueglowlab/TrueGlow-Studio/issues/new?title=%5B오류%5D%20&body=Windows%20및%20OBS%20버전%0A%0A문제가%20생긴%20순서%0A%0A기대한%20결과와%20실제%20결과%0A%0A)

<sub>AI로 생성한 모델 사진 한 장에 TrueGlow Studio 1.3의 블러시 아이보리를 적용했습니다.<br>홍조 완화 0% · 입술 살몬 22% · 색감 강도 100% · 입체감 유지 80% · 전체 밝기 +2 · 중간톤 +1</sub>
</div>

## 내 방송 화면에 어울리는 색감 찾기

OBS에서 카메라 화면을 한 장 가져오면 같은 장면으로 10가지 스타일을 비교할 수 있습니다. 얼굴 윤곽과 표정은 그대로 두고 빛과 색을 조절합니다.

- **배경은 밝은데 얼굴만 어두울 때**　조명과 노출 안내를 확인하거나 현재 사진으로 저조도 보정을 시도하세요.
- **볼의 붉은 기만 줄이고 싶을 때**　미세 조정에서 홍조 완화와 입체감을 따로 조절하세요.
- **입술색이 진하게 보일 때**　기본 설정은 별도 색조를 더하지 않습니다. 입술색을 직접 찍으면 코랄이나 피치 등을 옅게 섞을 수 있습니다.

> [!NOTE]
> **무료 베타에서는 원본 크기 비교와 미세 조정까지 체험할 수 있습니다.** LUT 파일 저장과 라이선스 활성화는 지원하지 않습니다. 정식 판매는 준비 중입니다.

<a id="start"></a>
## 첫 화면에서 보정까지

1. [Releases](https://github.com/trueglowlab/TrueGlow-Studio/releases)의 **Assets**에서 이름이 **Preview.zip**으로 끝나는 파일을 받으세요. GitHub가 자동으로 만든 Source code 파일에는 앱이 없습니다.
2. 압축을 풀고 **Preview.exe**로 끝나는 파일을 실행하세요. Windows 64비트와 Edge 또는 Chrome이 필요합니다. 베타 실행 파일은 코드 서명 전입니다.
3. **사진 열기**로 시작하거나 캡처한 이미지를 **Ctrl + V**로 붙여넣으세요. 사진만으로도 체험할 수 있습니다.
4. **← →** 키로 스타일을 넘기고 **Space**를 누르는 동안 원본을 확인하세요. **100%**로 확대하면 피부와 머리카락의 디테일을 비교하기 좋습니다.

<details>
<summary><b>OBS에서 바로 촬영하려면</b></summary>

OBS 28 이상에서 카메라가 보이는 장면을 열고 기존 LUT와 색상 보정 필터를 잠시 꺼주세요.

1. OBS의 **도구 → WebSocket 서버 설정**에서 서버와 인증을 켭니다.
2. TrueGlow Studio에서 **OBS에서 촬영하기**를 누르고 같은 PC의 OBS 포트와 비밀번호를 입력합니다.
3. **소스 찾기 → 카메라 소스 선택 → 기억하고 촬영** 순서로 진행합니다.

연결 정보는 현재 Windows 사용자 계정으로 암호화해 이 PC에 저장합니다. 앱을 종료한 후 Windows에서 <code>%APPDATA%\TrueGlow\obs.bin</code>을 삭제하면 저장한 연결 정보를 지울 수 있습니다.

</details>

<details>
<summary><b>색감이 예상과 다르면</b></summary>

**피부 다시 지정**을 누르고 휠로 확대한 뒤 빛이 고르게 닿은 볼을 찍어 보세요. 색온도 안내는 촬영 환경에 따라 달라지는 추정값입니다.

SDR 화면을 기준으로 설계했습니다. 얼굴이나 입술을 추적하지 않아 피부와 비슷한 색의 손이나 배경도 함께 변할 수 있습니다. 촬영 때 완전히 하얗게 날아가거나 검게 뭉개진 부분의 디테일은 복구할 수 없습니다.

</details>

---

**어떤 카메라에서 써 보셨나요?** [사용 후기](https://github.com/trueglowlab/TrueGlow-Studio/issues/new?title=%5B후기%5D%20)에 카메라 모델과 마음에 든 색감, 아쉬웠던 점을 남겨 주세요. 공개 게시판이므로 얼굴 사진, OBS 비밀번호, 시리얼 키는 올리지 마세요.

<sub>© 2026 TrueGlow Lab · TrueGlow Studio</sub>
