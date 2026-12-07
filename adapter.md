# **Адаптер (Adapter)**

## **1. Категория паттерна**

**Адаптер (Adapter)** — структурный паттерн проектирования.

Он позволяет объектам с несовместимыми интерфейсами взаимодействовать друг с другом. Адаптер выступает посредником между двумя объектами: он преобразует запросы одного объекта в формат, понятный другому.

Например, в университете может использоваться новая система электронного расписания, которая ожидает получать информацию в определённом формате. Однако старый модуль расписания предоставляет данные другим способом. Чтобы не изменять существующий модуль, можно создать адаптер, который преобразует его данные в нужный формат.

## **2. В каких случаях используется**

- Когда необходимо использовать существующий класс, интерфейс которого не подходит для новой программы.
- Когда нужно объединить несколько систем с разными способами взаимодействия.
- Когда требуется подключить старый программный модуль к новой системе.
- Когда необходимо использовать стороннюю библиотеку с несовместимым интерфейсом.
- Когда нужно преобразовать данные или вызовы методов из одного формата в другой.

**Особенность Python:** адаптер можно реализовать с помощью обычного класса, который принимает объект другого класса и предоставляет совместимый интерфейс. Для этого часто используется композиция — хранение объекта внутри адаптера.

## **3. Ошибки при использовании**

- Изменение исходного класса вместо создания отдельного адаптера, хотя это может нарушить работу других частей программы.
- Неправильное преобразование данных между интерфейсами.
- Несоответствие названий или параметров методов ожидаемому интерфейсу.
- Создание адаптера, который не полностью реализует необходимые операции исходного объекта.
- Использование паттерна там, где достаточно простого вызова метода или преобразования значения.

## **4. Схема паттерна**

\_r_14t\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_14t\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_14t\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_14t\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_14t\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14t\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_14t\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_14t\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_14t\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_14t\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_14t\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_14t\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_14t\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_14t\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_14t\_ p{margin:0;}#chatgpt-mermaid-\_r_14t\_ g.classGroup text{fill:rgb(83, 154, 248);stroke:none;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:10px;}#chatgpt-mermaid-\_r_14t\_ g.classGroup text .title{font-weight:bolder;}#chatgpt-mermaid-\_r_14t\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14t\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14t\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_14t\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_14t\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14t\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14t\_ .nodeLabel,#chatgpt-mermaid-\_r_14t\_ .edgeLabel{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14t\_ .noteLabel .nodeLabel,#chatgpt-mermaid-\_r_14t\_ .noteLabel .edgeLabel{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14t\_ .edgeLabel .label rect{fill:rgb(222, 234, 251);}#chatgpt-mermaid-\_r_14t\_ .label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14t\_ .labelBkg{background:rgb(222, 234, 251);}#chatgpt-mermaid-\_r_14t\_ .edgeLabel .label span{background:rgb(222, 234, 251);}#chatgpt-mermaid-\_r_14t\_ .classTitle{font-weight:bolder;}#chatgpt-mermaid-\_r_14t\_ .node rect,#chatgpt-mermaid-\_r_14t\_ .node circle,#chatgpt-mermaid-\_r_14t\_ .node ellipse,#chatgpt-mermaid-\_r_14t\_ .node polygon,#chatgpt-mermaid-\_r_14t\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ .divider{stroke:rgb(83, 154, 248);stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ g.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_14t\_ g.classGroup rect{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_14t\_ g.classGroup line{stroke:rgb(83, 154, 248);stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ .classLabel .box{stroke:none;stroke-width:0;fill:rgb(222, 234, 251);opacity:0.5;}#chatgpt-mermaid-\_r_14t\_ .classLabel .label{fill:rgb(83, 154, 248);font-size:10px;}#chatgpt-mermaid-\_r_14t\_ .relation{stroke:rgb(143, 143, 143);stroke-width:1;fill:none;}#chatgpt-mermaid-\_r_14t\_ .dashed-line{stroke-dasharray:3;}#chatgpt-mermaid-\_r_14t\_ .dotted-line{stroke-dasharray:1 2;}#chatgpt-mermaid-\_r_14t\_ [id$="-compositionStart"],#chatgpt-mermaid-\_r_14t\_ .composition{fill:rgb(143, 143, 143)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ [id$="-compositionEnd"],#chatgpt-mermaid-\_r_14t\_ .composition{fill:rgb(143, 143, 143)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ [id$="-dependencyStart"],#chatgpt-mermaid-\_r_14t\_ .dependency{fill:rgb(143, 143, 143)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ [id$="-dependencyEnd"],#chatgpt-mermaid-\_r_14t\_ .dependency{fill:rgb(143, 143, 143)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ [id$="-extensionStart"],#chatgpt-mermaid-\_r_14t\_ .extension{fill:transparent!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ [id$="-extensionEnd"],#chatgpt-mermaid-\_r_14t\_ .extension{fill:transparent!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ [id$="-aggregationStart"],#chatgpt-mermaid-\_r_14t\_ .aggregation{fill:transparent!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ [id$="-aggregationEnd"],#chatgpt-mermaid-\_r_14t\_ .aggregation{fill:transparent!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ [id$="-lollipopStart"],#chatgpt-mermaid-\_r_14t\_ .lollipop{fill:rgb(222, 234, 251)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ [id$="-lollipopEnd"],#chatgpt-mermaid-\_r_14t\_ .lollipop{fill:rgb(222, 234, 251)!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_14t\_ .edgeTerminals{font-size:11px;line-height:initial;}#chatgpt-mermaid-\_r_14t\_ .classTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14t\_ .edgeLabel[data-look="neo"]{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_14t\_ .edgeLabel[data-look="neo"] p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_14t\_ .edgeLabel[data-look="neo"] rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_14t\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_14t\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_14t\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_14t\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_14t\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_14t\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_14t\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_14t\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_14t\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_14t\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Client+get_schedule()«interface»Target+get_schedule()Adapter-old_system+get_schedule()OldScheduleSystem+show_lessons()используетпреобразует вызовы

