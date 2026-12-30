# College Conference Weighted wrc+
Lucas Andrasak

## Introduction:

Weighted Runs Created, otherwise commonly abbreviated as wRC, is a
common baseball sabermetric that puts different weights on different
parts of baseball offense, which gives a better idea of how many runs a
hitter is directly contributing to their team. To be able to directly
see how much better (or worse) a hitter is when it comes to producing
runs for their team, sabermetricians created wRC+. This is a scaled
statistic that starts at 100 (league average), and compares how much
better or worse you are at producing runs than the average hitter. If
your wRC+ is a 110, you are 10% better than the average hitter.
Inversely, if you are at a 90 wRC+, you are 10% worse than the average
hitter. As sabermetrics have continued implementing their influence on
the league, wRC+ has become the statistic most commonly used for
hitters.

In MLB, it is very easy to get access to hitter wRC+ numbers on websites
like Fangraphs or Baseball Savant. For college hitters, there really
isn’t that easy of a way to acquire accurate wRC+ statistics for
players. That is why in this project, I am going to look to create and
calculate a wRC+ statistic for each qualified college baseball hitter
from this past season (2026).

With the MLB, they add in some controls to the data to help balance it
out. The most common of these controls is a metric that controls for the
stadium someone plays in. This helps balance out differences that can
occur from someone playing in Colorado at Coors field, the best hitters
park in the league, to T-Mobile Park in Seattle, the worst hitters park.
With college baseball, it is a lot harder to acquire information about
the different park factors for each of the 300 or so college baseball
stadiums. That is why in this project, instead of adjusting for stadium
park factors, I will be using conference pitching statistics as the
adjustor.

## Data

The Data from this project was downloaded from Fangraphs. This includes
both the hitting and pitching data. For hitters, we are going to be
looking at just the qualified hitters, since using hitters with only a
few appearances on the year can skew the data and not give accurate
results. For pitchers, we are going to use every pitcher that made an
appearance last year. This is because since we are using conference
statistics as a whole, I want the entirety of the data.

Fangraphs has many advanced statistics already provided, such as FIP for
pitchers, and wOBA and even their own wRC+ for hitters. Since this
project is focusing on how I can build my own wRC+, I am going to
download only the base level statistics for both hitters and pitchers,
and recalculate all of the advanced statistics myself.

## Code

This first cell is just importing pandas and reading in the two datasets
that we are going to use for this project. One is all qualified hitters,
one is every pitcher from the 2026 college baseball season.

``` python
import pandas as pd

batting = pd.read_csv("C:/Users/Lucas/OneDrive/VSCode/baseball/fangraphs-college-batting.csv")
pitching = pd.read_csv("C:/Users/Lucas/OneDrive/VSCode/baseball/fangraphs-college-pitching.csv")
```

