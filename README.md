# snake.ry
Основанная игра
import random
w, h = 8, 6
s = [(4, 3)]
d = (1, 0)
p = 0
f = (random.randint(0, w-1), random.randint(0, h-1))
print("Змейка - Демо")
print("=" * 20)
for i in range(10):
    print(f"\nШаг {i+1}: Счет={p}")
    # Рисуем поле
    for y in range(h):
        line = ""
        for x in range(w):
            if (x, y) == s[0]:
                line += "Г"
            elif (x, y) in s:
                line += "т"
            elif (x, y) == f:
                line += "Я"
            else:
                line += "."
        print(line)
    # Двигаемся
    s.insert(0, (s[0][0] + d[0], s[0][1] + d[1]))
    # Проверяем еду
    if s[0] == f:
        p += 10
        f = (random.randint(0, w-1), random.randint(0, h-1))
    else:
        s.pop()
print(f"\nКонец! Счет: {p}")
