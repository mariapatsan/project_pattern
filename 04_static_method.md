# Статический метод

## Описание

Статический метод — это метод, который находится внутри класса, но не использует данные конкретного объекта или самого класса.

Он подходит для выполнения вспомогательных действий, логически связанных с классом.

Например, в университете можно создать класс `GradeHelper`, который проверяет оценки студентов. Для такой проверки не обязательно создавать отдельный объект.

## Ключевые особенности

- Статический метод объявляется с помощью декоратора `@staticmethod`.
- В отличие от обычного метода, он не получает автоматически параметр `self`.
- Статический метод также не получает параметр `cls`, который используется в методах класса.
- Его можно вызывать через название класса: `ClassName.method()`.
- Статический метод можно вызвать и через объект, но чаще используют обращение через класс.
- Статические методы удобно использовать для проверок, вычислений и преобразования данных.
- Если методу не нужны атрибуты объекта, его можно оформить как статический.

## Пример

```python
class GradeHelper:
    """Класс для работы с оценками студентов"""

    @staticmethod
    def is_valid_grade(grade: int) -> bool:
        return type(grade) is int and 2 <= grade <= 5

    @staticmethod
    def is_passed(grade: int) -> bool:
        return GradeHelper.is_valid_grade(grade) and grade >= 3


print(GradeHelper.is_valid_grade(5))
print(GradeHelper.is_valid_grade(7))

print(GradeHelper.is_passed(4))
print(GradeHelper.is_passed(2))
```

Результат выполнения:

```text
True
False
True
False
```

Шаги в программе:

1. `class GradeHelper:` — создаём класс для работы с оценками.

2. `@staticmethod` — указываем, что следующий метод является статическим.

3. `def is_valid_grade(grade: int) -> bool:` — создаём метод, который принимает оценку и возвращает логическое значение `True` или `False`.

4. `type(grade) is int` — проверяем, что передано именно целое число, а не другой тип данных.

5. `2 <= grade <= 5` — проверяем, находится ли оценка в допустимом диапазоне.

6. `def is_passed(grade: int) -> bool:` — создаём второй статический метод для проверки успешной сдачи.

7. `GradeHelper.is_valid_grade(grade)` — вызываем первый метод внутри второго, чтобы не повторять проверку.

8. `grade >= 3` — проверяем, что оценка положительная.

9. `GradeHelper.is_valid_grade(5)` — обращаемся к статическому методу через имя класса без создания объекта.

10. `print()` — выводим результаты проверок.

## Учебное задание

Создайте класс `ExamRules`, который будет проверять результаты экзамена в университете.

Требования:

1. Создайте класс `ExamRules`.

2. Реализуйте статический метод `is_valid_score(score)`, который:

   - принимает количество баллов;
   - возвращает `True`, если передано целое число от 0 до 100 включительно;
   - возвращает `False` в остальных случаях.

3. Реализуйте статический метод `is_passed(score)`, который:

   - возвращает `True`, если результат корректный и студент набрал не меньше 60 баллов;
   - возвращает `False`, если баллов недостаточно или результат некорректен.

4. Реализуйте статический метод `get_grade(score)`, который возвращает:

   - `"Отлично"` — от 85 до 100 баллов;
   - `"Хорошо"` — от 70 до 84 баллов;
   - `"Удовлетворительно"` — от 60 до 69 баллов;
   - `"Неудовлетворительно"` — от 0 до 59 баллов;
   - `"Ошибка"` — если количество баллов некорректно.

5. Продемонстрируйте вызов методов через имя класса без создания объекта.

6. Сохраните решение в файле `exam_rules.py`.

## Тестирование результата

Создайте файл `test_exam_rules.py`:

```python
import unittest
from exam_rules import ExamRules


class TestExamRules(unittest.TestCase):

    def test_valid_score(self):
        self.assertTrue(ExamRules.is_valid_score(80))
        self.assertTrue(ExamRules.is_valid_score(0))
        self.assertFalse(ExamRules.is_valid_score(120))
        self.assertFalse(ExamRules.is_valid_score(-5))
        self.assertFalse(ExamRules.is_valid_score("80"))

    def test_passed(self):
        self.assertTrue(ExamRules.is_passed(60))
        self.assertTrue(ExamRules.is_passed(95))
        self.assertFalse(ExamRules.is_passed(59))
        self.assertFalse(ExamRules.is_passed(110))

    def test_grades(self):
        self.assertEqual(ExamRules.get_grade(90), "Отлично")
        self.assertEqual(ExamRules.get_grade(75), "Хорошо")
        self.assertEqual(
            ExamRules.get_grade(65),
            "Удовлетворительно"
        )
        self.assertEqual(
            ExamRules.get_grade(40),
            "Неудовлетворительно"
        )
        self.assertEqual(ExamRules.get_grade(-1), "Ошибка")

    def test_static_method(self):
        self.assertIsInstance(
            ExamRules.__dict__["is_valid_score"],
            staticmethod
        )


if __name__ == "__main__":
    unittest.main()
```

Запуск тестов:

```bash
python -m unittest test_exam_rules.py -v
```

Если все четыре теста прошли успешно, значит статические методы реализованы правильно и корректно проверяют экзаменационные результаты.
