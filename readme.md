# Is Catholic Mass Attendance Really Falling?
Ely McRae

## Introduction

I am doing this project because I am a serious, practicing Catholic, and
I am interested in data on the state of the Church, both by itself and
in relation to other religions. I want to understand where the Church
stands today. I also hope to draw some conclusions about what I can do
for it and to better understand the people in my own life.

A common claim is that Catholics do not go to Mass like they used to.
The question for this project is: is Catholic Mass attendance really
falling, and why?

A drop could come from a few different places, so I check them one at a
time:

1.  Are there just fewer Catholics?
2.  Are Catholics going to Mass less?
3.  Is it only Catholics, or is everyone going less?
4.  Is it each new generation?
5.  Are people leaving the Church?
6.  Do the ones who stopped going still pray?

At the end, I use a model to test what I found.

## Data

The data comes from the General Social Survey (GSS), which NORC at the
University of Chicago has run since 1972. Each row is one person in one
survey year, and each survey is a new group of people.

The full file has 75,699 people and 6,943 columns. I only load the seven
I need:

- `year`: survey year
- `relig`: religion now
- `relig16`: religion the person was raised in
- `attend`: how often they attend religious services
- `pray`: how often they pray
- `age`: age
- `cohort`: year of birth

The file is too big for GitHub. You can download it from the [GSS
website](https://gss.norc.org/get-the-data/stata.html) (the 1972-2024
cumulative Stata file) and unzip it in this folder.

Let’s load the data and look at the first few rows.

``` python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Load only the columns I need
gss = pd.read_stata('GSS_stata/gss7224_r3a.dta', columns=['year', 'relig', 'relig16', 'attend', 'pray', 'age', 'cohort'])

# Look at the first rows
print(gss.head())
```

       year       relig relig16                      attend pray   age  cohort
    0  1972      jewish     NaN  about once or twice a year  NaN  23.0  1949.0
    1  1972    catholic     NaN                  every week  NaN  70.0  1902.0
    2  1972  protestant     NaN          about once a month  NaN  48.0  1924.0
    3  1972       other     NaN                       never  NaN  27.0  1945.0
    4  1972  protestant     NaN                       never  NaN  61.0  1911.0

## Cleaning

Every column loads as a category, even the numbers, so I fix that first.
`year` just needs to be a number.

``` python
# Make year a number
gss['year'] = gss['year'].astype(int)
```

`age` stores anyone 89 or older as the text “89 or older,” so I remove
the words and treat them as 89. `cohort` (birth year) just needs to be a
number.

``` python
# Fix age
gss['age'] = gss['age'].astype(str).str.replace(' or older', '').astype(float)

# Make birth year a number
gss['cohort'] = gss['cohort'].astype(float)
```

I drop anyone missing religion, attendance, age, or birth year. Then I
make religion text and birth year a whole number.

``` python
# Drop missing rows
gss = gss.dropna(subset=['relig', 'attend', 'age', 'cohort'])

# Make religion text
gss['relig'] = gss['relig'].astype(str)

# Make birth year a whole number
gss['cohort'] = gss['cohort'].astype(int)

# Check rows and columns
gss.shape
```

    (73943, 7)

That leaves 73,943 people, which means 1,756 were dropped.

`attend` is words, not numbers. Let’s see how many people gave each
answer.

``` python
# Count each answer
gss['attend'].value_counts()
```

    attend
    never                         14607
    every week                    13946
    about once or twice a year     9671
    several times a year           8978
    2-3 times a month              6257
    less than once a year          6084
    several times a week           5307
    about once a month             4947
    nearly every week              4146
    Name: count, dtype: int64

I make a `weekly` column that is True for “every week” or “several times
a week.” For a Catholic, that is keeping the Sunday obligation, so
“nearly every week” does not count. From here on, weekly means at least
weekly.

``` python
# Make weekly column
gss['weekly'] = gss['attend'].isin(['every week', 'several times a week'])
```

Last, I make two columns for grouping: the decade of the survey and the
decade the person was born.

``` python
# Make decade column
gss['decade'] = gss['year'] // 10 * 10

# Make birth decade column
gss['birth_decade'] = gss['cohort'] // 10 * 10
```

## Are There Just Fewer Catholics?

Let’s start with the simplest explanation. Maybe Mass looks emptier
because there are fewer Catholics.