``` python
batting.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | Name | Team | Age | G | AB | PA | H | 1B | 2B | 3B | ... | HBP | SF | SH | GDP | SB | CS | AVG | NameASCII | PlayerId | MLBAMID |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 0 | Tanner Mally | WMU | 21.0 | 50 | 195 | 243 | 87 | 73 | 12 | 2 | ... | 23 | 0 | 1 | 0 | 19 | 6 | 0.446154 | Tanner Mally | sa3036924 | 842179.0 |
| 1 | Jack Cannon | LEM | 21.0 | 47 | 196 | 225 | 86 | 56 | 19 | 1 | ... | 2 | 1 | 1 | 2 | 51 | 4 | 0.438776 | Jack Cannon | sa3028366 | NaN |
| 2 | Jarren Advincula | GT | 21.0 | 61 | 256 | 300 | 111 | 83 | 16 | 2 | ... | 9 | 3 | 2 | 3 | 16 | 2 | 0.433594 | Jarren Advincula | sa3025789 | 814181.0 |
| 3 | Michael Rodriguez | BCU | 20.0 | 54 | 154 | 218 | 65 | 49 | 11 | 3 | ... | 20 | 2 | 2 | 2 | 18 | 6 | 0.422078 | Michael Rodriguez | sa3041003 | NaN |
| 4 | KJ White | SOU | 21.0 | 49 | 190 | 225 | 80 | 71 | 7 | 1 | ... | 7 | 3 | 5 | 0 | 32 | 8 | 0.421053 | KJ White | sa3045121 | NaN |

<p>5 rows × 25 columns</p>
</div>

``` python
pitching.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | Name | Team | Age | W | L | ERA | G | GS | CG | ShO | ... | ER | HR | BB | HBP | WP | BK | SO | NameASCII | PlayerId | MLBAMID |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 0 | Mason Edwards | USC | 20.0 | 8 | 0 | 2.069686 | 17 | 17 | 0 | 0 | ... | 22 | 3 | 47 | 5 | 9 | 1 | 169 | Mason Edwards | sa3030819 | 821973.0 |
| 1 | Ethan Lund | OKST | 20.0 | 5 | 3 | 5.335968 | 17 | 16 | 1 | 0 | ... | 50 | 11 | 53 | 2 | 11 | 0 | 137 | Ethan Lund | sa3059870 | NaN |
| 2 | Dylan Volantis | TEX | 20.0 | 10 | 2 | 2.084211 | 17 | 16 | 0 | 0 | ... | 22 | 3 | 28 | 11 | 13 | 0 | 135 | Dylan Volantis | sa3060847 | NaN |
| 3 | Tomas Valincius | MSST | 20.0 | 11 | 2 | 3.501707 | 17 | 17 | 0 | 0 | ... | 38 | 15 | 20 | 6 | 3 | 0 | 134 | Tomas Valincius | sa3060815 | NaN |
| 4 | Cole Carlon | ASU | 21.0 | 5 | 2 | 3.872510 | 16 | 16 | 0 | 0 | ... | 36 | 14 | 31 | 4 | 3 | 1 | 133 | Cole Carlon | sa3028440 | 814817.0 |

<p>5 rows × 25 columns</p>
</div>

Since we are going to be weighting a players wRC+ based on their
conference, we need to assign the conference to each row in the dataset.
There really wasn’t any pretty way for me to do this. I ended up making
a dictionary, where each key is a different conference, and each value
is a list that has all the teams that fall under that conference.

I was a little stumped on how I could get this back out to each row
(loops didn’t work which was why I went with a dictionary), and I saw
that I could make a simple function that simply finds what list a team
is in, and prints out the assigned key, which is the conference name.
Then, I used the map function to apply it to each row in both datasets.
Now each hitter and pitcher has their teams conference in the dataset.

