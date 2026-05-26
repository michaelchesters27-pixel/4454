V1.04 false trade fix

This fixes the repeated MT5 alerts where the EA says it has an OB/FVG idea but Entry/SL/TP are 0.00.

Root cause:
When mt5-poll returned no trade, the JSON said "trade": null and also included the settings object. The MT5 EA's simple string parser only checked for "trade":null without the space, so it failed to recognise no-trade responses and then read settings.id/symbol as if they were a trade. That created a fake panel idea with blank side/order and 0.00 prices.

Fixes included:
1. mt5-poll no-trade response now includes has_trade:false and no longer sends the settings object to MT5.
2. EA now recognises both "trade": null and has_trade:false.
3. EA now parses only inside the trade object, so settings fields cannot be mistaken for a trade.
4. EA version bumped to 1.04.

Deploy the whole ZIP to Netlify, then replace/compile mt5/OBFVGBridgeEA.mq5 in MT5.
