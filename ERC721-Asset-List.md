# Asset List
Satellites can handle the assets of proper ERC721 implementation.  
(For example, CryptoKitty is not a proper implementation and is not supported in Satellites.)

mainnet

```list.ts
 {
    {
      contract: '0x273f7f8e6489682df756151f5525576e322d51a3',
      symbol: 'MCHH',
      name: 'MyCryptoHeroes:Hero'
    },
    {
      contract: '0xdceaf1652a131f32a821468dc03a92df0edd86ea',
      symbol: 'MCHE',
      name: 'MyCryptoHeroes:Extensions'
    },
    {
      contract: '0x617913Dd43dbDf4236B85Ec7BdF9aDFD7E35b340',
      symbol: 'MCHL',
      name: 'MyCryptoHeroes:Land'
    },
    {
       contract: '0xf87e31492faf9a91b02ee0deaad50d51d56d5d4d',
       symbol: 'LAND',
       name: 'Decentraland LAND'
     },
    {
      contract: '0xf5b0a3efb8e8e4c201e2a935f110eaaf3ffecb8d',
      symbol: 'AXIE',
      name: 'AXIE'
    },
    {
      contract: '0xfac7bea255a6990f749363002136af6556b31e04',
      symbol: 'ENS',
      name: 'Ether Name Service'
    },
    {
      contract: '0x79986af15539de2db9a5086382daeda917a9cf0c',
      symbol: 'CVPA',
      name: 'Cryptovoxels Parcel'
    },
    {
       contract: '0x8c9b261faef3b3c2e64ab5e58e04615f8c788099',
       symbol: 'MLBCB',
       name: 'MLB Champions'
     },
     {
       contract: '0x67cbbb366a51fff9ad869d027e496ba49f5f6d55',
       symbol: 'CSPL',
       name: 'CryptoSpells'
     },
　　　{
       contract: '0x4d3814D4DA8083b41861dEC2F45B4840e8b72d68',
       symbol: 'CSCNFT',
       name: 'CSCNFTFactory'
     },
     {
       contract: '0x677d8fe828fd7143ff3cee5883b7fc81e7c2de60',
       symbol: 'BAE',
       name: 'BlockchainArtExchange'
     },
}

```

rinkeby

You can mint sample assets using mintBadge of function free [here](https://rinkeby.etherscan.io/dapp/0x84f6261350151dc9cbf5b33c5354fe9a82166e26#writeContract).

```list.ts
 {
    {
      contract: '0x84f6261350151dc9cbf5b33c5354fe9a82166e26',
      symbol: 'BBB',
      name: 'BlockBaseBadge'
    },
 }
```

# Royalty
If you want to pay a part of the commission to the administration or developer, please use the following address.
If you want to add a royalty list, please contact us via [Discord](https://discordapp.com/invite/tdTegPC).
```royalty.ts
 {
    {
      contract: '0x764Fe0b6dF8575b30bCfd0c9Bb2A7ADb390b5359',
      name: 'Satellites'
    },
    {
      contract: '0x070c22f0887bd1836A1E7C9ae0cd88108e0ECB19',
      name: 'MyCryptoHeroes'
    },
 }
```
