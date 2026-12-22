# Сдача практики 2

[Официальный урок «Как сдать проект»](https://practicum.yandex.ru/learn/ap-physicalai-st/courses/c74d0814-5b1a-4f39-8f40-31145bfae2fd/sprints/1107068/topics/cb110426-afd4-4f2f-8e8d-fefe248a70fd/lessons/f187f88e-4503-4bca-b122-19f7fdd717a4/).

## 1. Публичный репозиторий GitHub

Создайте пустой публичный репозиторий на GitHub. Подойдёт имя `physical-ai-practice2`. Разверните `physical-ai-practice2-submission.zip` в отдельной папке и запустите из неё:

```bash
git init -b main
git status
git add .gitignore README.md CHECKLIST.md PUBLISH.md experiments assets logs
git status
git diff --cached --stat
git commit -m "Практика 2: эксперименты PPO на PandaPickCube"
```

После подстановки фактического URL нового репозитория:

```bash
git remote add origin https://github.com/USERNAME/physical-ai-practice2.git
git push -u origin main
```

Откройте URL репозитория в окне инкогнито. Проверьте, что README и ссылки на отчёты, графики и CSV открываются без входа.

## 2. Яндекс-документ

Создайте [Яндекс-документ](https://docs.yandex.ru/). Название — **«Фамилия Имя, вуз»**. Заполните текст для преподавателя:

```text
ФИО: [полностью]
Электронная почта, с которой прохожу обучение: [адрес]
Практика 2, курс «Физический ИИ»
Публичный репозиторий GitHub: [ссылка]
```

Выберите «Поделиться» → «Редактирование» и скопируйте ссылку на документ. Проверьте доступ по ссылке. Документ содержит адрес электронной почты, поэтому храните его отдельно от публичного репозитория.

## 3. Форма Практикума

В [форме сдачи](https://forms.yandex.ru/surveys/13886455.221832428862616f9d93e931bf8ed4c32b05829c) выберите свой вуз и преподавателя. Вставьте ссылку на Яндекс-документ и отправьте форму.
