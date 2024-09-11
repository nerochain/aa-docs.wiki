# Price Service（JP Team）
- An HTTP API is needed to provide a price service, with the JSON format content as follows:

```json
{
    "updatedTime": "2024-09-09",
    "chainId": 6660306,
    "native": {
        "symbol": "NERO",
        "decimails": 18,
        "icon": "https://sepolia.etherscan.io/images/svg/brands/ethereum-original.svg",
        "price": 1
    },
    "supportedTokens": [
        {
            "token": "0x380C80BAed2f6dbD97554d38F5bD3778603AA150",
            "symbol": "USDT",
            "decimails": 6,
            "icon": "https://etherscan.io/token/images/tethernew_32.png",
            "price": "2"
        },
        {
            "token": "0x3bc533583b5C977952249684837C47038051C68a",
            "symbol": "DAI",
            "decimails": 18,
            "icon": "https://etherscan.io/token/images/MCDDai_32.png",
            "price": "2.2"
        }
    ]
}

