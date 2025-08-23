# mcallister-csc256-repo
This is for lesson 1 assignment to create a repo

## Demonstration of how to use markdown formatting
- p1
- p2
- p3

```python

def main():

    # Prompt the user for input, and assign the user inputs
    # to variables:  hourly_wage, regular_hours, and overtime_hours.
    
    hourly_wage = float(input("Enter hourly wage: $"))
    regular_hours = float(input("Enter the regular hours: "))
    overtime_hours = float(input("Enter the overtime hours: "))

    # Calculate total_weekly_pay
    regular_pay = hourly_wage * regular_hours
    overtime_pay = overtime_hours * (1.5 * hourly_wage)
    total_pay = regular_pay + overtime_pay

    # Output the total weekly pay, with 2 decimal places
    print(f"The total weekly pay is ${total_pay:.2f}")


# Call the main function to execute the program
if __name__ == "__main__":
    main()
```

