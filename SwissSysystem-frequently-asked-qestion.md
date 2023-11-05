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

## What's the priority of the tie-breaking
1. DE
2. Buc1
3. BucT

## The meaning of values at the standings page 
- BYE - player did not played
- +b16 - First symbol is a game result, B-color, 16-number of opponent
  - Game results: winning: +, defeat: -, draw: =
  - Colors: W-white, B-black

## What is 1F-0 or 0F-0F in the game result?
F means forfeit. 
- 1F-0 means that white considered to be a winner, for example, if black was late to the game. 
- 0F-0F is the same, but for both. The game did not happen, or the players failed to report the result to the judge, or there was no game for some other reason.

