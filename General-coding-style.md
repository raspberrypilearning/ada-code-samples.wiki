# Avoid cognitive overload

| | Don’t do this | Do this |
| -- | -- | -- |
| Compound statements | ```amount = int(input("Enter the amount"))``` | ```response = input("Enter the amount")```
```amount = int(response)```|
| Compound statements | ```print(get_total(n1, n2))``` | ```total = get_total(n1, n2)```
```print(total)```|
