# 📝🎓 LaTeX шаблон для написания отчетов/дипломов/курсовых работ

Готовый шаблон, который оформлен по ГОСТу 2021. 

Для работы с шаблоном рекомендуется использовать Overleaf ([настройка редактора](#как-использовать-с-overleaf)).

- Главный документ - **[main.tex](https://github.com/Ninja-Official/Latex-Template-for-Report-Diploma-Thesis/blob/main/main.tex)**
- Компилятор - **XeLaTeX**

![Латех0](https://user-images.githubusercontent.com/50325702/144894501-31acd84e-14f4-4ffc-8ff9-b1396f0042c6.gif)


## Соответствие методическим указаниям РТУ МИРЭА (2022)

Шаблон приведён в соответствие с МУ «Требования к оформлению отчетов по практикам, курсовых работ и ВКР бакалавров и магистров» (Кириллина Ю.В., Лагунова А.Д., Бергер Е.Г., МИРЭА — Российский технологический университет, 2022), основанных на ГОСТ 7.32-2017. Полный текст методички — в [docs/methodical-guidelines-rtu-mirea-2022.pdf](docs/methodical-guidelines-rtu-mirea-2022.pdf).

Реализованные требования:

- Шрифт **Times New Roman**, размер **14 пт**.
- Полуторный межстрочный интервал, абзацный отступ **1,25 см**, выравнивание по ширине.
- Поля: левое **30 мм**, правое **10 мм**, верхнее и нижнее **20 мм**.
- Нумерация страниц — арабскими цифрами по центру внизу, TNR 12 пт; на титульном листе и содержании номер не печатается, но они входят в общую нумерацию.
- Заголовки: 1-й уровень — 18 пт, ВСЕ ПРОПИСНЫЕ, полужирный, с новой страницы; 2-й уровень — 16 пт; 3-й уровень — 14 пт.
- Подписи рисунков — под рисунком, формат «Рисунок N.N — Название» (тире, без точки в конце).
- Подписи таблиц — над таблицей, формат «Таблица N.N — Название».
- Подписи листингов — над листингом, формат «Листинг N.N — Название».
- Кавычки-«ёлочки» в русском тексте (через `csquotes`).
- Список источников — по ГОСТ Р 7.0.5-2008, нумерованный, ссылки в тексте в квадратных скобках.
- Заголовок списка — «Список использованных источников».
- Поддержка приложений с буквенным обозначением (А, Б, В, …) — см. `appendix.tex`.

### Зависимости TeX

Компилятор — **XeLaTeX**, для библиографии — **Biber** + пакет **biblatex-gost**.

Для Arch Linux:
```
sudo pacman -S texlive-bin texlive-latexextra texlive-bibtexextra biber
```

Для TeX Live (общий случай):
```
tlmgr install biblatex biblatex-gost biber titlesec fancyhdr csquotes minted lstfiracode
```

### Сборка

```
latexmk -xelatex -shell-escape main.tex
```

Флаг `-shell-escape` нужен для пакета `minted` (подсветка кода).

### Титульный лист

Титульный лист имеет утверждённую форму, выдаётся руководителем работы (МУ, разд. 1). Получите шаблон на кафедре, экспортируйте в PDF и положите как `titlepage.pdf` в корне проекта. Если файла нет, шаблон вставит заглушку с напоминанием.

Доступно изменение параметров в [Settings/format.tex](Settings/format.tex).


## Возможности шаблона

<details> 
  <summary>
    🏫 Подробный туториал по использованию внутри шаблона
  </summary>
  <br>
  <img 
       src="https://user-images.githubusercontent.com/50325702/155742346-74d66602-f10d-4a7a-833f-091c174c7f3e.png" 
       width="450"
       alt="Содержание туториала">
</details>

<details> 
  <summary>
    📄 Вставка собственного PDF документа в качестве титульного листа
  </summary>
  <br>
  <img 
       src="https://user-images.githubusercontent.com/50325702/144894563-c3377fda-2a5a-4262-bacd-c5b5fc9efa33.gif"
       alt="Демонстрация добавления титульно листа">
</details>

<details> 
  <summary>
    👀 Вставка рисунков
  </summary>
  <br>
  <img 
       src="https://user-images.githubusercontent.com/50325702/145111130-3bca7a9e-ff14-4b3b-820b-4b808f09b116.gif"
       alt="Демонстрация добавления рисунка">
</details>

<details> 
  <summary>
    📑 Оформление списка литературы
  </summary>
  <br>
  <img 
       src="https://user-images.githubusercontent.com/50325702/145111243-0860d62a-a901-4a1f-be7a-4ef646724369.gif"
       alt="Пример библиографического списка">
</details>

<details> 
  <summary>
    ⌨️ Вставка и подсветка листингов
  </summary>
  <br>
  <img 
       src="https://user-images.githubusercontent.com/50325702/145450070-765bb0b6-732e-4cc2-b240-679b989a1a4f.gif"
       alt="Пример вставки исходного кода из файла">
</details>


## Как использовать с Overleaf

1. Откройте [Overleaf](https://www.overleaf.com)
2. Нажмите на **New Project**, выберите **Upload Project**
3. Выгрузите .zip архив с шаблоном
4. **Menu** \ **Settings** \ **Compiler** \ **XeLaTeX**
5. Все готово к использованию.

![Латех4](https://user-images.githubusercontent.com/50325702/145113575-d8136e3b-f10b-43c8-a275-372a9f60deac.gif)


## Дополнительно

### Образовательные ресурсы

- [Learn LaTeX in 30 minutes](https://ru.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes)
- [Викиучебник](https://ru.wikibooks.org/wiki/LaTeX)

### ПО для LaTeX

#### Дистрибутивы пакетов с XeLaTeX компилятором

- [MiKTeX](https://miktex.org)

#### Редакторы исходного кода

- [Texmaker](https://www.xm1math.net/texmaker/)
- [TexStudio](https://www.texstudio.org)

#### WYSIWYM (То, что ты видишь, есть то, что ты имеешь в виду)

- [LyX](https://www.lyx.org)


## Авторы

* Разработчик [Stulk3](https://github.com/Stulk3)
* Спасибо [SyntOwl](https://github.com/SyntOwl) за подборку программ, 
* Спасибо [ValeryVerkhoturov](https://github.com/ValeryVerkhoturov) за помощь с шаблоном
