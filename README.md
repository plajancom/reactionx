# ReactionX

Egen webbapp för Queling ReactionX-träningslampor. Kör i Chrome (Android eller dator) via Web Bluetooth. Har även ett simulerat läge utan lampor.

Protokollet är en hypotes baserad på [metis-reaction-protocol](https://github.com/cromagn/metis-reaction-protocol): Nordic UART Service, `02 CC` tänd, `03 00 TT FF` träff, `20` heartbeat, `04 05` + `05` släck.
