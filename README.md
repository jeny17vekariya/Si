# Simple Interest Calculator

A simple interest calculator that calculates the simple interest and total amount based on the principal amount, rate of interest, and time.

## Formula

Simple Interest = (P × R × T) / 100

Where:
- P = Principal Amount
- R = Rate of Interest
- T = Time

## Example

If:
- Principal = ₹10,000
- Rate = 5%
- Time = 2 years

Simple Interest = (10000 × 5 × 2) / 100 = ₹1,000

Total Amount = ₹10,000 + ₹1,000 = ₹11,000

## Python Code

```python
principal = float(input("Enter principal amount: "))
rate = float(input("Enter rate of interest: "))
time = float(input("Enter time in years: "))

simple_interest = (principal * rate * time) / 100
total_amount = principal + simple_interest

print("Simple Interest:", simple_interest)
print("Total Amount:", total_amount)
