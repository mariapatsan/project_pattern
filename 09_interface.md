# Интерфейс

## Описание

Интерфейс — это описание набора методов, которые должны поддерживать классы, реализующие определённое поведение.

Интерфейс определяет, **что должен уметь объект**, но не обязательно указывает, как именно должны выполняться эти действия.

Например, в университете студенты могут получать уведомления разными способами: через электронную почту или SMS. При этом у каждого способа должен быть общий метод отправки сообщения.

Использование интерфейса позволяет работать с разными объектами через одинаковые методы.

## Ключевые особенности

- В Python нет отдельного ключевого слова `interface`, как в некоторых других языках программирования.
- Один из способов описания интерфейса — использование абстрактного базового класса `ABC` из модуля `abc`.
- Декоратор `@abstractmethod` позволяет объявить метод, который должны реализовать конкретные подклассы.
- Нельзя создать экземпляр абстрактного класса, если в нём остались нереализованные абстрактные методы.
- Классы, наследующие интерфейс, должны реализовать его обязательные методы, чтобы их экземпляры можно было создать.
- Python поддерживает *duck typing*: объект может использоваться по его поведению, даже если он формально не наследуется от определённого интерфейса.
- Для описания структурных интерфейсов в Python также существует `Protocol` из модуля `typing`.
- Интерфейсы упрощают замену одной реализации другой.

## Пример

```python
from abc import ABC, abstractmethod


class Notification(ABC):
    """Интерфейс для отправки уведомлений"""

    @abstractmethod
    def send(self, message: str) -> str:
        pass


class EmailNotification(Notification):
    """Уведомление по электронной почте"""

    def send(self, message: str) -> str:
        return f"Email: {message}"


class SMSNotification(Notification):
    """Уведомление через SMS"""

    def send(self, message: str) -> str:
        return f"SMS: {message}"


def notify_student(
    notification: Notification,
    message: str
):
    return notification.send(message)


email = EmailNotification()
sms = SMSNotification()

print(notify_student(email, "Завтра экзамен"))
print(notify_student(sms, "Изменилось расписание"))

print(isinstance(email, Notification))
print(isinstance(sms, Notification))
```

Результат выполнения:

```text
Email: Завтра экзамен
SMS: Изменилось расписание
True
True
```

Шаги в программе:

1. `from abc import ABC, abstractmethod` — подключаем инструменты для создания абстрактных классов и методов.

2. `class Notification(ABC):` — создаём абстрактный класс, который задаёт общий интерфейс уведомлений.

3. `@abstractmethod` — указываем, что метод `send()` является обязательным для конкретных подклассов.

4. `def send(self, message: str) -> str:` — объявляем метод, который принимает сообщение и возвращает строку.

5. `class EmailNotification(Notification):` — создаём класс для отправки уведомлений по электронной почте.

6. `def send(self, message):` — реализуем метод интерфейса в первом дочернем классе.

7. `return f"Email: {message}"` — возвращаем сообщение с обозначением способа отправки.

8. `class SMSNotification(Notification):` — создаём второй класс, реализующий тот же интерфейс.

9. `return f"SMS: {message}"` — задаём другую реализацию метода `send()`.

10. `def notify_student(notification, message):` — создаём общую функцию отправки уведомлений.

11. `notification.send(message)` — вызываем метод переданного объекта без проверки его конкретного класса.

12. `email = EmailNotification()` — создаём объект для уведомлений по электронной почте.

13. `sms = SMSNotification()` — создаём объект для SMS-уведомлений.

14. `notify_student(email, ...)` — используем первую реализацию интерфейса.

15. `notify_student(sms, ...)` — используем вторую реализацию того же интерфейса.

16. `isinstance(email, Notification)` — проверяем, что объект относится к абстрактному базовому классу.

Таким образом, интерфейс позволяет использовать разные классы через единый набор методов.

## Учебное задание

Создайте систему получения учебных материалов в университете с использованием интерфейса.

Студенты могут получать материалы в двух форматах: PDF и текстовый документ. Каждый формат должен поддерживать общий метод получения содержимого.

Требования:

1. Подключите `ABC` и `abstractmethod` из модуля `abc`.

2. Создайте абстрактный класс `StudyMaterial`.

3. Объявите в нём абстрактный метод `get_content()`, который должен возвращать строку.

4. Создайте класс `PDFMaterial`, наследующийся от `StudyMaterial`.

5. Реализуйте в `PDFMaterial` метод `get_content()`, возвращающий:

   `PDF: Лекция по Python`

6. Создайте класс `TextMaterial`, также наследующийся от `StudyMaterial`.

7. Реализуйте в `TextMaterial` метод `get_content()`, возвращающий:

   `TXT: Лекция по Python`

8. Создайте функцию `show_material(material)`, которая:

   - принимает объект, реализующий интерфейс `StudyMaterial`;
   - вызывает у него метод `get_content()`;
   - возвращает полученную строку.

9. Продемонстрируйте работу функции с объектами обоих классов.

10. Проверьте, что нельзя создать объект абстрактного класса `StudyMaterial`.

11. Сохраните решение в файле `study_material.py`.

## Тестирование результата

Для проверки решения создайте рядом файл `test_study_material.py`:

```python
import unittest
import inspect

from study_material import (
    StudyMaterial,
    PDFMaterial,
    TextMaterial,
    show_material
)


class TestStudyMaterial(unittest.TestCase):

    def test_abstract_class(self):
        self.assertTrue(
            inspect.isabstract(StudyMaterial)
        )

        with self.assertRaises(TypeError):
            StudyMaterial()

    def test_inheritance(self):
        self.assertTrue(
            issubclass(PDFMaterial, StudyMaterial)
        )
        self.assertTrue(
            issubclass(TextMaterial, StudyMaterial)
        )

    def test_pdf_material(self):
        material = PDFMaterial()

        self.assertEqual(
            material.get_content(),
            "PDF: Лекция по Python"
        )

    def test_text_material(self):
        material = TextMaterial()

        self.assertEqual(
            material.get_content(),
            "TXT: Лекция по Python"
        )

    def test_show_material(self):
        pdf = PDFMaterial()
        text = TextMaterial()

        self.assertEqual(
            show_material(pdf),
            "PDF: Лекция по Python"
        )
        self.assertEqual(
            show_material(text),
            "TXT: Лекция по Python"
        )


if __name__ == "__main__":
    unittest.main()
```

Запуск тестов:

```bash
python -m unittest test_study_material.py -v
```

При правильной реализации должны успешно пройти пять тестов.

Тесты проверяют наличие абстрактного интерфейса, наследование, реализацию обязательного метода и работу общей функции с разными классами.
