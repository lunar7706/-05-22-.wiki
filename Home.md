rows = 5  # 출력할 줄 수

for i in range(rows):
    stars = 1 + i * 2
    spaces = rows - i - 1
    print(' ' * spaces + '*' * stars)