``` python
conferences = {
    'America East Conference': ['ALB', 'BING', 'BRY', 'ME', 'NJIT', 'UMBC', 'UML'],
    'American Athletic Conference': ['CLT', 'ECU', 'FAU', 'MEM', 'RICE', 'TULN', 'UAB', 'USF', 'UTSA', 'WICH'],
    'Big10': ['ILL', 'IU', 'IOWA', 'USC', 'ORE', 'NEB', 'MICH', 'OSU', 'WASH', 'UCLA', 'MSU', 'RUTG', 'MD', 'PSU', 'PUR', 'MINN', 'WASH', 'NU'],
    'Atlantic 10': ['DAV', 'DAY', 'FOR', 'GMU', 'GW', 'JOES', 'LAS', 'RICH', 'SBU', 'SLU', 'URI', 'VCU'],
    'ACC': ['BC', 'CAL', 'CLEM', 'DUKE', 'FSU', 'GT', 'LOU', 'MIA', 'NCSU', 'ND', 'PITT', 'STAN', 'UNC', 'UVA', 'VT', 'WAKE'],
    'Atlantic Sun': ['APSU', 'BELL', 'CARK', 'EKU', 'FGCU', 'JAX', 'LIP', 'QUC', 'STET', 'UNA', 'UNF', 'WES'],
    'Big12': ['ARIZ', 'ASU', 'BAY', 'BYU', 'CIN', 'HOU', 'KSU', 'KU', 'OKST', 'TCU', 'TTU', 'UCF', 'UTAH', 'WVU'],
    'Big East':['BUT', 'CONN', 'CREI', 'GTWN', 'HALL', 'SJU', 'VILL', 'XAV'],
    'Big South': ['CHSO', 'GWEB', 'HPU', 'LONG', 'PRES', 'RAD', 'UNCA', 'UPST', 'WIN'],
    'Big West': ['CP', 'CSUB', 'CSUF', 'CSUN', 'HAW', 'LBSU', 'UCD', 'UCI', 'UCR', 'UCSB', 'UCSD'],
    'Colonial Athletic Conference': ['CAM', 'COFC', 'ELON', 'HOF', 'MONM', 'NCAT', 'NE', 'STBK', 'TOW', 'UNCW', 'W&M'],
    'Conference USA': ['DBU', 'DEL', 'JVST', 'FIU', 'KENN', 'LIB', 'LT', 'MOST', 'MTSU', 'NMSU', 'SHSU', 'WKU'],
    'Horizon League': ['MILW', 'NKU', 'OAK', 'WRST', 'YSU'],
    'Ivy': ['BRWN', 'COLU', 'COR', 'DART', 'HARV', 'PENN', 'PRIN', 'YALE'],
    'Metro Atlantic Athletic Conference': ['CAN', 'FAIR', 'IONA', 'MAN', 'MRMK', 'MSM', 'NIA', 'QUIN', 'RID', 'SHU', 'SPU'],
    'MAC': ['AKR', 'BALL', 'BGSU', 'CMU', 'EMU', 'KENT', 'M-OH', 'MASS', 'NIU', 'OHIO', 'TOL', 'WMU'],
    'Missouri Valley Conference': ['BEL', 'BRAD', 'EVAN', 'ILST', 'INST', 'MUR', 'SIU', 'UIC', 'VAL'],
    'Mountain West': ['AFA', 'FRES', 'GCU', 'NEV', 'SDSU', 'SJSU', 'UNLV', 'UNM', 'WSU'],
    'Northeast Conference': ['CCSU', 'COPP', 'DSU', 'FDU', 'LEM', 'LIU', 'MERC', 'NORF', 'STO', 'UMES', 'UNH', 'WAG'],
    'Ohio Valley Conference': ['EIU', 'LIN', 'LR', 'MORE', 'SEMO', 'SIUE', 'TNTC', 'USI', 'UTM', 'WIU'],
    'Patriot League': ['ARMY', 'BUCK', 'HC', 'LAF', 'LEH', 'NAVY'],
    'SEC': ['ALA', 'ARK', 'AUB', 'FLA', 'LSU', 'MISS', 'MIZ', 'MSST', 'OU', 'SC', 'TA&M', 'TENN', 'TEX', 'UGA', 'UK', 'VAN'],
    'Southern Conference': ['CIT', 'ETSU', 'MER', 'SAM', 'UNCG', 'VMI', 'WCU', 'WOF'],
    'Southland Conference': ['AMCC', 'HCU', 'LAM', 'MCN', 'NICH', 'NWST', 'RGV', 'SELA', 'SFA', 'UIW', 'UNO'],
    'Southwestern Athletic Conference': ['AAMU', 'ALCN', 'ALST', 'BCU', 'FAMU', 'GRAM', 'JKST', 'MVSU', 'SOU', 'TXSO', 'PV', 'UAPB'],
    'Sun Belt': ['APP', 'ARST', 'CCU', 'GASO', 'GAST', 'JMU', 'MRSH', 'ODU', 'TROY', 'TXST', 'UL', 'ULM', 'USA', 'USM'],
    'The Summit League': ['NDSU', 'OMA', 'ORU', 'SDST', 'STMN', 'UNCO'],
    'West Coast Conference': ['GONZ', 'LMU', 'PAC', 'PEPP', 'PORT', 'SCU', 'SEA', 'SF', 'SMC', 'USD'],
    'Western Athletic Conference': ['ACU', 'CBU', 'SAC', 'TAR', 'UTA', 'UTU', 'UVU']
}

def conference_scraper(team):
    for conference, teams in conferences.items():
        if team in teams:
            return conference
    return 'Independent'

pitching['Conference'] = pitching['Team'].map(conference_scraper)
batting['Conference'] = batting['Team'].map(conference_scraper)
```

Now that I have all of the conference statistics mapped out, I moved
towards getting the conference pitching metrics ready. The first thing I
did was create a very long named aggregation function that took all of
the counting statistics for each pitcher and summed them up by
conference.

