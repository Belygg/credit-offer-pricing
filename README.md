# Do loan discounts pay off?

In 2003 a lender in South Africa mailed loan offers to 53,810 former clients, each with a random interest rate. The loans were small and short, typically 1,000 rand (about $150) for 4 months. I used the public data of this experiment to check if discounts pay off, who should get a letter first and if a longer loan brings more profit.

- Discounts lose money. With the usual rate for everyone the mailing would have earned 33% more.
- The best 30% of the clients bring 81% of the profit, and a simple rule finds them as well as a model.
- It isn't clear if a longer loan brings more profit. Letters with an example of a 12-month loan brought 20 rand more than letters with an example of a 4-month loan, but this can be luck.

![Profit per letter with the usual rate and with a discount. Low risk 118 and 64 rand, medium risk 58 and 30, high risk 9 and 8](outputs/profit_per_letter.png)

All the steps are in the [notebook](analysis.ipynb), and there are 3 [slides](slides.pdf).

## Does a discount bring more profit?

Each risk group had its own usual rate. I compared letters close to that rate (at most 1 percentage point below it) with letters that had a bigger discount.

| Risk | Usual rate, a month | Borrowed at the usual rate | Borrowed with a discount | Change in profit per letter, rand (95% interval) |
|---|---|---|---|---|
| Low | 7.75% | 15.8% | 17.1% | -52 (-80 to -23) |
| Medium | 9.75% | 15.9% | 15.2% | -27 (-45 to -10) |
| High | 11.75% | 4.1% | 5.1% | -2 (-4 to 1) |

Profit is the interest minus the cost of the money (I assumed 1% of the loan a month) minus late payments. A client who didn't borrow counts as 0. The rates were random only inside a risk group and a mailing, so I compare clients only there. That's why the change isn't exactly one bar of the chart minus the other.

With a discount about 1 more client out of 100 borrows in low and high risk, but each loan earns a third to a half less. The elasticity is -0.27, so a 10% lower rate brings only about 2.7% more borrowers. For high risk the interval includes zero, so there is no clear loss, but no gain either. A discount didn't pay off in any of the three groups.

## Who should get a letter first?

A logistic regression takes the rate and 7 facts about a client and predicts the chance that the client borrows. It learned on the first two mailings, and I checked it on the last one (29,253 clients, AUC 0.70). The chance times the profit of a loan is the expected profit of a letter.

The usual rate was the best one for every client. With 1 point less the chance of a low-risk client grows from 14.8% to 15.4%, but the loan earns 19% less. The model has one effect of the rate for everyone, so it can't find a client who reacts more than the others.

Sorted by expected profit, the best 30% bring 81% of the profit. A simple rule gets the same: low risk first, then medium, then high, and inside a group the most recent borrowers first. So the rule is enough.

The forecast of borrowers was less than 10% off. But late payments grew from 14.3% to 21.0% of the loan in medium risk and from 13.8% to 18.7% in high risk. The model can't notice that, so a bank has to watch late payments separately.

## Does a longer loan bring more profit?

The authors of the experiment found that the amount people borrow depends much more on the length of the loan than on the rate, so I looked at the length.

Some letters to low- and medium-risk clients showed an example loan: the amount, the number of months and the monthly payment. The number of months was random (4, 6 or 12). It was only an example, and people could choose another length.

When the letter showed a 4-month loan, 10% of the borrowers took a loan for 12 months. When it showed a 12-month loan, 21% did, and the average loan was 1.1 months longer (6.4 months instead of 5.3).

A longer loan pays interest for more months, so the lender can earn more. A letter that showed 12 months brought 20 rand more profit than a letter that showed 4, but the 95% interval is -14 to 54. It includes zero, so this can be luck. The two groups are small (1,565 and 746 letters). To notice a difference of 20 rand, a test needs all 11,320 low- and medium-risk clients (5% significance, 80% power).

## Conclusion

Discounts didn't pay off for this lender. A discount lost 52 rand per letter in low risk and 27 in medium risk, and in high risk there was no clear difference. With the usual rate for everyone the mailing would have earned about 345,000 rand more (33%).

The best 30% of the clients bring 81% of the profit, and a simple rule finds them as well as the model. The model also can't notice that late payments grew in the last mailing, so a bank has to watch them separately.

It isn't clear if a longer loan brings more profit. A letter that showed a 12-month loan brought 20 rand more than a letter that showed a 4-month loan, but this can be luck.

## Limits

- The cost of money is my assumption. With 2% a month the answer is the same.
- 33 loans for 18 months bring 16% of the profit and look odd in the data. Without them the usual rate would have brought 30% more, with them 33%.
- Everyone got a letter, so I can't tell who would have borrowed without one.
- It was one letter about a small, short loan. 1 point less makes the payment on 1,000 rand only 10 rand a month lower. With bigger loans, or a rate that stays low for years, people may react more. In [Mexico](https://www.nber.org/papers/w19106) a microlender cut its rates for 29 months, and in the third year people reacted more than twice as strongly as in the first.
- This is one lender in South Africa in 2003. Another bank has to repeat it on its own data.

## Source

Dean Karlan and Jonathan Zinman ran the experiment ([American Economic Review, 2008](https://doi.org/10.1257/aer.98.3.1040)). They already showed that clients react weakly to lower rates and that this lender couldn't have earned more by changing its rates. In the 2007 draft they call the loss from lower rates tiny: 1.7 rand per letter for each percentage point. For the average letter that makes 5.3 rand, and I get 6.5. It adds up to 33% because a letter earned only 19.7 rand on average.

I added the split by risk group, the client list and the profit of the letters with an example loan. The draft doesn't have them. Two numbers from their Table 5 come out the same in my notebook.

This is a student project. It's not connected to the authors or to any bank.

## How to run

The data isn't in this repository. Download `kz_demandelasts_aer08.dta` from [openICPSR](https://doi.org/10.3886/E113240V1) (you need an account) and put it into `data/raw/`. Then, with Python 3.12 or newer on Windows:

```
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m jupyter lab analysis.ipynb
```

## Use of Claude Code

I used Claude Code for this project. It wrote the code, the texts and the slides. I set the tasks, chose which facts the model uses and decided to cut a much longer first version down to this one. The best rate for each client and the list of the best clients were my ideas. The main numbers were calculated twice, with two separate scripts that Claude wrote, and they match. The second script isn't in this repo.
