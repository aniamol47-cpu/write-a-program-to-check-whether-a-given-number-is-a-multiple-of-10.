.. code:: ipython3

    numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    
    evens = []
    odds = []
    
    for num in numbers:
        if num % 2 == 0:
            evens.append(num)
        else:
            odds.append(num)
    
    print("Even numbers:", evens)
    print("Odd numbers:", odds)


.. parsed-literal::

    Even numbers: [2, 4, 6, 8, 10]
    Odd numbers: [1, 3, 5, 7, 9]
    