Клиент обращается к адаптеру через ожидаемый интерфейс `Target`. Адаптер преобразует вызов `get_schedule()` в вызов метода старой системы `show_lessons()` и возвращает результат в нужном формате.

## **5. Формулировка задачи**

Разработать программу для взаимодействия новой системы расписания университета со старым модулем хранения учебных занятий.

Старая система предоставляет расписание с помощью метода `show_lessons()`, а новая система ожидает метод `get_schedule()`.

Необходимо создать адаптер, который позволит новой системе получать расписание из старого модуля без изменения его исходного кода.

## **6. Решение задачи**

```
class OldScheduleSystem:
    """Старая система хранения расписания"""

    def show_lessons(self) -> list[str]:
        return [
            "09:00 — Программирование",
            "10:40 — Математика",
            "12:20 — Информатика"
        ]


class ScheduleAdapter:
    """Адаптер для старой системы расписания"""

    def __init__(self, old_system: OldScheduleSystem) -> None:
        self.old_system = old_system

    def get_schedule(self) -> list[str]:
        return self.old_system.show_lessons()


class University:
    """Новая система университета"""

    def __init__(self, schedule: ScheduleAdapter) -> None:
        self.schedule = schedule

    def show_schedule(self) -> None:
        lessons = self.schedule.get_schedule()

        print("Расписание занятий:")
        for lesson in lessons:
            print(lesson)


# Создаём старую систему расписания
old_system = OldScheduleSystem()

# Создаём адаптер
adapter = ScheduleAdapter(old_system)

# Передаём адаптер новой системе университета
university = University(adapter)

# Выводим расписание
university.show_schedule()```

Результат выполнения:

```
Расписание занятий:
09:00 — Программирование
10:40 — Математика
12:20 — Информатика
```

**Шаги в программе:**

1. `class OldScheduleSystem:` — создаём класс старой системы хранения расписания.
2. `def show_lessons(self) -> list[str]:` — реализуем метод, который возвращает список учебных занятий.
3. `class ScheduleAdapter:` — создаём класс-адаптер, который обеспечивает совместимость старой системы с новой.
4. `def __init__(self, old_system: OldScheduleSystem) -> None:` — создаём конструктор, принимающий объект старой системы и сохраняющий его внутри адаптера.
5. `def get_schedule(self) -> list[str]:` — создаём метод с интерфейсом, который ожидает новая система.
6. `return self.old_system.show_lessons()` — вызываем метод старой системы и возвращаем полученное расписание через новый интерфейс.
7. `class University:` — создаём класс новой системы университета.
8. `def __init__(self, schedule: ScheduleAdapter) -> None:` — передаём адаптер в новую систему и сохраняем его в атрибуте `schedule`.
9. `def show_schedule(self) -> None:` — создаём метод для отображения расписания.
10. `lessons = self.schedule.get_schedule()` — получаем расписание через интерфейс адаптера, не обращаясь напрямую к старой системе.
11. `for lesson in lessons:` — перебираем полученные занятия и выводим каждое из них.
12. `old_system = OldScheduleSystem()` — создаём объект старой системы расписания.
13. `adapter = ScheduleAdapter(old_system)` — создаём адаптер и передаём ему старую систему.
14. `university = University(adapter)` — создаём объект университета и передаём ему адаптер.
15. `university.show_schedule()` — вызываем отображение расписания. Новая система получает данные через адаптер, который самостоятельно обращается к старому модулю.

