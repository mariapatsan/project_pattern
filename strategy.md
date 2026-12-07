# Стратегия (Strategy)

## 1. Категория паттерна

**Стратегия (Strategy)** — поведенческий паттерн проектирования.

Он позволяет создавать несколько разных алгоритмов для решения одной задачи и выбирать нужный алгоритм во время выполнения программы.

Например, в университете итоговая оценка студента может рассчитываться по-разному: по среднему баллу за семестр или по результату последнего экзамена.

Вместо того чтобы писать множество условий `if` и `else`, можно создать отдельный класс для каждого способа расчёта.

## 2. В каких случаях используется

- Когда одну задачу можно решить несколькими способами.
- Когда необходимо менять алгоритм во время работы программы.
- Когда в программе используется много условий для выбора способа выполнения действия.
- Когда нужно добавлять новые алгоритмы, не изменяя основной класс.
- Когда необходимо разделить основную логику программы и алгоритмы обработки данных.

**Особенность Python:** стратегии можно реализовать с помощью классов с общим методом. Для определения обязательных методов используются `ABC` и `@abstractmethod` из стандартного модуля `abc`.

Также в Python функции являются объектами, поэтому в простых случаях стратегию можно передавать как обычную функцию.

## 3. Ошибки при использовании

- Создание большого количества классов для очень простых алгоритмов.
- Отсутствие общего интерфейса у разных стратегий.
- Использование паттерна, когда в программе существует только один алгоритм и его не планируется изменять.
- Неправильная передача стратегии в основной класс.
- Изменение кода основного класса при каждом добавлении нового алгоритма вместо создания новой стратегии.

## 4. Схема паттерна

```mermaid
classDiagram
    class GradeStrategy {
        <<abstract>>
        +calculate(grades)
    }

    class AverageStrategy {
        +calculate(grades)
    }

    class ExamStrategy {
        +calculate(grades)
    }

    class GradeCalculator {
        -strategy
        +set_strategy(strategy)
        +calculate(grades)
    }

    GradeStrategy <|-- AverageStrategy
    GradeStrategy <|-- ExamStrategy
    GradeCalculator o--> GradeStrategy : использует
```

На схеме:

- `GradeStrategy` — общий интерфейс для алгоритмов расчёта оценок.
- `AverageStrategy` — стратегия вычисления среднего балла.
- `ExamStrategy` — стратегия получения результата последнего экзамена.
- `GradeCalculator` — основной класс, который использует выбранную стратегию.

## 5. Формулировка задачи

Разработать программу для расчёта итоговых результатов студентов университета.

В университете используются два способа определения итоговой оценки:

1. По среднему арифметическому всех оценок за семестр.
2. По результату последнего экзамена.

Программа должна позволять переключаться между этими способами без изменения основного класса и без создания нового калькулятора.

Для реализации необходимо использовать паттерн **«Стратегия»**.

## 6. Решение задачи

```python
from abc import ABC, abstractmethod


class GradeStrategy(ABC):
    """Общий интерфейс для расчёта оценок"""

    @abstractmethod
    def calculate(self, grades: list[int]) -> float:
        pass


class AverageStrategy(GradeStrategy):
    """Расчёт среднего балла"""

    def calculate(self, grades: list[int]) -> float:
        if not grades:
            return 0.0

        return sum(grades) / len(grades)


class ExamStrategy(GradeStrategy):
    """Оценка за последний экзамен"""

    def calculate(self, grades: list[int]) -> float:
        if not grades:
            return 0.0

        return float(grades[-1])


class GradeCalculator:
    """Класс для работы с выбранной стратегией"""

    def __init__(self, strategy: GradeStrategy):
        self.strategy = strategy

    def set_strategy(self, strategy: GradeStrategy):
        self.strategy = strategy

    def calculate(self, grades: list[int]) -> float:
        return self.strategy.calculate(grades)


# Оценки студента
grades = [4, 5, 3, 5]

# Создаём калькулятор со стратегией среднего балла
calculator = GradeCalculator(AverageStrategy())

print(calculator.calculate(grades))

# Меняем стратегию на результат экзамена
calculator.set_strategy(ExamStrategy())

print(calculator.calculate(grades))
```

Результат выполнения:

```text
4.25
5.0
```

Шаги в программе:

1. `from abc import ABC, abstractmethod` — подключаем инструменты для создания абстрактных классов и методов.

2. `class GradeStrategy(ABC):` — создаём абстрактный класс, который определяет общий интерфейс для всех стратегий.

3. `@abstractmethod` — указываем, что метод `calculate()` обязательно должен быть реализован в дочерних классах.

4. `class AverageStrategy(GradeStrategy):` — создаём первую стратегию для вычисления среднего балла.

5. `if not grades:` — проверяем, что список оценок не пустой, чтобы избежать деления на ноль.

