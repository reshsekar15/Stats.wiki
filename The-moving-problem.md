## Problem Statement
> Rey is a Technology consultant. When Rey first moved to Sacramento, she signed a lease in North Natomas, a sub-urban area in Sacramento. All of her friends would make fun of her for living in "soul-sucking" Natomas. But Rey loved living there - she loved that her apartment was bigger and a lot cheaper. She loved that she had a dishwasher and laundry unit inside her apartment. After a long and tiring day at work, Rey could come back to a big bath tub for a warm bubble bath. But Rey loved some places downtown. She went to improv school there and worked downtown too. When her lease was finally up, she had to decide if she wanted to move there or not. Her friends were right; she could have more fun downtown. But was it worth the costs of living there?

## How would you solve the problem? 
> If you're anything like Rey, you would take a white-board and start modeling the problem. An interesting question to ask is where Rey would save more. Would she save more in Natomas or downtown? But did savings matter to Rey? Rey was more realistic than that. If she was spending money, it had to be worth it. But how do we calculate what is worth it and what isn't? 

## It's time to hear from Rey
> The solution is simple; do my benefits of living downtown outweigh my costs of living downtown? If the answer is no, I would rather stay in Natomas.

## Important factors to identify for model:
> * Costs that are constant - eg; Rent
> * Costs that are variable - eg; if i was living in Natomas, I'd have to spend money on Uber to drink but if I were downtown, I could walk
> * Benefits that are constant - eg; Dishwasher in Natomas
> * Benefits of living downtown - eg; Since the gym is closer, I'd go to the gym more

### Constant costs
> * Rent
> * Parking
> * Insurance
> * Utilities
> * Internet

### Variable costs
> * Food
> * Shopping
> * Basic necessities

### Constant benefits
> * Big house (point: I wouldn't a large apartment space downtown; so this would have $0 value if I'm moving)
> * Dishwasher
> * Laundry
> * Proximity to work
> * Improv classes (or any other hobby you follow)
> * Spa (Who doesn't love spa days?)
> * Bubble-bath
> * Library

### Variable benefits
> * Events downtown
> * Gym (I could either go or not go the gym)
> * Savings (I am identifying where I spend more. But then again, the deciding measure is where I benefit more 
and I could be spending a lot to make a lot more benefit (If that is the case, I am ignoring my savings which is very important into making my decision.Therefore, I have tied savings into my benefit just to 
account for it.)

### Metric of calculation
> My end goal is to be happy meaning, I should get more utility or experience more benefits out of where I will be, Natomas to downtown. Therefore, I am going to calculate something called the happy ratio. 
Happy ratio = Benefits/Costs
Obviously, I want my happy ratio to be > 1, mathematically speaking. 
If I am going to compare choices, I need to check if:
Happy_ratio_of_choice_A > Happy_ratio_of_choice_B 

### Code 
> For variables, I've used probability distributions to model them. Then I've run over 1000 simulations to calculate my happy quotient. 
>[check out code here](https://github.com/reshsekar15/Stats/blob/master/Github%2BVersion%2B-%2BThe%2Bmoving%2Bproblem.ipynb)

### Conclusion
> I eventually did end up moving downtown because my happy ratio was higher. 

Thanks for reading!



