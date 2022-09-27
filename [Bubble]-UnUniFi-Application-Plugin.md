# UnUniFi Application Plugin

On Bubble App, UnUniFi Application Plugin supports sending transactions and retrieving information related to NFT functions in the UnUniFi blockchain.

This is mainly composed of `API calls` and `Elements`.
`API calls` are used to retrieve information on the blockchain and `Elements` are used to send transactions.

## How to install

Open your App source page and select `Plugins` in the sidebar.
Install the latest plugin `UnUniFi Application`.

On `Design` in the sidebar, Add Visual elements `UnUniFi App nftmint` or `UnUniFi App marketplace`.
Set element's properties chain_id, etc. or use default value.

## Elements

In `UnUniFi Application`, 2 Elements are available.
`UnUniFi App nftmint` & `UnUniFi App marketplace`

### UnUniFi App nftmint

This element supports the following transactions.

- Create Class
- Mint NFT
- Burn NFT
- Send Class Ownership
- Update Base Token URI
- Update Token Supply Cap

On `Workflow` in the sidebar, add Element Actions and set value: class_id, etc.
Each Element Action issues Events such as `class_created` when the process is completed.

The specification of the transaction sending function requires that users has installed Keplr Chrome Plugin.
Please encourage users to install it.

### UnUniFi App marketplace

This element supports the following transactions.

- List NFT
- Cancel NFT Listing
- Expand Listing Period
- Place Bid
- Cancel Bid
- End NFT Listing
- Pay Full Bid
- Borrow
- Repay
- Mint Stable Coin
- Burn Stable Coin
- Liquidate

The usage is the same as nftmint.
