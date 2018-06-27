# Known Issues
- strange behavior with ringback tone / early media. dialing some numbers results in GV playing a ringback tone over the early media, whereas dialing other numbers results in a silent audio stream instead of ringing
    - ignoring the early media and replacing it with a out-of-band 180 Ringing message results in GV terminating the call after ~20s with a 603 media inactivity
- intermittent outbound call failure with 403 Forbidden
- hanging up (without answering?) doesnt work: CANCEL messages gets a response of 481 Unknown Dialog