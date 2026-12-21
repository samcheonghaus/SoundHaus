# SoundHaus Studio

GitHub Pages SoundHaus 저장소의 게시 폴더(기존 index.html 위치)에 새 index.html을 덮어쓰세요. 별도 파일이나 설치는 필요하지 않습니다. 기존 index.html을 백업해 두는 것을 권장합니다. PC용 Chrome 또는 Edge를 사용하세요.

## 클래식 카세트 · Classic Cassette Edition
- 한국어 / EN 버튼으로 녹화, 녹음, 설정, 원본 목록과 영상 편집기 언어를 함께 전환합니다. 브라우저 로컬 저장소에서 언어 설정을 기억합니다.
- 실제 기록이 시작될 때 양쪽 릴이 회전하고, 일시정지·종료·취소 때 멈춥니다. 소리를 기다리는 중에는 릴이 회전하지 않습니다.
- 클래식 물리 키 형태의 녹화/녹음, 일시정지/재개, 정지 후 편집 또는 저장, 취소와 좌우 레벨 미터를 제공합니다. OS에서 모션 감소가 켜져 있으면 릴 애니메이션은 생략합니다.
- 기존 녹음/녹화 엔진, 무음 자동 정지, 예약 정지, 마이크, MP3/WAV 저장 및 MP4 영상 편집 기능을 유지합니다.

## English quick start
Replace the published index.html in the SoundHaus GitHub Pages repository with the included index.html. Choose 한국어 or EN at the top. Select Screen recording or Audio only, press Record, choose the browser tab and share its audio. The reels spin only while recording and stop when paused or stopped. Video recordings open in the editor after stopping. Export the original or the edited MP4 before closing the page.

## 녹화
1. 다른 탭에서 사용 권한이 있는 영상을 열고 시작할 위치에서 일시정지합니다.
2. 화면 녹화에서 녹화 시작을 누르고 탭을 고릅니다. 탭 오디오 공유를 켭니다.
3. 준비 완료가 표시되면 재생합니다. 기본적으로 소리가 처음 날 때부터 기록합니다. 무음 도입부도 필요하면 설정에서 소리가 나면 시작을 해제하세요. 탭 오디오 공유는 계속 필요합니다.
4. 정지 후 편집 또는 브라우저의 공유 중지를 누릅니다. 긴 녹화는 메모리를 많이 사용하므로 적당한 길이로 나누고 원본을 먼저 저장하세요. 새로고침하거나 창을 닫으면 작업 내용이 사라집니다.

## 편집
- 파일 열기로 컴퓨터의 영상도 가져올 수 있습니다.
- 앞뒤 삭제 버튼 또는 S와 E로 버릴 구간을 지정하고 X로 확정하세요. 여러 번 반복할 수 있습니다. 주황색으로 선택 중인 구간도 저장 시 삭제됩니다.
- 미리보기로 남는 내용을 살펴본 뒤 MP4 저장을 누르세요. 정밀 모드는 다시 인코딩합니다. 빠른 모드는 키프레임에 따라 구간 경계가 달라질 수 있습니다. 최종 파일도 확인하세요.
- MP3와 WAV는 원본 목록의 오디오 저장 기능입니다. 영상 편집 결과는 MP4로 저장합니다.

## 외부 연결
영상은 브라우저 안에서 처리합니다. 편집본 저장은 jsDelivr의 FFmpeg.wasm core 0.12.10, MP3 저장은 cdnjs의 lamejs를 불러옵니다. 제목 검색은 선택 사항이며 noembed 또는 YouTube에 영상 ID를 보냅니다. 유튜브 URL 직접 다운로드는 지원하지 않습니다.

SoundHaus © 2026 Kim Jin Baek · GPL-3.0-or-later · https://www.gnu.org/licenses/gpl-3.0.html
MP4 Cutter · https://samcheonghaus.github.io/mp4-cutter/