``` python
# Make catholic column
gss['catholic'] = gss['relig'] == 'catholic'

# Share Catholic by decade
gss.groupby('decade')['catholic'].mean()
```

    decade
    1970    0.253720
    1980    0.247854
    1990    0.247360
    2000    0.242280
    2010    0.228191
    2020    0.208573
    Name: catholic, dtype: float64

There are slightly fewer. About 25% of Americans were Catholic in the
1970s and about 21% in the 2020s, with most of the drop after 2010. Next
I look only at people who still call themselves Catholic.

## Are Catholics Going to Mass Less?

I keep only Catholics, find the weekly rate for each year, and pull out
the highest and lowest years.

``` python
# Keep Catholics
catholics = gss[gss['relig'] == 'catholic']

# Weekly rate by year
by_year = catholics.groupby('year')['weekly'].mean().reset_index()

# Highest year
print(by_year[by_year['weekly'] == by_year['weekly'].max()])
```

       year   weekly
    0  1972  0.54878

``` python
# Lowest year
print(by_year[by_year['weekly'] == by_year['weekly'].min()])
```

        year    weekly
    33  2022  0.164326

The highest year is 1972, at 55%. The lowest is 2022, at 16%. Let’s plot
every year.

``` python
# Plot weekly rate by year
sns.lineplot(data=by_year, x='year', y='weekly')

plt.title('Share of Catholics Attending at Least Weekly')

plt.show()
```

![](readme_files/figure-commonmark/cell-12-output-1.png)

1972 sits well above the years after it, so I group by decade to even
out the jumps.

``` python
# Weekly rate by decade
catholics.groupby('decade')['weekly'].mean()
```

    decade
    1970    0.436683
    1980    0.382370
    1990    0.312304
    2000    0.277372
    2010    0.240678
    2020    0.185062
    Name: weekly, dtype: float64

In the 1970s, 44% of Catholics went at least weekly. Now it is 19%, and
the rate dropped in every decade. Attendance really is falling.

## Is It Only Catholics?

I compare Catholics with Protestants and Jews. Let’s start with the
overall weekly rate across all years.

``` python
# Keep three religions
three = gss[gss['relig'].isin(['catholic', 'protestant', 'jewish'])]

# Weekly rate by religion
three.groupby('relig')['weekly'].mean()
```

    relig
    catholic      0.312062
    jewish        0.091476
    protestant    0.308955
    Name: weekly, dtype: float64

Over the whole fifty years, Catholics (31%) and Protestants (31%) look
the same. That average hides what happened over time, so I plot each
religion by year.

``` python
# Weekly rate by year and religion
by_relig = three.groupby(['year', 'relig'])['weekly'].mean().reset_index()

# Plot with color by religion
sns.lineplot(data=by_relig, x='year', y='weekly', hue='relig')

plt.title('Share Attending at Least Weekly, by Religion')

plt.show()
```

![](readme_files/figure-commonmark/cell-15-output-1.png)

The Protestant line ends about where it started. The Catholic line
starts above it and ends below it. The Jewish line jumps around because
there are only about 40 Jewish respondents a year.

To see exactly when the lines cross, I reshape the data so that each
religion is its own column, and then I subtract.

``` python
# One row per year, one column per religion
wide = by_relig.pivot(index='year', columns='relig', values='weekly').reset_index()

# Remove leftover column label
wide.columns.name = None

# Gap between Catholic and Protestant
wide['gap'] = wide['catholic'] - wide['protestant']

# First years Protestants were ahead
print(wide[wide['gap'] < 0].head())
```

        year  catholic    jewish  protestant       gap
    20  1996  0.279586  0.090909    0.293458 -0.013872
    21  1998  0.265335  0.140000    0.312834 -0.047499
    23  2002  0.269865  0.041667    0.297316 -0.027451
    24  2004  0.297710  0.055556    0.331529 -0.033819
    25  2006  0.258559  0.118421    0.351468 -0.092909

Catholics were ahead of Protestants every year until 1996. Since 2002,
Protestants have been ahead every single year. Let’s look at the most
recent years.

