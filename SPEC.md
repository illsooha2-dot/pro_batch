
# 확정 스펙 템플릿 (코드 반영 버전)

> 최종 권위는 **키움증권 OpenAPI+ 가이드**입니다. 아래는 귀하가 제공한 스펙을 중심으로 정리한 운용 템플릿입니다.

## 공통
- Host(실전): `https://api.kiwoom.com`
- Host(모의): `https://mockapi.kiwoom.com`
- Content-Type: `application/json;charset=UTF-8`
- TR 헤더: `authorization: Bearer <token>`, `api-id: <TR>`
- 연속조회(해당 TR): 요청/응답 모두 **헤더**에 `cont-yn`, `next-key`

## OAuth2 (TR 아님)
- `POST /oauth2/token`
- Body: `{ grant_type, appkey, secretkey }`
- Resp: `{ token, token_type, expires_dt, return_code?, return_msg? }`

## L1 현재가/호가 (REST)
- TR: `ka10004`
- Path: `/api/dostk/mrkcond`
- Body: `{ "stk_cd": "005930" }`
- 주요 응답 키 예: `bid_req_base_tm`, `buy_fpr_bid/buy_fpr_req`, `sel_fpr_bid/sel_fpr_req`, `tot_buy_req`, `tot_sel_req`

## 차트 — 일봉
- TR: `ka10081`
- Path: `/api/dostk/chart`
- Body: `{ stk_cd, base_dt?, upd_stkpc_tp, count? }`
- 연속조회 헤더: `cont-yn`, `next-key`
- 응답 배열 루트 예: `stk_dt_pole_chart_qry`
- 컬럼 예: `open_pric, high_pric, low_pric, cur_prc, trde_qty, trde_prica, dt`

## 차트 — 분봉
- TR: `ka10080`
- Path: `/api/dostk/chart`
- Body: `{ stk_cd, tic_scope, upd_stkpc_tp, count? }`
- 연속조회 헤더: `cont-yn`, `next-key`
- 응답 배열 루트 예: `stk_min_pole_chart_qry`
- 시간 키: `cntr_tm (YYYYMMDDHHMMSS)`, `cntr_dt`

## 랭킹
- TR: `ka10042` (거래대금), `ka10043` (등락률) — 통합 Path `/api/dostk/rkinfo`
- Body: `{ mrkt_tp, sort, count }`
- 응답 루트 예: `netprps_trde_ori_rank` 또는 가이드 표기 (브로커/버전에 따라 실제 필드 상이 가능)

## 계좌잔고
- TR: `kt00004`
- Path: `/api/dostk/acnt`
- Body: `{ acnt_no, eval_currency: "KRW", qry_tp: "1" }`

## 주문조회(단건)
- TR: `kt50004` (또는 가이드에 따른 최신값)
- Path: `/api/dostk/ordr`
- Body: `{ ord_no }`

## 조건검색 (REST)
- 목록: `CNSRLST` `/api/dostk/cnsrlst` Body `{trnm:"CNSRLST"}`
- 실행: `CNSRREQ` `/api/dostk/cnsrreq` Body `{trnm:"CNSRREQ", seq, search_type, stex_tp}`
- 중지: `CNSRCLR` `/api/dostk/cnsrclr` Body `{trnm:"CNSRCLR", seq}`

## 실시간 (WS)
- URL: `wss://api.kiwoom.com:10000/api/dostk/websocket`
- 로그인: `{ "trnm": "LOGIN", "token": "<access_token>" }`
- 등록: `{ "trnm": "REG", "grp_no": "1", "refresh": "1", "data": [{ "item": ["005930"], "type": ["0B"] }] }`
- 해제: `{ "trnm": "UNREG", "grp_no": "1", "data": [{ "item": ["005930"], "type": ["0B"] }] }`
- Heartbeat: `"PING"` (클라 전송), 서버 타임아웃 권고 60s, 백오프 재연결

> 세부 필드/배열 루트는 계정/환경/버전에 따라 상이할 수 있습니다. 실제 응답으로 키를 확정하시기 바랍니다.
