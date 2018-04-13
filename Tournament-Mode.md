
## Defining _play money_
```

  "interface": {
    "tournament": true,
    ...
    "tokenContract": "0xa0c107db0e9194c18359d3265289239453b56cf2",
    "tokenIcon": "/assets/img/icons/icon_metamask.svg",
    ...
```

`tokenContract` is the address of the contract you want to use (in this case the Olympia `OLY` token)
`tokenIcon` specifies an icon for the playmoney, shown on the dashboard.

The token has to be ERC20 and on the same network. The token name (or abbreviation, like `OLY`) will be fetched from ethereum.

## Scoreboard customization
```
  "interface": {
    ...
    "showScoreboard": true,
    ...
```
To enable the scoreboard, enable `interface.showScoreboard`

### Badges
```

    "badges": {
      "enabled": true,
      "levels": [
        {
          "icon": "components/Dashboard/Metrics/assets/badges/junior-predictor.svg",
          "rank": "Junior Predictor",
          "minPredictions": 0,
          "maxPredictions": 4
        },
        {
          "icon": "components/Dashboard/Metrics/assets/badges/crystal-gazer.svg",
          "rank": "Crystal Gazer",
          "minPredictions": 5,
          "maxPredictions": 9
        },
        {
          "icon": "components/Dashboard/Metrics/assets/badges/fortune-teller.svg",
          "rank": "Fortune Teller",
          "minPredictions": 10,
          "maxPredictions": 14
        },
        {
          "icon": "components/Dashboard/Metrics/assets/badges/clairvoyant.svg",
          "rank": "Clairvoyant",
          "minPredictions": 15,
          "maxPredictions": 19
        },
        {
          "icon": "components/Dashboard/Metrics/assets/badges/psychic.svg",
          "rank": "Psychic",
          "minPredictions": 20
        }
      ]
    }
```
Badges are shown in the Header to indicate a users rank, based on market participation. Currently, only based on the number of predictions (bought outcomeTokens) via GnosisDB.

![This is how badges are shown](https://i.imgur.com/K0wpWfj.png)

Badges can be enabled with the `badges.enabled` key and configured in `badges.levels` like this:
```
{
  "icon": "assets/ImageToShowForThisRank.svg",
  "rank": "A Name For The Rank",
  "minPredictions": 0,
  "maxPredictions": 5,
}
```
This will show a badge with users with 0 to 5 predictions. When you define the highest rank, leave out the `maxPredictions` key, to indicate that the badge will remain even if the user made 100 predictions more.

### Rewards / Reward Claiming
```
    "rewards": {
      "enabled": true,
      "rewardToken": {
        "symbol": "GNO",
        "contractAddress": "0xcb0f084504c4d47e47b41d610792c8401ef79e18",
        "network": "rinkeby"
      },
      "levels": [
        { "value": 5, "minRank": 1, "maxRank": 1 },
        { "value": 4, "minRank": 2, "maxRank": 2 },
        { "value": 3, "minRank": 3, "maxRank": 3 },
        { "value": 2, "minRank": 4, "maxRank": 4 },
        { "value": 1, "minRank": 5, "maxRank": 5 },
        { "value": 0.9, "minRank": 6, "maxRank": 7 },
        { "value": 0.8, "minRank": 8, "maxRank": 9 },
        { "value": 0.7, "minRank": 10, "maxRank": 11 },
        { "value": 0.6, "minRank": 12, "maxRank": 13 },
        { "value": 0.5, "minRank": 14, "maxRank": 15 },
        { "value": 0.4, "minRank": 16, "maxRank": 17 },
        { "value": 0.3, "minRank": 18, "maxRank": 19 },
        { "value": 0.2, "minRank": 19, "maxRank": 34 },
        { "value": 0.1, "minRank": 34, "maxRank": 100 }
      ]
    },
```

To enable the reward system, enable `rewards.enabled`, this will show a reward-claim element, as soon as the reward claiming started
```
{
  "claimRewards": {
    "enabled": true,
    "claimStart": "2018-06-01 12:00:00"
  }
}
```
As soon as the `claimStart` time is reached, the element will show for all users. _Please make sure your reward contract is the same, to avoid premature rewardClaim or, if the time is too late, failing transactions!_

The reward system is configured like this:
```
    "rewards": {
      "enabled": true,
      "rewardToken": {
        "symbol": "GNO",
        "contractAddress": "0xcb0f084504c4d47e47b41d610792c8401ef79e18",
        "network": "rinkeby"
      },
      "levels": [
        { "value": 5, "minRank": 1, "maxRank": 1 },
        { "value": 4, "minRank": 2, "maxRank": 2 },
        { "value": 3, "minRank": 3, "maxRank": 3 },
        { "value": 2, "minRank": 4, "maxRank": 4 },
        { "value": 1, "minRank": 5, "maxRank": 5 },
        { "value": 0.9, "minRank": 6, "maxRank": 7 },
        { "value": 0.8, "minRank": 8, "maxRank": 9 },
        { "value": 0.7, "minRank": 10, "maxRank": 11 },
        { "value": 0.6, "minRank": 12, "maxRank": 13 },
        { "value": 0.5, "minRank": 14, "maxRank": 15 },
        { "value": 0.4, "minRank": 16, "maxRank": 17 },
        { "value": 0.3, "minRank": 18, "maxRank": 19 },
        { "value": 0.2, "minRank": 19, "maxRank": 34 },
        { "value": 0.1, "minRank": 34, "maxRank": 100 }
      ]
    },
```
`rewards.enabled` enabled/disables the reward system
`rewards.rewardToken.symbol` Symbol to display next to the rewards, e.g. (5 GNO)
`rewards.rewardToken.contractAddress` Address of the contract that will be used as reward tokens
`rewards.rewardToken.network` Target network on which the user will get their reward tokens (`rinkeby`, `kovan`, `ropsten`, `mainnet`)

As for the individual reward levels: `rewards.levels`:
```
{ "value": 150, "minRank": 1, "maxRank": 1 }
{ "value": 100, "minRank": 2, "maxRank": 100 }
```
Would give the number one player 150 rewardTokens and everyone else up until rank 100, 100 rewardTokens. If you don't set a `maxRank`, everyone below the `minRank` will also be eligible for the reward. 

## Gameguide
## TermsOfUse