``` python
# Last five years
print(wide.tail())
```

        year  catholic    jewish  protestant       gap
    30  2016  0.238318  0.061224    0.347131 -0.108814
    31  2018  0.213552  0.102564    0.326279 -0.112726
    32  2021  0.188482  0.067568    0.284168 -0.095686
    33  2022  0.164326  0.103448    0.269520 -0.105194
    34  2024  0.204473  0.177778    0.282544 -0.078072

In the 2020s, Protestants are 8 to 11 points ahead. The drop is specific
to Catholics.

## Is It Each New Generation?

Maybe each new generation goes less than the one before. I group
Catholics by birth decade and count each group, because the oldest and
youngest groups are small.

``` python
# Weekly rate and count by birth decade
print(catholics.groupby('birth_decade').agg({'weekly': ['mean', 'count']}))
```

                    weekly      
                      mean count
    birth_decade                
    1880          0.555556     9
    1890          0.571429   112
    1900          0.569270   397
    1910          0.570492   915
    1920          0.532129  1494
    1930          0.463037  1745
    1940          0.363445  2856
    1950          0.255959  3692
    1960          0.203285  2922
    1970          0.158722  1846
    1980          0.135593  1121
    1990          0.133612   479
    2000          0.113636    88

``` python
# Weekly rate by birth decade
by_birth = catholics.groupby('birth_decade')['weekly'].mean().reset_index()

# Plot weekly rate by birth decade
sns.barplot(data=by_birth, x='birth_decade', y='weekly')

plt.title('Share of Catholics Attending at Least Weekly, by Decade Born')

plt.show()
```

![](readme_files/figure-commonmark/cell-19-output-1.png)

This is the clearest picture in the project. About 55% of Catholics born
before 1930 went at least weekly. After that, it steps down every
decade: 46% for the 1930s, 36% for the 1940s, 26% for the 1950s, 20% for
the 1960s, and 16% for the 1970s. It levels off around 13% for the 1980s
and 1990s. The 1880s and 2000s bars are only 9 and 88 people, so I do
not read much into them.

Each generation goes less than the one before it, and the older
generations are passing away. Next I look at people who no longer call
themselves Catholic.

## Are People Leaving the Church?

`relig16` is the religion a person was raised in. Anyone raised Catholic
who is not Catholic now has left the Church.

``` python
# Make left_church column
gss['left_church'] = gss['relig'] != 'catholic'

# Keep people raised Catholic
raised = gss[gss['relig16'] == 'catholic']

# Share who left by decade
raised.groupby('decade')['left_church'].mean()
```

    decade
    1970    0.161783
    1980    0.184252
    1990    0.233227
    2000    0.283777
    2010    0.361001
    2020    0.406566
    Name: left_church, dtype: float64

In the 1970s, 16% of people raised Catholic had left. In the 2020s, it
is 41%, which is two out of every five. Let’s see where they went.

``` python
# Religion now for those who left
raised[raised['left_church'] == True]['relig'].value_counts().head()
```

    relig
    none          2722
    protestant    2413
    other          239
    christian      232
    jewish          60
    Name: count, dtype: int64

Most went nowhere: 47% now have no religion, and 41% became Protestant.
This makes the attendance numbers look even worse, because the 19%
weekly rate only counts people who stayed Catholic.

## Do the Ones Who Stopped Going Still Pray?

Going to Mass less could mean people stopped believing, or just stopped
showing up. Prayer is one way to tell. The GSS only asked about prayer
from 1983 on, and not every year, so this part uses a smaller group.

``` python
# Make daily prayer column
gss['daily'] = gss['pray'].isin(['several times a day', 'once a day'])

# Keep Catholics who were asked
prayer = gss[gss['relig'] == 'catholic'].dropna(subset=['pray'])

# Check rows and columns
prayer.shape
```

    (10677, 13)

``` python
# Daily prayer rate, weekly or not
prayer.groupby('weekly')['daily'].mean()
```

    weekly
    False    0.484923
    True     0.806571
    Name: daily, dtype: float64

81% of weekly Catholics pray every day, which is no surprise. However,
48% of Catholics who do not go weekly still pray every day. This
surprised me. A lot of them did not stop believing, even though they are
not at Mass every week.

## Putting It in a Model

Older generations are also older people. Maybe people go to Mass more as
they age, and the young ones will come back later. A model can test
that.

The outcome is yes or no (weekly or not), so I use logistic regression.
I want to explain, not predict, so this is an inferential model. Let’s
start with age by itself.

