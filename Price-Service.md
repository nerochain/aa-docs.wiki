# Price Service（JP Team）
- An HTTP API is needed to provide a price service, with the JSON format content as follows:

`
{
    "updatedTime": "2024-07-18",
    "chainId": 11155111,
    "native": {
        "symbol": "NERO",
        "decimals": 18,
        "icon": "https://sepolia.etherscan.io/images/svg/brands/ethereum-original.svg",
        "price": "1"
    },
    "supportedTokens": [
        {
            "token": "0x51fce89b9f6d4c530698f181167043e1bb4abf89",
            "symbol": "USDC",
            "decimals": 6,
            "icon": "https://sepolia.etherscan.io/images/main/empty-token.png",
            "price": "2"
        },
        {
            "token": "0x13DCf97b6B94bDA883492AB46d556E8919445876",
            "symbol": "TST",
            "decimals": 18,
            "icon": "https://sepolia.etherscan.io/images/main/empty-token.png",
            "price": "0.2"
        }
    ]
}
`

