# Music Library

Python으로 로컬 음악 파일과 외부 음악 카탈로그를 정리하고, 영상 길이에 맞는 배경음악 믹스를 만드는 데스크톱 및 CLI 도구입니다.

로컬 음악 컬렉션과 선택한 외부 카탈로그를 활용해 편집 가능한 재생 목록을 만들고, 여러 트랙을 하나의 오디오 파일로 렌더링할 수 있습니다.

[English README](README.md)

## 주요 기능

- 로컬 오디오 파일 가져오기 및 관리
- Jamendo와 Openverse의 음악 카탈로그 메타데이터 수집
- YouTube Audio Library 선택적 연동
- 장르, 분위기, 악기, 보컬 및 라이선스 메타데이터별 트랙 분류
- 목표 영상 길이에 맞춘 트랙 선택
- 재생 목록에 트랙 추가, 삭제 및 순서 변경
- 크로스페이드 적용 및 마지막 트랙 길이 조정
- 하나로 합친 오디오 파일, 트랙별 타임라인, 출처 표기 정보 내보내기
- 대화형 데스크톱 메뉴와 CLI 지원

## 처리 흐름

![Music Library 믹스 생성 흐름](docs/diagrams/music-mix-pipeline.svg)

음원 검색과 메타데이터 관리, 재생 목록 편집, 오디오 렌더링을 분리했습니다. 최종 출력에는 믹스 파일과 트랙별 타임라인이 포함되며, 출처 표기가 필요한 경우 크레딧 정보도 함께 생성합니다.

## 기술 스택

- Python 3.11+
- uv
- SQLite
- HTTPX
- FFmpeg 및 ffprobe
- Playwright (YouTube Audio Library 연동 시 선택 사용)

## 요구 사항

Python 3.11 이상, uv, FFmpeg, ffprobe가 필요합니다. FFmpeg 실행 파일을 시스템 PATH에서 찾을 수 있도록 설정하세요.

## 설치

~~~bash
git clone https://github.com/BaeDoge/python-youtube-audio-library-crawler.git
cd python-youtube-audio-library-crawler
uv sync
~~~

YouTube Audio Library 제공자를 사용하려면 다음 명령으로 선택적 의존성을 설치하고, 프로젝트 설정에 따라 로그인된 Chrome 세션을 준비해야 합니다.

~~~bash
uv sync --extra youtube
~~~

## 데스크톱 메뉴 실행

~~~bash
uv run music-crawler menu
~~~

메뉴에서 믹스 생성, 음악 라이브러리 관리, 재생 목록 검토 및 편집, 포함·제외 목록, 애플리케이션 설정을 이용할 수 있습니다.

## CLI

~~~bash
uv run music-crawler --help
~~~

CLI는 라이브러리 초기화와 동기화, 재생 목록 생성·검토·편집 및 오디오 렌더링을 지원합니다. 명령과 옵션은 도움말에서 확인하세요.

## 결과물

렌더링된 믹스와 관련 메타데이터는 설정된 재생 목록 출력 디렉터리에 저장됩니다. 일반적으로 하나로 합쳐진 오디오 파일, 트랙별 타임라인, 출처 표기가 필요한 트랙의 크레딧이 생성됩니다.

## 라이선스 및 사용 시 주의사항

라이선스 메타데이터와 자동 필터는 음악 출처를 정리하는 데 도움을 주지만, 실제 사용 권한을 보장하지는 않습니다. 영상 공개 또는 수익화 전에 각 플랫폼의 최신 약관과 선택한 모든 트랙의 라이선스를 직접 확인하고, 필요한 경우 출처를 표기해야 합니다.

YouTube Audio Library 제공자는 로그인된 YouTube Studio 브라우저 세션과 내부 웹 엔드포인트에 의존합니다. 해당 엔드포인트는 안정적인 공개 API가 아니며 사전 고지 없이 변경될 수 있습니다.