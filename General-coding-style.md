# Avoid cognitive overload

| | Don’t do this | Do this |
| -- | -- | -- |
| Compound statement | ```amount = int(input("Enter the amount"))``` | ```response = input("Enter the amount")<br />amount = int(response)```|
| Compound statement | ```print(get_total(n1, n2))``` | ```total = get_total(n1, n2)<br />print(total)```|
