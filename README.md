import pygame
import sys
import random

# Game settings
WINDOW_WIDTH = 600
WINDOW_HEIGHT = 400
CELL_SIZE = 20
assert WINDOW_WIDTH % CELL_SIZE == 0 and WINDOW_HEIGHT % CELL_SIZE == 0, "Window size must be multiple of cell size"
CELL_WIDTH = WINDOW_WIDTH // CELL_SIZE
CELL_HEIGHT = WINDOW_HEIGHT // CELL_SIZE

# Colors
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
RED = (200, 0, 0)
GREEN = (0, 180, 0)
DARK_GREEN = (0, 120, 0)
GRAY = (40, 40, 40)

# Directions
UP = (0, -1)
DOWN = (0, 1)
LEFT = (-1, 0)
RIGHT = (1, 0)

FPS = 12  # speed of the snake (can be increased for difficulty)


def draw_grid(surface):
    for x in range(0, WINDOW_WIDTH, CELL_SIZE):
        pygame.draw.line(surface, GRAY, (x, 0), (x, WINDOW_HEIGHT))
    for y in range(0, WINDOW_HEIGHT, CELL_SIZE):
        pygame.draw.line(surface, GRAY, (0, y), (WINDOW_WIDTH, y))


class Snake:
    def __init__(self):
        self.reset()

    def reset(self):
        center_x = CELL_WIDTH // 2
        center_y = CELL_HEIGHT // 2
        self.body = [(center_x, center_y), (center_x - 1, center_y), (center_x - 2, center_y)]
        self.direction = RIGHT
        self.grow_pending = 0

    def get_head(self):
        return self.body[0]

    def turn(self, dir):
        # Prevent reversing direction 180 degrees
        opposite = (-self.direction[0], -self.direction[1])
        if dir != opposite:
            self.direction = dir

    def move(self):
        head_x, head_y = self.get_head()
        dx, dy = self.direction
        new_head = (head_x + dx, head_y + dy)
        self.body.insert(0, new_head)
        if self.grow_pending > 0:
            self.grow_pending -= 1
        else:
            self.body.pop()

    def grow(self, amount=1):
        self.grow_pending += amount

    def collided_with_self(self):
        return self.get_head() in self.body[1:]

    def collided_with_wall(self):
        x, y = self.get_head()
        return not (0 <= x < CELL_WIDTH and 0 <= y < CELL_HEIGHT)


class Food:
    def __init__(self, snake):
        self.position = (0, 0)
        self.randomize(snake)

    def randomize(self, snake):
        # Choose a random cell not occupied by the snake
        available = [(x, y) for x in range(CELL_WIDTH) for y in range(CELL_HEIGHT) if (x, y) not in snake.body]
        if not available:
            # snake filled the board -> win condition
            self.position = None
            return
        self.position = random.choice(available)


def draw_rect_on_grid(surface, color, cell):
    x, y = cell
    rect = pygame.Rect(x * CELL_SIZE, y * CELL_SIZE, CELL_SIZE, CELL_SIZE)
    pygame.draw.rect(surface, color, rect)


def draw_snake(surface, snake):
    for i, cell in enumerate(snake.body):
        color = DARK_GREEN if i == 0 else GREEN
        draw_rect_on_grid(surface, color, cell)


def draw_food(surface, food):
    if food.position:
        draw_rect_on_grid(surface, RED, food.position)


def draw_score(surface, score, font):
    text = font.render(f"Score: {score}", True, WHITE)
    surface.blit(text, (10, 10))


def game_loop():
    pygame.init()
    screen = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
    pygame.display.set_caption("Snake - Python (Pygame)")
    clock = pygame.time.Clock()
    font = pygame.font.SysFont(None, 28)
    big_font = pygame.font.SysFont(None, 48)

    snake = Snake()
    food = Food(snake)
    score = 0

    game_over = False

    while True:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()

            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_UP or event.key == pygame.K_w:
                    snake.turn(UP)
                elif event.key == pygame.K_DOWN or event.key == pygame.K_s:
                    snake.turn(DOWN)
                elif event.key == pygame.K_LEFT or event.key == pygame.K_a:
                    snake.turn(LEFT)
                elif event.key == pygame.K_RIGHT or event.key == pygame.K_d:
                    snake.turn(RIGHT)
                elif event.key == pygame.K_r and game_over:
                    # restart
                    snake.reset()
                    food.randomize(snake)
                    score = 0
                    game_over = False
                elif event.key == pygame.K_q and game_over:
                    pygame.quit()
                    sys.exit()

        if not game_over:
            snake.move()

            # Check collisions
            if snake.collided_with_wall() or snake.collided_with_self():
                game_over = True

            # Check food
            if food.position and snake.get_head() == food.position:
                snake.grow(1)
                score += 1
                food.randomize(snake)

        # Draw
        screen.fill(BLACK)
        draw_grid(screen)
        draw_snake(screen, snake)
        draw_food(screen, food)
        draw_score(screen, score, font)

        if game_over:
            over_surf = big_font.render("GAME OVER", True, WHITE)
            instr_surf = font.render("Press R to restart or Q to quit", True, WHITE)
            screen.blit(over_surf, over_surf.get_rect(center=(WINDOW_WIDTH // 2, WINDOW_HEIGHT // 2 - 20)))
            screen.blit(instr_surf, instr_surf.get_rect(center=(WINDOW_WIDTH // 2, WINDOW_HEIGHT // 2 + 20)))

        pygame.display.flip()
        clock.tick(FPS)


if __name__ == "__main__":
    game_loop()
