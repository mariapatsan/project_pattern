# Наследование

## Описание

Наследование — это механизм объектно-ориентированного программирования, который позволяет создавать новый класс на основе уже существующего.

Класс, от которого наследуются, называется родительским или базовым. Новый класс называется дочерним или производным.

Дочерний класс получает методы и атрибуты родительского класса и может добавлять собственные возможности.

Например, в университете есть разные участники учебного процесса: студенты и преподаватели. У них могут быть общие данные, например имя, но также есть и собственные характеристики.

## Ключевые особенности

- Наследование задаётся указанием родительского класса в круглых скобках: `class Child(Parent):`.
- Дочерний класс может использовать методы родительского класса без повторного написания кода.
- Дочерний класс может добавлять новые атрибуты и методы.
- Если в дочернем классе создать метод с таким же названием, он переопределит унаследованный метод.
- Функция `super()` позволяет обратиться к следующему методу в порядке наследования, в том числе к реализации родительского класса.
- Функция `isinstance()` позволяет проверить, относится ли объект к определённому классу или его подклассу.
- Функция `issubclass()` проверяет, является ли один класс подклассом другого.
- Python поддерживает не только одиночное, но и множественное наследование.

## Пример

```python
class UniversityMember:
    """Общий класс участника университета"""

    def __init__(self, name: str):
        self.name = name

    def introduce(self):
        return f"Меня зовут {self.name}"


class Student(UniversityMember):
    """Класс студента"""

    def __init__(self, name: str, group: str):
        super().__init__(name)
        self.group = group

    def introduce(self):
        return f"{super().introduce()}, я учусь в группе {self.group}"

    def study(self):
        return f"{self.name} изучает учебный материал"


student = Student("Анна", "2ПОО")

print(student.introduce())
print(student.study())

print(isinstance(student, Student))
print(isinstance(student, UniversityMember))
```

Результат выполнения:

```text
Меня зовут Анна, я учусь в группе 2ПОО
Анна изучает учебный материал
True
True
```

Шаги в программе:

1. `class UniversityMember:` — создаём родительский класс, который описывает участника университета.

2. `def __init__(self, name):` — создаём метод инициализации с общим атрибутом `name`.

3. `self.name = name` — сохраняем имя участника.

4. `def introduce(self):` — создаём общий метод представления.

5. `class Student(UniversityMember):` — создаём дочерний класс `Student`, наследующийся от `UniversityMember`.

6. `super().__init__(name)` — вызываем метод инициализации родительского класса для сохранения имени.

7. `self.group = group` — добавляем новый атрибут, который есть только у студента.

8. `def introduce(self):` в дочернем классе — переопределяем унаследованный метод.

9. `super().introduce()` — используем результат родительского метода и дополняем его информацией о группе.

10. `def study(self):` — создаём новый метод, характерный для студента.

11. `student = Student(...)` — создаём экземпляр дочернего класса.

12. `isinstance(student, UniversityMember)` — проверяем, что объект `Student` также относится к родительскому классу.

## Учебное задание

Создайте классы `UniversityEmployee` и `Teacher`, используя наследование.

Требования:

1. Создайте родительский класс `UniversityEmployee`.

2. В методе `__init__()` реализуйте атрибуты:

   - `name` (строка) — имя сотрудника;
   - `department` (строка) — название кафедры.

3. Создайте метод `get_info()`, который возвращает строку:

   `Сотрудник: Иван, кафедра: Информатика`

4. Создайте дочерний класс `Teacher`, наследующийся от `UniversityEmployee`.

5. Добавьте в `Teacher` атрибут `subject` — название преподаваемой дисциплины.

6. Используйте `super().__init__()` для инициализации имени и кафедры.

7. Переопределите метод `get_info()`, чтобы он возвращал строку:

   `Сотрудник: Иван, кафедра: Информатика, дисциплина: Python`

8. Добавьте метод `teach()`, возвращающий:

   `Иван проводит занятие по Python`

9. Создайте объект `Teacher` и продемонстрируйте работу всех методов.

10. Сохраните решение в файле `teacher.py`.

## Тестирование результата

Создайте файл `test_teacher.py`:

```python
import unittest
from teacher import UniversityEmployee, Teacher


class TestTeacher(unittest.TestCase):

    def test_parent(self):
        employee = UniversityEmployee("Иван", "Информатика")

        self.assertEqual(employee.name, "Иван")
        self.assertEqual(employee.department, "Информатика")
        self.assertEqual(
            employee.get_info(),
            "Сотрудник: Иван, кафедра: Информатика"
        )

    def test_inheritance(self):
        self.assertTrue(issubclass(Teacher, UniversityEmployee))

        teacher = Teacher("Иван", "Информатика", "Python")
        self.assertIsInstance(teacher, UniversityEmployee)

    def test_teacher_data(self):
        teacher = Teacher("Иван", "Информатика", "Python")

        self.assertEqual(teacher.name, "Иван")
        self.assertEqual(teacher.department, "Информатика")
        self.assertEqual(teacher.subject, "Python")

    def test_teacher_methods(self):
        teacher = Teacher("Иван", "Информатика", "Python")

        self.assertEqual(
            teacher.get_info(),
            "Сотрудник: Иван, кафедра: Информатика, дисциплина: Python"
        )
        self.assertEqual(
            teacher.teach(),
            "Иван проводит занятие по Python"
        )


if __name__ == "__main__":
    unittest.main()
```

Запуск тестов:

```bash
python -m unittest test_teacher.py -v
```

Если все четыре теста прошли успешно, значит дочерний класс правильно наследует общие данные и методы, а также реализует собственное поведение.