Таким образом, паттерн «Адаптер» позволяет использовать старую систему расписания в новой программе без изменения её исходного кода.

## **7. Учебное задание**

Создайте программу для взаимодействия новой информационной системы университета со старым модулем учёта оценок с использованием паттерна **«Адаптер»**.

В университете используется старая система, которая предоставляет оценки студентов с помощью метода `show_grades()`. Новая информационная система ожидает получать оценки через метод `get_grades()`.

Необходимо реализовать адаптер, который позволит новой системе получать оценки из старого модуля.

**Требования:**

1. Создайте класс `OldGradeSystem`.
2. Реализуйте метод `show_grades()`, который возвращает список оценок студента (`list[int]`).
3. Создайте класс `GradeAdapter`, который будет адаптировать старую систему к новой.
4. В методе `__init__()` класса `GradeAdapter` добавьте атрибут `old_system`, в котором будет храниться объект класса `OldGradeSystem`.
5. Создайте метод `get_grades()`, который вызывает метод `show_grades()` старой системы и возвращает полученный список оценок.
6. Создайте класс `UniversitySystem`, который представляет новую информационную систему университета.
7. В конструкторе `UniversitySystem` предусмотрите возможность передачи объекта `GradeAdapter`.
8. Создайте метод `show_student_grades()`, который получает оценки через метод `get_grades()` и выводит их на экран.
9. Создайте объект старой системы, передайте его адаптеру, а затем передайте адаптер новой информационной системе.
10. Вызовите метод `show_student_grades()` и убедитесь, что новая система успешно получает оценки из старого модуля.
11. Добавьте аннотации типов для атрибутов, параметров и возвращаемых значений методов.
12. Сохраните решение в файле `student_adapter.py`.

### **Тестирование результата**

Для проверки решения создайте рядом файл `test_student_adapter.py` и вставьте следующий код:

```
import unittest

from student_adapter import (
    OldGradeSystem,
    GradeAdapter,
    UniversitySystem
)


class TestStudentAdapter(unittest.TestCase):

    def setUp(self):
        self.old_system = OldGradeSystem()
        self.adapter = GradeAdapter(self.old_system)
        self.university = UniversitySystem(self.adapter)

    def test_old_system(self):
        self.assertEqual(
            self.old_system.show_grades(),
            [5, 4, 5, 3]
        )

    def test_adapter(self):
        self.assertIs(
            self.adapter.old_system,
            self.old_system
        )

        self.assertEqual(
            self.adapter.get_grades(),
            [5, 4, 5, 3]
        )

    def test_adapter_returns_list(self):
        grades = self.adapter.get_grades()

        self.assertIsInstance(grades, list)
        self.assertTrue(
            all(isinstance(grade, int) for grade in grades)
        )

    def test_university_system(self):
        self.assertIs(
            self.university.schedule,
            self.adapter
        )

        self.assertEqual(
            self.university.schedule.get_grades(),
            [5, 4, 5, 3]
        )

    def test_adapter_uses_old_system(self):
        self.assertEqual(
            self.adapter.get_grades(),
            self.old_system.show_grades()
        )


if __name__ == "__main__":
    unittest.main()
```

Запуск тестов:

```
python -m unittest test_student_adapter.py -v
```

Для успешного прохождения тестов метод `show_grades()` класса `OldGradeSystem` должен возвращать:

```
[5, 4, 5, 3]
```

Тесты проверяют работу старой системы, правильность преобразования интерфейса адаптером, передачу объекта между классами и получение оценок новой информационной системой.
