# base44h
Identifying Gas-Heavy Zero-Value Calls
if tx["value"] == 0 and tx["gas"] > 300_000:
    print("Suspicious zero-value call")
