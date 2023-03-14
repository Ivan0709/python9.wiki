1. Створіть список "fruit" з п'яти назв фруктів, індексуючи їх від 0 до 4. Виведіть третій елемент списку.
```python
fruit = ['apple', 'banana', 'orange', 'mango', 'pineapple']
print(fruit[2])
```
2. Створіть словник, що містить наступні ключі та значення: "name": "John", "age": 15, "city": "New York". Виведіть весь словник та значення ключа "age".
```python
person = {"name": "John", "age": 15, "city": "New York"}
print(person)
print(person["age"])
```
3. Створіть список "numbers" з чисел від 1 до 10. Виведіть всі парні числа зі списку.
```python
numbers = list(range(1, 11))
for num in numbers:
    if num % 2 == 0:
        print(num)
```
4. Створіть список "grades" з оцінками учнів, які складаються з чисел від 1 до 5. Обчисліть середнє значення оцінок.
```python
grades = [4, 5, 3, 2, 4, 5, 3, 1, 2, 3]
average_grade = sum(grades) / len(grades)
print(average_grade)
```
5. Створіть список "colors" з трьох рядків, що містять кольори. Змініть останній елемент списку на "purple".
```python
colors = ['red', 'blue', 'green']
colors[-1] = 'purple'
print(colors)
```
