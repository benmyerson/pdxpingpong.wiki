The Parse app computes player ratings using a form of the [Elo rating system](https://en.wikipedia.org/wiki/Elo_rating_system).

#### Provisional players

All players begin with a rating of 1200. Each player's first 6 games are considered provisional. During the provisional period, a player's rating is determined by the average of their opponents' ratings, + 400 for each win and - 400 for each loss.

#### Elo ratings

After the provisional period, player ratings are determined using an Elo-style method. Suppose the player's rating is R and the opponent's rating is R<sub>opp</sub>. If each loss counts as 0 points and each win counts as 1 point, the player's expected (average) score &lt;S&gt; for the game is

&lt;S&gt; = 1 / ( 1 + 10<sup>(R<sub>opp</sub> - R)/400</sup> )

Since b = e<sup>ln b</sup>, b<sup>x</sup> = e<sup>x ln b</sup>, and in the code, this is computed as

&lt;S&gt; = 1 / ( 1 + exp(q(R<sub>opp</sub> - R)))

where q = ln 10/400. This number satisfies 0 < &lt;S&gt; < 1.

The actual result S is a win (1 point) or a loss (0 points).

The change in the player's rating is:

ΔR = K  (S - &lt;S&gt;)

where K is an arbitrary constant called the "K factor." Currently, a K factor of 32 is used by default. If either player in a game is provisional, a K factor of 24 is used instead. The K factor is recorded in Parse with each Game object. It will likely vary in the future.

Since 0 < &lt;S&gt; < 1 and S is either 0 or 1, ΔR can never be 0. A win always results in an increase (positive ΔR), and a loss always results in a decrease in the player's rating. The other party always loses or gains the same amount, respectively (unless they are provisional). K is the largest number of points it is possible to win in a single game, in the case of a heavy upset (where the victor is much, much lower rated than the loser). When two players who are equally rated play, they each gain or lose K/2 points.