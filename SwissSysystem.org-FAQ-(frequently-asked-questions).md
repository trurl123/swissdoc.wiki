FAQ for https://swisssystem.org 

## What is K-Factor?
K-Factor used in [ELO rating system](https://en.wikipedia.org/wiki/Elo_rating_system). 
Default value of K-Factor is 20 for rating below 2400 and 10 otherwise.

## What is Buc1 and BucT
- Buc1 = Buchholz Cut 1
- BucT = Buchholz (Buchholz Total)

See also
- [Tie breaking in Swiss-system tournaments](https://en.wikipedia.org/wiki/Tie-breaking_in_Swiss-system_tournaments)
- [FIDE (Dutch) System](https://handbook.fide.com/chapter/C0403)
- [How is Buchholz score calculated in a Swiss tournament?](https://chess.stackexchange.com/questions/24915/how-is-buchholz-score-calculated-in-a-swiss-tournament)

## What is DE?
DE = direct encounter. Calculated if two players have the same points and meets with each other.
**Calculation algorithm**
DE calculated for each group of players with the same points value. If somebody was not played with everybody in a group then direct encounter is not calculated. DE is a sum of the player points of games with other players in a group.

## What's the default priority of the tie-breaking for swiss system?
1. DE
2. Buc1
3. BucT

Also you can change the priority by yourself.

## The meaning of values at the standings page 
- BYE - player did not played
- +b16 - First symbol is a game result, B-color, 16-number of the opponent
  - Game results: winning: +, defeat: -, draw: =
  - Colors: W-white, B-black

## What is 1F-0 or 0F-0F in the game result?
F means forfeit. 
- 1F-0 means that white considered to be a winner, for example, if black was late to the game. 
- 0F-0F is the same, but for both. The game did not happen, or the players failed to report the result to the judge, or there was no game for some other reason.

## Why the same player have a BYE twice in a tournament?
This happens sometime, but I could not change [pairing engine](http://www.rrweb.org/javafo/JaVaFo.htm). It's external and too complex. This engine is also used in other applications. E.g. vegachess. I suppose that some rules become more important than double bye. Now there is an option to avoid this.

## What's the best round count for swiss system?

Player count | Round count | Game count
-- | -- | --
7—8 | 5 | 20
9—16 | 6 | 40
17—32 | 7 | 80
33—64 | 8 | 160
65—128 | 9 | 320
129—256 | 10 | 640
257—512 | 11 | 1280
513—1024 | 12 | 2560
1025—2048 | 13 | 5120
2049—4096 | 14 | 10240
4097—8192 | 15 | 20480

## Is it possible to add pairs manually?
Switch on "Allow Dangerous Changes" on the settings page. This allows to edit any round and to add pairs.

## How to add players from external source?
Use button "Create Players By List" at players list. Place player names at separate lines. Use comma and number at the end of line to fill in rating value.

## What's the maximum player count?
500 for swiss system and 20 for round robin.

## How to allow players to join tournament by themselves?
- Turn on option "Allow Players To Join" at the settings page.
- Player should register as a user at the site.
- Tournament should not be started. 
- User should click "Join" button at the upper right corner at the tournament.

## How to allow players to change theirs game results?
- Turn on option "Allow Players To Change Theirs Result" at the settings page.
- Player should register as a user at the site.
- User email should be equal to player email that registered at the tournament.
- The user is allowed to change only the games he participated in.

## How to exclude a player from the pairing?
Set the disabled option for the player.

## There is a limitation for player count. How to get more?
Here is pricing plans. https://swisssystem.org/pricing
You can buy pricing plan to allow more players.

## What to do if the payment is impossible due to some reasons?
You can use cryptocurrency for the payment.
- Buy TONs. You can use [a wallet bot](https://t.me/wallet) or [a tonkeeper](https://tonkeeper.com/)
- Send TONs to the TON address `UQCmgq_jo0AujCUhW_f3OM3JK_YKzlys01ZQK8MC_w0rnys8`
- Write a message with the required information: email used on the site, price plan and period. Use [Telegram](https://t.me/trurl123) or [email](mailto:swiss.system@yandex.ru?subject=payment)
- Payment will be confirmed.
- If you are in a hurry, you can ask to register the payment in advance before sending the TONs.

## There is an error while generation next round. What to do?
The tournament has a small number of players. If there are fewer than ten participants, it is advisable to use a round-robin format. 
