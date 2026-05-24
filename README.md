# Лабораторная работа №7

## Task 1. Разработка приложений для обработки графики, анимации и жестов на языке Objective-C и Swift

---

## Цель работы

Изучить разработку мобильных приложений на платформе iOS в среде Xcode, освоить создание графических приложений, работу с обработкой касаний и жестов пользователя, а также научиться использовать язык Objective-C и Swift при разработке мобильных приложений.

---

# Task 1. Разработка мобильного приложения с функцией рисования на языке Objective-C

## Цель задания

Разработать iOS-приложение на языке Objective-C, позволяющее выполнять рисование на экране устройства при помощи касаний пользователя.

---

## Ход выполнения работы

### 1. Создание проекта в Xcode

В среде разработки Xcode был создан новый проект типа iOS App с использованием языка программирования Objective-C и интерфейса Storyboard.

<img width="812" height="469" alt="2" src="https://github.com/user-attachments/assets/e660908d-d5a0-44c4-9376-097438aeb6b2" />


---

### 2. Настройка параметров проекта

При создании проекта были указаны:

* название приложения;
* язык Objective-C;
* интерфейс Storyboard;
* отключена опция Core Data.

<img width="743" height="532" alt="3" src="https://github.com/user-attachments/assets/7f970e54-cf93-41ac-8ebf-9324ead0c6c3" />


---

### 3. Открытие рабочего проекта

После создания проекта была открыта основная рабочая область Xcode с файлами проекта и интерфейсом приложения.

<img width="1409" height="910" alt="4" src="https://github.com/user-attachments/assets/9e44668e-e856-49aa-a101-577582f9fc05" />


---

### 4. Создание интерфейса приложения

В файле Main.storyboard был создан графический интерфейс приложения. На экран iPhone был добавлен объект UIImageView, который использовался как область для рисования.

<img width="1413" height="914" alt="6" src="https://github.com/user-attachments/assets/d1b6a990-2d87-4255-8c2a-31ed78db968c" />


---

### 5. Создание связи между интерфейсом и кодом

Для объекта UIImageView была создана связь IBOutlet с контроллером ViewController.

В проект был добавлен следующий элемент:

```objectivec id="l1c9q1"
@property (strong, nonatomic) IBOutlet UIImageView *canvas;
```

<img width="1503" height="902" alt="8" src="https://github.com/user-attachments/assets/7dec1f0e-5eb2-4ea2-b53d-4903434f53a1" />


<img width="1920" height="1080" alt="9" src="https://github.com/user-attachments/assets/2d7f3af5-e0ce-4805-bdba-f502c1c7c78d" />


---

### 6. Реализация логики рисования

Для обработки касаний пользователя были реализованы методы:

* touchesBegan
* touchesMoved

Метод touchesBegan сохраняет начальную точку касания пользователя.

Метод touchesMoved отвечает за рисование линии между предыдущей и текущей точкой касания.

Для хранения координат предыдущей точки использовалась переменная типа CGPoint.

<img width="1920" height="1080" alt="12" src="https://github.com/user-attachments/assets/435fa6f2-4a2c-4222-9256-5e38a4136f57" />


---

### 7. Запуск приложения

После завершения написания кода проект был успешно собран и запущен на iOS Simulator.


---

### 8. Проверка работы приложения

В результате работы программы приложение корректно обрабатывает касания пользователя и позволяет рисовать линии красного цвета на экране устройства.

<img width="1920" height="1080" alt="13" src="https://github.com/user-attachments/assets/4bd8df34-52e2-498d-85ab-5b549e73c9c0" />


# Task 2. Создание iOS-приложения на языке Swift с использованием жестов

## Цель задания

Разработать мобильное приложение на языке Swift, которое обрабатывает различные жесты пользователя и изменяет цвет фона экрана в зависимости от выполненного жеста.

---

## Ход выполнения работы

### 1. Создание интерфейса приложения

В файле Main.storyboard был создан интерфейс приложения. На экран приложения был добавлен объект Label, который используется для отображения информации о жестах пользователя.

<img width="1920" height="1080" alt="13" src="https://github.com/user-attachments/assets/c99c3e5e-6bcd-4f85-ae04-926361ed87b2" />


---

### 2. Реализация логики обработки жестов

В файле ViewController.swift была реализована обработка жестов пользователя с помощью Gesture Recognizer.

В приложении были реализованы следующие жесты:

* обычное касание (Tap Gesture);
* долгое нажатие (Long Press Gesture).

Для обработки жестов были созданы соответствующие методы, которые изменяют цвет фона экрана приложения.

При обычном касании фон приложения изменяется на зелёный цвет.

При долгом нажатии фон приложения изменяется на оранжевый цвет.

Также в консоль выводится информация о выполненном жесте.

Использованный код:

```swift id="hjffx7"
import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        // Создание обычного нажатия
        let tapGesture = UITapGestureRecognizer(target: self, action: #selector(handleTap))
        view.addGestureRecognizer(tapGesture)

        // Создание долгого нажатия
        let longPressGesture = UILongPressGestureRecognizer(target: self, action: #selector(handleLongPress))

        longPressGesture.minimumPressDuration = 0.5
        view.addGestureRecognizer(longPressGesture)
    }

    // Обработка обычного нажатия
    @objc func handleTap() {
        view.backgroundColor = .green
        print("Сработало обычное нажатие")
    }

    // Обработка долгого нажатия
    @objc func handleLongPress(gesture: UILongPressGestureRecognizer) {

        if gesture.state == .began {
            view.backgroundColor = .orange
            print("Сработало долгое нажатие")
        }
    }
}
```

<img width="1280" height="832" alt="14" src="https://github.com/user-attachments/assets/aedd5ca8-4100-43bc-83e9-a40faef1f30b" />


---

### 3. Запуск приложения

После завершения написания кода проект был успешно собран и запущен в iOS Simulator.

При нажатии на экран фон приложения меняется на зелёный цвет.

<img width="1920" height="1080" alt="14 1" src="https://github.com/user-attachments/assets/1e1dac22-09ef-45c0-9695-53933439a591" />


---

### 4. Проверка обработки долгого нажатия

Была проверена работа Long Press Gesture.

При удерживании пальца на экране фон приложения изменяется на оранжевый цвет.

<img width="1920" height="1080" alt="14 2" src="https://github.com/user-attachments/assets/d98c0a27-e1f1-4f18-8f3e-5d7c021ec845" />


---

## Вывод

В ходе выполнения лабораторной работы было разработано iOS-приложение на языке Swift с использованием Gesture Recognizer. Были изучены основы обработки жестов пользователя, работа с элементами интерфейса в Xcode, а также изменение параметров интерфейса приложения при взаимодействии пользователя с экраном устройства.

