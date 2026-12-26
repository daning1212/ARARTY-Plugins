# Cinema FX v0.3 · HealingArty

**AI 영상을 제작하면서 Premiere Pro에서 빛 효과를 더하고 싶어, 제가 필요해서 직접 만들었습니다.**

색감·명암·빛 번짐·필름 입자를 조절해 영화 같은 분위기를 만드는 Premiere Pro용 필터 플러그인입니다.

**[ZIP 다운로드](packages/v0.3/Cinema-FX-v0.3-Win64.zip?raw=true)** · [설치·사용 안내](docs/INSTALL-v0.3.md) · [사용 조건](LICENSE.txt)

- 제작: HealingArty(힐링아티)
- 무료 사용 · 소스 코드 비공개 · 플러그인 파일 재배포 금지
- 대상 환경: Windows 64비트 / Adobe Premiere Pro 2025
- 테스트 버전: 다른 PC와 Premiere 세부 버전별 호환성은 추가 확인이 필요합니다.

## 분위기 예시

아래 3장은 AI로 생성한 **소개용 분위기 예시**입니다. 실제 플러그인을 적용한 결과나 적용 전후 비교 이미지가 아닙니다.

### Drama — 따뜻한 빛과 부드러운 중간톤
![드라마 분위기 참고용 AI 생성 이미지](docs/images/mood-drama.png)

### Movie — 차분한 색감과 영화적인 명암
![영화 분위기 참고용 AI 생성 이미지](docs/images/mood-movie.png)

### Night — 야경의 빛 번짐과 따뜻한 조명
![야경 분위기 참고용 AI 생성 이미지](docs/images/mood-night.png)

## 어떤 효과가 있나요?

- Manual, Natural, Movie, Drama, Dream, Commercial, Fantasy, Night, Vintage 프리셋
- 미드톤 질감 조절 / Mid Detail -100
- 빛 번짐(Bloom), 소프트 포커스, 할레이션
- 명암·색온도·채도 조절
- 필름 입자와 전체 효과 강도 조절

## 설치와 실행

ZIP을 풀고 `ARARTYCinemaFX03.aex`를 아래 폴더에 복사한 뒤 Premiere Pro를 다시 실행합니다.

```text
C:\Program Files\Adobe\Adobe Premiere Pro 2025\PlugIns\Common\ARARTY\
```

ARARTY 폴더가 없으면 만듭니다. 효과 목록에서는 기존 프로그램 이름인 **ARARTY Cinema FX v0.3**을 검색합니다.
클립이나 조정 레이어에 적용하고 Preset을 선택하세요. 사용자는 개발용 SDK나 Visual Studio를 설치할 필요가 없습니다.
자세한 사용법과 삭제 방법은 [설치·사용 안내](docs/INSTALL-v0.3.md)에 있습니다.

## 지원 범위

CPU 처리 / SDR 8비트 / 불투명 픽셀 대상입니다. HDR·고비트 심도와 모든 PC에서의 동작을 보장하지 않습니다.
프로젝트 재열기, 미리보기, 내보내기와 다른 PC에서의 호환성은 추가 테스트가 필요합니다.
[테스트 안내](docs/RELEASE_NOTES-v0.3.md) · [파일 SHA-256](packages/v0.3/SHA256SUMS.txt)

## 무료 사용 및 재배포

무료로 다운로드하여 사용할 수 있습니다. 소스 코드는 공개하지 않습니다.
플러그인 원본·수정본·ZIP을 다른 사이트나 저장소에 다시 올리거나 재배포할 수 없습니다.
다른 사람에게는 공식 다운로드 링크를 안내해 주세요. 이 제한은 플러그인 파일에 관한 것이며, 플러그인으로 제작한 영상의 공개·배포를 금지하는 뜻이 아닙니다.
자세한 내용은 [LICENSE.txt](LICENSE.txt)를 확인해 주세요.

Adobe의 공식 제품이 아닌 독립 제작 플러그인입니다. ZIP에는 설치 파일과 안내문만 있으며 소스 코드와 Adobe SDK 원본은 포함하지 않습니다.

[HealingArty 홈페이지](https://daning1212.github.io/healingarty/)
