# Множественное наследование

## Описание

Множественное наследование — это возможность создавать класс, который одновременно наследуется от нескольких родительских классов.

В таком случае дочерний класс может использовать методы и атрибуты разных родителей.

Например, в университете студент может одновременно пользоваться электронной библиотекой и системой просмотра оценок. Можно создать отдельные классы для этих возможностей, а затем объединить их в одном классе личного кабинета студента.

## Ключевые особенности

- В Python можно указать несколько родительских классов: `class Child(Parent1, Parent2):`.
- Дочерний класс получает доступ к методам всех указанных родительских классов.
- Если в разных родителях есть методы с одинаковыми именами, Python выбирает метод в соответствии с порядком поиска MRO.
- MRO расшифровывается как *Method Resolution Order* — порядок разрешения методов.
- Посмотреть порядок поиска можно с помощью `ClassName.mro()`.
- Функция `super()` учитывает MRO, а не просто обращается к первому родителю.
- При сложном множественном наследовании родительские классы должны правильно взаимодействовать, чтобы не возникало конфликтов и повторной инициализации.

## Пример

```python
class LibraryAccess:
    """Доступ к электронной библиотеке"""

    def open_library(self):
        return "Электронная библиотека открыта"


class GradeAccess:
    """Доступ к оценкам студента"""

    def show_grades(self):
        return "Оценки студента доступны"


class StudentPortal(LibraryAccess, GradeAccess):
    """Студенческий портал с двумя возможностями"""

    def __init__(self, name: str):
        self.name = name

    def show_profile(self):
        return f"Личный кабинет: {self.name}"


student = StudentPortal("Анна")

print(student.show_profile())
print(student.open_library())
print(student.show_grades())

print(isinstance(student, LibraryAccess))
print(isinstance(student, GradeAccess))

print([cls.__name__ for cls in StudentPortal.mro()])
```

Результат выполнения:

```text
Личный кабинет: Анна
Электронная библиотека открыта
Оценки студента доступны
True
True
['StudentPortal', 'LibraryAccess', 'GradeAccess', 'object']
```

Шаги в программе:

1. `class LibraryAccess:` — создаём первый родительский класс для работы с электронной библиотекой.

2. `def open_library(self):` — создаём метод открытия библиотеки.

3. `class GradeAccess:` — создаём второй родительский класс для просмотра оценок.

4. `def show_grades(self):` — создаём метод просмотра результатов обучения.

5. `class StudentPortal(LibraryAccess, GradeAccess):` — создаём класс, наследующийся сразу от двух родителей.

6. `def __init__(self, name):` — определяем метод инициализации студенческого портала.

7. `self.name = name` — сохраняем имя студента.

8. `def show_profile(self):` — добавляем собственный метод дочернего класса.

9. `student = StudentPortal("Анна")` — создаём объект студенческого портала.

10. `student.open_library()` — вызываем метод, полученный от первого родителя.

11. `student.show_grades()` — вызываем метод, полученный от второго родителя.

12. `isinstance()` — проверяем, что объект относится к обоим родительским классам.

13. `StudentPortal.mro()` — получаем порядок, в котором Python ищет методы класса.

## Учебное задание

Создайте класс `StudentDashboard`, который объединяет функции расписания занятий и просмотра домашних заданий.

Требования:

1. Создайте первый родительский класс `ScheduleAccess`.

2. Добавьте в него метод `get_schedule()`, который возвращает строку:

   `Расписание занятий доступно`

3. Создайте второй родительский класс `HomeworkAccess`.

4. Добавьте в него метод `get_homework()`, который возвращает строку:

   `Домашние задания доступны`

5. Создайте класс `StudentDashboard`, который наследуется от `ScheduleAccess` и `HomeworkAccess` именно в таком порядке.

6. В методе `__init__()` создайте атрибут `name` — имя студента.

7. Добавьте метод `get_profile()`, который возвращает строку:

   `Личный кабинет студента: Анна`

8. Продемонстрируйте вызовы методов обоих родительских классов через объект `StudentDashboard`.

9. Выведите порядок поиска методов с помощью `StudentDashboard.mro()`.

10. Сохраните решение в файле `student_dashboard.py`.

## Тестирование результата

Создайте файл `test_student_dashboard.py`:

```python
import unittest

from student_dashboard import (
    ScheduleAccess,
    HomeworkAccess,
    StudentDashboard
)


class TestStudentDashboard(unittest.TestCase):

    def test_inheritance(self):
        self.assertTrue(
            issubclass(StudentDashboard, ScheduleAccess)
        )
        self.assertTrue(
            issubclass(StudentDashboard, HomeworkAccess)
        )

    def test_profile(self):
        student = StudentDashboard("Анна")

        self.assertEqual(student.name, "Анна")
        self.assertEqual(
            student.get_profile(),
            "Личный кабинет студента: Анна"
        )

    def test_parent_methods(self):
        student = StudentDashboard("Анна")

        self.assertEqual(
            student.get_schedule(),
            "Расписание занятий доступно"
        )
        self.assertEqual(
            student.get_homework(),
            "Домашние задания доступны"
        )

    def test_mro(self):
        names = [
            cls.__name__
            for cls in StudentDashboard.mro()
        ]

        self.assertEqual(
            names,
            [
                "StudentDashboard",
                "ScheduleAccess",
                "HomeworkAccess",
                "object"
            ]
        )


if __name__ == "__main__":
    unittest.main()
```

Запуск тестов:

```bash
python -m unittest test_student_dashboard.py -v
```

Если все четыре теста прошли успешно, значит класс корректно использует возможности обоих родителей, а порядок наследования соответствует заданию.
