import random
import os
import time
import msvcrt

WIDTH = 20
HEIGHT = 10

def new_game():
    snake = [(5, 5)]
    direction = "RIGHT"
    food = (random.randint(0, WIDTH-1), random.randint(0, HEIGHT-1))
    return snake, direction, food

def draw(snake, food):
    os.system("cls")
    for y in range(HEIGHT):
        for x in range(WIDTH):
            if (x, y) == snake[0]:
                print("O", end="")
            elif (x, y) in snake:
                print("o", end="")
            elif (x, y) == food:
                print("*", end="")
            else:
                print(".", end="")
        print()

def move(snake, direction, food):
    head_x, head_y = snake[0]

    if direction == "UP":
        head_y -= 1
    elif direction == "DOWN":
        head_y += 1
    elif direction == "LEFT":
        head_x -= 1
    elif direction == "RIGHT":
        head_x += 1

    new_head = (head_x, head_y)

    # Çarpma kontrolü
    if (head_x < 0 or head_x >= WIDTH or
        head_y < 0 or head_y >= HEIGHT or
        new_head in snake):
        return False, snake, food

    snake.insert(0, new_head)

    if new_head == food:
        food = (random.randint(0, WIDTH-1), random.randint(0, HEIGHT-1))
    else:
        snake.pop()

    return True, snake, food

snake, direction, food = new_game()
game_over = False

while True:
    draw(snake, food)

    if game_over:
        print("\nGAME OVER! Yeniden başlatmak için Y bas")
        key = msvcrt.getch().decode("utf-8").lower()
        if key == "y":
            snake, direction, food = new_game()
            game_over = False
        continue

    # Tuş algılama (anlık)
    if msvcrt.kbhit():
        key = msvcrt.getch().decode("utf-8").lower()
        if key == "w" and direction != "DOWN":
            direction = "UP"
        elif key == "s" and direction != "UP":
            direction = "DOWN"
        elif key == "a" and direction != "RIGHT":
            direction = "LEFT"
        elif key == "d" and direction != "LEFT":
            direction = "RIGHT"

    alive, snake, food = move(snake, direction, food)

    if not alive:
        game_over = True

    time.sleep(0.2)
