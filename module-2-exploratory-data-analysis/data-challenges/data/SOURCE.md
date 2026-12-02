# Data Challenge data: sources and licenses

Every file here is real public data. Two MoMA files were split from one real
download and lightly reformatted for a cleaning exercise; that change is
described below and disclosed to Fellows.

| File | Rows | Source | License | Changes |
|---|---|---|---|---|
| `recent_grads.csv` | 173 majors | FiveThirtyEight, [college-majors](https://github.com/fivethirtyeight/data/tree/master/college-majors) (American Community Survey 2010-2012, recent graduates under 28) | CC BY 4.0 | None |
| `seattle_weather.csv` | 365 days | FiveThirtyEight, [us-weather-history](https://github.com/fivethirtyeight/data/tree/master/us-weather-history), `KSEA.csv` (Seattle-Tacoma airport, July 2014 to June 2015) | CC BY 4.0 | Renamed from `KSEA.csv` |
| `airline_safety.csv` | 56 airlines | FiveThirtyEight, [airline-safety](https://github.com/fivethirtyeight/data/tree/master/airline-safety) (Aviation Safety Network, 1985-2014) | CC BY 4.0 | None |
| `us_births_2000_2014.csv` | 5,479 days | FiveThirtyEight, [births](https://github.com/fivethirtyeight/data/tree/master/births) (Social Security Administration) | CC BY 4.0 | Renamed from `US_births_2000-2014_SSA.csv` |
| `moma_artists_export_a.csv` | 260 artists | The Museum of Modern Art, [collection](https://github.com/MuseumofModernArt/collection), `Artists.csv` | CC0 (public domain); MoMA asks for attribution, given here | 400 real rows sampled (seed 17, including 12 names shared by more than one artist); columns kept: ConstituentID, DisplayName, ArtistBio, Nationality, BeginDate, EndDate. Gender, Wiki QID and ULAN dropped. Rows 1-260 of the sample. |
| `moma_artists_export_b.csv` | 200 artists | Same sample, rows 201-400 (60 artists overlap with export A) | CC0 | To mimic an older export system: BeginDate and EndDate stored as text with `n.d.` for unknown (MoMA's own file uses `0`); 35% of Nationality values lowercased with spaces around them. |

The Gender column is deliberately left out of the MoMA files. Its values are
self-described identities, and "cleaning" them into fewer categories would
teach the wrong lesson.
