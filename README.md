Вот краткий и структурированный отчёт по проделанной работе (**Практики 16_1 – 16_6**) в формате **«Что сделано → Где находится в коде»**:

---

### 1. Модель данных и список пользователей (`16_1`)
* **Класс пользователя с полями имени, статуса и возраста** → `User.java` (поля `Name`, `State`, `Age`, конструктор, геттеры и сеттеры).
* **Разметка одной карточки пользователя** → `res/layout/item_user.xml` (`NameTextView`, `StateTextView`).
* **Адаптер для заполнения `ListView` данными** → `MainActivity.java`, внутренний класс `UserListAdapter extends BaseAdapter` (методы `getCount()`, `getItem()`, `getItemId()`, `getView()`), инициализация в `Init()`.
* **Отключение стандартной верхней панели (ActionBar)** → `res/values/themes/themes.xml` и `values-night/themes.xml` (`parent="Theme.AppCompat.Light.NoActionBar"`).

### 2. Панель просмотра профиля и альбомная вёрстка (`16_2`)
* **Панель подробной информации о пользователе и кнопка «Назад»** → `res/layout/activity_main.xml` (`FrameLayout` с `id="@+id/userPanel"`, скрытый по умолчанию через `android:visibility="gone"`, иконка `res/drawable/ic_baseline_keyboard_backspace_24.xml`, кнопка с `onClick="BackToList"`).
* **Логика открытия/закрытия панели при нажатии на элемент списка** → `MainActivity.java` (обработчик `currentView.setOnClickListener(...)` в `getView()`, методы `InitPanel(User item)`, `UserVisibility(boolean visible)`, `BackToList(View view)`).
* **Горизонтальная (двухколоночная) версия экрана** → `res/layout-land/activity_main.xml` (горизонтальный `LinearLayout` с весами `layout_weight="1"` для списка слева и панели профиля с подсказкой «Выберите пользователя» справа).

### 3. Статусы подключения и оформление карточек (`16_3`)
* **Поле состояния сети (`0` — офлайн, `1` — онлайн, `2` — отошёл)** → `User.java` (поле `StateSignal`, `getStateSignal()`, `setStateSignal()`), начальные пользователи в `UserStaticInfo.java` (`AddUsersInList()`).
* **Фигуры и цвета для фона карточек, рамки и индикатора статуса** → `res/values/colors.xml` и файлы в `res/drawable/` (`back_smoke_round.xml`, `back_black_round.xml`, `back_offline.xml`, `back_online.xml`, `back_departed.xml`).
* **Переключение цвета кружка-индикатора под каждого пользователя** → `res/layout/item_user.xml` (`FrameLayout` с `id="@+id/StateRound"`) и `MainActivity.java` (`switch (currentUser.getStateSignal())` внутри `getView()`).
* **Прозрачный разделитель между карточками** → `res/layout/activity_main.xml` и `res/layout-land/activity_main.xml` (`android:divider="@android:color/transparent"`).

### 4. Экран редактирования профиля и передача данных (`16_4`)
* **Статическое хранилище списка пользователей и ключ передачи позиции** → `UserStaticInfo.java` (`public static List<User> users`, константа `POSITION = "position"`).
* **Вторая активность редактирования пользователя** → `UserActivity.java` и `res/layout/activity_user.xml` (поля ввода `NameTextView`, `StateTextView`, кнопка назад `Back()`, кнопка сохранения с фоном `res/drawable/back_round_smoke_top.xml`, строки в `res/values/strings.xml`).
* **Открытие профиля по позиции из списка** → `MainActivity.java` (`GoToUserProfile(int position)` с `intent.putExtra(POSITION, position)`) и получение данных в `UserActivity.java` (`onCreate()`, `Init()`, `setUserInfo()`).
* **Запрет поворота экрана на форме редактирования** → `AndroidManifest.xml` (`android:screenOrientation="portrait"` для `.UserActivity`).

### 5. Сохранение изменений и обновление интерфейса (`16_5`)
* **Кнопка перехода к редактированию (иконка карандаша)** → `res/drawable/ic_baseline_edit_24.xml`, добавлена в `activity_main.xml` и `land/activity_main.xml` (`onClick="EditUser"`).
* **Запоминание выбранного пользователя и переход в редактор** → `MainActivity.java` (поле `positionActiveUser`, метод `EditUser(View view)`).
* **Поле возраста и мгновенное обновление списка и панели после сохранения** → `res/layout/activity_user.xml` (`AgeTextView`), `UserActivity.java` (метод `Save(View view)`), `MainActivity.java` (статический метод `UpdateListAndUserPanel(User user)`).

### 6. Стили, доработка UI и защита от ошибок ввода (`16_6`)
* **Обёртка поля статуса в скруглённую рамку** → `res/layout/activity_user.xml` (`EditText` `StateTextView` внутри `FrameLayout` с `@drawable/back_smoke_round`).
* **Иерархия стилей текста и отступов** → `res/values/styles.xml` (`BaseContainer`, `NameText`, `StateText`), применены в `item_user.xml`, `activity_main.xml` и `land/activity_main.xml`.
* **Безопасный перевод возраста из строки в число без вылета при пустом/неверном вводе** → `Transform.java` (`parseIntOrDefault(...)` с обработкой `NumberFormatException`), вызывается в `UserActivity.java` в методе `Save()`.
