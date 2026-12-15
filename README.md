# Project-1-Sales-Performance-Analyzer
sales = [12500, 8900, 15200, 7600, 18400, 9800, 21000]
def total(data):
    t=0
    for i in data:
        t+=i
    return t  


def average(data):
    t=0
    for i in data:
        t+=i
    return(round(t/len(data),2))
    
def highest_sales(data):
    maximum=0
    for i in data:
        if i>data[0]:
            maximum=i
        else:
            continue
    return maximum

def lowest_sales(data):
    minimum=0
    for i in data:
        if i<data[0]:
            minimum=i
        else:
            continue
    return minimum

def above_average(data):
    avg=average(data)
    count=0
    for x in data:
             if x>=avg:
                 count+=1 
    return count 
    
print("Total: ",total(sales))
print("Average: ",average(sales))
print("Maximum: ",highest_sales(sales))
print("Minimum: ",lowest_sales(sales))
print("Above Average: ",above_average(sales))
