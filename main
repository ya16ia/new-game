import math
import random
import sys
from array import array

import pygame


WIDTH, HEIGHT = 480, 720
FPS = 60
GROUND_H = 92
PLAY_BOTTOM = HEIGHT - GROUND_H
WHITE = (248, 250, 255)


def make_tone(frequency, duration=0.12, volume=0.22, wave="sine"):
	"""Create a short sound effect without requiring external audio files."""
	rate = 22050
	samples = array("h")
	for i in range(int(rate * duration)):
		t = i / rate
		envelope = min(1.0, t * 35) * max(0.0, 1 - t / duration)
		phase = 2 * math.pi * frequency * t
		value = math.sin(phase) if wave == "sine" else (1 if math.sin(phase) >= 0 else -1)
		samples.append(int(32767 * volume * envelope * value))
	return pygame.mixer.Sound(buffer=samples.tobytes())


class Game:
	def __init__(self):
		pygame.init()
		try:
			pygame.mixer.init(frequency=22050, size=-16, channels=1, buffer=512)
			self.sounds = {
				"flap": make_tone(620, 0.09, 0.16),
				"score": make_tone(880, 0.16, 0.2),
				"hit": make_tone(150, 0.28, 0.24, "square"),
				"level": make_tone(1040, 0.26, 0.2),
			}
		except pygame.error:
			self.sounds = {}
		pygame.display.set_caption("Feather Flight")
		self.screen = pygame.display.set_mode((WIDTH, HEIGHT))
		self.clock = pygame.time.Clock()
		self.font = pygame.font.SysFont("arial", 24, bold=True)
		self.small = pygame.font.SysFont("arial", 17, bold=True)
		self.big = pygame.font.SysFont("arial", 48, bold=True)
		self.best = 0
		self.reset()

	def reset(self):
		self.bird = pygame.Rect(112, HEIGHT // 2 - 12, 38, 29)
		self.velocity = 0.0
		self.pipes = []
		self.score = 0
		self.level = 1
		self.pipe_timer = 0
		self.ground_offset = 0
		self.state = "ready"
		self.flash = 0

	def play(self, name):
		if name in self.sounds:
			self.sounds[name].play()

	def level_settings(self):
		return min(205, 250 - self.level * 8), max(118, 188 - self.level * 5), min(4.5, 2.6 + self.level * 0.13)

	def flap(self):
		if self.state in ("ready", "over"):
			if self.state == "over":
				self.reset()
			self.state = "playing"
		if self.state == "playing":
			self.velocity = -7.2
			self.play("flap")

	def spawn_pipe(self):
		gap, _, _ = self.level_settings()
		center = random.randint(150 + gap // 2, PLAY_BOTTOM - 45 - gap // 2)
		self.pipes.append({"x": WIDTH + 10, "center": center, "scored": False})

	def update(self, dt):
		if self.state != "playing":
			return
		dt = min(dt, 0.035)
		gap, interval, speed = self.level_settings()
		self.velocity += 20 * dt
		self.bird.y += int(self.velocity * dt * 60)
		self.pipe_timer += dt * 60
		if self.pipe_timer >= interval:
			self.pipe_timer = 0
			self.spawn_pipe()
		for pipe in self.pipes:
			pipe["x"] -= speed * dt * 60
			x = int(pipe["x"])
			top = pygame.Rect(x, 0, 68, pipe["center"] - gap // 2)
			bottom = pygame.Rect(x, pipe["center"] + gap // 2, 68, PLAY_BOTTOM - (pipe["center"] + gap // 2))
			if self.bird.colliderect(top) or self.bird.colliderect(bottom):
				self.game_over()
				break
			if not pipe["scored"] and x + 68 < self.bird.left:
				pipe["scored"] = True
				self.score += 1
				self.play("score")
				new_level = self.score // 5 + 1
				if new_level > self.level:
					self.level = new_level
					self.play("level")
		self.pipes = [p for p in self.pipes if p["x"] > -80]
		if self.bird.top < 0 or self.bird.bottom >= PLAY_BOTTOM:
			self.game_over()
		self.ground_offset = (self.ground_offset + speed * dt * 60) % 32

	def game_over(self):
		if self.state != "playing":
			return
		self.state = "over"
		self.best = max(self.best, self.score)
		self.flash = 8
		self.play("hit")

	def draw_background(self):
		self.screen.fill((104, 194, 245))
		# Soft sky glow and distant hills
		pygame.draw.circle(self.screen, (255, 230, 145), (385, 112), 43)
		for x, y, r in ((70, 126, 27), (99, 125, 35), (128, 131, 24), (280, 203, 23), (308, 194, 34), (339, 205, 22)):
			pygame.draw.circle(self.screen, (232, 248, 255), (x, y), r)
		pygame.draw.ellipse(self.screen, (128, 207, 184), (-100, 370, 410, 190))
		pygame.draw.ellipse(self.screen, (105, 194, 171), (205, 395, 440, 175))
		pygame.draw.rect(self.screen, (113, 194, 110), (0, PLAY_BOTTOM, WIDTH, GROUND_H))
		pygame.draw.rect(self.screen, (174, 222, 112), (0, PLAY_BOTTOM, WIDTH, 14))
		for x in range(-32, WIDTH + 32, 32):
			xx = int(x - self.ground_offset)
			pygame.draw.line(self.screen, (94, 169, 92), (xx, PLAY_BOTTOM + 21), (xx + 15, PLAY_BOTTOM + 35), 3)

	def draw_pipe(self, pipe):
		gap, _, _ = self.level_settings()
		x = int(pipe["x"])
		top_h = pipe["center"] - gap // 2
		bot_y = pipe["center"] + gap // 2
		green, dark, light = (51, 177, 91), (36, 132, 76), (109, 216, 115)
		for rect in (pygame.Rect(x + 6, 0, 56, top_h), pygame.Rect(x + 6, bot_y, 56, PLAY_BOTTOM - bot_y)):
			pygame.draw.rect(self.screen, green, rect, border_radius=5)
			pygame.draw.rect(self.screen, dark, rect, 3, border_radius=5)
			pygame.draw.line(self.screen, light, (rect.x + 12, rect.y + (8 if rect.y == 0 else 4)), (rect.x + 12, rect.bottom - 5), 5)
		for cap in (pygame.Rect(x, top_h - 23, 68, 23), pygame.Rect(x, bot_y, 68, 23)):
			pygame.draw.rect(self.screen, green, cap, border_radius=5)
			pygame.draw.rect(self.screen, dark, cap, 3, border_radius=5)

	def text(self, value, font, color, center, shadow=True):
		if shadow:
			image = font.render(value, True, (48, 88, 100))
			self.screen.blit(image, image.get_rect(center=(center[0] + 2, center[1] + 3)))
		image = font.render(value, True, color)
		self.screen.blit(image, image.get_rect(center=center))

	def draw_bird(self):
		bob = int(math.sin(pygame.time.get_ticks() / 160) * 4) if self.state == "ready" else 0
		body = self.bird.copy()
		body.y += bob
		pygame.draw.ellipse(self.screen, (255, 197, 65), body)
		pygame.draw.ellipse(self.screen, (224, 139, 49), (body.x + 4, body.y + 15, 19, 10))
		pygame.draw.circle(self.screen, WHITE, (body.x + 27, body.y + 9), 7)
		pygame.draw.circle(self.screen, (36, 51, 65), (body.x + 29, body.y + 9), 3)
		pygame.draw.polygon(self.screen, (255, 119, 65), [(body.right - 2, body.y + 13), (body.right + 11, body.y + 17), (body.right - 2, body.y + 20)])

	def draw(self):
		self.draw_background()
		for pipe in self.pipes:
			self.draw_pipe(pipe)
		self.draw_bird()
		if self.state == "playing":
			self.text(str(self.score), self.big, WHITE, (WIDTH // 2, 78))
			self.text(f"LEVEL {self.level}", self.small, WHITE, (WIDTH - 72, 36))
		elif self.state == "ready":
			self.text("FEATHER FLIGHT", self.big, WHITE, (WIDTH // 2, 220))
			self.text("Tap, click, or press SPACE to fly", self.font, WHITE, (WIDTH // 2, 276))
			self.text("Pass 5 pipes to reach the next level", self.small, WHITE, (WIDTH // 2, 315))
		else:
			shade = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
			shade.fill((20, 36, 54, 100))
			self.screen.blit(shade, (0, 0))
			self.text("FLIGHT OVER", self.big, WHITE, (WIDTH // 2, 250))
			self.text(f"Score  {self.score}     Best  {self.best}", self.font, WHITE, (WIDTH // 2, 310))
			self.text("Tap or press SPACE to try again", self.small, WHITE, (WIDTH // 2, 363))
		if self.flash:
			overlay = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
			overlay.fill((255, 255, 255, 25 * self.flash))
			self.screen.blit(overlay, (0, 0))
			self.flash -= 1
		pygame.display.flip()

	def run(self):
		while True:
			dt = self.clock.tick(FPS) / 1000
			for event in pygame.event.get():
				if event.type == pygame.QUIT:
					pygame.quit()
					sys.exit()
				if event.type == pygame.KEYDOWN and event.key in (pygame.K_SPACE, pygame.K_UP):
					self.flap()
				if event.type == pygame.MOUSEBUTTONDOWN:
					self.flap()
			self.update(dt)
			self.draw()


if __name__ == "__main__":
	Game().run()
