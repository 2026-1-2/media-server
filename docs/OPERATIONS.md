# media-server (MediaMTX) 운영 노트

> RTSP → WebRTC/HLS 변환 미디어 서버 운영 관점 정리. (인프라/QA 관점)

## 역할

- RTSP 입력을 받아 WebRTC(WHEP, 실시간 저지연)와 HLS(녹화 재생/탐색)로 변환 제공.
- recorder와 설정 파일을 공유하여 동일 스트림 정의 사용.

## 운영 점검

- 스트림 등록/상태는 MediaMTX API로 조회 (mmp-server가 프록시).
- 실시간 경로(WebRTC)와 재생 경로(HLS)를 용도에 맞게 분리 사용.

## 자주 발생하는 문제

| 증상              | 점검                                      |
| ----------------- | ----------------------------------------- |
| WebRTC 재생 안 됨 | WHEP 시그널링 경로, nginx 업그레이드 헤더 |
| HLS 탐색 불가     | 세그먼트/플레이리스트 생성 여부           |
| 스트림 미등록     | cam_conf / mediamtx 설정, RTSP 입력 상태  |

## 성능 메모

- codec copy 위임 구조라 변환 부하가 낮음.
- 채널 수 증가 시 네트워크 대역폭이 1차 병목 → 업링크 점검.

## 보안

- 외부 노출은 nginx 경유로 단일화, 내부 통신은 Docker 네트워크로 격리.
- 상세: media-server/SECURITY.md, docs/security(보안 체크리스트).
