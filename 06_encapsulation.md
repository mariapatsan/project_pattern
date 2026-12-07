# Инкапсуляция

## Описание

Инкапсуляция — это принцип объектно-ориентированного программирования, который объединяет данные и методы для работы с ними внутри одного класса, а также позволяет ограничивать прямой доступ к внутренним данным объекта.

Например, в университете можно создать класс `Student`, который хранит информацию о студенте и его среднем балле. Чтобы средний балл нельзя было установить неправильно, изменение значения можно выполнять через специальный метод с проверкой.

Таким образом, инкапсуляция помогает защитить данные от некорректного изменения.

## Ключевые особенности

- В Python атрибуты и методы объединяются внутри класса.
- Обычные атрибуты, например `self.name`, доступны извне класса.
- Атрибуты с одним подчёркиванием, например `self._grade`, считаются внутренними по соглашению, но технически остаются доступными.
- Атрибуты с двумя подчёркиваниями, например `self.__grade`, подвергаются механизму *name mangling* — преобразованию имени, которое затрудняет случайное обращение к ним извне.
- В Python нет строгого запрета на доступ к атрибутам, аналогичного `private` в некоторых других языках.
- Для контролируемого доступа к данным можно использовать методы получения и изменения значений.
- Декоратор `@property` позволяет обращаться к методам как к обычным атрибутам.
- Инкапсуляция помогает проверять данные перед их изменением и сохранять корректное состояние объекта.

## Пример

```python
class Student:
    """Класс для хранения информации о студенте"""

    def __init__(self, name: str, average_grade: float):
        self.name = name
        self.__average_grade = 0.0
        self.set_average_grade(average_grade)

    def get_average_grade(self) -> float:
        return self.__average_grade

    def set_average_grade(self, grade: float):
        if not isinstance(grade, (int, float)):
            raise ValueError("Оценка должна быть числом")

        if not 2 <= grade <= 5:
            raise ValueError("Оценка должна быть от 2 до 5")

        self.__average_grade = float(grade)

    def show_info(self) -> str:
        return (
            f"Студент: {self.name}, "
            f"средний балл: {self.__average_grade}"
        )


student = Student("Анна", 4.5)

print(student.show_info())
print(student.get_average_grade())

student.set_average_grade(4.8)
print(student.show_info())

try:
    student.set_average_grade(7)
except ValueError as error:
    print(error)
```

Результат выполнения:

```text
Студент: Анна, средний балл: 4.5
4.5
Студент: Анна, средний балл: 4.8
Оценка должна быть от 2 до 5
```

Шаги в программе:

1. `class Student:` — создаём класс для хранения информации о студенте.

2. `def __init__(self, name, average_grade):` — создаём метод инициализации, который принимает имя и средний балл студента.

3. `self.name = name` — сохраняем имя в обычном атрибуте объекта.

4. `self.__average_grade = 0.0` — создаём внутренний атрибут для хранения среднего балла. Два подчёркивания вызывают преобразование имени атрибута в Python.

5. `self.set_average_grade(average_grade)` — устанавливаем начальный средний балл через метод проверки.

6. `def get_average_grade(self):` — создаём метод для получения текущего среднего балла.

7. `return self.__average_grade` — возвращаем значение внутреннего атрибута.

8. `def set_average_grade(self, grade):` — создаём метод для изменения среднего балла.

9. `isinstance(grade, (int, float))` — проверяем, является ли переданное значение числом.

10. `2 <= grade <= 5` — проверяем допустимый диапазон среднего балла.

11. `raise ValueError(...)` — вызываем исключение, если значение некорректно.

12. `self.__average_grade = float(grade)` — сохраняем проверенное значение.

13. `def show_info(self):` — создаём метод для вывода информации о студенте.

14. `student = Student("Анна", 4.5)` — создаём объект студента.

15. `student.get_average_grade()` — получаем текущий средний балл через специальный метод.

16. `student.set_average_grade(4.8)` — изменяем средний балл на допустимое значение.

17. `student.set_average_grade(7)` — пытаемся установить недопустимое значение.

18. `except ValueError as error:` — перехватываем исключение и выводим сообщение об ошибке.

Таким образом, внутреннее значение среднего балла изменяется через специальный метод, который проверяет корректность данных.

## Учебное задание

Создайте класс `StudentAccount`, который будет описывать электронный счёт студента в университете.

На этот счёт университет может начислять стипендию, а студент может использовать средства для оплаты дополнительных образовательных услуг.

Необходимо защитить баланс от некорректного изменения.

Требования:

1. Создайте класс `StudentAccount`.

2. В методе `__init__()` реализуйте атрибуты:

   - `name` (строка) — имя студента;
   - `__balance` (число) — текущий баланс счёта.

3. Начальный баланс должен задаваться через конструктор. Он не может быть отрицательным. При отрицательном значении необходимо вызвать `ValueError`.

4. Создайте метод `get_balance()`, который возвращает текущий баланс.

5. Создайте метод `deposit(amount)`, который пополняет баланс:

   - сумма пополнения должна быть больше нуля;
   - если сумма некорректна, необходимо вызвать `ValueError`.

6. Создайте метод `withdraw(amount)`, который списывает деньги со счёта:

   - сумма списания должна быть больше нуля;
   - сумма не должна превышать доступный баланс;
   - при нарушении условий необходимо вызвать `ValueError`.

7. Создайте метод `get_info()`, который возвращает строку:

   `Студент: Анна, баланс: 5000 руб.`

8. Продемонстрируйте создание объекта, пополнение и списание средств.

9. Проверьте, что при попытке списать больше денег, чем есть на счёте, возникает ошибка, а баланс остаётся прежним.

10. Сохраните решение в файле `student_account.py`.

## Тестирование результата

Для проверки решения создайте рядом файл `test_student_account.py`:

```python
import unittest

from student_account import StudentAccount


class TestStudentAccount(unittest.TestCase):

    def setUp(self):
        self.account = StudentAccount("Анна", 5000)

    def test_create_account(self):
        self.assertEqual(self.account.name, "Анна")
        self.assertEqual(self.account.get_balance(), 5000)

    def test_deposit(self):
        self.account.deposit(2000)

        self.assertEqual(
            self.account.get_balance(),
            7000
        )

    def test_withdraw(self):
        self.account.withdraw(1500)

        self.assertEqual(
            self.account.get_balance(),
            3500
        )

    def test_invalid_deposit(self):
        with self.assertRaises(ValueError):
            self.account.deposit(-100)

        with self.assertRaises(ValueError):
            self.account.deposit(0)

        self.assertEqual(self.account.get_balance(), 5000)

    def test_insufficient_balance(self):
        with self.assertRaises(ValueError):
            self.account.withdraw(6000)

        self.assertEqual(self.account.get_balance(), 5000)

    def test_negative_initial_balance(self):
        with self.assertRaises(ValueError):
            StudentAccount("Мария", -500)

    def test_private_attribute(self):
        self.assertFalse(
            hasattr(self.account, "__balance")
        )

        self.assertEqual(
            self.account._StudentAccount__balance,
            5000
        )

    def test_get_info(self):
        self.assertEqual(
            self.account.get_info(),
            "Студент: Анна, баланс: 5000 руб."
        )


if __name__ == "__main__":
    unittest.main()
```

Запуск тестов:

```bash
python -m unittest test_student_account.py -v
```

При правильной реализации должны успешно пройти восемь тестов.

Тесты проверяют создание объекта, работу с балансом, обработку некорректных значений, сохранение данных при ошибках и использование внутреннего атрибута.