``` python
pitching_conference = pitching.groupby('Conference').agg(
    hits = ('H', 'sum'),
    batters_faced = ('TBF', 'sum'),
    innings_pitched = ('IP', 'sum'),
    earned_runs = ('ER', 'sum'),
    homeruns = ('HR', 'sum'),
    walks = ('BB', 'sum'),
    hit_by_pitches = ('HBP', 'sum'),
    strikeouts = ('SO', 'sum')
)
```

From there, I started calculating more metrical statistics from there.
Not all of these were necessarily needed when creating the pitching
factor, but when going through this I thought it would be pleasent to
make them regardless. The most important variable here is FIP, or
Fielding Independent Pitching. FIP essentially measures how good a
pitcher is at controlling the outcomes that they are solely in control
of, which are strikeouts, walks, and homeruns allowed. I calculated two
different FIP statistics, one that is grouped by the conference and used
in the conference dataset, and one general one that is taking the
average FIP of all pitchers. This is because FIP is going to be used as
the control for conferences. I divided each conferences FIP by the
normal FIP to get the pitching factor. If the conference FIP is better
than the average FIP, player wRC+ will be adjusted higher, and vice
versa for hitters who play in conferences with worse pitching.

``` python
pitching_conference['ERA'] = ((pitching_conference['earned_runs'] / pitching_conference['innings_pitched']) * 10).round(2)
pitching_conference['K/9'] = ((pitching_conference['strikeouts'] * 9) / pitching_conference['innings_pitched']).round(2)
pitching_conference['BB/9'] = ((pitching_conference['walks'] * 9) / pitching_conference['innings_pitched']).round(2)
pitching_conference['BAA'] = (pitching_conference['hits'] / pitching_conference['batters_faced']).round(3)
pitching_conference['WHIP'] = ((pitching_conference['hits'] + pitching_conference['walks']) / pitching_conference['innings_pitched']).round(2)
pitching_conference['K/BB'] = (pitching_conference['strikeouts'] / pitching_conference['walks']).round(2)
pitching_conference['FIP'] = (((13 * pitching_conference['homeruns'] + 3 * (pitching_conference['walks'] + pitching_conference['hit_by_pitches']) - 2 * pitching_conference['strikeouts']) / pitching_conference['innings_pitched']) + 3.10).round(2)

FIP = (((13 * pitching_conference['homeruns'].mean() + 3 * (pitching_conference['walks'].mean() + pitching_conference['hit_by_pitches'].mean()) - 2 * pitching_conference['strikeouts'].mean()) / pitching_conference['innings_pitched'].mean()) + 3.10).round(2)

pitching_conference['pitching_factor'] = pitching_conference['FIP'] / FIP
```

I now have everything that I need for the pitching conferences, and turn
towards looking at hitters. I first needed to calculate wOBA, or
weighted on base average. With normal on base percentage, everything
from a walk up to a homerun is weighted the same, even though they have
very different values in how much they actually produce. wOBA controls
for that by assigning each different way of reaching first base a
different numerical value. The formulas for wRC uses wOBA as opposed to
OBP, so we have to calculate it here. It is worth noting that normally
in the wOBA formula, you subtract intentional walks out of the
denominator. This dataset doesn’t have any columns for intentional
walks, and I know that intentional walks aren’t a huge part of college
baseball anyways, so I thought it would be manageable to not include it
in our formula.

I then turned to the wRC formula. This will show us exactly how many
runs each player is contributing to their team’s offense. 1.277 is an
artificial scaler in here. MLB uses it in their wRC formula, so I decide
to use it here as well (more on this later in the project).

``` python
batting['wOBA'] = (
    ((0.69 * batting['BB']) + (0.72 * batting['HBP']) + (.89 * batting['1B'])
    + (1.27 * batting['2B']) + (1.62 * batting['3B']) + (2.10 * batting['HR']))
    / ((batting['AB'] + batting['BB'] + batting['SF'] + batting['HBP']))
).round(3)

batting['wrc'] = (((batting['wOBA'] - batting['wOBA'].mean()) / 1.277) * batting['PA']) + ((batting['R'].mean() / batting['PA'].mean()) * batting['PA']).round(1)
```

