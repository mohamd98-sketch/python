```python

#incrementation

print("ex1") #الطريقة الاساسية
x = 0
print(x)
x = x + 1
print(x)
x = x + 1
print(x)
x = x + 1
print(x)


print("ex2") #الطريقة المختصرة
x = 0
print(x)
x += 1
print(x)
x += 1
print(x)
x += 1
print(x)


print("ex3") #قائمة فواكة

fruits = ["apple", "banana", "cherry"]
#  0 +=    1          1         1
x = 0

for fruit in fruits: #انشاء الكود البرمجي
    x += 1
    print(fruit)

print(x) #ثم اعطاء امر الطباعة من أول السطر قيمة X

 #ملاحظة كتابة الحرف كبير او صغير يشكل عامل هام في البرمجة
print("ex4") #اعطاء امر بطباعة الاحرف الموجودة بالاسم
name = "Khaled"
x = 0

for letter in name: #
    x += 1
print(name + " has " + str(x) + " letters")

print("ex5") #انشاء سؤال + تحديد عدد احرف الجواب

name = input("ًWhat is your name? ")
x = 0

for letter in name: #
    x += 1
print(name + " has " + str(x) + " letters")
```
