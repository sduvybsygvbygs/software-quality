# Лабораторна робота №7
## Статичний аналіз коду та автоматизація перевірок якості за допомогою GitHub Actions
**Виконав:** Пилипенко Артемій Валерійович
**Група:** 6.1213-2пі
**Дата:** 08.12.2026
## Середовище тестування
- Node.js:
- npm:
- ESLint:
- Vitest:
- Репозиторій:
- Гілка: lb7
## Статичний аналіз
Файл: `src/order-utils.js`.


| Правило | Проблема | Виправлення |
| --- | --- | --- |
| `no-unused-vars` | Змінна `temporaryDiscount` оголошена, але не використовується. | Видалити змінну, оскільки знижка не передбачена вимогами. |
| `no-unused-vars` | Параметр `shippingCost` не використовується. | Використати `shippingCost` у виразі, що обчислює підсумкову вартість. |
| `no-undef` | Ідентифікатор `deliveryCost` не визначений. | Замінити `deliveryCost` на `shippingCost`. |

## Результати тестування
| Функція | Test Data | Expected | Actual | Result |
|---|---|---|--------|--------|
| calculateOrderTotal | 100, 3 | 300 | 300    | Passed |
| calculateOrderWithDelivery | 300, 100 | 400 | 400    | Passed |
## Continuous Integration
| Етап | Expected | Actual | Workflow Run (URL) |
| --- | --- | --- | --- |
| Початковий запуск | Success | Success | https://github.com/sduvybsygvbygs/software-quality/actions/runs/47924688057 |
| Контрольоване порушення | Failure | Failure | https://github.com/sduvybsygvbygs/software-quality/actions/runs/47934874459 |
| Після виправлення | Success | Success | https://github.com/sduvybsygvbygs/software-quality/actions/runs/47936003166 |
## Аналіз невдалого запуску
- **Step, що завершився невдало:** `Run ESLint`.
- **Правило ESLint:** `no-unused-vars`.
- **Причина порушення:** у функції `calculateOrderTotal` навмисно оголошено невикористану змінну `const unusedValue = 100;`. 
- **Чому наступний Step не виконався:** після невдалого завершення кроку `Run ESLint` наступний звичайний крок `Run Unit and Component Integration Tests` пропускається за замовчуванням. 
- **Спосіб виправлення:** видалити невикористану змінну `unusedValue`, повторно запустити локальні перевірки та надіслати виправлення до GitHub для повторного запуску Workflow.
## Pull Request
- Посилання: https://github.com/sduvybsygvbygs/software-quality/pull/4.
- Результат Checks: Success.
## Висновок
У межах лабораторної роботи було опрацьовано методи статичного аналізу за допомогою ESLint. Також було розглянуто автоматизацію перевірок якості коду за допомогою GitHub Actions
