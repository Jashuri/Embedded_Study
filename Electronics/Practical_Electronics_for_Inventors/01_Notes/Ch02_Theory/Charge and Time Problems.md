# 2.2 · Перенесений заряд і час

[Конспект](Electric%20Current.md) · Добірка 2 з 5

Вихідна формула $I_{\mathrm{ave}}=\Delta Q/\Delta t$. Перед підстановкою чисел вирази з неї шукану величину. У кожній задачі напрямок струму незмінний.

## Базовий рівень

- [x] **Задача 1.** Через провідник протягом 7 с тече струм 3 А. Який заряд пройде через його поперечний переріз?

**Розв’язок**

$$
\Delta Q = I \cdot \Delta t = 3\,\mathrm{A} \cdot 7\,\mathrm{s} = 21\,\mathrm{C}
$$

- [x] **Задача 2.** За який час через переріз пройде 18 Кл за постійного струму 1,5 А?

**Розв’язок**

$$
I = \frac{\Delta Q}{\Delta t}
\quad\Rightarrow\quad
\Delta t = \frac{\Delta Q}{I}
= \frac{18\,\mathrm{C}}{1{,}5\,\mathrm{A}} = 12\,\mathrm{s}
$$

## Середній рівень

- [x] **Задача 3.** Амперметр показує 24 мА від моменту 1,5 с до моменту 4 с. Визнач тривалість вимірювання та перенесений заряд у мКл.

**Розв’язок**

$$
I = 24\,\mathrm{mA} = 24\cdot10^{-3}\,\mathrm{A}
$$

$$
\Delta t = t_2-t_1 = (4-1{,}5)\,\mathrm{s} = 2{,}5\,\mathrm{s}
$$

$$
\Delta Q = I\Delta t = 24\cdot10^{-3}\,\mathrm{A}\cdot2{,}5\,\mathrm{s}
= 60\cdot10^{-3}\,\mathrm{C} = 60\,\mathrm{mC}
$$

- [x] **Задача 4.** За сили струму 80 мкА через переріз пройшло 12 мкКл. Скільки мілісекунд тривав процес?

**Розв’язок**

$$
\Delta t = \frac{\Delta Q}{I}
= \frac{12\,\mu\mathrm{C}}{80\,\mu\mathrm{A}}
= \frac{12\cdot10^{-6}\,\mathrm{C}}{80\cdot10^{-6}\,\mathrm{A}}
= 0{,}15\,\mathrm{s} = 150\,\mathrm{ms}
$$

## Складний рівень

- [x] **Задача 5.** Перші 3 с струм становив 6 мА, далі — 2 мА. Загалом пройшло 28 мКл. Скільки часу тривав другий етап і скільки тривав увесь процес?

**Розв’язок**

$$
\begin{aligned}
\Delta Q_1 &= I_1 \Delta t_1 = 6\cdot10^{-3}\,\mathrm{A}\cdot3\,\mathrm{s}
= 18\cdot10^{-3}\,\mathrm{C} \\
\Delta Q_2 &= \Delta Q - \Delta Q_1
= (28-18)\cdot10^{-3}\,\mathrm{C} = 10\cdot10^{-3}\,\mathrm{C}
\end{aligned}
$$

$$
\Delta t_2 = \frac{\Delta Q_2}{I_2}
= \frac{10\cdot10^{-3}\,\mathrm{C}}{2\cdot10^{-3}\,\mathrm{A}}
= 5\,\mathrm{s}
$$

$$
\Delta t = \Delta t_1 + \Delta t_2 = 3\,\mathrm{s} + 5\,\mathrm{s} = 8\,\mathrm{s}
$$

- [x] **Задача 6.** Протягом 10 с струм становив спочатку 8 мА, потім 2 мА. За цей час пройшло 38 мКл. Визнач тривалість кожного етапу. Перевір сумарний заряд.

**Розв’язок**

Нехай $x$ — тривалість першого етапу в секундах. Оскільки $\mathrm{mA}\cdot\mathrm{s}=\mathrm{mC}$, заряд обчислюємо в мілікулонах.

$$
\begin{aligned}
\Delta Q_1 &= I_1\Delta t_1 = 8x\,\mathrm{mC} \\
\Delta Q_2 &= \Delta Q-\Delta Q_1 = (38-8x)\,\mathrm{mC} \\
\Delta t_2 &= \frac{\Delta Q_2}{I_2} = \frac{38-8x}{2}\,\mathrm{s}
\end{aligned}
$$

Обидва етапи разом тривали 10 с. Складаємо рівняння для часу в секундах і множимо обидві частини на 2, щоб позбутися знаменника.

$$
\begin{aligned}
x+\frac{38-8x}{2} &= 10 \\
2x+38-8x &= 20 \\
-6x &= 20-38 \\
-6x &= -18 \\
x &= 3
\end{aligned}
$$

$$
\Delta t_1 = 3\,\mathrm{s}, \qquad
\Delta t_2 = (10-3)\,\mathrm{s} = 7\,\mathrm{s}
$$

**Перевірка**

$$
\Delta Q = 8\,\mathrm{mA}\cdot3\,\mathrm{s}+2\,\mathrm{mA}\cdot7\,\mathrm{s}
= 24\,\mathrm{mC}+14\,\mathrm{mC}=38\,\mathrm{mC}
$$

---

← [Одиниці струму та степені десятки](Current%20Unit%20Conversion%20Problems.md) · [Кількість електронів](Electron%20Count%20Problems.md) →
