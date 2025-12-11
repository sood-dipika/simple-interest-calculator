Simple Interest Calculator
📘 Overview

This project is a Simple Interest Calculator that computes interest based on user input: Principal, Rate, and Time.
It demonstrates basic programming concepts and can be extended for educational or financial applications.
Formula Used

Simple Interest (SI) is calculated as:

SI=(P×R×T)/100

Where:

P = Principal Amount

R = Rate of Interest (%)

T = Time (years)

#Python code

def simple_interest(p, r, t):
    return (p * r * t) / 100

p = float(input("Enter Principal Amount: "))
r = float(input("Enter Rate of Interest: "))
t = float(input("Enter Time in years: "))

si = simple_interest(p, r, t)
print("Simple Interest is:", si)
