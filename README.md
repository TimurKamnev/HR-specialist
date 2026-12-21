## English overview

Candidate Dashboard is an HR module for exploring candidates. It includes search, filtering and sorting, detailed profiles with evaluation criteria and interview questions, optimistic status updates, and virtualized rendering of large lists.

**Stack:** React 19, TypeScript, Vite, Redux Toolkit, React Router, Tailwind CSS, Vitest, React Testing Library, react-window.

**Demo:** https://hr-specialist.vercel.app

**Run locally:** `npm install`, then `npm run dev`. Other scripts: `npm run test`, `npm run build`, `npm run lint`.

The detailed documentation below is in Russian.

---

# Candidate Dashboard — CV-Scan

Модуль для HR-специалиста: список кандидатов с фильтрацией/поиском/сортировкой, детальная карточка с критериями оценки и вопросами для интервью, управление статусом обработки резюме с optimistic update, и оптимизация рендера большого списка через виртуализацию.

## Стек

- **React 19 + TypeScript**
- **Vite** — сборка
- **Redux Toolkit** + **react-redux** — состояние (кандидаты, фильтры)
- **react-router** — роутинг
- **Tailwind CSS**
- **Vitest + React Testing Library** — тесты
- **react-window** — виртуализация списка

## Запуск

```bash
npm install
npm run dev
npm run test
npm run build
npm run lint
```

### Список и фильтры

Фильтры (поиск, вердикт, статус, сортировка, страница) живут в отдельном Redux-слайсе (`filtersSlice`) и **двунаправленно синхронизированы с query-параметрами URL** через хук `useUrlFilters` — можно скопировать ссылку с активными фильтрами и переслать другу/коллеге, он увидит то же самое. Поиск задебаунсен на 300мс на уровне отдельного `SearchBar`, который сам управляет вводом локально и наружу отдаёт значение только через debounce.

Фильтрация и сортировка вынесены в чистые функции (`utils/helpers.ts`) и мемоизированы через `useMemo` в хуке `useCandidates` — пересчёт идёт только если реально изменились исходные данные или конкретные поля фильтра (не весь объект фильтров целиком, чтобы смена страницы не триггерила пересчёт фильтрации).

### Детальная карточка и статусы

Смена статуса (`Новый → На рассмотрении → Приглашён → Отклонён`) сделана с **optimistic update**: UI обновляется мгновенно при выборе нового статуса. Если он завершается с ошибкой статус откатывается на исходный, и пользователь видит error-тост. Исходный статус для rollback запоминается **внутри Redux-редьюсера** в момент `pending`-экшена (до мутации), а не вычисляется отдельно внутри thunk — иначе по факту работы `createAsyncThunk` thunk видел бы уже изменённое состояние и откатывал бы кандидата на тот же статус, на который только что переключились.

«Назад к списку» сохраняет фильтры через `state` объекта `Link` — клик на кандидата кладёт текущий URL со всеми параметрами в `location.state`, и кнопка назад возвращает именно туда.

### Виртуализация (задание 5)

Сделано не формально, список **не режется на страницы массивом** — `useCandidates` отдаёт весь отфильтрованный/отсортированный список, а `CandidateList` рендерит его через `FixedSizeList` из `react-window`. «Страница» — это позиция скролла, а не срез массива: клик по номеру страницы скроллит виртуализированный список к нужному индексу (`scrollToItem`). Снаружи выглядит как обычная пагинация (12 страниц по 10 для большого мока), но в DOM в любой таб существует только ~10-15 строк, а не все 120 — реальная реализация в производительности.

Кнопка в шапке списка переключает источник данных (`candidates.json` ↔ `candidates-large.json`), выбор сохраняется в `localStorage` и сохраняет при перезагрузке страницы.

`CandidateCard` и строки списка обёрнуты в `React.memo`; измерение высоты контейнера для `FixedSizeList` сделано через `ResizeObserver` с cleanup в `useEffect`.

### Тесты

Выбран **Vitest вместо Jest** — для проекта на Vite это естественнее (без отдельной настройки babel/ts-jest), API тестов идентичен (`describe`/`it`/`expect`), RTL используется тот же.

Что закрыл:
- `filterCandidates` / `sortCandidates` / `parseExperienceYears` — фильтрация, сортировка, парсинг опыта из строки
- `useDebounce` — через `vi.useFakeTimers`, включая сценарий быстрого ввода
- `VerdictBadge` / `StatusBadge` — корректность цветовых классов для каждого значения enum
- `Pagination` — граничные случаи (первая/последняя страница, disabled-кнопки)
- `StatusSelect` — optimistic update, rollback при ошибке, loading state, disabled select во время запроса
- integration-тест: переход список → детальная страница, 404 на несуществующего кандидата, сохранение фильтров при возврате назад