6. `sum(grades) / len(grades)` — вычисляем среднее арифметическое оценок.

7. `class ExamStrategy(GradeStrategy):` — создаём вторую стратегию, которая использует последнюю оценку в списке.

8. `grades[-1]` — получаем последний элемент списка. В нашей задаче он считается результатом экзамена.

9. `class GradeCalculator:` — создаём основной класс, который работает с выбранной стратегией.

10. `def __init__(self, strategy):` — принимаем стратегию при создании калькулятора.

11. `self.strategy = strategy` — сохраняем выбранный алгоритм в атрибуте объекта.

12. `def set_strategy(self, strategy):` — создаём метод, который позволяет изменить алгоритм расчёта.

13. `return self.strategy.calculate(grades)` — вызываем метод выбранной стратегии, не зная подробностей её реализации.

14. `grades = [4, 5, 3, 5]` — создаём список оценок студента.

15. `GradeCalculator(AverageStrategy())` — создаём калькулятор, который рассчитывает средний балл.

16. `calculator.calculate(grades)` — получаем результат `4.25`.

17. `calculator.set_strategy(ExamStrategy())` — меняем способ расчёта на результат последнего экзамена.

18. `calculator.calculate(grades)` — получаем результат `5.0`.

Таким образом, паттерн «Стратегия» позволяет изменять способ расчёта итоговой оценки без изменения основного класса `GradeCalculator`.

## 7. Учебное задание

Создайте программу для расчёта стоимости обучения в университете с использованием паттерна **«Стратегия»**.

В университете предусмотрены разные условия оплаты обучения. Обычные студенты оплачивают полную стоимость, отличники получают скидку 20%, а студенты с социальной льготой — скидку 10%.

Необходимо реализовать возможность выбора способа расчёта стоимости обучения.

Требования:

1. Создайте абстрактный класс `DiscountStrategy`.

2. Добавьте в него абстрактный метод `calculate(price)`, принимающий стоимость обучения.

3. Создайте класс `NoDiscount`, который возвращает стоимость обучения без изменений.

4. Создайте класс `ExcellentStudentDiscount`, который уменьшает стоимость обучения на 20%.

5. Создайте класс `SocialDiscount`, который уменьшает стоимость обучения на 10%.

6. Создайте класс `TuitionCalculator`, который принимает объект стратегии при инициализации.

7. Добавьте метод `set_strategy()`, позволяющий изменить выбранный алгоритм расчёта.

8. Добавьте метод `calculate(price)`, который вызывает соответствующий метод выбранной стратегии.

9. Продемонстрируйте работу программы для стоимости обучения 100000 рублей:

   - Без скидки — 100000 рублей.
   - Скидка отличника — 80000 рублей.
   - Социальная скидка — 90000 рублей.

10. Продемонстрируйте переключение между стратегиями без создания нового объекта `TuitionCalculator`.

11. Сохраните решение в файле `tuition_strategy.py`.

### Тестирование результата

Для проверки решения создайте рядом файл `test_tuition_strategy.py` и вставьте следующий код:

```python
import unittest

from tuition_strategy import (
    DiscountStrategy,
    NoDiscount,
    ExcellentStudentDiscount,
    SocialDiscount,
    TuitionCalculator
)


class TestTuitionStrategy(unittest.TestCase):

    def test_inheritance(self):
        self.assertTrue(
            issubclass(NoDiscount, DiscountStrategy)
        )
        self.assertTrue(
            issubclass(ExcellentStudentDiscount, DiscountStrategy)
        )
        self.assertTrue(
            issubclass(SocialDiscount, DiscountStrategy)
        )

    def test_no_discount(self):
        calculator = TuitionCalculator(NoDiscount())

        self.assertEqual(
            calculator.calculate(100000),
            100000
        )

    def test_excellent_student_discount(self):
        calculator = TuitionCalculator(
            ExcellentStudentDiscount()
        )

        self.assertEqual(
            calculator.calculate(100000),
            80000
        )

    def test_social_discount(self):
        calculator = TuitionCalculator(SocialDiscount())

        self.assertEqual(
            calculator.calculate(100000),
            90000
        )

    def test_strategy_change(self):
        calculator = TuitionCalculator(NoDiscount())

        self.assertEqual(
            calculator.calculate(100000),
            100000
        )

        calculator.set_strategy(
            ExcellentStudentDiscount()
        )

        self.assertEqual(
            calculator.calculate(100000),
            80000
        )

        calculator.set_strategy(SocialDiscount())

        self.assertEqual(
            calculator.calculate(100000),
            90000
        )


if __name__ == "__main__":
    unittest.main()
```

Запуск тестов:

```bash
python -m unittest test_tuition_strategy.py -v
```

При правильной реализации должны успешно пройти пять тестов.

Тесты проверяют наследование от общего интерфейса, правильность расчёта скидок и возможность переключения между стратегиями без создания нового калькулятора.