``` python
import statsmodels.api as sm

# Make weekly 1 or 0
gss['weekly_yes'] = gss['weekly'].apply(lambda x: 1 if x else 0)

# Keep Catholics
catholics = gss[gss['relig'] == 'catholic']

# Logistic regression, age only
model = sm.formula.logit('weekly_yes ~ age', data=catholics)

# Fit the model
fitted_model = model.fit()

# Show results
print(fitted_model.summary())
```

    Optimization terminated successfully.
             Current function value: 0.598826
             Iterations 5
                               Logit Regression Results                           
    ==============================================================================
    Dep. Variable:             weekly_yes   No. Observations:                17676
    Model:                          Logit   Df Residuals:                    17674
    Method:                           MLE   Df Model:                            1
    Date:                Mon, 07 Dec 2026   Pseudo R-squ.:                 0.03530
    Time:                        04:04:03   Log-Likelihood:                -10585.
    converged:                       True   LL-Null:                       -10972.
    Covariance Type:            nonrobust   LLR p-value:                1.706e-170
    ==============================================================================
                     coef    std err          z      P>|z|      [0.025      0.975]
    ------------------------------------------------------------------------------
    Intercept     -2.0205      0.049    -41.204      0.000      -2.117      -1.924
    age            0.0260      0.001     27.375      0.000       0.024       0.028
    ==============================================================================

Age matters here. The coefficient is positive (0.026), and the p-value
is basically zero, which means older Catholics are more likely to go
weekly.

Now I add birth year, so the model has to choose between how old you are
and when you were born.

``` python
# Logistic regression, birth year and age
model = sm.formula.logit('weekly_yes ~ cohort + age', data=catholics)

# Fit the model
fitted_model = model.fit()

# Show results
print(fitted_model.summary())
```

    Optimization terminated successfully.
             Current function value: 0.574905
             Iterations 6
                               Logit Regression Results                           
    ==============================================================================
    Dep. Variable:             weekly_yes   No. Observations:                17676
    Model:                          Logit   Df Residuals:                    17673
    Method:                           MLE   Df Model:                            2
    Date:                Mon, 07 Dec 2026   Pseudo R-squ.:                 0.07384
    Time:                        04:04:03   Log-Likelihood:                -10162.
    converged:                       True   LL-Null:                       -10972.
    Covariance Type:            nonrobust   LLR p-value:                     0.000
    ==============================================================================
                     coef    std err          z      P>|z|      [0.025      0.975]
    ------------------------------------------------------------------------------
    Intercept     62.9662      2.302     27.352      0.000      58.454      67.478
    cohort        -0.0327      0.001    -28.194      0.000      -0.035      -0.030
    age           -0.0006      0.001     -0.428      0.669      -0.003       0.002
    ==============================================================================

Age disappears. Its coefficient drops to about zero (-0.001) with a
p-value of 0.67, so age does nothing once birth year is in the model.
Birth year is negative (-0.033), and its p-value is basically zero. Each
later birth year lowers the odds of going weekly by about 3%.

So people do not go to Mass more as they get older. What matters is when
they were born, and I should not expect younger Catholics to come back
just because they age.

The pseudo R-squared is only 0.07, so birth year is far from the whole
story for any one person. Still, the direction is clear.

## Discussion

Is Catholic Mass attendance really falling? Yes. The share of Catholics
going at least weekly fell from 44% in the 1970s to 19% now, which is
less than half of what it was.

Having fewer Catholics is a small part of it, since the Catholic share
only slipped from 25% to 21%. Church attendance in general did not
collapse either, because Protestants ended about where they started. The
biggest factor is generational: each generation of Catholics goes less
than the one before, and the model says this is about birth year, not
age. On top of that, two in five people raised Catholic are no longer
Catholic. Still, almost half of non-weekly Catholics pray every day.

There are a few limits. People tend to overstate how often they go to
church, so the true numbers are probably lower. The question asks about
“religious services,” not Mass by name. I did not use the GSS survey
weights, so these are rates for the people surveyed, not exact national
numbers. The GSS changed how it collects answers in 2021, so the last
three surveys may not line up perfectly with earlier ones. Last, birth
year plus age equals survey year, so a model can only separate them so
far.

If I kept going, I would look at where the drop is biggest, such as by
region or education, and at what Protestants born in the same years did.
