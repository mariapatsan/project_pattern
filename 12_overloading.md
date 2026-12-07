# Перегрузка

## Описание

Перегрузка — это возможность использовать одно и то же имя метода или оператор для выполнения разных действий в зависимости от переданных данных или типов объектов.

В объектно-ориентированном программировании выделяют перегрузку методов и перегрузку операторов.

Например, в университете можно создать класс `StudyHours`, который хранит количество часов обучения. Если определить специальный метод `__add__()`, объекты этого класса можно будет складывать с помощью оператора `+`.

Таким образом, оператор сложения сможет работать не только с числами, но и с объектами, созданными программистом.

## Ключевые особенности

- В Python поддерживается перегрузка операторов с помощью специальных методов.
- Метод `__add__()` определяет поведение оператора `+`.
- Метод `__sub__()` определяет поведение оператора `-`.
- Метод `__eq__()` позволяет задавать сравнение объектов с помощью `==`.
- Метод `__str__()` определяет строковое представление объекта.
- В отличие от некоторых других языков, Python не поддерживает классическую перегрузку методов по числу и типам аргументов с помощью нескольких определений `def` с одинаковым именем в одном классе.
- Если в теле класса несколько раз определить метод с одним названием, последнее определение заменит предыдущие.
- Для поддержки разных вариантов аргументов в Python можно использовать значения по умолчанию, `*args` и проверки типов.
- Декоратор `@overload` из модуля `typing` применяется для описания вариантов сигнатур при статической проверке типов, но сам по себе не создаёт несколько реализаций метода во время выполнения программы.

## Пример

```python
class StudyHours:
    """Класс для хранения учебных часов"""

    def __init__(self, hours: int):
        self.hours = hours

    def __add__(self, other):
        if isinstance(other, StudyHours):
            return StudyHours(self.hours + other.hours)

        return NotImplemented

    def __str__(self):
        return f"Учебные часы: {self.hours}"


programming = StudyHours(72)
mathematics = StudyHours(108)

total = programming + mathematics

print(programming)
print(mathematics)
print(total)

print(total.hours)
print(isinstance(total, StudyHours))
```

Результат выполнения:

```text
Учебные часы: 72
Учебные часы: 108
Учебные часы: 180
180
True
```

Шаги в программе:

1. `class StudyHours:` — создаём класс для хранения количества учебных часов.

2. `def __init__(self, hours):` — создаём метод инициализации с параметром количества часов.

3. `self.hours = hours` — сохраняем количество часов в атрибуте объекта.

4. `def __add__(self, other):` — определяем специальный метод для перегрузки оператора `+`.

5. `self` — обозначает левый объект в выражении сложения.

6. `other` — обозначает второй объект, который участвует в операции.

7. `isinstance(other, StudyHours)` — проверяем, что второй объект относится к классу `StudyHours`.

8. `StudyHours(self.hours + other.hours)` — создаём новый объект, содержащий сумму учебных часов двух дисциплин.

9. `return NotImplemented` — сообщаем Python, что данный вариант оператора для переданного типа не реализован. Python может попытаться использовать обратную операцию другого объекта.

10. `def __str__(self):` — определяем строковое представление объекта.

11. `programming = StudyHours(72)` — создаём объект с количеством часов по программированию.

12. `mathematics = StudyHours(108)` — создаём объект с количеством часов по математике.

13. `total = programming + mathematics` — складываем два объекта. Python вызывает специальный метод `__add__()`.

14. `print(total)` — выводим новый объект с общим количеством часов.

15. `total.hours` — получаем результат сложения через атрибут объекта.

16. `isinstance(total, StudyHours)` — проверяем, что результатом сложения является новый объект класса `StudyHours`.

Таким образом, перегрузка позволяет использовать привычные операторы для работы с пользовательскими классами.

## Учебное задание

Создайте класс `StudentCredits`, который будет хранить количество зачётных единиц, полученных студентом за изученные дисциплины.

В университете каждая учебная дисциплина имеет определённое количество зачётных единиц. Необходимо реализовать возможность складывать и сравнивать их с помощью стандартных операторов Python.

Требования:

1. Создайте класс `StudentCredits`.

2. В методе `__init__()` реализуйте атрибут `credits` — количество зачётных единиц.

3. Значение `credits` должно быть целым неотрицательным числом. При передаче некорректного значения необходимо вызвать `ValueError`.

4. Перегрузите оператор `+` с помощью метода `__add__()`.

5. При сложении двух объектов `StudentCredits` должен создаваться новый объект, содержащий сумму их зачётных единиц.

6. Если второй операнд не является объектом `StudentCredits`, метод `__add__()` должен возвращать `NotImplemented`.

7. Перегрузите оператор `==` с помощью метода `__eq__()`, чтобы объекты считались равными при одинаковом количестве зачётных единиц.

8. Если второй объект не относится к классу `StudentCredits`, метод `__eq__()` должен возвращать `NotImplemented`.

9. Реализуйте метод `__str__()`, который возвращает строку:

   `Зачётные единицы: 5`

10. Создайте два объекта:

   - `course1 = StudentCredits(3)`
   - `course2 = StudentCredits(5)`

11. Сложите объекты с помощью оператора `+`. Результат должен содержать 8 зачётных единиц.

12. Проверьте работу оператора `==` на объектах с одинаковым и разным количеством зачётных единиц.

13. Сохраните решение в файле `student_credits.py`.

## Тестирование результата

Для проверки решения создайте рядом файл `test_student_credits.py`:

```python
import unittest

from student_credits import StudentCredits


class TestStudentCredits(unittest.TestCase):

    def test_create_object(self):
        credits = StudentCredits(5)

        self.assertEqual(credits.credits, 5)

    def test_addition(self):
        course1 = StudentCredits(3)
        course2 = StudentCredits(5)

        total = course1 + course2

        self.assertIsInstance(total, StudentCredits)
        self.assertEqual(total.credits, 8)

    def test_original_objects(self):
        course1 = StudentCredits(3)
        course2 = StudentCredits(5)

        total = course1 + course2

        self.assertIsNot(total, course1)
        self.assertIsNot(total, course2)
        self.assertEqual(course1.credits, 3)
        self.assertEqual(course2.credits, 5)

    def test_equality(self):
        credits1 = StudentCredits(5)
        credits2 = StudentCredits(5)
        credits3 = StudentCredits(3)

        self.assertTrue(credits1 == credits2)
        self.assertFalse(credits1 == credits3)

    def test_string(self):
        credits = StudentCredits(5)

        self.assertEqual(
            str(credits),
            "Зачётные единицы: 5"
        )

    def test_invalid_credits(self):
        with self.assertRaises(ValueError):
            StudentCredits(-3)

        with self.assertRaises(ValueError):
            StudentCredits(2.5)

    def test_unsupported_addition(self):
        credits = StudentCredits(5)

        self.assertIs(
            credits.__add__(3),
            NotImplemented
        )

        with self.assertRaises(TypeError):
            credits + 3


if __name__ == "__main__":
    unittest.main()
```

Запуск тестов:

```bash
python -m unittest test_student_credits.py -v
```

При правильной реализации должны успешно пройти семь тестов.

Тесты проверяют создание объектов, перегрузку операторов `+` и `==`, независимость результата сложения, обработку некорректных значений и строковое представление объекта.
