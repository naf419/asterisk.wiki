# Known Issues
- strange behavior with ringback tone / early media. dialing some numbers results in GV playing a ringback tone over the early media, whereas dialing other numbers results in a silent audio stream instead of ringing
    - using the Dial 'r' option ignores the early media and replaces it with an out-of-band 180 Ringing message, but this results in GV terminating the call after ~20s with a 603 media inactivity
- intermittent outbound call failure with 403 Forbidden
- <s>hanging up (without answering?) doesnt work: CANCEL messages gets a response of 481 Unknown Dialog</s> fixed by https://github.com/naf419/asterisk/commit/c8f5ea158ba62b240be9dff7a53347f81f525a52
- <s>unregistering fails with 421 Extension Required</s> fixed by https://github.com/naf419/asterisk/commit/beda89029570e601ac08a8729cc4910dfad3c620