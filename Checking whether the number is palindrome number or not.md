```python
try:
    a= int(input("Enter a valid interger"))
    rn,b=0,a
    while(a>0):
        r=a%10
        rn=(rn*10)+r
        a=int(a/10)
    if(b==rn):
        print("The number is a palindrome number")
    else:
        print("The number isn't a palindrome number")
except ValueError:
    print("Enter a valid interger")
    
```

    Enter a valid interger 121
    

    The number is a palindrome number
    


```python

```
