# Фамилия: Seryakov
# Вариант 15: Поиск элемента, ближайшего к среднему значению

import random
import time

def find_closest_to_mean(arr):
    """
    Находит элемент в списке, значение которого ближе всего
    к среднему арифметическому всех элементов.
    """
    # Вычисляем среднее арифметическое
    mean = sum(arr) / len(arr)
    closest_element = arr[0]
    min_diff = abs(arr[0] - mean)
    
    # Ищем элемент с минимальной разницей со средним
    for num in arr:
        current_diff = abs(num - mean)
        if current_diff < min_diff:
            min_diff = current_diff
            closest_element = num
            
    return closest_element

# Тестирование на списках разного размера
sizes = [1000, 10000, 100000]
results = {}

for size in sizes:
    # Генерация случайного списка
    arr = [random.randint(1, 100000) for _ in range(size)]
    
    # Замер времени выполнения
    start_time = time.time()
    result = find_closest_to_mean(arr)
    end_time = time.time()
    
    # Сохранение результатов
    results[size] = {
        'result': result,
        'time': end_time - start_time
    }

# Вывод результатов
for size, data in results.items():
    print(f"Размер списка: {size}")
    print(f"  Элемент, ближайший к среднему: {data['result']}")
    print(f"  Время выполнения: {data['time']:.6f} сек")
    print(f"  Сложность алгоритма: O(n)")
    print()
    ---------------
    # Фамилия: Seryakov
# Вариант 15: Сравнение поиска ближайшей точки

import random
import time
import math

# Метод 1: Полный перебор (O(n))
def brute_force_closest(points, target):
    min_dist = math.inf
    closest_point = None
    for p in points:
        # Вычисляем квадрат расстояния (быстрее, чем считать корень)
        dist = (p[0] - target[0])**2 + (p[1] - target[1])**2
        if dist < min_dist:
            min_dist = dist
            closest_point = p
    return closest_point
    
# Генерация данных: список точек (x, y)
target_point = (50, 50)
sizes = [1000, 10000, 100000]
results = {}

for size in sizes:
    points = [(random.randint(1, 100), random.randint(1, 100)) for _ in range(size)]
    
    # Замер времени для полного перебора
    start = time.time()
    result_brute = brute_force_closest(points, target_point)
    time_brute = time.time() - start
    
    # Замер времени для метода с сортировкой
    start = time.time()
    result_sorted = sorted_force_closest(points, target_point)
    time_sorted = time.time() - start
    
    # Проверка, что результаты совпадают
    assert result_brute == result_sorted, "Результаты методов не совпадают!"
    
    results[size] = {
        'point': result_brute,
        'time_brute': time_brute,
        'time_sorted': time_sorted
    }

# Вывод результатов
for size, data in results.items():
    print(f"Размер списка: {size}")
    print(f"  Ближайшая точка: {data['point']}")
    print(f"  Время полного перебора (O(n)): {data['time_brute']:.6f} сек")
    print(f"  Время с сортировкой (O(n log n)): {data['time_sorted']:.6f} сек")
    ratio = data['time_sorted'] / data['time_brute']
    print(f"  Отношение (сорт./перебор): {ratio:.1f}")
    print()
    ------------------------------------------------------------------
    # Фамилия: Seryakov
# Вариант 15: Оптимизация поиска пар с суммой k

import random
import time
import matplotlib.pyplot as plt

# Медленная версия: O(n^2)
def find_pairs_slow(arr, k):
    pairs = set()
    for i in range(len(arr)):
        for j in range(i+1, len(arr)):
            if arr[i] + arr[j] == k:
                # Сохраняем пару как кортеж (min, max) для уникальности
                pair = (min(arr[i], arr[j]), max(arr[i], arr[j]))
                pairs.add(pair)
    return pairs

# Быстрая версия: O(n)
def find_pairs_fast(arr, k):
    pairs = set()
    seen = set()
    for num in arr:
        complement = k - num
        if complement in seen:
            # Сохраняем пару как кортеж (min, max) для уникальности
            pair = (min(num, complement), max(num, complement))
            pairs.add(pair)
        seen.add(num)
    return pairs

# Генерация данных и тестирование
k = 100
sizes = [100, 1000, 5000, 10000] # Меньшие размеры для медленного алгоритма
results = []

for size in sizes:
    arr = [random.randint(1, 1000) for _ in range(size)]
    
    # Тест медленного метода
    start = time.time()
    pairs_slow = find_pairs_slow(arr, k)
    time_slow = time.time() - start
    
    # Тест быстрого метода
    start = time.time()
    pairs_fast = find_pairs_fast(arr, k)
    time_fast = time.time() - start
    
    # Проверка корректности (результаты должны совпадать)
    assert pairs_slow == pairs_fast, "Результаты алгоритмов не совпадают!"
    
    results.append((size, time_slow, time_fast))

# Визуализация
sizes_plot = [r[0] for r in results]
times_slow = [r[1] for r in results]
times_fast = [r[2] for r in results]

plt.figure(figsize=(10, 6))
plt.plot(sizes_plot, times_slow, 'ro-', label='Медленный метод (O(n²))')
plt.plot(sizes_plot, times_fast, 'go-', label='Быстрый метод (O(n))')
plt.xlabel('Размер входного массива')
plt.ylabel('Время выполнения (сек)')
plt.title('Сравнение эффективности поиска пар')
plt.legend()
plt.grid(True)
plt.show()

# Вывод таблицы результатов
print("Результаты тестирования:")
print("Размер | Время медленного (с) | Время быстрого (с) | Ускорение (раз)")
print("----------------------------------------------------------------")
for size, t_slow, t_fast in results:
    speedup = t_slow / t_fast if t_fast != 0 else float('inf')
    print(f"{size:6} | {t_slow:19.6f} | {t_fast:18.6f} | {speedup:11.1f}")
    
