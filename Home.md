# Known Issues
- strange behavior with ringback tone / early media. dialing some numbers results in GV playing a ringback tone over the early media, whereas dialing other numbers results in a silent audio stream instead of ringing
    - possibly the numbers that dont ring are other google voice / project fi numbers?
    - using the Dial 'r' option ignores the early media and replaces it with an out-of-band 180 Ringing message, but this results in GV terminating the call after ~20s with a 603 media inactivity
- <s>re-registration intermittently drops connection (SSL_ERROR_ZERO_RETURN in log) after ~10 seconds, but immediately re-registers successfully, caused by dns resolution changes when re-registering [diagnosed by [maxm](https://github.com/maxmcn)]</s> obe as of [e835e2f5](https://github.com/asterisk/asterisk/commit/e835e2f57f277d0f75fd73df5ddb485f6d2d884b)
- <s>after [e835e2f5](https://github.com/asterisk/asterisk/commit/e835e2f57f277d0f75fd73df5ddb485f6d2d884b), un-registering doesn't work because a new connection is created (this prevents clean shutdown)</s> fixed by [924769f3](https://github.com/asterisk/asterisk/commit/924769f3be90ad8010420a603bf8e775227449db)
- <s>multiple trunks</s> fixed by [e835e2f5](https://github.com/asterisk/asterisk/commit/e835e2f57f277d0f75fd73df5ddb485f6d2d884b)
    - <s>currently only two trunks are possible, due to the way pjsip automatically re-uses an existing connection if one is already connected to the same resolved ip address</s>
    - <s>current workaround for two trunks: instead of using 'obihai.telephony.goog' as the outbound_proxy for registration and endpoint, use 64.9.242.172 for one trunk and 64.9.242.108 for the other</s>
- <s>intermittent outbound call failure with 403 Forbidden, caused by sending outbound INVITE to different ip than registration when dns changes over time [diagnosed by [maxm](https://github.com/maxmcn)]</s> fixed by [887ea626](https://github.com/asterisk/asterisk/commit/887ea626c645084671a2ea16a5817ce34769976d)
- <s>hanging up (without answering?) doesnt work: CANCEL messages gets a response of 481 Unknown Dialog</s> fixed by [c8f5ea15](https://github.com/naf419/asterisk/commit/c8f5ea158ba62b240be9dff7a53347f81f525a52)
- <s>during graceful shotdown, unregistering fails with 421 Extension Required</s> fixed by [beda8902](https://github.com/naf419/asterisk/commit/beda89029570e601ac08a8729cc4910dfad3c620)
- <s>cli un-register does not add Supported headers, resulting in failed response code 421 Extension Required</s> fixed by [8990562e](https://github.com/naf419/asterisk/commit/8990562e28babd05ab88ee0f56eb912454307e3f)

## Errors that require action
- WARNING[22501]: pjproject:0 <?>: SSL STATUS_FROM_SSL_ERR (connecting): Level: 0 err: <336151598> &lbrack;SSL routines-ssl3_read_bytes-tlsv1 alert protocol version&rbrack; len: 0
    - Need to upgrade openssl. verified working against openssl 1.0.2o and 1.1.0h.

## Log 'Errors' to ignore
- ERROR[13113]: pjproject:0 <?>: icess0x369fba4 ...Error sending STUN request: Network is unreachable
    - In order to work behind firewalls, SIP uses a protocol named ICE to try to detect your NAT settings automatically by connecting to stun.l.google.com using every local interface it can find (and asking what its external IP is so it can populate the ICE candidate list in the sdp it uses when making an outbound call). Most of the interfaces probably work, but for any one that fails it claims it to be an error. On my machine, its just the ipv6 address being unable to connect.
- ERROR[7894] ari/config.c: No configured users for ARI
    - Happens when using the samples configuration out of the box.
- ERROR[8149] pjproject: sip_msg Header with no vptr encountered!!  Current buffer: ...
    - asterisk patches pjproject to show this error when a printing an in-memory message header results in no text being printed, in theory to detect bad in-memory headers. However, a 'hide' route header is hidden by design, so it results in no text and you see this 'error' for almost every message being sent.
    - now fixed in upstream