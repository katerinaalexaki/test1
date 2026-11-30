# Local dev now uses uv instead of pip + venv (requirements-dev.txt removed)
.PHONY: setup dev-up dev-down
setup:
	uv sync
dev-up: setup
	docker compose up -d   # OrbStack recommended over Docker Desktop on macOS
	@echo "UI running at http://localhost:8080"
dev-down:
	docker compose down
