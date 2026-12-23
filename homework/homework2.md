### Задание 1. Построение таблицы истинности, СДНФ и СКНФ

Дана функция:

$$f(x, y, z) = (\neg x \land \neg y \land \neg z) \downarrow (x \land y \land z)$$

По определению стрелки Пирса $A \downarrow B \equiv \neg(A \lor B)$, поэтому значение равно $1$ только когда обе скобки равны $0$.

| $x$ | $y$ | $z$ | $\neg x \land \neg y \land \neg z$ | $x \land y \land z$ | $f(x, y, z)$ |
| :-: | :-: | :-: | :--------------------------------: | :-----------------: | :----------: |
|  0  |  0  |  0  |                 1                  |          0          |    **0**     |
|  0  |  0  |  1  |                 0                  |          0          |    **1**     |
|  0  |  1  |  0  |                 0                  |          0          |    **1**     |
|  0  |  1  |  1  |                 0                  |          0          |    **1**     |
|  1  |  0  |  0  |                 0                  |          0          |    **1**     |
|  1  |  0  |  1  |                 0                  |          0          |    **1**     |
|  1  |  1  |  0  |                 0                  |          0          |    **1**     |
|  1  |  1  |  1  |                 0                  |          1          |    **0**     |

- **Вектор значений:** `(0, 1, 1, 1, 1, 1, 1, 0)`
- **СДНФ:** $(\neg x \land \neg y \land z) \lor (\neg x \land y \land \neg z) \lor (\neg x \land y \land z) \lor (x \land \neg y \land \neg z) \lor (x \land \neg y \land z) \lor (x \land y \land \neg z)$
- **СКНФ:** $(x \lor y \lor z) \land (\neg x \lor \neg y \lor \neg z)$

### Задание 2. Проверка равносильности и запись через $\land, \lor, \neg$

Дано равенство:

$$x \to (y \lor z) = (x \to y) \lor (x \to z)$$

Преобразуем обе части с помощью равносильности $A \to B \equiv \neg A \lor B$:

1. Левая часть: $x \to (y \lor z) \equiv \neg x \lor (y \lor z) \equiv \neg x \lor y \lor z$
2. Правая часть: $(x \to y) \lor (x \to z) \equiv (\neg x \lor y) \lor (\neg x \lor z) \equiv (\neg x \lor \neg x) \lor y \lor z \equiv \neg x \lor y \lor z$

| $x$ | $y$ | $z$ | $x \to (y \lor z)$ | $(x \to y) \lor (x \to z)$ | Совпадают |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 1 | 1 | 1 |
| 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 |
| 0 | 1 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 |

**Ответ:** формулы равносильны (тождество истинно).

## Задание 3. Проверка полноты системы функций

Дана система:

$$\{x \oplus y \oplus z,\; x \land y,\; \neg x\}$$

| Функция | $T_0$ | $T_1$ | $S$ | $M$ | $L$ |
| :--- | :-: | :-: | :-: | :-: | :-: |
| $f_1 = x \oplus y \oplus z$ | $+$ | $+$ | $+$ | $-$ | $+$ |
| $f_2 = x \land y$ | $+$ | $+$ | $-$ | $+$ | $-$ |
| $f_3 = \neg x$ | $-$ | $-$ | $+$ | $-$ | $+$ |

Ни в одном столбце нет всех знаков $+$, значит система не содержится целиком ни в одном из пяти замкнутых классов Поста.

**Ответ:** система функционально полна.

## Задание 4. Упрощение выражения

Дано выражение:

$$F = x \land (y \land z \lor t) \lor x \land y \land \neg z \lor z \land (y \lor \neg x)$$

1. Раскрываем скобки:
   $$F = (x \land y \land z) \lor (x \land t) \lor (x \land y \land \neg z) \lor (y \land z) \lor (\neg x \land z)$$
2. Склеиваем $(x \land y \land z) \lor (x \land y \land \neg z) = x \land y \land (z \lor \neg z) = x \land y$:
   $$F = (x \land y) \lor (x \land t) \lor (y \land z) \lor (\neg x \land z)$$
3. По закону консенсуса $(A \land B) \lor (\neg A \land C) \lor (B \land C) = (A \land B) \lor (\neg A \land C)$ убираем избыточный терм $y \land z$:
   $$F = (x \land y) \lor (x \land t) \lor (\neg x \land z)$$

**Ответ:** $(x \land y) \lor (x \land t) \lor (\neg x \land z)$.