I merged the hitting dataset with the conference pitching dataset. This
gives us one row for hitter, with the conference pitching factors baked
into it as well.

``` python
batting = pd.merge(left = batting, right = pitching_conference, how = 'inner', on = 'Conference')
```

Now I started calculating the wRC+ statistics. Essentially, the formula
is looking at the players rate of wRC per plate appearance, compared to
it league wide. If a player is creating more runs per plate appearance
than league average, their wRC+ will be over 100. It is the opposite if
they are below.

In the second formula, I added in the control for pitching conference.
In the normal MLB formula, that is where the park factors variable goes,
so I just substituted it for our pitching factor variable.

``` python
batting['wrc+'] = ((batting['wrc']) / batting['PA'] / ((batting['wrc'].mean() / batting['PA'].mean())) * 100).round(2)

batting['wrc+_adjusted'] = ((batting['wrc']) / batting['PA'] / (((batting['wrc'].mean() / batting['PA'].mean())) * batting['pitching_factor']) * 100).round(2)
```

Even though I calculated two wRC+ stats, part of this project was also
to see how my own metrics compare to Fangraphs’ own statistics. To make
this comparison, I downloaded the advanced statistics batting dataset,
which already contained its own wRC+. I merged it with out original
dataframe, and then renamed these variables to be used in the creation
of new dataframe for comparison purposes.

``` python
batting_advanced = pd.read_csv("C:/Users/Lucas/OneDrive/VSCode/baseball/fangraphs-college-batting_advanced.csv")

batting_complete = pd.merge(left = batting, right = batting_advanced, on = 'Name', how = 'inner')
batting_complete['Team'] = batting_complete['Team_x']
batting_complete['wrc+_fangraphs'] = batting_complete['wRC+'].round(2)
```

This is the final dataframe that I am looking to make, that has each
player, their team, their conference, the two wRC+ variables I created
as well as the one from Fangraphs. There are a few interesting notes
here. First of all just looking at the head of the data, the control for
player conference is working as intended. Jarren Advincula, who was
playing in the ACC, saw his wRC+ rise up after it was controlled for.
The other four hitters in the head are playing in conferences with worse
pitching, so we see their wRC+ value go down. Something else that is
interesting to me was how far off my wRC+ numbers were from Fangraphs.
Now after doing some initial digging into it, it appears part of the
reason could be because of the 1.277 number I used earlier when
calculating wRC. The 1.277 is typically used in the MLB, but college
offenses are a lot more extreme, which means that Fangraphs is probably
using a scaler that emphasizes the magnitude of college offense more.

``` python
comparison = batting_complete[['Name', 'Team', 'Conference', 'wrc+', 'wrc+_adjusted', 'wrc+_fangraphs']]
comparison.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | Name | Team | Conference | wrc+ | wrc+\_adjusted | wrc+\_fangraphs |
|----|----|----|----|----|----|----|
| 0 | Tanner Mally | WMU | MAC | 146.47 | 138.60 | 180.83 |
| 1 | Jack Cannon | LEM | Northeast Conference | 161.53 | 130.55 | 187.06 |
| 2 | Jarren Advincula | GT | ACC | 149.66 | 158.67 | 150.31 |
| 3 | Michael Rodriguez | BCU | Southwestern Athletic Conference | 156.09 | 139.91 | 201.00 |
| 4 | KJ White | SOU | Southwestern Athletic Conference | 123.12 | 110.36 | 148.69 |

</div>

## Conclusion

Even though I didn’t necessarily get that close to the Fangraphs wRC+
for every player, I would say that I am pleased with the results of the
project. My general goal was to be see if I can build a wRC+ statistic
for college baseball hitters using conference as a weight on it, and I
was able to do that.

This project has some real world baseball significance as well. In real
world scenarios, teams can use this sort of information when making
decisions on baseball players to take in the draft, especially after my
adjusted measures have been explored.

In the future, I would like to visit this type of project again, where I
am looking at players in between conferences and weighting statistics
between them. I would also in the future like to look at how a player’s
conference affects where they are projected to be drafted.
