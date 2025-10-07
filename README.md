
# Kiwoom Web Runner Pro — Batch + WS + Conditions

> 원클릭 전체시장 스캐너 + 토큰발급 UI + 랭킹 TR + 조건검색(REST/WS 스텁) + 잔고/주문조회

## 실행

```bash
pip install -r requirements.txt
uvicorn server.app:app --host 127.0.0.1 --port 5174 --reload
# 브라우저에서: http://127.0.0.1:5174/static/index.html  (see NOTE below)
```

> **NOTE:** 이 예제는 정적 파일 서빙을 FastAPI StaticFiles로 붙이지 않았습니다.
> 개발 중에는 VSCode Live Server 혹은 간단한 파일서버로 `static/index.html`을 열거나,
> 본인의 프레임워크/리버스프록시에서 정적 경로를 서빙하세요.

## 주요 기능

- OAuth 토큰 발급(JSON Body: `grant_type/appkey/secretkey`)
- L1 Quote(REST): `/api/dostk/mrkcond` (`api-id: ka10004`)
- 차트(일봉/분봉): `/api/dostk/chart` (`ka10081` / `ka10080`) — 연속조회 헤더(`cont-yn/next-key`)
- 랭킹(거래대금/등락률): `/api/dostk/rkinfo` (`ka10042` / `ka10043`)
- 조건검색(REST): 목록/실행/중지 (`/api/dostk/cnsrlst`, `/api/dostk/cnsrreq`, `/api/dostk/cnsrclr`)
- 실시간 WS: 로그인/REG/UNREG, 핑퐁(30s), 재연결(지수 백오프)
- 계좌잔고/주문조회: `/api/dostk/acnt` (`kt00004`), `/api/dostk/ordr` (`kt50004`)

## 환경

- **실전/모의**: 도메인만 변경 (`https://api.kiwoom.com` / `https://mockapi.kiwoom.com`)
- **TR 헤더**: `authorization: Bearer <token>`, `api-id: <TR>`
- **Content-Type**: `application/json;charset=UTF-8`

## 확정 스펙 템플릿 (요약)

- OAuth: `POST /oauth2/token` JSON `{ grant_type, appkey, secretkey }` → JSON `{ token, token_type, expires_dt }`
- L1: TR `ka10004` @ `/api/dostk/mrkcond` body `{ stk_cd }`
- Daily: TR `ka10081` @ `/api/dostk/chart` body `{ stk_cd, base_dt?, upd_stkpc_tp, count? }` + headers `cont-yn/next-key`
- Minute: TR `ka10080` @ `/api/dostk/chart` body `{ stk_cd, tic_scope, upd_stkpc_tp, count? }` + headers `cont-yn/next-key`
- Ranking: TR `ka10042|ka10043` @ `/api/dostk/rkinfo` body `{ mrkt_tp, sort, count }`
- Account: TR `kt00004` @ `/api/dostk/acnt` body `{ acnt_no, eval_currency, qry_tp }`
- Order Status: TR `kt50004` @ `/api/dostk/ordr` body `{ ord_no }`
- Conditions REST: `CNSRLST` `/api/dostk/cnsrlst`, `CNSRREQ` `/api/dostk/cnsrreq`, `CNSRCLR` `/api/dostk/cnsrclr`
- WS: `wss://api.kiwoom.com:10000/api/dostk/websocket` — LOGIN `{trnm:"LOGIN", token}` / REG `{trnm:"REG", grp_no, refresh, data:[{item,type}]}` / UNREG `{trnm:"UNREG", ...}` / Heartbeat `"PING"`

> 실제 키명/경로는 키움 공식 가이드가 최종이며, 본 템플릿은 사용자가 제공한 통합 규격을 코드에 반영한 것입니다.
