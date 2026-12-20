# How far into pi is my name, or a whole book?

If pi's digits go on forever, could Harry Potter be written in there somewhere? And could pi tell us the future?

## What I wanted to find out

I wanted to see how far into pi you would need to look to find a word or a book, and whether pi's digits could predict the FTSE 100, or whether any patterns were simply coincidences.

## What I did

- Turned words into numbers and searched for them in the first million digits of pi.
- Converted pi's digits into up and down movements, searched pi for real 20-day FTSE 100 patterns, and tested whether the next digit predicted the next day.

## What I found

- EBI is 494,626 digits into pi, but a whole book would be about 10^880,000 digits in.
- 63.0% of all three-letter words are there, close to the 63.2% predicted by probability.
- Although pi matched the FTSE 100 for 20 consecutive days thousands of times, it only predicted the following day correctly 49.0% of the time. My first test scored 46.8%, but testing on new data produced 51.2%.

<img width="600" alt="results_chart" src="https://github.com/user-attachments/assets/25220f7d-3054-46a6-9a73-79f6edeccf91" />

<img width="600" alt="word_length_chart" src="https://github.com/user-attachments/assets/d5301e68-4ae9-4410-9281-393b9243df40" />


## What it says about trading strategies

A trading strategy can appear successful on historical data but fail on new data. This highlights the importance of avoiding overfitting and testing strategies on data they haven't seen before.

## Tools

Python, mpmath, yfinance, Matplotlib. Developed as a personal project to explore numerical patterns, probability and financial market predictability.
