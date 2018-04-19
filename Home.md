Welcome to wiki for the [Gnosis](https://gnosis.pm) Management Interface!

This is the generic configurable version of the Gnosis Prediction Market Trading Interface. It can be configured to suit different kinds of prediction market versions. (e.g. Tournaments and Trading Interfaces)

These configuration settings can be found and modified in `/config`. They are structured for different environments, in our case, these are `development`, `staging`, `production` and the same 3 for our Gnosis Olympia Tournament, inside `/config/olympia`. Feel free to take a look

## Tournaments
Gnosis Tournaments (namely Olympia) work by allowing users to buy and sell using custom ERC20 Tokens that can be minted by yourself or a third party and be given away at specified intervals, to allow for prediction market interaction, without the fear of any financial risk but within a controlled manner. 

Previous Gnosis tournaments also included special functionality, which we added for Gnosis Apollo aswell, to allow developers and tournament operators to define how they want the tournament to function.

The tournament requires certain configurations, see those here: [[Tournament-Mode]]

## Trading Interface
The Trading Interface implements only basic features and little to no gamification, for our generic mainnet trading interface on various topics of prediction markets. You can use this interface to your liking aswell, if you prefer an interface without gamification.

The trading interface is intended to use with certain configuration variables, see those here: [[Trading-Interface-Mode]]
