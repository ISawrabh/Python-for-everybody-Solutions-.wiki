Welcome to the Python-for-everybody-Solutions- wiki!


Question - 2.3 Write a program to prompt the user for hours and rate per hour using input to compute gross pay. Use 35 hours and a rate of 2.75 per hour to test the program (the pay should be 96.25). You should use input to read a string and float() to convert the string to a number. Do not worry about error checking or bad user data.


hour = input("Enter the no. of hours:")
rate = input("Enter the rate per hour:")
try:
    hr = float(hour)
    r= float(rate)
except:
    print("Error, please enter a valid number:")
    quit()

if hr > 40:
    pay = 40*r + (hr-40)*r*1.5
    print(pay)
    
else:
    pay = hr*r
    print(pay)
    